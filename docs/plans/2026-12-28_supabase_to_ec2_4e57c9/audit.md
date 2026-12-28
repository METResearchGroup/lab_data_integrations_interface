# Audit: current Supabase use in lab data integrations

The lab data integrations interface currently runs hosted Supabase for sign-in, and this audit lists the files that depend on that project. The matching proposal is `proposal.md` in this folder. Production code and infrastructure stayed unchanged.

The hosted project URL and keys stay out of git. They live in AWS Secrets Manager secret `lab-data-integrations-supabase-public` in `us-east-2`. Public HTTP checks used that secret and printed only status codes, setting names, and public metadata. A later org inspection, supplied as verified live findings, filled in catalog, row counts, and billing.

## What Supabase is used for

The interface uses hosted Supabase as an authentication service. The UI signs people in, stores the session in cookies, and sends the access token to the API. The API checks that token and reads the email so it can mail query results.

Bluesky, Reddit, and Twitter records stay in S3, Glue, Athena, and DynamoDB. Query results are mailed from Gmail. The UI and API do not read an application table through PostgREST.

## Live project

The active LDI project is `lab_data_integrations_interface`, ref `ryjtyyrtbnjjfxnssxjc`, in org `mark-torres10's Org` on the Pro plan. The project region is `ca-central-1`. Postgres is 17.6. Status is `ACTIVE_HEALTHY`.

### Org inspection, verified live findings

| Check | Result |
| --- | --- |
| `public` or custom app tables | Zero. |
| Edge Functions | Zero. |
| Storage buckets or objects | Zero. |
| Realtime subscriptions | Zero. |
| Development branches | Zero. |
| Live data | Only `auth.*`. |

| Auth table | Rows |
| --- | --- |
| `auth.users` | 5 |
| `auth.identities` | 5 |
| `auth.sessions` | 4 |
| `auth.refresh_tokens` | 11 |
| `auth.mfa_amr_claims` | 5 |
| `auth.flow_state` | 4 |

The only live data is Auth data for five users. `auth.mfa_amr_claims` has one row per user. The UI has no MFA enrollment screen, and public Auth settings have passkeys off, so those five rows are recorded as present without treating MFA as a product feature the app exposes.

Billing for Nov 21 to Dec 20, 2026: egress was 0.00001 GB ($0.00). Micro compute was billed 720 hours ($9.68 per month) because the project stays active as an always-on Postgres Micro VM. The org Pro plan fee is separate from that project compute line, and this audit did not read the full org invoice.

### Public HTTP checks on 2026-12-28

The public checks used the project URL and the publishable key. A secret API key was not used for those HTTP checks.

| Check | Result |
| --- | --- |
| Auth health `GET /auth/v1/health` | HTTP 200. Body names GoTrue `v2.200.0`. |
| JWKS `GET /auth/v1/.well-known/jwks.json` | HTTP 200. One key. `alg` is `ES256`, `kty` is `EC`, `crv` is `P-256`, `use` is `sig`. |
| Auth settings `GET /auth/v1/settings` | HTTP 200. `disable_signup` is false. `mailer_autoconfirm` is false. Email provider is on. Phone, anonymous users, SAML, passkeys, and social providers are off. |
| Storage `GET /storage/v1/bucket` | HTTP 200. Zero buckets. |
| Edge Functions `GET /functions/v1/` | HTTP 404. No function at that path. |
| GraphQL `POST /graphql/v1` | HTTP 200 with error text that `pg_graphql` is not enabled. |
| REST OpenAPI `GET /rest/v1/` | HTTP 401. The project requires a secret API key for that endpoint. |
| `public.users` and `public.profiles` | HTTP 404. Neither table is in the PostgREST schema cache. |
| Signup hook RPC with the publishable key | HTTP 401. Postgres code `42501`, message `permission denied for function hook_restrict_signup_by_email_domain`. |

The hook result shows that `public.hook_restrict_signup_by_email_domain` exists on the live project, and that the publishable role cannot execute it. The grant in `docs/runbooks/HOW_TO_ENABLE_SELF_SERVE_SIGNUP.md` matches the live denial. The function body was not read from the live database.

