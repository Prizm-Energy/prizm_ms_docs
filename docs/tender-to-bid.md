# Tender to Bid (T2B)

## Introduction

**Tender to Bid (T2B)** takes a tender from its documents to a submitted bid inside the PRIZM
ENERGY portal. The work happens in the **Virtual Tendering Team** of an opportunity: a team of AI
agents prepares each stage of the bid (executive summary, decomposition, technical solution,
risk, benchmarking, pricing, legal, proposal and submission QA), and people approve the result at
agreed control points.

This guide is for:

- Tender and bid managers
- Business Development teams
- Engineers and estimators who review stage outputs
- Managers who approve bids

The guide grows with the programme. Each time a part is finished, the steps it adds for you are
written here.

## Programme progress

| Part | What it delivers | Status |
|---|---|---|
| **Control fixes** | Final human sign-offs can't be switched to Auto, and a hold is released only by a real approval in the current run. | ✅ Closed |
| **Diagnose & freeze** | Shows where bids actually wait and on whom, with a frozen specification. | ✅ Closed |
| Right approver, right wait | Each decision goes to the right person, with a clear waiting time. | In progress |
| **Automation (foundation)** | The run starts on its own, decisions alert people inside the ERP, tender triage and conversion follow one set of rules, tender documents are indexed only after a person approves it, the tender stays the source and the opportunity owns its BOQ, each business stage shows the AI team stages that feed it, and administrators are told when n8n delivery stops. | ✅ Closed |
| The bid stages | Documents, work breakdown, procurement, pricing, approvals, submission and award. | In progress: every document version is kept, outputs from an old version are flagged, documents are registered and marked ready, and problems go on an issue register; the lines that need a supplier price are grouped into RFQ packages, one RFQ per supplier trade; each package is priced from its own RFQ's winner and the bid's priced items are listed with their supplier and quotation (in production since 27 Nov 2026); each work package's materials, manpower, equipment and services are proposed from company items, and the new items are approved automatically (built and tested, not yet released) |

## Open the Virtual Tendering Team

1. Open an opportunity.
2. Select the **Virtual Tendering Team** tab.
3. Select **Run Opportunity** to start a run. The virtual team works through the stages in order
   and pauses only when a person has to decide.

![Virtual Tendering Team tab](./tender-to-bid/img/vtt_overview.png)

- **Intake & Documents**, **Scope Gate & ITP** and **Briefs** hold the set-up of the opportunity.
- Below them, one tab per stage shows its output, and **Decisions** lists what is waiting for you.

## Control fixes

These changes make sure no bid moves past a person who must approve it.

### Set the control mode of a stage

1. Open **Scope Gate & ITP → ITP control matrix**.
2. For each control, choose a mode:

   | Mode | Meaning |
   |---|---|
   | **Auto** | The virtual team carries on without stopping. |
   | **WP** (Witness point) | The virtual team carries on and notifies the owner. |
   | **HP** (Hold point) | The run stops until a person approves. |
   | **NR** | The control is skipped. |

3. To set many controls at once, choose a preset at the top: **All Hold**, **Conservative**,
   **Witness-heavy** or **Full Auto**. The counters on the right show how many controls are in each
   mode.

![ITP control matrix](./tender-to-bid/img/itp_control_matrix.png)

### Final sign-offs always stay on Hold

The final human sign-offs stay on **HP** under every preset, including **Full Auto**, and can't
be changed one by one:

| Stage | Control |
|---|---|
| Executive Summary | Human acceptance |
| Benchmarking | Accept benchmarks |
| Pricing / RFQ | Margin and contingency gate |
| Proposal | Human acceptance |
| Submit QA | Human sign-off (statutory gate) |

Every change of a control's mode, and every refused attempt to move a final sign-off off Hold, is
recorded in the TenderOps audit trail.

![Executive Summary holds](./tender-to-bid/img/itp_mandatory_signoff.png)

### Release a hold

1. When a run reaches a Hold point, open **Decisions**.
2. Choose **Release hold — continue**.
3. Select **Submit decisions**.

Keep in mind:

- The approval belongs to **that run only**. If the opportunity is run again, the same hold stops
  the new run and asks again.
- Only an explicit **Release hold** counts. **Keep on hold** never releases anything.
- A stage can have several holds. Releasing one shows the next; they are not released together.

### "Re-approval required after control fix"

Approvals given before the control fixes were not tied to a run, so they no longer release a hold.
When such a hold comes back, its title ends with **"Re-approval required after control fix"** and
its text names the earlier decision.

1. Read the earlier decision named in the text.
2. Approve the hold again to continue.

This happens once per control and opportunity; after that, holds look normal.

### Answer decisions

![Decisions box](./tender-to-bid/img/decisions_box.png)

1. Open the **Decisions** tab. The counter shows how many decisions are waiting.
2. For each decision you want to settle, choose one answer and, if needed, add a note.
3. Select **Submit decisions** once. All your answers are sent together.

| Kind | When it appears | Answers |
|---|---|---|
| **Blocker** (a hold) | The run reached a Hold point. | Release hold — continue · Provide input and re-run this stage · Keep on hold |
| **Escalation** | The virtual team could not close all gaps itself, for example claims without a source. | Provide missing input — re-run stage · Waive gaps and continue with documented risk · Hold pursuit pending clarification |
| **Send this fault to IT?** | A stage failed on a technical fault and the system drafted a support ticket. | Send this ticket to IT · Not a technical fault — send to the stage owner · Keep the run on hold |
| **Technical fault — IT** | The support ticket was sent, or could not be sent. For IT. | Fault fixed — re-run the stage · Not a technical fault — send to the stage owner · Keep the run on hold |
| **Source lane: switch to Storage Box?** | A run is refused because its SharePoint copy cannot be verified. | Switch to Storage Box and retry · Keep on hold |

**Who can answer:** the person the decision is assigned to, and any administrator.

Choosing **Switch to Storage Box and retry** (live on production since 10 December 2026) copies the opportunity's
customer files to the Storage Box, each checked against its SHA-256 fingerprint, and the run goes on from there;
SharePoint itself is not changed.

## Where bids wait

This screen shows where bids wait and on whom.

### Read the "Where bids wait" screen

1. Open **Opportunities → Where bids wait** in the left menu. It is read-only and shown to
   administrators and to staff with the TenderOps *view audit* permission.
2. Choose the start date of the period you want to see.
3. Read the cards at the top:
   - **Waits**, and how many are still open;
   - **Median wait**, in days;
   - **Technical faults sent to a business owner**: worker and configuration faults that waited on
     a person instead of IT;
   - **Answered by someone else**: decisions answered by someone other than their owner, usually
     an administrator.
4. Under the cards, choose a tab. Each tab has one table:
   - **Every wait**: one row per wait. Select an opportunity, an owner or the person who answered
     to open them.
   - **By blocker class**: how many waits each class has, how many are open, and the median days.
   - **By owner**: the same per owner, with the oldest open wait.
   - **AI worker availability (last 14 days)**: whether each AI worker is running now and how much
     of the last 14 days it was available. The PH1 target is 95%.
5. Filter or sort any column, or search above the table. The open tab stays in the page link, so
   you can send the link or reload the page and land on the same tab.

A wait is a decision waiting for a person, a run that failed without raising a decision, or a
stage review nobody has approved or rejected yet. Each wait has a blocker class:

| Class | Meaning |
|---|---|
| **H** | A person has to act: a hold, AI output waiting for review, a stage review, or a missing sign-off. |
| **E** | Evidence: a red-flag blocker. |
| **W** | A worker or software fault. |
| **C** | A configuration or connection problem, for example with the AI provider. |

A failed run stops at once, so its waiting time is unknown: it is listed, but left out of the
medians.

### Convert a dismissed tender

A tender **dismissed** in triage can't be converted or marked as converted.

1. Reopen the tender in triage.
2. Convert it as usual.

The dismissal and its reason stay on record.

### The lowest quote is chosen among eligible quotes

In a quotation comparison, the **lowest** quote and the price score come only from quotes that can
be selected. A cheaper quote that is expired or doesn't comply no longer lowers the score of the
compliant quotes, and the compliant leader can be selected automatically.

## Automation

Automation makes the bid move on its own and stop only where a person has to decide.

### The run starts on its own

When a tender is converted and pursued, the Opportunity Run starts by itself as soon as its checks
pass. You don't need to press **Run Opportunity**. The final sign-offs still wait for a person. If
the run can't start within the set waiting time, the problem goes to IT or to the opportunity owner.

### Answer a decision alert

When the virtual team needs a decision, you are told inside the ERP. You don't need Teams.

| Who | Where the alert appears |
|---|---|
| The opportunity's **responsible person** (its owner, if the responsible person is inactive) | The **Opportunities** bell (megaphone icon) in the top bar |
| The decision's **named authority**, the person who may answer it | The **Opportunities** bell |
| **Administrators** | The **Tender Alerts** bell (gavel icon), marked *TenderOps · decision requested* |

The alert names the opportunity, the question and its due time, and comes from **Prizm automation**.

1. Select the alert. It opens the opportunity's **Decisions** tab with the decision waiting.
2. Answer it as described in *Answer decisions* and select **Submit decisions**.
3. The alert is marked read for everyone who received it, so the bell shows only what is still
   waiting.

If the responsible person is also the named authority, they get one alert, not two. The
responsible person is told even when only the authority or an administrator may answer.

### Change the TenderOps settings (administrators)

1. Open **Opportunities → Settings → TenderOps**. You need to be an administrator, or have the
   TenderOps *manage settings* permission.
2. Choose a section: automation, approvals and gates, pricing and suppliers, AI review,
   integrations, people, background services, or display.
3. Change a setting and save.

- **Decision alerts inside the ERP**, in the Automation section, switches decision alerts on or off.
  It is on by default.
- Sending events to n8n, for example Teams cards, is optional and is set in the same section. When it
  is set up, administrators are alerted if delivery stops (see *Get told when n8n stops receiving
  events*).
- **IT ticket department** and **IT ticket priority**, in the Integrations section, choose where a
  technical fault's support ticket goes and how urgent it is. Left empty, the ticket goes to the
  *Information Technology* department with *Medium* priority (see *Send a technical fault to IT*).
- **G&A %**, **Finance %** and **Contingency %**, in the Pricing section, are the company defaults of a bid's percentage
  costs, each a % of its direct cost. They are 0 until the company sets them; one opportunity can use its own % with a
  note on its **WBS-CBS → Overheads** tab.
- **Hours in a working day** (8 by default), in the Pricing section, turns timesheet hours into days for the bid team
  time.
- **RFQ company for bids**, in the Pricing section, is the company of an RFQ sent from a bid whose opportunity has no
  company of its own. With neither, Send to RFQ is refused.
- The values in use today (set on 26 November 2026): G&A **10%**, finance **2%**, contingency **5%**, **8** hours in a
  working day, and RFQ company **PRIZM ENERGY FOR ELECTROMECHANICAL CONTRACTING L.L.C (PEM)**.
- **Background services** switches three scheduled jobs on or off: Virtual Team morning briefs, VTO
  creation-event reconciliation and VTO source parity reconciliation. All three are off by default. A job
  that is off does no work and writes nothing to the error log; switch one on only when its server and data
  are ready.
- **AI tools during a stage**, in the AI review section (TenderOps 2.83.0). When **Agent loop** is on, the AI can
  look things up while it works on a stage. Each thing it can look up has its own switch, named after the tool:
    - **search_vector_db**: search the documents of the tender by meaning. With this one off, stages run in one pass
      with the evidence fetched beforehand, and the other tools are not used.
    - **search_catalog**: list the files of the tender in the Storage Box.
    - **get_boq_lines**: read the BOQ lines taken from the tender documents.
    - **get_cost_snapshot and get_price_revision**: read the frozen cost and the approved price revision (one switch).
    - Searching past bids keeps its own switch, **Use past bids as precedent**.

    All are off by default: switch on the ones the AI may use. A tool that is off is not offered to the AI. The tools
    only read; none of them changes anything. See *Choose which tools the AI may use* below.

### Choose which tools the AI may use (administrators)

While it works on a stage, the AI can look things up in the tender: its documents, its file list, its BOQ lines, and
the bid's cost and price. Each of these is a tool with its own on/off switch.

1. Open **Opportunities → Settings → TenderOps** and select the **AI review** tab. You need to be an administrator, or
   have the TenderOps *manage settings* permission.
2. Make sure **Agent loop (tools during a stage)** is ticked. Without it, the AI uses no tool at all.
3. Tick the tools the AI may use:

    | Switch | What the AI can then do |
    |---|---|
    | **Agent tool: search_vector_db** | Search the documents of the tender by meaning. The other tools work only when this one is on. |
    | **Agent tool: search_catalog** | List the files of the tender in the Storage Box. |
    | **Agent tool: get_boq_lines** | Read the BOQ lines taken from the tender documents. |
    | **Agent tools: get_cost_snapshot and get_price_revision** | Read the frozen cost and the approved price revision. |
    | **Use past bids as precedent** | Search earlier bids for similar work. |

4. Select **Save**. The change applies to the next stage that runs; a stage already running is not affected.

**What happens when a tool is off**

- The AI is not offered that tool, and a call to it is refused.
- With **search_vector_db** off, a stage runs in one pass: the system gathers the tender's evidence first and gives it
  to the AI, and the AI calls no tool. This is how stages ran before the agent loop.
- The tools only read. None of them changes the tender, the BOQ or the price.

**What each combination does**

