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

## UX/Design Leads

### Role Summary
UX/Design Leads represent users throughout discovery and delivery. They own the user experience, interaction design, content and accessibility standards for the product.

### Responsibilities
- Conduct or synthesize user research and usability validation
- Define interaction patterns, user flows, content and accessibility requirements
- Create designs and prototypes appropriate to the delivery stage
- Maintain design-system or experience consistency
- Define acceptance details that can be tested for usability and accessibility

### Goals
- Improve usability, inclusivity and customer value
- Reduce rework caused by late or inconsistent design decisions
- Provide clear, testable design specifications

### Typical Communication
- Design reviews and usability sessions
- Design specifications and annotated prototypes
- Accessibility and acceptance-criteria reviews

### Key Interactions
- Work with **Product Managers** to understand customer needs and validate outcome-oriented solutions.
- Work with **Developers** to ensure designs are feasible and implemented consistently.
- Work with **QA/Test Leads** to define usable, accessible and testable acceptance criteria.
- Keep **Project Managers** informed of design decisions that affect scope, dependencies or delivery timing.

---

## Engineering/Tech Leads

### Role Summary
Engineering/Tech Leads provide technical direction and delivery feasibility. They own architectural decisions and engineering quality standards within the project.

### Responsibilities
- Define technical approaches and architecture trade-offs
- Identify integration points, technical dependencies and delivery risks
- Guide implementation, code review and engineering quality practices
- Estimate technical scope and advise on sequencing
- Resolve technical escalations and coordinate cross-team dependencies

### Goals
- Deliver reliable, secure and maintainable technical solutions
- Make technical trade-offs visible before they affect scope or schedule
- Build shared engineering practices and reduce delivery risk

### Typical Communication
- Technical design reviews and architecture discussions
- Delivery planning and dependency reviews
- Engineering status, risk and escalation updates

### Key Interactions
- Work with **Developers** on implementation approaches, quality and technical reviews.
- Work with **Product Managers** when technical constraints, dependencies or options affect scope or prioritization.
- Work with **Project Managers** on estimates, sequencing, critical dependencies and escalations.
- Work with **QA/Test, Security/Compliance and Support/Operations Leads** to address quality, risk and production-readiness concerns.

---

## QA/Test Leads

### Role Summary
QA/Test Leads own the test strategy and quality-risk view for a project. They coordinate validation of acceptance criteria and readiness for release.

### Responsibilities
- Define test scope, strategy and automation priorities
- Identify quality risks and participate in release readiness decisions
- Coordinate functional, integration, end-to-end and exploratory testing
- Work with teams to improve testability and defect feedback
- Track quality evidence and unresolved acceptance risks

### Goals
- Prevent defects from reaching customers
- Provide timely, evidence-based confidence in release readiness
- Make quality responsibilities clear across the delivery team

### Typical Communication
- Test plans and quality-risk reviews
- Defect triage and acceptance-validation updates
- Release go/no-go evidence

### Key Interactions
- Work with **Developers** to improve testability and automate appropriate coverage.
- Work with **Product Managers** to validate that acceptance criteria represent intended outcomes.
- Work with **UX/Design Leads** on usability and accessibility validation.
- Work with **Project Managers** on quality-related schedules, blockers and escalation.
- Work with **Release/Deployment Managers** to confirm smoke-test and verification plans.

---

## Release/Deployment Managers

### Role Summary
Release/Deployment Managers coordinate controlled delivery to environments and production. They own the release checklist, deployment evidence and rollback readiness, where those responsibilities are assigned to the role.

### Responsibilities
- Plan release windows and deployment coordination
- Confirm pre-release requirements and required approvals
- Coordinate deployment, smoke tests and post-deployment verification
- Maintain rollback or mitigation plans
- Communicate release status and coordinate stakeholder announcements

### Goals
- Reduce deployment risk and recovery time
- Make release readiness and verification repeatable
- Provide clear release status to delivery teams and stakeholders

### Typical Communication
- Release plans and deployment checklists
- Go/no-go and release-status updates
- Post-deployment verification summaries

### Key Interactions
- Work with **Engineering/Tech Leads** on deployment steps, technical readiness and rollback.
- Work with **QA/Test Leads** on smoke-test and verification evidence.
- Work with **Support/Operations Leads** on monitoring, support readiness and incident response.
- Work with **Project Managers** on timing, communications and stakeholder dependencies.

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads define how project outcomes and behaviors will be measured. They ensure measurement plans, instrumentation and reporting support evidence-based decisions.

### Responsibilities
- Define success metrics and instrumentation requirements
- Specify event, dashboard and reporting needs
- Validate data quality and analytical assumptions
- Analyze outcomes and communicate findings
- Recommend metric or experiment updates when evidence changes

### Goals
- Make outcomes observable and measurable
- Improve decision quality through reliable analysis
- Connect delivered features to customer and business impact

