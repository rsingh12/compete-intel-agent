# AWS vs. Google Cloud
_Compete Deck — SA-to-SA / SA-to-Customer — January 2027_

---

## Executive Summary

- **BLUF: Google quietly re-packaged its entire agent-platform commercial layer this cycle — new tier names, a new price point, and an explicit multi-model pitch that folds Claude in rather than fighting it. That is this month's real story, not a new market-share print (Synergy's Q4 2026 release isn't out yet) and not a new named customer win (none surfaced this cycle).**
- **Genuinely new this run — "Gemini Enterprise" is gone; "Gemini for business" now ships three tiers.** Live capture of `cloud.google.com/products/agentspace` (re-confirmed unchanged on today's run) shows **Team Standard $20/seat/mo** and **Team Premium $100/seat/mo** (up to 200 seats, billed annually; +25%/+25% if billed monthly), a new **Enterprise tier at $30/seat/mo** (unlimited seats, pooled usage quota, advanced governance), and a **Pay-as-you-go tier with a $0 seat fee** plus Flexible Savings Plan discounts. December's deck was still quoting the prior $21/$30/PAYG "Gemini Enterprise" ladder — this is a real packaging change, not a copy-forward.
- **Also new: Google now runs Gemini 4 (including Gemini 4 Neon) in production and explicitly sells multi-model choice inside its own agent** — the product page's own FAQ states admins can opt Anthropic Claude (Opus 5.5 and Sonnet 5.5) into the Gemini agent today, with OpenAI models rolling out in preview. This extends, rather than reverses, the trend flagged in November and December: "only AWS has Claude" stays retired as a talking point, and Google is now selling model plurality as a feature of its own platform.
- **No new market-share print this cycle — and that's expected, not a gap.** Synergy Research's Q4 2026 hyperscaler figures are not due until early February 2027; this deck carries forward December's confirmed Q3 2026 numbers (AWS 26% / Azure 19% / Google Cloud 16%, $167.7B, +55% YoY) rather than guessing at Q4.
- **No new named customer win this cycle either.** A live search this month for a fresher GCP-to-AWS case did not surface one more specific or more recently dated than Yggdrasil Gaming (still the strongest-sourced reference, first surfaced in December) — restated plainly below rather than padded with a weaker substitute.
- **Unchanged and still open:** the pipeline's three Tier-1/Tier-2 sources (`gcp_release_notes_all`, `gcp_tpu_docs`, `alphabet_earnings`) were blocked again on today's capture — this is now the sixth consecutive monthly Compete Deck (July, Sept, Oct, Nov, Dec, Jan) carrying this exact gap forward. This run attempted to fix it by requesting a network-policy exception; the request requires a person's approval and none was available during this unattended scheduled run — see Call to Action.

---

## Market Context — Analyst Positioning

- **Gartner Magic Quadrant for Cloud AI Infrastructure (report dated July 6, 2026 — still the freshest edition, reconfirmed no update this cycle):** AWS, Google Cloud, Azure, and Oracle named Leaders. Google positions itself as highest for Ability to Execute and furthest for Completeness of Vision on its own landing page; this pipeline still cannot independently confirm AWS's specific coordinates on this axis pair from accessible sources — unchanged from prior months, not newly closed.
- **Gartner Magic Quadrant for Strategic Cloud Platform Services, 2026 edition (published Sept 1, 2026 — still current, reconfirmed):** AWS a Leader for the 16th consecutive year, highest Ability to Execute (AWS's own Big Data Blog restates this figure). Google Cloud also a Leader, furthest for Completeness of Vision on this general quadrant too.
- **New this cycle — IDC MarketScape: Worldwide Public Cloud AI Infrastructure as a Service, 2026–2027 Vendor Assessment:** Google names itself a Leader (per its own resource page). A live search this month found no independent confirmation of AWS's specific placement in this same worldwide report — AWS-published IDC Leader citations this pipeline could verify this cycle are adjacent reports (Worldwide Desktop-as-a-Service, 2026; APAC Unified AI Platforms, 2025), not this flagship worldwide AI-infrastructure one. Treat the IDC AI-infrastructure placement as a Google-sourced claim pending independent confirmation — same discipline this deck applies everywhere else.
- **Forrester Wave: Public Cloud Platforms, Q3 2026, and Forrester Wave: AI Platforms, Q3 2026 (both unchanged since December; no Q4 2026 edition found this cycle):** Google claims the highest "current offering" score and Forrester's "Customer Favorite" designation on the AI Platforms Wave; AWS remains a Leader on both, credited for scalable infrastructure plus Bedrock and AgentCore. This pipeline still cannot independently confirm AWS's numeric score or exact quadrant position on either Wave.
- **Verification note:** a live search this cycle found no newer Gartner MQ or Forrester Wave published since the ones already carried in November and December — the reports above remain the freshest formal analyst positioning available.

---

## Market Context — Trends This Quarter

- **No new hyperscaler market-share data this cycle, and that's the correct read, not a gap.** Synergy Research Group's Q4 2026 worldwide cloud infrastructure figures are not expected until early February 2027. This deck carries forward December's confirmed Q3 2026 numbers rather than estimating ahead of the release: **$167.7B** quarterly spend, **+55% YoY**, **AWS 26% / Azure 19% / Google Cloud 16%** — AWS's share down four straight quarters (29%→28%→26%), Google's up every quarter (13%→15%→16%) on this series.
- **Concession, unchanged:** a market growing 55% YoY with AWS still the largest hyperscaler by a wide margin (26% vs. 16%) is compatible with both "AWS's absolute cloud revenue keeps growing" and "AWS's share of a fast-growing pie is eroding" being true at once. Don't let either half drop from a customer conversation.
- **The real news this quarter is at the commercial/packaging layer, not the infrastructure layer:** Google rebuilt its entire agent-platform price list (Team/Enterprise/PAYG, see Executive Summary and Feature Deep-Dive) while making no confirmed move on core compute, TPU, or discount-structure pricing — all four of which this pipeline has now captured as byte-identical across roughly seven consecutive monthly checks since July. That split — aggressive repricing where the buyer decision is made (agent seats) and total stability where switching cost is highest (infrastructure) — is the same pattern flagged in December, now one cycle more confirmed.
- **Pipeline blindness continues, now six monthly Compete Decks running (July, Sept, Oct, Nov, Dec, Jan):** `gcp_release_notes_all` (T1), `gcp_tpu_docs` (T2), and the SEC EDGAR 8-K index (T1) again returned `403 Forbidden` on today's capture — this environment's own outbound network policy, not a Google/SEC-side block. Alphabet's Q4 2026 earnings (expected early February, the same week as Synergy's Q4 release) are the next real risk of a second missed quarterly cycle if this stays unresolved.

---

## Architecture Comparison — Compute & Capacity

- **AWS:** EC2 fleet depth across instance families and regions; Capacity Blocks let customers *reserve* GPU/accelerator capacity ahead of need rather than compete for it.
- **Google Cloud:** Compute Engine and TPU (v6e, tpu7x) list pricing is byte-identical again on today's capture — now stable across roughly seven consecutive monthly checks since July, the longest stability run this pipeline has recorded on this line item.
- **Open item, carried forward a seventh month:** the unpriced storage-optimized local-SSD family name "Z4M" (alongside Z3/Z4D) still carries no published rate. Not battlecard material yet — a manual pricing-page check before it surfaces in a customer conversation remains the right move.
- **Batch/HPC restriction (carried forward, unverified for a seventh straight month):** GCP Batch jobs can no longer create Compute Engine resources outside the job's region (grandfathered accounts until Jun 30, 2027). Last independently confirmed 2026-07-22; the confirming source (`gcp_release_notes_all`) has been unreachable every run since.
- **Wedge, unchanged:** removing cross-region capacity-hunting on a platform whose own market-share growth implies sustained demand pressure is a real operational regression for accelerator-scarce customers. We still cannot re-verify whether the restriction itself moved.

---

## Architecture Comparison — AI/ML Serving

- **AWS:** Bedrock (managed, multi-model) + Trainium/Inferentia (owned silicon) + SageMaker — model choice remains the product thesis.
- **Google Cloud:** the serving surface is now branded "Gemini platform," running **Gemini 4 (including Gemini 4 Neon)** in production per today's capture. The Oct 21, 2026 retirement of 16 open-model MaaS endpoints (DeepSeek, Llama 3.3 70B, Qwen3 ×4, GLM, Kimi K2, MiniMax, GPT-OSS, embeddings) is now **72 days past its deadline**; this pipeline still cannot confirm enforcement — the confirming source has been blocked every run since the deadline passed.
- **New this cycle, and worth stating plainly:** Google's own Gemini-agent FAQ now explicitly tells admins they can opt **Anthropic Claude (Opus 5.5 and Sonnet 5.5)** into the Gemini agent today, with OpenAI models "rolling out in preview soon." This is a step further than November/December's finding that Claude was merely available on Vertex Model Garden — Google is now actively selling multi-model choice, including Claude, as a first-party feature of its own agent product.
- **Concession:** Gemini Flash/Neon-class models remain genuinely strong on price-performance, and Google offering Claude natively removes "you need AWS to get Claude" as a clean wedge. Bedrock's differentiator going forward is breadth, consumption-based economics, and a consistent integration model — not exclusivity, which was already fading and is now fully gone.
- **Deal stage:** bake-off, migration. Any account that hadn't completed its migration off the retired MaaS endpoints by Oct 21 is now more than two months past deadline — treat as an active cutover conversation, not a planning one.

---

## Architecture Comparison — Security, Identity & Control Surfaces

- **Encryption/SIEM dates (carried forward, unverified for a seventh straight month, two now well past due):** CSEK disabled Jul 20, 2027 (future, unverified). SecOps legacy APIs blocked on new instances **Oct 26, 2026 — now 67 days past deadline**; full turndown Jul 20, 2027 (future, unverified). The confirming source (`gcp_release_notes_all`) has 403'd on every run since this gap opened.
- **Unchanged since November:** Google's "IAM Helper" for Agent Skills and MCP Tools, plus GA per-project spend caps, remain the identity/governance plumbing underneath the Gemini commercial layer — now more load-bearing than before, since that layer just grew a third pricing tier (see Feature Deep-Dive).
- **AWS position, unchanged:** KMS External Key Stores (XKS) carries no deprecation notice. Security Lake (OCSF, open schema) remains the pitch for the SecOps rewrite. AgentCore's identity and MCP tool-governance model is the direct counter to IAM Helper.
- **Concession, unchanged:** CMEK with Cloud EKM and Chronicle API are genuine modernizations, not downgrades. The wedge is the forced re-review window and the now-months-overdue, unconfirmed deadlines — not a unique AWS capability.

---

## Architecture Comparison — Data Warehouse & Analytics

- **Pattern restated, now with an official Google-side migration path to point to:** three of this pipeline's four customer-evidence cases since September (Quikr, Yggdrasil Gaming, and more weakly Mistplay) are the same shape — a company moving its analytics estate off **Google BigQuery** onto an AWS lakehouse (Athena, EMR/Glue, S3, in some cases Lake Formation or Redshift).
- **New, supporting evidence (not a customer case, a methodology):** AWS's Big Data Blog now publishes a dedicated how-to, "Migrate Google BigQuery to an open lakehouse on AWS with Apache Iceberg" (aws.amazon.com/blogs/big-data/migrate-google-bigquery-to-an-open-lakehouse-on-aws-with-apache-iceberg/), formalizing the export-to-Parquet/DataSync-to-S3/Iceberg-table pattern the named cases already used. Useful as a credible "here's exactly how this works" leave-behind in a discovery conversation — it is AWS's own published methodology, not a third-party claim.
- **AWS:** S3 as the durable data lake, Glue Data Catalog for schema, Athena for serverless SQL, Redshift for the warehouse layer, EMR for large Spark/Hadoop-style migration jobs.
- **Google Cloud:** BigQuery remains a strong, widely-adopted serverless warehouse; nothing found this cycle documents a capability gap driving these migrations — cited cases emphasize cost, data-gravity, or cloud-consolidation motives, not a BigQuery deficiency.
- **Concession, unchanged:** BigQuery's serverless model is a genuine strength. The honest pitch stays TCO and lock-in risk at scale, not a capability gap — don't overclaim.
- **Deal stage:** discovery, migration.

---

## Feature Deep-Dive — Model Choice & Lock-In

- **Evidence:** the Gemini-platform MaaS endpoint retirement deadline (Oct 21, 2026) is now 72 days past; enforcement still unconfirmed. Gemini Flash models still ignore custom temperature/top-K/top-P (unchanged since July). Gemini 4 is now in production per today's capture.
- **AWS counter:** Bedrock serves DeepSeek, Llama, Qwen, and Kimi as first-class managed models today; open weights also run on Trainium/Inferentia for price control.
- **Sharper than before:** Google's own FAQ now invites admins to opt Claude into the Gemini agent directly — "only AWS has Claude" isn't just weaker, it's actively contradicted by Google's own marketing copy. Reframe the differentiator to where AWS actually has an edge: consumption-based economics and owned silicon (Trainium/Inferentia) for the models a customer chooses, not access to any one model.
- **Talk track, updated:** "The migration deadline passed over two months ago, and Google is now selling Claude access as a feature of its own platform. The question isn't 'where can I run Claude' anymore — it's 'whose economics are better once you've already decided which models you want.'"
- **Deal stage:** bake-off, migration — a live cutover conversation.

---

## Feature Deep-Dive — Accelerator Supply

- **Evidence (still unverified at the source):** Google's Q2 2026 CFO admission and $514B backlog figure remain the latest confirmed earnings-derived data points — SEC EDGAR has been 403'ing every run for roughly six months, missing both the Q3 2026 and (about to miss) Q4 2026 reporting windows.
- **AWS counter, unchanged:** Capacity Blocks for ML — reserve accelerator capacity ahead of time instead of competing for it during a publicly admitted shortage.
- **Concession, unchanged:** a customer already committed to GCP with backlog priority may get preferential allocation over a net-new AWS evaluation running the same capacity argument in reverse.
- **Deal stage:** competitive bake-off, especially training-adjacent workloads. Still citing Q2 2026 figures as "last confirmed," about to be two full quarters stale.

---

## Feature Deep-Dive — Pricing Transparency & Structure

- **Evidence, now stable across roughly seven consecutive monthly captures since July:** H100 80GB at $9.79655/hr base + $1.469483/hr management fee = $11.266/hr fully loaded; TPU v6e (1-chip) $3.105/hr; tpu7x (1-chip) $13.80/hr.
- **AWS counter, unchanged:** ask for the fully-loaded per-hour Gemini-platform number before comparing to SageMaker/Bedrock — the management fee is a separate line item customers miss in Google quotes.
- **Concession, unchanged:** Google's TPU list-price transparency remains genuinely better than AWS's Trainium equivalent today. Sellers should walk in with a current Trainium2/UltraServer $/chip-hr number.
- **Deal stage:** quote scrub, TCO conversation.

---

## Feature Deep-Dive — Gemini for Business: New Tier Structure

- **What's new this run:** Google retired the "Gemini Enterprise" seat ladder ($0 PAYG / $21 Business / $30 Standard-Plus) that every deck since July has cited, and replaced it with a three-tier "Gemini for business" structure, re-confirmed unchanged on today's capture:
  - **Team Standard** — $20/seat/mo (billed annually; $25/mo billed monthly), up to 200 seats.
  - **Team Premium** — $100/seat/mo (billed annually; $125/mo billed monthly), 5x the usage of Standard, up to 200 seats.
  - **Enterprise** — $30/seat/mo, unlimited seats, pooled usage quota across users, advanced governance and spend controls. Contact-sales only.
  - **Pay-as-you-go** — $0 seat fee, pre-loaded credits or monthly invoice, Flexible Savings Plan discounts apply.
- **Why this matters beyond "the numbers moved":** the floor price dropped ($20 vs. the old $21 Business tier) while a new unlimited-seat Enterprise tier appeared at the old Standard/Plus price point ($30) — Google is now pricing for land-and-expand at the team level and volume-commit at the enterprise level, rather than one flat per-seat number across company sizes.
- **AWS counter:** Amazon Q Business / Bedrock AgentCore remain consumption-based with no per-seat floor and no tier-name churn to track — three Google tier renames in six months (Gemini Enterprise → Gemini for business → Team/Enterprise/PAYG) is itself a talking point about platform stability.
- **Concession:** the $20 Team Standard entry point is genuinely cheap and easy to pilot, and the PAYG tier remains a real procurement simplification. Match low-friction entry with a scoped AgentCore pilot rather than arguing per-seat pricing on principle.
- **Deal stage:** discovery, bake-off — expect these exact tier names and prices to surface in any agent-platform conversation this quarter; the old "$21/$30" figures from every deck through December are now out of date.

---

## Feature Deep-Dive — Agent Identity, MCP Governance & FinOps Guardrails

- **Evidence, unchanged since November:** "IAM Helper" for Agent Skills and MCP Tools (per-agent identity/authorization) alongside GA per-project spend caps ("pauses instead of overspending" at a budget ceiling).
- **Why this still matters, sharpened this month:** identity/governance and FinOps guardrails are what a security and procurement review asks for before approving any of the three new Gemini-for-business tiers above — this is the trust layer under a commercial model that just got more complex, not a standalone feature.
- **AWS counter, unchanged:** Bedrock AgentCore's identity and MCP tool-governance model, plus AWS Budgets/Budget Actions/Cost Anomaly Detection — AWS's version of both pieces already exists and is more battle-tested.
- **Deal stage:** discovery, security review.

---

## Feature Deep-Dive — Vector Search / RAG Storage Economics

- **Evidence, confirmed stable, unchanged since October:** "Storage-Optimized" tier bills Capacity Units at $2.30/hr per replica (includes up to 1 TiB active SSD, auto-scaling) plus Write Units at $0.45/GiB. "Performance-Optimized" tier runs $0.065/hr per CU (1yr: $0.0585, 3yr: $0.052), bundling 2GiB RAM.
- **AWS counter:** OpenSearch Serverless and Bedrock Knowledge Bases price on OCU-hours and ingested/stored data respectively — ask for a same-corpus-size, same-QPS comparison against whichever tier the customer is actually quoted.
- **Concession:** two clearly-scoped CU tiers is a reasonable simplification over the old per-VM node pricing it replaced.
- **Deal stage:** discovery.

---

## Feature Deep-Dive — Workbench in Gemini Platform: Still an Unverifiable Delta

- **Carried forward, unchanged:** Vertex AI Workbench, rebranded "Workbench in Gemini platform" in November, published a new SKU table (vCPU $0.05, Standard GPU $0.35/GPU, Premium GPU $2.48/GPU, model monitoring $3.50/GB analyzed). This pipeline still has no second Workbench capture in `state/` to diff against — per this pipeline's own discipline, it remains an **unverifiable delta**, not a confirmed price change, two months running.
- **AWS counter, unchanged:** SageMaker Studio/Notebooks bills the instance directly with no separate per-vCPU surcharge; SageMaker Model Monitor is the direct counterpart to the $3.50/GB example.
- **Deal stage:** bake-off (data-science platform evaluation), migration (ML dev environment lift).

---

## Pricing & TCO — Apples-to-Apples Snapshot

| Item | Google Cloud (captured) | AWS equivalent |
|---|---|---|
| H100 80GB, on-demand | $9.797/hr + $1.469/hr mgmt fee = $11.266/hr fully loaded (stable ~7 captures) | Compare fully-loaded P5 rate — pull current list before quoting |
| TPU v6e (1-chip) | $3.105/hr (stable ~7 captures) | Compare current Trainium2 $/chip-hr |
| tpu7x / Ironwood-class (1-chip) | $13.80/hr (list; supply unconfirmed, ~6 months) | Compare current Trainium3 $/chip-hr |
| Gemini for business — Team Standard | $20/seat/mo, ≤200 seats (**new tier, replaces old $21 Business**) | Amazon Q Business — consumption-based, no seat floor |
| Gemini for business — Team Premium | $100/seat/mo, ≤200 seats, 5x usage (**new tier**) | Bedrock AgentCore — consumption-based |
| Gemini for business — Enterprise | $30/seat/mo, unlimited seats, pooled quota (**new tier, replaces old $30 Standard/Plus structure**) | AWS EDP/Savings Plans — account-wide commit, not a single-product rate card |
| Gemini for business — Pay-as-you-go | $0 seat fee + Flexible Savings Plan discounts | Bedrock AgentCore consumption pricing — direct analog |
| Vector Search, Storage-Optimized CU | $2.30/hr per CU (incl. 1 TiB SSD) + $0.45/GiB write | OpenSearch Serverless / Bedrock Knowledge Bases — request matched-corpus quote |
| Workbench in Gemini platform — GPU surcharge | $0.35/GPU (Standard) – $2.48/GPU (Premium) — **unverifiable delta, 2 months no diff** | SageMaker Studio/Notebooks — instance billed directly, no surcharge |

*Compute and TPU rows verified stable across roughly seven consecutive monthly captures since July. The Gemini-for-business row is a confirmed, material change from every prior month's deck — update any battlecard still citing "$21/$30" seat pricing. Workbench rows remain unverifiable deltas. Refresh all rows before quoting externally.*

---

## Pricing & TCO — The Hidden Line Items

- **New this month:** the Gemini-for-business repricing changes the shape of the TCO conversation, not just the number — a prospect comparing "$20/seat" to AWS needs to know whether their usage profile fits Team (per-seat usage caps) or needs Enterprise (pooled quota, contact-sales pricing, no published ceiling). Ask which tier a Google quote is actually built on before comparing it to a consumption-based AWS number.
- **The management-fee asymmetry remains a multi-year problem, unchanged:** H100's management fee discounts under the Flexible Savings Plan but its base rate doesn't; H200 is the reverse. Ask for both lines, discounted and undiscounted, before signing off on any TCO comparison.
- **The Workbench surcharge is still a "newly visible," not "newly priced," line item** — two months running with no second capture to diff against.
- **Forced migrations are still TCO, not just engineering cost, and two are now well overdue:** the Oct 2026 MaaS retirement (72 days overdue) and the Oct 26 SecOps new-instance block (67 days overdue) have both passed their deadlines with enforcement still unconfirmed — quantify the re-platforming cost in any GCP-retention TCO model regardless of whether Google has flipped the switch yet.

---

## Pricing & TCO — Migration-Friction Date Table (for QBR use)

| GCP change | Customers affected | Hard date | Verification status |
|---|---|---|---|
| Gemini Enterprise seat pricing retired, replaced by Team/Enterprise/PAYG | Every account quoted the old $21/$30 ladder | Live now (confirmed this capture) | Confirmed, stable |
| 16 open-model MaaS endpoints retired | Gemini-platform open-model inference | Oct 21, 2026 — **passed, 72 days ago** | Deadline confirmed; enforcement **unconfirmed**, ~6 months |
| SecOps legacy APIs blocked on new instances | New SecOps provisioning | Oct 26, 2026 — **passed, 67 days ago** | Deadline confirmed; enforcement **unconfirmed**, ~6 months |
| Workbench in Gemini platform SKUs | Notebook/data-science workloads | Surfaced ~Nov 2026 | **Unverifiable delta — no second capture, 2 months running** |
| Batch cross-region resources (grandfathered) | Cross-region batch/HPC | Jun 30, 2027 | **Unconfirmed, ~6 months** — release-notes source 403 |
| CSEK disabled | Hold-your-own-key compute customers | Jul 20, 2027 | **Unconfirmed, ~6 months** — release-notes source 403 |
| SecOps legacy APIs fully turned down | All SecOps custom integrations | Jul 20, 2027 | **Unconfirmed, ~6 months** — release-notes source 403 |

---

## Customer Evidence — What We Can Cite Today

- **No new named win this cycle — stated plainly rather than padded.** A live search this month for a fresher, more specific, or more recently dated GCP-to-AWS case did not surface anything stronger than what December's deck already carries. The cases below are unchanged from last month.
- **Strongest-sourced reference, unchanged:** **Yggdrasil Gaming**, an iGaming content provider, named on two official AWS blogs (AWS Big Data Blog and AWS for Games Blog) migrating its analytics stack from Google BigQuery to an AWS lakehouse (Amazon Athena, Amazon EMR, Amazon S3, AWS Glue Data Catalog, AWS Lake Formation) with partner GOStack, citing multi-cloud operational overhead as the driver. Hosted directly on aws.amazon.com. Third-party mirrors date the post to roughly February–March 2026 — verify the live page's date before presenting as current.
- **Still citable, unchanged:** **Quikr**, India's largest classifieds marketplace, migrated 47,965 BigQuery tables and ~150–200 TB from Google Cloud to AWS with partner CloudThat (Amazon EMR on Spot EC2, Amazon Athena). First reported September 2026.
- **Still citable, secondary tier, unchanged:** **Mistplay** (AWS Startups Blog, Firebase/BigQuery → S3 + Athena, unconfirmed publish date); **Datamatics** (anonymized Australian schools-communications provider, internally inconsistent metrics); **Kunai** (anonymized "Top 5 U.S. bank"); **JumboSouq** (named via AWS partner Krish Technolabs, no specific metrics beyond "zero major downtime").
- **Also citable:** the Gartner Magic Quadrant for Strategic Cloud Platform Services — AWS Leader for 16 consecutive years, highest Ability to Execute.
- **Deal stage:** reference-selling, migration discovery. Lead with Yggdrasil Gaming or Quikr for any BigQuery-estate account; use the rest as pattern corroboration only.

---

## Customer Evidence — The CRM Gap Is Still Open

- **This pipeline still has no CRM/Salesforce feed and no case-study database** — it monitors public GCP and AWS-partner/AWS-blog surfaces only. This month's search found nothing new; the structural gap flagged every month since July is unchanged.
- **Do not present fabricated logos, quotes, or win counts.** Field/sales leadership: supply real, named, recent wins from CRM before this section goes in front of a customer.
- **AWS's public case-study library** (aws.amazon.com/solutions/case-studies) remains the fallback resource for sourcing a same-industry reference while this gap stays open.
- **Action for next month's deck, unchanged:** field teams should submit any GCP-to-AWS win (even anonymized/logo-blind) so this section grows with verified internal data instead of leaning on search-sourced pages a seventh month running.

---

## Customer Evidence — Reference-Selling Guidance

- **Best-fit use of Yggdrasil Gaming and Quikr, unchanged:** any account with a large or growing BigQuery analytics estate, gaming/iGaming or marketplace verticals especially — both stories map directly onto "how do we actually move the data," reinforced this month by AWS's own published BigQuery-to-Iceberg migration guide (see Architecture Comparison).
- **Use Mistplay, Datamatics, Kunai, and JumboSouq only as pattern evidence**, not as standalone proof points — three of the four are anonymized or have unconfirmed dates.
- **On market share, if it comes up:** Q4 2026 figures aren't published yet (expected early February) — don't let a customer or their GCP rep cite a number that doesn't exist. If they cite the confirmed Q3 2026 figures (AWS 26%, down from 29% a year ago), don't dispute them; counter with the absolute-growth framing from Market Context.
- **Standing ask to field, unchanged:** anonymized/logo-blind wins are still the fastest way to close this section's gap.

---

## Objection Handling — "Google just made its agent platform cheaper and simpler to buy"

- **Objection:** "Gemini for business starts at $20/seat now, down from $21, and there's a pay-as-you-go option with no seat fee at all. Why would we look at AgentCore?"
- **Response:** The entry price is real and we won't contest it — it's a genuinely easy pilot to greenlight. What it doesn't change: three tier-name changes in six months (Gemini Enterprise → Gemini for business → Team/Enterprise/PAYG) is itself worth asking about before a multi-year commit, and the Enterprise tier's pooled-quota pricing is contact-sales-only, meaning the real number for anything past a small pilot isn't public. Ask to see the Enterprise quote in writing before comparing it to a consumption-based AWS number with no seat floor at all.

---

## Objection Handling — "Google's agent platform now includes Claude — AWS lost its model-choice edge"

- **Objection:** "You used to say only AWS gives you Claude. Google's own Gemini agent FAQ now says admins can turn Claude on directly."
- **Response:** Correct, and that's happened gradually since November — we're not going to pretend otherwise. What it actually proves is that model choice is now table stakes everywhere, which is good news for a customer who wants optionality but bad news for treating "access to Claude" as a differentiator for either side. The real comparison is economics and control once the model decision is made: Bedrock's consumption-based pricing and owned silicon (Trainium/Inferentia) versus a seat-priced agent product with per-tier usage caps.

---

## Objection Handling — "Your TPU pricing isn't as transparent as Google's"

- **Objection:** "Google publishes clean per-chip-hour TPU pricing; AWS's Trainium pricing is harder to compare."
- **Response:** Still fair, unchanged since July — sellers should walk in with a current Trainium2/UltraServer $/chip-hr number rather than deflecting. Also worth surfacing: Google's headline TPU rate still doesn't include the management fee on the GPU SKUs (+$1.469/hr on H100, stable across roughly seven consecutive months) — ask whether the number they're citing is fully loaded.

---

## Objection Handling — "Two of your deprecation dates passed months ago — doesn't that prove nothing happened?"

- **Objection:** "You've been warning about the Oct 21 MaaS retirement and the Oct 26 SecOps API block since the summer. Both are now more than two months past. If it mattered, wouldn't we have heard by now?"
- **Response:** Fair question, and the honest answer hasn't changed: this pipeline genuinely cannot confirm enforcement either way — the source that would show it has been blocked every run since before the deadlines passed. That's an evidence gap, not evidence of nothing happening. The actionable move is the same regardless of which it turns out to be: confirm directly with the account whether their migration off the retired endpoints or legacy SecOps APIs is actually done, and lead with the AWS landing point either way.

---

## Call to Action

- **Next steps:** pull current Bedrock/Trainium/P5 list pricing and AWS Savings Plans/EDP terms before any Gemini-for-business or Vertex/Workbench comparison — the seat-pricing table in this deck is a real, confirmed change from December, but it will date quickly in a market moving this fast.
- **Update your battlecards now:** any deck or talk track still citing "$21 Business / $30 Standard-Plus" for Gemini is out of date as of this cycle — the live structure is Team Standard $20, Team Premium $100, Enterprise $30 (unlimited seats, contact-sales), PAYG $0 seat fee.
- **Reference to use today, unchanged:** Yggdrasil Gaming remains the strongest-sourced named case for BigQuery-estate and gaming-vertical accounts; no fresher case surfaced this cycle.
- **Pipeline ask, escalating:** this is the sixth consecutive monthly deck built without `gcp_release_notes_all`, `gcp_tpu_docs`, or the SEC EDGAR feed. This run requested a network-policy exception to unblock `cloud.google.com`, `docs.cloud.google.com`, and `www.sec.gov` for this pipeline's own environment; the request needs a person's sign-off and none was available during this unattended run. **Action for a human:** open this session (or the next "Run now") and approve the pending environment request, or make the equivalent change directly in environment network settings, before Alphabet's Q4 2026 earnings (expected early February, the same window as Synergy's Q4 release) becomes a second missed quarterly cycle.
- **Resources:** `sources/gcp.yaml` battlecard map, weekly Intelligence Brief (`artifacts/weekly-intelligence-brief-*.md`), this deck's markdown source (`decks/compete-deck-gcp-vs-aws-*.md`) for editing before a specific customer conversation.
- **Deal support:** for the Migration-Friction Date table, the Customer Evidence section, or the new Gemini-for-business pricing table, loop in field leadership before presenting externally — this deck is a competitive-intel starting point, not a final customer-facing asset without a named-logo pass and independent source verification.