| Agent loop | search_vector_db | Model chosen for the stage | What the stage does |
|---|---|---|---|
| Off | any | any | Runs in one pass with the evidence gathered first. No tool. |
| On | Off | any | Runs in one pass with the evidence gathered first. No tool. |
| On | On | Cloud model from OpenAI | The AI uses the tools that are switched on while it writes. |
| On | On | Another cloud model (for example DeepSeek) | Runs in one pass: the tool loop works with OpenAI only. |
| On | On | Local model | **The stage stops** with the message *Local agentic execution is not yet supported…*. Choose a cloud model for that stage, or switch off search_vector_db or Agent loop, and run the stage again. |

- With a local model, the stage is never moved to a cloud model behind your back. It stops and says why (plan test E33).
- The stage settings accept only one local model setup. Saving more than one is refused with
  *model_configuration_multiple_local_policies_unsupported*.
- Tools are used only when a stage reads the tender through the evidence index. An opportunity whose files are on the
  Storage Box reads them directly, so its stages run in one pass even with every switch on.

**Values in use today** (set on 28 November 2026, TenderOps 2.83.0): **Agent loop** on, **Use past bids as precedent**
off, and all four tool switches **off**, so stages run in one pass with the evidence gathered beforehand.

### Convert a tender: one tender, one opportunity

A tender can be converted from the tender screen, through the API or from the eSupply extension.

1. Select **Convert** on the tender.
2. If someone else converts the same tender at the same moment, you see *"Tender already exists in
   opportunities"*. Open the tender to reach the opportunity.
3. If you see *"This tender is being converted by another request. Wait a moment and try again."*,
   wait a moment and try again. You reach the same opportunity.

### Check the conversion receipt

Every conversion leaves a **Conversion receipt** that shows whether the follow-up steps finished.

1. Open the converted tender. On its **Main** tab, a mark shows the state of the conversion
   (✓ finished, ⚠ needs attention), with the link **Conversion details in TenderOps**.
2. Open the **Activity Log** tab. It starts with the conversion:
   - who converted the tender and when, and the opportunity it became;
   - how many steps finished, and a mark for each step: ✓ done, ⚠ needs a look, ✗ did not report.
     Point at a step to see what it did;
   - a line when the tender's BOQ changed after the conversion.
3. Select **Details in TenderOps** to see every step with what it did, the conversion's warnings and,
   when the receipt needs attention, how an administrator runs the steps again. Running them again
   never creates a second opportunity.

| Step | What it does |
|---|---|
| SharePoint access for the opportunity team | Gives the opportunity team access to the bid folder. |
| Bid decision recorded on the opportunity | Records that converting the tender was the decision to bid. |
| Triage record marked converted | Moves the tender to *Converted* in tender triage. |
| TenderOps conversion event and preparation | Prepares the opportunity for the virtual tendering team. |

A receipt that needs attention also raises one **Tender Alert** (gavel icon). Select it to open the
tender. Tenders converted before the receipt existed have none.

### Link a pursued tender that matches more than one opportunity

The ERP regularly checks the tenders marked **Pursue** in triage and moves a tender to
**Converted** by itself only when **exactly one** live opportunity matches its number and no other
tender owns it.

When more than one opportunity matches, you get one **Tender Alert** listing the candidates.

1. Select the alert and open the candidate opportunities.
2. Decide which one is the tender's bid.
3. In triage, use **Link opportunity** to link it by hand.

Every tender the ERP marks as converted is written to the activity log.

### Work in tender triage

An administrator gives access:

1. Open **Setup → Staff → Roles** (or the staff member).
2. Under **Tenders - Tender Triage**, tick the permission:

   | Permission | What you can do |
   |---|---|
   | **View** | Open **Tenders → Triage** and read the queue and each tender's details. No action buttons. |
   | **Edit** | Everything in View, plus **Pursue**, **Watch**, **To inbox**, **Dismiss**, **Reopen**, **Link opportunity**, **Not converted** and **Undo**. |

3. Save.

Administrators can always do everything. Muting an authority or a sub-division stays with
administrators, because it hides every future tender from it.

Each action is offered only from the right status, on the triage screen and in the mobile app:

| Action | Available when the tender is in |
|---|---|
| Pursue | Inbox, Watch |
| Watch | Inbox |
| To inbox | Watch |
| Dismiss | Inbox, Watch, Pursue |
| Reopen | Dismissed |
| Link opportunity (mark converted) | Pursue |
| Not converted | Converted |

- **Link opportunity** needs a live opportunity of this tender that no other tender is linked to.
- **Not converted** is refused when the tender was really converted into that opportunity. It still
  removes a wrong link made by hand or by the regular check.
- **Undo** reverses only the last decision, and only the person who made it or an administrator can
  undo it.
- If you see *"This item was changed elsewhere in the meantime. Refresh the page and try again."*,
  nothing was changed: refresh and look again.

Every decision, and every refused attempt, is written to the activity log.

### Index a tender's documents

A tender's documents are indexed for the Virtual Tendering Team **only after a person approves
it**. Tenders indexed before this rule keep working.

![Tender Indexing screen](./tender-to-bid/img/indexing-01-screen.jpg)

1. Open **Tenders → Tender Indexing**. Every converted tender has one row.
2. Use the **Indexing status** filter to show one status, for example *Not approved* or *Failed*.
3. To index one tender, select **Index now** on its row.
4. To index several, tick them and select **Index selected**.
5. Select the document count of a tender to see the state of each file.

Pressing **Index now** or **Index selected** is the approval. It is recorded with your name and the
time, and after it any change to the tender's files is kept in step automatically. A tender whose
job is already waiting is not queued twice.

| Status | Meaning |
|---|---|
| **Not approved** | Nobody approved indexing for this tender yet. Nothing is indexed automatically. |
| **Queued** | Approved; the indexing job is waiting for the indexing computer. |
| **In progress** | The documents are being indexed now. |
| **Indexed** / **Partly indexed** | All, or some, of the documents are indexed and not yet verified. |
| **Verified** | Every document is indexed and matches the current files. |
| **Files changed** | Files changed after the last verification; they are re-indexed automatically. |
| **Failed** | The last run failed. The **Last error** column says why; press **Index now** to try again. |

![Documents of one tender](./tender-to-bid/img/indexing-02-documents.jpg)

The marked items show the opportunity of the tender, each file's indexing status, and the units and
vectors made from each file.

The tender page also shows the status next to the **Opportunities** button. Select it to open Tender
Indexing:

![Indexing status on the tender page](./tender-to-bid/img/indexing-03-tender-badge.jpg)

To give access, an administrator opens **Setup → Staff → Roles** and, under **Tender Indexing**,
ticks:

![Tender Indexing permission](./tender-to-bid/img/indexing-04-permission.jpg)

- **View (Global)**: open the screen and see every tender's status and documents.
- **Approve and start indexing**: everything in View, plus **Index now** and **Index selected**.

Administrators can always do both. Every approval and every indexing job is written to the activity
log. Tenders that were not converted into an opportunity are not listed yet.

### Read the RAG backlog

Reading a tender's files for the bid does not wait for indexing: the files are read directly. Indexing
for the AI team's search (RAG) is an extra step that catches up when the indexing computers run. The
top of **Tenders → Tender Indexing** shows what is still waiting:

| Tile | What it counts |
|---|---|
| **Documents waiting for RAG** | Documents not indexed yet, in how many tenders, and how many failed on the last try. |
| **Approved, waiting for a worker** | Documents of approved tenders, waiting for an indexing computer, and the oldest one. |
| **Tender not approved for indexing** | Documents of tenders nobody approved yet. **Index now** approves them. |
| **Embed jobs in the queue** | Indexing jobs waiting or running, and the oldest one. |

A large number here does not stop a bid. It only means the AI team's search does not cover those
documents yet.

### Check a tender change after conversion

Converting copies the tender's BOQ into the opportunity. The tender keeps its BOQ, and a later change
to the tender (a BOQ upload, an RFQ document or a portal update) changes the tender only.

When the tender's BOQ changes after conversion, the opportunity's responsible person gets a
notification and a Tender Alert is raised.

![Tender changed after conversion](./tender-to-bid/img/source-change-01-receipt.jpg)

1. Open the tender and its **Activity Log** tab. The conversion indicators name the opportunity and
   say when the latest change was found.
2. Open the opportunity and compare the two BOQs.
3. Update the opportunity's BOQ if you need to.

A portal that re-sends the same lines is not a change. Each new change alerts once.

- **A tender is linked only to its own opportunity.** Converting creates the tender's own
  opportunity unless exactly one older, live opportunity without a tender matches its number.
- **The tender's documents stay in the opportunity folder.** Converting moves the tender's SharePoint
  folder into the opportunity's folder. Later syncs, Outlook files, uploads and the tender portals
  put anything meant for the old folder into the opportunity folder, so all files are in one place.

### Fill an empty opportunity BOQ from its tender

Opening a tab never changes the opportunity's BOQ; you decide when it is filled.

![Copy BOQ from tender](./tender-to-bid/img/boq-source-01-copy.jpg)

1. Open the opportunity's **BOQ** tab. The **BOQ source** box at the top shows the tender and its BOQ
   lines.
2. Select **Copy BOQ from tender**. It appears only while the opportunity's BOQ is empty, and only for
   staff who may edit BOQs.

The copy works once: a BOQ that already has lines is never copied over. Converting a tender copies its
lines for you; the button is for an opportunity whose tender received its BOQ later.

### Review a tender change on the opportunity BOQ

![Tender change waiting for review](./tender-to-bid/img/boq-source-02-pending.jpg)

1. Read the warning in the **BOQ source** box: the tender's BOQ changed after the latest revision.
   The opportunity's BOQ was not changed.
2. Compare the two and update the opportunity's BOQ if you need to.
3. Write what you reviewed.
4. Select **I reviewed the change**. Your review is saved as a new revision and the warning goes
   away.
5. Read the revision list: the first copy of the tender BOQ, then every reviewed change, with who,
   when and the note.

The warning only informs you; it does not block anything. Every copy and every review is written to
the activity log.

### See which AI team stages feed a business stage

The opportunity's business stages and the AI team's stages are linked by one fixed map.

![AI team stages on the pursuit timeline](./tender-to-bid/img/stage-map-01-timeline.jpg)

1. On the pursuit timeline, read the **AI** count under a business stage: how many of the AI team
   stages that feed it are complete. It turns bold when all are complete. Only staff who may see the
   AI team's work see it.
2. Stages with no count (**Site Visit**, **Client Evaluation**, **Outcome**) have no AI team stage.
3. Select a stage to see, under its checks, **AI team stages for this stage**, each with its status. A
   failed stage is red.

![AI team stages grouped by business stage](./tender-to-bid/img/stage-map-02-ai-team.jpg)

4. On the **AI Team** tab of the timeline, the AI team stages are grouped under the business stage
   they feed, in pipeline order. A failed one is red.

![Feeds badge on an AI team stage](./tender-to-bid/img/stage-map-03-feeds.jpg)

5. In the **Virtual Tendering Team** tab, each AI team stage shows **Feeds: …**, the business stage
   its work goes to. For example, *Benchmark* feeds *Resource Pricing*.

| Business stage | AI team stages that feed it |
|---|---|
| Opportunity Init | Prep, Parse |
| Scope & Solution | Executive, Decompose, Technical |
| Site Visit | none |
| Resource Pricing | Benchmark |
| Commercial Estimate | Risk, Pricing |
| Proposal Review | Legal, Proposal |
| Submission | Submit QA |
| Client Evaluation | none |
| Outcome | none |

The counts only inform you; they do not complete or block a business stage. When a tender is
converted with stage assignees, the stage names are read from the same map. A stage that has no
assignee on the opportunity is refused with a clear reason.

### Get told when n8n stops receiving events

The ERP regularly checks whether its events still reach n8n, so administrators don't have to open
the settings to find out that delivery stopped. The check runs only where n8n is set up (address
and secret filled in, **Send events to n8n** on).

![n8n delivery health](./tender-to-bid/img/n8n-health-01-status.jpg)

1. Open **Opportunities → Settings → TenderOps**, Automation section.
2. Read **Health**:
   - **Healthy**: events are reaching n8n.
   - **Down**: the reasons are listed under it: an event waited longer than the set time, an event
     kept failing, an event was given up, or n8n stopped answering its health check.
   - **Not checked yet**: no check has run since the setting was turned on.
   - **Not checked**: n8n events are off or not set up.

![n8n alert settings](./tender-to-bid/img/n8n-health-02-settings.jpg)

3. Keep **Alert when n8n delivery is down** on (the default). Administrators get one Tender Alert
   when delivery goes down and one when it recovers. Each alert opens this settings page.
4. Set **Waiting time before the alert**. Delivery counts as down when the oldest waiting event is
   older than this.
5. Save.

While delivery is down nothing is lost: the events wait and are sent again when n8n answers.

### Send a technical fault to IT

When a stage keeps failing because of a technical fault (the AI worker, software, a provider or a
setting), the system doesn't send it to IT straight away. It drafts a support ticket first and asks
the stage's authority to approve it.

**As the stage's authority**

1. Open the opportunity's **Decisions** tab and find **Send this fault to IT?**. The draft shows the
   opportunity, the stage, the run, the error (with any secrets removed) and a link back.
2. Choose one answer:
   - **Send this ticket to IT**: add a note if IT needs more context. Your note goes on top of the
     ticket.
   - **Not a technical fault — send to the stage owner**: the stage owner gets the fault instead.
   - **Keep the run on hold**: nothing is sent and the run stays paused.
3. Select **Submit decisions**.

If nobody answers, nothing is sent to IT.

**What IT receives**

- A support ticket in the IT department, assigned to the department's head. If the department has
  no head, the whole department is told, and the decision card says so.
