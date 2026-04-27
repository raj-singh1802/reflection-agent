# Daily Reflection Tree

### DT Fellowship Assignment — Deterministic Reflection Agent

An end-of-day reflection tool that walks an employee through a structured conversation using a decision tree. No LLM at runtime. No free text. Every path is fully deterministic.

---

## What This Is

A branching questionnaire that guides an employee through three psychological axes at the end of their workday:

| Axis            | Spectrum                    | Psychology                                                |
| --------------- | --------------------------- | --------------------------------------------------------- |
| 1 — Locus       | Victim ↔ Victor             | Rotter's Locus of Control + Dweck's Growth Mindset        |
| 2 — Orientation | Entitlement ↔ Contribution  | Campbell's Entitlement + Organ's OCB                      |
| 3 — Radius      | Self-Centric ↔ Altrocentric | Maslow's Self-Transcendence + Batson's Perspective-Taking |

The employee picks from fixed options at each step. Based on their answers, the tree branches to different follow-up questions and reflections. At the end, a summary screen shows which pole they leaned toward on each axis.

No AI is involved at runtime. The tree is a static JSON file walked by simple JavaScript.

---

## Repository Structure

```
reflection-agent/
│
├── agent/
│   ├── index.html              # The runnable agent (open this in a browser)
│   └── reflection-tree.json   # Tree data loaded at runtime
│
├── tree/
│   ├── reflection-tree.json   # Part A: the tree data file
│   └── tree-diagram.md        # Part A: Mermaid branch diagram
│
├── transcript/
│   ├── persona-1-transcript.png   # Victim path: External · Entitlement · Self-focused
│   └── persona-2-transcript.png   # Victor path: Internal · Contribution · Altrocentric
│
├── write-up.docx              # Part A: design rationale (2 pages)
└── README.md                  # This file
```

---

## How to Run the Agent (Part B)

### Option 1 — VS Code Live Server (recommended)

1. Open the `agent/` folder in VS Code
2. Install the **Live Server** extension by Ritwick Dey
3. Right-click `index.html` → **Open with Live Server**
4. The agent opens at `http://127.0.0.1:5500`

### Option 2 — Python local server

Open a terminal in the `agent/` folder and run:

```bash
# Python 3
python -m http.server 5500
```

Then open `http://localhost:5500` in your browser.

> **Why a server?** The agent loads `reflection-tree.json` via `fetch()`. Browsers block local file requests for security, so you need a local server. Simply double-clicking `index.html` will show a "Could not load tree file" error.

---

## How to Read the Tree (Part A)

The tree is defined in `tree/reflection-tree.json`. Each node has:

| Field     | Purpose                                                                          |
| --------- | -------------------------------------------------------------------------------- |
| `id`      | Unique node identifier                                                           |
| `type`    | `start` `question` `decision` `reflection` `bridge` `summary` `end`              |
| `text`    | What the employee sees. `{NODE_ID.answer}` is replaced with their earlier answer |
| `options` | For questions: the fixed choices. For decisions: routing conditions              |
| `target`  | Where to go after this node (overrides child lookup)                             |
| `signal`  | What this answer records — e.g. `axis1:internal` tallies +1 for internal locus   |

### How decision nodes route

Decision nodes are invisible to the employee. They read prior answers or accumulated signals:

```json
{ "condition": "answer=Relief|Friction", "target": "A1_Q_EXT_1" }
{ "condition": "axis1.dominant=internal", "target": "SUMMARY_HIGH" }
```

### How signals accumulate

Every question answer can tag a pole on one of the three axes. Tallies build up as the session progresses. The final summary node reads `axis1.dominant`, `axis2.dominant`, and `axis3.dominant` to select the right closing reflection and chips.

### Tracing a path manually

To trace the victim path through the data:

```
START → A1_OPEN (pick "Friction") → A1_D1 (routes to EXT) →
A1_Q_EXT_1 → A1_Q_EXT_2 → A1_R_EXTERNAL →
BRIDGE_1_2 → A2_OPEN (pick "get something") → A2_D1 →
A2_Q_ENT_1 → A2_Q_ENT_2 → A2_R_ENTITLEMENT →
BRIDGE_2_3 → A3_OPEN (pick "just me") → A3_D1 →
A3_Q_SELF_1 → A3_Q_SELF_2 → A3_R_SELF →
A3_SUMMARY_D → SUMMARY_LOW → END
```

---

## Tree Statistics

| Metric           | Count | Minimum Required |
| ---------------- | ----- | ---------------- |
| Total nodes      | 32    | 25               |
| Question nodes   | 15    | 8                |
| Decision nodes   | 4     | 4                |
| Reflection nodes | 6     | 4                |
| Bridge nodes     | 2     | 2                |
| Summary nodes    | 3     | 1                |
| Axes covered     | 3     | 3                |

---

## Sample Transcripts

Two complete run-throughs are in the `transcript/` folder.

**Persona 1 — Victim path** picks the low-agency, self-focused answers at every step. Summary: _"Today was a harder one — you felt more acted upon than acting."_ Chips: External locus · Entitlement · Self-focused.

**Persona 2 — Victor path** picks the high-agency, contribution-oriented answers. Summary: _"Today you showed up with agency, contribution, and awareness of the people around you."_ Chips: Internal locus · Contribution · Altrocentric.

---

## No LLM at Runtime

The agent makes zero API calls during a session. The intelligence is encoded in the tree structure — the questions, the branching logic, the reflection text, and the signal tallies. An LLM was used during the _design_ process to research psychology, test questions, and iterate on structure. The product itself is a static JSON file walked by ~150 lines of vanilla JavaScript.
