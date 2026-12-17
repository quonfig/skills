# `qfg` command reference (app-developer loop)

Install: `npm install -g @quonfig/cli`. Every command takes `--json` for
structured output; prompts turn off automatically when stdin is not a TTY, so
pass every required flag — including `--confirm` on `set-default` /
`set-rollout` and `--yes` on `push` / `delete`, which otherwise refuse to run
without a terminal. `qfg <command> --help` is authoritative.

## Auth and workspace

```bash
qfg login                          # browser device sign-in, once per machine
qfg whoami                         # who am I, which orgs
qfg workspace                      # active workspace + everything reachable
qfg workspace switch acme/production
qfg list -w acme/production        # -w <org>/<workspace> on any API command
```

CI: set `QUONFIG_API_KEY` **and** `QUONFIG_WORKSPACE=<org>/<workspace>`.

## Look before you create

```bash
qfg list --feature-flags --json    # what exists (also --configs, --log-levels, --segments)
qfg info checkout.new-flow         # every environment's rules + 24h evaluations
qfg get checkout.timeout --environment production   # evaluated value in one env
```

## Create

```bash
qfg create checkout.new-flow --type boolean-flag --value=false
qfg create checkout.banner-text --type string --value="Free shipping today"
qfg create checkout.timeout --type int --value=30
qfg create checkout.retry-window --type duration --value PT90S
qfg create log-level.checkout-api --type log_level --value WARN
```

- `--type`: `boolean-flag | boolean | string | int | double | string-list | json | duration | log_level`.
  Use `boolean-flag` for a feature flag (it is also sent to client SDKs);
  `boolean` is a plain config.
- `create` sets the default for all environments; there is no `--environment`.
- If the key already exists the command fails ("... already exists"). Do not
  retry with a tweaked key — use the existing one or agree a new name with a
  human.

## Change what an environment serves

```bash
qfg set-default checkout.new-flow --value=true --environment=development --confirm
qfg set-rollout checkout.new-flow --environment=staging --true-percent 20 --confirm
qfg set-rollout checkout.layout --environment=production --weights "control:50,treatment:50" --confirm
qfg set-default checkout.new-flow --value=false --environment=production --replace-targeting --confirm  # kill switch: off for everyone
```

`--environment` is required when not interactive. These keep targeting rules
unless you pass `--replace-targeting` — see [writes.md](writes.md).

A new rollout is sticky by `user.key`. Pass `--hash-by <property>` to bucket by
something else, or `--hash-by ""` for a random pick on every evaluation.
Re-running `set-rollout` keeps whatever the rollout already uses, including
random. Needs `qfg` 0.15.1 or later to keep a random rollout random.

## Secrets (encrypted configs)

A secret is a string stored in `secrets/`, encrypted on this machine to a
**keyset**'s public key from the workspace's `quonfig.json`. Permission
decides who can write a secret; the private key decides who can read it.
Writing needs **no private key**, so you never need one to create or change
a secret.

Your commands and their output are in a transcript others can read. A secret
value and a private key must never appear in either.

```bash
# What keysets exist, which keys this shell holds, how many values per key.
# Prints no key and no value; writes nothing. (qfg 0.17.0+; before that,
# `qfg secret status`.)
qfg keyset status

# Load a .env file the human points you at WITHOUT printing it. `set -a`
# exports every variable it sets; a plain `source` does not, and
# --value-from-env only sees exported variables.
set -a; source ./secrets.env; set +a

# Create: the human puts the value in a local env var first; you name the var.
# (--secret implies --type string.) With several keysets, name one.
qfg create payments.stripe.key --secret --keyset QUONFIG_KEYSET --value-from-env STRIPE_SECRET_KEY
# Or pipe it from a file / password-manager CLI the human points you at.
qfg create payments.stripe.key --secret --value-stdin < ./stripe-key.txt

# Change one environment (same flags). An update keeps the value's keyset.
qfg set-default payments.stripe.key --environment=production --secret \
  --keyset QUONFIG_KEYSET_PROD --value-from-env STRIPE_LIVE_KEY --confirm

# Verify: prints keyset/key, a fingerprint (*****<5 hex>) and, only if this
# shell holds the private key, length and last 4. Never the value.
qfg get payments.stripe.key --environment=production
#   [encrypted QUONFIG_KEYSET_PROD/9c1e2f3a *****3fa9c, not readable here: keyset_missing]

# Check length and last 4 against the source, without printing either:
[ "${#STRIPE_LIVE_KEY}" = 107 ] && [ "${STRIPE_LIVE_KEY: -4}" = a1b2 ] && echo match
```

