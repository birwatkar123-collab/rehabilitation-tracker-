# Rehabilitation Tracker

**Patient progress tracking for a rehabilitation centre — from admission to walking again.**

![Rehabilitation Tracker schematic](rehabilitation-tracker-schematic.jpg)

Rehabilitation Tracker is a concept prototype that follows a rehabilitation
patient's recovery through the milestones that matter to the clinical team and
the family: a tube removed, a wound healing, gait training started, walking
again. Instead of scattered notes, each patient's progress is shown in plain
language — *"Tracheostomy: Removed 15 Dec, after 21 days"*, *"Bed sore: Present
since 30 Nov — Healing / improving"*, *"Gait training started: 12 Dec"*.

> ⚠️ **Prototype / concept.** This project contains **no real patient data**
> and is **not a clinical record system**. Data is stored only in the
> browser's `localStorage`. Do not enter real patient information. Real-world
> use would require secure hosting, login and role-based access control, audit
> trails, backups, and privacy/data-protection safeguards.

## What it tracks

- **Patient admission** — patient name, registration number / patient ID,
  date of admission, and days since admission.
- **Tubes** — RT (Ryles / nasogastric) tube, tracheostomy tube, urinary
  catheter and PEG tube, each with status (not present / present / removed),
  insertion date, planned review/removal date, removal date, and
  **review/removal alerts** (due soon or overdue).
- **Therapy sessions** — physiotherapy, occupational therapy and speech
  therapy sessions, logged by date as **planned vs done**, with totals and
  sessions in the last 7 days.
- **Nursing care** — a daily checklist covering positioning/turning,
  skin/pressure-area checks, suctioning, vital signs, hygiene care,
  bowel/bladder care and feeding, with completion percentage.
- **Mobility progression** — bed bound → wheelchair bound → gait training
  started (with date) → walking (with date started).
- **Wound / bed sores** — present or not, location, stage/grade, date first
  noted ("present since when"), and healing status
  (present / healing-improving / healed / worsening).

## How recovery is shown

- **Per-patient Recovery dashboard** — plain-language cards for mobility,
  tubes, bed sores, therapy and nursing care, so progress is visible at a
  glance.
- **Recovery timeline** — every milestone from admission to today (admission,
  tube inserted/removed, bed sore noted/healing/healed, wheelchair, gait
  training, walking, therapy totals), each with its date and
  **"Day N since admission"**, newest or oldest first.
- **Centre recovery dashboard** — counts across all patients: bed bound /
  wheelchair bound / in gait training / walking, tubes still present vs
  removed, bed sores present vs healing vs healed, plus recent recovery
  milestones across the centre.

Patients can be added, edited and deleted; tube, wound, session and nursing
records are all editable, and everything persists in `localStorage`.

## How to run

No build step, no dependencies, no server needed:

1. Download or clone this repository.
2. Open **`index.html`** in any modern web browser.
3. Click **"Load demo patient"** to see a clearly-labelled sample patient
   (Demo Patient, DEMO-001) with a filled-in recovery timeline, or
   **"+ Add patient"** to start your own (demo) records.

Optionally, serve it with any static host (for example GitHub Pages) — it is a
single self-contained HTML file.

## Schematic

The flow of the concept — admission → daily tracking → recovery milestones →
recovery dashboard & timeline + centre dashboard — is shown in
[`rehabilitation-tracker-schematic.svg`](rehabilitation-tracker-schematic.svg)
(also available as [SVG](rehabilitation-tracker-schematic.svg)).

## Roadmap

- [ ] Weekly progress report view (printable summary for family / supervisor)
- [ ] Outcome measures per discipline (e.g. functional independence scores)
- [ ] Discharge-readiness checklist and discharge date tracking
- [ ] Export / import of tracker data (JSON / CSV)
- [ ] Multi-user version with secure login, roles and audit trail
      (required before any real clinical use)
- [ ] Reminders for tube reviews and reassessment dates

## Privacy & prototype disclaimer

This is a personal concept project built from rehabilitation clinical
experience to explore how recovery milestones can be tracked and communicated.
It includes only clearly-labelled sample/demo data, stores everything locally
in the browser, and must not be used as a medical record or with real patient
data without proper hosting, access control and privacy safeguards.

## Licence

MIT — see [LICENSE](LICENSE). © 2026 Gaurav Birwatkar.
