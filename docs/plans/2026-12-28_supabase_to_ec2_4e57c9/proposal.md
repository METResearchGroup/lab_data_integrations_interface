# Proposal: Run the current Supabase Auth workload on one EC2 instance

Scope: moving the hosted Supabase Auth project used by the lab data integrations interface onto one EC2 instance in the lab AWS account in `us-east-2`. The inventory of current use is in `audit.md` in this folder. An implementation plan, Terraform, and cutover commands come later, after the decisions at the end are confirmed. Query storage in S3, Athena, Grafana Cloud, and Cloudflare Workers stay as they are, aside from the Auth URL and key they already read.

## Overview

The UI and API use hosted Supabase for sign-in, signup, invites, cookie sessions, and ES256 token checks. The proposal is to run a trimmed self-hosted Supabase stack on one EC2 instance, keep `@supabase/ssr` and `backend/auth.py`, dump nightly backups to S3, and point the existing Secrets Manager fields at the new host. After cutover, people still sign in with a Northwestern email and a password, `/query` still checks the bearer token, and the lab operates the Auth host in its own AWS account.

## Cross-cutting concerns

### Current workload

`audit.md` records the live checks. Hosted Auth is GoTrue `v2.200.0`. JWKS publishes one ES256 P-256 key. Email signup is on, confirmation is required, and social providers are off. Storage has zero buckets. `pg_graphql` is off. The signup hook `public.hook_restrict_signup_by_email_domain` exists and rejects the publishable role. The repository has no SQL migrations. The product never reads an application table through PostgREST.

Because the clients already speak Supabase Auth HTTP, the cheapest code change is to keep that HTTP API and move the server. Rewriting login onto a new session format would touch every file listed in the audit.

### Architecture options

Three shapes can run on EC2.

| Option | What runs on the instance | What stays in the app | Fit |
| --- | --- | --- | --- |
| A. Trimmed self-hosted Supabase | Postgres, Auth, API gateway, and Studio. Realtime, Storage, imgproxy, Edge Runtime, and Logflare stay off. | `@supabase/ssr`, `@supabase/supabase-js`, JWKS verify in `backend/auth.py`. | Matches current clients and the invite runbook, which uses Studio. |
| B. GoTrue plus Postgres only | Auth binary or container, Postgres, Caddy for TLS and `/auth/v1` paths. | Same clients, if Caddy exposes the paths `supabase-js` calls. | Smaller process list. Invites need the Auth admin API or a small admin page, because Studio is gone. |
| C. Postgres plus a new auth service | Postgres and a lab-written login service, or a general identity server. | UI session code and `backend/auth.py` change. | Largest app change. Only worth it if the lab wants to leave the Supabase client libraries. |

Recommendation: option A. The official self-host guide says unused services can be removed from Compose to cut RAM. Option B is the fallback if 4 GiB is tight after a soak test. Option C is out of scope unless Mark wants a client rewrite.

Self-hosted Supabase can sign user JWTs with ES256 after `utils/add-new-auth-keys.sh`, and it serves `/auth/v1/.well-known/jwks.json`. ES256 JWKS keeps `backend/auth.py` on the current verify path. The new key pair will differ from the hosted project's private key, so cutover invalidates current sessions.

### Instance size and disk

Official self-host minimums for the full Compose stack are 4 GB RAM, 2 CPU cores, and 40 GB SSD. Recommended size is 8 GB RAM, 4 cores, and 80 GB SSD. A November 2026 idle measurement of the full 11-container stack used about 1.6 to 1.9 GB of system RAM, with images around 10 GB. The lab workload is Auth only, so a trimmed stack should sit at or under the idle figure.

The account currently has zero EC2 instances and zero RDS instances.

Recommendation: `t4g.medium` (2 vCPU, 4 GiB, ARM) with a 50 GB gp3 volume. Auth data for a lab user list is small. 50 GB covers the OS, images, Postgres, and local dump staging. If a soak test shows memory pressure, move to `t4g.large` (8 GiB) without changing the architecture.

`t4g.small` (2 GiB) is too close to the measured idle use of the full stack. `t3.medium` is the x86 fallback if an image lacks an ARM build.

Use Systems Manager Session Manager for shell access. Keep SSH closed to the internet.

### Backups to S3

