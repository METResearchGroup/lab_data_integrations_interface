# How large the lab data system is

Brief for John Johnson, Senior IT Director for Research Support at Kellogg. Mark Torres and William Brady are meeting IT to ask whether Kellogg IT can provide compute or storage, or take over operations, so more of Mark's time can go to research. The notes below are for that conversation. Measurement time is 1 December 2026, about 02:20 UTC, in AWS account 517478598677, region us-east-2, unless a row says otherwise.

## Executive summary

The system copies public Bluesky posts, likes, reposts, and follows into one AWS account, and it lets a signed-in researcher ask a question in ordinary English. Collection has been continuous since about 1 August 2026, and it is still running. Historical records go back to 17 November 2022 because a separate backfill copied older accounts. The copy is still growing, by about 29 million records a day over the seven days from 24 to 30 November.

| Item | Number | How it was obtained | As of |
| --- | --- | --- | --- |
| Main bucket, `lab-data-integrations-interface` | 1.36 TiB, 38,889 objects | CloudWatch `BucketSizeBytes` and `NumberOfObjects`, daily average, us-east-2 | 29 November 2026 (S3 metrics lag by about two days) |
| Curated tables (posts, likes, reposts, follows) | 10.19 billion records in data files, 1.07 TiB of table files | Latest Iceberg snapshot summary, and the same totals from Athena partition metadata (under 1 MB scanned per query) | 1 December 2026, 02:14 UTC |
| Landing files not yet expired | 278 GiB, 4,524 objects | S3 `ListObjectsV2` size sum on `landing/bluesky/backfill/` | 1 December 2026 |
| Date range of records | 17 November 2022 through 1 December 2026 | Athena `min` and `max` on Iceberg partition metadata | 1 December 2026 |
| Current daily intake | 29.2 million records a day, about 3.2 GiB of new table files a day | Daily average of Iceberg partition `record_count` and `total_size` for the seven days 24 to 30 November (the seven-day totals are about 204 million records and 22.5 GiB) | 1 December 2026 |
| Net bucket growth | about 1.7 to 2.1 GiB per day | Change and linear fit of the 12 CloudWatch daily bucket sizes from 17 to 29 November | 29 November 2026 |
| Size in 6 months, if that net growth continues and backfill stays idle | about 1.7 TiB | Estimate from the 1.36 TiB baseline and 1.7 to 2.1 GiB per day | Projection from 1 December 2026 |
| Size in 12 months, on the same assumption | about 2.0 TiB to 2.1 TiB | Same estimate. At 1.7 GiB per day the line is near 2.0 TiB. At 2.1 GiB per day it is near 2.1 TiB | Projection from 1 December 2026 |
| Accounts copied by backfill | 353,375 done, out of 354,000 tracked | DynamoDB item count and a count by status on `bluesky_backfill_dids` (529 read units) | 1 December 2026 |
| AWS account bill | $214.58 in November | Cost Explorer unblended cost, whole account | November 2026 |
| Athena, the main variable cost | $124.41 in November, almost all on 1, 2, and 8 November | Cost Explorer, matched to CloudWatch `ProcessedBytes` on the backfill workgroup (25.5 TiB that month) | November 2026 |
| Quiet days on the shared account | about $2.70 to $3.00 per day | Cost Explorer daily totals, 26 to 30 November | November 2026 |

The earlier figure of roughly $500 to $1,000 a month was a planning estimate from before the cost fixes. It is not what the account billed in November. The $200 a month lab budget is also from the meeting notes, not from the bill. November's $215 account total includes other lab projects in the same account. The part that belongs to this system is mostly Athena during historical merges, plus on the order of $30 a month of storage for this bucket.

A few items are not in AWS and were not measured here. Cloudflare hosts the website, the API, and the always-on collector. A deploy note in the repo estimates about $35 to $60 a month for that collector. Supabase (login), Grafana (dashboards), OpenAI (turning English into SQL), and Gmail (sending result files) are separate bills. Mark should add those if IT wants a full vendor total.

## What the system is

