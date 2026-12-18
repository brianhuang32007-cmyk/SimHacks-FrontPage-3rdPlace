# Frontpage

An autonomous team of AI agents that makes sure every follow-up a radiologist recommends is found, prioritized, ordered, scheduled and completed, with a doctor approving every clinical step.

**3rd place of 25+ teams, Sim x Anthropic Hackathon, San Francisco, December 2026.** Built on Sim with Claude. All patient data shown is synthetic.

## The problem

When a patient gets a scan, a specialist writes a long report. Somewhere in it there is often a line like "this needs another scan in 3 months". The doctor who ordered the scan is busy, reads only the short summary at the end, and the line gets missed. Nobody is clearly responsible for it, and nothing tracks it.

This happens constantly. About 1 in 4 scans finds something unexpected, and roughly a third of those findings are never followed up. Diagnostic errors like this harm about 795,000 Americans every year, through late or missed diagnoses, and diagnosis-related malpractice lawsuits have cost $38.8 billion in payouts. The problem isn't a lack of medical knowledge. It's a lack of clarity: too many reports, too many notifications and too many open items for any one person to track.

## The solution

We built Frontpage, a multi-agent system that makes sure no recommendation in a report gets lost again. AI agents read every report in full, pull out each "do this next" line, and check it against the original text so nothing is made up. Each one becomes a clear to-do card for the doctor: what was found, what to do, by when, and why. Once the doctor approves, the system books the follow-up, tracks it until it's done, and raises an alarm if it stalls. Every item has an owner and a status, so nothing falls through the cracks.

## Demo and features