Signup is allowed, and email confirmation is required, which matches the self-serve signup runbook. The live SMTP host, email templates, OTP length, Site URL, and whether the Before User Created hook is attached are dashboard settings. The public Auth settings endpoint does not return those fields. The runbooks say the confirm-signup template must send `{{ .Token }}` as a 6-digit code, OTP expiry is 3600 seconds, and custom SMTP is required because the built-in sender only mails project team members.

Password hashes were not copied into this audit. Invite state was not listed.

## Database objects

The repository has no `.sql` migration files and no Terraform for Supabase. Schema that the product depends on is either GoTrue's own `auth` schema on the hosted project, or SQL that lives only in runbooks.

### Objects the product depends on

| Object | Where it lives | Role |
| --- | --- | --- |
| GoTrue `auth` schema, including users, identities, sessions, and refresh tokens | Hosted Postgres 17.6, managed by Supabase Auth | Accounts, password hashes, email confirmation, invites. Live row counts are in the table above. |
| `public.hook_restrict_signup_by_email_domain(event jsonb)` | Documented in `docs/runbooks/HOW_TO_ENABLE_SELF_SERVE_SIGNUP.md`. Live RPC exists, as measured above. | Before User Created hook. Allows `@kellogg.northwestern.edu`, `@u.northwestern.edu`, and `@northwestern.edu`, plus one extra allow-list address written in the runbook. |
| Auth hook attachment "Before User Created" | Dashboard, Authentication, Hooks | Calls the SQL function on signup. Without the hook, `POST /auth/v1/signup` is public because the publishable key ships in the browser. |

### Objects the repository and the live project do not have

There are no application tables, views, indexes, triggers, or row-level security policies in git. There is no `supabase/` folder, no seed file, and no checked-in PostgREST config. The org inspection found zero `public` or custom app tables, zero Edge Functions, zero Storage buckets or objects, zero Realtime subscriptions, and zero development branches.

`pg_graphql` is not enabled, as measured on the public GraphQL path.

## Auth flows

### Self-serve signup

`ui/src/app/signup/page.tsx` and `ui/src/components/SignupForm.tsx` call `supabase.auth.signUp` with email and password. `ui/src/lib/validation.ts` checks the domain in the browser. The browser check is only for the form. The SQL hook is the real gate.

After signup, the form asks for a 6-digit code and calls `supabase.auth.verifyOtp` with `type: "email"`. Resend uses `supabase.auth.resend` with `type: "signup"`. Allowed domains are listed in `ui/src/lib/constants.ts` and must match the hook.

### Sign-in, session, and sign-out

`ui/src/components/LoginForm.tsx` calls `signInWithPassword`. `@supabase/ssr` stores the session in cookies. `ui/src/proxy.ts` refreshes the session on each request and redirects signed-out visitors to `/login`, except `/login`, `/signup`, and `/auth/confirm`. `ui/src/app/(protected)/layout.tsx` calls `getUser()`, which checks the JWT with Supabase, and is the check the layout treats as authoritative.

`ui/src/components/SignOutButton.tsx` calls `signOut`.

### Invites and password set

`docs/runbooks/HOW_TO_ADD_A_USER.md` invites from the dashboard. The invite email links to `/auth/confirm?token_hash=...&type=invite`. `ui/src/app/auth/confirm/route.ts` calls `verifyOtp` with that token hash, then redirects to `/set-password`. `ui/src/components/SetPasswordForm.tsx` calls `updateUser({ password })`.

### API token check

`ui/src/lib/api.ts` reads `session.access_token` and sends `Authorization: Bearer ...` to `POST /query`. `backend/auth.py` builds a JWKS URL from `SUPABASE_URL` as `{SUPABASE_URL}/auth/v1/.well-known/jwks.json`, verifies ES256, requires audience `authenticated`, and returns the email claim. `backend/routes/query.py` uses that email for rate limiting and for mailing results. The setup has no `SUPABASE_JWT_SECRET`. `docs/runbooks/HOW_TO_ADD_SUPABASE_AUTH.md` records that the project uses ECC P-256 keys. The live JWKS check matches the runbook.

`tests/backend/test_auth.py` signs tokens with a local P-256 key and stubs the JWKS client. The tests do not call the hosted project.

### Cloudflare Access

