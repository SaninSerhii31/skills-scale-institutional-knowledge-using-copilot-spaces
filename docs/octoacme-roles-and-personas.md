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

## Engineering Leads / Tech Leads

### Role Summary
Engineering Leads provide technical direction, guide design decisions, and help the engineering team deliver reliable, maintainable solutions.

### Responsibilities
- Define and communicate architecture and implementation approaches
- Review technical designs and resolve significant trade-offs
- Coordinate technical risks, dependencies, and integration work
- Mentor Developers and promote engineering standards
- Support estimates and delivery planning

### Goals
- Maintain a sustainable, scalable technical direction
- Reduce implementation ambiguity and operational risk
- Improve engineering quality, consistency, and delivery speed
- Measure success through architecture review outcomes, delivery cycle time, defect trends, and resolved technical risks

### Typical Communication
- Technical design reviews and implementation planning
- Architecture decision records and risk updates
- Code review feedback and engineering team retrospectives

### Interactions with other personas
- Partner with the Product Manager on technical feasibility and delivery trade-offs.
- Work with the Project Manager to identify technical dependencies, risks, and capacity constraints.
- Collaborate with Developers on design, code reviews, testability, and implementation plans.
- Coordinate with QA, DevOps, Security, and UX on quality, operability, secure design, and usable implementation.
- Communicate technical constraints and delivery trade-offs to Stakeholders through the Product Manager and Project Manager.

---

## UX / Product Designers

### Role Summary
UX and Product Designers turn customer and business needs into clear, usable interaction designs and validate that solutions meet user needs.

### Responsibilities
- Conduct or synthesize user research and usability findings
- Create workflows, prototypes, and interaction specifications
- Define interaction requirements and accessibility expectations
- Validate designs and implementations with users and stakeholders

### Goals
- Improve usability, accessibility, and customer value
- Reduce rework caused by unclear or untested requirements
- Create consistent experiences across product capabilities
- Measure success through usability findings, accessibility checks, design approval cycles, and task completion improvements

### Typical Communication
- Research readouts and design reviews
- Prototypes, interaction specifications, and usability test reports
- Product and acceptance-criteria workshops

### Interactions with other personas
- Work with the Product Manager to frame problems and shape acceptance criteria.
- Collaborate with Developers and Engineering Leads on feasibility and implementation details.
- Partner with QA to define usability and acceptance checks.
- Coordinate with the Project Manager on design reviews and user-validation dependencies.
- Incorporate Stakeholder and customer feedback while keeping the Product Manager informed of design decisions.

---

## QA Leads / Test Managers

### Role Summary
QA Leads define the testing strategy and quality gates that demonstrate whether a product increment meets acceptance criteria and release expectations.

### Responsibilities
- Define test plans, coverage, quality gates, and release criteria
- Coordinate unit, integration, end-to-end, and manual testing
- Improve testability and defect prevention practices
- Track defects and advise teams on release readiness

### Goals
- Deliver reliable functionality with predictable quality
- Detect defects early and reduce escaped production issues
- Maintain practical, automated feedback loops
- Measure success through defect escape rate, test coverage, quality-gate outcomes, and release verification results

### Typical Communication
- Test-plan reviews and defect triage
- Quality-readiness reports and release go/no-go reviews
- Automation and regression-test results

### Interactions with other personas
- Align acceptance criteria and quality priorities with the Product Manager.
- Work with Developers and Engineering Leads on testability, test coverage, and defect resolution.
- Support the Project Manager by reporting quality risks and release status.
- Coordinate with Release Managers and DevOps on environment readiness and production verification.
- Communicate release quality expectations and findings to Stakeholders through the Product Manager and Project Manager.

---

## Business Analysts

### Role Summary
Business Analysts clarify business needs, process impacts, and requirements so teams can turn ambiguous stakeholder input into actionable work.

### Responsibilities
- Gather, analyze, and document business requirements
- Map current and future workflows and identify process impacts
- Translate stakeholder needs into clear acceptance criteria
- Resolve requirement gaps and maintain requirement traceability

### Goals
- Reduce requirement ambiguity and rework
- Ensure implemented solutions support real business processes
- Make trade-offs and stakeholder expectations explicit
- Measure success through requirement clarity, acceptance rework, traced requirements, and stakeholder approval

### Typical Communication
- Requirement workshops and process-mapping sessions
- Business rules, requirement examples, and traceability updates
- Stakeholder clarification and change-impact reports

### Interactions with other personas
- Partner with Product Managers and Stakeholders to clarify priorities and outcomes.
- Collaborate with UX on customer and process flows.
- Support Developers and QA with examples, rules, and acceptance details.
- Surface unresolved business dependencies to the Project Manager for planning and escalation.

---

## DevOps / Platform Engineers

### Role Summary
DevOps and Platform Engineers provide reliable delivery infrastructure, CI/CD automation, observability, and the platforms used to run OctoAcme services.

### Responsibilities
- Build and maintain CI/CD pipelines and deployment automation
- Operate environments, monitoring, logging, and alerting
- Improve release reliability, scalability, and recovery capabilities
- Define operational standards and supporting runbooks

