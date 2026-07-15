# AI Practical Assessment — Support Ticket Management System

Assessment submission package for the Support Ticket Management System, built with **Cursor**.

| | |
| --- | --- |
| **Candidate** | Sahil Saini — see [candidate-info.md](./candidate-info.md) |
| **Repository** | [sahilsaini-ttn/support-ticket-system-ai-project](https://github.com/sahilsaini-ttn/support-ticket-system-ai-project) |
| **Submission URL** | `https://github.com/sahilsaini-ttn/support-ticket-system-ai-project` |
| **Branch** | `main` |
| **AI tool** | Cursor |

For setup and run instructions, see the root [`README.md`](../README.md).

---

## Repository layout

```
support-ticket-system-ai-project/
├── ai-practical-assessment/     # This folder — assessment documentation
├── backend/                     # Express API, Prisma, integration tests
├── frontend/                    # React SPA
└── README.md                    # Clone & run instructions
```

Application source code is **not** duplicated here. Pointers to real paths are in [src/README.md](./src/README.md) and [tests/README.md](./tests/README.md).

---

## Document index

### Start here

| Document | Description |
| --- | --- |
| [candidate-info.md](./candidate-info.md) | Candidate details and Code Pulse submission notes |
| [requirements-analysis.md](./requirements-analysis.md) | Requirement breakdown, assumptions, edge cases |
| [acceptance-criteria.md](./acceptance-criteria.md) | Definition of done checklists |
| [tool-workflow.md](./tool-workflow.md) | AI tool usage across the project lifecycle |

### Planning & design

| Document | Description |
| --- | --- |
| [implementation-plan.md](./implementation-plan.md) | Phased plan, milestones, risks, AI usage plan |
| [design-notes.md](./design-notes.md) | Architecture, frontend/backend/database design |
| [data-model.md](./data-model.md) | Prisma schema and relationships |
| [api-contract.md](./api-contract.md) | REST API specification |
| [ui-flow.md](./ui-flow.md) | Frontend routes and user flows |

### Testing & quality

| Document | Description |
| --- | --- |
| [test-strategy.md](./test-strategy.md) | Test scope, suites, and gaps |
| [test-results.md](./test-results.md) | Test execution summary |
| [debugging-notes.md](./debugging-notes.md) | Issues encountered and resolutions |
| [code-review-notes.md](./code-review-notes.md) | AI-assisted and manual review observations |
| [review-fixes.md](./review-fixes.md) | Fixes applied after review |

### Delivery & reflection

| Document | Description |
| --- | --- |
| [pr-description.md](./pr-description.md) | Pull request summary |
| [reflection.md](./reflection.md) | What was built, AI usage, lessons learned |
| [final-ai-usage-summary.md](./final-ai-usage-summary.md) | Concise AI usage summary |

### Database

| Document | Description |
| --- | --- |
| [database/setup-notes.md](./database/setup-notes.md) | Database setup instructions |
| [database/schema-or-migrations.md](./database/schema-or-migrations.md) | Schema and migrations reference |
| [database/seed-data.md](./database/seed-data.md) | Seed users and sample tickets |

### AI prompts (by lifecycle phase)

| Document | Description |
| --- | --- |
| [ai-prompts/planning.md](./ai-prompts/planning.md) | Planning-phase prompts |
| [ai-prompts/design.md](./ai-prompts/design.md) | Design-phase prompts |
| [ai-prompts/implementation.md](./ai-prompts/implementation.md) | Implementation prompts |
| [ai-prompts/testing.md](./ai-prompts/testing.md) | Testing prompts |
| [ai-prompts/debugging.md](./ai-prompts/debugging.md) | Debugging prompts |
| [ai-prompts/code-review.md](./ai-prompts/code-review.md) | Code review prompts |
| [ai-prompts/documentation.md](./ai-prompts/documentation.md) | Documentation prompts |

### Source code & tests (pointers)

| Path | Description |
| --- | --- |
| [src/README.md](./src/README.md) | Maps to `backend/src/` and `frontend/src/` |
| [tests/README.md](./tests/README.md) | Maps to `backend/tests/` integration suites |
| [`../backend/`](../backend/) | Express API source |
| [`../frontend/`](../frontend/) | React SPA source |

---

## Suggested reading order (for evaluators)

1. [candidate-info.md](./candidate-info.md) — who, what repo, submission URL
2. [requirements-analysis.md](./requirements-analysis.md) — scope and understanding
3. [acceptance-criteria.md](./acceptance-criteria.md) — what was delivered
4. [tool-workflow.md](./tool-workflow.md) + [final-ai-usage-summary.md](./final-ai-usage-summary.md) — how AI was used
5. [design-notes.md](./design-notes.md) + [api-contract.md](./api-contract.md) — architecture and API
6. [test-strategy.md](./test-strategy.md) + [tests/README.md](./tests/README.md) — testing evidence
7. [reflection.md](./reflection.md) — summary and validation approach

Run the app using the root [`README.md`](../README.md). Seed logins use password `password123` (see `database/seed-data.md`).