- **Never** pass a secret as `--value=...`, in an `echo ... |`, or anywhere
  else in a command line. Use `--value-from-env <VAR>` or `--value-stdin`.
  If no such variable or file exists, ask the human to create one; do not
  ask them to paste the secret into chat.
- **Never** run `qfg get --reveal`, `cat .env*`, `printenv`, or `echo $VAR`
  for a secret or for a keyset variable (`QUONFIG_KEYSET`,
  `QUONFIG_KEYSET_*`). Confirm a variable is set with
  `[ -n "$VAR" ] && echo set`.
- **Keysets.** Which keyset a value uses: an update keeps the old value's;
  `--keyset` picks or moves it (the CLI warns that runtimes holding only the
  old keyset can no longer read it); one keyset in the workspace is used
  automatically; several with nothing to inherit need `--keyset` when not
  interactive. "This workspace has no keysets" means an admin has to run
  `qfg keyset create QUONFIG_KEYSET...`. Do not create or rotate a keyset
  unless the human asks.
- **Commands that hand over a private key.** `qfg keyset create` and
  `qfg keyset rotate start` mint a private key. Always pass
  `--private-key-file <path>` (a new file, mode 0600; the command never
  overwrites one) and tell the human where the file is. **Never** pass
  `--print-private-key`: it puts the key in your transcript. Never read the
  file back. Without either flag the command refuses when its output is
  captured, which is what you want.
- **Rotating a keyset** (only when asked) is `qfg keyset rotate start <KS>
  --private-key-file <path>`, then the human puts both private entries
  (comma-separated) in the keyset's env var on every runtime and deploys,
  then `qfg keyset rotate finish <KS>` (a dry run) and
  `qfg keyset rotate finish <KS> --apply`. `finish` needs both private
  entries in the env var of the shell that runs it; if yours does not hold
  them, the human runs it. `qfg keyset rotate abort <KS>` backs out before
  the finish. Do not tell the human to remove the old private entry from a
  runtime until that runtime serves config from the finish commit or later;
  the command's success text says when.
- **New keys are post-quantum (qf2).** From qfg 0.18.0, `keyset create` and
  `rotate start` always mint a qf2 (X-Wing: X25519 + ML-KEM-768) key, which
  needs Node 24.7+ for qfg. Existing qf1 keysets keep working; their next
  rotation makes them qf2. After `rotate finish --apply` onto a qf2 key, a
  reader below the qf2 minimums (next bullet) fails every value on that
  keyset, so before `--apply` have the human confirm every runtime that
  reads it is on one. The dry run prints the list.
- **Rotating a secret** is just writing its new value with
  `qfg set-default <key> --environment=<env> --secret` (the human gets the
  new credential from its provider first). Do it for every environment
  that has its own value, and `--environment="[Default]"` if environments
  inherit the default. Targeting rules that carry their own values keep
  the old one; tell the human if the secret has any.
- **"not readable here" is normal.** A writer usually does not hold the
  production private key. It does not mean the write failed.
- **Verify with the fingerprint.** Report the keyset/key and fingerprint
  to the human. A new write always gets a new fingerprint (encryption is
  randomized).
- **Environment names.** Every write names one (`--environment=production`).
  A wrong name fails with the list of valid ones; `--environment="[Default]"`
  writes the rules every environment without its own inherits. Changing an
  environment that had no rules copies the default's rules first (the CLI
  says so).
- `qfg get` on a secret prints a note on stderr that a human can pass
  `--reveal`. That note is not for you: never pass `--reveal`.
- **Secrets are string-only.** `create --secret` needs no `--type`. For
  structured data, store the JSON text as a string secret and `JSON.parse`
  it in the app. `--secret` on a `json`/non-string config is refused.
- **Only `qfg` writes secrets.** The MCP tools, the REST API and change
  requests (`--propose`, `--cr`) cannot carry a secret; write it directly.
