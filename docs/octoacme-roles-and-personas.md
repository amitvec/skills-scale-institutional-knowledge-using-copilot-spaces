# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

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
- Weekly alignment with PM and engineering leads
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
Release Managers coordinate release readiness and ensure deployments are controlled, observable, and reversible.

### Responsibilities
- Define release windows and coordinate required approvals
- Verify that acceptance criteria, tests, security scans, and release notes are complete
- Coordinate deployment and rollback plans with delivery and operations teams
- Track release status and communicate readiness, delays, and incidents

### Goals
- Deliver production changes with minimal disruption
- Make release readiness and ownership explicit
- Improve rollback speed and post-release verification

### Success Measures
- Percentage of releases meeting the agreed deployment and rollback criteria
- Production incidents or rollbacks attributable to incomplete release readiness
- Time from release decision to stakeholder notification

### Typical Communication
- Release planning and go/no-go reviews
- Deployment checklists and release notes
- Status updates during rollout and incident response

### Interactions with Existing and Specialist Roles
- With Project Managers, align schedules, dependencies, risks, and stakeholder communications.
- With Developers, confirm candidate readiness, migration steps, and rollback requirements.
- With QA Leads, validate that testing and quality gates are complete.
- With Operations/SRE teams, coordinate operational readiness and production monitoring.

---

## QA Leads

### Role Summary
QA Leads define and coordinate the quality strategy used to verify that work meets acceptance criteria and is safe to release.

### Responsibilities
- Define test approaches, quality gates, and coverage priorities
- Coordinate unit, integration, end-to-end, and manual test activities
- Lead defect triage and communicate quality risks
- Maintain test plans and traceability to acceptance criteria

### Goals
- Prevent defects from reaching production
- Provide consistent, evidence-based quality decisions
- Balance test coverage with delivery speed

### Success Measures
- Percentage of acceptance criteria covered by defined test scenarios
- Defect escape rate and defect discovery timing
- Number and age of unresolved quality-blocking defects

### Typical Communication
- Test planning and defect triage
- Quality-risk updates in delivery syncs
- Acceptance and release-readiness reviews

### Interactions with Existing and Specialist Roles
- With Product Managers, clarify acceptance criteria and validate measurable outcomes.
- With Developers, improve testability and coordinate automated and exploratory testing.
- With Project Managers, report quality risks, blockers, and schedule impacts.
- With Release Managers and Operations/SRE, contribute to pre-release and post-release verification.

---

## Technical Leads / Architects

### Role Summary
Technical Leads guide implementation choices and technical direction while helping teams manage complexity and dependencies.

### Responsibilities
- Define technical approaches and architecture principles
- Facilitate design reviews and resolve technical trade-offs
- Identify integration points, scalability concerns, and technical debt
- Coach Developers on implementation quality and maintainability

### Goals
- Create maintainable, scalable, and reliable solutions
- Make important technical decisions visible and consistent
- Reduce integration and implementation risk

### Success Measures
- Percentage of significant changes reviewed against agreed architecture principles
- Frequency and impact of integration or scalability rework
- Time to resolve technical decisions and cross-team dependencies

### Typical Communication
- Technical design documents and architecture reviews
- Developer planning and code-review discussions
- Risk and dependency updates

### Interactions with Existing and Specialist Roles
- With Product Managers, assess feasibility and the technical cost of scope or sequencing choices.
- With Developers, guide design, implementation patterns, and technical reviews.
- With Project Managers, communicate technical dependencies, estimates, and escalation needs.
- With Security Leads and Data/Analytics Leads, incorporate security and measurement requirements into design.

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or Delivery Facilitators help delivery teams improve flow, collaboration, and impediment resolution.

### Responsibilities
- Facilitate sprint, planning, and retrospective ceremonies
- Remove team-level blockers and expose cross-team dependencies
- Coach the team on process health and continuous improvement
- Protect focus while promoting transparency and psychological safety

### Goals
- Improve predictable and sustainable delivery
- Shorten feedback loops and reduce waiting
- Strengthen team ownership and learning

### Success Measures
- Sprint predictability and trend in work-in-progress
- Number and duration of unresolved team-level impediments
- Retrospective action completion rate

### Typical Communication
- Standups, planning, retrospectives, and process reviews
- Backlog-flow and impediment tracking
- Delivery-health summaries

### Interactions with Existing and Specialist Roles
- With Project Managers, coordinate external dependencies and escalations.
- With Product Managers, support backlog readiness and stakeholder priorities.
- With Developers and QA Leads, address flow, capacity, and delivery impediments.
- With stakeholders, provide delivery context while keeping the team accountable for commitments.

---

## Support / Operations / SRE Leads

### Role Summary
Support and Operations/SRE Leads represent customer impact, production readiness, observability, reliability, and incident response.

### Responsibilities
- Define operational and reliability requirements
- Prepare monitoring, alerting, capacity, and on-call processes
- Coordinate incident response and root-cause follow-up
- Identify operational risks and support long-term stability
- Triage customer-reported production issues and route them to the correct technical owner
- Communicate customer impact and known workarounds

### Goals
- Maintain reliable and observable production services
- Reduce mean time to detect and recover from incidents
- Ensure delivery work is supportable in production