- A **Technical fault — IT** decision on the opportunity, with a link to the ticket. IT fixes the
  fault, then answers **Fault fixed — re-run the stage** to run the stage again.
- If the same stage fails again while the ticket is open, the new failure is added to the same
  ticket as a reply. No second ticket is opened.
- Closing the ticket is recorded on the decision card, but it doesn't re-run anything. Only the
  decision does.

**If the ticket could not be sent**

The decision card shows **Not sent** and the reason, and IT still gets its decision. Fix the cause,
for example choose the IT ticket department in the settings, then select **Retry send** on the card.
The decision's authority or an administrator can retry.

**Before you rely on it (administrators)**

- Make sure the IT department has its head set in **HR Profile → Departments**.
- If IT tickets should go to another department or with another priority, set **IT ticket
  department** and **IT ticket priority** in the TenderOps settings.

### Choose who decides for one opportunity

Each decision of a bid stage goes to the holder of its role: BD manager, Technical authority,
Commercial manager, Legal counsel, Bid authority, or IT support for technical faults. The
**Authority map** (**Opportunities → Authority map**) is the setting for all opportunities. To change
it for one opportunity only:

1. Open the opportunity and its **Stage owners** tab.
2. Each role shows the stages that go to it and its default holder from the Authority map.
3. Choose a person for a role, or **Use the default** to go back to the Authority map.
4. Select **Save**.

From then on, the decisions of that role's stages on this opportunity go to the person you chose.
Other opportunities keep the Authority map. Administrators and staff with TenderOps *manage
settings* can change the stage owners; everyone else sees them.

## The bid stages

### Follow the bid cycle

Every **Supply** opportunity converted from a tender has a **bid cycle**: the steps of the bid, from the conversion of the
tender to the submission, and where each one stands (Opportunities 2.60.0, TenderOps 2.86.0). A Supply opportunity created
by hand gets one too, the first time someone selects **Run Opportunity** (see *Start the bid cycle with Run* below). Install and Supply & Install
opportunities have no bid cycle for now (Opportunities 2.61.0). Open the
opportunity, then **Virtual Tendering Team → Run → Bid cycle**. (**Run** now has two tabs inside it: **Run**, the run as
before, and **Bid cycle**.)

Each row is one step, and one row per file for the document steps:

| Column | What it shows |
|---|---|
| **Stage** | 1. Documents, 2. Tender study, 3. BOQ and items, 4. Pricing, 5. Submission. |
| **Step** | What is done, for example *Approve the BOQ revision*. Select it to open the screen where the work is done. |
| **File** | The file the step is about, for the document and BOQ steps. |
| **Done by** | The system, an approval (automatic or by a person), a person, or an outside party (the suppliers, in the RFQ module). |
| **State** | Done, Waiting for an earlier step, Ready (the system does it), Waiting for a person, In progress, Redo (an input changed), Failed, or Not tracked yet. |
| **What happened** | The result, for example *8 work packages, each with a CBS code*. |
| **Waiting for** | The earlier steps it still waits for. |

Select a row to see the step's history: each change of its state, with the date.

A step starts only when the result it needs exists, not just when the step before it ends: for example, the WBS waits until
the tender breakdown and the BOQ revision are **approved**. Steps that do not depend on each other go on side by side. When
an input changes (a new BOQ revision, for example), the steps that used it show **Redo**.

The WBS and the CBS are built together by one AI run: every work package gets a CBS cost code. After they are approved, the
step *Every work package has a CBS cost code* checks it; the cost snapshot waits for that check.

The bid cycle **does the Documents steps itself** (Opportunities 2.61.0, TenderOps 2.88.0), one job per file, so one file that
fails does not stop the others:
- each file that arrives in **11 - Triage** is sent for AI classification;
- each classified file is filed into the folder the AI proposed, when **Filing of an AI-classified file** is **Auto**; on
  **Manual**, Document Control sends the proposals for approval as before;
- the document register is made again when files arrive or change;
- once every file is filed, the required full reads are signed off as the automation account when **Coverage sign-off** is
  **Auto**; on **Manual** a person signs them off on the coverage tree.
- each file shows once in the bid cycle: a copy filed out of **11 - Triage** into its folder is no longer listed as a
  second file (live on production since 10 December 2026).

The bid cycle's own notes about the resource lines, and the word **Refused**, show in the reader's language, Arabic or
English (live on production since 10 December 2026).

To start the Documents steps on a new opportunity:
1. Open **Virtual Tendering Team → Storage Box**. A new opportunity is still on SharePoint: select **Move to Storage Box**
   and confirm (once per opportunity).
2. Upload the tender files with **Upload** in the files panel under the tree, or with the upload button of the
   **11 - Triage** row. Every file lands in **11 - Triage**; the **Private** row uploads to your own private folder.
3. Leave the rest to the cycle. Check the result in the tree: each file shows the folder the AI proposed and, on Auto, its
   copy in that folder.

The AI decides the folder by **who made the file**: what the customer sent (RFQ, specification, BOQ to price, terms,
criteria) goes to **01 - Customer Documents**; our own files and our suppliers' go to **02 - Internal Technical** or
**03 - Internal Commercial** (TenderOps 2.88.1). If a file lands in the wrong folder, file it again by hand from the tree.
Excel files reach the AI with their text, not only their numbers (AI Gateway 1.14.2).

The other steps are still done where they are done today (the stage tabs, Approvals, the BOQ and WBS tabs, the RFQ module,
the bid pack); the cycle watches them. The cycle is checked every minute. The settings are in **Opportunities → Settings →
TenderOps → Automation**: the two Auto/Manual settings above, and how many bid cycles and jobs one check handles
(0 = no limit).

### Start the bid cycle with Run

*Live on production since 14 December 2026 (TenderOps 2.128.0).*

A Supply opportunity created by hand, not converted from a tender, has no bid cycle at first. To start it:

1. Open the opportunity, then **Virtual Tendering Team**.
2. Select **Run Opportunity**.

The bid cycle starts and the page opens **Run → Bid cycle**. From there the steps run in their order, as for a converted
tender: upload the client's files to **11 - Triage** and the Documents steps begin. **Run Opportunity** stays clickable
even while the document checks are still pending, because the bid cycle waits for its own inputs.

An opportunity that already has a bid cycle, or whose job type includes installation, runs as before.

### Pause and resume a bid cycle

*Live on production since 14 December 2026 (Opportunities 2.86.0, TenderOps 2.129.0).*

Pause a bid cycle when nothing should run on it for a while, for example to stop AI use until you have checked a result.

1. Open the opportunity, then **Virtual Tendering Team → Run → Bid cycle**.
2. Type the reason in the field next to **Pause**. The reason is required.
3. Select **Pause**.

A yellow banner shows who paused the bid cycle, when, and why. While it is paused:

- no step of the system runs, and the steps that would run say **The bid cycle is paused** in **Waiting for**;
- **Run now** is refused;
- no AI stage of the opportunity runs: its waiting AI jobs go back to the queue and make no AI call.

What was already done stays as it is. To go on, select **Resume**. The bid cycle continues from where it stopped on its
next check, within a minute.

Pausing and resuming is open to administrators and to staff who may change the TenderOps settings, the same as **Run now**.
Each pause and resume is written to the Activity Log.

### An open decision holds its stage

*Live on production since 14 December 2026 (Opportunities 2.86.0).*

While a decision or approval on a stage is waiting in **Decisions** (for example *Accept benchmarks* on Past prices), the
bid cycle does not move past that stage. The steps that make or accept that stage, and every step that comes after them,
wait. Their **Waiting for** column says **A decision on this stage is open**, with the stage, and **Run now** is refused on
them.

Steps on other branches go on: the documents, the BOQ and the items keep moving. Answer the decision in **Decisions** and
the held steps continue on the next check.

**The analysis is no longer redone for nothing.** When the list of the client's files on SharePoint is refreshed, the
analysis results used to be marked as out of date even if no file changed, so the analysis ran again (and asked the
benchmark decision again) each time a run ended. Now the analysis is redone only when a client file was really added,
removed or replaced.

### Run the bid cycle to the submission

!!! note "Available after the next release"
    TenderOps 2.102.0 and 2.102.1, Opportunities 2.67.8. After the update, an administrator runs **Upgrade Database**
    for TenderOps.

A Supply bid now goes through the whole bid cycle, from the tender files to the recorded submission, without stopping on
the system's own checks. Tested locally on 4 Dec 2026 on one opportunity, from Submit QA to **Submission recorded**.

- **Citation checks are one setting.** **Opportunities → Settings → TenderOps → AI review → Check citations in stage
  results** covers both checks of a stage result: lines with a number, price, date or requirement that cite no tender
  document, and required tender documents that are neither cited nor marked N/A. It is **Off** by default, so Submit QA
  no longer fails on them and no longer drafts an IT ticket for a content gap.
- **Redo only where it matters.** When a stage finishes, only the stages that use its result show **Redo**, directly or
  through another stage. A new price no longer sends the legal review or the earlier stages back. A stage done again is
  no longer shown as Redo.
- **The bid cycle makes the RFQs.** On an opportunity with a bid cycle, the Pricing stage no longer runs its own RFQ
  steps and raises no **Send RFQ to suppliers** hold point. The RFQs are made as drafts; nothing is sent without a person.
- **Run now on a Redo step.** A step to redo whose Run setting is Off shows **Run now** once its inputs are ready again,
  and its **Waiting for** column says the Run setting is Off.
- **Your own files do not send the analysis back.** The files in a bid pack (the technical proposal, the priced BOQ,
  the company documents) and the submission receipt are not read as a change to the tender, so uploading the offer and
  recording the submission leave the analysis as it is. An offer file still in **11 - Triage** and not yet added to the
  bid pack counts until you add it, so add your offer files to the pack soon after uploading them.
- **The pricing steps run on their own, for every opportunity** (live on production since 10 December 2026). A step
  that fails is tried again every 5 minutes, up to 6 times; both numbers are in **Opportunities → Settings → TenderOps
  → Automation**. The step's **What happened** column shows when it will try next, or that it has stopped trying.
- **Past prices are made again on their own** when they go out of date (live on production since 10 December 2026),
  and with them the price, the offer and the quality check. Each new **Past prices** run asks the commercial manager's
  decision again.

### Keep track of the tender documents

Open the opportunity's **Virtual Tendering Team** tab, then **Documents**. It lists every document of
the tender with who issued it, its revision, its dates, how binding it is and whether it is ready. A
second tab, **Issues**, lists the problems found in the documents.

**When the client re-issues a document**

The system keeps every version. A re-issued file becomes a new version (v2, v3, …), and the old one
stays in the document's history. Only the work the AI team built from the old version is marked as
out of date, with the reason, for example "Source changed: BOQ.xlsx v1 → v2". Run those stages again.
Work that never used that document is not touched. A file that disappears from the tender folder is
marked **Withdrawn**.

**Register a document and mark it ready** (needs *Edit opportunity documents*)

1. On **Documents**, select **Details** on the document's row.
2. Check the fields. The system suggests how binding the document is and the date it was received:
   - **Issuer**: who issued it, for example the client or its consultant.
   - **Client revision**: the revision written on the document, for example B.
   - **Authority**: **Contractual** (binding: conditions, specifications, BOQ, addenda),
     **Informative** (drawings for information, reports) or **Reference** (standards, past bids).
   - **Received on** and, if the document says so, **Effective from**.
3. Select **Confirm fields**. The document becomes **Registered**.
4. When the document can be relied on, select **Mark ready**. It becomes **Ready**.

A re-issued document goes back to **Received** so that it is checked again. The run never waits for
documents to be ready; the **Documents** tab shows how many are not ready yet.

**Report a problem in a document** (anyone who can view the opportunity)

1. Open the document's **Details**.
2. Under **Raise issue**, choose the type (missing pages, conflict with another document, ambiguous,
   illegible, other) and write what is wrong and where.
3. Select **Raise issue**. The issue is attached to the version you are looking at.

Someone with *Edit opportunity documents* resolves it from the **Issues** tab with **Resolve** and
writes how it was resolved.

### See what the client requires

Open the opportunity and its **Client requirements** tab. The system reads everything the client sent
for the opportunity, on its own, a few minutes after the files arrive: the tender files, the messages
on the tender portal and the details of the tender itself. You don't start anything, and it doesn't
wait for the AI team's run or for RAG.

At the top you see how many files came in and where they stand (**received**, **typed, waiting to be
read**, **placed**, **need a person**, **failed**) and what the reading cost. Below, one grid lists every
requirement found, by category: key dates, what to submit, qualifications, evaluation, bonds and
guarantees, commercial terms, technical requirements, legal terms, deliverables, contacts and open
points. Each row shows the value, whether it is mandatory, the file it came from (open it with the link),
the page and the client's own words.

- Choose a category in the list above the grid to see only that one.
- When the client sends a newer file, its values replace the older ones; the grid always shows the
  current values.
- A file marked **need a person** could not be read (for example a scanned file with no text, or a file
  too large); read it yourself.

**How long the client's files stay with the AI provider** (needs *TenderOps edit*)

To read a file, the system may send it to the AI provider once and keep it there while the opportunity
is studied. The default is set in **Opportunities → Settings → TenderOps → AI review** (30 days). To
change it for one opportunity, type a number of days (1 to 365) in **Days client files stay with the
AI provider** on the **Client requirements** tab and select **Submit**; leave it empty to use the
default. Each provider allows a maximum (OpenAI 30 days, Anthropic 90; Gemini keeps files 48 hours),
and the files are deleted from the provider when the time ends. **What each provider allows** opens
the list with the official source of every limit.

### Ask the client a question (RFI)

