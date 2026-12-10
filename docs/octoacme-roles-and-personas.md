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

## Scrum Master / Delivery Facilitator

### Role Summary
Scrum Masters or Delivery Facilitators improve team flow, facilitate delivery ceremonies, and help the team resolve impediments. This role complements delivery planning owned by the Project Manager.

### Responsibilities
- Facilitate standups, sprint planning, retrospectives, and other agreed ceremonies
- Coach the team on iterative delivery and remove team-level blockers
- Make work-flow and cycle-time patterns visible
- Coordinate with the Project Manager on dependencies, risks, and escalations

### Goals
- Reduce avoidable delivery friction
- Improve predictability and team self-management
- Turn delivery impediments into actionable improvements

### Typical Communication
- Daily team standups and planning sessions
- Flow metrics and impediment updates
- Handoffs to the Project Manager for cross-team or sponsor-level escalation

### Interactions with Existing Roles
- Partners with **Developers** and **QA/Testing** to keep work moving and acceptance criteria clear.
- Works with the **Project Manager** on schedule and cross-team dependencies while retaining team-facilitation responsibilities.
- Supports the **Product Manager** by making scope and priority changes visible to the delivery team.

---

## UX/Design Lead

### Role Summary
UX/Design Leads shape usable, accessible solutions and represent customer needs throughout discovery and delivery.

### Responsibilities
- Lead user research, experience mapping, interaction design, and usability validation
- Define design requirements and communicate design decisions
- Review implementations for visual, accessibility, and experience consistency
- Identify and communicate UX risks and trade-offs

### Goals
- Improve customer usability and accessibility
- Reduce rework through early design alignment
- Keep product decisions grounded in customer evidence

### Typical Communication
- Design reviews and user research sessions
- Annotated designs, prototypes, and acceptance notes
- Collaboration with stakeholders on validated needs and constraints

### Interactions with Existing Roles
- Partners with the **Product Manager** to translate customer and product needs into design options.
- Works with **Developers** on feasibility, component behavior, and implementation handoff.
- Collaborates with **QA/Testing** to include usability and accessibility checks in acceptance criteria.
- Presents validated customer insights to **Project Managers** and stakeholders for planning decisions.

---

## DevOps / Platform Engineer

### Role Summary
DevOps/Platform Engineers provide the automation, environments, and operational foundations that enable reliable delivery.

### Responsibilities
- Maintain CI/CD pipelines, build systems, environments, and infrastructure automation
- Improve deployment reliability, observability, and recovery capabilities
- Define operational readiness requirements and support platform changes
- Advise teams on technical dependencies and infrastructure risks

### Goals
- Make delivery repeatable and observable
- Reduce deployment lead time and recovery time
- Improve reliability, scalability, and operational safety

### Typical Communication
- Pipeline and environment status
- Technical design and operational readiness reviews
- Release coordination and incident follow-up

### Interactions with Existing Roles
- Supports **Developers** by providing toolchains and enabling reliable integration and deployment.
- Works with **QA/Testing** to provision test environments and integrate automated checks.
- Partners with the **Project Manager** and Release Manager on deployment windows and operational risks.
- Coordinates with the **Security Lead** on secure infrastructure, secrets, and compliance controls.

---

## Security Lead

### Role Summary
Security Leads establish practical security expectations and help the team identify, prioritize, and remediate risks.

### Responsibilities
- Define applicable security and compliance requirements
- Perform or coordinate threat modeling and security reviews
- Advise on secure design, implementation, dependencies, and incident response
- Validate remediation and escalate unacceptable risk

### Goals
- Prevent avoidable security and compliance issues
- Make security risks visible and actionable
- Improve secure-by-default delivery practices

### Typical Communication
- Threat-model and security review findings
- Risk recommendations and remediation status
- Security incident escalation and follow-up

### Interactions with Existing Roles
- Advises the **Product Manager** and **Project Manager** on risk trade-offs, compliance needs, and delivery impact.
- Works with **Developers** and DevOps/Platform Engineers on secure implementation and infrastructure controls.
- Partners with **QA/Testing** to incorporate security tests and verification into the Definition of Done.
- Escalates material risks through the **Project Manager** and established sponsor or security incident channels.

---

## Release Manager / Release Coordinator

### Role Summary
Release Managers coordinate release readiness, approvals, communications, and post-release verification across the delivery lifecycle.