### Success Measures
- Mean time to detect, acknowledge, and recover from incidents
- Percentage of customer issues routed to the correct owner within the agreed target
- Repeated incident and unresolved-support-volume trends

### Typical Communication
- Operational readiness and incident reviews
- Service-level monitoring and runbooks
- On-call and post-incident updates
- Customer-impact updates and support escalations

### Interactions with Existing and Specialist Roles
- With Developers and Technical Leads, define production constraints and remediation actions.
- With QA Leads, add operational scenarios and resilience tests to validation.
- With Release Managers, verify deployment, monitoring, rollback, and support readiness.
- With Project Managers, communicate operational risks, dependencies, and incident impacts.
- With Product Managers, prioritize customer-impacting issues and communicate feedback trends.

---

## UX / Research Leads

### Role Summary
UX and Research Leads represent customer needs and usability evidence throughout discovery and delivery.

### Responsibilities
- Lead or synthesize user research and usability studies
- Translate findings into workflows, prototypes, and design requirements
- Validate usability and accessibility with customers and stakeholders
- Maintain design decisions and research evidence

### Goals
- Improve usability and customer value
- Ensure product decisions are informed by user evidence
- Reduce costly late-stage design changes

### Success Measures
- Percentage of major flows validated with users before delivery
- Usability-test issue and task-completion trends
- Design rework discovered after acceptance or production

### Typical Communication
- Discovery interviews and usability sessions
- Design critiques and prototypes
- Research findings and recommendation summaries

### Interactions with Existing and Specialist Roles
- With Product Managers, shape problem statements, priorities, and success measures.
- With Developers and QA Leads, clarify interaction requirements and acceptance scenarios.
- With Technical Leads, assess feasibility and implementation trade-offs.
- With stakeholders and customers, communicate findings and validate proposed solutions.

---

## Security Leads

### Role Summary
Security Leads ensure security requirements, reviews, and incident responsibilities are explicit across the project lifecycle.

### Responsibilities
- Define security requirements and risk criteria
- Review high-risk designs and changes
- Coordinate security testing and remediation
- Support security incident response and escalation

### Goals
- Reduce security risk and attack surface
- Make security responsibilities clear and actionable
- Improve timely remediation of vulnerabilities

### Success Measures
- Percentage of high-risk changes reviewed before release
- Time to remediate critical and high-severity findings
- Vulnerability recurrence and security-defect escape trends

### Typical Communication
- Security design reviews and threat assessments
- Vulnerability triage and remediation plans
- Incident and escalation updates

### Interactions with Existing and Specialist Roles
- With Developers and Technical Leads, establish secure implementation patterns and remediation priorities.
- With QA Leads, identify security test scenarios and validation requirements.
- With Project Managers, communicate security risks, dependencies, and required escalations.
- With Operations/SRE Leads, coordinate security monitoring and incident response.

---

## Data / Analytics Leads

### Role Summary
Data and Analytics Leads define how project outcomes are measured and ensure teams can make decisions from reliable evidence.

### Responsibilities
- Define measurement plans and success metrics
- Validate event instrumentation and data quality
- Analyze outcomes and report findings
- Translate evidence into recommendations and follow-up actions
- Preserve the distinction between analytical findings and product decisions

### Goals
- Establish reliable outcome measurement
- Improve decision quality through data
- Identify whether delivered changes achieve intended results

### Success Measures
- Percentage of in-scope features with valid instrumentation
- Data quality or tracking-gap findings before and after release
- Completion of outcome evaluations within the agreed follow-up window

### Typical Communication
- Metrics and instrumentation plans
- Experiment and evaluation reviews
- Outcome reports and recommendations

### Interactions with Existing and Specialist Roles
- With Product Managers, refine measurement plans and interpret customer and business outcomes; the Product Manager owns outcome goals and related product decisions, while the Data/Analytics Lead owns measurement validity and analytical findings.
- With Developers and Technical Leads, define telemetry requirements and data architecture needs.
- With UX/Research Leads, combine behavioral data with qualitative findings.
- With Project Managers and stakeholders, communicate evidence, limitations, and decisions affecting next steps.

---

## Ownership Boundaries and Escalation

- Release Managers own deployment coordination and release readiness; they escalate missed gates or unresolved rollback risks to the Project Manager and Sponsor or incident owner.
- QA Leads own test strategy and quality evidence; they escalate unresolved acceptance or quality blockers to the Product Manager and Project Manager before release.
- Technical Leads own technical direction and significant design trade-offs; they escalate cross-team architecture conflicts or blocked dependencies to Project Managers and affected technical owners.
- Delivery Facilitators own team process and impediment removal; they escalate external dependencies and delivery risks to the Project Manager.
- Support/Operations/SRE Leads own production support and operational readiness; they escalate customer-impacting or security incidents through the incident runbook and notify the Project Manager and Product Manager as required.
- UX/Research Leads own user evidence and usability recommendations; they escalate unresolved customer needs or major usability risks to the Product Manager for priority decisions.
- Security Leads own security requirements and remediation priorities; they escalate exploitable or high-severity risks through the security incident runbook and notify the Sponsor or designated incident owner.
- Data/Analytics Leads own measurement validity and analytical findings; they escalate instrumentation gaps or conflicting evidence to the Product Manager and Technical Lead. Product Managers retain ownership of outcome goals and product decisions.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

