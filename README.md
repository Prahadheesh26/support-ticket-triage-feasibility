# AI Support Ticket Triage: Feasibility Study and Delivery Framework

A business-analysis portfolio project. Before building an AI assistant that routes support tickets, I tested whether the data could support one, then wrote the requirements, test cases and Jira backlog for a safe delivery.

**Tools:** Python (pandas, scikit-learn), Power BI, Excel, Jira, Confluence.

## Business question
Can an NLP assistant classify support tickets and auto-route them at a 0.85 confidence threshold, with critical issues always escalated to a human?

## Data
Public Kaggle "Customer Support Ticket Dataset" (suraj520): 8,469 tickets. The data appears synthetic. Customer name and email columns were removed before analysis and are not included in this repository.

## Method
1. Profiled blank cells, duplicate IDs and timestamp quality.
2. Measured status, priority, channel, resolution time and satisfaction on closed tickets.
3. Trained a TF-IDF + logistic regression classifier on ticket subject and description (80/20 split), then applied a 0.85 confidence threshold and a Critical-priority escalation rule.
4. Wrote requirements, UAT cases from real held-out tickets and a Jira backlog.

## Findings
| Measure | Result |
|---|---|
| Tickets / closed | 8,469 / 2,769 (32.7%) |
| Average CSAT (closed tickets) | 2.99 of 5; 2.93 to 3.03 across ticket types |
| Closed tickets with resolution before first response | 1,365 of 2,769 (excluded from resolution time) |
| Average resolution time (valid tickets) | 7.6 hours |
| Descriptions with unfilled template text | All 8,469 |
| Classifier accuracy on unseen tickets | 20.5% (random guessing: 20%) |
| Highest model confidence | 0.562 |
| Tickets reaching the 0.85 threshold | 0 of 1,694 |

**Conclusion:** ticket type is unrelated to ticket text in this dataset, so no ticket could be auto-routed safely. Recommended next steps: audit and relabel a sample of tickets, fix the intake form and timestamp capture, then re-run the study before any automation.

## Screenshots
![Power BI dashboard](images/Dashboard.png)
![Jira backlog and sprint](images/jira.png)
![Confluence requirements page](images/confluence.png)

## Deliverables
- `requirements_document.md`: business and functional requirements, escalation logic, proposed solution design, UAT results, recommendations (also published in Confluence)
- `jira_backlog.csv`: 3 epics and 6 user stories with Given/When/Then criteria
- `Ticket_Triage_Dashboard.pbix`: Power BI dashboard
- `pbi_support_tickets.csv`: cleaned ticket table used by the dashboard (no personal data)
- `project2_analysis.py`: full analysis script

## UAT summary
| Test | Result |
|---|---|
| Highest-confidence ticket goes to human triage (score below 0.85) | Pass |
| Critical ticket is always escalated | Pass |
| Lowest-confidence ticket goes to human triage | Pass |
| Outage keyword rule escalates to a human | Not run (not in the prototype) |
| At least 30% of tickets auto-routed at 0.85 | Fail (0 of 1,694) |

## Limitations
- The dataset appears synthetic, so the results show the method, not a real business.
- A different dataset with verified labels could give different model results.
- The keyword escalation rule was specified but not tested.

## Run it
1. Download the Kaggle "Customer Support Ticket Dataset" by suraj520.
2. Upload it to Google Colab as `customer_support_tickets.csv`.
3. Run `project2_analysis.py`. It prints the results shown above.

## Author
Prahadheesh S, [LinkedIn](https://www.linkedin.com/in/prahadheesh-s-a24537251)