### Goals
- Increase deployment frequency and reliability
- Reduce manual effort and mean time to recovery
- Make system health visible and actionable
- Measure success through deployment frequency, change failure rate, recovery time, and alert quality

### Typical Communication
- Platform and incident reviews
- CI/CD, environment, and observability status reports
- Runbooks and operational readiness assessments

### Interactions with other personas
- Partner with Developers and Engineering Leads on implementation, operability, and instrumentation.
- Coordinate with QA on test environments and release verification.
- Work with the Release Manager on deployment plans and rollback readiness.
- Communicate infrastructure constraints and operational risks to the Project Manager.
- Share operational trade-offs with the Product Manager and Stakeholders through project status and release reviews.

---

## Release Managers

### Role Summary
Release Managers coordinate release plans, approvals, communications, and readiness across delivery and operational teams.

### Responsibilities
- Maintain release calendars, plans, and go/no-go criteria
- Coordinate deployments, backups, smoke checks, and rollback plans
- Track release dependencies and outstanding approvals
- Communicate release status and coordinate stakeholder announcements

### Goals
- Deliver predictable, low-risk releases
- Ensure support and operations teams are prepared
- Document and verify every release outcome
- Measure success through release predictability, rollback frequency, smoke-test outcomes, and stakeholder readiness

### Typical Communication
- Release planning and go/no-go meetings
- Release calendars, checklists, notes, and approval records
- Launch and rollback status updates

### Interactions with other personas
- Work with Developers, Engineering Leads, QA, and DevOps on technical and quality readiness.
- Coordinate Support / Operations representatives on launch preparation and known issues.
- Use Project Manager reporting and risk processes to surface schedule or cross-team constraints.
- Communicate release decisions and outcomes to Stakeholders and the Product Manager.

---

## Support / Operations Representatives

### Role Summary
Support and Operations Representatives bring customer-impact, operational, and incident feedback into planning and delivery.

### Responsibilities
- Provide recurring issue trends and support impact to delivery teams
- Prepare support documentation and operational readiness activities
- Triage production incidents and coordinate communication
- Validate fixes and document known issues or workarounds

### Goals
- Improve customer support readiness and response quality
- Reduce repeated operational issues
- Shorten incident resolution and feedback cycles
- Measure success through ticket trends, resolution time, repeat incident rate, and support readiness checks

### Typical Communication
- Support trend reviews and incident updates
- Known-issue lists, FAQs, and operational handoff notes
- Post-incident reports and customer-impact summaries

### Interactions with other personas
- Share customer and incident trends with the Product Manager for prioritization.
- Partner with Developers and Engineering Leads to diagnose and verify fixes.
- Coordinate with the Release Manager on launch communication and support preparation.
- Support QA by sharing support scenarios and production evidence for test and defect triage.
- Escalate production-impacting concerns through the Project Manager and established incident paths.
- Provide customer-impact summaries to the Product Manager and Stakeholders.

---

## Data / Analytics Owners

### Role Summary
Data and Analytics Owners ensure project success measures are defined, instrumented, available, and interpreted consistently.

### Responsibilities
- Define metrics, data requirements, and reporting approaches
- Specify instrumentation needed for product and operational decisions
- Build or maintain dashboards and analysis plans
- Interpret results and identify follow-up experiments or improvements

### Goals
- Produce trusted evidence about customer and business outcomes
- Ensure key decisions are supported by measurable signals
- Improve observability of adoption, quality, and value
- Measure success through metric accuracy, instrumentation coverage, reporting timeliness, and evidence adoption

### Typical Communication
- Metric definitions and data-quality reviews
- Dashboards, experiment results, and outcome reports
- Instrumentation plans and milestone decision summaries

### Interactions with other personas
- Work with the Product Manager to define and maintain success metrics.
- Partner with Developers and DevOps to specify event, logging, and telemetry requirements.
- Advise QA on data-quality checks and validation.
- Provide evidence and risks to the Project Manager for milestone and stakeholder reporting.
- Clarify customer and business outcomes with the Product Manager and Stakeholders.

---

## Security Representatives

### Role Summary
Security Representatives define security expectations, review material risks, and help teams address threats throughout planning and delivery.

### Responsibilities
- Identify security requirements and applicable controls
- Review high-risk designs, dependencies, and changes
- Coordinate security testing and remediation
- Support incident response and security escalation

### Goals
- Reduce security vulnerabilities and exposure
- Make secure practices part of normal delivery
- Ensure security risks are visible and acted upon
- Measure success through remediation time, audit findings, security-test results, and risk closure

### Typical Communication
- Security design reviews and risk assessments
- Scan and penetration-test findings
- Remediation plans, exceptions, and incident escalation updates

### Interactions with other personas
- Collaborate with Engineering Leads and Developers on secure architecture and implementation.
- Work with QA on security validation and regression coverage.
- Coordinate with DevOps on secure pipelines, secrets, monitoring, and recovery controls.
- Communicate high-impact risks, approvals, and deadlines to the Product Manager and Project Manager.
- Raise material security constraints or unresolved approvals to Stakeholders through established escalation channels.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