Open the opportunity, then **Virtual Tendering Team → RFIs**, and click **New RFI**. Each RFI opens on its own page in
a new browser tab (TenderOps 2.84.0); selecting an RFI number in the list opens that RFI the same way.

The RFI page has three tabs:

| Tab | What it holds |
|---|---|
| **RFI** | The subject, the question, the documents it is about, and the client's answer once recorded. |
| **Email to the client** | The email you send for this RFI, and its PDF once sent (below). |
| **History** | Every step of this RFI, newest first: when, the step, the step before it, who did it and the reason. |

The buttons for the next step (**Submit for approval**, **Record as sent**, **Record the answer**, **Close**,
**Withdraw**) are at the top of the page, on every tab. **Back to the opportunity** returns to the opportunity's
Virtual Tendering Team tab, on RFIs. The RFIs list there refreshes when you come back to it.

1. Write the subject and the question, and pick the documents it is about. **Save draft**.
2. **Submit for approval**. The RFI goes to the **Approvals** module, where the policy for **TenderOps RFI to the
   client** (Approvals › Policies) names the approvers; they decide there. When approved, the RFI shows **Approved,
   not sent**; when rejected, it comes back as a draft for you to change.
3. After approval, send the question yourself by mail or on the portal. Then click **Record as sent** and say how
   (mail, portal or other), when, and the reference (the mail subject or the portal number). The system does not
   send anything by itself yet.
4. When the client answers, click **Record the answer**, paste the answer and say how it came. The answer becomes a
   clarification document on the opportunity, so the analysis stages read it, and the outputs that relied on the
   documents you asked about are marked to check again.
5. **Close the RFI** when nothing more is needed. **Withdraw** (with the reason) drops an RFI before the answer.

Every step is kept, in the **History** tab of the RFI's page. (The separate RFI history tab of the opportunity was
removed in TenderOps 2.84.0: each RFI's history is on its own page.)

The answer is due on the tender's clarification deadline when it is known, otherwise a number of working days after
sending (Settings → Approvals and gates: 3 days by default, with Friday and Saturday off). The RFIs tab counts the RFIs
waiting for approval or past their date, and an RFI past its date also shows on **Where bids wait**, under the person
who recorded the sending.

#### The email to the client, and its PDF

Each RFI has its own email, in the **Email to the client** tab of the RFI's page.

1. The email starts from the company template (subject and text in English and Arabic, set in **Opportunities →
   Settings → TenderOps → Approvals and gates**). Choose the **Language**, then fill **To** and **Cc**.
2. **Draft with AI** rewrites the text from the question and the tender. Read it and change what you need: nothing is
   sent by AI.
3. **Save email**. Each save is a new version, and you can still edit it until the RFI is recorded as sent.
4. **Copy email**, paste it into your mail and send it. Then **Record as sent**: the last saved version is kept as the
   one sent and can no longer change.
5. At that moment the system saves the sent email as a PDF named `RFI-00n - subject.pdf` straight in the
   opportunity's **06 - Communications** folder. **PDF** opens it, and the text next to it says where it is kept.

![The sent RFI email: PDF, and where it is kept](./tender-to-bid/img/rfi-pdf-01.png)

- The PDF is in the email's language; an Arabic email reads right to left.
- On an opportunity whose files are on SharePoint, the PDF is not written there; **PDF** still opens it from the RFI.
- If saving the PDF fails, the send is still recorded; the system tries again every hour.

### When the tender's BOQ changes (addendum)

When the client changes the tender's BOQ (an addendum or a revised BOQ), the opportunity's BOQ follows by itself within
the hour: changed lines take the new quantity, unit or description (your rates stay), removed lines are hidden, not
deleted, and new lines are added. It becomes a new BOQ revision **to review**. You can also click **Apply now** on the
BOQ tab when it shows that the tender's BOQ changed.

On the opportunity's **BOQ** tab:

- **Revisions** lists every BOQ revision: the copy from the tender, each applied change, and each roll-back, with who and
  when. Click a revision to see its changes. **Roll back** (with the reason) puts the BOQ back as it was before that
  change, as a new revision; nothing is deleted.
- **Changes** shows one revision against the one before it, line by line: added, removed or changed, before and after,
  e.g. "Qty 120 → 150".
- **Stale lines** lists what the change touched: the BOQ line, and the RFQ lines and priced lines built on it in
  TenderOps, each with the reason. **Mark checked** when you have looked at it.

The review runs in the **Approvals** module: set a policy for "Opportunity BOQ change from the tender" in Approvals ›
Policies. When the approver approves, the revision is reviewed; when they reject it, it is rolled back. The opportunity's
owner gets a notification, and the commercial manager too when priced lines are affected.

### Match each BOQ line to company items

!!! note "Available after the next release"
    Opportunities 2.57.0 and Prizm Projects 1.180.0.

1. Open the opportunity's **BOQ** tab, **Items**. Each line shows its client item, its **Company item / kit** and a
   **Breakdown** column.
2. Click **Break down** on a line. The Materials composition review opens in a new tab: the AI explains the client item
   and proposes a single company item or a kit, with quantities and units. Check it, link existing company items where
   they fit, and approve. Nothing is added before approval.
3. Back on the BOQ tab, the line shows **Matched** and its company item or kit. A client item matched before is reused
   at once, with no new AI reading.
4. **Opportunities → BOQ History** lists every match of every opportunity, with earlier matches kept.

**A lump-sum line that is a whole system** (for example a water treatment plant) is not a kit. Click **System
breakdown** on the line instead:

1. The breakdown page opens. The AI lists the system's parts with their quantities per unit of the line and for the
   whole line. Each part shows a catalogue **suggestion**, but nothing is chosen for you.
2. Click **Change** on each part, pick an approved company item (search by name) or enter a kit number, and check the
   quantity. **Remove** drops a part that does not belong.
3. When every part has a company item or kit, click **Approve**. The line shows **Breakdown (N items)** and BOQ History
   keeps the match. The same client item on another line or opportunity reuses the approved breakdown at once, with no
   new AI reading; open it with **Open breakdown** to check it.

**Quote age.** On **WBS-CBS → Resources**, a price from a supplier quotation counts for **3 months** from the
quotation date. The **Quote age** column next to Rate shows its age in days: **green** under a month and a half,
**yellow** up to 3 months, **red** after. A red price no longer counts; the line needs a new quotation before the cost
snapshot.

**Job type.** Supply, Install, and Supply and Install bids all follow the same steps. The job type you set on the
opportunity shows on **WBS-CBS → Resources**, under the totals. A line that does not fit it gets a warning sign in the
Type column: labour on a supply job, or supplied material on an install job. Hover the sign for the reason; the line is
kept and priced as usual. The AI that proposes the WBS is also told the job type, so it does not propose installation
work for a supply job.

### From the BOQ to the bid price

The cost and the price of the bid are built on the opportunity's **WBS-CBS** tab, in this order.

1. **WBS & CBS from the tender.** On the TenderOps **Stages** tab, the **WBS & CBS** step (after Technical) asks the AI
   to propose the work breakdown, the cost code (CBS) of each work package and the link of each BOQ line to its work
   packages, from the tender analysis. The setting **AI WBS approval** (**Opportunities → Settings → TenderOps → AI
   review**, TenderOps 2.87.0) decides who applies it:
   - **Auto** (the default): the system applies an automatic proposal on its own when none of its checks failed. A
     proposal with a failed check, or one asked for by a person, waits for you.
   - **Manual**: you review every proposal, change what is wrong and apply it.

   The AI is told that a work package is the work a BOQ line pays for, so tender requirements no longer come back as
   work packages of their own (live on production since 10 December 2026). A WBS proposal that stays **Running** for
   more than 30 minutes is closed as failed, and the bid cycle asks the AI again.
2. **Resources.** On **Resources**, each work package gets its lines: labour, material, plant or subcontract, each with
   a quantity and a rate. Material comes only from approved catalogue items. The rate can come from the latest valid
   winning quotation of that item. For material lines with no valid price:
   - on **RFQ packages**, **Make packages** groups them by supplier trade (the UNSPSC family of the item), for example
     cables in one package and pumps in another; an item with no trade goes to **Unclassified**;
   - before issuing, open a package's **Lines** to move a line to another package, remove it, or rename the package;
   - **Issue RFQ** makes one new RFQ per package in the RFQ module, where you match suppliers, approve and send it as
     usual; an issued package does not change;
   - when a winner is picked, the lines take its price on their own, and the package reads **Priced**.