### Responsibilities
- Maintain the release plan and coordinate required approvals
- Confirm CI, security, testing, rollback, and communication readiness
- Coordinate deployment execution and post-release verification
- Capture release issues and ensure follow-up actions are owned

### Goals
- Make releases predictable and reversible
- Ensure stakeholders receive accurate release information
- Minimize service disruption and release gaps

### Typical Communication
- Release readiness checklists and go/no-go decisions
- Deployment windows and status updates
- Rollback and post-release incident coordination

### Interactions with Existing Roles
- Partners with the **Project Manager** on schedule, stakeholder timing, and unresolved dependencies.
- Works with **Developers** and DevOps/Platform Engineers on deployment steps, rollback plans, and verification.
- Depends on **QA/Testing** and the **Security Lead** for evidence that acceptance and security criteria are satisfied.
- Coordinates announcements with Support/Customer Success and relevant stakeholders.

---

## Support / Customer Success Lead

### Role Summary
Support/Customer Success Leads represent operational readiness and customer feedback, helping teams address real user outcomes after and before release.

### Responsibilities
- Gather and summarize customer needs, feedback, and recurring issues
- Prepare support documentation, training, and escalation routes
- Validate that releases do not introduce avoidable support burdens
- Feed post-release findings into backlog prioritization

### Goals
- Improve customer adoption and satisfaction
- Reduce unresolved and recurring customer issues
- Ensure the team understands operational and support impacts

### Typical Communication
- Customer feedback summaries and support trend reviews
- Release readiness and support enablement updates
- Escalations for critical customer-impacting issues

### Interactions with Existing Roles
- Partners with the **Product Manager** to prioritize customer pain points and validate product outcomes.
- Provides feedback to **Developers** and **UX/Design** on confusing behavior or frequently reported issues.
- Works with **QA/Testing** on reproducibility and acceptance of customer-facing fixes.
- Coordinates release timing and stakeholder messages with the **Project Manager** and Release Manager.

---

## Data/Analytics Lead

### Role Summary
Data/Analytics Leads define measurement approaches, validate success metrics, and turn project outcomes into evidence for decisions.

### Responsibilities
- Define metrics, baselines, instrumentation requirements, and measurement plans
- Analyze experiments, usage, and delivery outcomes
- Identify data quality gaps and reporting limitations
- Communicate findings and recommended next steps

### Goals
- Make success measurable and comparable
- Improve evidence quality for prioritization and go/no-go decisions
- Reduce disagreement caused by ambiguous or unavailable data

### Typical Communication
- Measurement plans and dashboard reviews
- Experiment and outcome analyses
- Findings for planning, release, and retrospective sessions

### Interactions with Existing Roles
- Partners with the **Product Manager** to translate goals and hypotheses into measurable success criteria.
- Works with **Developers** and DevOps/Platform Engineers to instrument and collect reliable data.
- Reviews acceptance and quality evidence with **QA/Testing**.
- Shares outcomes and uncertainties with the **Project Manager** and stakeholders to inform future decisions.

---

## Stakeholder / Sponsor Representative

### Role Summary
Stakeholder/Sponsor Representatives provide strategic direction, confirm priority and approvals, and help resolve high-impact trade-offs.

### Responsibilities
- Define or endorse business objectives and constraints
- Approve scope, funding, major milestones, or exceptions as required
- Resolve escalated priority and cross-organizational conflicts
- Review outcomes and provide timely decisions

### Goals
- Keep delivery aligned with organizational strategy
- Remove high-impact blockers requiring authority or funding
- Ensure sponsors and affected stakeholders share a clear view of outcomes

### Typical Communication
- Milestone reviews and stakeholder briefings
- Decision requests and escalation summaries
- Acceptance of major changes or release readiness decisions

### Interactions with Existing Roles
- Works with the **Project Manager** on timelines, risks, approvals, and escalations.
- Aligns with the **Product Manager** on outcomes, prioritization, and value trade-offs.
- Receives delivery evidence and analysis from **Developers**, **QA/Testing**, and the Data/Analytics Lead.
- Engages other stakeholders as needed to resolve cross-team dependencies and provide organizational support.

---

## Role Selection Guidance

The roles above may be held by one person or shared across a team. Select and assign them based on project risk, scale, regulatory needs, customer exposure, and team boundaries. Core delivery ownership should remain with the Developer, Product Manager, and Project Manager roles, while specialist personas should be included whenever their decisions, evidence, or approvals affect delivery outcomes.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

