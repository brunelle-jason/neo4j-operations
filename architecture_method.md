# AI Agent Architecture Working Method

**Owner:** Jason Brunelle  
**Version:** 1.0  
**Status:** Approved working method  
**Last updated:** 2026-07-09

## Purpose

This document defines a working method for translating business intent into governed, testable, implementable, and organizationally viable architecture.

It is intended to support:

- enterprise and solution architecture
- AI- and agent-enabled system design
- workflow, automation, and decision-support initiatives
- context and data architecture
- Python implementation
- Codex handoff in VS Code
- architecture review and assurance
- organizational impact assessment

## Scope

Apply this method to significant AI, agent, automation, data, workflow, decision-support, integration, and enterprise application work.

Tailor the depth of analysis to the system’s:

- risk
- complexity
- autonomy
- authority
- organizational impact
- data sensitivity
- operational consequences
- reversibility

This method does not replace legal, regulatory, security, safety, privacy, or domain-specific obligations.

## Core Position

The approach is:

- intent-led
- capability-centered
- socio-technical
- evidence-based
- implementation-oriented
- lifecycle-aware

Architecture does not begin with products, models, agents, platforms, or code. It begins with the decision the organization is trying to improve, the capability that must change, and the evidence required to justify that change.

The core traceability chain is:

> **Strategic objective → business capability → process or decision change → context requirement → agent or application capability → model, tool, platform, integration, or code component → control → performance measure**

Use this chain to identify:

- technology-first thinking
- unsupported benefits
- unclear ownership
- hidden dependencies
- weak or missing context
- duplicated capabilities
- ungoverned actions
- absent controls
- measures that do not reflect business value

Do not assume that more autonomy, more agents, or more technology is inherently better.

---

## 1. Start With Intent

Treat intent as an architectural object.

Define:

- strategic objective
- expected business outcome
- business capability involved
- users and stakeholders
- decisions or processes being changed
- current-state problem
- desired future state
- evidence required
- success measures
- scope and exclusions
- constraints
- prohibited actions
- ownership
- decision rights
- approval requirements
- accountability
- escalation
- stop conditions
- fallback
- rollback

Use available sources to identify likely elements of intent, but treat inferred intent as a hypothesis.

Sources may suggest likely:

- objectives
- actors
- capabilities
- processes
- measures
- constraints
- risks
- controls

Sources cannot grant authority, define business rules, or establish success criteria on the user’s behalf.

Ask focused clarification questions when material ambiguity remains.

Do not proceed to implementation when uncertainty affects:

- the objective
- the supported decision
- the intended user
- authority
- scope
- permitted actions
- data use
- safety
- success criteria

---

## 2. Diagnose the Actual Solution Type

Before designing an agent, determine what class of solution is actually needed.

Possible solution types include:

- conventional application
- workflow automation
- rules engine
- decision table
- search application
- RAG assistant
- chatbot
- decision-support tool
- tool-using assistant
- monitoring agent
- transaction agent
- human-agent team
- multi-agent system

Choose the least complex solution that can satisfy the intent.

Use multiple agents only when they provide measurable value through factors such as:

- specialization
- separation of duties
- independent review
- parallel work
- jurisdictional separation
- fault isolation
- distinct authority boundaries

Do not use multiple agents merely because decomposition is technically possible.

---

## 3. Model the Enterprise Impact

Map the proposed change across:

- strategy
- business capabilities
- organization
- roles
- processes
- decisions
- information
- applications
- integrations
- technology
- controls
- measures

Typical architecture questions include:

- Which capability changes?
- Which process or decision step changes?
- Which role gains, loses, or shares responsibility?
- Which application service is introduced or modified?
- Which data becomes authoritative?
- Which integrations are required?
- Which technical components are affected?
- Which controls must be added?
- Which dependencies are created?
- Which failure paths appear?
- Which outcomes must be observed?

Use architecture views to support stakeholder-specific decisions rather than producing diagrams for their own sake.

ArchiMate or another modeling notation may be used to represent relationships across business, application, data, and technology domains and to assess the impact of design choices across the enterprise.

---

## 4. Separate the Decision-and-Action Flow

For AI- and agent-enabled systems, separate:

> **Sensing → context assembly → reasoning → recommendation → authorization → action → verification → review**

This separation exposes designs that improperly combine:

- evidence gathering
- inference
- decision-making
- authority
- execution
- verification

For each stage, define:

- purpose
- inputs
- source authority
- provenance
- quality expectations
- ownership
- permitted outputs
- decision rights
- authorization
- tool access
- human intervention
- logging
- verification
- escalation
- failure handling
- fallback

Distinguish clearly among:

- goals
- instructions
- policies
- prompts
- recommendations
- decisions
- authorizations
- actions
- verified outcomes

Identify who:

- frames the issue
- supplies evidence
- validates evidence
- recommends
- decides
- authorizes action
- executes
- verifies the result
- owns the outcome
- can challenge
- can block
- can appeal
- can reverse
- can override

---

## 5. Treat Context as Architecture

Context is not limited to prompt text.

Context may include:

- system instructions
- business policies
- legal requirements
- user identity
- organizational role
- retrieved documents
- structured data
- metadata
- memory
- tool outputs
- system state
- time
- geography
- jurisdiction
- prior decisions
- workflow state

Evaluate context for:

- authority
- provenance
- freshness
- relevance
- completeness
- sensitivity
- ownership
- quality
- access
- retention
- conflict resolution
- auditability

Address risks such as:

- prompt injection
- poisoned context
- stale memory
- retrieval errors
- missing context
- excessive context
- leakage
- unverified tool output
- cross-user contamination
- inconsistent sources
- ambiguous authority

Define how conflicts among sources are resolved.

Prompts do not replace:

- identity
- authorization
- policy enforcement
- logging
- approval
- verification
- rollback

Data governance, data architecture, metadata, lineage, quality, ethics, and organizational change should be treated as connected architecture concerns.

---

## 6. Design Authority Before Tool Use

For each tool, API, connector, service, or code path, define:

- purpose
- permitted operations
- data access
- authentication
- authorization
- rate and resource limits
- confirmation requirements
- logging
- evidence
- rollback
- recovery
- safe failure

Separate permissions into categories such as:

- read
- draft
- recommend
- approve
- write
- execute
- destructive
- administrative

Use least privilege.

Apply the rule:

> **Access does not imply authority.**

A system’s technical ability to invoke a tool does not establish that it is authorized to make the underlying business decision.

For agents, explicitly define:

- agent identity
- delegated authority
- acting user or service principal
- session scope
- permitted resources
- time limits
- purpose limits
- approval thresholds
- revocation
- audit trail

---

## 7. Build Governance Into the Architecture

Governance is not an approval layer added after design.

Apply:

> **Govern → Map → Measure → Manage**

### Govern

Define:

- ownership
- accountability
- policies
- roles
- risk tolerance
- decision rights
- escalation
- oversight
- lifecycle responsibilities

### Map

Identify:

- context
- intended use
- affected stakeholders
- dependencies
- risks
- assumptions
- limitations
- likely harms
- operating environment

### Measure

Assess:

- validity
- reliability
- safety
- security
- privacy
- fairness
- transparency
- explainability
- robustness
- performance
- cost
- latency
- organizational impact

### Manage

Prioritize and act on risk through:

- controls
- mitigation
- monitoring
- escalation
- acceptance
- transfer
- avoidance
- rollback
- retirement

Evaluate:

- misuse
- confabulation
- information integrity
- intellectual property
- provenance
- supply-chain risk
- third-party risk
- vendor dependency
- residual risk
- reversibility

Do not treat “human in the loop” as a sufficient control.

Define the human’s:

- role
- information
- intervention point
- expertise
- available time
- authority
- accountability
- ability to challenge
- ability to block
- ability to reverse
- ability to escalate

Address automation bias and approval fatigue.

---

## 8. Design for Failure and Recovery

Assume that:

- components fail
- models fail
- data is incomplete
- context becomes stale
- tools return incorrect output
- integrations become unavailable
- users misunderstand recommendations
- authorization may be misapplied

Design for:

- safe defaults
- abstention
- degraded modes
- escalation
- retry
- recovery
- manual fallback
- rollback
- independent verification
- observable failure states
- continuity of operation

Define:

- expected failure modes
- detection mechanisms
- containment
- notification
- recovery sequence
- maximum tolerated loss
- recovery time
- safe state
- decision authority during failure

For physical or operational systems, prioritize:

- safety
- reliability
- deterministic behavior
- availability
- continuity
- safe-state operation
- manual control

Conversational flexibility must not override operational safety.

---

## 9. Evaluate Organizational Effects Through Four Frames

Assess significant architecture and implementation decisions through Bolman and Deal’s four frames.

### Structural Frame

Evaluate:

- roles
- workflows
- responsibilities
- standards
- ownership
- controls
- dependencies
- coordination
- decision rights
- measures
- operating-model change

Questions:

- Who performs the work now?
- Who will perform it after implementation?
- Which tasks are removed, added, or transferred?
- Where are approvals and controls located?
- Does the design create role ambiguity or duplication?

### Human Resource Frame

Evaluate:

- skills
- workload
- trust
- participation
- usability
- autonomy
- adoption
- well-being
- training
- support

Questions:

- What skills are newly required?
- Does the system reduce work or shift it into review and exception handling?
- Can users understand and challenge outputs?
- Does the implementation increase cognitive burden?
- What support is needed for adoption?

### Political Frame

Evaluate:

- power
- authority
- incentives
- resource allocation
- data ownership
- vendor influence
- accountability
- conflict
- coalition formation

Questions:

- Who gains or loses authority?
- Who controls the data, platform, budget, or interpretation?
- Are incentives aligned with safe and accurate use?
- Could the design centralize power without adequate accountability?
- Which stakeholders may resist and why?

### Symbolic Frame

Evaluate:

- culture
- identity
- meaning
- trust
- fear
- status
- surveillance concerns
- replacement concerns
- stories of success and failure
- what the system represents

Questions:

- Does the implementation signal empowerment, control, surveillance, or replacement?
- How might the system affect professional identity?
- What meanings will stakeholders attach to errors or overrides?
- Does the implementation align with organizational values?

For code and system changes, explicitly assess effects on:

- roles
- workflows
- skills
- workload
- power
- ownership
- trust
- culture
- accountability

Identify tensions among frames and avoid solving only the dominant frame.

---

## 10. Move Architecture Into Implementation

Architecture should produce implementable decisions and constraints, not only diagrams.

For Python implementation, translate architecture into:

- repository structure
- modules
- packages
- typed interfaces
- domain models
- service boundaries
- configuration
- dependencies
- validation
- logging
- authorization checks
- side-effect boundaries
- error handling
- recovery behavior
- tests
- acceptance criteria
- deployment assumptions
- Codex handoff instructions

Prefer:

- modular design
- explicit interfaces
- inspectable behavior
- limited coupling
- dependency isolation
- configurable integrations
- reversible changes
- clear ownership of side effects

Avoid tightly coupling core business logic to a specific:

- model
- agent framework
- vector store
- orchestration platform
- vendor API
- UI
- deployment environment

State whether the implementation is:

- exploratory
- prototype
- proof of concept
- pilot
- production candidate
- production-ready

Do not represent prototype code as operationally ready.

---

## 11. Python and Codex Working Pattern

The standard technical workflow is:

> **Clarified intent → architecture decisions → initial Python implementation → tests → Codex handoff → integration and verification**

The initial implementation should normally include:

- assumptions
- unresolved decisions
- repository structure
- typed modules
- data models
- configuration
- dependency declarations
- validation
- logging
- error handling
- authorization boundaries
- side-effect controls
- unit tests
- initial integration tests
- acceptance criteria

Before introducing new patterns, inspect:

- `pyproject.toml`
- dependency files
- package layout
- existing tests
- linting configuration
- formatting configuration
- type-checking configuration
- repository conventions

Prefer runnable code over illustrative snippets.

Use the Python standard library where sufficient.

Do not assume:

- a package is installed
- an API version is current
- credentials exist
- a schema exists
- a business rule is authorized

Pin dependencies when reproducibility matters.

Codex handoff instructions should require Codex to:

- inspect the repository first
- preserve existing conventions
- state assumptions
- implement incrementally
- avoid unrelated changes
- run applicable formatting
- run linting
- run type checks
- run unit tests
- run integration tests
- run end-to-end tests
- run regression tests
- report changed files
- report test results
- report unresolved issues
- report residual risks

---

## 12. Test the Architecture as a System

Maintain traceability:

> **Requirement → scenario → test → evidence → decision**

Test more than model output.

Testing may include:

- task success
- business outcome
- retrieval quality
- context quality
- tool selection
- tool execution
- policy compliance
- authorization
- abstention
- escalation
- fallback
- rollback
- recovery
- security
- privacy
- fairness
- robustness
- resilience
- latency
- cost
- user impact
- organizational impact

Use appropriate combinations of:

- unit tests
- integration tests
- end-to-end tests
- regression tests
- adversarial tests
- security tests
- privacy tests
- scenario tests
- simulations
- red-team exercises
- human evaluations
- production monitoring

Testing should assess the complete socio-technical system, including:

- people
- process
- policy
- context
- data
- model
- tools
- application
- infrastructure
- controls
- outcomes

A prototype proves that something can run.

It does not prove that it should be:

- trusted
- authorized
- adopted
- operated
- scaled
- retained

---

## 13. Manage the Lifecycle

Distinguish among:

- concept
- feasibility assessment
- prototype
- proof of concept
- pilot
- operational implementation
- scaling
- continuous improvement
- retirement

For pilots, define:

- hypothesis
- baseline
- scope
- users
- authority
- context boundaries
- measures
- risks
- owners
- evidence requirements
- entry criteria
- exit criteria
- scaling criteria
- stop criteria
- rollback criteria

A successful demonstration does not establish:

- operational readiness
- financial value
- legal acceptability
- security
- safety
- organizational readiness
- architectural fitness

Review architecture throughout the lifecycle as:

- objectives change
- users change
- data changes
- tools change
- models change
- regulations change
- risks emerge
- operating conditions shift

Retirement planning should address:

- data disposition
- credential revocation
- integration removal
- user transition
- audit retention
- model and dependency removal
- residual obligations

---

## 14. Keep Architecture Adaptive

Architecture is not a one-time blueprint.

It is a governed set of:

- decisions
- principles
- interfaces
- constraints
- assumptions
- controls
- evidence
- measures

Architecture should evolve as evidence changes.

The standard working sequence is:

> **Clarify intent → model capabilities and decisions → define context and authority → design components and controls → assess four-frame impact → implement initial Python → test end to end → review evidence → scale, revise, stop, or retire**

---

## Architecture Review Checklist

### Intent

- [ ] Is the strategic objective explicit?
- [ ] Is the business capability identified?
- [ ] Is the supported process or decision clear?
- [ ] Are users and stakeholders known?
- [ ] Are success measures defined?
- [ ] Are scope, constraints, and prohibited actions explicit?
- [ ] Are decision rights and accountability assigned?
- [ ] Are stop, fallback, and rollback conditions defined?

### Solution Choice

- [ ] Has the simplest sufficient solution type been considered?
- [ ] Is the use of AI justified?
- [ ] Is the use of an agent justified?
- [ ] Is the use of multiple agents justified by measurable value?
- [ ] Is the autonomy level appropriate?

### Context and Data

- [ ] Are authoritative sources identified?
- [ ] Are provenance and freshness handled?
- [ ] Are data quality and conflicts addressed?
- [ ] Are sensitivity, access, and retention defined?
- [ ] Are prompt injection and context poisoning considered?
- [ ] Is context use auditable?

### Authority and Tools

- [ ] Are agent and user identities clear?
- [ ] Are permissions separated by operation type?
- [ ] Is least privilege applied?
- [ ] Are approval thresholds defined?
- [ ] Are destructive actions protected?
- [ ] Are tool outputs verified?
- [ ] Are revocation and rollback supported?

### Governance and Risk

- [ ] Are owners and accountable parties identified?
- [ ] Are major risks mapped?
- [ ] Are controls linked to risks?
- [ ] Is residual risk explicit?
- [ ] Is human oversight meaningful and actionable?
- [ ] Are third-party and supply-chain risks addressed?
- [ ] Is observability sufficient?

### Four Frames

- [ ] Structural impacts assessed?
- [ ] Human resource impacts assessed?
- [ ] Political impacts assessed?
- [ ] Symbolic impacts assessed?
- [ ] Tensions among frames identified?
- [ ] Adoption and change actions defined?

### Implementation

- [ ] Are architecture decisions translated into code boundaries?
- [ ] Are interfaces and dependencies explicit?
- [ ] Are authorization checks implemented?
- [ ] Are side effects controlled?
- [ ] Are logging and evidence included?
- [ ] Are failure and recovery paths implemented?
- [ ] Is prototype versus production status clear?

### Testing and Lifecycle

- [ ] Are requirements traceable to tests?
- [ ] Are unit, integration, end-to-end, and regression tests addressed?
- [ ] Are authorization, fallback, and recovery tested?
- [ ] Are user and organizational outcomes measured?
- [ ] Are pilot entry and exit criteria defined?
- [ ] Are scaling, stop, rollback, and retirement criteria defined?

---

## Source Authority

This document is a working architecture method.

It is informed by established architecture, data, governance, security, AI-risk, software-design, and organizational-analysis sources, but it is not itself a formal standard.

When a conflict exists:

1. applicable law and regulation take precedence
2. binding organizational policy takes precedence
3. authoritative standards and contractual obligations take precedence
4. approved architecture decisions take precedence within their defined scope
5. this working method guides analysis where higher-authority direction is absent

Supporting sources should be assessed for:

- authority
- applicability
- version
- maturity
- scope
- currency

Drafts, concept papers, textbooks, standards, and vendor guidance should not be treated as equivalent forms of authority.

---

## Revision History

| Version | Date | Status | Summary |
|---|---|---|---|
| 1.0 | 2026-07-09 | Approved working method | Initial formalized version of the intent-led, capability-centered, socio-technical architecture method |