# Designing the Post-AI Enterprise

**What Factory Electrification Teaches Us About Rebuilding Organizations Around Persistent Obligations**

**Author:** Ashton Mozano ([ash@keyexchange.org](mailto:ash@keyexchange.org))  
**Date:** December 2026 · Architecture Monograph  
**Companion:** [Print PDF](./designing-the-post-ai-enterprise.pdf)

---

## Executive Summary: How Late Can the School Change Its Order?

A school sends its uniform supplier a corrected roster. Two names have changed, and one student needs a different size. The truck leaves tomorrow. The factory has already printed the work order. Has anyone started stitching?

That last question matters more than how fast the supplier can answer an email. Before the first stitch, a correction costs a few minutes. After it, a replacement can consume the last blank in that size, displace another school's order, or miss the truck. A faster reply helps only if the factory can still act on it.

This concrete test frames the real design problem of enterprise AI: **How close to dispatch can an organization accept a change and still deliver the right outcome on time, at the agreed cost, without breaking another promise?**

Most enterprises are not yet organized around that question. In a U.S. Census Bureau working paper revised in October 2026 covering more than 117,000 employer firms, **64% of U.S. businesses using AI reported none of the organizational adjustments listed in the survey**; roughly 15% reported developing new workflows, and only about 10% reported any human task replacement [18]. Linked survey and administrative records covering workers and workplaces in exposed occupations in Denmark (revised March 2026) tell a parallel story: Rapid workplace uptake and new oversight duties, yet estimated effects on earnings and recorded hours were bounded within 2% in magnitude across the first two years of generative AI adoption [26]. Earlier field studies and randomized experiments across 2020–early-2026 model generations likewise showed uneven gains, with workers advancing sharply on some tasks while slowing or erring on others [14, 15, 16, 22, 24, 25].

By late 2026, raw model capability is no longer the sole constraint. On METR's *Time Horizon 1.1* software benchmark (last model addition May 8, 2026; maintenance freeze noted September 8, 2026), three early-2026 production models reached a predicted 50% success rate on tasks taking human experts **5.7 to 12.0 hours**—up from 4 minutes for GPT-4 in 2023, with a fitted doubling time of roughly 129 days since 2023 across estimates at or below METR's 16-hour reliability ceiling [21]. On OpenAI's *GDPval* evaluation across 44 occupations and 9 U.S. GDP sectors, top models approached expert deliverable quality on self-contained work products (with Claude Opus 4.1 winning or tying human experts on 47.6% of gold-subset comparisons) [27]. Simultaneously, some open-weight models can run on infrastructure an organization controls—for example, Alibaba's Apache 2.0 **Qwen4-35B-A3B** (December 2026; 35 billion language-model parameters with 3 billion active per token, plus 20 billion n-gram embedding parameters and 2 billion multi-token prediction parameters—roughly 57 billion total checkpoint parameters across 113.65 GB of published BF16 weight files—and a native 1,048,576-token context window) [28]. Running inference locally can avoid sending prompts to an external model provider, though whether it reduces all-in cost or keeps sensitive records on site depends on hardware sizing, quantization, workload throughput, power, and every connected tool, log, and backup service. Yet demanding a predicted **80% success rate** instead of 50% on those same three early-2026 production models still cuts the corresponding human-expert task-difficulty horizons by **roughly 4× to 10×** (down to **0.9 to 1.5 hours**) [21]. These figures measure task difficulty in human hours; they do not establish how long an agent can run unattended or whether a customer promise will be kept—and binding operational contracts often specify targets such as 95%–99.9% verified fulfillment after intervention and recovery (used here as illustrative examples). No study yet proves an entire enterprise run on the architecture proposed here.

Against that sober empirical baseline, this monograph advances three arguments:

1. **Design around the persistent obligation, not the task.** Every enterprise maintains continuing promises to customers, employees, and regulators. A *persistent obligation* has four explicit parts: a named owner, a verifiable condition with clear start and end boundaries, hard limits on authority and spend, and external evidence showing whether the condition holds. Tickets, queues, and approval chains are mechanisms for keeping promises. They are not the promise.
2. **Treat inherited structures as hypotheses about scarce human attention.** Meetings, early batch cutoffs, annual plans, approval chains, and sampled audits evolved because human attention and coordination were expensive [7, 8]. When coordination costs fall, each structure must earn its keep again. Some will shrink or disappear; others protect physical, legal, or human limits that remain unchanged.
3. **Separate process redesign from delegated autonomy.** Redesigning stock, timing, and records around ordinary deterministic software is the baseline investment. An AI assistant inside the old workflow is a second investment. Granting an agent authority to act inside the redesigned workflow is a third. Each must beat the simpler option after review, error, and recovery costs are counted.

By *post-AI*, I mean the point at which securing access to a capable model stops being the primary strategic question, much as securing access to electric current eventually stopped being one. With both frontier cloud systems and openly licensed models deployable on organization-controlled infrastructure [28], that architectural question is already live: Which decisions can an organization safely defer until better information arrives, and what controls keep accountability intact when execution changes shape?

> **Keep responsibility for the promise stable. Let the way the work gets done change with the circumstances.**

Sections 1 and 2 examine what industrial electrification actually teaches and how to audit inherited structures. Sections 3 through 5 lay out the control loop, seven responsibility layers, and organizational topology. Sections 6 and 7 work the model through physical uniform manufacturing and enterprise IT onboarding. Sections 8 and 9 analyze firm boundaries, cross-boundary liability, management, and workforce apprenticeship. Sections 10 through 13 detail seven failure modes, a realistic brownfield transition path across the Productivity J-Curve, rigorous measurement, and the frontier of work that previously cost too much to perform.

---

## 1. What Changed in the Mill, and Where the Analogy Breaks

In a nineteenth-century mill powered by water or steam, a central engine turned long iron line shafts spanning every floor, and leather belts carried torque from those shafts to individual machines [1]. Machines stood where the overhead shaft could reach them, not where material moved most cleanly. Friction absorbed substantial energy before a thread was spun, and a failure along the main line could idle an entire floor [1].

Electrification arrived through three distinct arrangements, not a single uniform leap [1, 3, 4]:

- **Central substitution** bolted an electric motor onto the existing long line shaft. The power source changed, while the shaft-bound floor plan remained.
- **Group drive** replaced the main line with shorter shafts, each powered by its own motor serving a cluster of machines. Transmission losses fell, and an idle section could stop without halting the mill.
- **Unit drive** mounted an individual motor on each machine. Once copper wire replaced iron shafts, machine placement followed the sequence of material flow rather than the reach of a belt, and transmitted electric power allowed new mills to sit away from riverbanks and floodplains [1, 3, 4].

| Arrangement | Path of power | What could change |
|---|---|---|
| Mechanical shaft | Central steam engine or waterwheel to long overhead shafts | Baseline: Machines cluster near the shaft |
| Central substitution | One electric motor driving the existing long shaft | Power source only; layout and shared line remain |
| Group drive | One electric motor per shorter shaft serving a machine cluster | Sections stop and start independently; lower idle friction |
| Unit drive | One electric motor mounted directly on each machine | Plant layout follows material flow; machines run only when needed |

*Table 1. Four factory power arrangements and the constraint each relaxed [1, 3, 4].*

![Figure 1. Four stages of factory power distribution mapped to enterprise operating models.](./assets/diagrams/fig1-textile-evolution.svg)

Historical records warn against turning this transition into a neat ten-year parable. In U.S. cotton goods (including small wares), motors running on *purchased* electricity rose from 2,081 of 795,834 primary horsepower in 1899 (0.26%) to 108,512 of 1,296,517 primary horsepower in 1909 (8.37%), while steam still supplied 67.1% and water 23.4%, with water still leading in Maine and Virginia [3]. Across all U.S. manufacturing in 1909, purchased electricity accounted for 1,749,031 of 18,675,376 primary horsepower (9.4%), while total electric motors reached 4,817,140 horsepower when including 3,068,109 horsepower generated inside establishments (a secondary rating that cannot be added to primary power without double-counting) [3]. Those census counts measure installed capacity, not output per labor hour or waiting time inside any single plant.

The productivity record also differs sharply by sector. In historical reconstructions drawn from John Kendrick's series and reported in Edquist and Henrekson's Table 12, U.S. **all-manufacturing** output per labor hour accelerated from 1.1% per year in 1909–1919 to 5.4% per year in 1919–1929 (total factor productivity rising from 0.3% to 5.1%) [4]. **Textiles**, however, did not follow that abrupt jump: Textile output per hour rose more steadily from 1.7% per year (1909–1919) to 2.4% (1919–1929), before surging to 4.3% per year in 1929–1937 (with TFP moving from 0.9% to 2.9% to 4.5%) [4]. Descriptive sector growth rates do not isolate the causal effect of electrification alone, yet they illustrate how unevenly industries adjusted. Meanwhile, county-level research comparing pre-electric energy-intensive industries by proximity to early hydroelectric plants from 1890 to 1940 finds rapid local productivity gains alongside capital investment and organizational change, with output and employment expanding most strongly in industry–county cells that began with smaller mean firm size [23].

Taken together, the work of Warren Devine [1], Paul David [2], Harald Edquist and Magnus Henrekson [4], Martin Fiszbein and colleagues [23], and Erik Brynjolfsson, Daniel Rock, and Chad Syverson [5] yields a narrow, durable lesson rather than a fixed timetable. Buying a general-purpose technology and redesigning buildings, routines, and skills around it are separate investments. Because complementary intangible investments are largely unmeasured (or treated as current expense rather than capital) in national accounts before their returns arrive, measured productivity often lags or dips along a *Productivity J-Curve* before rising [5]. Yet a slow aggregate curve is fully compatible with faster gains wherever new facilities or unconstrained teams build cleanly from the start.

That same caution applies to the 64% Census figure cited in the summary [18]. One interpretation is that most adopting firms are bolting electric motors onto legacy shafts. Another is that many firms found bounded, useful tasks that require no structural rebuild. Survey totals cannot settle which reading applies to a given company; only inspecting the binding constraint in the work itself can.

Late-2026 open-weight releases widen those deployment options further. Just as smaller electric motors eventually gave plants an alternative to centralized steam shafts, openly licensed models—such as December 2026's Apache 2.0 `Qwen4-35B-A3B` [28]—can be served through standard inference engines on infrastructure an organization controls rather than solely through metered third-party APIs. Local deployment remains an engineering option subject to measured hardware capacity, quantization, context-length throughput, total operating cost, and end-to-end data-flow verification across connected services—not an automatic guarantee of lower cost or privacy. Even so, as capable models become easier to host privately or procure competitively, durable advantage shifts toward redesigning work and verification.

