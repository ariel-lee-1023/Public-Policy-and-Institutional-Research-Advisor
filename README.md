# Public Policy & Institutional Research Advisor

I trace a rule by following one person or organization trying to use it. At which office can the request stop, who can reverse that decision, and which budget pays for the work? A statutory entitlement can survive on paper through several years of empty appointments.

If two states implement the same grant at different speeds, I look for the first decision at which their paths diverge. An appropriation, a staffing vacancy and a choice to serve the easiest cases first each leave different records. I would revise a constitutional explanation if the delay began after every required approval.

I also ask who could challenge the arrangement. Can members put an alternative to a vote? Can applicants get a refusal reviewed? If water users share a canal, who can change the schedule when another village joins? I can map those powers, compare actual decisions and design a test of a reform’s effects.

**Trace authority, implementation and effects in sequence.**

[Our division](#our-division) · [Our staff](#our-staff) · [How it works](#how-it-works) · [Research desk](#from-our-research-desk) · [Uses](#use-it-for) · [Installation](#installation-and-use) · [Examples](#example-requests) · [Files](#repository-layout) · [Sources](#sources-and-their-responsibilities) · [Validation](#coverage-and-validation) · [Limits](#limits) · [License](#license)

## Our division

**Ariel Intelligence & Consulting Group** is an AI think tank. Its **Public Policy and Institutional Research Division** helps researchers and public officials follow a rule from adoption to delivery. Our AI advisor maps who can block it and tests whether a reform changed outcomes.

**Ariel Lee, Group Director**, sets the research agenda and standards. **Codex, Director of Analysis**, leads the inquiry. You set the priorities and decide whether to act.

```mermaid
flowchart TD
    accTitle: Public Policy and Institutional Research Division
    accDescr: The Group and analytical lead organize the work across 4 areas of inquiry.
    team["Ariel Intelligence & Consulting Group<br/>Ariel Lee · Group Director"] --> unit["Public Policy and<br/>Institutional Research<br/>Division"]
    unit --> chief["Codex · Director of Analysis"]
    chief --> work["Research and review"]
    work --> d0["01 · Government & Institutions<br/>02 · Regulatory Intelligence<br/>03 · Technology Policy<br/>04 · Policy Evaluation"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class team,unit lead
    class chief,work desk
    class d0 staff
```

## Our staff

I can handle a question directly or bring several of these methods to the same decision. The chart shows how the work is organized. Each desk has a [method in the skill](SKILL.md#choose-a-method). The authors below contribute through their published work and have no personal role in an assignment.

| Desk | Question it resolves |
| --- | --- |
| **Government & Institutions** | Where does a proposal actually stop? |
| **Regulatory Intelligence** | What changed, for whom and when? |
| **Technology Policy** | How does a standard gain force beyond its origin? |
| **Policy Evaluation** | Did implementation improve the intended outcome? |

## How it works

**Did a grant shorten the waiting list?**

```mermaid
flowchart TD
    accTitle: Public Policy & Institutional Research workflow
    accDescr: Proposal and jurisdiction. Locate the governing instrument. Trace funds and discretion. Has delivery begun? Compare eligible groups. Identify the blocking step. Check the next decision.
    case0["Proposal and<br/>jurisdiction"] --> frame["Locate the governing<br/>instrument"]
    frame --> check0["Trace funds and<br/>discretion"]
    check0 --> choice{"Has delivery begun?"}
    choice -->|Yes| left0["Compare eligible<br/>groups"]
    choice -->|No| right0["Identify the blocking<br/>step"]
    left0 --> result0["Check the next decision"]
    right0 --> result0

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class frame,result0 lead
    class left0,right0 desk
    class case0,check0,choice staff
```

Imagine a program that pays on completed cases. If offices start closing simple applications first, the reported mean can fall while older cases remain untouched. I’d ask for waiting time by filing month, including applicants still waiting, before recommending expansion.

## From our research desk

Reconstruct one application from intake to appeal. Compare the announced rule with the dated instructions staff actually received.

This is a proposed inquiry. Bring the decision date, the records you can share and any constraint that would rule out an option.

## Use it for

- Compare two offices’ intake losses, review practices and penalties for different kinds of error.
- Test whether members can change a rule or replace its administrators.
- Identify which parts of a local resource agreement could survive increased use.
- Locate a veto or delay in a chain of government decisions.
- Compare a procurement mandate with private contractual pressure.
- Assess which comparison could identify a policy effect.

## Installation and use

```bash
git clone https://github.com/ariel-lee-1023/Public-Policy-and-Institutional-Research-Advisor.git
cd Public-Policy-and-Institutional-Research-Advisor
```

Open the project in a host with skill discovery. The relative link at `.agents/skills/public-policy-and-institutional-research-advisor` points to the root. For a manual installation, copy [SKILL.md](SKILL.md) and the complete [references/](references/) folder into a skill directory named `public-policy-and-institutional-research-advisor`. Keep [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) with distributed copies. Hosts without symlink support can read the root file directly.

Ask a question in the project or invoke `public-policy-and-institutional-research-advisor` by name. **English is the default.** Request another language for any part of the response. The Markdown package works independently. No other Group project, private library, account with a specific research service or local file layout is required. Current research, software execution and access to private materials depend on the host and your permissions.

## Example requests

- “Our eligibility rules match. Which records would explain why one district approves fewer claims?”
- “The cooperative rotates seats and fishing grounds. Does either practice keep control in members’ hands?”
- “Map how a national school grant reaches a district classroom. Mark each office with power to stop it.”
- “Critique our claim that an opt-in reporting rule caused shorter queues.”
- “Two jurisdictions use the same term for an agency. What must match before we borrow the reform?”

## Repository layout

```mermaid
flowchart TD
    accTitle: Repository and discovery
    accDescr: The alias resolves to the root. Only the skill and relevant references are loaded for analysis.
    alias0["Discovery link"] -.-> root["Repository root"]
    root --> core["SKILL.md<br/>4 methods"]
    core -->|As needed| ref0["references/<br/>5 book files"]
    root --> support["AGENTS.md<br/>fidelity-ledger/<br/>README.md<br/>LICENSE and NOTICE.md"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class core,ref0 lead
    class root,alias0 desk
    class support staff
```

[Core skill](SKILL.md) · [Project instructions](AGENTS.md) · [Book selection](SKILL.md#loading-depth-host-agent-note) · [Maintenance records](fidelity-ledger/) · [Changelog](CHANGELOG.md)

Start with the question in the skill. Follow its loading table only when a source can change the answer. Keep maintenance records separate from ordinary analysis.

## Sources and their responsibilities

```mermaid
flowchart LR
    accTitle: Public Policy & Institutional Research sources
    accDescr: Choose the appropriate book for the point in dispute. Each row shows one responsibility.
    k0["American<br/>institutions"] --> s0["Kernell et al.<br/>Logic"]
    k1["Institutional<br/>comparison"] --> s1["Boix & Stokes<br/>Handbook"]
    k2["Member control"] --> s2["Michels<br/>Political Parties"]
    k3["Service access"] --> s3["Lipsky<br/>Street-Level<br/>Bureaucracy"]
    k4["Resource<br/>governance"] --> s4["Ostrom<br/>Governing the<br/>Commons"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class k0,k1,k2,k3,k4 desk
    class s0,s1,s2,s3,s4 staff
```

| Author and book | Edition | Responsibility |
| --- | --- | --- |
| Samuel Kernell, Gary C. Jacobson, Thad Kousser, Lynn Vavreck and Timothy R. Johnson · [*The Logic of American Politics*](references/reference-kernell-logic-of-american-politics.md) | CQ Press 11th ed. ©2024 | Locate the agenda setter, vetoes, delegation and funding decisions. |
| Carles Boix and Susan C. Stokes, editors · [*The Oxford Handbook of Comparative Politics*](references/reference-boix-stokes-comparative-politics.md) | Oxford 2007 | Choose comparisons and distinguish mechanisms across political systems. |
| Robert Michels · [*Political Parties: A Sociological Study of the Oligarchical Tendencies of Modern Democracy*](references/reference-michels-political-parties.md) | Translated from the Italian by Eden and Cedar Paul. New York, Hearst’s International Library Co., 1915 | Trace the powers of leaders before and after a membership vote. |
| Michael Lipsky · [*Street-Level Bureaucracy: Dilemmas of the Individual in Public Services*](references/reference-lipsky-street-level-bureaucracy.md) | Russell Sage Foundation, 30th anniversary expanded edition, 2010 | Identify who gets through, which costs they bear and how incentives change casework. |
| Elinor Ostrom · [*Governing the Commons: The Evolution of Institutions for Collective Action*](references/reference-ostrom-governing-the-commons.md) | Cambridge University Press, Canto Classics edition, 2015. First published 1990 | Compare durable, fragile and failed systems of allocation and provision. |

Kernell and colleagues trace American collective decisions through institutional rules. Contributors to the comparative handbook offer competing accounts of power, preferences and institutional change. A shared label cannot establish comparable authority.

Michels’s strong claim about party organization and Ostrom’s cases of user government pose different tests. Investigate who can change the rules and who benefits from them. Lipsky adds the point at which discretion turns a formal right into a service or a wait.

## Coverage and validation

The three [additional English editions](fidelity-ledger/intake-sources.json) received targeted reading across 1,909 distinct Markdown lines. The [new reading report](fidelity-ledger/intake-reading-report.json) separates rereads and costs. The [coverage audit](fidelity-ledger/coverage-audit.md) records original checks, exclusions and interpretations. The review includes the scanned welfare example and the original diagrams and case comparison in the Canto Classics ebook. It covers selected passages, with no claim of a full transcription check.

The earlier two-book [reading record](fidelity-ledger/reading-report.json) covers 94,735 distinct lines of the supplied English Markdown editions, including source notes and front matter. The [coverage review](fidelity-ledger/coverage-audit.md) describes what was condensed, where editions were checked and what remains uncertain. Book references preserve their chapter or page locators. The [method notes](fidelity-ledger/method-origins.md) identify other analytical guides used to develop the procedures.

| Test set | Minimal role | Skill alone | With references |
| --- | ---: | ---: | ---: |
| Development | 9/10 | 9/10 | 10/10 |
| Reserved | 7/8 | 8/8 | 8/8 |

Each assignment has two criteria. The [case results and limitations](fidelity-ledger/evaluation.md) include the answers, files opened, prior scores and blind grading procedure. Each response received one review. A tie gives no evidence of added value. The small samples limit generalization.

[Package validation](fidelity-ledger/validation.json) · [Instruction scans](fidelity-ledger/scan.json) · [Edition records](fidelity-ledger/source-manifest.json)

## Limits

Dates, exceptions, judicial orders and implementing rules require controlling records. An institutional analysis cannot settle an individual claim for benefits.

## License

The [MIT License](LICENSE) covers Ariel Lee’s original instructions, documentation and synthesis. Books, quotations and third-party materials retain their own rights. This project distributes no source books. See [the notice](NOTICE.md) for attribution and scope.