Researchers at Kellogg and Northwestern use a website to ask questions about public Bluesky activity. The website turns the question into a SQL query, runs that query over the stored tables with Amazon Athena, which is AWS's SQL service for files in S3, and emails the person a download link. The link expires after 24 hours. There is no separate vector or embedding index. Search is SQL, including keyword filters on post text.

The work splits across a live collector, a backfill job, scheduled maintenance, and the website plus API.

The live collector reads Bluesky's public Jetstream feed at `wss://jetstream2.us-east.bsky.network/subscribe`. It keeps posts, likes, reposts, and follows whose timestamps are on or after 1 August 2026. It writes them to tables in S3. One Cloudflare container runs this collector all the time. A cursor in DynamoDB shows it was current at 1 December 2026, 02:14 UTC, so collection was running at measurement time.

The backfill copies older history. It asks Bluesky's relay for account identifiers, stores them in DynamoDB, fetches each account's public repository, and writes temporary Parquet files under `landing/bluesky/backfill/`. A weekly job then copies those files into the same four tables. The historical window in code is 17 November 2022 through 7 August 2026.

Scheduled maintenance compacts small files, removes duplicate rows inside a recent window, and drops old table snapshots. The maintenance jobs are AWS Step Functions on a clock. They run as batch work, and none of them stay on as a server.

The website is a Cloudflare Worker. The API and the collector are Cloudflare containers on the same account. Glue, which is AWS's table catalog, lists the four curated tables in database `bluesky_raw` and the temporary landing files in database `bluesky_backfill_landing`. Athena uses that catalog. The API sleeps after 30 minutes with no traffic. Login is Supabase. People can sign themselves up if the email is `@kellogg.northwestern.edu`, `@u.northwestern.edu`, or `@northwestern.edu`. The preview site is `https://ldi-ui-preview.mind-technology-lab.workers.dev`. The API is `https://ldi-api-preview.mind-technology-lab.workers.dev`. Cloudflare Access, which would put a second login wall in front of those hosts, is described in the deploy runbook and is not turned on.

The code, the Terraform, and the runbooks are in one git repo, `METResearchGroup/lab_data_integrations_interface`. Older Bluesky collection code lives in `METResearchGroup/bluesky-research`. The Cloudflare layout follows `METResearchGroup/mind_technology_lab_experiments`. AWS is the system of record for the tables. Cloudflare does not store the dataset.

The people using it, from the meeting notes and from GitHub issues in this repo, are Northwestern researchers who sign themselves up, plus named research users. Daniel has used it for time-sensitive samples of critical posts about Democratic candidates (issue 201, September 2026). Nick Ornstein has used it for follow-graph questions (issues 275 and 286, October 2026). Tony is a name from the meeting notes for this IT conversation. The git repo has no issue or document that describes Tony's queries, so Mark should add one sentence if Tony's work should be mentioned in the room. The count of Supabase accounts was not measured.

Stanley Du did a large part of the early build, including the backfill scale-up in late October. The meeting notes say he has since left.

## How much data is stored

Almost all of the bytes for this system are in one bucket, `lab-data-integrations-interface`. The curated tables use Apache Iceberg, so each table is a set of files in S3 plus metadata that records the current snapshot.

| Prefix | What it is | Size | Method |
| --- | --- | --- | --- |
| `bluesky/raw/likes/` | Curated likes table | 771 GiB, 7.27 billion data-file records | Iceberg snapshot `total-files-size` and `total-records` |
| `bluesky/raw/posts/` | Curated posts table | 165 GiB, 1.20 billion records | Same |
| `bluesky/raw/reposts/` | Curated reposts table | 117 GiB, 1.13 billion records | Same |
| `bluesky/raw/follows/` | Curated follows table | 42 GiB, 585 million records | Same |
| `landing/bluesky/backfill/` | Temporary backfill files, split across the same four record types (likes 202 GiB, posts 35 GiB, reposts 30 GiB, follows 10 GiB) | 278 GiB, 4,524 objects | Full prefix listing |
| `dead_letter/bluesky/raw/` | Batches the live collector could not commit | 586 MiB, 75 objects | Full prefix listing |

