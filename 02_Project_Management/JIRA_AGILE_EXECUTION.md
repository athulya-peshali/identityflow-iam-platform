# Jira Scrum Execution, Gherkin BDD Criteria & Release Governance (`v1.0.0`)

## 1. Agile Delivery & Governance Summary

| Metric | Value | Details |
| :--- | :--- | :--- |
| **Methodology** | Scrum (2-Week Sprints) | 5-Column Board: `To Do` → `Ready for Dev` → `In Progress` → `In QA / UAT` → `Done` |
| **Backlog Scope** | 3 Epics · 5 Stories · 15 Subtasks | `26` Total Story Points (`23` pts in Sprint 1 MVP; `3` pts in Sprint 2 v1.1) |
| **Sprint Velocity** | `100%` (`26 / 26` pts) | Enforced BA Definition of Ready (DoR), Dev Handover, QA Verification & UAT Sign-Off gates |
| **Production Release** | [`v1.0.0`](../RELEASE_NOTES.md) | Released December 12, 2026 |

---

## 2. Requirements Traceability Matrix (RTM)

| Req ID | Epic | Jira Story | Points | Sprint | Release | Status |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| `REQ-FR-001` | `IDFLOW-1` Joiner Onboarding | [`IDFLOW-4`](https://athulyapeshali2020.atlassian.net/browse/IDFLOW-4) Auto-create identity & assign base RBAC role | 5 | Sprint 1 | `v1.0.0` | Done |
| `REQ-FR-002` | `IDFLOW-1` Joiner Onboarding | [`IDFLOW-5`](https://athulyapeshali2020.atlassian.net/browse/IDFLOW-5) Provision day-one SaaS apps (Email, Slack, GitHub) | 5 | Sprint 1 | `v1.0.0` | Done |
| `REQ-FR-003` | `IDFLOW-2` Role Transfers | [`IDFLOW-6`](https://athulyapeshali2020.atlassian.net/browse/IDFLOW-6) Update RBAC & revoke prior access (<5 min SLA) | 8 | Sprint 1 | `v1.0.0` | Done |
| `REQ-FR-004` | `IDFLOW-2` Role Transfers | [`IDFLOW-7`](https://athulyapeshali2020.atlassian.net/browse/IDFLOW-7) Self-service elevated access & manager approval | 3 | Sprint 2 | `v1.0.0` | Done |
| `REQ-FR-005` | `IDFLOW-3` Offboarding & Audit | [`IDFLOW-8`](https://athulyapeshali2020.atlassian.net/browse/IDFLOW-8) Suspend account & revoke SSO tokens (<60s SLA) | 5 | Sprint 1 | `v1.0.0` | Done |

---

## 3. Gherkin BDD Acceptance Criteria

### `IDFLOW-4` (`REQ-FR-001`) — Automated New-Hire Identity Creation
```gherkin
Feature: Automated New-Hire Identity Creation

  Scenario: Valid HR hire webhook payload creates identity and assigns base RBAC role
    Given an HR webhook payload arrives with status "Hired" and valid Employee ID, Department, Job Title, and Start Date
    When IdentityFlow processes the onboarding event
    Then a unique corporate email address is generated
    And the default base RBAC role mapped to the employee's Department is assigned
    And an "Active" provisioning event is recorded in the compliance audit log

  Scenario: Missing mandatory Department attribute halts provisioning for HR review
    Given an HR webhook payload arrives with status "Hired" and a null or empty Department field
    When IdentityFlow validates the onboarding payload
    Then account creation is halted
    And the record is flagged as "Pending HR Review"
    And an alert notification is triggered in the HR Operations exception queue
```

### `IDFLOW-5` (`REQ-FR-002`) — Scheduled Day-One SaaS Bundle Provisioning
```gherkin
Feature: Scheduled Day-One SaaS Bundle Provisioning

  Scenario: Active hire receives department SaaS bundle at 06:00 AM on Start Date
    Given a user identity exists with status "Active" and a scheduled Start Date of today
    When the 06:00 AM automated provisioning job executes
    Then Corporate Email, Slack workspace, and GitHub organization accounts are provisioned per RBAC mapping
    And a welcome email with secure credential activation instructions is dispatched to the employee's personal email
```

### `IDFLOW-6` (`REQ-FR-003`) — Automated Role Transfer Access Delta & Revocation
```gherkin
Feature: Automated Role Transfer Access Delta & Revocation

  Scenario: Transferring from Finance to Engineering revokes prior access within 5 minutes
    Given an active employee holds the "Finance-Analyst" RBAC role with access to Finance-restricted applications
    When an HR role transfer event updates the employee's role to "Software-Engineer"
    Then all Finance-restricted application entitlements are revoked within 5 minutes
    And standard Engineering tools and repositories are provisioned
    And separate immutable audit log entries record both the revoked and newly granted permissions
```

### `IDFLOW-7` (`REQ-FR-004`) — Self-Service Elevated Access Request & Manager Approval
```gherkin
Feature: Self-Service Elevated Access Request & Manager Approval

  Scenario: Direct manager approves restricted production database access with 30-day TTL
    Given an employee submits a self-service request for a restricted production database role with a business justification
    When the employee's direct manager approves the request in the approval queue
    Then IdentityFlow grants the requested RBAC entitlement with an automatic 30-day expiration timestamp
    And the approver ID, business justification, and expiration timestamp are logged in the audit trail
```

### `IDFLOW-8` (`REQ-FR-005`) — Immediate Termination Suspension & Session Revocation
```gherkin
Feature: Immediate Termination Suspension & Session Revocation

  Scenario: HR termination event suspends account within 60 seconds and transfers file ownership
    Given an active employee holds valid SSO sessions across Corporate Email, Slack, and GitHub
    When IdentityFlow receives an HR status update of "Terminated"
    Then the user identity status transitions to "Suspended" within 60 seconds
    And all active OAuth tokens and SSO sessions across Email, Slack, and GitHub are invalidated
    And ownership of corporate cloud drive files is transferred to the employee's reporting manager
    And the termination timestamp, token revocation status, and file handover are logged in the compliance audit trail
```

---

## 4. Jira Agile Execution Evidence

### Full Epic, User Story & Subtask Hierarchy (`26` Story Points)
![Jira Epic and Subtask Hierarchy](images/01-jira-hierarchy-list.png)

### Project Summary & `100%` Epic Completion
![Jira Project Summary](images/02-jira-project-summary.png)

### Live 5-Column Scrum Board & Stage-Gate Workflow
![Jira Active Sprint Board](images/03-jira-active-sprint-board.png)

### Published `v1.0.0` Release in Jira
![Jira v1.0.0 Release](images/04-jira-v1-release.png)