Cloudflare Access is a separate gate in front of the preview UI and API hosts. `cloudflare/access/apply_preview_access.py` allows `@northwestern.edu`, `@u.northwestern.edu`, `@kellogg.northwestern.edu`, and one Gmail address, with a one-time PIN. `/health` and `/query` skip Access. `/query` still requires the Supabase bearer token.

`docs/runbooks/HOW_TO_DEPLOY_TO_CLOUDFLARE.md` says Access is not enabled on the account yet, because the Access apps API returned HTTP 403 `access.api.error.not_enabled`. Access does not replace Supabase Auth. The browser still talks to Supabase for login, and the API still verifies the Supabase JWT. Access also does not give `/query` a password account, a 6-digit signup code, or an invite link.

### Custom SMTP and email

Signup codes and invites go out through Supabase Auth mail. The runbook requires custom SMTP, with Resend or a Gmail app password, sender name `Kellogg Lab Data`. Query-result mail is a different path. `backend/agentic_search/mail.py` uses Secrets Manager `lab-data-integrations-gmail`. Moving Auth off hosted Supabase leaves result mail unchanged, and the new Auth host still needs an SMTP sender.

## Edge Functions, Storage, Realtime, cron, webhooks

The repository has no Supabase Edge Function source, no Storage upload code, no Realtime subscription, no `pg_cron` job, and no Auth webhook handler. The org inspection found zero Edge Functions, zero Storage buckets or objects, and zero Realtime subscriptions. The product does not call those APIs.

## Code, config, and secret touchpoints

### UI

| Path | What it does with Supabase |
| --- | --- |
| `ui/src/lib/supabase/env.ts` | Reads `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`. |
| `ui/src/lib/supabase/client.ts` | Browser client via `createBrowserClient`. |
| `ui/src/lib/supabase/server.ts` | Server client via `createServerClient` and cookies. |
| `ui/src/proxy.ts` | Session refresh and login redirect. |
| `ui/src/app/(protected)/layout.tsx` | `getUser()` gate. |
| `ui/src/app/(protected)/page.tsx` | Reads `user.email` for the query console. |
| `ui/src/app/login/page.tsx` | Redirects a signed-in visitor away from login. |
| `ui/src/app/signup/page.tsx` | Same for signup. |
| `ui/src/app/set-password/page.tsx` | Requires a session before showing the form. |
| `ui/src/app/auth/confirm/route.ts` | Invite and recovery token exchange. |
| `ui/src/components/LoginForm.tsx` | Password sign-in. |
| `ui/src/components/SignupForm.tsx` | Sign-up, OTP verify, resend. |
| `ui/src/components/SetPasswordForm.tsx` | Sets password after invite. |
| `ui/src/components/SignOutButton.tsx` | Sign-out. |
| `ui/src/lib/api.ts` | Forwards the access token to `/query`. |
| `ui/src/lib/validation.ts` | Browser domain check. Comment says the hook is the real gate. |
| `ui/src/lib/constants.ts` | Allowed email domains. |
| `ui/package.json` | `@supabase/ssr` `^0.12.3`, `@supabase/supabase-js` `^2.110.8`. |
| `ui/cloudflare.config.ts` | Publishes the two `NEXT_PUBLIC_SUPABASE_*` names as Worker text bindings. |
| `ui/scripts/require-public-env.mjs` | Loads those names from Secrets Manager at UI deploy. Refuses a host that is not `*.supabase.co`. |
| `ui/.env.local.example` | Local template for the two public names. |

### API and shared Python

| Path | What it does with Supabase |
| --- | --- |
| `backend/auth.py` | JWKS fetch and ES256 verify. Env var `SUPABASE_URL`. |
| `backend/routes/query.py` | Depends on `current_user_email`. |
| `backend/main.py` | Calls `fill_unset_secrets()` at startup. |
| `lib/aws/secrets_env.py` | Maps `SUPABASE_URL` to secret `lab-data-integrations-supabase-public`, field `NEXT_PUBLIC_SUPABASE_URL`. Accepts the value only when the host ends with `.supabase.co`. |
| `pyproject.toml` | `pyjwt[crypto]>=2.13.0` for ES256. |
| `tests/backend/test_auth.py` | Local ES256 tests. |
| `cloudflare/backend/src/index.ts` | Leaves `SUPABASE_URL` off the forwarded Worker env. The container reads it from Secrets Manager. Comment notes internet egress because the API calls Supabase, among other hosts. |
| `cloudflare/backend/.dev.vars.example` | Local placeholder `SUPABASE_URL=`. |
| `.env.example` | Local `SUPABASE_URL`. |