The four curated tables sum to 1.07 TiB and 10.19 billion records. The bucket's CloudWatch size on 29 November was 1.36 TiB. The gap of roughly 0.02 TiB after adding the 278 GiB of landing files is metadata, Athena scratch output, and any other small prefixes. Landing files are a second copy. A lifecycle rule deletes them 30 days after they are written, and the weekly merge is supposed to copy them into the curated tables first. The merge cursor was `2026-11-28`, which matches a weekly job that has already copied landing data through that day.

Other buckets in the same account are not this system. The next largest is `bluesky-research` at 0.46 TiB on 29 November. Mirrorview experimental artifacts are 0.02 TiB. Several jsPsych, SageMaker, and teaching buckets are each well under 0.01 TiB. Account-wide S3 standard storage that day was about 1.85 TiB. The main bucket was 74 percent of those bytes. November S3 storage charges for the whole account were $43.57, so storage for `lab-data-integrations-interface` is about $32 that month if the price is proportional to bytes. The $32 figure is an estimate from the measured share. Cost Explorer does not split storage by bucket.

### Growth, and the 6 and 12 month outlook

From 17 November through 29 November the bucket moved from 1.341 TiB to 1.361 TiB. The change is a net gain of 20 GiB in 12 days, or 1.7 GiB per day. A straight-line fit of the daily points is 2.1 GiB per day. Object counts fell on 21 November and 28 November, which are the days after the Saturday compaction jobs, so the net rate already includes space those jobs give back.

Over the seven complete days 24 to 30 November, new table files averaged 3.22 GiB per day before compaction reclaimed anything. The daily average is the logical intake before compaction. The bucket grew more slowly than that because compaction rewrites files and old copies are removed.

If net growth stays near 2 GiB per day, and nobody starts another large backfill, the bucket is about 1.7 TiB in six months and about 2.0 to 2.1 TiB in twelve months. If compaction stopped reclaiming space and files piled up at 3.2 GiB per day, the same horizons are about 1.9 TiB and about 2.5 TiB. Both are estimates from the November rates above.

Landing expiry can also drop the bucket. If backfill stays idle, up to 278 GiB of landing files can disappear over the following 30 days because they are past, or will pass, the 30 day lifecycle. Some of that drop may already have happened between the 29 November storage metric and 1 December. The projections above start from 1.36 TiB and do not subtract that one-time drop, so the near-term size can come in lower than the line.

A further backfill does not multiply the live feed. The live feed is already the whole public network, from 1 August 2026 forward. More backfill only adds older history for accounts that are not in the 353,375 already marked done. The 353,375 finished accounts account for the 6.83 billion records dated before 1 August 2026, stored in about 716 GiB of table files. Another 150,000 accounts, if they matched that average, would add on the order of 300 GiB and about 2.9 billion historical records. The 300 GiB figure is an estimate from the average, not a measurement of the accounts that remain. The relay listing stopped on 28 October 2026, and the measurement pass did not sample the remaining accounts.

## How many records

There is no separate users table. Every row carries the account identifier Bluesky calls a DID. The four tables are the dataset.

| Table | Records in current data files | Of which, dated before 1 August 2026 | Of which, dated 1 August 2026 or later | Position-delete entries | Per day, 24 to 30 November |
| --- | --- | --- | --- | --- | --- |
| Likes | 7,274,958,725 | 4,914,682,235 | 2,360,276,490 | 9,020,186 | 20.7 million, 2.26 GiB |
| Posts | 1,198,309,489 | 804,756,930 | 393,552,559 | 2,243,084 | 3.36 million, 0.50 GiB |
| Reposts | 1,128,018,863 | 750,415,909 | 377,602,954 | 2,196,509 | 3.07 million, 0.32 GiB |
| Follows | 584,827,151 | 356,558,300 | 228,268,851 | 616,732,279 | 2.06 million, 0.14 GiB |
| Total | 10,186,114,228 | 6,826,413,374 | 3,359,700,854 |  | 29.2 million, 3.22 GiB |

The record counts are measured twice, and the two methods agree to the row. One method is the Iceberg snapshot summary (`total-records`). The other is `sum(record_count)` on the Athena partition metadata tables. Each of those metadata queries scanned 0.7 to 1.0 MB. They were not full scans of the data.

