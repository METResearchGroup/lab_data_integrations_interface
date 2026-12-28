# Proposal: Run the current Supabase Auth workload on one EC2 instance

Scope: moving the hosted Supabase Auth project used by the lab data integrations interface onto one EC2 instance in the lab AWS account in `us-east-2`. The inventory of current use is in `audit.md` in this folder. An implementation plan, Terraform, and cutover commands come later, after the decisions at the end are confirmed. Query storage in S3, Athena, Grafana Cloud, and Cloudflare Workers stay as they are, aside from the Auth URL and key they already read.

## Overview

The live project stores only Auth data for five users. The UI and API use hosted Supabase for sign-in, signup, invites, cookie sessions, and ES256 token checks. The proposal is to run GoTrue and Postgres on one EC2 instance, keep `@supabase/ssr` and `backend/auth.py`, dump nightly backups to S3, and point the existing Secrets Manager fields at the new host. After cutover, people still sign in with a Northwestern email and a password, `/query` still checks the bearer token, and the lab operates the Auth host in its own AWS account.

## Cross-cutting concerns

### Current workload

`audit.md` records the live checks. The active project is `lab_data_integrations_interface` in `ca-central-1`, Postgres 17.6, status `ACTIVE_HEALTHY`. Hosted Auth is GoTrue `v2.200.0`. JWKS publishes one ES256 P-256 key. Email signup is on, confirmation is required, and social providers are off. There are zero `public` or custom app tables, zero Edge Functions, zero Storage buckets or objects, zero Realtime subscriptions, and zero development branches.

The only live data is in `auth.*`: 5 users, 5 identities, 4 sessions, 11 refresh tokens, 5 `mfa_amr_claims` rows, and 4 `flow_state` rows. Egress over Nov 21 to Dec 20, 2026 was 0.00001 GB ($0.00). Micro compute was billed 720 hours ($9.68 per month) because the project stays on as an always-on Postgres Micro VM.

The signup hook `public.hook_restrict_signup_by_email_domain` exists and rejects the publishable role. The repository has no SQL migrations. The product never reads an application table through PostgREST.

Because the clients already speak Supabase Auth HTTP, the cheapest code change is to keep that HTTP API and move the server. Rewriting login onto a new session format would touch every file listed in the audit. With five users, that rewrite is possible, and it is still a larger app change than moving GoTrue.

### Architecture options

The request is to put the current workload on EC2. The live workload is Auth only, so the comparison includes a smaller GoTrue host and a simpler Auth replacement.

| Option | What runs | What stays in the app | Fit for five Auth users |
| --- | --- | --- | --- |
| A. GoTrue plus Postgres on EC2 | GoTrue, Postgres, Caddy for TLS and `/auth/v1` paths. | `@supabase/ssr`, `@supabase/supabase-js`, JWKS verify in `backend/auth.py`. | Smallest host that keeps the current clients and password hashes. Invites use the Auth admin API or a short operator script, because Studio is absent. |
| B. Trimmed self-hosted Supabase on EC2 | Postgres, Auth, API gateway, and Studio. Realtime, Storage, imgproxy, Edge Runtime, and Logflare stay off. | Same clients as option A. | Same Auth API, plus Studio for invites. More containers than the live workload needs. |
| C. A simpler Auth service on EC2 | Postgres or a local user table, plus a small login service, Keycloak, or Authentik, with Caddy. | UI session code and `backend/auth.py` change. Cookie sessions, signup OTP, invites, and the `/query` email claim all need a new path. | Fits the five-user size. Costs a client rewrite. Password hashes from GoTrue do not load into a new hasher without a reset or a custom verifier. |
| D. Use the existing Cloudflare or AWS stack, with no new Auth VM | Cloudflare Access one-time PIN, or Amazon Cognito in `us-east-2`. | UI login pages and `backend/auth.py` change. Access is not enabled on the account yet. `/query` currently skips Access and still needs a bearer token with an email. | Avoids an always-on Auth VM. Drops the current password, 6-digit signup code, and invite-link flow unless those are rebuilt on top. |

Recommendation: option A. Five users and no app tables can run without Studio, Realtime, or Storage. Option A still speaks the Auth HTTP API the UI already calls, so cutover is a URL, key, and user-dump change. Option B is the fallback if Mark wants Studio for invites. Option C is a smaller Auth surface after a rewrite. Option D uses Cloudflare Access or Cognito, and it also rewrites login. Decisions 1 and 10 keep C and D open, and the first implementation stays on EC2 with GoTrue.

Self-hosted GoTrue can sign user JWTs with ES256 and serve `/.well-known/jwks.json`. Caddy can expose that as `/auth/v1/.well-known/jwks.json`, which is the path `backend/auth.py` already builds. The new key pair will differ from the hosted project's private key, so cutover invalidates current sessions.

