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
Release Managers coordinate release readiness, deployment activities, approvals, rollback decisions, and stakeholder communications. They provide a clear owner for the transition from completed work to a controlled production release.

### Responsibilities
- Define and track release readiness and deployment criteria
- Coordinate deployment windows, approvals, and rollback plans
- Work with engineering and operations teams to validate release artifacts
- Communicate release status, known issues, and planned changes
- Coordinate post-release verification and follow-up actions

### Goals
- Deliver releases with minimal operational disruption
- Make go/no-go decisions with complete, timely information
- Ensure rollback and stakeholder communication plans are ready

### Typical Communication
- Release planning and readiness reviews
- Deployment coordination and status updates
- Release notes and stakeholder announcements

### Interactions with Existing Roles
- Align release scope and timing with Product Managers and Project Managers
- Validate implementation and test readiness with Developers and QA/Testing
- Coordinate operational risks and deployment execution with DevOps/SRE and Security Leads

---

## Scrum Masters / Delivery Leads

### Role Summary
Scrum Masters or Delivery Leads improve delivery flow, facilitate team ceremonies, remove team-level impediments, and help the team maintain healthy delivery practices.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives
- Identify and remove delivery impediments
- Coach the team on incremental delivery and Definition of Done
- Surface dependencies and delivery risks early
- Help teams maintain sustainable pace and continuous improvement

### Goals
- Increase team flow and predictability
- Reduce avoidable blockers and process waste
- Improve collaboration and team accountability

### Typical Communication
- Daily team ceremonies and delivery planning
- Impediment and dependency discussions
- Retrospective action-item follow-up

### Interactions with Existing Roles
- Coordinate cross-team dependencies and escalations with Project Managers
- Help Developers and QA/Testing refine commitments and unblock work
- Partner with Product Managers to keep priorities clear and ceremonies decision-oriented

---

## UX Designers / User Researchers

### Role Summary
UX Designers and User Researchers represent customer needs and usability evidence throughout discovery, delivery, and validation.

### Responsibilities
- Conduct or synthesize user research
- Design user flows, interfaces, and prototypes
- Translate customer insights into design requirements and acceptance criteria
- Review implementations for usability and accessibility
- Measure and communicate the usability impact of delivered solutions

### Goals
- Improve customer usefulness and ease of use
- Reduce costly rework through early validation
- Incorporate customer evidence into product decisions

### Typical Communication
- Discovery workshops and design critiques
- Research findings and usability reports
- Design reviews with engineering and Product Managers

### Interactions with Existing Roles
- Define problem context and success criteria with Product Managers
- Work with Developers on feasible, testable designs
- Collaborate with QA/Testing on usability and accessibility acceptance
- Share customer risks and outcomes with Project Managers and Stakeholders

---

## DevOps / SRE

### Role Summary
DevOps and Site Reliability Engineering roles own CI/CD, observability, reliability standards, operational readiness, and incident follow-up.

### Responsibilities
- Operate and improve build and deployment pipelines
- Define monitoring, alerting, and reliability expectations
- Prepare environments and operational runbooks
- Support incident response and root-cause follow-up
- Advise teams on scalability and operational tradeoffs

### Goals
- Improve deployment speed and reliability
- Increase visibility into system health
- Reduce incident frequency and recovery time

### Typical Communication
- Architecture and operational readiness reviews
- Deployment and incident coordination
- Reliability metrics and post-incident updates

### Interactions with Existing Roles
- Help Developers make services deployable and observable
- Coordinate environment, smoke-test, and reliability needs with QA/Testing
- Provide operational risk input to Project Managers and Release Managers
- Partner with Security Leads on secure deployment and incident response

---

## Security Leads

### Role Summary
Security Leads establish security requirements, review significant risks, coordinate security findings and incident response, and advise teams on secure delivery practices.

### Responsibilities
- Define applicable security requirements and controls
- Review threats, vulnerabilities, and mitigations
- Coordinate security findings and remediation priorities
- Support security incident response and compliance activities
- Promote secure design and development practices

### Goals
- Reduce security risk in delivered solutions
- Improve the speed and quality of remediation
- Make security tradeoffs explicit for decision-makers

### Typical Communication
- Threat and security design reviews
- Vulnerability triage and remediation updates
- Security incident communications

### Interactions with Existing Roles
- Guide Developers and DevOps/SRE on secure implementation and remediation
- Support QA/Testing with security validation expectations
- Advise Product Managers on acceptable risk and Project Managers on remediation schedules
- Coordinate release controls with Release Managers

---

## Data / Analytics Leads

### Role Summary
Data and Analytics Leads define success measures, instrumentation, dashboards, experimentation, and evidence for prioritization and release decisions.

### Responsibilities
- Define metrics and measurement plans
- Specify analytics events and data quality requirements
- Build or maintain dashboards and experiment analysis
- Interpret product and delivery outcomes
- Recommend metric changes and follow-up analysis

### Goals
- Make project outcomes measurable
- Improve evidence quality for prioritization and iteration
- Detect unexpected customer or operational impacts

### Typical Communication
- Success-metrics planning and review
- Dashboard and experiment updates
- Data-quality and interpretation discussions

### Interactions with Existing Roles
- Define measurable outcomes with Product Managers
- Coordinate instrumentation with Developers and DevOps/SRE
- Support Project Managers and Stakeholders with clear progress and outcome reporting
- Help QA/Testing validate critical events and reporting behavior

---

## Support / Customer Success

### Role Summary
Support and Customer Success roles represent customer impact, surface recurring issues, validate operational readiness, and communicate known issues or releases to customers and internal stakeholders.

### Responsibilities
- Collect and summarize recurring customer feedback and incidents
- Validate readiness for customer-facing releases
- Maintain known-issue and support-impact communications
- Coordinate customer-facing incident updates
- Feed validated customer needs and patterns into prioritization

### Goals
- Improve customer experience and communication
- Reduce surprise operational impacts
- Accelerate feedback from customers to delivery teams

### Typical Communication
- Release readiness and support-readiness reviews
- Incident and known-issue updates
- Customer feedback summaries and escalation reports

### Interactions with Existing Roles
- Share customer patterns and needs with Product Managers
- Coordinate defects and incident follow-up with Developers and DevOps/SRE
- Align timing and stakeholder communications with Project Managers and Release Managers
- Help QA/Testing understand high-impact real-world scenarios

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