For posts, likes, and reposts, delete entries are under 0.2 percent of data-file records, so the live row count is very close to the numbers above. For follows, delete entries (617 million) are larger than data-file records (585 million). Many of those entries are leftovers from compaction, and subtracting them would not give a real row count. The live follow count was not measured, because a count that applies the deletes would read the follow files (about 42 GiB). Treat 585 million as the size of the follow files, not as a cleaned row count.

Partitions run from 17 November 2022 through 1 December 2026. Likes also has a partition dated 2 December 2026, which is ahead of the measurement clock, so a small number of like records carry a future timestamp.

The daily rates above count records by the date on the event. For late November they are the live feed, because backfill does not write events dated in late November. An earlier measured sample, from an Athena count stored in `experiments/perspective_api_labeling_2026_08_11/RESULTS.md`, found 3.12 million posts on 9 August 2026 and 3.46 million posts on 10 August 2026. The late November post rate, 3.36 million a day, is in that same band. A 10 minute capture on 23 July 2026, stored under `experimentation/iceberg/`, saw about 220 rows a second across all four types, which extrapolates to about 19 million rows a day. The system is faster than that now. The July figure is a short sample, and the November week is the better current rate.

### Backfill against the 250,000 account target

Issue 280, opened 30 October 2026, records a Slack conversation with Stanley from 28 and 29 October. At that time about 120,000 accounts had been copied, described there as roughly 3 billion rows, and about 220,000 more accounts had just been queued. The near-term target in that issue was 250,000 accounts, then a reassessment. The issue leaves 500,000 accounts as an open question of time and cost. It does not record a completed evaluation of 500,000 accounts. If "500,000 evaluated" means something else, Mark should correct it before the meeting.

Backfill status counts on 1 December 2026 show 353,375 accounts done, which is above the 250,000 account target in issue 280.

| Status | Accounts |
| --- | --- |
| Done | 353,375 |
| Queued in DynamoDB, but not waiting on the queue | 279 |
| Failed | 182 |
| Dead-lettered after repeated failures | 157 |
| Too large (repository over 1 GiB, set aside on purpose) | 7 |
| Discovered and not yet queued | 0 |

The sum is 354,000, which matches the table's item count. The SQS queue `bluesky-backfill-dids` and its dead-letter queue both had zero visible, in-flight, and delayed messages. The 279 rows still marked queued are not actively being fetched. The relay cursor was last updated on 28 October 2026, so discovery of further accounts has been idle since the October scale-up. Issue 280 is still open. Its worry was that the Cloudflare move had stopped processing. The December counts say those queued accounts were later marked done. The measurement pass did not open Grafana, so it does not confirm that backfill dashboards are healthy again.

## What it costs

Cost Explorer for the whole account, unblended, in dollars:

| Month | Account total | Athena | S3 | Notes on the rest |
| --- | --- | --- | --- | --- |
| June 2026 | 164 | under 1 | 12 | Includes $125 of Bedrock model charges, which are not this pipeline |
| July 2026 | 33 | under 1 | 10 | Before the live collector was the main workload |
| August 2026 | 40 | 1 | 12 | Collector era begins |
| September 2026 | 174 | 3 | 20 | Includes about $109 of Bedrock model charges |
| October 2026 | 283 | 6 | 25 | Includes about $204 of Bedrock model charges, plus $7 of WAF |
| November 2026 | 215 | 124 | 54 | No Bedrock model charges. Athena is this pipeline. Cost Explorer still marked November as an estimate, so AWS may revise the month when it finalizes the bill |

November S3 in us-east-2 was $43.57 storage, $5.76 data transfer out, $2.63 of tier-1 requests, and $1.50 of tier-2 requests. Request and transfer charges are account-wide. `lab-data-integrations-interface` is the bucket being written continuously, so most of those request charges are likely from this pipeline, but that split was not measured per bucket.

November Athena charges belong to this pipeline. The only CloudWatch Athena metrics in us-east-2 are for workgroups `bluesky_backfill` and `bluesky_raw_maintenance`. CloudWatch `ProcessedBytes` shows the backfill workgroup processed 25.5 TiB in November, almost all of it on three days. The days were 3.0 TiB on 1 November (about $16 at $5 per TB), 17.1 TiB on 2 November (about $94), and 5.4 TiB on 8 November (about $30). The three days are the weekly historical merge and a large catch-up, not researcher traffic. The same CloudWatch metric shows the maintenance workgroup, which also runs researcher queries, processed 0.25 TiB in the whole month, on the order of $1 to $2.