3. **Overheads.** Every bid also carries costs outside its work packages. On **Overheads** they sit in the **00**
   branch of the WBS, which the system adds:
   - **00.1** project indirects;
   - **00.2** supply logistics, only when the job includes supply;
   - **00.3** bid costs;
   - **00.4** overhead, finance and risk.

   **Refresh bid costs** adds the tender fee, the AI cost of the opportunity and the bid team time from its timesheets
   (at each person's job position day cost). It also adds G&A, finance and contingency as a % of the direct cost.
   - The company default % is under **Opportunities → Settings → TenderOps → Pricing**.
   - To use a different % on one opportunity, choose **Edit** and write why.

   The snapshot spreads these costs over the BOQ lines. Refresh before you take the snapshot when the tab says the
   figures changed.
4. **Cost accounts.** **Cost accounts** shows the cost by work package and CBS code, and the checks that must pass. When
   they pass, **Take snapshot** freezes the cost of every BOQ line. If an input changes later, the snapshot shows
   **Out of date**, and TenderOps shows it on **Where bids wait**.
5. **Pricing.** On **Pricing**, **Draft price revision** prices every BOQ line from the snapshot:
    - the margin is the opportunity's target margin, 12% by default; change it for all lines or for one line;
    - the price is in the BOQ currency, at the exchange rate of the day from the rate log, or a rate you enter with a
      note;
    - **By GL account** shows the cost by QuickBooks account. Each CBS code needs one (set on the CBS codes page).
6. **Submit.** If no line is under the floor (8%) or at a loss, the price is approved at once. Otherwise the request goes
   to **Approvals** with the gap as its amount, and the policy for "Opportunity price revision" decides who approves.
7. The approved price goes to TenderOps, and the proposal is made from it. A new approved price replaces the old one.

### Resources of each work package from company items

After an AI WBS is applied to the opportunity, the system fills each work package's **Resources** on its own, once
an hour. You do not have to add the lines by hand.

1. **Needs.** The AI reads the tender analysis, the work packages and their BOQ lines. It lists what each work package
   needs under its CBS codes: **materials**, **manpower**, **equipment** and **services**, each with a unit and a
   quantity rule (per unit of the work package, a fixed quantity, or a crew for a number of days). A work package and
   CBS code that already have a line get nothing new, and a line a person added is never changed.
2. **Items.** Each need is searched in the Materials catalogue.
   - When an approved company item matches well enough (a search score of at least **0.75**), that item is used.
   - Otherwise a new **company item** is added in Materials. It goes through Materials' normal formatting and
     classification. If Materials finds the same item already exists, that item is used instead.
3. **Approval.** When the classification of an item the system added has a suggested commodity, the system approves it
   automatically as the **Prizm Automation** account, through Materials' own Classification Review. That account needs
   the **AI Classification Review** permission. An item with no suggestion waits for a person on **Classification
   Review**.
4. **Lines.** Once its item is approved, the need becomes a line on **Resources** (source: catalogue). The line is then
   priced like any catalogue line: from the item's latest valid winning quotation, or through an **RFQ package**.

The bid cycle uses a company item only once it is approved in Resource Manager: formatted, its classification
confirmed, kept as a company item, with an expense category that gives it a resource type (a supply item needs a
Material category, for example **MATERIAL - MAIN**; a company-equipment category does not give one) (live on
production since 10 December 2026). A BOQ line waiting on an item that was not yet approved is written as a line once
the item is approved in Resource Manager — approving it there makes the step run again on its own. For example, an
opportunity for the supply of a diesel generator: once its item was cleaned, classified and approved in Resource
Manager, the cycle wrote the resource line and created the RFQ as a draft, not sent.

When a newer WBS is applied, **Propose the resource lines** shows **Redo** and runs again for the new work packages
(live on production since 10 December 2026).

**Settings** (Opportunities → Settings → TenderOps → AI):

| Setting | What it does |
|---|---|
| Propose resource lines from company items | Turns the hourly proposal on or off. |
| Lowest match score to reuse an item | 0.3 to 1 (default 0.75). Below it, a new company item is added. |
| Approve new resource items automatically | When off, a person approves every new item on Classification Review. |

### See the priced items, with their supplier and quotation

The TenderOps page's **Priced items** tab lists every priced item of the bid with the supplier and the quotation its
price came from (TenderOps 2.79.0). It is read only. A line of an RFQ package is priced from **its own package's RFQ**:
the winner picked there, never a winner from another RFQ.

Tested locally on 26 Nov 2026, on OPP-262866: PKG-01 Cables and glands went out as one RFQ, two suppliers quoted (Ducab
and Power Plus Cables), and the comparison picked the lowest of each item.

1. If the buyer picks a supplier that is not the lowest, the RFQ asks why. The reason is kept with the pick.

    ![The buyer picks Ducab, not the lowest, and writes why](./tender-to-bid/img/priced-01-repick-reason.jpg)

2. The package lines take the winner's price on their own when it is picked. On the opportunity's **WBS-CBS → RFQ
   packages** tab, **Price from winners now** does it at once. Only a line whose winner changed is priced again, and only
   once. A price typed by hand is never replaced.

    ![Price from winners now: only the re-picked line](./tender-to-bid/img/priced-02-price-now.jpg)

3. Open **TenderOps → Priced items**. The tiles count the priced lines, the total in the base currency, the lines whose
   supplier was not the lowest, and the package lines still waiting. The grid is grouped by package, each with its
   total. A line waiting for a price says why: no winner yet, or the package is not issued.

    ![Priced items grouped by package](./tender-to-bid/img/priced-03-by-package.jpg)

4. Scroll right for the quotation, the RFQ, whether the supplier was the lowest, and the buyer's reason. The supplier,
   quotation, RFQ, item and package open their own screens.

    ![Quotation, RFQ, lowest and reason](./tender-to-bid/img/priced-04-lowest-reason.jpg)

5. **Group by** shows the same lines by supplier, work package or price source, each group with its total.

    ![Priced items grouped by supplier](./tender-to-bid/img/priced-05-by-supplier.jpg)

### The Price List: each BOQ item from its company items

The opportunity's **WBS-CBS → Price List** tab shows how each BOQ item's price is made (prizm_project 1.200.0, not yet
released). It is read only. Tested locally on 1 Dec 2026 on OPP-262866.

1. Under each BOQ item are its **company items**: the resource lines of the work packages linked to it, at the link
   share, and one **Indirect cost** row. A company item opens its Materials page. A direct line with no company item
   shows **No company item**.

    ![BOQ item 1.1 with its company items](./tender-to-bid/img/price-list-01-items.jpg)

2. Every row has **Unit price**, **Unit markup**, **Unit total**, **Cost**, **Markup** and **Total**. The markup comes
   from the BOQ item's margin in the approved price revision: the opportunity's target margin, or the company default in
   TenderOps settings. A 12% margin on price is a markup of 12 ÷ 88 on cost: 85.00 + 11.59 = 96.59. The rows of a BOQ
   item add up to its sell price. **Total (bid currency)** uses the revision's exchange rate.

    ![Markup, Total and the bid-currency total](./tender-to-bid/img/price-list-02-totals.jpg)

3. A yellow line warns when the resource lines changed after the cost snapshot: take a new snapshot and price again.
   The **Status** column names what a BOQ item still needs: a price, a company item, or an approved price.

**Labour is a company item.** On **Resources**, a labour line is picked from the approved company items of a manpower
category (for example Labor - PRIZM, Outsource manpower), as in the budget and the resource request. Job positions
stay for the bid team's time.

**Every direct line needs a company item** (prizm_project 1.201.0, TenderOps 2.93.0, not yet released). A labour,
material, plant or subcontract line cannot be saved without an approved company item. If it is not in the list, use
**Add it in Resource Manager** under the item field: Resource Manager's **Add New Item** cleans the item, checks it is
one single item, sets its unit and specifications and suggests its UNSPSC commodity. Pick it once its classification
is approved. Items the AI asks for go through the same checks; when Resource Manager needs a person (a similar item
exists, no commodity was found), the **Resources** tab says so under the totals. Older lines without an item still
block the cost snapshot (check **C8**) until an item is picked.

### Step by step: price a bid, from BOQ mapping to the Price List

This example was tested on ms_dev on 1 Dec 2026, on opportunity OPP-262866 (TANA filter spares, 7 BOQ items TBI-1 to
TBI-7). The rate of its material line was entered by hand as a test price, not taken from a supplier quotation. The red
numbers on each picture match the list under it.

**1. Map the BOQ items to the work package.** On **WBS-CBS → WBS**, open **BOQ Mapping** for the work package (here
**1.1 TANA spare filters**).

![BOQ Mapping: Available BOQ Items and the Map button](./tender-to-bid/img/pricing-loop-01-available.jpg)

1. **Available BOQ Items** lists the BOQ items you can link.
2. Each row is one BOQ item, with its quantity.
3. Click **Map** to link the item to this work package.

![BOQ Mapping: the Mapped to This WBS Element tab](./tender-to-bid/img/pricing-loop-02-mapped.jpg)

1. Open **Mapped to This WBS Element** to check what is linked.
2. TBI-6 and TBI-7 are now in the list with the others.
3. The count shows **1 to 7 of 7**: all seven BOQ items are mapped. The red bin removes a link.

Click **Close**.

**2. Check the cost and take a snapshot.** Open **Cost accounts**.

![Cost accounts: Checks and Take snapshot](./tender-to-bid/img/pricing-loop-03-checks.jpg)

1. The **Cost accounts** tab.
2. The summary line: the total cost, the work packages costed, **BOQ lines linked 7 of 7** and **failed checks: 0**.
3. Choose **Checks** in this list to see every check.
4. **Every check passes.** If a check fails, its row says what to fix, for example a resource line with no company
   item (check C8): pick the item on **Resources**, then come back.
5. Click **Take snapshot**.

![The new cost snapshot](./tender-to-bid/img/pricing-loop-04-snapshot.jpg)

1. **Cost snapshot 2** opens, marked **Current**.
2. Its total: **10,195.76**, 2 of 5 work packages costed, 7 of 7 BOQ lines linked.
3. The cost by work package and CBS code: 00.3 Bid costs (B10) 195.76 and 1.1 TANA spare filters (M) 10,000.00.

**3. Draft the price and submit it.** Go back to the opportunity and open **Pricing**. Click **Draft price revision**.

![The draft price revision](./tender-to-bid/img/pricing-loop-05-draft.jpg)

1. **Price revision 2**, in **Draft**.
2. **Cost 10,195.76 AED · Sell 11,837.05 SAR · Margin 12% · Floor 8%.** The sell price is in the BOQ currency (SAR) at
   the rate shown on the next line (1 SAR = 0.9788 AED, from the rate log).
3. **Every line is at or above the floor.**
4. To change the margin of every line, type it in **Margin %** and click **Apply to all lines**. You can also change
   one line in the grid.
5. Click **Submit**.

![The price revision after Submit](./tender-to-bid/img/pricing-loop-06-approved.jpg)

1. No line was under the floor, so the price is **Approved** at once, with no approval step.
2. **Sent to TenderOps for the proposal**, with the date and time.

If a line is under the floor or at a loss, Submit sends the revision to **Approvals** instead. See "Step by step:
approve a price revision" below.

**4. Read the Price List.** Open **Price List**.

![Price List: BOQ items, company items and GL account](./tender-to-bid/img/pricing-loop-07-price-list.jpg)

1. The **Price List** tab.
2. The figures come from **Cost snapshot 2** and **Approved price revision 2**, in SAR.
3. A BOQ item (TBI-1), with its quantity and unit.
4. Under it, its company item: the resource line of work package 1.1, at the map share. Click it to open the item.
5. Its **Indirect cost** row: its share of the bid costs (B10).
6. **GL account**: the QuickBooks account of the row's CBS code. The name shows in red when the CBS code has no GL
   account; set one on the CBS codes page.

Scroll right.

![Price List: Markup, Total and the totals row](./tender-to-bid/img/pricing-loop-08-markup-total.jpg)

1. **Markup**: the margin of the approved revision, turned into an amount on cost.
2. **Total**: cost plus markup, in the base currency.
3. **Total (bid currency)**: the total at the revision's exchange rate.
4. The top row adds up every BOQ item: cost 10,195.76, markup 1,390.34, total 11,586.10, total in the bid currency
   11,837.05.
5. **Price source** (here **Entered by hand**) and **Status** (**Priced**).

![Bid totals under the Price List](./tender-to-bid/img/pricing-loop-09-bid-totals.jpg)

1. **Bid totals** under the grid. **Total (bid currency) 11,837.05 SAR** is the same as the sell price of price
   revision 2. When the two are not equal, the **Status** column says why.

**5. A direct line needs a company item.** On **Resources**, click the pencil of a line (or **Add resource line**).

![The resource form: company item and the Resource Manager link](./tender-to-bid/img/pricing-loop-10-resource-form.jpg)

1. **Type**: labour, material, plant and subcontract are direct lines.
2. **Company item**: a direct line is saved only with an approved company item (formatted and classified; for labour,
   an item of a manpower category). Search the catalogue, then pick it in the list.
3. **Not in the list? Add it in Resource Manager** opens Resource Manager's **Add New Item** in a new tab. Pick the item
   here once its classification is approved.
4. **Price from**: where the rate comes from. Here it was entered by hand.

### Approve and submit the bid (bid pack)

On the TenderOps **Bid pack** tab, the offer is put together, approved and submitted.

1. **Draft bid pack.** Add the documents of the offer, each in its part (technical, commercial or legal) with a role
   chosen from the list of that part's roles, for example Method statement, Priced BOQ or Tender form. A new draft starts
   with the documents of the pack before.
2. **Open RFIs.** For each RFI the client has not answered, state the assumption the offer makes and the part it
   belongs to. The release approver confirms it.
3. **Checks.** The pack needs a BOQ revision, a current cost snapshot, an approved price on that snapshot, the priced
   lines, and at least one document in each part.
4. **Freeze and send for approval.** The pack is fixed by hash and each part goes to **Approvals**. If a part did not
   change since the pack before, it keeps its approval, so only the changed parts are approved again. When every part
   is approved, the release goes to Approvals.
5. **Record submission.** On a released pack, record how it was submitted (Etimad, email, another portal or by hand),
   the reference and the time, and attach the receipt: the portal receipt, the stamped delivery note or the sent email.
   The receipt is kept with its hash and filed in the Dispatch layer. A pack is submitted once; a resubmission needs a
   new pack.

### The bid cycle makes the offer files

!!! note "Available after the next release"
    TenderOps 2.103.0. After the update, an administrator runs **Upgrade Database** for TenderOps.

When the bid cycle drafts a bid pack, it now makes the offer files itself and adds each one to its part:

| Part | File the cycle makes | Role |
|---|---|---|
| Technical | The **technical proposal**: a PDF of the Proposal stage result | Technical proposal |
| Commercial | The **priced BOQ**: an Excel file of the approved price revision, with each item, quantity, unit rate, amount and the total | Priced BOQ |
| Legal | A copy of each **company bid document** that is switched on and still valid (see below) | The document's own role |

- The files land in **11 - Triage** like any upload, and Document Control files them as usual. Their names end with
  "- bc" and the source they were made from, for example *Technical proposal - OPP-262931 - bc a73400.pdf*.
- While the pack is still a draft, the cycle keeps them current: a new proposal, a new approved price or a changed
  company document makes a new file, and the old one leaves the pack.
- Files you add yourself stay in the pack; the cycle never takes them out. Once the pack is frozen, nothing changes.
- When a file cannot be made, the cycle does not invent one. The **What happened** column of *Build the bid pack* says
  what it waits for, for example *legal: no valid company document in TenderOps settings*.

When every part has its file, the cycle freezes the pack and sends its parts for approval, as before.

### Keep the company's bid documents (administrators)

!!! note "Available after the next release"
    TenderOps 2.103.0.

The legal part of every bid needs the same company files, such as the commercial registration and the company
certificates. Keep them once in **Opportunities → Settings → TenderOps → Company bid documents**, and the bid cycle adds
them to each new bid pack.

1. Click **Add a company document**.
2. Choose the **Role** from the roles of the legal part (for example Commercial registration), enter a **Title**, and the
   **Valid until** date if the document expires.
3. Attach the **File** (PDF, image, Word or Excel, up to 25 MB) and click **Save**.

The list shows each file with its role, title, valid-until date and status (On, Off or Expired). Click the file name to
download it. **Switch off** stops the cycle from using a file; a file is never deleted. After its valid-until date, a
file shows **Expired** and the cycle no longer uses it, so add the renewed document before then.

Only an administrator or a TenderOps settings manager sees this tab. Every change is written to the activity log.

### Manage the roles of bid documents (administrators)

The **Role** list of the Add document window comes from **Opportunities → Settings → TenderOps → Bid document roles**.
It starts with 16 roles: 7 technical, 4 commercial and 5 legal.

- **Add role:** enter a code (capital letters, digits and _, for example ZAKAT_CERT), the part, the English and Arabic
  names and the order. The code cannot change later, because bid packs keep it.
- **Edit:** change the names, the part or the order.
- **Switch off:** the role is no longer offered for new documents. A pack that already used it still shows it.
  **Switch on** offers it again. A role is never deleted.

Only an administrator or a TenderOps settings manager sees this tab. Every change is written to the activity log.

### Decide an approval (approver or administrator)

RFIs, BOQ changes, price revisions and bid packs are decided on one page in the **Approvals** module.

1. Open **Approvals → My Approvals**. Each row is a step waiting for you, or for someone you cover while they are
   away.
2. Click the **Step**. The **Decision** tab shows the document, who raised it, the step and its approver, with
   **Approve** and **Reject** (a rejection needs a reason).
3. The **Chain** tab lists every step: its approver, its decision, who decided and when.

An **administrator** can decide any waiting step with the same buttons:

- In **My Approvals**, choose **Everyone (as administrator)** in the seat filter. The **Seat** column names the
  approver of each step.
- Open the step. A warning says you are deciding on the approver's behalf.
- The approval stays in the approver's name. The Chain tab shows, for example, "Approved by Mustafa Zaroug on behalf
  of Osama hassan", and the decision is written to the Activity Log.

**Reassign** only moves a step to another person; it does not decide it.

### Step by step: approve a price revision

This example was tested on ms_dev on 26 Nov 2026, on opportunity OPP-262866: a tender with 5 BOQ lines and a cost
snapshot of 10,195.76 AED. The red numbers on each picture match the steps.

1. On **WBS-CBS → Pricing**, open the draft price revision. Set the **Margin %** for all lines (1). Here it is 5%, under
   the 8% floor, so every line shows **Under the floor** (2), and the **gap to approve** is 350 AED (3).

   ![Draft price revision under the floor](./tender-to-bid/img/approvals-pr-01-draft.jpg)

2. Open **Checks** (1). A revision cannot be submitted while a check fails. Here two CBS codes, B10 and M, have no GL
   account (2).

   ![Checks: CBS codes with no GL account](./tender-to-bid/img/approvals-pr-02-checks.jpg)

3. On the **CBS codes** page, set the GL account on the **parent** code. Lower codes use their parent's account unless
   they have their own. Choose the account (1), write the reason (2) and save (3). Here B (bid costs) takes
   **Commissions and fees**.

   ![Set the GL account of a CBS code](./tender-to-bid/img/approvals-pr-03-gl-account.jpg)

   M (material) takes **Cost of materials - COS** (1).

   ![GL account saved](./tender-to-bid/img/approvals-pr-04-gl-saved.jpg)

4. Back on the revision, **Checks (0)** (1) means every check passes. Click **Submit** (2).

   ![Every check passes](./tender-to-bid/img/approvals-pr-05-checks-pass.jpg)

5. The revision is **In approval** (1), because lines are under the floor. **Approvals** (2) opens its request.

   ![Price revision in approval](./tender-to-bid/img/approvals-pr-06-in-approval.jpg)

6. The approver finds the step in **Approvals → My Approvals**. An administrator chooses **Everyone (as administrator)**
   (1) to see every waiting step. The **Seat** column names the approver (2).

   ![The price revision step in My Approvals](./tender-to-bid/img/approvals-pr-07-my-approvals.jpg)

7. Open the step. An administrator sees a warning that the decision is made on the approver's behalf (1). Click
   **Approve** (2), or **Reject** with a reason.

   ![Decide the price revision](./tender-to-bid/img/approvals-pr-08-decide.jpg)

8. The step is **Approved** (1). The **Chain** tab shows who decided and when (2).

   ![Price revision approved](./tender-to-bid/img/approvals-pr-09-approved.jpg)

9. Back on Pricing, the revision is **Approved** (1) and **Sent to TenderOps for the proposal** (2). The proposal and
   the bid pack use this price.

   ![Approved price sent to TenderOps](./tender-to-bid/img/approvals-pr-10-sent.jpg)

### Step by step: approve and submit a bid pack

Tested on ms_dev on 26 Nov 2026, on the same opportunity, after its price revision was approved.

1. On the opportunity, open **Virtual Tendering Team → Bid pack** (1) and click **Draft bid pack** (2).

   ![Draft a bid pack](./tender-to-bid/img/approvals-bp-01-draft.jpg)

2. Click **Add document**. Choose the document (1), its part and its role (2), then **Add document** (3). The **Role**
   list shows only the roles of the chosen part that are switched on. Add at least one document to each part:
   technical, commercial and legal. Checks lists each part that has no document yet.

   ![Add a document to a part](./tender-to-bid/img/approvals-bp-02-add-document.jpg)

3. When **Checks (0)** (1) shows and each part has its document (2), click **Freeze and send for approval** (3).

   ![Every part has a document](./tender-to-bid/img/approvals-bp-03-documents.jpg)

4. The pack is **In approval** (1). On **Parts and approvals**, each part waits in Approvals (2). **Open in Approvals**
   (3) opens the decision page of that part.

   ![Each part in Approvals](./tender-to-bid/img/approvals-bp-04-parts.jpg)

5. In **My Approvals** the three part approvals are listed (2). An administrator uses **Everyone (as administrator)**
   (1).

   ![The three part approvals](./tender-to-bid/img/approvals-bp-05-my-approvals.jpg)

6. Open each part and click **Approve** (2). The warning (1) shows when an administrator decides for the approver.

   ![Approve a part](./tender-to-bid/img/approvals-bp-06-decide-part.jpg)

7. When every part is **Approved** (1), with the time of each decision (2), the **release** opens in Approvals on its
   own.

   ![Every part approved](./tender-to-bid/img/approvals-bp-07-parts-approved.jpg)

8. The release (1) is raised by the person who froze the pack. Approve it the same way.

   ![The release in My Approvals](./tender-to-bid/img/approvals-bp-08-release.jpg)

9. The pack is **Released** (1). Click **Record submission** (2).

   ![Released bid pack](./tender-to-bid/img/approvals-bp-09-released.jpg)

10. Choose the channel and enter the reference and the time (1), attach the receipt (2) and click **Record submission**
    (3). A pack is submitted once.

    ![Record the submission](./tender-to-bid/img/approvals-bp-10-submission.jpg)

11. The pack is **Submitted** (1). The receipt is kept with its hash and filed in the opportunity's Dispatch layer (2).

    ![Bid pack submitted](./tender-to-bid/img/approvals-bp-11-submitted.jpg)

### Step by step: approve a BOQ change from the tender

Tested on ms_dev on 26 Nov 2026, on OPP-262866, after the client's addendum added two lines to the tender's BOQ.

1. Within the hour, the opportunity's **BOQ** tab says **the tender's BOQ changed** (1). Click **Apply now** (2), or
   wait: it is applied by itself.

   ![The tender's BOQ changed](./tender-to-bid/img/approvals-bc-01-apply.jpg)

2. **Changes** (1) shows the new revision against the one before. Only real changes are listed: here the two added
   lines (2). Lines that did not change, even two with the same description, are not listed.

   ![Only the real changes](./tender-to-bid/img/approvals-bc-02-changes.jpg)

3. The revision goes to **Approvals**. In **My Approvals** (an administrator uses **Everyone (as administrator)** (1)),
   the BOQ change waits for its approver (2).

   ![The BOQ change in My Approvals](./tender-to-bid/img/approvals-bc-03-my-approvals.jpg)

4. Open it. **Approve** (2) keeps the change. **Reject** (3), with a reason, rolls the BOQ back as it was, as a new
   revision; nothing is deleted. The warning (1) shows when an administrator decides for the approver.

   ![Decide the BOQ change](./tender-to-bid/img/approvals-bc-04-decide.jpg)

5. The change is **Approved** (1), with who decided and when (2).

   ![BOQ change approved](./tender-to-bid/img/approvals-bc-05-approved.jpg)

6. On **Revisions**, the new revision is **Reviewed** with its 7 lines (1). An earlier change that was rejected shows
   as **Rolled back**, with the roll-back revision after it (2).

   ![BOQ revisions](./tender-to-bid/img/approvals-bc-06-revisions.jpg)

7. On **WBS-CBS → Cost accounts**, the cost snapshot is **Out of date** because the BOQ changed (1). The checks name
   the new lines that need a work package (2). Link them, then take a new snapshot before pricing again.

   ![Snapshot out of date](./tender-to-bid/img/approvals-bc-07-snapshot.jpg)

### An opportunity with no tender BOQ: the first BOQ from the client's file

When an opportunity has no BOQ (no tender, or a tender without a BOQ), its first BOQ comes from the client's files.
Converting a tender that has no BOQ creates no BOQ revision (Opportunities 2.61.3); the bid cycle shows *no BOQ revision
yet*, and the tender study (stage 2) goes on while the BOQ, pricing and submission stages wait.

The first BOQ is built in a **draft BOQ** from **all** the customer's files (BOQ, RFQ, specification...), one file at a
time, so nothing reaches the catalogue until the files agree (TenderOps 2.91.0, Opportunities 2.63.0). The bid cycle does
it after the Documents steps, and the hourly BOQ pass does it too.

- Each customer file is read by the AI against the draft so far. A **new** item is added. An item already in the draft
  is not added again: the file is added to its **Customer files**.
- An item's whole text and its specifications are kept, not cut at 300 characters (live on production since
  10 December 2026): a long text shows its start as the item's name and the whole text as its description.
- A ZIP among the customer's files is opened and read: each PDF, Word, Excel, HTML or text file inside it is read as
  if it had been uploaded on its own (live on production since 10 December 2026). A scan, a drawing, and a ZIP inside
  a ZIP are still skipped. The ZIP itself stays as one file in the opportunity's files.
- An item with no unit and no client code is marked **To check** (live on production since 10 December 2026); the BOQ
  revision it is in is never accepted automatically, and waits for a person in **Approvals**.
- When two files disagree about an item (another quantity or unit), or a file leaves it unclear, the item keeps its
  first value and is marked **Files disagree** or **Unclear** under **To check**. An **RFI draft** asks the customer,
  one per item, on the **RFIs** tab. Review it and send it yourself; nothing is sent on its own.
- See it on the opportunity's **BOQ** tab → **Draft BOQ**: each item once, its customer files, what to check and the RFI.
  The line above says how many files are read, how many items, how many to check and how many RFI drafts.
- When every customer file is read, the draft becomes the opportunity's BOQ as **Rev 0**, to review in **Approvals**. Its
  note lists the files and the items to check with their RFI numbers. A file that failed or needs a person holds it.
- The currency is the one the files state, otherwise the customer's currency. If neither is known, the draft waits for
  a person.
- **Read BOQ from this file** still applies one file by itself as the first BOQ, for a person who wants that.
- After Rev 0, only BOQ and addendum files change the BOQ, read as changes. An opportunity converted earlier may show an
  empty **Rev 0** (*Rev 0 has no lines yet*); it does not stop the first BOQ.
- If the review is rejected, its lines are hidden and the next BOQ file can start the BOQ again. Later files are read
  as changes, as above.
- Each BOQ line is linked to its item in the catalogue: an item that already exists is used, otherwise a new client
  item is added through the Materials module.
- The BOQ panel opens on **Items**: every line with its catalogue item, its **Evidence** (the client file it came from,
  or the tender BOQ) and the **Revision** that added or last changed it. Click the revision to see its changes.

### Choose how the analysis uses RAG


On the opportunity's **Client requirements** tab, **How the analysis uses RAG** has three choices (needs *TenderOps edit*):

| Choice | What happens |
|---|---|
| **Off** | The client files are read directly. RAG still runs in the background, but the analysis never waits for it. |
| **Companion** | The files are read directly, and RAG results are added as supporting context. |
| **Primary** | A file is read from RAG once its embedding is verified; every other file is read directly. |

**Default** follows the setting **How the analysis of client files uses RAG** in **Opportunities → Settings → TenderOps**.

### Follow each file's RAG steps


Open **Tenders → Tender Indexing** and the **RAG register** tab, or **Open the RAG register** from the
opportunity. Every client file and opportunity information item has one row per RAG step, with its state:
**done**, **waiting**, **skipped** (with the reason), **failed** (with the error) or **not reported** (the
indexing computers do not report that step yet).

- Filter by **Step** and **State** to find what is stuck.
- **Refresh now** recomputes the register of one opportunity; **Retry** sends a failed file to RAG again.

### Improve the AI prompts that read the client's files


The two AI prompts that type a client file and read its requirements are now in **AI Gateway → Prompts**
(module *tenderops*: *requirements_classify* and *requirements_extract*). Version 1 is the same text as
before, so the results do not change. With the **Prompts** permission you can:

1. Open the prompt and create a draft.
2. Change the text and **Test** it on the sample values; the answer, tokens and cost are shown.
3. **Publish** the tested draft. Every later analysis uses it, and the request log shows the version.
4. If the new version is worse, publish the older version again.

### The WBS freezes when the bid is won


When an awarded opportunity is converted to a project, its WBS is frozen and copied to the project
three times: **Level 0 (award)** (frozen, what was won), a working copy, and baseline 0 (approved). Make
changes in the project's working WBS. Saving on a frozen WBS shows *This WBS is frozen*.

### Find your way on the TenderOps page

Open the opportunity and its **Virtual Tendering Team** tab. **Run Opportunity** stays at the top; below it, one row of
tabs, each holding one topic. The tabs wrap onto a second line on a narrow screen, so none is hidden:

| Tab | What it holds |
|---|---|
| **Run** | Two tabs: **Run** (the run status, what still blocks the run, and the 11 stage cards; select a card to open that stage) and **Bid cycle** (every step of the bid and where it stands, TenderOps 2.86.0). |
| **Intake** | The context panel and the indexing and embedding status. |
| **Documents** | The document register. |
| **Scope gate & ITP** | The scope gate and the ITP matrix. |
| **Briefs** | The intake brief and the executive summary. |
| **Stages** | The 11 analysis stages, each in its own tab. |
| **Decisions**, **Coverage**, **Anatomy**, **Artifacts**, **Attachments**, **Compare** | As before. |
| **SharePoint** | The opportunity's Attachments panel itself: the same SharePoint files and actions as the opportunity's Attachments tab (TenderOps 2.62.0). |
| **Storage Box** | Document Control's work list (Triage, Manual Review, AI proposals) and, below it, the same files panel on the Storage Box (TenderOps 2.62.0). |
| **Approvals** | Filing requests waiting for approval and their files. A yellow counter shows how many wait. |
| **Settings** | One tab, a sub-tab per topic: Stage settings, Configurations, Evidence, PRIZM Input, Consulto, Document index and Prompts (TenderOps 2.61.0; before it, VTO settings and Settings were two tabs). |

A reload or a shared link keeps the open tab.

The search box at the top of the Opportunities list no longer finds deleted opportunities (live on production since
10 December 2026).

### Choose the model of each analysis stage

There is one central setting and one copy per opportunity:

1. **For every new opportunity** (needs *TenderOps manage settings*): open **Opportunities → Settings → TenderOps →
   Stage settings**. Each stage shows the model it runs on. Only models of providers TenderOps holds its own AI Gateway
   key for are offered. Select **Submit**; the setting is saved as a new revision.
2. **For one opportunity**: open the opportunity, **Virtual Tendering Team → Settings → Stage settings**. The same
   table, copied from the central setting when the opportunity opened, plus the virtual team member of each stage.
   A change here applies to this opportunity only.

### Edit the AI prompts of TenderOps

All TenderOps prompts are in one place: **Opportunities → Settings → TenderOps → Prompts** (needs the AI Gateway
**Prompts** permission). Each analysis stage has two prompts, *open art* and *structured*, holding its system and user
text; the client requirements prompts are there too.

1. The grid shows each prompt with part of its text. Select the arrow next to the text to read all of it.
2. Select a prompt's title to open its edit screen in the same place. **Back to the prompts** returns to the grid.
3. Change what you need: titles, the system and user text, the variables, the model, the parameters, the output, the
   tools, caching and the files the prompt takes. What the chosen model's provider does not take is shown greyed out.
4. Select **Save draft**, then **Test**. **Publish** makes the draft the version every new run uses. To undo, publish
   the older version again from AI Gateway → Prompts.
5. **New prompt** adds a prompt with its own key, title and text.

For an analysis stage, the model comes from the stage settings; a prompt's own model and parameters apply only where
a stage has none.

### Admit a PRIZM Input file as evidence

Open **Virtual Tendering Team → Settings → PRIZM Input**. The grid lists private fact files sent for this
opportunity, with search and filters. For a file still private, choose its **Fact class** and select **Admit to
evidence**; it is then indexed as evidence. Nothing is copied to SharePoint.

### Keep an opportunity's files on the Storage Box

*On the development system and production since 21 November 2026 (TenderOps 2.62.0; the move to the Storage Box since 2.58.0).*

Open the opportunity, then **Virtual Tendering Team → Storage Box**. The Attachments tab stays the SharePoint page;
nothing changes there. **Virtual Tendering Team → SharePoint** shows that same Attachments panel inside TenderOps.

1. **Move the opportunity.** The **Move to Storage Box** button shows only while the opportunity's files are still on
   SharePoint, and only to staff with *TenderOps edit*. Select it and confirm.

   ![Move to Storage Box](./tender-to-bid/img/storagebox_move.jpg)

   The opportunity gets its folder, and its indexed SharePoint files, from every layer, are put in a copy queue. There
   is no second button: the copy runs on its own in the background, about once a minute. Each file is downloaded,
   checked against SharePoint's fingerprint, written to `11 - Triage` and checked again. A file that reaches SharePoint
   after the move is copied the same way.

   The counters follow the copy: **Waiting to copy** goes down and **Copied** goes up. **Failed** files are retried on
   their own a few times, then **Retry failed** tries them again. Files left out (duplicates, system files) are under
   **Not copied** in the tree; **Copy anyway** copies one. When the queue is empty the label says **Switch complete**,
   and the button no longer shows.
2. The folder is named after the full opportunity code, for example `documentcontrol/opportunities/OPP-262865`. Since
   TenderOps 2.62.0 it has the opportunity's own folders, the same as its SharePoint layers, plus the two Document
   Control folders: `01 - Customer Documents`, `02 - Internal Technical`, `03 - Internal Commercial`, `05 - Dispatch`,
   `10 - Manual Review` and `11 - Triage`. Files filed into the earlier folders (`00 - Client Files`,
   `01 - Award & Contract` … `09 - Financials`) are moved to the new ones by the system.
3. `00 - Overview.md` in the folder shows the opportunity's ERP id, code, Document Control code (`O262865`), title,
   client, status and dates. The ERP writes it and updates it when the opportunity changes; do not edit it.
4. The files show in the same panel as the Attachments tab, one section per folder, plus **Private (only you)**. Each
   section shows only to people with its view permission, as on SharePoint (Internal Technical and Internal
   Commercial need their own permissions). Preview, download, version history, favourites and the right-click menu
   work as on SharePoint.
5. To add files, use **Upload** or a section's upload button: every file arrives in **11 - Triage** (kept as received;
   Document Control files it on), tagged with the section you uploaded from. An upload from **Private** stays private
   (only you and administrators see it). Files from SharePoint and Outlook arrive in Triage on their own.