### Scripts and Cloudflare Access

| Path | What it does with Supabase |
| --- | --- |
| `scripts/set_api_supabase_url.py` | Checks the Secrets Manager URL field. Refuses a host that is not `*.supabase.co`. Leaves the URL off the Worker. |
| `scripts/cloudflare_smoke.py` | Optional signed-in `/query` using `SUPABASE_TEST_EMAIL` and `SUPABASE_TEST_PASSWORD`, password grant against `/auth/v1/token`. |
| `cloudflare/access/apply_preview_access.py` | Access allow list. Comment says Supabase still checks the bearer token on `/query`. |

### Docs

| Path | Role |
| --- | --- |
| `docs/runbooks/HOW_TO_ADD_SUPABASE_AUTH.md` | Project URL, publishable key, JWKS, ES256. |
| `docs/runbooks/HOW_TO_ENABLE_SELF_SERVE_SIGNUP.md` | Domain hook SQL, SMTP, OTP template, signup settings. |
| `docs/runbooks/HOW_TO_ADD_A_USER.md` | Dashboard invites. |
| `docs/runbooks/HOW_TO_DEPLOY_TO_CLOUDFLARE.md` | Secret names, Worker bindings, smoke checks. |
| `docs/runbooks/HOW_TO_ENABLE_DDOS_PROTECTION.md` | `/query` requires a Supabase bearer token. |
| `strategy_planning/2026-05-06_deployment_spec.md` | Early note that Supabase Auth would be easy to add. |

### Secrets and environment variables

| Name | Where it is stored | Who reads it |
| --- | --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Secrets Manager `lab-data-integrations-supabase-public` | UI build, UI Worker, and, copied to `SUPABASE_URL`, the API. |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Same secret | UI build and UI Worker. Smoke test password grant. |
| `SUPABASE_URL` | Process env, or filled from the URL field above | `backend/auth.py`. |
| `SUPABASE_TEST_EMAIL`, `SUPABASE_TEST_PASSWORD` | Operator environment for smoke tests. Not stored in git. | `scripts/cloudflare_smoke.py`. |

The public secret currently has exactly those two JSON fields. There is no Secrets Manager secret in the account list for a Supabase secret API key, SMTP password, or JWT signing key. SMTP credentials, if they exist, are in the Supabase dashboard.

Account `517478598677` in `us-east-2` currently has zero EC2 instances and zero RDS instances. Existing S3 buckets include `lab-data-integrations-interface` and the Terraform state buckets. There is no auth-backup bucket.

## What a move to EC2 has to replace

A replacement has to keep email signup with the domain hook, 6-digit email OTP, password sign-in, invite links, cookie sessions, and a bearer token that `POST /query` can check for an email. Custom SMTP also has to stay. Storage, Realtime, Edge Functions, and an application schema can stay unused, because the live project and the product do not use them.

The live Auth set is small: 5 users, 5 identities, 4 sessions, 11 refresh tokens, 5 `mfa_amr_claims` rows, and 4 `flow_state` rows. A cutover can copy users and identities, drop in-flight `flow_state`, and ask people to sign in again.

The host checks in `lib/aws/secrets_env.py`, `scripts/set_api_supabase_url.py`, and `ui/scripts/require-public-env.mjs` currently require a `supabase.co` host. Any new Auth URL will fail those checks until they change.

The public APIs used here do not export the live JWT signing private key. A cutover should assume new signing keys, which means current sessions stop working and people sign in again. Password hashes can still move if the `auth` schema is restored onto a compatible GoTrue.

Because the live workload is five Auth users and almost no egress, a later proposal can compare self-hosted GoTrue on EC2 with a smaller Auth service on EC2, and with Cloudflare Access or another AWS identity service. The current clients still speak Supabase Auth HTTP, so any replacement that leaves that API has to rewrite the UI session code and `backend/auth.py`.
