# PROJECT_CONTEXT.md

## 1. Project Summary

This project is an internal knowledge assistant or searchable knowledge base that helps employees find answers across SOPs, policies, onboarding documents, and shared-drive files. The first goal is not a full enterprise rollout, but a scoped MVP that proves whether document search and AI-assisted answers reduce repeated questions in chat.

## 2. Original Idea

"Our company has too many SOPs, policies, onboarding docs, and random shared-drive files. People keep asking the same questions in chat. I want some kind of internal AI assistant or knowledge base that can answer questions and point people to the right document. We are not ready for a huge enterprise rollout. I want to know what the project should actually include first."

## 3. Interpreted Project Direction

The project should start as a limited internal knowledge MVP that indexes a controlled set of company documents, lets users ask questions, returns grounded answers with source links, and identifies gaps or outdated materials. The first version should focus on document discovery and answer quality rather than broad automation.

## 4. Project Tags

- business
- knowledge_base
- ai_system
- internal_tool
- documentation
- search
- retrieval_augmented_generation
- employee_support
- data_governance
- security

## 5. Concept Clarity

Partial.

The business problem and desired direction are clear, but document sources, access permissions, success metrics, and deployment constraints still need definition.

## 6. Output Depth Level

Deep Context.

The project involves company knowledge, permissions, adoption, security, and change management. Even an MVP needs careful scoping and clear assumptions.

## 7. Confirmed Facts

- The company has many SOPs, policies, onboarding documents, and shared-drive files.
- Employees repeatedly ask similar questions in chat.
- The user wants an internal AI assistant or knowledge base.
- The system should answer questions and point users to the right document.
- The company is not ready for a huge enterprise rollout.
- The user wants to clarify what the project should include first.

## 8. Assumptions

- Assumption: The first version should be limited to a selected document set.
- Assumption: Answers should cite or link to source documents.
- Assumption: The company needs some access control, even for an MVP.
- Assumption: Reducing repeated chat questions is a primary success measure.
- Assumption: The assistant should avoid answering when it cannot find reliable source material.

## 9. Unknowns

- Which document repositories are in scope.
- How many employees will use the MVP.
- Whether documents contain confidential, legal, HR, or customer data.
- What authentication or access control is required.
- Whether the company already uses Microsoft 365, Google Workspace, Notion, Confluence, Slack, Teams, or another platform.
- Who owns document cleanup and ongoing maintenance.

## 10. Problem Statement

Employees waste time searching across scattered documents or asking repeated questions in chat because internal knowledge is fragmented, hard to search, and not consistently linked to authoritative sources.

## 11. Target Users

- Employees who need quick answers to company procedures.
- New hires during onboarding.
- Team leads who answer repeated questions.
- Operations, HR, or admin staff who maintain SOPs and policies.
- IT or knowledge managers responsible for access and governance.

## 12. Usage Scenarios

- An employee asks how to complete a routine company process and receives an answer with source links.
- A new hire searches for onboarding steps and finds the correct document.
- A team lead uses the system to identify which SOP is missing or outdated.
- An operations owner reviews common unanswered questions to prioritize documentation updates.
- Operating environment: office, remote work, company cloud tools, shared-drive or documentation platforms.

## 13. Project Goals

### Must Have

- Index a scoped set of internal documents.
- Let users ask natural-language questions.
- Return answers grounded in source documents.
- Link or cite the source documents used.
- Identify when no reliable answer is available.
- Keep MVP scope small enough to avoid an enterprise rollout.

### Should Have

- Track common questions and unresolved queries.
- Support basic permissions or document access boundaries.
- Provide a process for updating indexed content.
- Include an owner-facing report on content gaps.

### Nice To Have

- Integrate with chat tools such as Slack or Teams.
- Suggest SOP updates based on repeated questions.
- Support multiple departments with separate document collections.
- Add analytics for adoption and search quality.

## 14. Functional Requirements

- The system must ingest selected SOPs, policies, onboarding documents, and shared-drive files.
- The system must provide a question-answer interface.
- The system must retrieve relevant source material before answering.
- The system must show citations, links, or document references.
- The system must avoid confident answers when sources are weak or missing.
- The system must expose unanswered or low-confidence questions for review.
- The system must provide a repeatable way to refresh indexed content.

## 15. Non-Functional Requirements