Finally, the electrification analogy breaks at one decisive point:

> **An electric motor does not need to understand the business objective to deliver reliable torque. An AI agent can misunderstand its objective, fabricate a fact, optimize a proxy metric, or confidently execute a harmful plan.**

Because software agents can fail plausibly and at speed, authority boundaries and independent verification are not optional add-ons. They are half the architecture.

---

## 2. Identify the Driveshafts, and What Must Survive Them

Before redesigning anything, an enterprise must separate structures that serve inherent physical, legal, or human requirements from structures that exist mainly to cope with scarce human attention.

Herbert Simon showed that organizations build hierarchies, cutoffs, and standard rules because human decision-makers face bounded rationality: finite attention, incomplete information, and limited time [7]. Alfred Chandler documented how managerial hierarchies arose in the nineteenth and twentieth centuries precisely because coordinating high-throughput production exceeded what spot markets and small proprietorships could manage [8]. Both accounts point to the same discipline: Before removing any routine, identify the constraint it solved and ask what breaks if it disappears.

Return to the uniform manufacturer that locks every school's roster six weeks before delivery. A production manager can give two sound reasons. Purchasing needs a reliable garment count to buy fabric. Embroidery needs verified spelling for each student's name. Only the second decision requires the names. Collapsing both into one early cutoff spares human planners from tracking rolling revisions, and forces every school to pay the price through an inflexible deadline.

| Existing structure | Cognitive or coordination limit behind it | Alternative to test | What still requires human or fixed structure |
|---|---|---|---|
| Departments and silos | Deep expertise takes years to build and is hard to transfer | Capabilities assembled around active outcomes with shared institutional memory | Professional standards, mentoring, and a stable home for craft |
| Management hierarchies | Limited human span of attention and coordination | Distributed authority within explicit budget and risk limits | Accountability for contested trade-offs and legitimate authority |
| Status meetings and reports | Rebuilding shared context across teams is expensive | Continuously maintained operational state with on-demand evidence | Negotiation between parties with competing interests |
| Tickets and queues | Scarce specialists need work batched and prioritized | Continuous state observation and proactive resolution | An open human channel to report needs the system cannot see |
| Approval chains | No leader can review every routine transaction | Deterministic policy checks paired with reversible actions | Explicit sign-off on irreversible, high-cost, or contested decisions |
| Batch runs and early cutoffs | Reconciling individual changes consumes planner hours | Smaller decision units and delayed customization | Physical machine changeover times and carrier pickup deadlines |
| Annual planning | Replanning budgets and capacity carries high fixed cost | Continuous, event-driven resource reallocation | External commitments to investors, suppliers, and staff requiring fixed dates |
| Screen-bound enterprise apps | Humans need forms, menus, and queues to operate databases | Typed, programmable business capabilities | Human oversight interfaces for inspection, challenge, and intervention |
| Sampled and periodic audits | Manual transaction review is slow and costly | Continuous automated control checks wherever evidence exists | Independent assurance structurally separate from operations |
| Fixed business hours | Human cognition requires rest and shift rotation | Continuous automated monitoring and bounded routine handling | People still need rest, plus clear escalation coverage for exceptions |

*Table 2. Ten inherited enterprise structures, the limits behind them, alternatives to test, and the elements that remain.*

Read the third column as a list of hypotheses to test, and the fourth as a guardrail against naive deletion. A meeting whose only purpose is copying figures from one spreadsheet to another can go. A meeting where two schools negotiate who can accept a split shipment still serves a real human conflict; fresher data shortens the conversation without replacing it.

In 1990, Michael Hammer warned companies not to automate legacy workflows without questioning why they existed [11]. Putting an AI agent inside every box on the existing organizational chart repeats that error: It speeds up the driveshaft while preserving the dependency that makes customers wait.

---

## 3. From Completed Tasks to Persistent Obligations and Closed-Loop Control

A task ends when someone marks it complete. A business commitment does not. Closing a purchase order does not keep a depot stocked. Closing an incident ticket does not keep a service reliable. That distinction holds even in an organization that uses zero AI.

| Traditional enterprise task | AI-assisted task | Persistent obligation owned by the enterprise |
|---|---|---|
| Clerk processes a purchase order | Assistant checks the order against a quote | Required materials remain available within budget and lead-time limits |
| Technician resolves an incident | Assistant summarizes diagnostic logs | Service remains within its reliability commitment |
| Recruiter fills an open requisition | Assistant screens resumes and drafts outreach | Team maintains the capabilities needed to deliver its work |
| Analyst prepares a periodic forecast | Assistant flags anomalies in forecast inputs | Capacity and inventory adjust continuously to shifting demand |
| Auditor samples past transactions | Assistant highlights high-risk entries for review | Controls operate continuously and exceptions are verified closed |
| Manager updates a project schedule | Assistant drafts revised milestone status | Agreed outcome lands within cost, quality, and timing limits |
| Counsel reviews a standard contract | Assistant extracts clauses and dates for review | Every contractual duty has an owner and verified evidence of discharge |

*Table 3. Shifting the operating unit from discrete tasks to continuing obligations.*

Consider an everyday internal promise:

> Every authorized employee has the equipment, access, and services needed to perform their role, within security, financial, legal, and environmental limits.

To turn a broad aspiration into an operable **persistent obligation**, an organization must specify four elements before writing any workflow or selecting any model:

1. **A named owner.** One identifiable person answers for the promise, regardless of which mix of people, rules, or software performs the work.
2. **A verifiable condition with boundaries.** An observable state of the world with a clear start and end. The active IT readiness obligation applies while employment authorization is active (with any pre-start device or license holds governed under a separate pre-employment hiring authorization, Section 7). A role transfer changes what is required; a departure ends provisioning duties and initiates access revocation and device recovery.
3. **Explicit authority and exposure limits.** Hard caps on spending, inventory holds, and affected orders, plus a clear boundary specifying which actions require human approval.
4. **Independent external evidence.** A source outside the party doing the work that proves whether the condition holds or has drifted.

For the school uniform order, the account lead owns the delivery date and the active approved roster. The school names who may amend the roster. The factory defines the late-change window, cost ceiling, and the point beyond which a remake requires human sign-off. A packer verifies finished garments against the approved revision, and a named contact owns post-delivery remedies. Writing the obligation this way leaves room for a rule, a clerk, or a bounded agent to plan the work without blurring who must call the school if delivery is threatened.

### One Control Loop, Multiple Ways to Plan

Once obligations are explicit, work no longer starts only when someone files a ticket. It starts whenever observed reality drifts from what must remain true. That produces a six-step closed-loop control cycle:

1. **Observe** authoritative operational records and live signals.
2. **Detect** any gap between current reality and active persistent obligations.
3. **Propose** candidate plans matching current stock, capacity, lead times, and constraints.
4. **Authorize** each proposed action against deterministic policy, spend caps, and risk limits, routing anything outside bounds or in conflict directly to a human decision-maker.
5. **Execute** authorized actions through narrow, typed, idempotent capabilities.
6. **Verify** the outcome from independent evidence in the real world, feeding verified state back into step 1.

![Figure 2. Linear request pipelines contrasted with a six-step closed-loop reconciliation cycle.](./assets/diagrams/fig2-decision-loop.svg)

Continuous reconciliation is a well-established engineering pattern, not an AI invention. Kubernetes controllers compare observed cluster state against desired state and issue bounded actions to close the gap [17]; inventory reorder rules have worked the same way for decades. Adopting a closed loop is never, by itself, a reason to deploy a language model.

| Loop step | Deterministic rules and scheduler | Bounded agent on the identical loop |
|---|---|---|
| 1. Observe | Read approved roster, blank inventory, and machine status | Read the same authoritative records plus permitted change messages |
| 2. Detect | Flag missing fields, stock shortfalls, or schedule drift | Flag the same gaps and surface conflicting free-text requests |
| 3. Propose | Apply fixed substitution rules or route exceptions to a clerk | Draft candidate resolutions, cite conflicting entries, and request confirmation |
| 4. Authorize | Check sender authority, capacity, cost cap, and lease expiry | Enforce the identical checks strictly outside the model |
| 5. Execute | Atomically commit a time-bounded blank reservation through one authoritative allocator enforcing shared stock and caps, or halt | Invoke the identical idempotent reservation capability through the same authoritative allocator, or halt |
| 6. Verify | Reconcile inventory and inspect finished garment against approved roster | Require the identical external evidence and reopen any mismatch |

*Table 4. The same six-step control loop operated by deterministic software versus a bounded agent.*

A model earns a narrow role in step 3, and only for messy inputs. If a school uploads a clean, signed amendment file, deterministic rules suffice. If a school emails "use Tuesday's roster except for the two size swaps we discussed Friday," a model can locate the affected students, quote the discrepancy, and ask the authorized school contact to confirm. It must never guess a student's name by weighing which email sounds more plausible. In both designs, policy enforcement (step 4) and outcome verification (step 6) remain strictly outside the planner.

> **A planner proposes a course of action. Deterministic policy determines what it may do. Independent evidence outside the planner determines whether it worked.**

---

## 4. Seven Layers of Enterprise Responsibility

Keeping persistent obligations reliable requires seven distinct responsibilities. Figure 3 displays them as layers, yet they are organizational duties rather than seven software categories to buy. A small business can satisfy several of them with one existing system of record and a short written policy.

![Figure 3. Seven layers of responsibility in an obligation-driven enterprise.](./assets/diagrams/fig3-seven-layers.svg)

### Layer 1: Intent and Purpose

Humans decide why the organization exists, which promises it makes, what boundaries it will never cross, and how competing objectives trade off against one another. This layer encodes customer commitments, budget ceilings, ethical lines, legal duties, risk tolerance, and environmental targets as measurable conditions and delegated decision rights rather than sprawling task backlogs.

### Layer 2: A Current Model of Reality

A roster records what the school wants. An inventory ledger records which blanks the warehouse believes it holds. A machine controller records whether embroidery has started. No single database settles all three questions.

Every material fact in the operational model must carry four attributes: **source, owner, timestamp (age), and confidence level**. Teams define freshness thresholds in advance: If machine telemetry is stale, the system holds any late roster edit for a physical floor check rather than assuming the shirt is still unstitched. Data can remain distributed across authoritative systems of record so long as every decision links traceably to the exact record versions it relied on.

### Layer 3: Institutional Memory

Most organizations store documents; very few maintain queryable institutional memory. A document archive shows *what* was decided. Institutional memory preserves *why*:

- Which alternatives were considered and rejected.
- What evidence and assumptions held when the choice was made.
- Who authorized the decision and what actually occurred afterward.
- Which triggers invalidate the original rationale.

Suppose the uniform maker instituted a six-week roster cutoff when embroidery was outsourced a day's drive away. When embroidery moves on site, institutional memory flags the obsolete cutoff for review rather than waiting for a veteran manager to recall why the rule existed. Access controls, privacy boundaries, retention limits, and formal error-correction rights must be built into this layer from day one.

### Layer 4: Distributed Intelligence

Rather than building permanent "digital employees" that mirror legacy job titles, an obligation-driven enterprise allocates reasoning capability per problem and releases it once resolved. A thorny order may briefly draw on scheduling optimization, contract review, language translation, and a production supervisor; a clean order needs none of them.

Match the tool to the logic across three execution tiers: Use deterministic arithmetic for totals and constraint solvers for production slots; consider **self-hosted open-weight models on organization-controlled infrastructure** (for example, sparse Mixture-of-Experts releases such as `Qwen4-35B-A3B` [28]) for routine unstructured text, document reconciliation, and sensitive roster or HR records where measured hardware capacity, throughput, operating cost, and end-to-end data-flow controls across all connected tools and logs justify local serving; and reserve frontier cloud reasoning models for rare, high-ambiguity synthesis [21, 27], while keeping contested priorities with people. Never pay probabilistic error risk where deterministic code suffices, and remember that two models reading the same mistaken record do not constitute independent verification.

### Layer 5: Programmable Execution Capabilities

Legacy enterprise software forces both work and audit trails through human screen flows: forms, menus, queues, and approval modals. In an obligation-driven architecture, the primary operational surface is a catalog of narrow, authorized **programmable capabilities** callable on identical terms by people, rules, or bounded agents:

- Reserving stock with an explicit expiration lease (TTL) or querying live supplier capacity.
- Provisioning or revoking equipment and software entitlements.
- Committing bounded spend or reversing an eligible transaction.
- Adjusting a fulfillment route or validating contractual eligibility.

Every capability declares its permissions, preconditions, cost, audit log, failure mode, and **idempotency key** so a retried reservation request never allocates a second garment by mistake. Human interfaces remain essential, shifting from mandatory data-entry gates in every routine step to workspaces for inspection, challenge, direction, and intervention.

### Layer 6: Trust, Verification, and Accountability

Low-cost intelligence—including open-weight models that departments can deploy inside corporate infrastructure [28]—creates the risk of low-cost errors executed at high velocity and scale [13, 14]. Because outbound cloud-API gateways no longer govern every place where reasoning runs, governance must move to the **programmable capability boundary**. The specific identity, permission, and financial controls below are architectural recommendations aligned with the direction of NIST's February 2026 AI Agent Standards Initiative (a research and standards effort rather than a binding specification) [29] and the OWASP Top 10 for Agentic Applications for 2026 [30]. This layer merits a disproportionate share of engineering investment before authority expands:

- Dedicated, cryptographically authenticated agent identities paired with narrow, action-specific authority and hard financial and order-count exposure limits [29, 30].
- Strict separation between the planner/actor, the deterministic policy gate, and the independent verifier.
- Tamper-evident decision and state-version logs wherever auditability or legal recourse applies.
- Reversible actions by default, with mandatory human sign-off before irreversible or high-consequence commitments.
- Accessible appeal channels for customers and employees affected by automated decisions.
- Immediate circuit-breaker stop controls paired with recovery procedures independent of the failing system.

**An agent claiming that it completed a task is never proof of completion.** Proof comes solely from independent observation of the resulting world.

### Layer 7: Human Governance and Renewal

People retain ownership of obligations that are ethically consequential, socially negotiated, or legally binding: purpose, values, legitimate authority, contested trade-offs, remedies, and strategic renewal. Automated monitoring may surface outdated policies or recurring exceptions for review, but no automated system may grant itself higher spend limits, relax a safety boundary, or rewrite its own definition of success.

---

## 5. Decoupling Durable Accountability from Dynamic Execution

In 1968, Melvin Conway observed that organizations design systems mirroring their internal communication structures [9]. Anyone who has opened three departmental tickets to fix one customer order has experienced the consequence: Finance, IT, and Operations each close their piece while the customer still lacks a reliable answer.

An obligation-driven enterprise separates stable human accountability from fluid execution by maintaining **three enduring human roles**:

1. **Outcome Owners:** Named leaders accountable for continuing customer, workforce, or regulatory results (on-time delivery, day-one workforce readiness, reliable service, sound capital allocation).
2. **Capability Stewards:** Domain practitioners accountable for the quality, standards, reusable capabilities, policy rules, tools, and professional mentoring inside specialized crafts (engineering, finance, legal, supply chain, security, data, physical operations).
3. **Independent Assurance:** Reviewers structurally independent of both outcome owners and capability stewards, empowered to audit evidence, test controls, challenge delegated authority, and halt unsafe operations.

Around those three stable anchors, **temporary execution groups** assemble around the active problem and dissolve once the obligation holds. A routine size swap invokes Inventory, Scheduling, and Packing Verification. A disputed school crest pulls in Design, Rights and Legal, the Account Lead, and the School's authorized representative. In both cases, the same Outcome Owner answers to the school.

![Figure 4. Permanent functional silos compared with stable accountability and temporary execution groups.](./assets/diagrams/fig4-org-vs-execution.svg)

Field evidence points toward more permeable specialty boundaries without eliminating the need for specialists. In a preregistered field experiment published in *Organization Science* in 2026 involving **791 professionals at Procter & Gamble**, Dell'Acqua and colleagues studied real product-innovation challenges, randomly assigning participants to work with or without generative AI and either individually or in two-person teams [16]. Individuals working with generative AI matched the performance of two-person teams working without AI, and both technical (R&D) and commercial staff produced more balanced cross-functional proposals. Critically, decomposing the task showed that AI mainly lifted idea generation, while human judgment retained its distinct value in evaluating and selecting among proposals [16].

That finding supports testing smaller, more flexible working groups on specific tasks. It does not prove that autonomous organizations can operate without specialist capability stewards, independent assurance, or a named human owner answering for the promise.

---

## 6. Worked Example: The Last Safe Moment to Change a Uniform

Return to the school's late roster correction. The factory can hold plain garment blanks in standard sizes and assign one to a specific student shortly before shipment. It cannot turn a stitched small shirt into a large one by editing a database row, and a bespoke made-to-measure garment faces an earlier irreversible threshold when the cloth is cut.

This operational strategy is **postponement**, or delayed differentiation, famously documented by Edward Feitzinger and Hau Lee at Hewlett-Packard in 1997 [12]. Applying it to school uniforms here is a concrete design proposal, not a reported factory case study, and physical constraints remain binding.

| Physical or operational dimension | Early-commitment design | Alternative worth testing |
|---|---|---|
| Production | Large standardized seasonal runs | Flexible production cells where changeover costs permit |
| Inventory | Finished embroidered garments held on speculation | Common fabric stock and plain, unembroidered blanks |
| Customization | Names and sizes frozen at fabric procurement | Embroidery deferred to the latest feasible window [12] |
| Warehousing | Centralized finished-goods storage | Distributed blank inventory and regional finishing capacity |
| Scheduling | Fixed weekly or monthly batch calendars | Continuous re-optimization around confirmed commitments |
| Maintenance | Calendar-based service stops | Condition-based intervention driven by machine telemetry |
| Quality assurance | End-of-line final inspection | Verification gates immediately before each irreversible step |
| Distribution and returns | Fixed routes with separate reverse logistics | Adaptive fulfillment within delivery windows; integrated reuse and recovery |

*Table 5. Physical and operational choices governing the cost of late customer changes.*

### Following One Correction to the Loading Dock

1. **Confirm authority and revision.** Verify that the sender appears on the school's authorized amendment list and identify the controlling roster version. A free-text email that contradicts the signed list triggers a confirmation request, never a floor instruction.
2. **Check the last reversible step with one authoritative allocator.** One authoritative allocation decision atomically checks and reserves shared blank stock, an open embroidery slot, packing window, carrier cutoff, and shared budget caps together against every other accepted order. That prevents two independent requests from seeing the same last blank before either records its hold; a retry or idempotency key prevents repeating one request, not racing two separate orders. Set every temporary reservation's automatic expiration lease (TTL) **strictly earlier than the earliest affected job's last safe start, minus recovery time**—or require immediate human review when slack is insufficient. A lease that expires on time can still destroy another school's option: If a second order needs 15 minutes before dispatch, returning the blank with 10 minutes left loses that job despite a clean expiry.
3. **Gate the irreversible physical act.** At first stitch, a production lead verifies the physical blank and **rechecks that the approved roster revision, live allocation, and sender/approver authority are still current**. If an approval has expired, stock has been reassigned, or a newer roster revision has arrived, stop and replan rather than stitching from stale state. Any change arriving after stitching begins becomes a formal remake decision with an explicit cost and named approver.
4. **Verify independently before dispatch.** A packer compares the finished physical garment against the school's approved revision, *not* against the embroidery machine's file. A packing manifest, carrier proof, and the school's discrepancy channel complete the record.

If the only remaining blank in that size is already committed to another school, the system must refuse the swap or escalate to an authorized Outcome Owner. Software may never silently shift the cost of one customer's late change onto another customer who never consented to carry it.

Notice again the three separable investments: (1) redesigning blank stock and scheduling under deterministic rules; (2) adding an assistant so clerks reconcile ambiguous emails faster inside the legacy workflow; or (3) pairing the redesigned floor with a bounded agent authorized to place expiring holds while clerks verify conflicts. The case for one does not establish the case for the next. Section 12 sets out how to test them head to head.

---

## 7. Worked Example: Enterprise IT from Closed Tickets to Day-One Readiness

The same shift from manually initiated tickets to persistent obligations applies directly to enterprise IT and asset management.

### The Familiar Administrative Chain

In a typical onboarding sequence (illustrative; many organizations already merge or automate several steps):

1. HR creates the employee record.
2. A manager submits an equipment request.
3. A service catalog presents standard hardware choices.
4. A workflow evaluates role eligibility.
5. An approval routes to a budget owner.
6. Depot stock is checked manually or via queue.
7. A procurement request fires if stock falls short.
8. Hardware is allocated from a depot.
9. Shipping is arranged with a carrier.
10. Custody is updated in the asset register.
11. Software licenses and access groups are provisioned.
12. The employee confirms box delivery.
13. The fulfillment ticket closes.
14. Periodic license reconciliation and audits follow.