6. Above the panel, Document Control's list shows `11 - Triage` and `10 - Manual Review` with each file's AI proposal,
   and **Not copied** with the reason and, where allowed, **Copy anyway**.

A new opportunity gets its folders a few minutes after it is created.

**Document Control files the documents** (administrators, or Document Control *issue* / *administer*): drag a file
onto a section, or choose **Move to** / **Copy to** on it in the panel, or **File to…** in the list above. A file in
`11 - Triage` stays there; a copy linked to it goes to the folder. A file in another folder moves. The same file is
never copied twice into one folder. Nothing can be filed into Triage by hand or into another opportunity or project,
and every copy and move is recorded.

### Let the AI sort the Triage files, then approve

*On the development system since 20 November 2026 and on production (TenderOps 2.61.0; folder numbers as of 2.62.0).*

On **Virtual Tendering Team → Storage Box**, the icons above Document Control's list (hover one for what it does)
and the right-click menu on a file in it hold the same actions: download, File to…, classify, change the proposed
folder, send for approval, copy anyway, retry, refresh. An action you may not use is not shown. Uploads are in the files
panel below the list (TenderOps 2.62.0).

![Right-click menu on a Triage file](./tender-to-bid/img/storagebox_ai_menu.jpg)

1. **Classify.** Document Control (administrators, or Document Control *issue* / *administer*) selects a file in
   `11 - Triage` and chooses **Classify the selected Triage file with AI**, or **Classify all Triage files with AI**.
   The AI reads each file on its own and proposes a folder (`01`, `02`, `03`, `05` or `10`) with the document's title, issuer and
   numbers. When it is not sure, it proposes `10 - Manual Review`. The proposal shows in the **Proposed folder** and
   **AI proposal** columns.
