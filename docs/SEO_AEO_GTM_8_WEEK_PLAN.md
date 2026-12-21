# LoopLabs SEO, AEO, GTM, and PR operating plan

**Operating window:** September 30–November 24, 2026  
**Primary objective:** Make LoopLabs discoverable and credible when a buyer asks how to build agent workflows, control agent actions before execution, approve high-risk actions, audit outcomes, or recover uncertain state.

## What success means

The goal is not raw traffic. The goal is qualified discovery followed by product proof.

1. A buyer finds a LoopLabs page for a specific problem.
2. The page answers the question with original evidence and a precise point of view.
3. The buyer enters the guided product tour or watches the relevant proof.
4. The buyer starts a founder conversation or joins early access.

Google and answer engines do not guarantee placement. Our controllable goal is to become a source worth retrieving and citing. We will earn that through crawlability, original evidence, clear product proof, founder expertise, and independent mentions.

## Positioning and query map

LoopLabs owns one category statement:

> Build agent workflows, control what agents may execute, and reconcile state when outcomes are uncertain.

We organize discovery around five buyer problems rather than publishing broad AI-governance articles.

| Buyer problem | Primary query family | Product proof |
|---|---|---|
| An agent can take an unsafe action | AI agent action control; stop AI agent tool calls | allow, hold, block decisions |
| A high-risk action needs a person | AI agent approval workflow; human approval for AI agents | approval queue and recorded decision |
| Nobody can prove what happened | AI agent audit trail; agent action receipt | run timeline and audit export |
| A retry may duplicate an external effect | AI agent state reconciliation; safe agent retry | version-aware recovery sequence |
| Teams need repeatable work, not chat sessions | build AI agent workflows; governed agent workflow | prepared workflow and guided run |

The initial commercial wedge is operations teams governing actions that affect money, external parties, CRM records, tickets, and regulated data. Every asset follows the repository research gate: one industry, one failure mode, and one action.

## Baseline on September 30

- Google Search Console property is verified for `looplabs.run`.
- `sitemap.xml` was submitted successfully and reports 32 discovered URLs.
- Search Console is still processing its first performance and indexing data.
- Googlebot, OAI-SearchBot, and GPTBot receive HTTP 200 on the homepage.
- The site has canonical URLs, structured data, RSS, robots.txt, sitemap.xml, and llms.txt.
- PostHog measures acquisition, landing pages, product-tour progress, proof interactions, and founder-conversation clicks.
- No reliable non-branded ranking or AI-citation baseline exists yet. Week 1 establishes it.

## Weekly scorecard

Record this every Friday in the GTM ledger. Compare seven-day periods; do not react to a single day.

### Discovery

- Valid indexed URLs and excluded URLs in Search Console
- Non-branded impressions, clicks, CTR, and average position
- Queries entering positions 1–10, 11–20, and 21–50
- Referring domains and earned editorial mentions
- Video impressions and clicks when Search Console exposes them

### Answer-engine visibility

- Citation rate across a fixed 30-prompt benchmark
- Recommendation rate: LoopLabs named as a product, not only cited as a source
- Accurate-description rate: answer correctly describes build, control, and reconcile
- Share of cited sources versus the five closest competitors
- AI referral sessions and engaged product-tour sessions

Run the same prompts from [`docs/research/looplabs-aeo-benchmark.csv`](research/looplabs-aeo-benchmark.csv) weekly in Google AI experiences, ChatGPT search, Perplexity, and Gemini. Record results in [`docs/research/looplabs-aeo-weekly-results.csv`](research/looplabs-aeo-weekly-results.csv). Use a clean session where possible, record the exact prompt, date, answer, cited URLs, position, and whether the product description is accurate. Never manufacture mentions or use personalized sessions as evidence.

### Activation

- Organic and AI-referral visitors
- Visitor → product tour
- Tour start → all four tour sections viewed
- Tour completion → founder-conversation click
- Founder-conversation click → confirmed booking, once the booking webhook exists

### Content quality

- Every new page has a named author or reviewer, first-hand evidence, updated date, and claim-to-demo link
- Every externally distributed asset earns a relevant visit, discussion, citation, or backlink; volume alone is not success
- Remove or consolidate pages with duplicated intent instead of producing sitemap filler

## Week 1 — Baseline, indexing, and launch readiness

**Dates:** September 30–October 6  
**Goal:** Make every priority surface crawlable, measurable, and ready to convert Product Hunt and search traffic.