### Instance size and disk

Official self-host minimums for the full Compose stack are 4 GB RAM, 2 CPU cores, and 40 GB SSD. Recommended size is 8 GB RAM, 4 cores, and 80 GB SSD. A November 2026 idle measurement of the full 11-container stack used about 1.6 to 1.9 GB of system RAM, with images around 10 GB. Option A runs two main processes, GoTrue and Postgres, so it needs less RAM than that full stack.

The account currently has zero EC2 instances and zero RDS instances. The live Auth data is five users.

Recommendation: `t4g.small` (2 vCPU, 2 GiB, ARM) with a 30 GB gp3 volume for option A. 30 GB covers the OS, Postgres, GoTrue, and local dump staging. If a soak test shows memory pressure, move to `t4g.medium` (4 GiB) without changing the architecture.

If Mark picks option B, start on `t4g.medium` with 50 GB gp3, because the trimmed Compose stack is closer to the full-stack idle measurement. `t3.small` or `t3.medium` is the x86 fallback if an image lacks an ARM build.

Use Systems Manager Session Manager for shell access. Keep SSH closed to the internet.

### Backups to S3

Nightly `pg_dump` of the Auth database goes to a new bucket, for example `lab-data-integrations-auth-backups`, in `us-east-2`. Enable bucket versioning, block public access, and expire dumps after 30 days. Also take a daily EBS snapshot and keep 7 days. Dumps restore users. Snapshots restore the instance disk.

Write the backups to S3. Keep the dumps out of the warehouse bucket `lab-data-integrations-interface`, which already holds ingestion data and Athena results.

A restore drill belongs in the implementation plan: restore yesterday's dump onto a spare volume or a temporary instance, then sign in with a test user.

### Networking, TLS, and security

The browser calls Auth directly, the same way it calls `*.supabase.co` today. The API container fetches JWKS over the public internet (`enableInternet = true` in `cloudflare/backend/src/index.ts`). Postgres must not be public.

Put Caddy on 443 with a certificate from Let's Encrypt. Give the instance an Elastic IP and a DNS name the lab controls, for example `auth.` plus a lab domain. Open security-group port 443 to the internet, because UI users and the API Worker are not on a fixed AWS address list. Leave 5432 closed. Prefer Session Manager over port 22.

Cloudflare Access, when it is enabled, sits in front of the UI and API Workers. It should not sit in front of the Auth host, because `supabase-js` in the browser must reach Auth without an Access cookie. Access and Auth stay two separate checks, as they are now.

CORS and Auth Site URL must include `https://ldi-ui-preview.mind-technology-lab.workers.dev` and `http://localhost:3000`, matching the current runbook.

### Secrets

Keep secret `lab-data-integrations-supabase-public`. After cutover its fields hold the new Auth URL and the new publishable key. The UI deploy and the API already read those fields.

Add one secret for values that must never ship to the browser: Postgres password, Auth secret key, JWT signing material, and SMTP password. The instance role can read that secret. The Cloudflare Workers do not need it.

`lib/aws/secrets_env.py`, `scripts/set_api_supabase_url.py`, and `ui/scripts/require-public-env.mjs` currently accept only a `*.supabase.co` host. The implementation has to change those checks to the new hostname. Until that change, a cutover deploy fails on purpose.

Keys, dumps, and `.env` files stay out of git.

### Terraform

Add `terraform/auth_ec2/` beside `terraform/data_platform/` and `terraform/bluesky_ingestion_jetstream/`. Use the same `us-east-2` default and the existing state bucket `lab-data-integrations-interface-tfstate`, with a new state key. The stack owns the instance, security group, Elastic IP, instance role, backup bucket, and snapshot lifecycle. Compose or systemd units and Caddy config can live in the repo and be copied by user data or a later deploy script. The implementation plan should pick one copy path and stick to it.

Auth stays on the EC2 instance with Postgres. The request is one EC2 instance, and Auth plus Postgres on that instance matches the current single-project shape. The hosted project is in `ca-central-1`. The new host is in `us-east-2` with the rest of the lab AWS resources.

### Observability

The API, UI Worker, Jetstream, and backfill already send telemetry to Grafana Cloud. Keep that. On the instance, ship Auth and Caddy logs to the same Grafana Cloud stack if a collector is cheap to run, or to CloudWatch Logs if that is simpler for a first cut. Add a CloudWatch alarm on instance status checks and on disk use, with email through the existing maintenance-alarm path in `docs/runbooks/HOW_TO_ADD_MAINTENANCE_ALARM_EMAIL.md`. A failed nightly dump should alarm too.

### Data and Auth cutover