Nightly `pg_dump` of the Auth database goes to a new bucket, for example `lab-data-integrations-auth-backups`, in `us-east-2`. Enable bucket versioning, block public access, and expire dumps after 30 days. Also take a daily EBS snapshot and keep 7 days. Dumps restore users. Snapshots restore the instance disk.

Write the backups to S3. Keep the dumps out of the warehouse bucket `lab-data-integrations-interface`, which already holds ingestion data and Athena results.

A restore drill belongs in the implementation plan: restore yesterday's dump onto a spare volume or a temporary instance, then sign in with a test user.

### Networking, TLS, and security

The browser calls Auth directly, the same way it calls `*.supabase.co` today. The API container fetches JWKS over the public internet (`enableInternet = true` in `cloudflare/backend/src/index.ts`). Postgres must not be public.

Put Caddy or the Compose gateway on 443 with a certificate from Let's Encrypt. Give the instance an Elastic IP and a DNS name the lab controls, for example `auth.` plus a lab domain. Open security-group port 443 to the internet, because UI users and the API Worker are not on a fixed AWS address list. Leave 5432 closed. Prefer Session Manager over port 22.

Cloudflare Access, when it is enabled, sits in front of the UI and API Workers. It should not sit in front of the Auth host, because `supabase-js` in the browser must reach Auth without an Access cookie. Access and Supabase Auth stay two separate checks, as they are now.

Studio, if it stays, should listen on localhost only and be reached through Session Manager port forwarding. Keep Studio off public port 443.

CORS and Auth Site URL must include `https://ldi-ui-preview.mind-technology-lab.workers.dev` and `http://localhost:3000`, matching the current runbook.

### Secrets

Keep secret `lab-data-integrations-supabase-public`. After cutover its fields hold the new Auth URL and the new publishable key. The UI deploy and the API already read those fields.

Add one secret for values that must never ship to the browser: Postgres password, Auth secret key, JWT signing material, SMTP password, Studio password. The instance role can read that secret. The Cloudflare Workers do not need it.

`lib/aws/secrets_env.py`, `scripts/set_api_supabase_url.py`, and `ui/scripts/require-public-env.mjs` currently accept only a `*.supabase.co` host. The implementation has to change those checks to the new hostname. Until that change, a cutover deploy fails on purpose.

Keys, dumps, and `.env` files stay out of git.

### Terraform

Add `terraform/auth_ec2/` beside `terraform/data_platform/` and `terraform/bluesky_ingestion_jetstream/`. Use the same `us-east-2` default and the existing state bucket `lab-data-integrations-interface-tfstate`, with a new state key. The stack owns the instance, security group, Elastic IP, instance role, backup bucket, and snapshot lifecycle. Compose files and Caddy config can live in the repo and be copied by user data or a later deploy script. The implementation plan should pick one copy path and stick to it.

Auth stays on the EC2 instance with Postgres. The request is one EC2 instance, and Auth plus Postgres on that instance matches the current single-project shape.

### Observability

The API, UI Worker, Jetstream, and backfill already send telemetry to Grafana Cloud. Keep that. On the instance, ship Auth and Caddy logs to the same Grafana Cloud stack if a collector is cheap to run, or to CloudWatch Logs if that is simpler for a first cut. Add a CloudWatch alarm on instance status checks and on disk use, with email through the existing maintenance-alarm path in `docs/runbooks/HOW_TO_ADD_MAINTENANCE_ALARM_EMAIL.md`. A failed nightly dump should alarm too.

### Data and Auth cutover

1. Build the instance and trimmed stack. Turn on ES256 keys. Recreate the domain hook SQL and attach Before User Created. Configure custom SMTP, 6-digit OTP, confirm-signup template with `{{ .Token }}` only, Site URL, and redirect URLs.
2. Export `auth` users, identities, and the hook from the hosted project. Restore onto the new Postgres. Confirm password hashes still work with a test account. MFA is unused today, so there is no MFA factor dump.
3. Point a staging UI at the new URL. Run signup, OTP, login, invite, set-password, and signed-in `/query`.
4. Write a maintenance window. Update Secrets Manager. Redeploy the UI so the browser bundle gets the new URL. Restart the API container so it reads the new JWKS host.
5. Keep the hosted project unchanged until the window is accepted. People sign in again, because signing keys changed.

Hosted Supabase does not offer a public export of the JWT private key through the APIs used in the audit. Plan on new keys.

### Rollback

