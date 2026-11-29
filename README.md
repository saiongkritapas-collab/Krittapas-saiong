# Click & Collect for a Dunedin Restaurant — Business Analysis Capstone

A business analysis case study for a small independent restaurant in Dunedin, New Zealand (hypothetical case). The restaurant loses up to 30% of each takeaway order to delivery-app commission, and its phone orders are slow and error-prone. This project scopes a direct Click & Collect ordering system and tests whether it is worth the investment.

## Key findings

- **Recommended option:** a ready-made ordering platform (Option A), with an NPV of **NZ$27,536** over 3 years at an 8% discount rate.
- A custom-built website (Option B) also has a positive NPV (**NZ$4,664**), but its NZ$25,000 build cost leaves it about NZ$23,000 behind Option A.
- The To-Be process cuts front-of-house work on each takeaway order from **8 steps to 1**, and the restaurant is paid before cooking starts.

| Result | Option A: Platform | Option B: Custom website |
| --- | --- | --- |
| NPV at 8% | NZ$27,536 | NZ$4,664 |
| IRR | 171.2% | 15.8% |
| Profitability Index | 5.59 | 1.16 |

## What's in this project

| Deliverable | File |
| --- | --- |
| Full write-up: problem statement, scope, stakeholders, economic feasibility, process models and product backlog | `Capstone_Click_and_Collect.pdf` |
| NPV / IRR model with every assumption in its own cell | `NPV_Model_Click_and_Collect.xlsx` |
| As-Is process (phone orders), BPMN swimlane | `As-Is_Phone_Order.png` / `.drawio` |
| To-Be process (Click & Collect), BPMN swimlane | `To-Be_Click_and_Collect.png` / `.drawio` |

## Process models

**As-Is: phone order** — red boxes mark the pain points: missed calls, staff tied up on the phone, handwriting errors and payment only at pick-up.

![As-Is process](As-Is_Phone_Order.png)

**To-Be: Click & Collect** — green boxes are steps the ordering system handles automatically.

![To-Be process](To-Be_Click_and_Collect.png)

## Product backlog (summary)

10 user stories with Given/When/Then acceptance criteria, prioritised with MoSCoW:

- **Must (6):** live menu with sold-out items hidden, pick-up time selection, online payment, kitchen order screen, sold-out switch for the owner, order lookup for front-of-house
- **Should (2):** "Ready" text to the customer, changing a pick-up time
- **Could (1):** daily sales report
- **Won't, this release (1):** loyalty programme

The full backlog is in the PDF.

## Assumptions and limitations

- The restaurant is hypothetical. Order volume (600 app orders a month) and average order value (NZ$40) are assumptions, not real data.
- The 30% commission comes from the Uber Eats fee cap reported in 2020; current rates should be checked.
- Platform pricing (US$59 per store per month + 3% of sales) is Mobi2Go's listed price as of 2026.

## Skills demonstrated

Requirements elicitation and scoping · stakeholder analysis (power/interest) · financial appraisal (NPV, IRR, profitability index, sensitivity) in Excel · BPMN process modelling in Draw.io · Agile user stories, acceptance criteria and MoSCoW prioritisation

## Sources

- [1News / RNZ — Three thousand hospitality businesses close in a year (Sept 2026)](https://www.1news.co.nz/2026/09/01/three-thousand-hospitality-businesses-close-in-a-year/)
- [Otago Daily Times — Uber Eats makes concessions as NZ rivals move in (2020)](https://www.odt.co.nz/node/1913868)
- [Capterra — Mobi2Go pricing (2026)](https://www.capterra.co.uk/reviews/159185/mobi2go)

---

*Author: Krittapas Sai-ong — Bachelor of Commerce (Economics), University of Otago*