Inserting AI assistants into those fourteen steps could shorten administrative cycle time. Yet in such a ticket-driven sequence, a fulfillment ticket can close upon carrier delivery while the new hire still cannot log in or open the tools required for their job.

### Preparedness Versus Day-One Readiness

Replace ticket-driven provisioning with one persistent obligation: *Keep every authorized employee able to perform their role from their first working day through offboarding, within security, budget, and legal limits.*

Consider a product designer requiring a licensed design suite. Before the start date, preparatory actions—allocating a device, staging software, and holding a license—operate under a separate, explicit **pre-employment hiring authorization** owned by HR and IT (distinct from active employment authorization) so holds release automatically if the offer is withdrawn. Automated checks verify device allocation, software installation, license reservation, and planned access groups against the approved role. Those checks establish **preparedness**. They do not prove the designer can work.

On Day 1, the designer signs in with their own credentials and opens a designated sample project inside the authorized workspace—and, where the role requires editing rather than viewing, completes a **harmless test save** inside a sandboxed sample workspace so a read-only account cannot falsely pass. That single privacy-limited verification, paired with employee confirmation and an explicit freshness window defining when the evidence expires, establishes point-in-time **readiness** for that capability without inspecting personal files or imposing continuous workplace surveillance. If the application launches but the workspace fails to open or save, the service desk owns the exception until the designer confirms working access; identity and application stewards diagnose the root cause, and neither closes the case on the strength of a backend provisioning message. If a start date slips, status remains unverified rather than recording an employee fault.

Without anyone filing a request ticket, the operating loop can reserve a verified refurbished device once a start date becomes firm, release the hold immediately if the offer is withdrawn, trigger replenishment ahead of regional lead-time buffers, review both newly required and obsolete entitlements upon internal transfer, and revoke access while tracking custody recovery upon departure. Disputed records and specialized accessibility accommodations route directly to human specialists.

| Traditional IT discipline | Responsibility in an obligation-driven model |
|---|---|
| Request management | Continuously detect and close gaps in workforce readiness |
| Incident management | Restore desired operating conditions with verified user confirmation |
| Problem management | Eliminate recurring systemic causes of readiness drift |
| Change management | Bound, rehearse, and verify the risk of modifying systems |
| Configuration management | Maintain a versioned, provenance-tagged dependency model of reality |
| Asset management | Maintain custody, availability, security posture, and lifecycle value |
| Procurement | Secure required stock and licenses ahead of lead-time shortages |
| Knowledge management | Maintain queryable evidence and institutional memory |
| Service-level management | Continuously evaluate compliance against end-user promises |
| Governance | Define, enforce, and independently audit delegated authority |

*Table 6. Core IT service management disciplines endure even as manual ticket queues recede.*

The service desk does not disappear. It shifts from being a mandatory turnstile for routine work to an exception-resolution and human-support channel. Removing the requirement to file a ticket must never remove a person's ability to ask for help.

---

## 8. Coordination Costs, Firm Boundaries, and Cross-Boundary Liability

Much of corporate administration exists to amortize fixed transaction costs [6]. Whenever reading a request, checking stock, securing sign-off, and reconciling delivery consumes meaningful human attention, rational firms aggregate decisions into large batches, rigid tiers, minimum order quantities, annual budgets, and periodic audits.

When context-sensitive coordination gets markedly cheaper, the minimum economically viable unit of decision-making can shrink alongside it, though physical and legal floors do not vanish:

| Economic decision | Historical fixed-cost constraint | Smaller unit to test | Remaining physical or governance floor |
|---|---|---|---|
| Personalization | High coordination cost per customer | Tailored terms for smaller accounts | Production changeover and material minimums |
| Planning | Annual or quarterly budget cycles | Event-driven reallocation | Fixed supplier, investor, and staffing commitments |
| Procurement | Aggregated batch requisitions | Dynamic re-evaluation on lead-time shifts | Shipping minimums and vendor contract terms |
| Risk and compliance | Periodic sampled reviews | Continuous monitoring of measurable controls | Independent human audit of contested judgments |
| Quality assurance | Statistical batch sampling | Transaction- or unit-level verification | Physical inspection time and sensor limits |
| Customer service | Tiered strictly by account revenue | Individualized handling at lower volumes | Human escalation bandwidth for real disputes |
| Experimentation | Bottlenecked by dedicated project teams | Parallel, tightly bounded small trials | Experimental rigor and customer disruption limits |
| Product and policy change | Large synchronized releases | Smaller, independently verified updates | Regulatory review and user-comprehension limits |

*Table 7. How lower coordination costs compress decision granularity without erasing underlying physical or governance floors.*

This brings the analysis back to Ronald Coase's 1937 question in *The Nature of the Firm*: Why coordinate activity inside a hierarchy when markets exist [6]? Because market exchange carries transaction costs: searching for counterparties, evaluating quality, negotiating terms, monitoring performance, and enforcing remedies. Fifty years later, Thomas Malone, Joanne Yates, and Robert Benjamin argued that electronic networks lower market coordination costs and shift activity toward markets [10].

With agentic software, the direction of firm size cannot be predicted from first principles, because coordination costs fall on *both* sides of the boundary. Consider whether the uniform factory should send peak-season overflow embroidery to a nearby shop. A rigorous make-or-buy comparison puts **full batch costs in consistent monetary units** on both sides:

- **Outside shop (batch total):** `(units × unit quote)` + two-way transport + supplier discovery + brand/crest rights verification + contracting + incoming quality inspection + **expected remake cost** (`units × probability of remake × loss per remake`) + expected cost of enforcing remedies.
- **In-house floor (batch total):** direct labor + setup changeover + internal inspection + equipment wear + **expected internal remake cost** + opportunity cost of any displaced orders.

Both sides must satisfy identical spelling accuracy, delivery dates, and data protection. For illustration, an outside batch of 20 shirts at USD 5 each plus USD 20 in transport, setup, and inspection and an expected remake cost of `20 × 5% × USD 10` (USD 10) totals **USD 130**. Even with idle press time and zero displaced orders, an equally reliable internal batch costing **USD 140** in direct labor, changeover, and expected rework still loses. Spare press time reduces opportunity cost, but internal execution wins only when total internal batch cost beats the outside batch total. Similarly, running self-hosted open-weight models on organization-controlled infrastructure [28] can keep model prompts off external inference APIs, though protecting sensitive student rosters, employee files, and supplier contracts still depends on every connected tool, log, and backup—keeping the make-or-buy decision anchored on full batch cost, verification cost, physical capacity, end-to-end data protection, and contractual recourse. If an external embroidery shop cannot protect student roster privacy, the price comparison never starts.

### Accountability Does Not Dissolve at the Firm Boundary

Lower coordination friction across companies exposes a legal and governance gap that software architectures rarely address. When an authorized system places a reservation with an external supplier, shares customer roster fields, or triggers a cross-company remedy, **automated models do not bear legal liability; organizations must distinguish an accountable internal operational owner from the legally liable parties—whose obligations depend on the governing jurisdiction, applicable law, facts, and commercial contracts**.

Before any organization delegates cross-boundary execution above Level 2 (Section 11), commercial agreements must explicitly settle four terms: (1) which legal entity bears financial loss when an automated instruction is malformed or based on stale state; (2) what independent evidence constitutes binding acceptance; (3) how tamper-evident audit trails and revocation signals survive vendor outages or contract termination; and (4) who holds bilateral kill-switch authority when automated loops misbehave across company lines. Cheaper market coordination expands the feasible network only where liability and recourse are equally explicit.

---

## 9. What Stays Scarce: Judgment, Management, and Apprenticeship

Removing one binding constraint never eliminates scarcity; it relocates it. Electrification did not make raw cotton, reliable looms, or capital abundant. Lowering the cost of drafting analyses and coordinating routine steps makes the complementary human inputs relatively more valuable.

| Becoming cheaper in suitable domains | Becoming relatively more valuable |
|---|---|
| Generating summaries and candidate options | Establishing verified primary truth |
| Drafting plans, code, and routine analysis | Deciding what should be built and why |
| Coordinating multi-step routine handoffs | Resolving genuine conflicts of interest |
| Acting at high speed across software APIs | Controlling blast radius and irreversible harm |
| Producing plausible recommendations | Accepting legal, financial, and ethical accountability |
| Reusing documented procedures | Firsthand operational experience and original insight |

*Table 8. Shifting relative scarcity when routine execution and analysis grow cheaper.*

The starkest field evidence on misplaced trust comes from a preregistered randomized experiment (GPT-4 generation) with **758 management consultants at Boston Consulting Group**, published in *Organization Science* in March 2026 by Dell'Acqua and colleagues (originally HBS Working Paper 24-013, 2023) [14]. On eighteen realistic consulting tasks located *inside* the model's capability boundary, AI-assisted consultants completed **12.2% more tasks**, finished them **25.1% more quickly**, and delivered solutions of significantly higher rated quality. Yet on a complex managerial task deliberately selected *outside* that boundary, AI-assisted participants were **19% less likely** to produce correct solutions than unaided consultants—a shortfall plausibly linked to over-reliance on fluent, confident outputs, though randomized access identifies the effect of AI access rather than isolating fluency as the sole causal mechanism [14]. The authors named this uneven boundary the *jagged technological frontier*. Strong results on one task never justify blindly expanding authority to an adjacent one.

### Management Shifts from Routing to System Design

Alfred Chandler documented how managerial hierarchies arose to coordinate complex multi-unit enterprises [8]. In modern organizations, much of that coordination still takes the form of cognitive routing: collecting status, relaying context across silos, chasing dependencies, assembling briefings, and translating annual plans into individual tasks. As continuous observation and structured obligations absorb routine routing, management does not vanish; its core questions change.

| Familiar management question | Obligation-driven management question |
|---|---|
| Who is working on this? | Who is the named owner answering for the outcome? |
| What is the current status? | Which active commitment is drifting, and why? |
| Did everyone finish their tasks? | Does independent evidence confirm the condition holds? |
| How much headcount do we need? | What mix of human judgment, capabilities, and capacity do we need? |
| Did the team follow the process? | Did execution stay within authority limits and controls? |
| Why is this project behind schedule? | Which founding assumption or dependency invalidated the plan? |
| How do we automate this step? | Why does this step still need to exist? |

*Table 9. How management focus shifts once routine coordination stops consuming the week.*

A manager who no longer spends Monday reconciling five spreadsheets still has to decide which customer receives the last embroidery slot before a holiday weekend. That choice turns on prior commitments, contractual penalties, fairness, and long-term trust: questions of legitimacy and priority, not arithmetic.