- Export the first Search Console indexing baseline after processing completes.
- Inspect and request indexing for the homepage, product tour, guides, definitive control-plane article, and five highest-value failure-mode pages.
- Validate canonical tags, status codes, rendered headings, structured data, video poster/transcript, mobile experience, and Core Web Vitals.
- Confirm Cloudflare does not challenge Googlebot, Bingbot, or OAI-SearchBot.
- Establish the fixed 30-prompt AEO benchmark across the five buyer problems.
- Add founder/reviewer attribution, an About surface, editorial standards, and a claim-verification policy to strengthen entity and experience signals.
- Build a launch press kit: one-sentence description, founder bios, logo files, four product screenshots, demo video, claim sheet, and contact details.
- Use tagged Product Hunt, LinkedIn, Dev.to, email, and founder URLs so PostHog can compare sources.

**Exit criteria**

- Sitemap remains successful with no accidental noindex or canonical conflicts on priority pages.
- All 10 priority URLs have an inspection record and index status documented.
- The 30-prompt AEO baseline is saved.
- Every launch link has a source-specific UTM.
- Product Hunt visitors can reach a relevant proof within one click.

## Week 2 — Define the category with original product proof

**Dates:** October 7–13  
**Goal:** Become the clearest source for what an agent control plane does at the action boundary.

- Upgrade the definitive “What is an agent control plane?” article with an original build/control/reconcile model, architecture diagram, glossary, limitations, and links to exact demo states.
- Publish one narrow comparison: prompt guardrails versus action control, grounded in a single attempted external action.
- Create indexable, captioned proof for the demo video: transcript, chapter links, screenshots, and the exact behaviors that are simulated.
- Publish one founder-led technical note explaining why an unknown outcome must be reconciled before retry.
- Distribute one adapted article to Dev.to with LoopLabs as canonical, one founder LinkedIn post, and targeted replies in two relevant discussions.
- Pitch five narrowly selected agent infrastructure or security newsletters with the original action-control framework, not a generic launch announcement.

**Exit criteria**

- Three category pages provide unique evidence and link to the relevant product-tour state.
- At least two independent domains mention or link to LoopLabs.
- First non-branded impressions appear for at least five target queries, or Search Console records the pages as indexed if impressions lag.
- Product-tour start rate from organic and referral visits has a measurable baseline.

## Week 3 — Capture high-intent pain searches

**Dates:** October 14–20  
**Goal:** Match concrete buyer pain to a concrete LoopLabs decision and recovery path.

- Publish or materially improve three pages from the research matrix:
  - stale CRM contact → hold external email;
  - refund above authority → require approval;
  - missing action receipt → block tool execution.
- Give each page a direct answer, incident sequence, decision table, proof screenshot, implementation boundary, FAQ, and one product-tour CTA.
- Add contextual internal links from category articles to these failure-mode pages and back to the definitive category page.
- Add a downloadable “Agent Action Control Readiness Checklist” based on the real control model.
- Conduct five buyer interviews or founder conversations. Record their exact vocabulary and objections in research notes; update page language only when evidence supports it.
- Start targeted outreach to ten practitioners who write about agent security, identity, workflow reliability, or human approval.

**Exit criteria**

- Three pain pages pass the claim-to-demo audit and are submitted for indexing.
- At least 25% of organic/referral visitors reach product proof, once the sample reaches 40 visitors.
- At least three new buyer phrases or objections are captured from real conversations.
- At least one third-party expert responds, contributes, or cites the work.

## Week 4 — Publish evidence that others can cite

**Dates:** October 21–27  
**Goal:** Replace marketing claims with a small, reproducible evidence asset.

- Run and publish a transparent benchmark of 20–30 agent-action scenarios across allow, hold, block, approve, and reconcile outcomes.
- Document the test inputs, policy version, expected result, observed result, limitations, and downloadable data.
- Create a visual report and a two-minute walkthrough that reporters and practitioners can embed or cite.
- Issue a focused data story to 15 relevant reporters, newsletters, podcasts, and analyst writers. Lead with the result and methodology.
- Hold one public demo or small roundtable on unsafe retries and action reconciliation; publish the recording and transcript.
- Review Search Console query/page pairs and rewrite titles or descriptions only where impressions exist and CTR is weak.

**Week 4 outcome targets**

- 80% or more of the 10 priority URLs indexed.
- 100–500 cumulative non-branded impressions is a healthy early range; record the actual result without treating the range as a promise.
- Five or more non-branded queries visible in Search Console.
- Three independent referring domains, with at least one editorial mention.
- AEO citation in at least 2 of 30 benchmark prompts is an early signal.
- At least one qualified founder conversation attributed to organic, AI referral, Product Hunt, or earned media.

## Week 5 — Build one vertical authority cluster

**Dates:** October 28–November 3  
**Goal:** Win a narrow use case before expanding the category.