Until the hosted project is paused, rollback is to write the old URL and publishable key back into `lab-data-integrations-supabase-public`, redeploy the UI, and restart the API container. Users who signed up only on EC2 after cutover would not exist on the hosted project, so rollback is clean only before new signups, or after those users are copied back. After the hosted project is deleted, rollback needs a dump restore onto a new hosted project or a rebuilt instance.

### Cost

Prices below are on-demand Linux rates from the AWS Price List API for `us-east-2`, publication date 2026-12-24, times 730 hours. They are estimates, not a bill.

| Item | Rate | Monthly estimate |
| --- | --- | --- |
| `t4g.medium` | $0.0336 per hour | $24.53 |
| 50 GB gp3 | $0.08 per GB-month | $4.00 |
| One public IPv4 address | $0.005 per hour | $3.65 |
| Dump storage, under 5 GB S3 Standard | $0.023 per GB-month | under $0.12 |
| One 50 GB EBS snapshot | $0.05 per GB-month | $2.50 |
| Two Secrets Manager secrets | $0.40 per secret-month | $0.80 |
| Total, recommended size | | about $36 |

`t4g.large` at $0.0672 per hour is $49.06 for compute, about $60 with the same disk, IP, backups, and secrets. `t3.medium` at $0.0416 per hour is $30.37 for compute.

The lab AWS budget target named for this proposal is about $200 per month. About $36 fits that target if the rest of the account stays near current spend. Cost Explorer was not read, so current monthly spend is unknown. Data transfer for Auth is small and is left out of the table. SMTP stays on the current mail provider and is not an AWS line.

Hosted Supabase's current invoice is also unknown here. The point of the move is to put Auth in the lab AWS account, and the EC2 estimate is the new AWS cost of that choice.

### Tradeoffs and risks

Self-hosting makes the lab responsible for OS patches, Docker image updates, certificate renewal, disk, and Auth security releases. Hosted Supabase does that today. A missed Auth update is the main new risk.

A single instance is a single failure domain. Nightly dumps and snapshots limit data loss. They do not keep login up during an instance failure. A second instance is out of scope for the first version.

The browser will call a lab AWS hostname. University networks that allow `supabase.co` still need to allow the new host.

If the domain hook is missing after restore, signup is open to any email, because the publishable key is public. The cutover checklist has to repeat the hook test from the signup runbook, including a direct `POST /auth/v1/signup` with a disallowed address.

ARM images must exist for every container the trimmed stack keeps. If one image is x86 only, use `t3.medium` or `t3.large`.

## File structure

The pull request adds only the two documents in this folder. The tree below is the later implementation shape, for review, and is not created yet.

### Repository

```text
docs/plans/2026-12-28_supabase_to_ec2_4e57c9/
  audit.md                 current Supabase inventory
  proposal.md              this proposal

terraform/auth_ec2/        later: instance, disk, IP, role, backup bucket, alarms
  main.tf
  backend.tf

auth_ec2/                  later: Compose trim, Caddyfile, hook SQL, backup script
  docker-compose.yml
  Caddyfile
  hook_restrict_signup_by_email_domain.sql
  backup_to_s3.sh

docs/runbooks/
  HOW_TO_RUN_AUTH_EC2.md   later: start, dump, restore, rotate keys
```

Existing files that later change, and are unchanged in this PR: `lib/aws/secrets_env.py`, `scripts/set_api_supabase_url.py`, `ui/scripts/require-public-env.mjs`, `ui/src/lib/supabase/env.ts`, `backend/auth.py` only if the JWKS path changes, the four Supabase runbooks, and `docs/runbooks/HOW_TO_DEPLOY_TO_CLOUDFLARE.md`.

`ui/src/lib/supabase/client.ts`, `server.ts`, and the login forms can keep calling the same client methods if the new host speaks the same Auth API.

### S3

```text
s3://lab-data-integrations-auth-backups/
  dumps/
    YYYY-MM-DD/auth.dump
  restore-drills/
    YYYY-MM-DD/
```

EBS snapshots stay in the account snapshot list, not in this bucket.

## Schema and key interfaces

