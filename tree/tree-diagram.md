# Reflection Tree — Branch Diagram

```mermaid
flowchart TD
    START([START\nWarm greeting]) --> A1_OPEN

    A1_OPEN[/A1_OPEN\nHow did today feel?\nRelief · Momentum · Friction · Flatness/]
    A1_OPEN --> A1_D1{A1_D1\nRoute by answer}

    A1_D1 -->|Relief or Friction| A1_Q_EXT_1
    A1_D1 -->|Momentum or Flatness| A1_Q_INT_1

    subgraph AXIS1_EXT ["Axis 1 — External Locus Path"]
        A1_Q_EXT_1[/A1_Q_EXT_1\nMoment that felt out of your hands?\nPushed through · Waited · Workaround · Let go/]
        A1_Q_EXT_2[/A1_Q_EXT_2\nWhere did your mind go first?\nCould do · Who caused · Should have · Unfair/]
        A1_R_EXTERNAL[A1_R_EXTERNAL\nReflection: You made a call\neven when it didn't feel like it]
        A1_Q_EXT_1 --> A1_Q_EXT_2 --> A1_R_EXTERNAL
    end

    subgraph AXIS1_INT ["Axis 1 — Internal Locus Path"]
        A1_Q_INT_1[/A1_Q_INT_1\nMoment you could have gone either way?\nChanged approach · Spoke up · Let go · Unsure/]
        A1_Q_INT_2[/A1_Q_INT_2\nWhat pulled you through a wall?\nWhy it matters · Broke it down · Colleague · Not sure/]
        A1_R_INTERNAL[A1_R_INTERNAL\nReflection: Effort and agency\naren't always the same thing]
        A1_Q_INT_1 --> A1_Q_INT_2 --> A1_R_INTERNAL
    end

    A1_R_EXTERNAL --> BRIDGE_1_2
    A1_R_INTERNAL --> BRIDGE_1_2

    BRIDGE_1_2([BRIDGE 1→2\nShift from how you handled\nthings to what you gave]) --> A2_OPEN

    A2_OPEN[/A2_OPEN\nOne interaction today — giving or expecting?\nGet something · Give something · Motions · Curious/]
    A2_OPEN --> A2_D1{A2_D1\nRoute by answer}

    A2_D1 -->|Get something or Motions| A2_Q_ENT_1
    A2_D1 -->|Give something or Curious| A2_Q_CON_1

    subgraph AXIS2_ENT ["Axis 2 — Entitlement Path"]
        A2_Q_ENT_1[/A2_Q_ENT_1\nWhat comes to mind about your work?\nNoticed · Team forward · Got what needed · Helped/]
        A2_Q_ENT_2[/A2_Q_ENT_2\nDid you do anything beyond your job?\nYes no thought · Yes noticed · Stayed lane · Too much/]
        A2_R_ENTITLEMENT[A2_R_ENTITLEMENT\nReflection: Where contribution\nlives when nobody's watching]
        A2_Q_ENT_1 --> A2_Q_ENT_2 --> A2_R_ENTITLEMENT
    end

    subgraph AXIS2_CON ["Axis 2 — Contribution Path"]
        A2_Q_CON_1[/A2_Q_CON_1\nWhat drove your discretionary effort?\nSaw need · Right for work · Just wanted · No moment/]
        A2_Q_CON_2[/A2_Q_CON_2\nHow does your team's progress feel?\nTeam good · Unclear · Frustrating · Own focus/]
        A2_R_CONTRIBUTION[A2_R_CONTRIBUTION\nReflection: Where could one\nsmall act have the biggest ripple?]
        A2_Q_CON_1 --> A2_Q_CON_2 --> A2_R_CONTRIBUTION
    end

    A2_R_ENTITLEMENT --> BRIDGE_2_3
    A2_R_CONTRIBUTION --> BRIDGE_2_3

    BRIDGE_2_3([BRIDGE 2→3\nZoom out — beyond yourself]) --> A3_OPEN

    A3_OPEN[/A3_OPEN\nWhose face comes to mind?\nJust me · My team · A colleague · End user/]
    A3_OPEN --> A3_D1{A3_D1\nRoute by answer}

    A3_D1 -->|Just me| A3_Q_SELF_1
    A3_D1 -->|Team · Colleague · End user| A3_Q_ALT_1

    subgraph AXIS3_SELF ["Axis 3 — Self-Centric Path"]
        A3_Q_SELF_1[/A3_Q_SELF_1\nWas anyone else affected by your day?\nProbably not · Yes aware · Yes protected · Self-contained/]
        A3_Q_SELF_2[/A3_Q_SELF_2\nWhat are you most aware of at day's end?\nFor me · Left to do · Someone else · Whether it mattered/]
        A3_R_SELF[A3_R_SELF\nReflection: Who else\nis in this with me?]
        A3_Q_SELF_1 --> A3_Q_SELF_2 --> A3_R_SELF
    end

    subgraph AXIS3_ALT ["Axis 3 — Altrocentric Path"]
        A3_Q_ALT_1[/A3_Q_ALT_1\nDid that awareness change how you acted?\nYes changed · Background · After fact · Hard to say/]
        A3_Q_ALT_2[/A3_Q_ALT_2\nDid you set your discomfort aside for others?\nYes right · Yes cost · Wanted not · Not today/]
        A3_R_ALTROCENTRIC[A3_R_ALTROCENTRIC\nReflection: Self-transcendence —\nyou practiced it today]
        A3_Q_ALT_1 --> A3_Q_ALT_2 --> A3_R_ALTROCENTRIC
    end

    A3_R_SELF --> A3_SUMMARY_D
    A3_R_ALTROCENTRIC --> A3_SUMMARY_D

    A3_SUMMARY_D{A3_SUMMARY_D\nRoute by dominant signals\nacross all 3 axes}

    A3_SUMMARY_D -->|All internal/contribution/altrocentric| SUMMARY_HIGH
    A3_SUMMARY_D -->|All external/entitlement/self| SUMMARY_LOW
    A3_SUMMARY_D -->|Mixed signals| SUMMARY_MID

    SUMMARY_HIGH[SUMMARY_HIGH\nYou showed up with agency,\ncontribution, and wide awareness]
    SUMMARY_MID[SUMMARY_MID\nMost days are mixed —\nthat's honesty, not failure]
    SUMMARY_LOW[SUMMARY_LOW\nA harder day — but\nyou're here, looking honestly]

    SUMMARY_HIGH --> END
    SUMMARY_MID --> END
    SUMMARY_LOW --> END

    END([END\nSee you tomorrow.])

    style AXIS1_EXT fill:none,stroke:#E8B4A0,stroke-width:1.5px
    style AXIS1_INT fill:none,stroke:#A0C4B4,stroke-width:1.5px
    style AXIS2_ENT fill:none,stroke:#E8B4A0,stroke-width:1.5px
    style AXIS2_CON fill:none,stroke:#A0C4B4,stroke-width:1.5px
    style AXIS3_SELF fill:none,stroke:#E8B4A0,stroke-width:1.5px
    style AXIS3_ALT fill:none,stroke:#A0C4B4,stroke-width:1.5px
```

**Legend**
- Rounded rectangles (`START`, `BRIDGE`, `END`) = auto-advance nodes, no user input
- Parallelograms (`/question/`) = employee picks one option
- Diamonds (`{decision}`) = internal routing, invisible to employee
- Square rectangles = reflection or summary nodes (employee reads, clicks Continue)
- Red border subgraphs = "lower" pole path (external / entitlement / self)
- Green border subgraphs = "higher" pole path (internal / contribution / altrocentric)