1. Build the instance, Postgres, GoTrue, and Caddy. Turn on ES256 keys. Recreate the domain hook SQL and attach Before User Created. Configure custom SMTP, 6-digit OTP, confirm-signup template with `{{ .Token }}` only, Site URL, and redirect URLs.
2. Export `auth.users` and `auth.identities` from the hosted project, plus the hook. Restore onto the new Postgres. Confirm password hashes still work with a test account. Leave `auth.sessions`, `auth.refresh_tokens`, and `auth.flow_state` behind, because people will sign in again. Copy `auth.mfa_amr_claims` only if a staging token check shows GoTrue needs those rows.
3. Point a staging UI at the new URL. Run signup, OTP, login, invite, set-password, and signed-in `/query`.
4. Write a maintenance window. Update Secrets Manager. Redeploy the UI so the browser bundle gets the new URL. Restart the API container so it reads the new JWKS host.
5. Keep the hosted project unchanged until the window is accepted. People sign in again, because signing keys changed.

Hosted Supabase does not offer a public export of the JWT private key through the APIs used in the audit. Plan on new keys.

### Rollback

Until the hosted project is paused, rollback is to write the old URL and publishable key back into `lab-data-integrations-supabase-public`, redeploy the UI, and restart the API container. Users who signed up only on EC2 after cutover would not exist on the hosted project, so rollback is clean only before new signups, or after those users are copied back. After the hosted project is deleted, rollback needs a dump restore onto a new hosted project or a rebuilt instance.

### Cost

Prices below are on-demand Linux rates from the AWS Price List API for `us-east-2`, publication date 2026-12-24, times 730 hours. They are estimates, not a bill.

Current hosted project compute, measured for Nov 21 to Dec 20, 2026, is $9.68 per month for 720 hours of Micro compute, plus $0.00 egress. An EC2 move raises the AWS bill for this Auth host. The reason for the move is to run Auth in the lab AWS account.

| Item | Rate | Monthly estimate |
| --- | --- | --- |
| `t4g.small` | $0.0168 per hour | $12.26 |
| 30 GB gp3 | $0.08 per GB-month | $2.40 |
| One public IPv4 address | $0.005 per hour | $3.65 |
| Dump storage, under 5 GB S3 Standard | $0.023 per GB-month | under $0.12 |
| One 30 GB EBS snapshot | $0.05 per GB-month | $1.50 |
| Two Secrets Manager secrets | $0.40 per secret-month | $0.80 |
| Total, recommended option A | | about $21 |

`t4g.medium` at $0.0336 per hour is $24.53 for compute. With 50 GB gp3 ($4.00), the same IP, dumps, a 50 GB snapshot ($2.50), and secrets, option B is about $36 per month. `t3.small` is the x86 fallback for option A.

The lab AWS budget target named for this proposal is about $200 per month. About $21 fits that target if the rest of the account stays near current spend. Cost Explorer was not read, so current monthly AWS spend is unknown. Data transfer for Auth is small and is left out of the table. SMTP stays on the current mail provider and is not an AWS line.

Option D can be cheaper than an always-on VM, because Access or Cognito does not need a lab-managed Postgres host. That saving comes with a login rewrite, so it is a decision, and the first EC2 estimate stays on option A.

### Tradeoffs and risks

Self-hosting makes the lab responsible for OS patches, GoTrue updates, certificate renewal, disk, and Auth security releases. Hosted Supabase does that today. A missed Auth update is the main new risk.

A single instance is a single failure domain. Nightly dumps and snapshots limit data loss. They do not keep login up during an instance failure. A second instance is out of scope for the first version.

The browser will call a lab AWS hostname. University networks that allow `supabase.co` still need to allow the new host. The hosted project is in Canada (`ca-central-1`). The new host is in Ohio (`us-east-2`).

If the domain hook is missing after restore, signup is open to any email, because the publishable key is public. The cutover checklist has to repeat the hook test from the signup runbook, including a direct `POST /auth/v1/signup` with a disallowed address.

Caddy has to present the same `/auth/v1` paths that `supabase-js` calls today. A path mismatch would break login even if GoTrue itself is healthy.

ARM images or binaries must exist for GoTrue and Postgres. If one build is x86 only, use `t3.small`.

Option C or D would drop the GoTrue hash restore path. Five users can reset passwords, and the rewrite is still larger than option A.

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