Other November account charges that are not the dataset are GuardDuty $8.46, Secrets Manager $9.53, CloudWatch $7.57, container-registry storage $3.70, SageMaker $1.77, Config $1.25, and Cost Explorer $1.93. DynamoDB was $1.91. The pipeline uses DynamoDB for the collector cursor, the account list, and the merge cursor. Step Functions state transitions and SQS were under $0.20 combined.

A quiet day at the end of November cost the shared account about $2.70 to $3.00. The day rate already includes GuardDuty, CloudWatch, Secrets Manager, and storage for every bucket. Quote it as the shared account's quiet day, not as the pipeline alone. It also shows that a normal day on the account is a few dollars, not hundreds.

Researcher queries are capped in the application at 10 GB of data read, using a metadata estimate before Athena runs. The cap is in code, not in the maintenance workgroup settings. The backfill workgroup refuses a query that would scan more than 300 GiB. A keyword question reads the posts table for the days the question names, and it reads the text of those posts. The measurement pass did not pull the per-query history, so the typical researcher scan below the 10 GB ceiling is not measured.

Cloudflare, Supabase, Grafana Cloud, OpenAI, and the Gmail sender are outside this bill. The repo's deploy runbook estimates the always-on collector container at about $35 to $60 a month on Cloudflare's standard-1 size, before logs and egress, and it gives a worked example of about $0.30 a month for the API if the API is awake 30 minutes a day. The figures are runbook estimates from the pricing page, not a Cloudflare invoice.

## How it runs, and what a handoff needs

The always-on piece is one collector container. Everything else is either asleep until a person asks a question, or a scheduled batch job. Daily compaction is 03:00 UTC. Saturday jobs deduplicate a 21 day window and compact older months. Sunday jobs expire table snapshots older than about five days, and at 09:00 UTC the weekly merge copies landing files in. Historical compaction is scheduled for 07:00 UTC on the first of the month. No EC2 instances, Lambda functions, or NAT gateways are in the current Terraform for this system. An older stack under `terraform/data_platform/` is recorded in the changelog as destroyed on 30 July 2026. The measurement pass did not open Terraform state to re-check that.

The website has to be reachable from the public internet. Researchers use it from ordinary browsers, and the API accepts a logged-in request from the website. The meeting notes say Northwestern's Quest cluster firewall blocks that kind of external access, which is why hosting the website on Quest does not fit the current shape. The collector also needs a long-lived outbound connection to Bluesky. S3 itself is not public. The bucket blocks public access.

The stored content is public Bluesky activity, including post text and account identifiers. There is no de-identification step. The design note for search says pseudonymization was left out of the first version. Access control is the Supabase login plus the Northwestern email domains above. Each person is limited to one query a minute in the API process. SQL is checked to be read only before it runs. Result files are written to S3 and handed out with a 24 hour link, emailed to the address on the login token.

Nobody is on a formal on-call rotation. Failure mail goes to an SNS topic, `bluesky_raw_maintenance_alarms`, and the topic has no subscribers until someone sets `maintenance_alarm_email` and confirms the subscription. The runbook for that is `docs/runbooks/HOW_TO_ADD_MAINTENANCE_ALARM_EMAIL.md`. Mark should confirm whether that subscription is in place before telling IT that someone already gets paged.

The failures that mattered, at the current size, were operational. A repository over 1 GiB is marked too large and skipped (7 accounts). A repository that fails five receives goes to the dead-letter state (157 accounts). The dead-letter queue had no messages waiting on 1 December, and nothing in the Terraform consumes that queue automatically. The weekly merge can fail on a large month and leave the merge cursor where it stopped. The likes merge failed that way in October 2026 and was fixed in early November. The changelog records one week of likes merge dropping from about 5.47 TiB scanned to about 0.24 TiB after that fix. If a merge stays stalled for more than 30 days, the lifecycle rule can delete landing files that were never copied into the curated tables. A stalled merge past 30 days is the main operational risk.