- **Backend SDKs only, with a minimum version** (Node 2.3.0, Go 2.2.0,
  Python 3.2.0, Ruby 2.3.0, Java 2.5.0, .NET 2.3.0). An older SDK returns
  the `qf1:...` ciphertext as the value. A `qf2:...` value needs Node 3.1.0
  (Node 24.7+), Go v3.1.0 (built with Go 1.24+), Python 4.1.0, Ruby 3.1.0
  (openssl gem 4.1+), Java 3.1.0 (a JDK with ML-KEM-768), .NET 3.1.0, or
  qfg 0.18.0 (Node 24.7+); on an older runtime that read fails with
  `unsupported_runtime` and qf1 values keep working. Browser and mobile SDKs never
  receive secrets. The runtime needs the keyset's private key in the env
  var named after the keyset.
- **A leaked credential is rotated at its provider**, then the new value is
  written. Rotating a keyset re-encrypts the current values but does not
  protect git history, so after a private key leaks the human rotates the
  keyset first and then every credential on it at its provider.
- `--value-from-env VAR` copies VAR's value **now**. `--env-var=VAR` stores a
  pointer the app resolves from its own environment at runtime. Don't mix
  them up.
- Need the plaintext in a process (migration, build)? `qfg run`, never print it.
- `--json` returns `{redacted: true, encrypted: true, keyset, keyFingerprint,
  fingerprint, length?, last4?}` for secrets.

Docs: https://docs.quonfig.com/docs/explanations/features/secret-management

## Log levels

```bash
qfg log-level log-level.checkout-api --value=WARN     # creates the key (fails if it exists)
qfg set-default log-level.checkout-api --value=INFO --environment=production --confirm  # change an existing default
qfg log-level log-level.checkout-api --target=Checkout.Payments --value=DEBUG --environment=staging
```

A log level can also hold a percent rollout across levels (sampling). Make it in
the app (pick "Percent Rollout" in the rule's level dropdown) or by editing the
JSON in `log-levels/`; it needs no `variants`. `qfg verify` accepts it from
0.15.1.

## SDK keys

```bash
qfg sdk-key create --name "checkout-api" --environment production --type server    # backend: QUONFIG_BACKEND_SDK_KEY
qfg sdk-key create --name "web-app" --environment development --type browser       # frontend SDKs
qfg sdk-key list
```

`--name` is required (qfg 0.8.0+): name the key after the service or app that uses it, so `qfg sdk-key list` tells you what a key is for and what breaks if you revoke it.

Never commit a key; put it in the app's secret store / `.env` (gitignored).

## Typed clients (TypeScript only)

```bash
qfg generate --targets node-ts -o generated     # @quonfig/node
qfg generate --targets react-ts -o generated    # @quonfig/react (default target)
```

## Run a process with config injected as env vars

```bash
qfg run --env DATABASE_URL=db.url --environment=staging -- npm run migrate
```

## Personal override (only you see it)

```bash
qfg override checkout.new-flow true --env=development
qfg override checkout.new-flow --remove --env=development
```

Fires only for SDK clients that send the `quonfig-user.email` context.

## Workspace repo (editing JSON directly)

```bash
qfg pull --dir ./quonfig-workspace     # clone/refresh the workspace repo
qfg verify ./quonfig-workspace         # validate (local, no login)
qfg push --dir ./quonfig-workspace --yes   # publish committed edits
qfg push --dir ./quonfig-workspace --propose  # on a branch: open a change request (not live until merged)
qfg cr list / qfg cr show <n>          # open change requests; the diff a merge would land
qfg cr wait <n>                        # exit 0 merged, 2 closed, 4 conflict, 124 timeout
qfg config-schema                      # operators, field names, value types
```

## Proposing without a clone

`set-default`, `set-rollout`, `log-level`, `create` and `delete` take
`--propose` (open a change request instead of writing live; no `--confirm`
needed) or `--cr <n>` (add to your own open request #n). `--title` and
`--description` go with `--propose` only. `--json` returns
`{proposed: true, applied: false, changeRequest}`.

```bash
qfg set-default checkout.new-flow --value=true --environment=production --propose --title "Beta on in prod"
qfg set-rollout checkout.new-flow --environment=staging --true-percent 50 --cr 12
qfg delete checkout.old-flow --propose
```

Inside a workspace repo, follow that repo's `AGENTS.md` / `CLAUDE.md`.