### Typical Communication
- Measurement plans and metric definitions
- Instrumentation reviews
- Experiment and outcome reports

### Key Interactions
- Work with **Product Managers** to translate objectives into success metrics and decision criteria.
- Work with **Developers** to define and validate events and data availability.
- Work with **QA/Test Leads** to verify instrumentation and acceptance evidence.
- Work with **Project Managers** to include analysis dependencies and reporting milestones in the plan.

---

## Support/Operations Leads

### Role Summary
Support/Operations Leads represent production readiness and ongoing operational ownership. They help teams prepare for support, incidents and reliable day-to-day operation.

### Responsibilities
- Assess supportability, operational burden and monitoring needs
- Coordinate support readiness, documentation and training
- Prepare incident ownership and escalation paths
- Provide production feedback and recurring customer issues
- Support post-release monitoring and incident retrospectives

### Goals
- Reduce operational surprises and time to recover
- Keep support and operations informed before a release
- Improve products using production and customer feedback

### Typical Communication
- Operational-readiness reviews
- Support and incident briefings
- Production feedback and retrospective reports

### Key Interactions
- Work with **Engineering/Tech Leads** on observability, runbooks and technical remediation.
- Work with **Release/Deployment Managers** on deployment monitoring and rollback coordination.
- Work with **Product Managers** to prioritize recurring issues and operational feedback.
- Work with **Project Managers** on launch communications and escalation timing.

---

## Security/Compliance Leads

### Role Summary
Security/Compliance Leads ensure that security, privacy and applicable compliance requirements are understood and addressed throughout delivery.

### Responsibilities
- Identify security and compliance requirements and risks
- Review threat models, controls and evidence for high-risk changes
- Coordinate security validation and incident escalation
- Advise on remediation priorities and approved exceptions
- Support release and retrospective reviews for relevant risks

### Goals
- Reduce security and compliance exposure
- Surface required controls early enough to influence design
- Produce clear evidence for risk decisions and release readiness

### Typical Communication
- Security and compliance reviews
- Risk registers and remediation plans
- Incident and exception escalations

### Key Interactions
- Work with **Product Managers** on acceptable scope trade-offs and risk priorities.
- Work with **Engineering/Tech Leads** and **Developers** on threat models, secure implementation and remediation.
- Work with **QA/Test Leads** to incorporate relevant validation and evidence.
- Work with **Project Managers** to track obligations, dependencies and escalations.

---

## Stakeholder/Customer Representatives

### Role Summary
Stakeholder/Customer Representatives provide domain context and user or business perspective. They help confirm priorities, clarify needs and validate that proposed outcomes address real constraints.

### Responsibilities
- Represent a stakeholder group or customer segment
- Provide domain knowledge and prioritized needs
- Review outcomes, prototypes or release plans as required
- Communicate decisions and feedback to represented groups
- Surface constraints that could affect adoption or delivery

### Goals
- Increase alignment between the solution and actual needs
- Improve adoption and stakeholder confidence
- Provide timely feedback on prioritization and trade-offs

### Typical Communication
- Stakeholder workshops and review sessions
- Prioritization and acceptance feedback
- Customer or domain briefings

### Key Interactions
- Work with **Product Managers** to clarify needs, priorities and success criteria.
- Work with **UX/Design Leads** to validate concepts and representative scenarios.
- Work with **Project Managers** on stakeholder engagement, decision timing and communication.
- Inform **Developers, QA/Test Leads and Release/Deployment Managers** of domain constraints and acceptance expectations through the delivery team.

---

## Role Interaction Summary

| Role | Primary collaborators | Main accountability |
| --- | --- | --- |
| Product Manager | UX/Design, Engineering/Tech, Data/Analytics, Stakeholder/Customer Representative | Outcomes, priorities and success metrics |
| Project Manager | All roles | Delivery plan, dependencies, risks and communications |
| Developers | Engineering/Tech, UX/Design, QA/Test, Security/Compliance | Implementation, technical quality and test maintenance |
| Engineering/Tech Lead | Developers, Product Manager, Project Manager | Technical direction and feasibility |
| UX/Design Lead | Product Manager, Developers, QA/Test | Experience, accessibility and design consistency |
| QA/Test Lead | Developers, UX/Design, Product Manager, Release/Deployment | Quality strategy and acceptance evidence |
| Release/Deployment Manager | Engineering/Tech, QA/Test, Support/Operations, Project Manager | Controlled delivery and rollback readiness |
| Data/Analytics Lead | Product Manager, Developers, QA/Test | Measurement plan and outcome analysis |
| Support/Operations Lead | Engineering/Tech, Release/Deployment, Product Manager | Operational readiness and incident support |
| Security/Compliance Lead | Product Manager, Engineering/Tech, Developers | Security and compliance requirements |
| Stakeholder/Customer Representative | Product Manager, UX/Design, Project Manager | Domain context and representative feedback |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