Grafana dashboards for the collector, the backfill, and the query path are in the repo under each component's `telemetry/dashboards/` directory, and the deploy runbook points them at Grafana Cloud. Secrets are in AWS Secrets Manager in us-east-2. The application loads them through `lib/load_env_vars.py` and `SecretRef`, with Secrets Manager first and environment variables as an override. Names, not values, include `openai-api-key`, `lab-data-integrations-supabase-public`, `lab-data-integrations-gmail`, `lab-data-integrations-interface-grafana-cloud-oltp-header`, `ldi-backfill-trigger-token`, and `cloudflare-api-token`. The Cloudflare workers also hold AWS credentials as worker secrets so the collector can write to S3. Secret values were not printed for this brief.

A handoff of operations would need the following.

- The git repo `METResearchGroup/lab_data_integrations_interface`, including `docs/runbooks/` (deploy, collector, queueing accounts, Iceberg bootstrap, Supabase, signup, alarms, Grafana).
- Terraform in `terraform/bluesky_ingestion_jetstream/` and `terraform/bluesky_backfill_app/`. State is in bucket `lab-data-integrations-interface-tfstate`, region us-east-2. The legacy `terraform/data_platform/` root should not be applied.
- The AWS account, the Cloudflare account that owns `mind-technology-lab.workers.dev`, the Supabase project, the Grafana Cloud stack, and the Gmail sender.
- Someone who can read the Python services and the SQL inside the Step Functions. There is no second operator now that Stanley has left.

## Options to discuss

### University storage or compute, with the lab still operating the system

Quest, or another batch cluster, can run compaction jobs. It does not replace the public website, because the meeting notes say the Quest firewall blocks external access. It also does not replace the collector, which has to stay connected to Bluesky. A university file store could hold 1.36 TiB (about 1.5 TB), and growth of about 60 GiB a month is small for a storage service. The query path would have to move with the files. Today that path is Athena SQL over Iceberg, with a 10 GB cap per researcher query. A file share without a query engine would not serve the website. The tradeoff is a lower AWS bill in exchange for a migration, and the lab would still be the operator.

### Stay on AWS, with a cost subsidy

Staying on AWS is the smallest change, and it does not give Mark the operating time back. The bill to subsidize is not the old $500 to $1,000 estimate. For this pipeline, plan on about $30 a month of S3 storage at the current size, a few dollars of requests and egress, well under a dollar of DynamoDB and queues, and Athena that is about a dollar or two in a quiet month and about $100 in a month that finishes a large historical merge. November was the expensive shape because of three merge days. Cloudflare is extra, on the order of the $35 to $60 runbook estimate, if the collector stays there. The shared account also contains other projects, so a subsidy should name the services or the bucket it covers. Otherwise IT would be paying GuardDuty, Bedrock experiments from earlier months, and the other buckets.

### IT owns and operates the system

IT can take the Terraform, the runbooks, and the accounts listed above. The steady work is small. IT would keep one collector up, let the scheduled jobs run, and look at failed accounts when the counts move. The painful cases are a stalled weekly merge and a collector that stops advancing its cursor. There is no on-call roster to hand over, and the person who ran the backfill scale-up has left. Mark's time moves to research only if a named IT operator actually has the repo, the secrets, and the Cloudflare account. Ownership of the AWS account also means ownership of the other lab buckets unless those are moved first.

A split is workable. IT can host the public site, or cover the AWS storage and Athena bill, while the lab keeps the query tool and the collector. The website runs on Cloudflare, the collector runs on Cloudflare, and the tables live in AWS, so any split should name who runs each part.

## Questions for IT