- Select the vertical using evidence from weeks 1–4: query impressions, tour engagement, founder conversations, and Product Hunt feedback.
- Default wedge if evidence is inconclusive: RevOps/vendor operations controlling CRM writes and external communication.
- Publish one vertical hub, two failure-mode pages, one workflow template, and one demo path that all use the same vocabulary and proof.
- Secure two subject-matter reviews or quotations from operators in that vertical.
- Pitch the vertical story to its trade publications and practitioner newsletters.

**Exit criteria**

- One complete query-to-proof cluster exists for a single ICP.
- At least two pages enter the top 50 for a relevant non-branded query, subject to Search Console data availability.
- The selected vertical generates a founder conversation, a repeat visit, or materially higher tour completion than site average.

## Week 6 — Add customer evidence and evaluation content

**Dates:** November 4–10  
**Goal:** Help an active evaluator understand when LoopLabs fits and what production proof still requires.

- Publish the first named design-partner story, or an anonymized implementation diary if permission is unavailable.
- Publish an honest evaluation guide: action control versus observability, identity, model gateways, and prompt guardrails.
- Add a security and architecture page with deployment boundary, data handling, supported proof, and current limitations.
- Add authoritative booking completion tracking through the scheduling webhook.
- Ask five customers or practitioners for factual feedback, not promotional testimonials.

**Exit criteria**

- One first-hand implementation artifact is live.
- Founder-conversation conversion is measurable end to end.
- At least one external expert or customer links to, quotes, or shares the evidence.
- AI answers describe LoopLabs accurately in at least 80% of appearances.

## Week 7 — Compound authority through PR and partnerships

**Dates:** November 11–17  
**Goal:** Earn corroboration from sources that search and answer engines already trust.

- Package the benchmark, vertical evidence, and founder point of view into three distinct pitches: security, operations, and agent infrastructure.
- Pursue guest appearances, expert quotes, podcast discussions, community demos, and integration-partner content.
- Publish one joint technical walkthrough with a relevant tool, identity, workflow, or observability partner.
- Refresh the best-performing article with Search Console query language, new evidence, and clearer proof links.
- Reclaim unlinked brand mentions and ensure Product Hunt, YouTube, founder profiles, and social profiles use consistent entity descriptions and links.

**Exit criteria**

- Five or more quality referring domains in total.
- Two earned editorial or expert citations in total.
- AI/referral traffic has a measurable engaged-session rate and tour-start rate.
- At least one priority query reaches positions 11–20, treated as a directional goal rather than a guarantee.

## Week 8 — Consolidate winners and set the next quarter

**Dates:** November 18–24  
**Goal:** Stop weak work, strengthen proven clusters, and choose the next 90-day wedge.

- Compare every query cluster on impressions, rank movement, qualified visits, tour completion, and founder conversations.
- Merge or redirect duplicated intent; update winners with new screenshots, data, expert review, and internal links.
- Re-run all 30 AEO prompts and publish an internal citation/share-of-answer report.
- Decide which vertical, failure mode, and channel receive 70% of the next quarter's effort.
- Prepare the next original benchmark or customer proof release.

**Week 8 outcome targets**

- 90% or more of priority URLs indexed, excluding intentional noindex product workspace routes.
- 1,000–3,000 cumulative non-branded impressions is a useful validation range for a new niche domain; quality and trend matter more than hitting the range.
- 10 or more non-branded queries visible, with three pages in the top 20.
- Six quality referring domains and three editorial/expert mentions.
- LoopLabs cited in at least 15% of the fixed AEO prompt set and named as a relevant product in at least 10%.
- Three qualified founder conversations from organic search, AI referral, earned media, or partner sources.

## Content and PR rules

- Publish one strong local asset per week. Update a proven page before adding a weak page.
- Every claim links to a demo state, test result, primary source, or clearly labeled roadmap item.
- Every article includes a useful answer before the product pitch.
- Original screenshots, diagrams, benchmark data, transcripts, and implementation lessons are preferred over generic summaries.
- External distribution is adapted to the audience. The LoopLabs page remains canonical.
- PR outreach is researched and individual. Do not mass-email reporters or buy links.
- Do not create dozens of keyword variants, fake comparisons, unsupported customer claims, or synthetic forum mentions.
- `llms.txt` is maintained for clarity, but it is not treated as a Google ranking mechanism.

## Friday operating review

Every Friday:

1. Export Search Console pages and queries for the last 7 and 28 days.
2. Review PostHog acquisition → proof → founder-conversation funnels by source and landing page.
3. Run the fixed AEO benchmark and record citations and description accuracy.
4. Update the GTM ledger with shipped, indexed, distributed, cited, and converted status.
5. Select one page to improve and one evidence asset to ship next week.
6. Record one decision: continue, improve, consolidate, or stop.