2. **Check.** To change a proposal, select the file and choose **Change the folder the AI proposed**.
3. **Send for approval.** Choose **Send the AI proposals for approval**: all proposed files of the opportunity go as
   one request to the Approvals module.
4. **Approve.** The request shows on the **Approvals** tab, with a yellow counter while it waits. The approver (or an
   administrator on their behalf) selects **Approve** or **Reject**.
5. **Result.** Once approved, each file is copied into its folder; the original stays in `11 - Triage`. Once
   rejected, nothing is copied. Every step is in the Activity Log.

The prompt the AI uses is on **Opportunities → Settings → TenderOps → Prompts** (*Document Control: classify a Triage
file*). An administrator sets who approves in **Approvals → Policies**, document type **Document Control filing (AI
proposals)**.

#### Our own files go to the right folder

!!! note "Available after the next release"
    TenderOps 2.103.1 and Opportunities 2.67.10.

- **Files the system makes are not sent to the AI.** The bid cycle's offer files go straight to their folder (the
  technical proposal to `02 - Internal Technical`, the priced BOQ and the company documents to `03 - Internal
  Commercial`) and the bid receipt to `05 - Dispatch`. Their proposal says *Made by the system*; send it for approval as
  any proposal.
- **Upload into a folder to tell the AI where a file belongs.** A file you upload into a folder section (for example
  `02 - Internal Technical`) tells the AI that folder. A file you upload from the general list, `11 - Triage` or
  `10 - Manual Review` tells it nothing, so the AI decides from the file itself. Before, such a file was taken for a
  customer document, and our commercial registration was filed under `01 - Customer Documents`.
- **Our company documents go to `03 - Internal Commercial`:** the commercial registration, Zakat, VAT and GOSI
  certificates, chamber membership, power of attorney, company profile and signed declarations, and any registration or
  certificate that names our company as the holder.

After the update, an administrator publishes the new prompt text once: on **Opportunities → Settings → TenderOps →
Prompts**, open *Document Control: classify a Triage file*, change the two sentences given in the TenderOps 2.103.1
changelog, then **Save draft**, **Test** and **Publish**. An update never changes a prompt that is already published.

### Filter and open from the TenderOps lists

Every TenderOps list (Documents, Issues, PRIZM Input, Activity Log, Tender Indexing, RAG register, Requirements, Where
bids wait) works the same way: the filter under a column header offers *Contains*, *Does not contain*, *Equals*,
*Starts with* and *Ends with*. A file name opens the file (or its details), and a person's name opens their staff
profile. Labels such as an activity's action and status, and the stage in *Where bids wait*, show in your language.

*On the development system and production since 21 November 2026 (TenderOps 2.63.0):* every other TenderOps list
works the same way too, with sorting and pages of 50:

- **Tender Indexing** has a **Documents** tab: click an opportunity's document count to see its documents there.
- A document's **versions**, **Artifacts** (tick two, then **Compare selected**), **Attachments** (private VTO PDFs),
  the **assumptions** on Anatomy › Coverage & Decisions, the **Document index** and the **Benchmark** lines and their
  observations.
- The **Supply lane** on the pricing stage shows the catalog item, technical inquiry, RFQ and quotation by name; each
  opens its own screen.
- The **ITP control matrix** is one list with a **Stage** filter; pick a stage to set all its controls at once.
- The **Scope gate** page has a tab per list (Blockers, Sources, Levy plan, Gaps, Roles, Revisions, Receipts); the
  **Supply gate** page has **Priced lines** and **Decision trail**.
- In **Generate Stage Output**, tick the files to send in the list; **Show older versions** adds earlier versions.

### Read the client's files one at a time

In **Stage settings**, each stage has **How files are read**:

- **All files in one call** (as before).
- **One file per AI job, then merge**: each Storage Box file is checked against its fingerprint and read in its own
  job; a file that fails is tried once more and named in the stage output. The stage then merges the file results. A
  file already read with the same prompt and model is not sent again. Each file's cost is in the AI Gateway.

### Step by step: a tender added by hand, from point 0 to the executive summary

This example was tested on ms_dev on 4 December 2026 with Etimad tender 261139012407 (mechanical seals for the Shoaiba
production system, Saudi Water Authority), opportunity OPP-262869. Its booklet, specification, commercial terms and BOQ
are **test files** made for the trial, marked TEST DOCUMENT: the real booklet is on Etimad only, after its purchase. The
red numbers on each picture match the list under it.

**1. Add the tender by hand.** Open **Tenders → Tenders** and choose to add a tender.

![Add Tender: the fields filled from the Etimad page](./tender-to-bid/img/manual-tender-01-add.jpg)

1. **Tender Number**: the Etimad tender number.
2. **Tender Description**: the tender name as Etimad shows it.
3. **Floating Date** and **Closing Date**.
4. **Purchase Link**: the tender's page on Etimad.
5. Fill at least one **Offer Title** row (here the company name): the tender is saved with its offer rows.
6. Click **Save**.

**2. Convert the tender to a Supply opportunity.** Open the tender and its **Convert** tab.

![Convert To Opportunity with Job Type Supply](./tender-to-bid/img/manual-tender-02-convert.jpg)

1. The **Convert** tab.
2. The **Opportunity Code** is given by the system.
3. Choose the **Responsible Employee**, the **Field** and **Job Type: Supply**. Only a Supply opportunity gets a bid cycle.
4. Click **Convert**. A tender is converted once: a second click says it already exists in opportunities.

**3. The bid cycle is ready.** Open the opportunity, then **Virtual Tendering Team → Run → Bid cycle**.