1. Can Kellogg or Northwestern provide a public host for the website and the API? Quest does not fit that role if its firewall still blocks external access.
2. Is there university object storage that the collector can read and write from outside campus, at 1.36 TiB now (about 1.5 TB) and about 60 GiB of growth a month?
3. If the tables stay on AWS, can IT subsidize the bill, and will that subsidy be this system's S3 and Athena, or the whole shared account 517478598677?
4. The measured November account total was $215, of which $124 was Athena on three historical-merge days, and quiet days were about $3 for the whole account. The older planning range was $500 to $1,000 a month, against a $200 lab budget. Which of those numbers should the rest of the conversation use?
5. If IT operates the system, who is the named person, and what response time is realistic for a collector that should stay up and a weekly merge that can drop landing files after 30 days if it stalls?
6. Is it acceptable, under current research and privacy practice, to store public Bluesky text and account identifiers for Kellogg research, with no de-identification, and with access limited to Northwestern email addresses?
7. Can IT take over the existing secrets in AWS Secrets Manager, plus the Cloudflare, Supabase, Grafana, OpenAI, and Gmail credentials, without also taking the unrelated buckets in the same AWS account?
8. Should researcher access stay as self signup for the three Northwestern email domains, or should it move to a Northwestern login in front of the site?

## What Mark should fill in before the meeting

The storage, record, backfill, and AWS bill figures above were measured.

- The Supabase user count, and one sentence on Tony if his work should be named. Daniel and Nick are documented only by the issues cited above.
- Invoices for Cloudflare, Supabase, Grafana Cloud, OpenAI, and Gmail. The Cloudflare $35 to $60 figure is a runbook estimate.
- Whether `maintenance_alarm_email` has a confirmed subscriber, and who that is.
- What "500,000 evaluated" should mean. Issue 280 treats 500,000 accounts as a future question. The measured done count is 353,375.
- How much of the other work in account 517478598677 Mark wants to mention. The bucket list is in the measurement steps below. Leaving it out would make the $215 November total look like this system alone.
- Optional. The typical researcher query's scan size. The ceiling of 10 GB is in code. The November maintenance workgroup total of 0.25 TiB mixes researcher queries with compaction.

## Steps to remeasure

The steps below are read only. They use the AWS credentials already available to the operator. They do not read application secrets. Application secrets, when a deploy needs them, load through `lib/load_env_vars.py` and `SecretRef`, with Secrets Manager first. Do not print keys, and do not start a Step Functions execution.

1. Confirm the caller is account 517478598677. Run `aws sts get-caller-identity`. Stop if the account is different.
2. Read bucket size and object count for `lab-data-integrations-interface` from CloudWatch in us-east-2, namespace `AWS/S3`, metrics `BucketSizeBytes` (storage type `StandardStorage`) and `NumberOfObjects` (storage type `AllStorageTypes`), period 86400. The metrics for this bucket are in us-east-2, not us-east-1. The latest point lags by about two days.
3. List buckets with `aws s3api list-buckets` and repeat the `BucketSizeBytes` metric for each name, so the account total is not mistaken for this system.
4. For `posts`, `likes`, `reposts`, and `follows`, list `s3://lab-data-integrations-interface/bluesky/raw/<table>/metadata/`, download the highest numbered `*.metadata.json`, and read the current snapshot's `total-records`, `total-files-size`, and `total-position-deletes`.
5. Sum object sizes under `landing/bluesky/backfill/` and `dead_letter/bluesky/raw/` with paginated `ListObjectsV2`. Both prefixes were a few thousand objects on 1 December 2026.
6. In Athena, workgroup `bluesky_raw_maintenance`, database `bluesky_raw`, run metadata queries only. Expect under 1 MB scanned. Do not run `COUNT(*)` on `posts`, `likes`, `reposts`, or `follows` themselves. The queries used here were `min` and `max` of `partition.created_at_day` on `"<table>$partitions"`, a `sum(record_count)` split at `DATE '2026-08-01'`, and a per-day `record_count` plus `total_size` for 24 to 30 November.
7. Read backfill progress without a table scan. `aws dynamodb describe-table` on `bluesky_backfill_dids`, then a count by status on the status index. `GetItem` on the jetstream cursor, the merge cursor, and the list-repos cursor. `aws sqs get-queue-attributes` on `bluesky-backfill-dids` and `bluesky-backfill-dids-dlq`.
8. Read Cost Explorer in us-east-1 for monthly unblended cost by service, and for S3 and Athena usage types. Read CloudWatch `AWS/Athena` `ProcessedBytes` by workgroup for the same month, so a merge spike is not described as researcher traffic.
