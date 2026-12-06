# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. A person may perform multiple roles on a smaller team, but each responsibility should have a clearly named owner.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with the Project Manager and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness and deployment activities so changes can be delivered safely, verified, and communicated.

### Responsibilities
- Coordinate release scope, readiness checks, and deployment windows
- Confirm acceptance criteria, CI, security scans, release notes, smoke tests, and rollback plans are accounted for
- Track release blockers and coordinate mitigation or escalation
- Organize post-deployment verification and capture release follow-up actions

### Goals
- Make releases predictable and observable
- Reduce deployment risk and improve recovery readiness
- Ensure affected teams and stakeholders understand release timing and impact

### Typical Communication
- Release readiness checklists and deployment plans
- Coordination with delivery teams before and during release windows
- Release announcements and post-deployment updates

### Interactions with Existing Roles
- Works with the Project Manager to align release dates, dependencies, risks, and stakeholder communications.
- Coordinates with Developers and QA/Testing to confirm that implementation, acceptance criteria, and smoke tests are ready.
- Partners with the DevOps / Platform Engineer on deployment pipelines, environments, monitoring, and rollback procedures.
- Shares release timing, changes, and known issues with the Customer/Support Liaison and relevant Stakeholders.

---

## UX / Design Leads

### Role Summary
UX / Design Leads guide user-centered design, interaction patterns, and usability validation so that delivered work meets user needs and product goals.

### Responsibilities
- Develop and communicate user flows, interaction patterns, and design guidance
- Identify usability needs and incorporate feedback from research or testing
- Define design-related acceptance criteria and review implemented experiences
- Raise accessibility and usability risks early

### Goals
- Deliver clear, accessible, and consistent user experiences
- Reduce rework by resolving design questions early
- Ensure the solution addresses user needs as well as product requirements

### Typical Communication
- Design specifications, prototypes, and review notes
- Design and product reviews
- Usability findings and feedback summaries

### Interactions with Existing Roles
- Partners with Product Managers to connect user needs, product outcomes, and acceptance criteria.
- Collaborates with Developers on feasibility, implementation details, and design trade-offs.
- Works with QA/Testing to include usability and experience expectations in validation.
- Shares research findings and design decisions with the Project Manager and relevant Stakeholders.

---

## Security Leads

### Role Summary
Security Leads help teams identify and manage security requirements and risks throughout design, implementation, testing, and release.

### Responsibilities
- Identify security requirements and review relevant threats and vulnerabilities
- Advise teams on secure design and implementation practices
- Help prioritize and track remediation of security findings
- Support security incident response and escalation through the appropriate runbook

### Goals
- Reduce security risk before release
- Make security requirements and ownership clear
- Help teams address findings in a timely and traceable way

### Typical Communication
- Threat and risk reviews
- Security findings and remediation tracking
- Security guidance in design reviews, code reviews, or incident channels

### Interactions with Existing Roles
- Works with Developers on secure implementation and remediation of findings.
- Coordinates with QA/Testing on security-related validation and test coverage.
- Partners with the Project Manager to record security risks, owners, mitigations, and escalation needs.
- Advises Product Managers and relevant Stakeholders when security considerations affect scope, release readiness, or customer commitments.

---

## Data / Analytics Roles

### Role Summary
Data / Analytics roles define and validate product measurement so teams can understand adoption, outcomes, and opportunities for improvement.

### Responsibilities
- Translate product success criteria into measurable indicators
- Define instrumentation and data-quality requirements
- Analyze usage and outcome data and communicate findings
- Identify limitations or uncertainty in data and recommend follow-up measurement

### Goals
- Make product decisions more evidence-informed
- Ensure success metrics are measurable and interpretable
- Help teams understand whether changes achieve their intended outcomes

### Typical Communication
- Metric definitions and instrumentation requirements
- Dashboards and analysis summaries
- Results shared during product reviews and retrospectives

### Interactions with Existing Roles
- Partners with Product Managers to define success measures and interpret results against product goals.
- Collaborates with Developers on instrumentation and telemetry implementation.
- Works with QA/Testing to validate that tracking behaves as expected.
- Shares findings and data limitations with the Project Manager and relevant Stakeholders to inform decisions and next steps.

---

## DevOps / Platform Engineers

### Role Summary
DevOps / Platform Engineers provide and maintain the delivery platforms, environments, automation, and operational signals teams need to build and release software reliably.

### Responsibilities
- Maintain CI/CD pipelines, development and test environments, and deployment tooling
- Improve platform reliability, observability, and developer workflows
- Support operational readiness, monitoring, and recovery procedures
- Identify and communicate platform risks, constraints, and dependencies

### Goals
- Enable safe, repeatable, and efficient delivery
- Improve system reliability and operational visibility
- Reduce friction for Developers and QA/Testing

### Typical Communication
- Pipeline and environment documentation
- Deployment and operational dashboards
- Incident, reliability, and infrastructure updates

### Interactions with Existing Roles
- Works with Developers to support build pipelines, tooling, and application observability.
- Coordinates with QA/Testing to provide and maintain suitable test environments.
- Partners with the Release Manager on deployment automation, monitoring, and rollback readiness.
- Works with the Project Manager to surface platform dependencies, risks, and delivery constraints.

---

## Customer / Support Liaisons

### Role Summary
Customer / Support Liaisons bring customer feedback and support needs into project decisions and help prepare support teams for changes.

### Responsibilities
- Summarize customer feedback, recurring issues, and operational impact
- Identify support readiness needs, including known issues and customer-facing guidance
- Help coordinate communication of relevant product changes
- Bring reported problems to the appropriate product and delivery teams with useful context

### Goals
- Ensure customer and support perspectives inform prioritization and release planning
- Improve support readiness and clarity around product changes
- Help teams identify and address customer-impacting issues

### Typical Communication
- Customer feedback summaries and support trends
- Known-issue and release communication
- Issue reports and escalation updates

### Interactions with Existing Roles
- Works with Product Managers to share customer needs and inform prioritization.
- Coordinates with the Project Manager on stakeholder communication and support readiness.
- Partners with Developers and QA/Testing to provide context, reproduce reported issues, and verify fixes.
- Shares relevant release information and known issues with support teams and affected Stakeholders.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- On smaller teams, one person may perform multiple roles; document the role owner for each responsibility to preserve clear accountability.
