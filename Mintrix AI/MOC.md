# Mintrix AI - Map of Content (v4.0 - Master Architecture)

Welcome to the Mintrix AI Knowledge Graph. This vault is the "Architecture Bible" for Mintrix AI — a next-generation **School Operating System**.

## 1. [[Vision]] & Foundations
- [[Vision]]: Restoring human attention to education.
- [[Operating System]]: The core pipeline (Actor → Activity → Signal → Action).
- [[Non-Negotiable Rules]]: Backend and architectural constraints.
- [[Structural Core]]: The foundational entity schema.
- [[Universal Entity Tree]]: Flexible hierarchy (Org → Institution → Wing → Dept → Section).
- [[School as a Graph]]: The conceptual model.
- [[School Knowledge Graph]]: The data realization.

## 2. The Intelligence Topology (The Three Engines)
*Mintrix's proactive behavior is driven by three cooperating engines.*
- [[Intelligence Topology]]: Overview of the system's "thinking" layer.
- [[Knowledge Graph Engine]]: Relational intelligence (What is connected?).
- [[Temporal Engine]]: Time-aware intelligence (When and How Much?).
- [[Behavioral Model]]: Context-aware intelligence (How does this school behave?).

## 3. The Agent Ecosystem
*Specialized, proactive intelligences coordinating across the school.*
- [[Orchestrator Agent]]: Meta-agent for cross-agent collaboration.
- [[Academic Performance Agent]]: Student risk and performance monitoring.
- [[Communication Agent]]: Managing the school's voice and parent queries.
- [[Operations Agent]]: Workflows, fees, and scheduling.
- [[Curriculum and Pedagogy Agent]]: Lesson planning and remediation.
- [[Student Learning Agent]]: Personalized AI Tutor.
- [[Analytics and Chain Intelligence Agent]]: Multi-school benchmarking.

## 4. The Academic Engine
*The pedagogical backbone of the system.*
- [[Academic Engine]]: Hub for educational intelligence.
- [[Living Curriculum]]: Fusing static syllabus with dynamic time.
- [[Curriculum Clock]]: Pace and assessment risk tracking.
- [[Academic Pipeline]]: The 7-stage educational state machine.
- [[Assessment & Exam Engine]]: Planning, marking, and computation.
- [[Textbook Indexing]]: RAG pipeline for [[Student Learning Agent]] context.
- [[Effective Teaching Time]]: Capacity measurement.
- [[TeachingPeriod]]: The atomic unit of time.
- [[Time Structure]]: Explicit temporal entity model for academic and operational cycles.
- [[Timetable Engine Logic]]: Conflict rules, template-based generation, and versioning.

## 5. The Human Ecosystem (Personas)
*Every human has a personal agent shaped by their specific world.*
- [[Person Node]]: Identity vs. Role (The source of truth for people).
- [[Role Architecture]]: System roles vs. Functional roles vs. Custom roles.
- [[Teacher]]: Academic delivery.
- [[Principal]]: Institutional decision-maker.
- [[Admin]]: Operational nerve center.
- [[HOD]]: Academic department leader.
- [[Parent]]: Informed participant.
- [[Student]]: The primary learner.
- [[Chain Owner]]: Scale control.
- [[Tutor]]: Personalized AI learning companion paired with [[Student Learning Agent]].
- **[[Operational Staff]]**: [[School Clerk]], [[Fee Counter Staff]], [[Transport Manager]], [[Sports Faculty]], [[Librarian]], [[Inventory Manager]], [[Gate Keeper]], [[Peon]].

## 6. Agentive Experience (AX) & Design
*Designing for active partners, not just tools.*
- [[Agentive Experience]]: 12 design principles for AI-first products.
- [[User Psychology]]: Trust calibration and the Trust Arc.
- [[Interface Modalities]]: Proactive Feeds, Conversational Agents, and Workflows.
- [[Experience Architecture]]: Entry points and temporal rhythms.
- [[Screen Inventory]]: UI as the exception handler.
- [[Calibration Period]]: The initial learning phase for the [[Behavioral Model]].
- [[Comparison View]] & [[Event Card]]: Key interface patterns.
- [[School Chatbot Receptionist]]: Public-facing AI front desk — converts any school website into authenticated chat.
- [[DESIGN]]: Mintrix design system — tokens, typography, spacing, motion, component geometry.
- [[DesignFlows]]: High-level map of 18 design flows across 5 product clusters.
- [[Screen Flow Specs]]: AI-ready, self-contained screen prompts for every product flow.

