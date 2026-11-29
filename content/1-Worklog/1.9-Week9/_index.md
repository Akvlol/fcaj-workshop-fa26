---
title: "Week 9 Worklog"
date: 2026-11-13
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Complete the business functionalities for the Inventory and Reception user groups.
* Develop mechanisms for inventory reconciliation and recording ingredient losses.
* Complete the system's activity logging mechanism.
* Implement financial and audit dashboards for administrators.

### Tasks completed this week:

| Day | Tasks | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| 2 | - Implement Lambda functions, DynamoDB tables, and API Gateway methods for the Inventory user group workflow | 09/11/2026 | 09/11/2026 | |
| 3 | - Modify and implement business logic to allow corrections to the most recent purchase receipt when errors occur <br> - Review and update the system to ensure that all business operations are recorded in audit logs | 10/11/2026 | 10/11/2026 | |
| 4 | Implement additional functionalities for the Reception user group: <br> + Close table sessions <br> + Generate payment bills <br> + Record abnormal billing cases (unpaid bills, orders that have not yet been confirmed by Kitchen staff, etc.) | 11/11/2026 | 11/11/2026 | |
| 5 | - Implement the following functionalities: <br> + Perform end-of-day ingredient inventory reconciliation <br> + Calculate the actual monetary value of ingredient losses, if any | 12/11/2026 | 12/11/2026 | |
| 6 | - Develop dashboard Lambda functions (Finance and Audit) that allow administrators to monitor revenue, expenses, and audit logs | 13/11/2026 | 13/11/2026 | |

### Week 9 Achievements:

* Implemented ingredient purchasing and inventory management functionalities, including corrections to the most recent purchase receipt.
* Completed the activity logging mechanism across business processes.
* Implemented table session closure, bill generation, and abnormal billing case recording.
* Developed end-of-day inventory reconciliation and ingredient loss valuation functionalities.
* Implemented dashboards that allow administrators to monitor revenue, expenses, and audit logs.
* Completed most of the system's core business functionalities.