- Security: Company documents must not be exposed to unauthorized users.
- Privacy: Sensitive employee or customer information must be handled carefully.
- Reliability: Answers should be grounded in indexed documents.
- Maintainability: Document ingestion and refresh should be understandable by the owner.
- Usability: Employees should be able to ask questions without training.
- Scalability: The MVP should support expansion after proving value.
- Auditability: Important answers should be traceable to source documents.

## 16. Constraints

- The company is not ready for a large enterprise rollout.
- Document quality may be inconsistent.
- Ownership of outdated documents may be unclear.
- Access permissions may be difficult to model if files are spread across systems.
- Legal, HR, customer, or financial content may require stricter controls.
- The MVP should avoid broad automation until answer quality is proven.

## 17. Required Skills

- Knowledge management and information architecture.
- Document ingestion and cleanup.
- Retrieval-augmented generation or semantic search.
- Access control and security review.
- Prompting and answer-grounding evaluation.
- Change management and internal adoption planning.

## 18. Recommended Tools And Technologies

- Existing company document platform as the first source of truth.
- A search or vector retrieval layer for document lookup.
- An LLM for answer synthesis with citations.
- A lightweight internal web interface or existing chat integration for MVP use.
- Evaluation spreadsheet or dashboard for common questions, answer quality, and unresolved cases.

Avoid building a broad enterprise platform before validating a small document set.

## 19. Success Metrics

- At least 80 percent of pilot questions return a useful answer or correct source link.
- At least 70 percent of pilot users report reduced time spent searching for documents.
- Repeated chat questions in the pilot area decrease by a measurable percentage.
- The system identifies at least 10 documentation gaps or outdated SOPs during the pilot.
- Low-confidence answers are flagged instead of presented as confirmed.
- Document refresh can be completed by the owner without developer support.

### Acceptance Checks

- A pilot department, workflow, or use case is named before implementation begins.
- The first document set is inventoried and marked as included, excluded, or needs review.
- Sensitive document categories and permission risks are identified before indexing.
- A set of 20 to 50 real employee questions is available for evaluation.
- The proposed MVP answer behavior includes source links and a low-confidence fallback.

## 20. Risks

- The assistant may give inaccurate answers if documents are outdated.
- Users may trust AI responses without checking source links.
- Sensitive documents may be exposed if access control is weak.
- Poor document metadata may reduce search quality.
- Scope may expand too quickly across departments.
- Maintenance may fail if no document owner is assigned.

## 21. Open Questions

- Which department or workflow should be used for the pilot?
- Which document sources are in scope for the first version?
- Who owns document quality and updates?
- What access permissions are required?
- Which company tools should the MVP integrate with?
- What types of documents must be excluded for privacy or compliance reasons?

## 22. Readiness Score

### Requirement Clarity

68/100.

The main problem is clear, but the first document set and pilot users are not yet defined.

### Feasibility

76/100.

A scoped MVP is feasible if the document set is controlled and permissions are handled carefully.

### Technical Clarity

62/100.

The general architecture is clear, but platform, access model, and ingestion method are unknown.

### Constraint Clarity

65/100.

The no-huge-rollout constraint is clear. Security, legal, and data constraints need more detail.

### Execution Readiness

64/100.

The project should first define the pilot scope and document inventory before implementation.

### Overall Score

66/100.

The project is promising and valuable, but needs pilot scoping, document ownership, and permission decisions before a build should begin.

### Readiness Interpretation

Clarify Before Implementation.

The next AI should not build the assistant yet. It should first produce a pilot scope and minimal architecture decision artifact that resolves document scope, permission assumptions, evaluation questions, and ownership.

## 23. Recommended Next Actions

### First Implementation Slice

Create a pilot-scope and minimal architecture plan for one department or workflow, including the initial document inventory, permission model assumptions, evaluation questions, excluded content, and answer-grounding behavior.

### Out Of Scope For First Build

- Broad enterprise rollout.
- Multi-department deployment.
- Full chat integration before pilot scope is confirmed.
- Automatic SOP rewriting.
- Indexing sensitive or permission-unclear documents.

### Next Actions

- Choose one department, workflow, or use case for the MVP.
- Create an inventory of documents in scope.
- Identify sensitive documents that must be excluded or permission-gated.
- Define 20 to 50 real employee questions for evaluation.
- Decide whether the first interface should be web-based or chat-based.
- Assign an owner for document refresh and quality review.
