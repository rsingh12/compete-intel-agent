# AWS vs. Google Cloud
_Compete Deck — SA-to-SA / SA-to-Customer — December 2026_

---

## Executive Summary

- **BLUF: The market-share story this quarter is more nuanced than "AWS is losing" or "AWS is winning" — and the honest read is that Google's growth rate is real while AWS's base and track record are also real. This month's deck corrects a verification gap from November, adds a genuinely new named customer win, and flags a new unverifiable Google pricing surface rather than guessing at it.**
- **Genuinely new this run — Synergy Research's Q3 2026 hyperscaler figures have in fact been published** (dated ~Oct 30, 2026, via TechInsights, which now owns the Synergy brand): worldwide cloud infrastructure spend hit **$167.7B** in the quarter, **+55% YoY** — the 12th consecutive quarter of accelerating growth. Share: **AWS 26%, Microsoft Azure 19%, Google Cloud 16%**. AWS's share has now declined four straight quarters (29%→28%→26% on this series) while Google's has risen each quarter (13%→15%→16%). November's deck couldn't confirm this release existed yet; it had already landed. We're correcting that now rather than carrying the stale caveat forward.
- **Genuinely new this run — a stronger named customer reference than anything cited since July:** Yggdrasil Gaming, an iGaming content provider, is named on two official AWS blogs (Big Data Blog and AWS for Games Blog) migrating its analytics stack from Google BigQuery to an AWS lakehouse (Athena, EMR, S3, Glue, Lake Formation) with partner GOStack. Unlike Quikr (a partner's case-study page) this is hosted directly on aws.amazon.com. One honest caveat: the posts appear to date to roughly Feb–Mar 2026, so this is newly *discovered* by this pipeline, not a fresh December win — still citable, still real, still stronger evidence than what preceded it.
- **New this run — a Google pricing surface changed and this pipeline cannot yet say by how much.** Vertex AI Workbench rebranded to "Workbench in Gemini platform" with a new SKU table (vCPU, Standard/Premium GPU surcharges, per-GB model-monitoring fee) that surfaced in last week's capture. There is no prior Workbench capture to diff against — per this pipeline's own discipline, that makes it an **unverifiable delta**, not a confirmed new price. Don't present it to a customer as "Google just changed its notebook pricing."
- **Unchanged and worth restating plainly:** the Oct 21 MaaS retirement and Oct 26 SecOps API block are now 41 and 36 days past their deadlines respectively, with enforcement still unconfirmed — the pipeline's three Tier-1/Tier-2 sources (`gcp_release_notes_all`, `gcp_tpu_docs`, `alphabet_earnings`) have now been blocked for roughly 19 weeks straight, reconfirmed again on today's capture.

---

## Market Context — Analyst Positioning

- **Gartner Magic Quadrant for Cloud AI Infrastructure (inaugural, report dated July 6, 2026 — still the freshest edition, no update found this cycle):** AWS, Google Cloud, Azure, and Oracle named Leaders. Google remains positioned highest for Ability to Execute and furthest for Completeness of Vision on this AI-infra-specific quadrant; independent coverage confirms AWS ranks **second**, not co-leading, on both axes.
- **Gartner Magic Quadrant for Strategic Cloud Platform Services, 2026 edition (published Sept 1, 2026 — still current):** AWS a Leader for the 16th consecutive year, highest Ability to Execute. Google Cloud also a Leader (9th consecutive year), furthest for Completeness of Vision on this general quadrant too.
- **Forrester Wave: Public Cloud Platforms, Q3 2026 (published mid-September 2026 — still current):** Google named a Leader with the highest "current offering" score (23 of 30 criteria at the maximum score). This pipeline still cannot independently confirm AWS's specific score or category placement in this particular Wave from accessible sources — that gap is unchanged from November, not newly closed.
- **Forrester Wave: AI Platforms, Q3 2026 (unchanged):** Google took the highest overall placement and Forrester's "Customer Favorite" designation; AWS also a Leader, credited for scalable infrastructure plus Bedrock and AgentCore.
- **Verification note:** a live search this cycle found no newer Gartner MQ or Forrester Wave published since mid-November — the four reports above remain the freshest formal analyst positioning available, carried forward rather than re-discovered this month.

---

## Market Context — Trends This Quarter

- **Correcting last month's caveat: Synergy's Q3 2026 hyperscaler figures are real and published.** The November deck flagged a Q3 2026 Synergy figure it found in search but could not confirm existed yet, and declined to cite it — the right call at the time. This month's search confirms the release did land (~Oct 30, 2026, reported under Synergy's new TechInsights ownership): **$167.7B** quarterly enterprise cloud infrastructure spend, **+55% YoY**, the 12th straight quarter of accelerating growth. Share: **AWS 26%, Azure 19%, Google Cloud 16%.**
- **Say the trend plainly:** AWS's share has now declined for four consecutive quarters on this series (29% → 28% → 26%) while Google's has risen every quarter (13% → 15% → 16%). This is a real trend, not a one-quarter blip, and the honest frame is the same one this deck has used since July — reframe to total platform risk and execution track record, not share-point trajectory alone.
- **Concession:** a market growing 55% YoY with AWS still the single largest hyperscaler by a wide margin (26% vs. Google's 16%) is a very different story than "AWS is shrinking" — both things are true at once: AWS's absolute revenue base keeps growing, and its share of a fast-growing pie is eroding faster than in prior years. Don't let either half of that sentence get dropped in a customer conversation.
- **Source discipline, stated plainly, same as last month:** this pipeline's outbound fetcher could not directly reach srgresearch.com, techinsights.com, or several secondary outlets this cycle (network egress policy) — the $167.7B/55%/26-19-16 figures are corroborated across multiple independently-reported secondary sources (TechInsights, TelecomTV, Mobile World Live) rather than confirmed against Synergy's own page text. Pull the primary release before quoting exact percentages externally.
- **Pipeline blindness continues, now in roughly its 19th week:** `gcp_release_notes_all` (T1), `gcp_tpu_docs` (T2), and the SEC EDGAR 8-K index (T1) again returned `403 Forbidden` on today's capture. `PERPLEXITY_API_KEY` remains unset. Alphabet's Q4 2026 earnings (typically early February) are now the next real risk of a second missed quarterly cycle if this isn't fixed.

---

## Architecture Comparison — Compute & Capacity

- **AWS:** EC2 fleet depth across instance families and regions; Capacity Blocks let customers *reserve* GPU/accelerator capacity ahead of need rather than compete for it.
- **Google Cloud:** Compute Engine and TPU (v6e, tpu7x) list pricing is byte-identical again on today's capture — stable across roughly six consecutive monthly captures since July, now the strongest stability claim this pipeline has made on this line item.
- **Open item, carried forward a sixth month:** the unpriced Storage-optimized local-SSD family name "Z4M" (alongside Z3/Z4D) still carries no published rate. Not battlecard material yet — a manual pricing-page check before it surfaces in a customer conversation remains the right move.
- **Batch/HPC restriction (carried forward, unverified for a sixth straight month):** GCP Batch jobs can no longer create Compute Engine resources outside the job's region (grandfathered accounts until Jun 30, 2027). Last independently confirmed 2026-07-22; the confirming source has been unreachable for roughly 19 weeks.
- **Wedge, unchanged:** removing cross-region capacity-hunting on a platform whose own Q3 market-share growth (55% category-wide, Google's share still rising) implies sustained demand pressure is a real operational regression for accelerator-scarce customers. We still cannot re-verify whether the restriction itself moved.

---

## Architecture Comparison — AI/ML Serving

- **AWS:** Bedrock (managed, multi-model) + Trainium/Inferentia (owned silicon) + SageMaker — model choice remains the product thesis.
- **Google Cloud:** the serving surface is branded "Gemini platform." The Oct 21, 2026 retirement of 16 open-model MaaS endpoints (DeepSeek, Llama 3.3 70B, Qwen3 ×4, GLM, Kimi K2, MiniMax, GPT-OSS, embeddings) is now **41 days past its deadline**; this pipeline still cannot confirm enforcement.
- **Unchanged:** Claude Opus/Sonnet and OpenAI models continue expanding on Vertex Model Garden/Antigravity per Google's own blog (first flagged in November) — "only AWS has Claude" remains retired as a talking point.
- **Concession:** Gemini Flash-class models remain genuinely strong on price-performance, and the MaaS retirement was always a real, dated commitment. Bedrock's differentiator going forward is breadth and a consistent integration model, not exclusivity.
- **Deal stage:** bake-off, migration. Any account that hadn't completed its migration off the retired endpoints by Oct 21 is now six weeks past the deadline — treat as an active cutover conversation, not a planning one.

---

## Architecture Comparison — Security, Identity & Control Surfaces

- **Encryption/SIEM dates (carried forward, unverified for a sixth straight month, two now well past due):** CSEK disabled Jul 20, 2027 (future, unverified). SecOps legacy APIs blocked on new instances **Oct 26, 2026 — now 36 days past deadline**; full turndown Jul 20, 2027 (future, unverified). The confirming source has 403'd for roughly 19 consecutive weeks.
- **Unchanged since November:** Google's "IAM Helper" for Agent Skills and MCP Tools, plus GA per-project spend caps, remain the identity/governance plumbing underneath the Gemini Enterprise commercial layer (see Feature Deep-Dive).
- **AWS position, unchanged:** KMS External Key Stores (XKS) carries no deprecation notice. Security Lake (OCSF, open schema) remains the pitch for the SecOps rewrite. AgentCore's identity and MCP tool-governance model is the direct counter to IAM Helper.
- **Concession, unchanged:** CMEK with Cloud EKM and Chronicle API are genuine modernizations, not downgrades. The wedge is the forced re-review window and the now-months-overdue, unconfirmed deadlines — not a unique AWS capability.

---

## Architecture Comparison — Data Warehouse & Analytics

- **New framing this month, prompted by this run's customer-evidence research:** three of the four customer-evidence cases this pipeline has found since September — Quikr, Yggdrasil Gaming, and (more weakly) Mistplay — are all the same underlying pattern: a company moving its analytics estate off **Google BigQuery** onto an AWS lakehouse (Amazon Athena + Amazon EMR/Glue + Amazon S3, in some cases AWS Lake Formation or Amazon Redshift). This is a recurring enough shape across independently-sourced cases that it's worth naming as an architecture pattern, not just three anecdotes.
- **AWS:** S3 as the durable data lake, Glue Data Catalog for schema, Athena for serverless SQL, Redshift for the warehouse layer, EMR for large Spark/Hadoop-style migration jobs — the pitch across all three cited cases is "land it in S3, query it with Athena, don't re-architect the whole pipeline on day one."
- **Google Cloud:** BigQuery remains a strong, widely-adopted serverless warehouse; nothing in this month's research found a documented capability gap driving these migrations — the cited case studies emphasize cost, data-gravity, or broader cloud-consolidation motives rather than a BigQuery feature deficiency.
- **Concession:** BigQuery's serverless, no-infrastructure-to-manage model is a genuine strength and a reason some workloads land there in the first place — don't imply these three migrations prove BigQuery is technically deficient. The honest pitch is TCO and lock-in risk at scale, not a capability gap.
- **Deal stage:** discovery, migration — useful as a reference pattern when a prospect's current pain point is "our BigQuery estate has grown large and we're reassessing," not as a blanket anti-BigQuery argument.

---

## Feature Deep-Dive — Model Choice & Lock-In

- **Evidence:** the Gemini-platform MaaS endpoint retirement deadline (Oct 21, 2026) is now 41 days past; enforcement still unconfirmed. Gemini Flash models still ignore custom temperature/top-K/top-P (unchanged since July).
- **AWS counter:** Bedrock serves DeepSeek, Llama, Qwen, and Kimi as first-class managed models today; open weights also run on Trainium/Inferentia for price control.
- **Unchanged concession:** Claude and OpenAI models expanding on Vertex Model Garden cuts both ways — it removes "exclusivity" as a Bedrock argument but gives a Google-side option for running Claude too.
- **Talk track, unchanged:** "The migration deadline passed six weeks ago — the question isn't 'can I get Claude elsewhere,' it's 'whose platform is my business model better protected by.'"
- **Deal stage:** bake-off, migration — a live cutover conversation.

---

## Feature Deep-Dive — Accelerator Supply

- **Evidence (still unverified at the source):** Google's Q2 2026 CFO admission and $514B backlog figure remain the latest confirmed earnings-derived data points — the SEC EDGAR source has been 403'ing for roughly 19 weeks, missing the entire Q3 2026 reporting window. Synergy's newly-confirmed Q3 figures (55% category growth, Google's share rising to 16%) are a market-share report, not a capacity disclosure, and are cited separately — don't conflate the two.
- **AWS counter, unchanged:** Capacity Blocks for ML — reserve accelerator capacity ahead of time instead of competing for it during a publicly admitted shortage.
- **Concession, unchanged:** a customer already committed to GCP with backlog priority may get preferential allocation over a net-new AWS evaluation.
- **Deal stage:** competitive bake-off, especially training-adjacent workloads. Still citing Q2 figures as "last confirmed," now missing a full subsequent quarter.

---

## Feature Deep-Dive — Pricing Transparency & Structure

- **Evidence, now stable across roughly six consecutive monthly captures since July:** H100 80GB at $9.79655/hr base + $1.4695/hr management fee = $11.266/hr fully loaded; TPU v6e (1-chip) $3.105/hr; tpu7x (1-chip) $13.80/hr.
- **AWS counter, unchanged:** ask for the fully-loaded per-hour Gemini-platform number before comparing to SageMaker/Bedrock — the management fee is a separate line item customers miss in Google quotes.
- **Concession, unchanged:** Google's TPU list-price transparency remains genuinely better than AWS's Trainium equivalent today. Sellers should walk in with a current Trainium2/UltraServer $/chip-hr number.
- **Deal stage:** quote scrub, TCO conversation.

---

## Feature Deep-Dive — Gemini Enterprise Flexible Savings Plans

- **Evidence, unchanged since September, stable this run:** flat **10% (1-year) / 20% (3-year)** term-commit discount spans both agent runtime (Agent Compute/Memory/Storage) and GPU/accelerator infrastructure (A3 instances, A100, T4, V100, P100).
- **Honest caveat, unchanged:** the discount is not blanket — H100's base accelerator rate carries no 1yr/3yr discount column, only its management-fee overlay does; H200 is the mirror case. Quote this per-SKU.
- **AWS counter, unchanged:** AgentCore bills consumption per component; AWS Savings Plans/EDP discounting applies across the whole account, not a single product-scoped rate card. The honest comparison is total-account commit economics.
- **Concession, unchanged:** a single, flat, easy-to-model discount spanning both agent runtime and GPU infra is genuinely more legible to a FinOps buyer than AWS's multi-mechanism story. Counter with a worked TCO sheet, not a shrug.
- **Deal stage:** renewal, migration, multi-year TCO — usable today.

---

## Feature Deep-Dive — Agent Platform Consumption Metering & Seat Pricing

- **Evidence, unchanged since September, re-confirmed stable this run:** Gemini Enterprise runs three billed resource types for agent runtime — Agent Compute, Agent Memory, Agent Storage — plus Memory Bank read/write operations billed through the Agent Compute meter.
- **Seat ladder, unchanged:** $0-seat-fee PAYG edition (20+ seats) alongside Business ($21/seat/mo, ≤300 seats) and Standard/Plus ($30/seat/mo, unlimited).
- **AWS counter, unchanged:** Amazon Q Business / Bedrock AgentCore remain consumption-based with no per-seat floor and no separate multi-meter stack to reconcile.
- **Concession, unchanged:** the PAYG tier is a genuine procurement simplification — match it with a scoped AgentCore pilot rather than arguing against per-seat pricing on principle.
- **Deal stage:** discovery, bake-off.

---

## Feature Deep-Dive — Agent Identity, MCP Governance & FinOps Guardrails

- **Evidence, unchanged since November:** "IAM Helper" for Agent Skills and MCP Tools (per-agent identity/authorization) alongside GA per-project spend caps ("pauses instead of overspending" at a budget ceiling).
- **Why this still matters:** identity/governance and FinOps guardrails are exactly what a security and procurement review asks for before approving a consumption-based, multi-meter commitment — this is the trust layer under Google's own new pricing model, not a standalone feature.
- **AWS counter, unchanged:** Bedrock AgentCore's identity and MCP tool-governance model, plus AWS Budgets/Budget Actions/Cost Anomaly Detection — AWS's version of both pieces already exists and is more battle-tested; Google's "hard pause" framing is a clean talking point, match rather than contest it.
- **Deal stage:** discovery, security review.

---

## Feature Deep-Dive — Workbench in Gemini Platform: New SKUs, Unverifiable Delta

- **What's new this run:** Vertex AI Workbench rebranded "Workbench in Gemini platform," the third surface renamed in five months (Vertex AI → Agent Platform → Gemini platform; Agentspace → Gemini for Business; now Workbench). A new SKU table surfaced in last week's capture:
  - vCPU: $0.05 (unit/period not stated in captured text — treat as presumed hourly, not confirmed)
  - T4/P4 "Standard GPU": $0.35/GPU
  - P100/V100/L4/A100 "Premium GPU": $2.48/GPU
  - Model monitoring: $3.50/GB of data analyzed (worked example in Google's own text: (1.5GB × $3.50) + ((0.1GB + 0.2GB) × $3.50) = $6.30)
  - These bill as a surcharge on top of Compute Engine and Cloud Storage, which are billed separately "at the same rate you currently pay."
- **Why this is flagged, not presented as a price change:** there is no prior Workbench capture in `state/` to diff against — per this pipeline's own discipline (price deltas require a verified prior value), this is an **unverifiable delta**. Do not tell a customer "Google just raised/lowered Workbench pricing" — say "this is the first time this pipeline has captured it."
- **AWS counter:** Amazon SageMaker Studio/Notebooks bills the instance directly with no separate per-vCPU notebook surcharge; the compute layer is reducible via Savings Plans and Graviton account-wide. Amazon SageMaker Model Monitor is the direct counterpart to the $3.50/GB example.
- **Concession:** the GPU SKUs are flat and legible, and genuine Compute Engine/Cloud Storage pass-through billing with CUD eligibility keeps the notebook surcharge modest for a shop already standardized on GCP compute — this is parity, not a Google-only capability or a regression.
- **Deal stage:** bake-off (data-science platform evaluation), migration (ML dev environment lift).

---

## Feature Deep-Dive — Vector Search / RAG Storage Economics

- **Evidence, confirmed stable, unchanged since October:** "Storage-Optimized" tier bills Capacity Units at $2.30/hr per replica (includes up to 1 TiB active SSD, auto-scaling) plus Write Units at $0.45/GiB. "Performance-Optimized" tier runs $0.065/hr per CU (1yr: $0.0585, 3yr: $0.052), bundling 2GiB RAM.
- **AWS counter:** OpenSearch Serverless and Bedrock Knowledge Bases price on OCU-hours and ingested/stored data respectively — ask for a same-corpus-size, same-QPS comparison against whichever tier the customer is actually quoted.
- **Concession:** two clearly-scoped CU tiers is a reasonable simplification over the old per-VM node pricing it replaced.
- **Deal stage:** discovery.

---

## Pricing & TCO — Apples-to-Apples Snapshot

| Item | Google Cloud (captured) | AWS equivalent |
|---|---|---|
| H100 80GB, on-demand | $9.797/hr + $1.469/hr mgmt fee = $11.266/hr fully loaded (stable ~6 captures) | Compare fully-loaded P5 rate — pull current list before quoting |
| H100 80GB, 3yr Flexible Savings Plan | Base rate: **no discount.** Mgmt fee only: $1.469 → $1.175/hr (20% off) | Compare current P5 Savings Plan / Capacity Blocks combination |
| TPU v6e (1-chip) | $3.105/hr (stable ~6 captures) | Compare current Trainium2 $/chip-hr |
| tpu7x / Ironwood-class (1-chip) | $13.80/hr (list; supply unconfirmed 19+ weeks) | Compare current Trainium3 $/chip-hr |
| a3-ultragpu-8g, 3yr Flexible Savings Plan | $96.02/hr → $76.81/hr (20% off) | Compare current P5/P5e instance + Savings Plan |
| Agent Compute, 3yr Flexible Savings Plan | $0.085/vCPU-hr → $0.068/vCPU-hr (20% off) | Bedrock AgentCore — consumption-based, no term-commit SKU |
| Vector Search, Storage-Optimized CU | $2.30/hr per CU (incl. 1 TiB SSD) + $0.45/GiB write | OpenSearch Serverless / Bedrock Knowledge Bases — request matched-corpus quote |
| Workbench in Gemini platform — notebook GPU surcharge | $0.35/GPU (Standard) – $2.48/GPU (Premium) — **unverifiable delta, no prior capture** | SageMaker Studio/Notebooks — instance billed directly, no separate surcharge |
| Workbench model monitoring | $3.50/GB analyzed — **unverifiable delta, no prior capture** | SageMaker Model Monitor — request matched-volume quote |
| Agent platform seats | $0 (PAYG) / $21 / $30 per seat/mo | Consumption-based (Bedrock AgentCore), no seat floor |

*Compute, TPU, Agent Compute, and Vector Search base rows verified stable across roughly six consecutive monthly captures since July. The two Workbench rows are new to this deck and explicitly unverifiable as deltas — flag that distinction out loud if a customer or rep brings them up. TPU supply/availability and the earnings-derived rows remain unconfirmed due to the ongoing ~19-week source outage — refresh before every quote regardless.*

---

## Pricing & TCO — The Hidden Line Items

- **The Workbench surcharge is a new hidden-line-item candidate, not yet a confirmed one:** until this pipeline has a second Workbench capture to diff against, treat the vCPU/GPU/monitoring SKUs as "newly visible," not "newly priced" — the distinction matters if a customer asks "did this just change."
- **The management-fee asymmetry remains a multi-year problem:** H100's management fee discounts under the Flexible Savings Plan but its base rate doesn't; H200 is the reverse. Ask for both lines, discounted and undiscounted, before signing off on any TCO comparison.
- **The agent-runtime meter cluster, unchanged since September:** a single agent workload can touch Agent Compute, Agent Memory, Agent Storage, and Memory Bank read/write operations simultaneously — four meters, four free-tier thresholds, each with its own Flexible Savings Plan discount column.
- **Forced migrations are still TCO, not just engineering cost, and two are now well overdue:** the Oct 2026 MaaS retirement (41 days overdue) and the Oct 26 SecOps new-instance block (36 days overdue) have both passed their deadlines with enforcement still unconfirmed — quantify the re-platforming cost in any GCP-retention TCO model regardless of whether Google has flipped the switch yet.

---

## Pricing & TCO — Migration-Friction Date Table (for QBR use)

| GCP change | Customers affected | Hard date | Verification status |
|---|---|---|---|
| 16 open-model MaaS endpoints retired | Gemini-platform open-model inference | Oct 21, 2026 — **passed, 41 days ago** | Deadline confirmed; enforcement **unconfirmed**, ~19 weeks |
| SecOps legacy APIs blocked on new instances | New SecOps provisioning | Oct 26, 2026 — **passed, 36 days ago** | Deadline confirmed; enforcement **unconfirmed**, ~19 weeks |
| Gemini Enterprise Flexible Savings Plans (agent runtime + GPU) | Any multi-year Gemini Enterprise commitment | Live since Sep 2026 | Confirmed, stable |
| Workbench in Gemini platform SKUs | Notebook/data-science workloads | Surfaced ~Nov 2026 | **Unverifiable delta — no prior capture** |
| Batch cross-region resources (grandfathered) | Cross-region batch/HPC | Jun 30, 2027 | **Unconfirmed, ~19 weeks** — release notes source 403 |
| CSEK disabled | Hold-your-own-key compute customers | Jul 20, 2027 | **Unconfirmed, ~19 weeks** — release notes source 403 |
| SecOps legacy APIs fully turned down | All SecOps custom integrations | Jul 20, 2027 | **Unconfirmed, ~19 weeks** — release notes source 403 |

---

## Customer Evidence — What We Can Cite Today

- **New this month, and the strongest-sourced named reference this pipeline has found since July:** **Yggdrasil Gaming**, an iGaming content provider, is named on two official AWS blogs — the AWS Big Data Blog ("Building a modern lakehouse architecture: Yggdrasil Gaming's journey from BigQuery to AWS") and the AWS for Games Blog — migrating its analytics stack from Google BigQuery to an AWS lakehouse (Amazon Athena, Amazon EMR, Amazon S3, AWS Glue Data Catalog, AWS Lake Formation) with partner GOStack. Unlike every prior citation in this deck, this is hosted directly on aws.amazon.com, not a third-party partner's site. **Honest caveat:** third-party aggregators date these posts to roughly February–March 2026 — this is newly *discovered* by this pipeline's search this month, not a brand-new December win. Verify the live page and its date before presenting it as current.
- **Still citable, unchanged:** **Quikr**, India's largest classifieds marketplace, migrated 47,965 BigQuery tables and ~150–200 TB from Google Cloud to AWS with partner CloudThat (Amazon EMR on Spot EC2, Amazon Athena). First reported September 2026, unchanged since.
- **New, secondary tier:** **Mistplay**, a mobile-gaming loyalty app, is named on the AWS Startups Blog migrating analytics from Firebase/Google BigQuery to Amazon S3 + Athena (new events via Kinesis Data Firehose). Official AWS domain, named company — but this pipeline could not confirm the publish date, so treat as a supporting reference, not a dated win.
- **Lower tier, carried forward with no change:** Datamatics (anonymized "communications provider for schools in Australia," internally inconsistent metrics across two published versions) and Kunai (anonymized "Top 5 U.S. bank"). **New, same tier:** JumboSouq, named via an AWS partner's blog (Krish Technolabs), Google Cloud → AWS, no specific services or metrics beyond "zero major downtime."
- **Also citable:** the Gartner Magic Quadrant for Strategic Cloud Platform Services — AWS Leader for 16 consecutive years, highest Ability to Execute.
- **Deal stage:** reference-selling, migration discovery. Lead with Yggdrasil Gaming or Quikr for any BigQuery-estate account; use Mistplay, Datamatics, Kunai, and JumboSouq as pattern corroboration only, not standalone proof points.

---

## Customer Evidence — The CRM Gap Is Still Open

- **This pipeline still has no CRM/Salesforce feed and no case-study database** — it monitors public GCP and AWS-partner/AWS-blog surfaces only. Finding Yggdrasil Gaming and Mistplay was live web search against public case-study and blog indexes, not a pipeline capability upgrade; the structural gap flagged every month since July is unchanged.
- **Do not present fabricated logos, quotes, or win counts.** Field/sales leadership: supply real, named, recent wins from CRM before this section goes in front of a customer — five search-sourced cases, however corroborating as a pattern, are not a substitute for your own pipeline data.
- **AWS's public case-study library** (aws.amazon.com/solutions/case-studies) remains the fallback resource for sourcing a same-industry reference while this gap stays open.
- **Action for next month's deck, unchanged:** field teams should submit any GCP-to-AWS win (even anonymized/logo-blind) so this section grows with verified internal data instead of leaning on search-sourced pages a sixth month running.

---

## Customer Evidence — Reference-Selling Guidance

- **Best-fit use of Yggdrasil Gaming and Quikr:** any account with a large or growing BigQuery analytics estate, gaming/iGaming or marketplace verticals especially — both stories map directly onto "how do we actually move the data" (Athena/EMR/S3/Glue), which is usually the real objection, not a pricing one.
- **Use Mistplay, Datamatics, Kunai, and JumboSouq only as pattern evidence:** "named and anonymized BigQuery-to-AWS migrations keep surfacing independently, across gaming, schools-communications, banking, and e-commerce" is a defensible claim. "Here are five customer wins" is not — three of the five are anonymized or metrics-inconsistent, and dates on two are unconfirmed.
- **On the Synergy Q3 2026 market-share numbers:** if a customer or their GCP rep cites AWS's declining share (26%, down from 29%), don't dispute the number — it's real and now confirmed. Counter with the growth-in-absolute-terms framing from Market Context, and don't let the conversation stop at the share-point trendline.
- **Standing ask to field, unchanged:** anonymized/logo-blind wins are still the fastest way to close this section's gap.

---

## Objection Handling — "AWS's cloud market share just dropped again — Google's catching up"

- **Objection:** "Synergy's own Q3 2026 numbers show you at 26%, down from 29% a year ago, while Google's up to 16%. Doesn't that prove the momentum has shifted?"
- **Response:** The share numbers are real and we're not disputing them — they're worth knowing cold before this comes up. What doesn't change: AWS is still the single largest hyperscaler by a wide margin (26% vs. 16%), in a market that grew 55% YoY, meaning AWS's absolute revenue kept growing even as its share of a much bigger pie declined. Share erosion in a fast-growing category and shrinking in absolute terms are different claims — ask which one the customer actually cares about for their own evaluation.

---

## Objection Handling — "Your TPU pricing isn't as transparent as Google's"

- **Objection:** "Google publishes clean per-chip-hour TPU pricing; AWS's Trainium pricing is harder to compare."
- **Response:** Still fair, unchanged since July — sellers should walk in with a current Trainium2/UltraServer $/chip-hr number rather than deflecting. Also worth surfacing: Google's headline TPU rate still doesn't include the management fee on the GPU SKUs (+$1.469/hr on H100, stable across roughly six consecutive months) — ask whether the number they're citing is fully loaded.

---

## Objection Handling — "Two of your deprecation dates passed over a month ago — doesn't that prove nothing happened?"

- **Objection:** "You've been warning about the Oct 21 MaaS retirement and the Oct 26 SecOps API block for months. Both are now more than a month past. If it mattered, wouldn't we have heard by now?"
- **Response:** Fair question, and the honest answer hasn't changed: this pipeline genuinely cannot confirm enforcement either way — the source that would show it has been blocked for roughly 19 weeks, now longer than the deadlines themselves have been overdue. That's an evidence gap, not evidence of nothing happening. The actionable move is the same regardless of which it turns out to be: confirm directly with the account whether their migration off the retired endpoints or legacy SecOps APIs is actually done, and lead with the AWS landing point either way.

---

## Call to Action

- **Next steps:** pull current Bedrock/Trainium/P5 list pricing and AWS Savings Plans/EDP terms before any Gemini Enterprise or Vertex/Workbench comparison — this deck's captured numbers are real but date quickly, especially the newly-surfaced Workbench SKUs, which have no prior baseline to confirm as stable or changing.
- **Field correction from this cycle:** Synergy's Q3 2026 hyperscaler share numbers (AWS 26% / Azure 19% / Google 16%, $167.7B, +55% YoY) are now confirmed published — use them, with the primary-source caveat above, rather than citing November's "unconfirmed" language, which is now out of date.
- **New reference to use today:** Yggdrasil Gaming (AWS's own blogs) is a stronger-sourced named case than anything cited since July — lead with it for BigQuery-estate and gaming-vertical accounts, with the publish-date caveat stated plainly.
- **Pipeline ask, now roughly 19 weeks running:** this deck's confidence still depends on `gcp_release_notes_all`, `gcp_tpu_docs`, and the SEC EDGAR feed coming back online — escalate provisioning a `PERPLEXITY_API_KEY` or unblocking those domains before Alphabet's Q4 2026 earnings (early February) becomes a second missed quarterly cycle.
- **Resources:** `sources/gcp.yaml` battlecard map, weekly Intelligence Brief (`artifacts/weekly-intelligence-brief-*.md`), this deck's markdown source (`decks/compete-deck-gcp-vs-aws-*.md`) for editing before a specific customer conversation.
- **Deal support:** for the Migration-Friction Date table, the Customer Evidence section, or the Workbench pricing caveat, loop in field leadership before presenting externally — this deck is a competitive-intel starting point, not a final customer-facing asset without a named-logo pass and independent source verification.