This document is the standing LoopLabs GTM/SEO/PR plan. Future content and distribution work should use these goals, the repository research gate, and the Friday scorecard unless product evidence changes the strategy.

## Guidance behind the plan

- [Google: optimizing for generative AI features](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- [Google: creating helpful, reliable, people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)
- [Google: combining Search Console and analytics data](https://developers.google.com/search/docs/monitor-debug/google-analytics-search-console)
- [OpenAI: publishers and developers FAQ](https://help.openai.com/en/articles/12627856)


## Monday priority override — October 5–11, 2026

The [weekly evidence review](research/2026-10-05-weekly-growth-review.md) governs the next executor run. Product Hunt launch is canceled; all launch tasks above are historical planning, not current authorization. Prioritize one annotated fixed CRM-to-message provider-twin proof for COO/customer-operations owners, improving the existing pilot/overview path instead of adding vertical pages. Target five independent comprehension sessions and one qualified bounded pilot; no sessions or customers are claimed. Continue only with three documented native-control gaps and two explicit follow-ups; revise if native tools suffice or buyers only want bespoke automation. Fresh API event aggregates show substantial repeat CTA activity, not a trustworthy sequential funnel. Resolve outcome/QA measurement before asserting conversion. Fresh GSC/dashboard and the 30-prompt answer-engine baseline remain blocked by locked authenticated sessions; unavailable is not zero. See the review for channel dispositions, exact window, limitations, proof scope and stop conditions.


## Monday priority override — October 12–18, 2026

The [October12 weekly review](research/2026-10-12-weekly-growth-review.md) governs immediate work. Targets, not actuals: two confirmed qualified bookings, one attended qualified conversation, three independent operator sessions and one bounded-pilot decision. Improve the existing CRM-to-message proof-to-call scope and authoritative booking correlation before expanding distribution. Customer-operations/RevOps ownership remains provisional; anonymous activity and answer-engine outputs do not validate demand. Perplexity30 and Gemini4/30 observations are preserved; recover only remaining prompts. The nine-video inventory is historical and Product Hunt remains canceled. Release the existing scope correction only under standard engineering gates. Stop broad articles/PR if the native stack suffices, owners cannot explain the action boundary, integration ownership is absent or no qualified next step follows the three sessions. The review lists every overdue action and its disposition.


## Monday priority override — October 19–25, 2026

The [October19 review](research/2026-10-19-weekly-growth-review.md) governs the next executor. Targets, not actuals: one confirmed qualified booking, one attended qualified conversation, two independent operator evaluations and one explicit bounded-pilot fit decision. Prior2/1 targets were not evidenced. Keep the CRM-change/held-customer-message wedge provisional; no winning persona or channel is established. Advance the measured private booking receiver into the actual sales/tenant/API/deployment contract, including exact route restrictions and an authorized intake measurement path. Do not create another standalone normalizer, repeat empty account settings or count test reservations. Reuse existing bounded proof and the October12 operator worksheet; private introductions need named-recipient authorization. Align sales payment wording with deployed scope. Only then consider one gated owned-channel adaptation with canonical tagged links; no new generic SEO page or canceled Product Hunt action. Stop distribution if native tools suffice, no owners/integration access exist, fewer than two evaluators understand the held send, or no qualified accepted next step follows two evaluations. Receiver failure byOctober21 requires exact acceptance failure and containment; no owners byOctober22 requires two named introductions, not more articles.


## November 2 weekly decision — October 26–November 1 review

Current execution follows [the November 2 review](research/2026-11-02-weekly-growth-review.md). GSC Web, latest fully reported October 25–31 versus October 18–24: 179/67 impressions, 0/0 clicks, relevant query-v1 impressions 16/4, exact brand 1/0. October 4–31 has 370 impressions and 1 click; an equal prior 28-day comparison is unavailable. Preserve November 18 stretch targets of 100 impressions, 5 clicks and 20 relevant nonbranded impressions. Confirmed qualified bookings and attendance remain unknown. Native labeled QA ingestion and temporary event-level exclusion are now observed on release f6e77f9; saved funnels and historical founder coverage remain open. The HTTP homepage still returns 522.

Weekly targets remain 1 qualified booking, 1 attended qualified conversation, 2 independent operator evaluations and 1 pilot-fit decision. Target an automation/platform owner with consequential writes. Use one existing workflow evidence worksheet covering exact approval, state ownership and verification before retry. Distribution is one gated founder LinkedIn adaptation; no new article, paid renewal or private outreach. Next executor: finish issue156 saved-funnel QA exclusion, then HTTP diagnosis or existing receiver/current-main installer acceptance if account-gated. Preserve the 30 completed Perplexity benchmark responses; recover other engines without repeating them. Preparation-v5 API proof is bounded sandbox evidence, with browser, two-human, live-Meta and enterprise acceptance unproved. The review records activity decisions and unchanged November 4/18 checkpoints.

### November 2 nightly handoff

Both existing saved PostHog funnels now retain the internal/test-user switch and event-level QA exclusion. Matched native labeled QA verified exclusion at the first step. The public direct booking-link path emitted a CTA event without the old tour prerequisite; on the same QA events the old founder funnel measured1→0→0 and the corrected two-step definition1→1. Existing insight h2sNJQ70 is now “Visitor to booking-link intent,” with explicit non-booking limits and a November2 definition break. Do not compare its rate with the old tour-gated definition. Historical untagged QA and independent-buyer coverage remain unknown.

The existing [operator checklist](research/2026-10-12-operator-conversion-checklist.md) now includes one workflow/version owner, authority, tool/record scope, exact approval, uncertain effects and safe retry. Preparing it counts no participants. Next: evaluate the separate proof-tour event/route contract, identify declared founder/test device coverage, and use two independent operator sessions to test an unmet native-stack problem. Retain all weekly numeric targets. No new public asset or app deployment; last verified app releasef6e77f9. Weekly review PR160 merged ascedd33b; account metrics/settings are separate evidence.


### November 4 execution checkpoint

See [dated SEO and proof checkpoint](research/2026-11-04-seo-checkpoint.md) and [current SEO plan](research/2026-10-21-seo-aeo-gtm-plan.md). Web October27–November2 versusOctober20–26:158/110impressions,3/0clicks,primary-query-v1 12/8impressions. OriginalNovember18targets100/5/20 retained. Taxonomyindexed24/14page impressions,0clicks; consolidate, no new variants. Existing fixedUTC PostHog intent preview39/0 is not qualified bookings. Prior28dayhistory/currentproofcapture/QAcoverage/qualifiedoutcomes remain unverified. Improve exact approval/effect evidence and current proof capture; continuecategorylinks; stop paidrenewal/canceledPH.


## November30 weekly review and next90day operating plan

Review period: November23–29,2026 Pacific. This supersedes the expired eight-week activity calendar with an evidence-led plan for November30,2026–February27,2027. The November11–18 sprint remains closed; no deadline, quota, outreach authority or held engineering work is renewed. Raj's CISO SEO/AEO priority and all exact-approval, source, writer, account, release and recipient holds remain binding.

Authenticated Search Console Web, all countries/devices, latest fully reported November22–28 versus November15–21: **179/290 impressions,2/0 clicks,1.1%/0% CTR,35.3/21.3 average position**. Last update displayed3.5hours ago; November29 excluded. These property dates are separate from the Monday–SundayPacific operating review. All47visible comparison query rows total81/115impressions and0/0clicks; query suppression prevents attributing the2propertyclicks to branded or nonbranded intent. All17page rows total181/292impressions and2/0clicks. The two clicks belong to the existing prompt-retention article and About page, one each; neither proves a CISO visit or booking. Frozen ciso-evaluation-v1 yields **5/8 relevant impressions and0/0clicks**: policy-bound ai agents3/7; ai agent audit trail insurance2/0; the insurer human-in-the-loop query0/1. No broadened industry/copilot totals are counted. The original relevant-query-v1 and November18targets remain unchanged; current strict-matcher re-evaluation is pending, not zero.

Equal28days November1–28 versus October4–31:734/370propertyimpressions,6/1clicks,0.8%/0.3%CTR,30/35.2averageposition. The79query-row and28daypage totals were not archived in full this run; no branded or relevant28day uplift claim follows from property totals. Topcountry sample showsUS129/153impressions, UK1click andCanada1click;57comparisoncountryrows not fully archived. Devices:desktop140/260impressions and2/0clicks,mobile38/30and0/0,tablet1/0and0/0. Links remain2external fromx.com and238internal. Overview shows37indexed/26notindexed; CoreWebVitals has no data, not a pass.

The exact private Actions query URL still reports indexed though robots-blocked, with October9storedcrawl. Permanent exclusion remains unaccepted; do not resubmit removals or weaken sign-in. PR171source62ed01e passed its earlier localquality/identical-sourceCI but remains undeployed behind the existing expired observation-certificate issuer-location dependency. The two guides still showed old titles in November29HTTPreceipts. No new deployment, recrawl request or refreshed-content indexing acceptance is claimed.

The saved PostHog visitor-to-booking-link intent funnel, unique persons, sequential7day conversion, configured internal/test and labeledQA exclusions: November22–28UTC12visitors/0booking-link persons versus22/0priorweek. Exact November1–28UTC126/0 versus53/0under equal previous-period selection. The November2definition break and unknown untaggedQA prevent commercial rate conclusions. Saved Last30days/No comparison was restored and visibly128/0; it includes partialNovember30. Proof completion, qualified bookings and attended conversations remain unverified, not inferred from this funnel.

Fixed30prompt Perplexity Search/incognito benchmark: **3/30 rendered answers cite LoopLabs URLs**, versus0/30observedNovember23. The citations are the existing stale-CRM, supplier-payment dual-approval and above-limit refund pages. These are inline source labels/citations, not a product recommendation, production acceptance, GoogleAIOverviewresult or market share. Free automaticPropreview and unspecified model limit comparability. ACP-01displayedanswer ended mid-sentence despite Finished. Exact prompts/session pointers and positiveURLs are saved; full answers and exhaustive citations are not archived. Other engines remain unmeasured this week. No unsupported citation-rank claim.

Changed decision: improve the existing narrow workflow proof paths that are actually being cited before adding another generic CISO article. The search pattern is a small observed signal, not validated buyer demand. One warm operator's actual feedback on a synthetic reference also asks to distinguish cached status, fresh database status and trusted state; the existing receipt owner must inspect the current display before any UI/configuration change. Preserve synthetic/provider-twin versus native/customer acceptance boundaries.

### Primary week: November30–December6

- Outcome: one reviewed, claim-accurate acquisition-to-proof-to-intake path on the existing stale-CRM page, with an exact proposed change or explicit hold and owner receipt. Activate the already approved CISO guides only after the unchanged issuer dependency is resolved through the normal release. Do not create substitute blogs while release is blocked.
- Persona and cluster: security/agent-platform evaluators responsible for consequential CRM and external-send actions; stale source state, exact approval and uncertain-send recovery. Search impressions do not identify a CISO.
- Proof asset: existing stale-CRM blocked-action page linked to the existing bounded proof and its limitations. Reuse the two approved CISO guides; retain supplier-payment/refund citations as separate observations.
- Distribution: canonical looplabs.run pages through existing organic search/answer citations. No new private outreach or scheduled send. Owned-channel adaptations remain behind strict RawReply and existing approval gates.
- Conversion experiment: audit whether a visitor can move from the cited stale-CRM answer to one concrete proof and the existing Bring one workflow intake, with clear prototype/twin limits. Improve one observed missing link or ambiguity only after source/proof/overlap review; do not infer a UX gap before inspecting. Use labeledQA exclusions and the existing attribution owner, not a parallel tracker.
- Weekly targets, not actuals:1confirmed qualified founder booking and1attended qualified conversation through authorized existing conversations or organic intake. Record discovery, proof engagement, accepted request, booking, attendance and pilot separately. Current week actuals are unverified. Retain December22stretch targets50relevant nonbrandimpressions/5relevantclicks/latest7days and1qualifiedorganicbooking/1attendance; do not lower historicalNovember18targets.
- Stop conditions: no source/proof match, unsupported live/enterprise claim, held writer, missing recipient approval, or unresolved release dependency means hold that mutation. If relevant impressions arrive without clicks, inspect intent/snippet first; if visits do not reach proof, inspect path; if proof does not produce qualified requests, revise offer/fit before content volume. Do not rerun passed proofs or repeatedly request indexing.

### 90day checkpoints and conditional work

| Period | Measurable decision and next action | Acceptance and stop rule |
| --- | --- | --- |
| Nov30–Dec22 | Finish existing release prerequisite, inspect exact URLs after activation, review one cited workflow path, measure fixed weekly7/28day windows and AEO prompts. | December22compare retained targets with actuals. Source merge/build is not activation or indexing. If blocked, keep exact dependency and independent measurement; no security bypass or replacement authority. |
| Dec23–Jan19 | Improve the strongest existing workflow/query path from relevant clicks and firsthand owner feedback; keep one canonical page per intent. | Continue only with observed proof engagement or a concrete owner workflow. Targets1qualifiedbooking and1attendance per week remain stretch goals, separately reported. Stop new variants if conversion attribution or proof scope is unresolved. |
| Jan20–Feb16 | Reuse one accepted bounded workflow and its measured failure contract for an evidence-backed proof improvement; prepare earned distribution only after facts and scope pass. | Customer agreement, owner, concrete workflow and next validation step must be explicit. No live integration, customer result or native-agent acceptance inferred from twins or judge passes. No larger engineering authorization from this plan. |
| Feb17–Feb27 | Review complete90day evidence: relevant discovery, qualified progression, retained promises, releases, citations and experiment cost/age. Choose continue/improve/consolidate/stop. | Preserve misses and original definitions. Renew a tactic only from evidence; no automatic content quota or outreach-pilot renewal. |

Prior activities: **continue** fixed measurements, narrow cited proof pages and existing owner promises; **improve** release recovery, proof-to-intake clarity and source-state presentation; **consolidate** adjacent article ideas and stale weekly wrappers into the current action queue without erasing history; **stop** canceled ProductHunt, repeated blocked writer/deploy/index requests and counting tests as demand. All59nonterminal queue records were aged/reviewed privately with owners and next-evidence tasks; recipient-specific holds remain private. MissingNovember28account execution stays unverified afterNovember29boundedreconciliation, not backfilled success.

Restaurant watch: fresh November30thread still exposes bot/promotion and a moderator-removed comment plus founder follow-up; no new visible firsthandowner/operator volume, tool stack, complaint need, pilot/pay willingness or integration constraint. Historicalsecondhandbaseline preserved. Keep weeklywatch, nextDecember7; no restaurantpage/contact/pilot from this observation. ProductHunt canceled; YouTubeterms hold unchanged. New referral, channel-outcome and proof-event attribution remain unmeasured where not observed.

The full evidence and action review are retained in the private operating records. This plan and benchmark update do not deploy product changes or establish SEO causality.

### December 7–13 weekly decision

Search Console Web property comparisons showed 177 impressions and 0 clicks versus 179 and 2 in the preceding seven-day window. CTR was 0% versus 1.1%, and average position was 27.5 versus 35.3. The 28-day comparison showed 779 impressions and 2 clicks versus 398 and 4, with CTR of 0.3% versus 1.0% and average position of 28.8 versus 34.4. The dated charts confirmed November 29–December 5 and November 8–December 5. Their equal preceding windows are November 22–28 and October 11–November 7. Search Console reported a four-hour update lag. Across 40 visible query rows, the frozen CISO segment had 3 impressions versus 5 and zero visible clicks in both periods. The historical strict and branded segments each showed zero impressions and clicks in the visible rows. Google withholds some query data. Current proof engagement, qualified bookings, and attendance remain unverified. The prior three Perplexity citations are historical evidence. The December 22 targets and the frozen query definitions stay in force.

- **Outcome and persona.** Advance one reviewed proof-to-intake path for the security or agent-platform owner evaluating a stale CRM write or an uncertain downstream send. The current search totals do not establish who searched or why clicks fell.
- **Asset and distribution.** Reuse the cited stale-CRM page and its bounded proof through canonical organic search and answer-engine references. The production stale-CRM page returned HTTP 200 with a self-canonical. Its visible workflow-related links included the generic demo and contact-sales, with no direct bounded CRM proof link in the rendered link inspection. Continue the existing PR 172 review. Its candidate labels the prepared simulation and points to the platform overview and one-workflow intake. It does not add a direct link to an interactive CRM scenario. The old demo URL redirects to the control plane. Keep the separate refreshed CISO guides behind the existing issuer dependency.
- **Conversion experiment.** Walk the existing stale-CRM proof path as a visitor and check whether the proof explains the stale-source stop and leads to the existing one-workflow intake. Record the landing, proof interaction and intake CTA separately through existing instrumentation with QA excluded. If the path is clear and event coverage is sufficient, measure it before proposing a new change. Bookings and attendance require separate owner evidence. Targets for the week are one confirmed qualified booking and one attended qualified conversation.
- **Disposition and stop conditions.** Continue fixed-window measurement, the stale-CRM review and current owner promises. Improve event coverage only if a verified gap blocks stage measurement. Consolidate overlapping article ideas into the current proof path. Stop variants without relevant discovery or a concrete workflow need, and preserve all recipient, launch, writer and release holds. If release remains blocked, collect fresh evidence on the currently served path and leave the validated draft under its existing review owner.

### December 14–20 weekly decision

Search Console Web for December 6–12 recorded 161 impressions, 0 clicks, 0% CTR and average position 25.8. November 29–December 5 recorded 177 impressions, 0 clicks, 0% CTR and position 27.5. November 15–December 12 recorded 807 impressions, 2 clicks, 0.2% CTR and position 26.6 versus 511 impressions, 4 clicks, 0.8% CTR and position 35.6 for October 18–November 14. Search Console showed a 3.5-hour update age and December 12 as the last reported day. Position improved while clicks fell in the longer comparison.

Across 39 visible query rows, impressions were 57 versus 52 and clicks were zero in both seven-day windows. The frozen CISO segment recorded 1 impression versus 3 and zero visible clicks in both windows. Visible branded and historical strict-query matches were zero in both windows. The 23 visible page rows had 165 versus 188 impressions and zero clicks. These dimensions have different coverage from the property totals. The insurance-governance landing had 30 impressions versus 43 and zero clicks in both weeks. The single relevant CISO impression came from a query about human oversight when AI agents process insurance claims. Searcher role, buyer pain and qualified demand remain unverified.

- **Outcome and persona.** Advance one review of the existing refund proof-to-intake path for a security or platform owner responsible for an automated support workflow. Focus on exact approval and recovery when the provider response is lost. Keep December 22 stretch targets and the original November 18 scorecard.
- **Proof and distribution.** Use the existing canonical refund guide and its bounded provider-twin evidence. The adjacent timeout policy claim conflicts with the reproduced case where a refund was applied before its response was lost. The current editorial action covers the existing draft, adjacent claims and proof links. Continue organic search and answer-engine discovery for this canonical path. Preserve the separate stale-CRM review and CISO guide release prerequisite.
- **Conversion experiment.** After editorial approval, verify that a visitor can understand the reconciliation evidence and reach one-workflow intake. Measure landing, proof interaction and accepted intake separately using existing events with QA excluded. Confirm booking and attendance from owner evidence. Weekly targets are one qualified confirmed booking and one attended qualified conversation. Fresh PostHog, booking and attendance actuals and fixed-prompt answer-engine results are unavailable in this review.
- **Disposition and stop conditions.** Continue fixed-window measurement and existing owner promises. Improve the cited refund proof and its intake path. Consolidate overlapping topics into current canonical pages. Pause additional articles or distribution variants while relevant discovery is sparse and proof scope or release remains unresolved. Stop any change that requires unsupported provider claims or unresolved editorial, release or recipient approval. Keep the canceled Product Hunt launch and existing YouTube terms hold closed to execution.

### December 21–27 weekly decision

Search Console Web for December 13–19 recorded 68 impressions, 0 clicks, 0% CTR and average position 34.1, versus 161 impressions, 0 clicks, 0% CTR and position 25.8 for December 6–12. November 22–December 19 recorded 585 impressions, 2 clicks, 0.3% CTR and position 30.2, versus 734 impressions, 4 clicks, 0.5% CTR and position 29.9 for October 25–November 21. The report showed a three-hour update age.

The 31 visible seven-day comparison queries recorded 23 versus 57 impressions and zero clicks. The frozen CISO segment recorded zero versus one impression and zero clicks. Visible branded and historical strict relevant queries recorded zero in both windows. The 89 visible 28-day query rows recorded 213 versus 315 impressions and zero clicks. CISO impressions were 9 versus 26, historical strict relevant impressions were 0 versus 16, and branded impressions were 0 versus 6. The two property clicks did not appear in visible query rows. Page dimensions reported 68 versus 165 impressions across 16 rows and 602 versus 773 across 31 rows. Neither comparison establishes buyer role or qualified demand.

Index coverage reported 37 indexed and 28 excluded pages as of December 17. Core Web Vitals lacked field coverage for both device types. Both refreshed CISO guides remain behind the existing issuer dependency, so indexation of the approved refreshes is unverified. Ahead of the December 22 checkpoint, the measured seven-day relevant search counts were below the retained 50-impression and 5-click targets. Qualified organic bookings and attendance were unverified. Preserve the original November 18 scorecard and December 22 goals. Current PostHog, fixed-prompt answer-engine results and proof engagement were unavailable in this review.

- **Outcome and persona.** Obtain one editorial disposition on the existing refund guide and intake path for a security or platform owner overseeing automated support refunds. Focus on approval and provider reconciliation after a lost response.
- **Proof and distribution.** Use the existing canonical refund guide through organic search and existing answer citations. Require the same-page copy and structured data to distinguish the exact approval, what the provider twin's record readback proves, and the limits of settlement claims. Verify the proof link reaches the stated evidence. The current production demo link does not lead to refund proof. Preserve the existing editorial and release gates.
- **Conversion experiment.** Once approved and deployed, verify one journey from guide to bounded proof to one-workflow intake. Use the existing funnel events with QA excluded. Capture accepted intake, confirmed qualified booking and attendance separately. Weekly targets are one confirmed qualified founder booking and one attended qualified conversation.
- **Disposition and stop conditions.** Continue fixed-window measurement, exact URL monitoring and existing owner promises. Improve the refund proof path through the current editorial action. Consolidate related query ideas into existing pages. Pause added variants while relevant clicks remain unobserved and current claims await review. Stop publication on unsupported provider claims or unresolved editorial and release requirements. Keep stale-CRM in its separate review and preserve the canceled launch and account holds.
