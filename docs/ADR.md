\# Kindle – Architecture Decision Record (ADR)



\## 1. Header



| Field | Value |

|---|---|

| Project | Kindle |

| Repository | https://github.com/ankitakanrar/kindle |

| Created | 2026-12-04 |

| Last Updated | 2026-12-04 |



\## 2. Current Checkpoint



| Field | Value |

|---|---|

| Current milestone | M0 – Set up |

| Next milestone | M1 – Wall data |

| Blockers | Remaining M0 setup tasks |

| Live URL | Not deployed |



\## 3. Governance



\### Status definitions



\- \*\*Proposed:\*\* Considering this option; not final.

\- \*\*Accepted:\*\* Final decision; binding until replaced.

\- \*\*Deferred:\*\* Postponed and must not block progress.

\- \*\*Rejected:\*\* Considered but not selected.

\- \*\*Superseded:\*\* Replaced by another decision.



\### Change procedure



1\. Add a new decision or amend a Proposed decision. Never erase old reasoning.

2\. Mark a replaced decision as Superseded and link the replacement.

3\. Add a dated entry to the chronological log.

4\. Record evidence: what was run, tested or measured.



\## 4. Decision Index



| ID | Title | Status | Date |

|---|---|---|---|

| D-001 | We keep a decision log | Accepted | 2026-12-04 |



\## 5. Decision Records



\### D-001: We keep a decision log



\*\*Status:\*\* Accepted



\*\*Date:\*\* 2026-12-04



\*\*Context:\*\*



Kindle MVP1 involves multiple architectural and technical decisions. We need a permanent record of these decisions, the alternatives considered and the reasoning behind them.



The project brief requires a living decision log in `docs/ADR.md`.



\*\*Options considered:\*\*



1\. Maintain a single living ADR file containing all architectural decisions.

2\. Maintain separate documentation files for every architectural decision.



\*\*Decision:\*\*



Maintain one living decision log at `docs/ADR.md`, containing all architectural decisions in chronological and indexed form.



\*\*Rationale:\*\*



A single document provides a centralized place to understand the project's architecture, decisions and their evolution. It also makes the project easier for another developer to understand and deploy.



\*\*Agent input:\*\*



AI assistance helped explain the ADR structure and its purpose. The requirement to maintain the decision log comes from the project brief and is accepted as a project requirement.



\*\*Consequences:\*\*



\- All significant architectural decisions must be documented.

\- Previous reasoning must be preserved.

\- Replaced decisions must be marked Superseded.

\- The ADR must remain consistent with the actual implementation.

\- Future developers can understand why particular technologies and approaches were selected.



\## 6. Open Questions



The following questions must be answered during their respective milestones.



| ID | Question | Status |

|---|---|---|

| Q-01 | Where does the data live, and which database? | Open |

| Q-02 | How do the two of you sign in, and how is everyone else kept out? | Open |

| Q-03 | How is the pixel rule enforced on the server? | Open |

| Q-04 | How is the Wall stored for fast loading and complete history? | Open |

| Q-05 | Which front-end framework and language? | Open |

| Q-06 | How does a change on one screen reach the other screen? | Open |

| Q-07 | Where is the app hosted, and how does it get deployed? | Open |

| Q-08 | How is the canvas drawn, zoomed and panned smoothly? | Open |

| Q-09 | How does replay rebuild the canvas without freezing the page? | Open |

| Q-10 | How are lists, boards and task assignments modelled? | Open |

| Q-11 | What happens when both people edit the same note or board simultaneously? | Open |

| Q-12 | Which markdown editor, and in what format are notes saved? | Open |

| Q-13 | Which whiteboard component, and how are drawings saved? | Open |

| Q-14 | What can an AI agent do through MCP, and how is it restricted? | Open |

| Q-15 | How do database changes reach the live app and a fresh installation? | Open |



\## 7. Rejected Alternatives



No alternatives have been formally rejected yet.



Alternatives will be documented here as architectural decisions are made.



\## 8. Chronological Log



| Date | Event |

|---|---|

| 2026-12-04 | Created local Kindle project folder and README.md. |

| 2026-12-04 | Initialized Git repository and created initial commit `127dd5e`. |

| 2026-12-04 | Renamed default branch to `main` and connected GitHub remote. |

| 2026-12-04 | Pushed initial commit to GitHub. |

| 2026-12-04 | Selected MIT License and committed it as `9d0f13a`. |

| 2026-12-04 | Created `docs/ADR.md` and recorded D-001. |