## 7. Setup, Operations & Governance
*System health, authority, and institutional processes.*
- [[System Operations]]: Overnight jobs and event-driven loops.
- [[Policy and Governance]]: Authority, autonomy, and accountability.
- [[Autonomy]]: The spectrum from "Inform" to "Orchestrate."
- [[Escalation Chains]]: Structured resolution paths.
- [[Workflows]]: State-machine driven institutional processes.
- [[Pipeline Engine]]: The logic for every department's workflow.
- [[Integration Layer]]: ERP, GPS, and Biometric connections.
- [[Setup and Onboarding]]: Hierarchical delegation pipeline.
- [[Setup Modes]]: Express, Guided, and Enterprise paths.
- [[Onboarding Flows Index]]: Master entry point for every onboarding flow.
- [[Onboarding User Flows]]: Persona-level first-run flow spec (senior actors).
- [[Extended Onboarding Flows]]: Sub-role, ERP, Express, and Calibration flows.
- [[Onboarding UX Research]]: Persona-lens onboarding research with vault citations.
- [[Onboarding Screen Specs]]: Stitch-ready specs for the critical-path onboarding screens.
- [[Internal Setup Engine]]: Provisioning and configuration tools.
- [[Custom Departments]]: Specialized programs as first-class citizens.
- [[System Edge Cases]] & [[Short-Term Event Management]].
- [[Calendar & Timetable System]]: Temporal spine — timetable engine, 10 calendar layers, substitute cascade, exception matrix.
- [[Event Pipeline System]]: 10-type event taxonomy — announcement, consent, paid, trip, olympiad, exhibition, tournament, fundraiser, ceremony. Consent + payment + insurance + attendance per type.
- [[Financial Operating System]]: Full-stack financial OS — ledger, payroll engine, expense tracking, event P&L, transport P&L, inventory cost, AI finance intelligence. Classifies Mintrix from fee-collection tool (current) into category-3 financial OS.
- [[Academic Structure System]]: The academic model of a school — fixed hierarchy (school → academic year → grade → section → batch) + full mapping of every varying school-academic concept (houses, tracks, cohorts, custom attributes, workflows) to the three extensibility layers. Covers CBSE / ICSE / IB / Cambridge / State boards and multi-board composition.

## 8. Core Engines & Systems (Technical Reference)
*Detailed engineering specifications for the system's internal mechanisms.*
- [[Core Engines Overview]]: Document Purpose & Reading Guide.
- [[Event Bus Engine]]: The asynchronous nervous system.
- [[Activity Definition Engine]]: Schema registry for all actions.
- [[Context Enrichment Engine]]: Attachment of institutional knowledge.
- [[Policy Engine]]: Deterministic rule evaluation.
- [[Signal Generation Engine]]: Creation of actionable signals.
- [[Resolution Engine]]: Signal lifecycle and audit trails.
- [[ERP Integration Engine]]: Bi-directional sync with external systems.
- [[RAG Knowledge Engine]]: Textbook ingestion and retrieval.
- [[AI Orchestration Engine]]: LLM coordination and safety.
- [[School Onboarding Engine]]: Multi-phase activation pipeline.
- [[Timetable Intelligence Engine]]: The scheduling brain — constraint solver (CP-SAT), solver math, override learning, substitute cascade, NL→constraint pipeline, exact Day-0-to-Publish setup flow.
- [[Extensibility Architecture]]: How Mintrix handles everything it cannot predict — three-layer model (Dimension Tables / JSONB Metadata / Schema-Driven Activities). Every new school-concept decision passes through its decision tree.
- [[Background Job Engine]]: Scheduled and async processing.
- [[Real-Time Engine]]: WebSocket and SSE infrastructure.
- [[Notification & Communication Engine]]: Multi-channel outbound comms.
- [[Cross-Engine Data Flow Reference]]: autorative integration test specs.
- [[Engine Interdependency Map & Interface Contracts]]: System dependency graph.
- [[Engineering Standards & Testing Doctrine]]: Non-negotiable invariants.