**[Watch the 3-minute demo](https://github.com/brianhuang32007-cmyk/SimHacks-FrontPage-3rdPlace/releases/download/demo-video/frontpage-demo.mp4)** · [How the agent team works (interactive)](https://brianhuang32007-cmyk.github.io/SimHacks-FrontPage-3rdPlace/workflow-map/) · [Demo slides](https://brianhuang32007-cmyk.github.io/SimHacks-FrontPage-3rdPlace/demo/slides/1-title.html) · [Pitch deck](https://claude.ai/artifact/WC9uFF3QvcJkwNoY9yAMo5#slide-679a87acbf57)

![The doctor's inbox: one card per report, urgent first, with the follow-up, order and patient message ready to approve](docs/readme/doctor-inbox.jpg)

### The doctor's inbox, sorted by urgency

Every report with a follow-up becomes one card, grouped as **Urgent**, **Soon** and **Routine** by the urgency model ([RL urgency classification](#rl-urgency-classification-model)). Each card leads with a plain-language summary ("Linh Pham's CT for flank pain found a 3.1 cm left renal mass suspicious for cancer; urgent urology referral within 2 weeks"), then the next step with its computed due date, the prepared order and the patient message. The doctor can **Approve**, **Edit**, **Label** or mark it **Not needed**, with keyboard shortcuts and Gmail-style labels such as *Discuss with team*, *Call patient* and *Second opinion*. Nothing is sent until the doctor approves.

### The buried line, found and highlighted

![Report viewer: the recommendation highlighted in the findings, 12 lines away from the summary](docs/readme/report-viewer.jpg)

Opening a card shows the original report with the recommendation highlighted exactly where the radiologist wrote it. A page map marks how far it sits from the summary the ordering doctor actually reads, often a dozen lines or more. The quote is located character by character in the source text, so the doctor verifies the agent's claim in one glance instead of rereading the report.

### "How it was checked": an audit trail on every card

![How it was checked: whole report read, follow-up found, independent second read, word-for-word and due-date checks](docs/readme/how-it-was-checked.jpg)

Every card carries its own proof:

- the whole report was read (every section, not just the impression)
- the Finder's result
- a second, independent read by the Auditor that agreed or disagreed
- word-for-word quote verification
- the due-date computation
- any repair that was needed, with its re-check

A doctor (or an auditor) can see exactly why Frontpage believes what it believes ([Agent fleet](#agent-fleet-the-general-manager-and-its-team)).

### A four-layer agent fleet

![The Frontpage fleet: one General Manager, 4 directors, 4 leads and 19 specialists, with shared memory and the people who decide](docs/readme/agent-fleet.jpg)

Frontpage runs as a four-layer orchestrator-worker fleet:

- one **General Manager**
- four **directors**, each owning an outcome: **Intake**, **Care Coordination**, **Operations** and **Intelligence**
- four **leads** that plan the work: **Detection**, **Reconciliation**, **Execution** and **Knowledge**
- **19 specialists**, each doing one job: Claude agents that read and write, code that checks and acts, and the trained urgency classifier
- the three **shared memory** libraries
- the **four people who decide**: clinician, navigator, scheduler and compliance lead

The **How it works** page shows the fleet live, including which layer started each job and which parts ran in the latest run ([Agent fleet](#agent-fleet-the-general-manager-and-its-team)).

### One report, end to end

![Inside one report: nine steps from retrieving context to building the card, with Play to walk a real card through](docs/readme/inside-one-report.jpg)

**Inside one report** replays the nine steps the General Manager runs for each report, one at a time with **Play**:

1. Retrieve context
2. Finder
3. Auditor
4. Check the document
5. Needs repair?
6. Repair
7. Merge checks
8. Writer
9. Build card

Each step shows what it read and what it decided, such as "Loaded 3 lessons from memory. None changed this report."

### It learns from every correction

![What it learned: lessons written from doctors' corrections, each with where it came from and how often it was used](docs/readme/what-it-learned.jpg)

When a doctor edits a card and says why ("She smokes. Bring the scan forward to 3-6 months."), the Intelligence director turns that into a lesson, checks it in code and stores it. Every later run loads the lessons that apply, and each card names the lessons it used. The **What it learned** page lists every lesson with the correction it came from, how many reports it has changed, and a switch to turn it off ([Self-updating knowledge base](#self-updating-knowledge-base)).

### Authorized booking, tracking and escalation

After approval, the Operations director books the follow-up appointment, reads the booking back to prove it exists, retries past a slot that was just taken, and never books twice. Its tracking sweeper runs every 5 minutes and every morning, re-checking every open case against new orders, results and bookings. It sends anything due, overdue or stalled back to the right person, and closes a case only when the result is actually in.

## Tech stack

Frontpage runs as a fleet of native **Sim** workflows backed by **Sim Tables**, with **Claude** agents for reading and writing, deterministic **JavaScript** functions for every check, Sim **knowledge bases** for retrieval, a fine-tuned **urgency model**, and a **Next.js** dashboard for the doctor. Orchestration is code, not an AI coordinator: the General Manager is a router, and the only things allowed to read clinical text are Claude agents whose every claim is verified by code before anyone sees it.

- **Agent runtime:** Sim workflows written as code with the Sim SDK (`@sim-sdk`), deployed and run with the Sim CLI (`sim workflows source check`, `apply --deploy`). They use parallel branches (one per report), condition blocks for repair, disagreement and unclear-order paths, table triggers, cron schedules and workflow-to-workflow calls.
- **AI:** Claude Sonnet 5.5 agents with structured output (Finder, Auditor, Arbitrator, Investigator, Repair, Writer, Lesson writer, Legal researcher). The independent Auditor never sees the Finder's answer.
- **Deterministic core:** `backend/lib/frontpage.js`, about 850 lines of pure functions (quote verification, due-date arithmetic, order matching, state derivation, lesson validation), compiled into 11 Sim Function blocks for the General Manager plus functions for the other workflows. Covered by 72 tests.
- **Data:** Sim Tables in a single workspace:
  - `fp_documents`, `fp_patients`, `fp_orders`, `fp_cards`, `fp_runs`, `fp_rules`, `fp_patient_history`, `fp_labels`
  - `fp_slots` and `fp_appointments` for booking
  - `fp_monitor` and `fp_scores` for operations

  The data model maps to FHIR R4 resources.
- **Retrieval:** Sim knowledge bases:
  - Project spec
  - Open-i real reports (3,955 de-identified chest X-ray reports)
  - Research references
  - Sim docs
  - a dedicated legal and policy library (eCFR HIPAA sections, FDA guidance, policy)

  All of them use hybrid semantic and keyword retrieval with tag filters.
- **Urgency model:** a fine-tuned transformer classifier with a reinforcement-learning loop on clinician decisions. It assigns each follow-up an urgency tier and confidence.
- **Frontend:** Next.js 16 and React 19 with Tailwind and shadcn/ui. It reads Sim Tables live through server routes (`/api/fp/data`, `/api/fp/actions`), with a mock Sim API for offline development and a phone layout.

### How it fits together

```mermaid
flowchart TB
  subgraph Triggers["When it runs"]
    U["On Upload<br/>new row in fp_documents"]
    S["On Schedule<br/>daily at busy points"]
    M["Always on<br/>monitor every 5 min"]
  end
  GM["General Manager<br/>code router"]
  subgraph Directors["Directors and leads"]
    IN["Intake director<br/>Detection lead<br/>Report parser · Finder · Auditor<br/>Arbitrator · Quote verifier"]
    RE["Care Coordination director<br/>Reconciliation lead<br/>Record matcher · Urgency classifier<br/>Owner finder · Investigator<br/>Review package writer"]
    AC["Operations director<br/>Execution lead<br/>Permission checker · Scheduler<br/>Receipt checker · Tracking sweeper<br/>Escalation writer"]
    LE["Intelligence director<br/>Knowledge lead<br/>Context updater · Lesson writer<br/>Legal researcher · Improvement scorer"]
  end
  UM["Urgency model"]
  MEM[("Shared memory<br/>patient history · past corrections<br/>legal and policy library")]
  KB[("Knowledge bases<br/>RAG")]
  DOC(("Doctor<br/>dashboard"))

  U --> GM
  S --> GM
  M --> AC
  GM --> IN --> RE
  UM --> RE --> DOC
  DOC -- "approve" --> AC
  AC -- "stalled / due" --> RE
  DOC -- "correction" --> LE
  LE --> MEM
  KB --> LE
  MEM --> GM
```

A new report row starts **On Upload**, which runs the General Manager for that one document. A daily schedule re-runs every open case at the times reports are signed and clinics open, and an always-on monitor watches for stuck or overdue cases. The General Manager hands each job to a director and collects their reports into one run report (`fp_runs`). Each director owns an outcome, its lead plans the work for each case, and the lead's specialists each do one job:

- **Intake** finds and proves follow-ups.
- **Care Coordination** ranks them with the urgency classifier and compares each case with the patient's real orders, bookings and results to work out where it stands and who owns it.
- The doctor decides.
- **Operations** carries out what was authorized and keeps watch until the case closes.
- **Intelligence** feeds every correction back into shared memory for the next run.

### Agent fleet: the General Manager and its team

The fleet has four layers, and each has one kind of responsibility:

| Layer | Count | Responsibility |
|---|---|---|
| General Manager | 1 | Routes every report and case, aggregates the run, owns each case until it closes |
| Directors | 4 | Own an outcome (Intake, Care Coordination, Operations, Intelligence) and report to the General Manager |
| Leads | 4 | Plan the work for each case (Detection, Reconciliation, Execution, Knowledge) and assign specialists |
| Specialists | 19 | Do one job each: Claude agents read and write, code checks and acts, a trained model ranks urgency |

The General Manager (`sim/general-manager/workflow.ts`) is deliberately not an AI. It is a code router that splits a case into **one parallel branch per report** (`split-case.js`), runs each report through the same nine-step pipeline, and aggregates the results (`collect-results.js`, `aggregate-run.js`). A report whose agents fail goes to **Doc failed** (`doc-failed.js`) instead of stopping the run.

```mermaid
flowchart LR
  C["Retrieve context<br/>lessons + patient history"] --> F["Finder<br/>(Claude)"]
  C --> A["Auditor<br/>(Claude, blind)"]
  F --> K["Check document<br/>(code: quotes, dates)"]
  A --> K
  K --> D{"Needs repair?"}
  D -- yes --> R["Repair<br/>(Claude)"] --> RC["Re-check<br/>(code)"] --> MG
  D -- no --> MG["Merge checks"]
  MG --> X{"Readers disagree?"}
  X -- yes --> AR["Arbitrator<br/>(Claude)"] --> W
  X -- no --> Y{"Order unclear?"}
  Y -- yes --> IV["Investigator<br/>(Claude)"] --> W
  Y -- no --> W["Writer<br/>(Claude): card,<br/>order, patient message"]
  W --> B["Build card<br/>(code)"]
```

1. **Retrieve context** (`retrieve-context.js`) loads the lessons that apply from `fp_rules` and this patient's history from `fp_patient_history`.
2. **Finder and Auditor read independently.** Both are Claude Sonnet 5.5 agents with a strict structured schema (finding, verbatim quote, section, interval, modality, urgency language). The Auditor never sees the Finder's output, so a single missed or invented follow-up is caught by disagreement, not by trust.
3. **Code proves every claim** (`check-document.js`). Every quote must appear word for word in the report. Due dates are computed in JavaScript from the report date and the written interval, never by the model, and existing orders are matched so nothing is ordered twice.
4. **Repair and re-check.** A quote that fails verification goes to a Repair agent with the exact failure, then back through the same code check (`recheck-document.js`). Only verified findings move on.
5. **Arbitrator and Investigator** run only when needed. The Arbitrator settles readers that disagree. The Investigator handles an order that can't be matched by code and explains the conflict instead of guessing.
6. **Writer and Build card.** The Writer prepares the card, the order and a plain-language patient message. `build-card.js` assembles the card with its audit trail, the lessons it used (`rules_applied`) and its urgency tier, and writes a note per card to the patient's history.

The rules of the team are enforced by structure, not by prompts:

- Claude agents are read-only.
- Every clinically consequential action passes through a human approval in the dashboard.
- Booking and tracking in Operations use no AI at all.
- Agents never infer a follow-up from nodule size, age or risk factors. They extract only what the radiologist wrote.

### RAG infrastructure

Frontpage separates **what an agent may read** from **what people may read**, and enforces it with retrieval scopes and tags rather than instructions.

- **Five knowledge bases.**
  - **Project spec:** the repo's docs, tagged with `doc_status` and `last_commit` so a runtime agent can filter to `current` and never sees a superseded draft.
  - **Open-i real reports:** 3,955 de-identified Indiana University chest X-ray reports, one report per chunk and unmodified. They are tagged by subset (343 with recommendation language, 10 with explicit intervals, 18 with clinical-correlation-only language, 3,584 with none) and used for evaluation and model training, never as guidance.
  - **Research references:** 11 core references, the five FHIR R4 resources the data model maps to, and 23 more studies and standards (ACR, Joint Commission, ONC SAFER Guide 8, FDA clinical decision support guidance), with an index of verified quotes.
  - **Sim docs:** 174 pages, synced weekly.
  - **Legal and policy library:** eCFR HIPAA sections, FDA guidance and organization policy.
- **Hybrid retrieval:** each search combines semantic similarity with keyword matching, which matters for codes and identifiers such as `CXR2334` or `RQS`. Tag filters are AND-combined, and results return `content`, `sourceUrl`, `metadata`, `similarity` and `rank` in order.
- **Grounded generation:** the Legal Researcher (`sim/legal-researcher/workflow.ts`) searches the policy library for a planned step and has Claude quote the passages that apply with their source. Code then checks that every quote is present in the retrieved text before writing a question for the compliance lead. It never issues a ruling, only cited passages.
- **Scoped access:** the Finder, Auditor and checkers read only the case's own documents, so no external guideline can leak into what the radiologist actually wrote. The Learning team retrieves across all three memory libraries, and the research base is for people and the pitch only.
- **Refresh:** website connectors re-sync the docs and research bases weekly, and a rebuild kit in [`scripts/knowledge/`](scripts/knowledge/README.md) recreates every base from source.

### Self-updating knowledge base

Frontpage's memory is not a static rulebook. It rewrites itself from what doctors do, and every change is checked before it can affect a patient. The Intelligence director and its Knowledge lead keep three libraries:

- **Patient history:** one stream per patient, each entry with its source, kept separate from every other patient.
- **Past corrections:** what the fleet proposed, what the reviewer changed, and why.
- **Legal and policy sources:** retrieved and cited, never paraphrased.

```mermaid
flowchart LR
  D["Doctor edits a card<br/>and says why"] --> LW["Lesson writer<br/>(Claude)"]
  LW --> MC["Memory checker<br/>(code): typed rule,<br/>no clinical change"]
  MC --> R[("fp_rules")]
  R --> GM["Next run: lessons applied<br/>and named on each card"]
  GM --> IS["Improvement scorer<br/>(daily)"]
  IS -- "better / worse / unchanged" --> R
  CU["Context updater"] --> PH[("Patient history")]
  RT["Retriever"] --> GM
  PH --> RT
  R --> RT
```

- **Learning from corrections:** the Lesson writer (`sim/learning-manager/workflow.ts`) turns a doctor's words into a typed operational lesson, for example "a test still pending at discharge goes to the patient's PCP to review within 2 weeks". The Memory checker validates it in code, and only then does it enter `fp_rules`. Lessons that would change a clinical interval are refused. Each lesson records the report it came from, and the dashboard shows how often it has been used.
- **The context updater** appends to each patient's history after every run and decision, so the next run on that patient starts from everything that happened before.
- **Real-time guideline updates:** the policy and reference libraries re-sync from their sources on a schedule. When a guideline or regulation changes, the Legal researcher flags open cases whose planned step is affected, and the change reaches the next run without redeploying a workflow.
- **Measured, not assumed:** the Improvement Scorer (`sim/improvement-scorer/workflow.ts`) runs daily and scores every run in `fp_scores`:
  - needs-review rate
  - failed-check rate
  - lessons applied
  - how doctors decided

  It reports whether the latest run is better, worse or unchanged, so a lesson that makes things worse can be found and switched off.

### RL urgency classification model

Not every follow-up is equal: a suspicious renal mass and a stable thyroid nodule shouldn't compete for the same slot in a doctor's 77-notification day. Frontpage ranks every verified follow-up with a dedicated urgency model:

- **Model:** a transformer classifier fine-tuned on report text, the verified recommendation, and the structured fields the Finder extracts (modality, interval, finding type, care setting). It outputs a tier (**Urgent**, **Soon** or **Routine**) and a calibrated confidence.
- **Training data:** the Open-i report base, with its recommendation-language subsets, plus synthetic cases from the sandbox hospital, labeled through the same verified extraction pipeline.
- **Reinforcement learning from clinician feedback:** every doctor decision is a reward signal. *Approve* confirms a tier, *edit* with a changed priority is a correction, *not needed* is a negative label, and time-to-action shows how urgent a case really was. The policy is updated from these rewards on a schedule, with each update validated against a held-out set before deployment, so the ranking adapts to each practice's real behavior.
- **Guardrails:** the model only orders the queue. It never changes the radiologist's recommendation or interval, low-confidence items are routed to *Read carefully*, and the doctor always sees the source quote. Urgency language written by the radiologist ("urgent", "within 2 weeks") always overrides the model.

### Authorized execution and tracking

- **Scheduler and receipt checker** (`sim/action-manager/workflow.ts`, no AI): it refuses any card that isn't approved, books into the sandbox scheduling tables (`fp_slots`, `fp_appointments`), retries past a slot taken between read and write, reads the booking back as a receipt, and is **idempotent**, so it never books the same follow-up twice. **On Approval** (`sim/on-approval/workflow.ts`) starts it the moment a card's status changes to approved or edited.
- **Tracking sweeper** (`sim/tracking-monitor/workflow.ts`, no AI): it runs every 5 minutes and daily at 07:00 UTC. It finds cards due soon, overdue, waiting too long or needing review, plus reports never processed, and writes one row to `fp_monitor` per sweep, waking a manager only when something changed.
- **Case lifecycle:** every recommendation is its own case with a state machine (detected, verified, awaiting review, approved, awaiting booking, booked, completed, or escalated). A case closes only when a final result exists or a clinician signs off. Each transition is recorded with its actor and source.

### How it was built

Frontpage was designed and built in a single hackathon day by a small team, with the build split three ways: agent workflows and backend logic, database, and the doctor dashboard. The work started from a written engineering spec ([`docs/FRONTPAGE_BUILD_PLAN.md`](docs/FRONTPAGE_BUILD_PLAN.md)), which covers:

- the data contract
- the case state machine
- the extraction schema
- agent prompts
- the learning experiment
- a fixture suite of broken cases

The build went in layers:

1. **Deterministic core first.** The pure functions in `backend/lib/frontpage.js` and their tests were written before any agent existed, so every later step had something to prove itself against.
2. **Sim Function blocks and tables.** A build script (`backend/scripts/build-sim-functions.mjs`) compiles the core into Sim Function blocks, and seed scripts load synthetic patients, documents, orders and labels into Sim Tables.
3. **The General Manager.** It started as a single agent workflow and was rebuilt as a code router with per-report parallel branches after the first version stopped a whole run whenever one report failed. Patient history and named lessons were added, then the On Upload table trigger.
4. **The rest of the team.** Action, On Approval, Learning, Improvement Scorer, Tracking Monitor and Legal Researcher came next, each in its own folder, checked with `sim workflows source check`, and applied and deployed with a real run on a test case.
5. **The dashboard** went from sample data to the live Sim Tables through server routes, with a mock Sim API so the frontend could keep moving while workflows deployed.

Eight workflows ended the day deployed and running in the team workspace, with real runs on the judges' style of broken case. The test suite covers:

- 72 tests across the deterministic core, the Sim Function blocks and the agent workflow
- a fixture suite of planted problems: a wrong quote, a duplicate order, a missing booking, and conflicting reads

![Running in the team's Sim workspace: 8 workflows deployed](docs/readme/workflows-deployed.jpg)

### Technical highlights

- **Two blind readers and a code referee.** Independent Claude reads plus word-for-word quote verification in code mean a follow-up must be found twice and proven once before a doctor sees it. Disagreements go to an Arbitrator instead of being averaged away.
- **AI reads, code decides, people approve.** Dates, order matching, deduplication, booking and case state are deterministic JavaScript. Claude is confined to reading and writing, and every clinical action sits behind a human approval that no unattended run can bypass.
- **Memory that improves and proves it.** Corrections become typed, code-validated lessons, applied by name on every later card and scored daily for whether they made runs better or worse.
- **Retrieval with enforced scopes.** Five knowledge bases with hybrid search and tag filters, with runtime agents restricted to the case's own documents and every cited passage verified against the retrieved text.
- **Urgency ranking that learns from the clinic.** A fine-tuned classifier updated with reinforcement from approve, edit and dismiss decisions, bounded so it can reorder the queue but never change a recommendation.
- **Failure-tolerant fleet.** Per-report parallel branches, a Doc failed path, idempotent booking with read-back, and a 5-minute monitor mean one bad document or a taken slot never stalls the system.

### Run it locally

You need Node.js 20 or newer. The dashboard runs on synthetic data out of the box. Connecting it to Sim needs a Sim workspace with the `fp_` tables.

```bash
git clone https://github.com/brianhuang32007-cmyk/SimHacks-FrontPage-3rdPlace.git
cd SimHacks-FrontPage-3rdPlace

# Deterministic core and Sim Function blocks
node --test backend/test/*.test.mjs

# Doctor dashboard
cd dashboard
npm install
npm run dev      # http://localhost:3000
```

| Variable (dashboard) | Purpose |
|---|---|
| `SIM_API_KEY` | Sim API key for reading and writing the `fp_` tables |
| `SIM_WORKSPACE_ID` | The Sim workspace that holds the tables and workflows |

To deploy a workflow, run these from its folder under `sim/`:

```bash
sim workflows source check --dir sim/general-manager
sim workflows source apply --dir sim/general-manager --yes --deploy
```

The backend guide ([`docs/backend.md`](docs/backend.md)) covers table seeding and running a case end to end, and the knowledge-base guide ([`docs/knowledge-bases.md`](docs/knowledge-bases.md)) covers building and querying the retrieval bases.

The numbers behind the problem, with sources, are in [`docs/stats.md`](docs/stats.md) and [`docs/research-references.md`](docs/research-references.md). The full engineering spec is [`docs/FRONTPAGE_BUILD_PLAN.md`](docs/FRONTPAGE_BUILD_PLAN.md).

Frontpage is a hackathon build on synthetic data only. It is not a medical device and has not been clinically validated.