| Model | Lives in | Role |
| --- | --- | --- |
| GoTrue `auth` schema | Postgres on the EC2 instance, reused | Users, identities, sessions, refresh tokens. Leave the schema to GoTrue migrations. |
| `public.hook_restrict_signup_by_email_domain` | SQL on that Postgres, reused from the signup runbook | Domain gate on Before User Created. |
| `NEXT_PUBLIC_SUPABASE_URL` | Secrets Manager, reused name | New Auth base URL. |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Secrets Manager, reused name | New publishable key. |
| `SUPABASE_URL` | API process, reused | Same URL, used to build the JWKS path in `backend/auth.py`. |
| Instance secret JSON | New Secrets Manager secret | Database password, secret API key, JWT keys, SMTP password, Studio password. |

No new application tables. Query results stay on the current Athena and Gmail path.

`backend/auth.py` keeps `ALGORITHMS = ["ES256"]` and `AUDIENCE = "authenticated"` if the new Auth host issues the same token shape. The implementation plan should capture one staging token and confirm `email`, `aud`, and `alg` before cutover.

## Steps

### Step 1: Confirm the decisions

Mark answers the numbered decisions below. The implementation plan starts only after that.

### Step 2: Provision the instance and trimmed stack

Terraform creates the instance, disk, IP, role, and backup bucket. The stack starts Postgres, Auth, the gateway, and Studio. ES256 keys are generated. SMTP, the hook, OTP, and URLs are set to match current behavior.

### Step 3: Copy users and prove the flows

A dump of hosted `auth` data is restored. Signup, OTP, login, invite, JWKS verify, and `/query` are checked on a staging UI pointed at the new host.

### Step 4: Cut over secrets and redeploy

Secrets Manager fields change. The UI is rebuilt so the browser calls the new host. The API container restarts and reads the new JWKS URL. Hosted Supabase stays available for rollback.

### Step 5: Watch backups and alarms, then retire hosted Auth

Nightly dumps and snapshots run. After the agreed rollback window, the hosted project can be paused. Pausing is a separate confirmation, because it ends cheap rollback.

## Expected results

After a successful cutover, a person with an allowed Northwestern email can sign up, enter the 6-digit code, sign in, and submit `/query`, and the API accepts the new ES256 token. A disallowed email is rejected by the hook. Invite links still land on `/set-password`. Storage, Realtime, and Edge Functions stay unused.

Measured today: live Auth is GoTrue `v2.200.0` with one ES256 JWKS key, zero Storage buckets, and an existing signup hook that denies the publishable role. The AWS account has zero EC2 instances.

Estimated monthly AWS cost for the recommended size is about $36, from Price List rates times 730 hours, plus disk, IP, backups, and secrets. The $36 figure is an estimate. Image size around 10 GB and idle RAM around 1.6 to 1.9 GB come from a November 2026 third-party measurement of the full stack. The lab has not yet run a trimmed Compose file.

## Decisions to confirm

1. **Use trimmed self-hosted Supabase (option A).** Option A keeps `@supabase/ssr` and Studio invites. Option B is the fallback if memory is tight. Option C rewrites the UI session code.
2. **Start on `t4g.medium` with 50 GB gp3 in `us-east-2`.** Move to `t4g.large` only if a soak test shows memory pressure. Use `t3.medium` if an ARM image is missing.
3. **Keep Studio on localhost, reached through Session Manager.** Publishing Studio on the public Auth hostname is the alternative, and it needs its own login and IP allow list.
4. **Put dumps in a new S3 bucket with 30-day expiry, plus 7 days of EBS snapshots.** Using the warehouse bucket is the alternative, and it mixes Auth dumps with ingestion data.
5. **Give the Auth host a lab DNS name and a public TLS certificate, and leave Auth off Cloudflare Access.** Putting Access in front of Auth would block `supabase-js` in the browser unless every Auth request carried an Access token.
6. **Reuse secret `lab-data-integrations-supabase-public` for the URL and publishable key, and add one private secret for the instance.** Renaming the public secret is the alternative, and it would touch every current reader.
7. **Move password hashes by restoring the `auth` schema, and accept that everyone signs in again because JWT keys change.** Forcing a password reset for every user is the alternative, and it is simpler if the dump is messy.
8. **Keep the hosted project running for 14 days after cutover.** A shorter window saves a hosted invoice. A longer window makes rollback easier if a class signs up in the first weeks.
9. **Reuse the current SMTP provider from the signup runbook (Resend or Gmail).** The implementation needs to know which one is live, because this audit could not read dashboard SMTP settings.
10. **Leave RDS, a second instance, and Realtime or Storage off the first version.** Adding them later is possible. They are unused today.