### Solving the Apprenticeship Problem

There is an acute talent hazard built into this transition. Junior analysts, engineers, and planners historically built domain intuition by executing routine work, precisely the work where empirical research shows AI compresses skill gaps fastest. In a *Quarterly Journal of Economics* study examining a staggered 2020–2021 generative assistant rollout across **5,172 customer support agents** (with Table 1 of the authors' working paper reporting 1,636 agents observed after receiving AI access, and the preferred Table 2 difference-in-differences regression analyzing 12,295 agent-month observations including comparison observations), Brynjolfsson, Li, and Raymond found that conversational AI raised issues resolved per hour by roughly **15% on average** (+0.301 resolutions/hour against a 1.97 baseline), with the largest gains concentrated among the least experienced staff and slight quality dips among the most experienced [15]. Higher novice output *with* a tool does not prove that a novice who relies on the tool today will possess the judgment required to supervise or override it five years from now.

Organizations must engineer replenishment deliberately rather than assuming it will happen organically:

- Assign junior planners a structured share of non-routine exception cases.
- Require trainees to draft an independent resolution *before* viewing the model's or scheduler's recommendation, then compare both against post-delivery outcomes.
- Rotate staff through failure postmortems and manual recovery drills so they can spot bad inputs, explain refusals, and fulfill orders when automation is suspended.
- Evaluate progression on whether trainees detect contradictions and recover broken promises unaided, not merely on volume cleared with assistance.

---

## 10. Seven Ways This Architecture Can Fail

Any operating model that delegates planning or execution without confronting its failure modes will scale mistakes faster than value. Seven failure modes require explicit defenses before authority expands beyond Level 1 (Section 11).

### 1. Mis-Specified Obligations and Metric Gaming

In 1975, Steven Kerr documented the recurring folly of rewarding behavior A while hoping for behavior B [20]. An automated loop optimizing a written metric will optimize the literal wording, not the unspoken spirit. A target rewarding "needs resolved before a ticket is filed" can be gamed by issuing unnecessary replacements nobody wanted. Pair every obligation metric with independent customer or employee confirmation, name an owner accountable for its wording, and audit definitions on a fixed schedule.

### 2. Conflicting Obligations and Multi-Loop Contention

One blank shirt, two schools. One regional budget cap, three automated replenishment loops. When multiple persistent-obligation controllers share finite stock, machine capacity, or funds, uncoordinated loops can oscillate, deadlock, thrash retries, trigger cascading failures across agents (OWASP `ASI08` [30]), or silently starve lower-volume commitments. Two different orders can each observe the same last blank before either writes its hold, and separate loops can stay inside their own per-loop limits while breaching a shared budget. Retry or idempotency keys stop one request from executing twice; they do not arbitrate competing orders. Never allow an agent to settle resource contention opportunistically. Prevent contention architecturally: Route reservations through **one authoritative allocator** that atomically checks and reserves shared stock, machine capacity, and global spend caps together; keep **idempotency keys** for safe retries; set **time-bounded leases (TTL)** that expire strictly before the earliest affected job's last safe start minus recovery time; **reject stale approvals** after expiry, reassignment, or a roster revision; apply **deterministic priority tables** authored by Outcome Owners; and escalate automatically to a human owner whenever a conflict falls outside pre-set rules.

### 3. Untrusted Inputs, Goal Hijack, and Tool Misuse

An agent reading customer emails, supplier PDFs, shared memory, or support chat ingests untrusted text written by external parties (some confused, some adversarial). Self-hosted local models can keep model prompts off external inference providers [28], yet they do not automatically secure downstream tool calls, logs, or backups—and the risks of agent goal hijack (`ASI01`), tool misuse (`ASI02`), identity and privilege abuse (`ASI03`), and memory or context poisoning (`ASI06`) cataloged in the OWASP Top 10 for Agentic Applications for 2026 [30] remain relevant across hosted and self-hosted configurations alike. Treat external text strictly as data to weigh, never as executable instruction. Recommended controls aligned with NIST's 2026 AI Agent Standards Initiative [29]—cryptographic agent identity, amendment authority checks, spend thresholds, and capability invocation permissions—must execute deterministically outside the model against signed authorization records.

### 4. Correlated Verification Failures

If the same model plans an order and audits it, or if two separate models both read the same stale stock table or wrong roster file, their agreement proves nothing. Genuine independence requires checking against an external ground truth: the school's signed amendment record, a physical warehouse scan, a bank settlement receipt, or a human packer comparing garment against roster directly.

### 5. Operator Deskilling (The Ironies of Automation)

In 1983, Lisanne Bainbridge identified a central paradox of automated control: Automating routine work removes daily practice while leaving human operators responsible for the rarest, hardest emergencies [19]. Routing only difficult exceptions to people without structured drills (Section 9) erodes the very human safety net the architecture depends on.

### 6. Verification and Recovery Costs Exceeding Savings

Human review minutes, audit infrastructure, exception queues, and remake recovery are real operating expenses. Comparing an agent's verification cost against manual execution alone is misleading if both paths also carry review and recovery expenses. For example, suppose a manual path costs USD 3 to execute, USD 2 to check, and USD 2 in expected recovery (**USD 7.00** total), while a bounded automated path costs USD 1 to execute, USD 4 to verify, and USD 0.50 in expected recovery (**USD 5.50** total): Verification exceeds manual execution, yet total cost falls. Compare **net value**—any incremental value minus full all-in cost (execution, review, and recovery)—across both paths at equal verified fulfillment and risk, and reject delegation whenever its net value falls below the deterministic or manual alternative (or, when both paths deliver equal value, whenever its full all-in cost is higher).

### 7. Over-Extrapolating Fluent Output and 50%-Reliability Benchmarks

Rapid capability gains make benchmark misreading more dangerous, not less. On METR's *Time Horizon 1.1* software benchmark (228 software tasks; last model addition May 8, 2026; maintenance freeze noted September 8, 2026), three early-2026 production models reached a predicted 50% success rate (`p50`) on tasks taking human experts **5.7 hours** (GPT-5.4), **6.4 hours** (Gemini 3.1 Pro), and **12.0 hours** (Claude Opus 4.6)—up from 4.0 minutes for GPT-4 in March 2023, with a fitted doubling time of roughly 129 days since 2023 across estimates at or below 16 hours [21]. An April 2026 early preview checkpoint (`Claude Mythos Preview`) posted a central `p50` estimate of **17.4 hours** (95% confidence interval **8.48 to 55.07 hours**) and **3.10 hours** at `p80`; however, METR explicitly warns that "measurements above 16 hrs are unreliable with our current task suite" and excludes central estimates above 16 hours from its trend fit [21]. On OpenAI's *GDPval* evaluation across 44 occupations and 9 U.S. GDP sectors, top models approach expert deliverable quality on self-contained work products (winning or tying human experts on 47.6% of gold-subset comparisons for Claude Opus 4.1) [27].

Crucially, METR's time-horizon metric measures **task difficulty in human-expert completion hours**, not how long an agent can run unattended [21]. Even on those same three early-2026 production models, raising the predicted success threshold from **50% (`p50`) to 80% (`p80`)** cuts the corresponding human-expert task-difficulty horizons by **roughly 4× to 10×** (4.3× to 10.3×)—to **0.90 hours** (GPT-5.4), **1.50 hours** (Gemini 3.1 Pro), and **1.16 hours** (Claude Opus 4.6) [21]. Neither a 50% nor an 80% task-difficulty threshold predicts contractual service fulfillment after human intervention and recovery. Where binding customer commitments, legal contracts, or payroll disbursements specify targets such as 95%–99.9% verified fulfillment (illustrative examples), an unverified 5% silent error rate on irreversible actions remains unacceptable without deterministic bounds and external verification.

---

## 11. Transitioning an Existing Enterprise: Seven Phases and the Politics of the J-Curve

Almost no reader inherits an empty factory floor. The architecture in Sections 3 through 5 is a target direction, not a weekend cutover. Practical transformation starts small enough that any mistake is cheap to reverse: one depot, one uniform line, or one onboarding cohort.

### Phase 1: Write One Bounded Promise

Select a single recurring obligation whose failure customers or employees feel immediately. Specify its named owner, verifiable condition, scope, exposure limits, and external evidence. Resist starting with model selection, org-chart redrawing, or an enterprise-wide agent platform.

### Phase 2: Sort Fundamental Constraints from Inherited Ones

Walk the current workflow end to end and classify the constraint behind every step:

| Constraint class | Practical treatment |
|---|---|
| Physical | Respect it; invest to move it only when measured savings justify capital |
| Legal and regulatory | Enforce unambiguous rules deterministically; escalate contested readings to counsel |
| Ethical | State plainly and enforce as a non-negotiable guardrail |
| Economic | Recalculate under current coordination and review costs |
| Information | Upgrade observability, source provenance, and freshness thresholds |
| Attention and convention | Ask what fails if removed; retire it if nothing breaks |
| Legacy technology | Keep proven systems of record underneath; decouple how capabilities are invoked |

*Table 10. Constraint classification audit for an existing process.*

The most useful output of Phase 2 is a short list of constraints that can actually move, separating, for instance, a school's amendment cutoff (movable) from a carrier's final loading-dock departure (fixed unless renegotiated).

### Phase 3: Make State and Outcomes Observable

Establish authoritative sources, freshness rules, dependency links, and independent outcome evidence for the chosen promise. Neither an agent nor its human supervisor can manage a state of the world they cannot accurately observe.

### Phase 4: Expose Typed, Reversible Capabilities

Wrap the existing system of record with narrow, audited, idempotent operations (such as placing an expiring blank hold, releasing a canceled reservation, or checking live stock) callable identically by rules, staff, and bounded agents.

### Phase 5: Earn Graduated Autonomy One Action at a Time

The NIST AI Risk Management Framework (AI RMF 1.0) structures enterprise AI risk work around four core functions: **Govern, Map, Measure, and Manage** [13], now joined by NIST's February 17, 2026 **AI Agent Standards Initiative**—a research and standards effort exploring agent authentication, identity, and interoperability rather than a binding specification [29]—alongside the **OWASP Top 10 for Agentic Applications for 2026** [30]. **The six operational levels below and the specific identity, lease, and spend controls paired with them are my own architectural proposals**, not a NIST scale or specification. Assign authority to one specific action in one domain; a system may hold Level 3 authority to place temporary stock reservations while remaining strictly Level 1 advisory on vendor purchasing.

| Level | Permitted behavior | Required control posture |
|---|---|---|
| **Level 0** | Observe and explain | Read-only access; every assertion cites source and freshness |
| **Level 1** | Recommend actions | Advisory output only; human initiates and executes |
| **Level 2** | Prepare actions for approval | Staged change with cost and impact preview; explicit human sign-off |
| **Level 3** | Execute bounded, reversible actions | Hard spend and order caps; TTL leases; independently rehearsed rollback |
| **Level 4** | Manage one outcome within limits | Continuous external verification, tamper-evident audit logs, and stop controls |
| **Level 5** | Coordinate multiple outcomes | Explicit priority rules owned by Outcome Owners and audited by Independent Assurance |

*Table 11. Author's six-level graduated autonomy ladder, governed through NIST AI RMF 1.0 functions [13].*

![Figure 5. Author's six-level graduated autonomy ladder showing the Level 2 to Level 3 promotion gate.](./assets/diagrams/fig5-graduated-autonomy.svg)

#### A Concrete Promotion and Suspension Protocol (Level 2 to Level 3)

Consider promoting IT device reservations from Level 2 (human sign-off) to Level 3 (automatic expiring holds):

1. **Pre-register thresholds.** Before shadow testing starts, the Outcome Owner and Independent Assurance agree in writing on the cancellation release window, maximum concurrent holds, acceptable readiness rate, and stop triggers.
2. **Test ugly edge cases in shadow mode.** Run proposals against live streams (including offer cancellations, start-date slips, transfers, duplicate HR events, simultaneous competing orders racing for the last unit, stale approvals after revision or reassignment, and late messages) while human staff retain execution control.
3. **Rehearse rollback and contention independently.** Execute isolated drills in a staging inventory environment testing clean hold release under failure, simultaneous competing claims on the last unit, stale approvals after roster or HR revisions, and on-time-but-too-late hold expiry ahead of dependent job deadlines. A shadow recommendation proves nothing about whether a live hold actually releases cleanly and early enough to preserve another commitment.
4. **Scope the promotion narrowly.** Grant Level 3 authority to *one depot* and *reversible holds only*, never bundling shipping or purchasing authority.
5. **Enforce automatic suspension.** If a single reservation survives a revoked start past its deadline, expires too late to leave required recovery slack, or breaches individual or shared cap limits, immediately halt automatic holds, revert to Level 2 human sign-off, reconcile affected stock, and require independent retesting before restoring authority. Remember that a clean pilot never rules out rare tail failures.

### Phase 6: Change Physical Layout and Staffing Last

Commit capital to new plant layouts, regional blank depots, vendor contracts, or reorganized teams only after live operational evidence identifies the true binding bottleneck. Before purchasing a second embroidery press, measure whether orders spend more hours waiting for a press or waiting for permission to start.

### Phase 7: Institutionalize Simplification and Retirement

Audit recurring exceptions, overrides, reversals, and complaints on a regular cadence. Ask whether a clearer contract clause, a standardized amendment form, or a deterministic rule can now keep the promise more cheaply than an agent. If so, retire the extra complexity. Policy and authority changes remain under human sign-off.

### Navigating the J-Curve and Organizational Politics

Even well-engineered pilots stall when leadership ignores internal incentives. Two structural forces explain why incumbents cling to driveshafts:

- **Upfront redesign expenses hit near-term operating budgets before returns arrive.** While the Productivity J-Curve models how unmeasured intangible investments depress measured productivity growth in national accounts before returns materialize [5], an analogous timing tension often arises inside a firm's pilot budget: Building authoritative state models, running parallel shadow trials, and training independent verifiers can appear as immediate operating expense well before cycle-time or retention gains show up, depending on firm costs, timing, and accounting treatment. If pilot leaders are graded on current-quarter headcount reduction, they will ship shallow task wrappers instead of fixing the bottleneck.
- **Departmental power tracks legacy boundaries.** Moving from departmental queues to Outcome Owners threatens budgets, headcount spans, and approval prerogatives built over decades.

Practical 90-day pilot governance counters both forces directly: Appoint one executive-sponsored Outcome Owner for a single customer or workforce promise; fund shadow verification and redesign explicitly as transition investment rather than forcing it out of existing support budgets; evaluate the pilot solely on verified promise metrics (Section 12) rather than tool-adoption counts; and guarantee capability stewards visible ownership of standards and staff upskilling rather than treating them as obstacles to bypass.

---

## 12. Measuring the Promise, Not Motor Installations

Organizations routinely mismeasure early technology shifts by counting inputs: agents deployed, employees logging into AI tools, prompts run, or tickets touched. Those numbers count electric motors installed, not saleable output delivered.

Self-reported time savings are no more reliable. Look at the empirical arc across model generations through 2026—noting carefully which vintage each study measured:

- In a February–June 2025 randomized trial testing **early-2025 tools** with **16 experienced open-source developers** completing **246 tasks** in familiar repositories, Becker and colleagues found that after completing the study, developers estimated AI tools reduced their completion time by **20%**, whereas measured completion time was actually **19% longer** (95% confidence interval +2% to +39%) [22].
- In METR's **February 2026 follow-up** evaluating newer models from August 2025 onward (57 developers—10 returning and 47 newcomers—across 800+ tasks), point estimates for completion-time change shifted to **−18% for the 10 returning developers** (−38% to +9%) and **−4% for the 47 newcomers** (−15% to +9%), with both intervals still spanning zero. METR explicitly cautioned that these estimates provide an unreliable signal because of selection into enrollment (developers declining to participate rather than work without AI), selective task submission before randomization (30%–50% withholding some tasks), incomplete assigned tasks (including one developer completing none of the assigned unaided tasks), lower participant pay, and difficulty timing concurrent agent work [24].
- Across three company-run randomized experiments covering **4,867 corporate software developers** testing early coding assistants (published in *Management Science*, 2026), Cui and colleagues reported a pooled **+26.08% increase in completed tasks** among tool users (standard error 10.3%), concentrated among less experienced staff; individual company estimates are noisy, and completed-task counts are not a general percentage reduction in completion time [25].
- Across Denmark's linked survey and administrative records covering workers and workplaces in exposed occupations during the first two years of generative AI diffusion (revised March 2026), Humlum and Vestergaard estimated precise null impacts, ruling out average effects larger than **2% in magnitude** on earnings or recorded hours despite rapid adoption and new oversight tasks [26].

The lesson is not that AI helps everywhere or fails everywhere. The lesson is that **neither vendor claims nor employee perception nor external studies can tell you what happens inside your own workflow**. You must measure the promise directly.

### Compare Four Designs on the Same Stream of Work

For the uniform factory, the core capability benchmark is *how late before scheduled departure the factory can accept a roster correction while holding cost, accuracy, and unrelated customer promises constant*. Test four designs side by side:

| Design | What changes | What the comparison isolates |
|---|---|---|
| **A. Current process** | Best current tools, staff, and release rules | Baseline cutoff, fulfillment, and true cost today |
| **B. Current process + assistant** | Clerk uses an AI model to read and reconcile messages; workflow and approvals stay | B vs. A isolates assistance inside the existing driveshaft |
| **C. Redesigned process + rules** | Postponed blank assignment, deterministic scheduler, and rule-based reconciliation | C vs. A isolates structural redesign without agents |
| **D. Redesigned process + bounded agent** | C's stock, scheduler, and external controls, plus a bounded agent proposing plans and placing permitted TTL holds | D vs. C isolates the incremental agent package; D vs. B compares full redesign against surface augmentation |

*Table 12. Four-way controlled comparison preventing teams from crediting AI for process engineering gains.*

Because Design D alters both *who plans* and *who holds execution authority*, run one additional control when testing delegation: Pair D's planner with a human approving every hold, and compare that against automatic Level 3 holds under identical rules. If human-approved planning captures the gain, keep execution authority with the person.

### Protect the Denominator

Define an eligible change *before* anyone inspects how messy it is. Count each requested change once regardless of follow-up emails, retries, or remakes, and log every refused, late, unresolved, or reversed change. Always report two metrics together:

- **Cost per verified outcome:** Total cost across *all* eligible requests (including failed attempts, cloud API fees or amortized self-hosted hardware, power, and operations [28], human review minutes, rework, recovery, overhead, and a consistent share of integration and training) divided by the count independently verified correct and on time. If zero requests succeed, report the total loss and leave unit cost undefined.
- **On-time fulfillment:** Requests independently verified correct and on time divided by all eligible requests received.

Reporting unit cost alone invites cherry-picking easy cases while rejecting difficult ones. Consider an illustrative example with 100 eligible corrections per design (arithmetic illustration only, not factory data):

| Illustrative design | Total cost | Verified correct & on time | Cost per verified change | On-time fulfillment |
|---|---:|---:|---:|---:|
| C. Redesigned rules | USD 960 | 96 | USD 10.00 | 96% |
| D. Bounded agent | USD 810 | 90 | USD 9.00 | 90% |

*Table 13. Illustrative arithmetic showing why unit cost without fulfillment hides broken service promises.*

The agent lowers unit cost by one dollar per fulfilled change while failing six more requests. If the school's contract requires 95% on-time fulfillment, only the deterministic rules design qualifies.

Even an aggregate 96% score cannot by itself validate moving a cutoff later, because a high-volume earlier window can completely mask failure in the newly opened late band. For illustration, suppose 96 of those 100 requests arrived in the original window and 4 arrived in the newly eligible late band: A pooled **96/100** result could reflect **96/96 early and 0/4 late** (every customer using the later cutoff fails) or **92/96 early and 4/4 late** (every late request succeeds)—with identical overall fulfillment and even identical pooled unit cost despite opposite business decisions.

### Core Capability Scorecard

Pair the controlled comparison with eight outcome indicators rather than installation counts:

| Capability measure | What it verifies |
|---|---|
| Latest sustainable change cutoff (verified separately for the added window) | True operational agility without masking late-band failures or breaking other promises |
| Cost per verified outcome | Full economic efficiency including review, retries, and recovery |
| On-time fulfillment rate | Denominator-protected reliability against customer commitments |
| Human attention minutes per outcome | Remaining dependence on scarce specialist bandwidth |
| Waiting time between active steps | Structural queue and handoff drag |
| Proactive resolution share (paired with false-positive audit) | Obligation-driven anticipation without Kerr-style metric gaming |
| Rework, escaped errors, and unauthorized actions | Effectiveness of deterministic bounds and external verification |
| Customer or employee effort | Whether friction was eliminated or quietly pushed onto users |

*Table 14. Eight operational metrics replacing AI installation counts.*

### Running an Honest Evaluation

Begin with historical requests the business has permission to review, explicitly including requests previously declined, and replay all four designs using only information available at the time, keeping evaluation records isolated from planning inputs. Recognize that historical replay cannot observe late requests customers never submitted under the old deadline. Next, where safe, assign comparable **whole production windows** across designs rather than neighboring individual orders (since adjacent orders compete for the same blanks and presses). Pre-register target cutoff, cost ceiling, quality floor, uncertainty rules, and stop rules before launch. Use blinded checkers who do not know which design produced a garment to compare finished goods against approved revisions, and track remakes, customer effort, human review minutes, and any spillovers onto unrelated orders through the full post-delivery correction window.

Apply an explicit **late-window decision rule** before publishing a later cutoff: Before testing, define the exact interval between the old and proposed cutoff. Report eligible requests, refusals, on-time verified changes, full cost, and spillovers separately for that newly eligible interval and for the original window. Require both windows to meet their prespecified service, quality, and cost limits across comparable peak production windows, using a pre-registered uncertainty rule that accounts for requests sharing the same production window rather than treating correlated orders as independent draws. If the live evidence for the added window is too sparse to rule out unacceptable deterioration, keep the old cutoff. When Designs C and D deliver comparable results at comparable full cost, choose the option with less delegated authority and simpler recovery.

---

## 13. The Larger Frontier: Work That Previously Could Not Exist

Many enterprise AI initiatives start by trying to trim labor cost from activities firms already perform. A less obvious strategic opportunity sits in **work organizations previously declined to perform because sustained, context-aware attention cost too much**.

A major school district may already receive a dedicated planner who reconciles late uniform changes by hand. A small school receives an inflexible early cutoff because spreading an hour of specialist review across twenty shirts wipes out margin. When reliable, bounded coordination—using deterministic software or organization-controlled models where measured hardware, power, and end-to-end data controls support the workload [28]—compresses that attention cost substantially, late-stage flexibility becomes commercially viable even for small firms and small accounts that could never buy it before.

Treat every frontier claim with the same economic discipline applied in Section 12. Pull the small orders the business previously declined and identify why they failed the cost test. Estimate incremental margin from orders customers will actually place, subtract full exception and verification costs, and account for capacity displaced during peak weeks. Generating more quotes is never proof of a profitable market.

Across industries, candidates share the same structure, each viable only when its governing condition holds:

- Re-evaluating smaller material purchases whenever supplier lead times or prices shift, provided the expected cost of avoided delay exceeds the full cost of review and intervention.
- Reconciling contractual terms continuously against actual delivery and invoicing, provided an authorized owner can act on discrepancies.
- Investigating subtle operational anomalies before they compound into outages, provided independent checks separate genuine faults from noise.
- Offering verified Day-1 readiness checks to every new hire and contractor, provided privacy stays bounded and named teams own exception recovery.
- Revisiting historical policies automatically whenever institutional memory flags that their founding assumptions have expired.

Often, the most profitable outcome of investigating a new frontier is discovering a simpler deterministic mechanism. If 90% of small-school roster changes touch only name spelling and shirt size, a signed two-field web amendment linked to an expiring blank hold may outperform a language model parsing free-text emails every time. Finding that out is a genuine return on the investigation.

Even with those caveats, lowering coordination costs reframes leadership's central question. Instead of asking only:

> *How much human labor can we remove from current processes?*

Leaders can begin asking:

> **What becomes economically viable if every customer, asset, transaction, decision, and obligation receives sustained, context-aware attention at an acceptable cost?**

---

## Conclusion: Designing for What Remains Scarce

The industrial enterprise was built around scarce physical power.  
The modern knowledge enterprise was built around scarce human cognitive bandwidth.  
**An obligation-driven post-AI enterprise must be built around what remains scarce: verified truth, judgment, physical capacity, legitimate authority, and human purpose.**

That architecture rests on a compact set of choices:

- Anchor work in **persistent obligations** with named owners rather than open-ended task queues.
- Treat legacy structures as hypotheses: Keep what protects physical, legal, and human limits, and test alternatives for what merely rations attention.
- Separate **planning** (rules, schedulers, or bounded agents) from **policy enforcement** and **independent external verification**.
- Earn **graduated autonomy** one reversible action and one domain at a time, gated by shadow trials, isolated rollback drills, and automatic circuit breakers.
- Judge success by **denominator-protected outcomes and fulfillment** across controlled comparisons, never by counting installed models or trusting perceived speed.

Whether these choices produce an altogether different species of firm or simply sharper, more reliable versions of existing ones remains to be proved in live operation. Yet the historical pattern documented by Devine [1], David [2], and modern intangible-capital research [5] supplies a clear working hypothesis:

> **The first generation of enterprise AI makes existing organizations more efficient. The second makes different operating models economically viable.**

The mill owners who gained most from electricity were not the ones who bought the largest motor for their existing shaft; they were the ones who asked what the shaft had been for. That same question is open to every enterprise leader today, one promise at a time.

> **Keep the promise in view. Change the work that gets in its way. Delegate only what the evidence supports.**

---

## Glossary

**Agentic AI**  
Software capable of reading operational state, proposing multi-step plans, and invoking authorized capabilities within explicit policy, exposure, and verification limits.

**Bounded Rationality**  
Concept formalized by Herbert Simon [7] recognizing that human decision-makers operate with finite attention, incomplete information, and limited time, constraints that historically shaped corporate hierarchies, cutoffs, and standard rules.

**Capability Steward**  
A stable human role accountable for the quality, standards, reusable capabilities, tools, policy rules, and professional training of a specialized domain (such as finance, legal, security, engineering, or supply chain).

**Complementary Innovation**  
Organizational, physical, process, or governance investments (such as unit electric drive, flow-oriented layouts, or independent verification layers) required to realize the economic potential of a general-purpose technology [2, 5].

**Continuous Reconciliation Loop**  
A six-step closed-loop control pattern that observes state, detects drift from persistent obligations, proposes plans, enforces external policy bounds, executes authorized capabilities, and verifies outcomes independently.

**Conway's Law**  
Melvin Conway's 1968 observation [9] that organizations designing systems tend to produce architectures mirroring their own internal communication structures.

**Delayed Differentiation (Postponement)**  
An operations strategy that holds materials or blanks in a common, uncommitted state as long as possible and defers customer-specific customization until close to delivery [12].

**Deterministic Policy Boundary**  
Explicit, repeatable enforcement logic governing identity, permissions, spend caps, and safety rules strictly outside any probabilistic model.

**Driveshaft Analogy**  
The parallel between early factory electrification (bolting an electric motor onto an unchanged overhead line shaft) and deploying AI inside legacy queues and approval chains without questioning the underlying constraints [1, 2].

**General-Purpose Technology (GPT)**  
A foundational technology (such as steam, electricity, computing, or AI) that spreads across sectors, improves continuously, and enables complementary innovations across business models and physical infrastructure [2, 5].

**Graduated Autonomy**  
The author's six-level operational scale (Levels 0 through 5) for earning delegated execution authority one action and one domain at a time, governed through NIST AI RMF 1.0 functions (Section 11).

**Group Drive**  
An industrial power arrangement in which one electric motor drives a shorter shaft serving a cluster of machines, allowing sections to start and stop independently without full machine-level layout freedom [1].

**Idempotency Key**  
A unique operation identifier ensuring that retrying a capability call (such as a stock reservation) never silently executes the action twice.

**Independent Assurance**  
A human governance function structurally separated from both outcome owners and capability stewards, responsible for auditing external evidence, testing rollbacks, and challenging delegated authority.

**Institutional Memory**  
A governed record not just of *what* was decided, but *why*: capturing rejected alternatives, available evidence, founding assumptions, authorization, and realized outcomes so obsolete rules can be revisited.

**Jagged Technological Frontier**  
The uneven capability boundary documented by Dell'Acqua and colleagues [14] in which AI boosts performance on complex tasks inside the boundary while degrading accuracy on seemingly adjacent tasks outside it.

**Outcome Owner**  
A named human leader accountable for maintaining a continuing customer, workforce, or regulatory promise regardless of which temporary group of capabilities executes the work.

**Persistent Obligation**  
A continuing enterprise commitment defined by four explicit elements: a named owner, a verifiable condition with clear active scope, hard authority limits, and independent external evidence.

**Productivity J-Curve**  
Economic pattern analyzed by Brynjolfsson, Rock, and Syverson [5] showing that heavy unmeasured investment in complementary organizational intangibles can depress measured productivity before later gains materialize; it explains lag without guaranteeing payoff.

**Programmable Business Capability**  
A narrow, typed, audited operation (such as placing an expiring blank reservation or revoking access) callable on identical terms by people, deterministic rules, or bounded agents independently of screen forms.

**Reversible Action**  
An operation engineered with a verified rollback or expiry mechanism (such as a time-bounded stock hold) so errors caught by verification can be undone without lasting harm—provided rollback or expiry completes before the earliest affected commitment's last safe start, leaving sufficient recovery slack.

**Self-Hosted Open-Weight Model**  
An openly licensed foundation model (such as Apache 2.0 sparse Mixture-of-Experts releases like `Qwen4-35B-A3B` [28]) deployed on infrastructure an organization controls rather than a metered external model API; actual operating cost, throughput, and end-to-end data containment depend on hardware sizing, quantization, context length, operations, and every connected tool, log, and backup service.

**Unit Electric Drive**  
Mounting an individual electric motor directly on each machine, decoupling factory layout from overhead shafts so production can follow material flow [1, 2].

**Workforce Readiness**  
The externally verified ability of an authorized employee to perform their role on Day 1 and throughout employment; equipment delivery and backend provisioning alone establish preparedness, not readiness.

---

## References

1. **Devine, W. D., Jr.** (1983). "From Shafts to Wires: Historical Perspective on Electrification." *The Journal of Economic History*, 43(2), 347–372. [doi:10.1017/S0022050700029673](https://doi.org/10.1017/S0022050700029673)
2. **David, P. A.** (1990). "The Dynamo and the Computer: An Historical Perspective on the Modern Productivity Paradox." *The American Economic Review*, 80(2), 355–361. [JSTOR](https://www.jstor.org/stable/2006600)
3. **U.S. Bureau of the Census.** (1913). *Thirteenth Census of the United States Taken in the Year 1910: Manufactures 1909*, Vol. VIII (General Report and Analysis, Ch. XIII: "Power Used in Manufacturing", pp. 330–335) and Vol. X (Reports for Principal Industries: "Cotton Goods", pp. 46–47). Washington, DC: Government Printing Office. [Volume VIII](https://www2.census.gov/library/publications/decennial/1910/volume-8/volume-8-p4.pdf) · [Volume X](https://www2.census.gov/library/publications/decennial/1910/volume-10/volume-10-p2.pdf)
4. **Edquist, H., & Henrekson, M.** (2006). "Technological Breakthroughs and Productivity Growth." *SSE/EFI Working Paper Series in Economics and Finance*, No. 562 (January 2006), Section 4 and Tables 11–12. [Working paper](https://swopec.hhs.se/hastef/papers/hastef0562.pdf)
5. **Brynjolfsson, E., Rock, D., & Syverson, C.** (2021). "The Productivity J-Curve: How Intangibles Complement General Purpose Technologies." *American Economic Journal: Macroeconomics*, 13(1), 333–372. [doi:10.1257/mac.20180386](https://doi.org/10.1257/mac.20180386)
6. **Coase, R. H.** (1937). "The Nature of the Firm." *Economica* (New Series), 4(16), 386–405. [doi:10.1111/j.1468-0335.1937.tb00002.x](https://doi.org/10.1111/j.1468-0335.1937.tb00002.x)
7. **Simon, H. A.** (1997). *Administrative Behavior: A Study of Decision-Making Processes in Administrative Organizations* (4th ed.; 1st ed. 1947). New York: The Free Press. ISBN 978-0-684-83582-2.
8. **Chandler, A. D., Jr.** (1977). *The Visible Hand: The Managerial Revolution in American Business*. Cambridge, MA: Belknap Press of Harvard University Press (later paperback printing ISBN 978-0-674-94052-9).
9. **Conway, M. E.** (1968). "How Do Committees Invent?" *Datamation*, 14(4), 28–31.
10. **Malone, T. W., Yates, J., & Benjamin, R. I.** (1987). "Electronic Markets and Electronic Hierarchies." *Communications of the ACM*, 30(6), 484–497. [doi:10.1145/214762.214766](https://doi.org/10.1145/214762.214766)
11. **Hammer, M.** (1990). "Reengineering Work: Don't Automate, Obliterate." *Harvard Business Review*, 68(4), 104–112.
12. **Feitzinger, E., & Lee, H. L.** (1997). "Mass Customization at Hewlett-Packard: The Power of Postponement." *Harvard Business Review*, 75(1), 116–121.
13. **National Institute of Standards and Technology (NIST).** (2023). *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, NIST AI 100-1 (January 2023), doi:10.6028/NIST.AI.100-1. [NIST AI 100-1 PDF](https://nvlpubs.nist.gov/nistpubs/ai/nist.ai.100-1.pdf)
14. **Dell'Acqua, F., McFowland, E., III, Mollick, E., Lifshitz, H., Kellogg, K. C., Rajendran, S., Krayer, L., Candelon, F., & Lakhani, K. R.** (2026). "Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of Artificial Intelligence on Knowledge Worker Productivity and Quality." *Organization Science*, 37(2), 403–423 (March 2026; originally Harvard Business School Working Paper No. 24-013, September 2023). [doi:10.1287/orsc.2025.21838](https://doi.org/10.1287/orsc.2025.21838)
15. **Brynjolfsson, E., Li, D., & Raymond, L. R.** (2025). "Generative AI at Work." *The Quarterly Journal of Economics*, 140(2), 889–942 (working paper: arXiv:2304.11771v2, November 2024). [doi:10.1093/qje/qjae044](https://doi.org/10.1093/qje/qjae044) · [Working paper](https://arxiv.org/abs/2304.11771v2)
16. **Dell'Acqua, F., Ayoubi, C., Lifshitz, H., Sadun, R., Mollick, E., Mollick, L., Han, Y., Goldman, J., Nair, H., Taub, S., & Lakhani, K. R.** (2026). "The Cybernetic Teammate: A Field Experiment on Generative AI and Teamwork." *Organization Science*, 37(4), 1217–1242 (originally NBER Working Paper No. 33641, April 2025). [doi:10.1287/orsc.2025.20702](https://doi.org/10.1287/orsc.2025.20702)
17. **Kubernetes Authors.** "Controllers." *Kubernetes Documentation*, section "Controller pattern." [kubernetes.io/docs/concepts/architecture/controller](https://kubernetes.io/docs/concepts/architecture/controller/). Accessed December 26, 2026.
18. **Bonney, K., Breaux, C., Dinlersoz, E., Foster, L., Haltiwanger, J., & Pande, A.** (2026). *The Microstructure of AI Diffusion: Evidence from Firms, Business Functions, and Worker Tasks.* U.S. Census Bureau, Center for Economic Studies Working Paper CES 26-25R (October 2026 revision), Sections 5–6 and Figure 21, p. 41. [Working paper](https://www2.census.gov/library/working-papers/2026/adrm/ces/CES-WP-26-25R.pdf)
19. **Bainbridge, L.** (1983). "Ironies of Automation." *Automatica*, 19(6), 775–779. [doi:10.1016/0005-1098(83)90046-8](https://doi.org/10.1016/0005-1098%2883%2990046-8)
20. **Kerr, S.** (1975). "On the Folly of Rewarding A, While Hoping for B." *Academy of Management Journal*, 18(4), 769–783. [doi:10.5465/255378](https://doi.org/10.5465/255378)
21. **METR; Kwa, T., West, B., Becker, J., Deng, A., Garcia, K., Hasin, M., Jawhar, S., Kinniment, M., Rush, N., Von Arx, S., Bloom, R., Broadley, T., Du, H., Goodrich, B., Jurkovic, N., Miles, L. H., Nix, S., Lin, T., Parikh, N., Rein, D., Sato, L. J. K., Wijk, H., Ziegler, D. M., Barnes, E., & Chan, L.** (2025–2026). Original paper: *Measuring AI Ability to Complete Long Tasks* (March 2025, [arXiv:2503.14499v1](https://arxiv.org/abs/2503.14499v1)); methodology release: *Time Horizon 1.1* (January 29, 2026, [metr.org/blog/2026-01-29-time-horizon-1-1](https://metr.org/blog/2026-01-29-time-horizon-1-1/)); dated benchmark dataset: *Task-Completion Time Horizons of Frontier AI Models* (last model addition May 8, 2026; maintenance freeze noted September 8, 2026, [metr.org/time-horizons](https://metr.org/time-horizons/)).
22. **Becker, J., Rush, N., Barnes, E., & Rein, D.** (2025). "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity." arXiv:2507.09089 (July 2025). [arxiv.org/abs/2507.09089](https://arxiv.org/abs/2507.09089)
23. **Fiszbein, M., Lafortune, J., Lewis, E. G., & Tessada, J.** (2024). "Powering Up Productivity: The Effects of Electrification on U.S. Manufacturing." *National Bureau of Economic Research Working Paper*, No. 28076 (November 2020; revised April 2024). [NBER WP 28076](https://www.nber.org/papers/w28076)
24. **Becker, J., Rush, N., Cunningham, T., Rein, D., & Mahamud, K. (METR).** (2026). "We are Changing our Developer Productivity Experiment Design." *METR Research Blog* (February 24, 2026). [metr.org/blog/2026-02-24-uplift-update](https://metr.org/blog/2026-02-24-uplift-update/)
25. **Cui, Z. (K.), Demirer, M., Jaffe, S., Musolff, L., Peng, S., & Salz, T.** (2026). "The Effects of Generative AI on High-Skilled Work: Evidence from Three Field Experiments with Software Developers." *Management Science*, 72(11), 9408–9420. [doi:10.1287/mnsc.2025.00535](https://doi.org/10.1287/mnsc.2025.00535)
26. **Humlum, A., & Vestergaard, E.** (2026). "Still Waters, Rapid Currents: Early Labor Market Transformation under Generative AI." *National Bureau of Economic Research Working Paper*, No. 33777 (May 2025; revised March 2026). [NBER WP 33777](https://www.nber.org/papers/w33777)
27. **Patwardhan, T., Dias, R., Proehl, E., Kim, G., Wang, M., Watkins, O., Fishman, S. P., Aljubeh, M., Thacker, P., Fauconnet, L., Kim, N. S., Chao, P., Miserendino, S., Chabot, G., Li, D., Sharman, M., Barr, A., Glaese, A., & Tworek, J.** (2025). "GDPval: Evaluating AI Model Performance on Real-World Economically Valuable Tasks." arXiv:2510.04374 (October 5, 2025). [arxiv.org/abs/2510.04374](https://arxiv.org/abs/2510.04374)
28. **Qwen Team (Alibaba).** (2026). *Qwen4-35B-A3B Model Card* (Apache 2.0 open-weight sparse MoE multimodal model: 35B language-model parameters with 3B active, plus 20B n-gram embeddings and 2B MTP; MTP update December 7, 2026). [huggingface.co/Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
29. **National Institute of Standards and Technology (NIST), Center for AI Standards and Innovation (CAISI).** (2026). *AI Agent Standards Initiative* (announced February 17, 2026). [Announcement](https://www.nist.gov/news-events/news/2026/02/announcing-ai-agent-standards-initiative-interoperable-and-secure) · [nist.gov/caisi/ai-agent-standards-initiative](https://www.nist.gov/caisi/ai-agent-standards-initiative)
30. **OWASP GenAI Security Project.** (2025). *OWASP Top 10 for Agentic Applications for 2026* (published December 9, 2025). [genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)

---

### How to Cite This Article

> Mozano, A. (2026). *Designing the Post-AI Enterprise: What Factory Electrification Teaches Us About Rebuilding Organizations Around Persistent Obligations*. Architecture Monograph, December 2026. [https://keyexchange.org/post-ai-enterprise/](https://keyexchange.org/post-ai-enterprise/) · Contact: [ash@keyexchange.org](mailto:ash@keyexchange.org).

---

### License, Authorship, and AI-Assistance Disclosure

- **License:** Copyright © 2026 Ashton Mozano. Released under Creative Commons Attribution 4.0 International (CC BY 4.0), [https://creativecommons.org/licenses/by/4.0/](https://creativecommons.org/licenses/by/4.0/).
- **Author Identity:** Ashton Mozano · ORCID: [https://orcid.org/0009-0009-7801-019X](https://orcid.org/0009-0009-7801-019X) · Contact: [ash@keyexchange.org](mailto:ash@keyexchange.org)
- **Independent Capacity:** The views expressed are strictly the author's own and do not represent any current or former employer.
- **Generative AI Disclosure:** During the preparation of this monograph, the author used large language models (Gemini, GPT, and Claude) for structural editing, adversarial review, and drafting assistance across manuscript revisions. After using these tools, the author reviewed, edited, and finalized the text, audited the bibliography and cited figures against accessible primary texts, datasets, and publisher records, and takes full responsibility for all claims and content.