auth_ec2/                  later: GoTrue unit or Compose file, Caddyfile, hook SQL, backup script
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
| GoTrue `auth` schema | Postgres on the EC2 instance, reused | Users, identities, sessions, refresh tokens. Leave the schema to GoTrue migrations. Live source counts: 5 users, 5 identities. |
| `public.hook_restrict_signup_by_email_domain` | SQL on that Postgres, reused from the signup runbook | Domain gate on Before User Created. |
| `NEXT_PUBLIC_SUPABASE_URL` | Secrets Manager, reused name | New Auth base URL. |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Secrets Manager, reused name | New publishable key. |
| `SUPABASE_URL` | API process, reused | Same URL, used to build the JWKS path in `backend/auth.py`. |
| Instance secret JSON | New Secrets Manager secret | Database password, secret API key, JWT keys, SMTP password. |

No new application tables. Query results stay on the current Athena and Gmail path.

`backend/auth.py` keeps `ALGORITHMS = ["ES256"]` and `AUDIENCE = "authenticated"` if the new Auth host issues the same token shape. The implementation plan should capture one staging token and confirm `email`, `aud`, and `alg` before cutover.

## Steps

### Step 1: Confirm the decisions

Mark answers the numbered decisions below. The implementation plan starts only after that.

### Step 2: Provision the instance, GoTrue, and Postgres

Terraform creates the instance, disk, IP, role, and backup bucket. The host starts Postgres, GoTrue, and Caddy. ES256 keys are generated. SMTP, the hook, OTP, and URLs are set to match current behavior.

### Step 3: Copy users and prove the flows

A dump of hosted `auth.users` and `auth.identities` is restored. Signup, OTP, login, invite, JWKS verify, and `/query` are checked on a staging UI pointed at the new host.

### Step 4: Cut over secrets and redeploy

Secrets Manager fields change. The UI is rebuilt so the browser calls the new host. The API container restarts and reads the new JWKS URL. Hosted Supabase stays available for rollback.

### Step 5: Watch backups and alarms, then retire hosted Auth

Nightly dumps and snapshots run. After the agreed rollback window, the hosted project can be paused. Pausing is a separate confirmation, because it ends cheap rollback.

## Expected results

After a successful cutover, a person with an allowed Northwestern email can sign up, enter the 6-digit code, sign in, and submit `/query`, and the API accepts the new ES256 token. A disallowed email is rejected by the hook. Invite links still land on `/set-password`. Storage, Realtime, and Edge Functions stay unused.

Measured live: the project has 5 Auth users, zero app tables, zero Storage objects, and zero Edge Functions. Hosted Auth is GoTrue `v2.200.0` with one ES256 JWKS key. Micro compute for the hosted project was $9.68 in the Nov 21 to Dec 20, 2026 window. The AWS account has zero EC2 instances.

Estimated monthly AWS cost for option A is about $21, from Price List rates times 730 hours, plus disk, IP, backups, and secrets. The $21 figure is an estimate. The lab has not yet run GoTrue and Postgres on `t4g.small`.

## Decisions to confirm

1. **Use GoTrue plus Postgres on EC2 (option A).** Option A keeps `@supabase/ssr` and password hashes for the five current users. Option B adds Studio and more containers. Option C or D is a login rewrite.
2. **Start option A on `t4g.small` with 30 GB gp3 in `us-east-2`.** Move to `t4g.medium` only if a soak test shows memory pressure. Use `t3.small` if an ARM build is missing. If option B is chosen, start on `t4g.medium` with 50 GB gp3.
3. **Skip Studio on the first version, and invite users through the Auth admin API or a short operator script.** Adding Studio is the alternative, and it pushes the host toward option B.
4. **Put dumps in a new S3 bucket with 30-day expiry, plus 7 days of EBS snapshots.** Using the warehouse bucket is the alternative, and it mixes Auth dumps with ingestion data.
5. **Give the Auth host a lab DNS name and a public TLS certificate, and leave Auth off Cloudflare Access.** Putting Access in front of Auth would block `supabase-js` in the browser unless every Auth request carried an Access token.
6. **Reuse secret `lab-data-integrations-supabase-public` for the URL and publishable key, and add one private secret for the instance.** Renaming the public secret is the alternative, and it would touch every current reader.
7. **Move password hashes by restoring `auth.users` and `auth.identities`, and accept that everyone signs in again because JWT keys change.** Forcing a password reset for every user is the alternative, and it is simpler if the dump is messy. Five users make a reset feasible.
8. **Keep the hosted project running for 14 days after cutover.** A shorter window saves the $9.68 Micro compute line. A longer window makes rollback easier if someone signs up in the first weeks.
9. **Reuse the current SMTP provider from the signup runbook (Resend or Gmail).** The implementation needs to know which one is live, because the public Auth settings did not return dashboard SMTP fields.
10. **Leave RDS, a second instance, Realtime, Storage, Cognito, and an Access-only login off the first version.** Access-only or Cognito can replace hosted Auth later, and either path rewrites the UI and `backend/auth.py`.