![The new opportunity's bid cycle](./tender-to-bid/img/manual-tender-03-bid-cycle.jpg)

1. The **Virtual Tendering Team** tab.
2. The runs of this opportunity start from the bid cycle.
3. The **Bid cycle** tab lists every step from the documents to the submission.
4. **Type: Supply** and when the cycle last checked its steps.

**4. Keep the files on the Storage Box.** Open **Storage Box**.

![Move to Storage Box](./tender-to-bid/img/manual-tender-04-move.jpg)

1. The **Storage Box** tab.
2. Click **Move to Storage Box**: the opportunity's folder is made on the Storage Box.

![The Storage Box is ready](./tender-to-bid/img/manual-tender-05-ready.jpg)

1. **Switch complete**: the opportunity's files are now on the Storage Box.
2. **Upload** above the files panel uploads to the general list.
3. The upload button of the **Customer Documents** section: use it for the client's tender files.

**5. Upload the tender files.** Upload the booklet, the specification, the conditions and the BOQ with the
**Customer Documents** upload button.

![The uploaded files in 11 - Triage](./tender-to-bid/img/manual-tender-06-triage.jpg)

1. Every new file arrives in **11 - Triage**.
2. The four files, with their size and time.
3. **Classify all Triage files with AI**. The files then show **Waiting for AI** until the system cron reads them
   (every few minutes).

**6. Check where the AI filed them.** Click the refresh button of the list.

![The AI proposals: 01 - Customer Documents, filed](./tender-to-bid/img/manual-tender-07-filed.jpg)

1. **Proposed folder**: each file went to **01 - Customer Documents**, with its confidence.
2. **AI proposal: Filed**. With approval on Auto, a sure proposal is filed with no person.
3. The refresh button.

**7. The Documents stage is done by the system.** Back on **Run → Bid cycle**.

![The Documents steps done, and the document register](./tender-to-bid/img/manual-tender-08-register.jpg)

1. For each file: registered, classified (AI) and filed: **Done**.
2. **Tender document register**: generated by the system.
3. **Confirm the required documents were read**: on Auto the system signs off the required reads.

![Coverage: every required read signed off](./tender-to-bid/img/manual-tender-09-coverage.jpg)

1. The **Coverage** tab.
2. All required full reads signed off: **complete**.
3. The documents by folder, every one read in full.

**8. Accept the executive summary.** The system writes the executive summary, then waits for a person. The bid owner
opens **Decisions**.

![Decisions: accept the executive summary](./tender-to-bid/img/manual-tender-10-decision.jpg)

1. The **Decisions** tab, with the number of decisions waiting.
2. **Human acceptance** of the Executive Summary: it blocks the next stages until it is decided.
3. Read the stage output, then choose **Release hold — continue**, or **Provide input and re-run this stage** with a
   note.
4. Click **Submit decisions**.

**9. The first BOQ is read from the customer's files.** After the executive summary, the system reads every customer
file into a **draft BOQ** (TenderOps), one file at a time, with each item once and the files it comes from. When every
file is read, the draft becomes the first BOQ revision, **to review**. Open the opportunity's **BOQ** tab, then
**View** on the BOQ, then **Addendum files**, to see how each file was read.

![Addendum files: a file whose read failed can be read again](./tender-to-bid/img/boq-cycle-01-read-again.jpg)

1. The **Addendum files** tab of the BOQ.
2. A file whose read **failed** (here an AI timeout on one part of the file) shows why. Until it is read, the draft
   does not become the BOQ.
3. **Read again** reads it again into the draft (Opportunities 2.67.14). A file that is not in the draft keeps
   **Read BOQ from this file**.

**10. Approve the BOQ revision.** The revision waits in **Approvals → My Approvals** for its approver. An administrator
can see every waiting approval and decide for the approver.

![My Approvals: everyone's approvals, as administrator](./tender-to-bid/img/boq-cycle-02-approvals.jpg)

1. Choose **Everyone (as administrator)** to see the approvals waiting on other people.
2. The **Opportunity BOQ change from the tender** request of this BOQ revision.
3. **Seat**: the person it waits for.

![Decide the BOQ change](./tender-to-bid/img/boq-cycle-03-decide.jpg)

1. The request and its state, **Awaiting decision**.
2. The **Approver** of this step.
3. Deciding for someone else: the approval stays in their name and you are recorded as the person who decided.
4. Click **Approve** and confirm. The revision becomes **Reviewed** and the bid cycle goes on.

**11. The BOQ tab: the list, and the BOQ beside it.** The **BOQ** tab shows the BOQ list alone (Opportunities 2.67.15).

![The BOQ list, and View opening the BOQ beside it](./tender-to-bid/img/boq-cycle-04-list-and-pane.jpg)

1. **View** (or the BOQ code) opens the BOQ beside the list.
2. The BOQ's tabs: **Items**, **Revisions**, **Changes**, **Stale lines**, **Addendum files** and **Draft BOQ**.
3. **Items**: each line with the customer's code, its description, unit and quantity. The code column is the
   customer's own code (from Opportunities 2.67.16 it is named **Client code**; **Item code** is the company's).
4. Show the BOQ at full width, or close it.

**12. Map each BOQ line to a company item.** On **Run → Bid cycle**, the step **Map client items to company items or
kits** waits for a person when its run is Off.

![Start the mapping step](./tender-to-bid/img/boq-cycle-05-map-run-now.jpg)

1. **Waiting for a person**.
2. **Run is Off: a person starts it**.
3. Click **Run now** and confirm. The system opens one review in **Resource Manager** for each line.

![Each line has its review open](./tender-to-bid/img/boq-cycle-06-open-review.jpg)

1. The **Items** tab of the BOQ.
2. **Breakdown**: **Open review** opens the line's review in Resource Manager.

![The composition review of one line](./tender-to-bid/img/boq-cycle-07-review.jpg)

1. **Resolve as**: a **Single item** (one product) or a **Kit with components**.
2. The **Operational item name** of the new company item. Make it say what makes the item different (for a seal: its
   type and size).
3. **Find existing item** links an approved company item instead of making a new one. Use it only when the item is
   the same; a similar item of another size is not.
4. Click **Approve structure**.

![An item with the same name already waits](./tender-to-bid/img/boq-cycle-08-identical.jpg)

1. A short name, the same for two different seals.
2. The review refuses it: **An identical catalog item already exists**, still pending classification.

![The name with the size, ready for approval](./tender-to-bid/img/boq-cycle-09-renamed.jpg)

1. The name now carries the size (**SEAL SIZE : 68MM**), so the item is not the same as the other one.
2. **Approve structure**.

**13. Classify each new company item.** A new item waits **Pending classification**; the resource lines and the RFQ
need its UNSPSC class. Open the item in **Resource Manager** and click **Classify**.

![Classify the item: Manufacturing Components > Seals > Mechanical seals](./tender-to-bid/img/boq-cycle-10-classify.jpg)

1. **Search all classifications**: type the product, for example *mechanical seal*, and pick the commodity.
2. **Segment**, **Family**, **Class** and **Commodity** are filled from it (here 31411706 Mechanical seals).
3. Click **Save**. The item gets its code (for example 31411706-001).

**14. The WBS and CBS from the AI.** Once the BOQ is approved, the AI proposes the bid's WBS (work packages) and CBS
codes, and maps each BOQ line to a work package. It builds them from the BOQ, the tender breakdown, the technical
solution, the scope and the requirements; the WBS already there is not given to it (Prizm Projects 1.207.2), so a
changed BOQ never brings old items back. Open the opportunity's **WBS-CBS** tab.

![Generate the WBS with AI](./tender-to-bid/img/boq-cycle-11-wbs-generate.jpg)

1. The **WBS-CBS** tab of the opportunity.
2. The state of the last AI proposal (Proposed, Applied).
3. **Generate with AI** makes a new proposal; it takes about a minute and opens the proposal.

![The proposal: check it before Apply](./tender-to-bid/img/boq-cycle-12-wbs-proposal.jpg)

1. **WBS**, **CBS codes** and **BOQ mapping**: what will be written.
2. **Checks**: the rules the proposal fails (it must be 0 to apply), and **History** of every edit.
3. and 4. Branches the AI took from the tender documents (proposal submission, bank guarantee, quality compliance) are
   not work to price: bid costs and guarantees are in the **00 Overheads and bid costs** branch, which the system adds
   itself. Remove them after Apply (below).
5. **Discard** the proposal, or **Apply** it.

![The BOQ mapping: each line to its work package](./tender-to-bid/img/boq-cycle-13-wbs-map.jpg)

1. The pencil edits a line's work packages and shares, one per line (for example `3.1 100`).
2. Each BOQ line must go to the work package of the same item. Here the 180 mm seal had been mapped to the 95 mm
   package; it now goes to **3.1**.
3. The checks do not see a line mapped to the wrong package: read the mapping yourself.

![Edit a work package](./tender-to-bid/img/boq-cycle-14-wbs-edit.jpg)

1. The **Name** of the work package: add what tells it from the others (here the seal size, **180MM**).
2. A **Note** says why; it is kept in **History**.
3. **Save**.

Then click **Apply** and confirm. The WBS, the CBS codes and the BOQ links are written together. Elements of the old
WBS that the proposal does not have are removed, unless something uses them (they are kept and listed); the **00**
branch is never removed.

![Remove a branch in the WBS Builder, then Save WBS](./tender-to-bid/img/boq-cycle-15-wbs-remove.jpg)

1. In **WBS → WBS Builder**, select the branch to remove (here **1 Proposal Submission**; its children go with it).
2. **Remove**, and confirm. The row leaves the screen only.
3. **Save WBS** writes the change. Leaving the page before saving brings the removed rows back.

![The WBS saved: Rev. 2, the BOQ's four seals](./tender-to-bid/img/boq-cycle-16-wbs-saved.jpg)

1. The WBS version goes up (**Rev. 2**).
2. The number of elements: the **00** branch and one work package per BOQ item, with the BOQ quantity.

**15. The resource lines from the BOQ.** Once the WBS is applied, each BOQ line's company item goes under its work
package as a **resource line**, with the BOQ quantity, the item's unit, type and CBS code. No line is typed by hand: open
a work package's **Resources** only to check it. A line a person added is never changed.

**16. Only the bid's tools on the WBS-CBS tab.** In an opportunity the **WBS-CBS** tab shows **WBS Builder**, **Flat
View**, **Work Packages** and **WBS Dictionary** only (Prizm Projects 1.209.0). The project tools (activities, Primavera,
Gantt, EVM, progress, payment applications, baselines, calendars, procurement and the schedule checks) belong to a project
and are hidden here; they stay on a project's own WBS page.

**17. The RFQs per package, made by the system.** In **4. Pricing**, the step **Create the RFQs per package (RFQ
module)** groups the resource lines that need a supplier price into RFQ packages (**WBS-CBS → RFQ packages**) and makes
each package's RFQ through the RFQ module's own services, as a **draft**. The step is **System** and shows the RFQ
number when it is done (on OPP-262869: **RFQ 192**, package PKG-02 Seals, issued as d-RFQ-2612192). Nothing is sent to
a supplier by the system: the buyer opens the RFQ in the RFQ module, adds the suppliers and sends it.

A newer AI WBS proposal that waits as **Proposed** does not stop the cycle: the WBS that was applied stays the one the
steps use (Opportunities 2.68.1).

**18. The supplier's quotation and the winner.** When the supplier replies to the RFQ, open it in the RFQ module:

1. **Email Threads → Check Replies** brings in the reply; **Extract Now** reads the attached quotation (Excel or PDF).
2. **Proposals → Item Mapping & Normalization → Propose normalization** pairs each supplier line with its RFQ line.
3. Open the quotation's **Needs Review** page; if it says "0 of 4 RFQ lines matched", press **Remap items** first, then
   **Confirm**.
4. **Decision matrix**: enter the **Commercial terms** from the quotation (delivery basis, advance %, delivery weeks), then
   **Generate comparison** and choose the winner of each item.

Do not press **Track Award**: the purchase order is not part of the bid. The bid cycle step **RFQ module: quotations and
the selected supplier** becomes Done (on OPP-262869: 4 winner selections, AED 101,050).

**19. The cost snapshot.** **WBS-CBS → Cost accounts** shows the cost of each work package from the winning prices
(**failed checks: 0**). Press **Take snapshot**; the step **Approved cost snapshot** then becomes Done (Run now on the
step if the bid cycle has not looked again yet).

**20. Build the price, then the margin.** **Run now** on **Build the price (freight, customs, warranty, overheads)** runs
the Pricing stage. If a stage fails on a technical fault, the run waits on **Decisions**: once IT has fixed it, answer
**Fault fixed — re-run the stage**. The **Margin decision** always waits for a person (TenderOps 2.106.0, Opportunities
2.70.0): after the Pricing stage it raises a decision on **Decisions**, **Accept the price build-up and margin (bid
cycle)**. Review the price build-up, then release it; no setting or preset turns this off. The margin % is entered in
the next step, **Price revision** (**WBS-CBS → Pricing → Draft price revision**).

## Frequently asked questions

**Why are some stages marked out of date after a document changed?**
They used the old version of that document. Run them again so they use the new version. Stages that
didn't use the document are not marked.

**Can I delete an old version of a document?**
No. Every version is kept so you can always see what an earlier output was based on.

**I can open Tender Triage but there are no action buttons.**
You have the **View** permission only. Ask an administrator for **Edit** under *Tenders - Tender
Triage*.

**Why can't I undo a decision?**
Only the person who made the last decision, or an administrator, can undo it.

**I approved this hold before. Why is it asking again?**
Either the opportunity was run again (each run needs its own approval), or your approval was given
before the control fixes (the hold then says "Re-approval required after control fix").

**Can I set the final sign-offs to Auto to save time?**
No. The final sign-offs stay on Hold under every preset. This is intentional.

**What happens if I choose "Keep on hold"?**
The run stays paused. Nothing moves until someone releases the hold.

**I can't see "Where bids wait" in the menu.**
It is shown to administrators and to staff with the TenderOps *view audit* permission. Ask an
administrator for access.

**I received a decision alert but can't answer the decision.**
Only the decision's named authority and administrators can answer. As the responsible person, you
are told so you know the bid is waiting. Follow up with the authority named on the decision.

**The decision is answered. Why don't I see the alert any more?**
Once a decision is answered, its alerts are marked read automatically. The answer stays on the
**Decisions** tab.

**The stage failed on a technical fault. Why isn't there a ticket in IT yet?**
The ticket is sent only after the stage's authority answers **Send this fault to IT?** with **Send
this ticket to IT**. Check the opportunity's **Decisions** tab. If the card shows **Not sent**, see
the reason and use **Retry send**.

**I pressed Convert and got "This tender is being converted by another request".**
Someone else, or the API, is converting the same tender right now. Wait a moment and try again; you
will reach the same opportunity.

**The receipt says "needs attention". What do I do?**
Look at the step marked ⚠ or ✗ and at the warnings, and tell an administrator. They can run the
steps again without creating a second opportunity.

**The Client requirements tab is empty.**
The tender's files are read a few minutes after they arrive, and only for bids that are still open.
If the counts at the top show files **received** or **typed, waiting to be read**, wait a little. If
there are no files at all, the tender has none in the system yet.

**Why didn't my pursued tender move to Converted by itself?**
Either no opportunity carries its number yet, or more than one does. In the second case you have a
Tender Alert listing them; link the right one by hand.

**Why does a failed run show an unknown waiting time?**
A failed run stops at once, and nothing records when the bid moved again, so its waiting time can't
be measured. It is counted, but left out of the medians.

**I changed a stage prompt. Does the AI team's run use it?**
Yes. Since TenderOps 2.52.1 the run reads the prompt saved on the TenderOps prompt screens. Before that
it kept using the built-in text, so prompts saved earlier start to apply now. Leave a prompt empty to go
back to the built-in text.

**The AI model a stage uses was retired by its provider. Do I need to do anything?**
No. Two weeks before the date, the system picks the replacement that costs least without being weaker
than the old model, and switches on the date. Administrators see the choice, and can change it, in
**AI Gateway → Provider facts**.
