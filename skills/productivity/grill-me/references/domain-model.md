# Domain Model Conventions

Optional, lazily maintained records of the project's language and important decisions. Create them only when there is something real to write. Glossaries live under `docs/agents/` (agent-facing reference); ADRs live under `docs/` (user-facing decision records).

## Location

Most repos have a single [bounded context](https://martinfowler.com/bliki/BoundedContext.html), in the DDD sense:

```
/
├── CLAUDE.md
├── AGENTS.md
└── docs/
    ├── adr/
    │   └── 0001-event-sourced-orders.md
    └── agents/
        └── glossary.md
```

A multi-context repo has `docs/agents/glossary-map.md` listing each context, where its glossary lives, and how contexts relate; context glossaries live under `docs/agents/contexts/<context>/`, context ADRs under `docs/contexts/<context>/adr/`:

```
/
└── docs/
    ├── adr/                            ← system-wide decisions
    ├── contexts/
    │   ├── ordering/
    │   │   └── adr/                    ← context-specific decisions
    │   └── billing/
    │       └── adr/
    └── agents/
        ├── glossary-map.md
        └── contexts/
            ├── ordering/
            │   └── glossary.md
            └── billing/
                └── glossary.md
```

If any file or directory does not exist, create it when the first term or decision needs it.

**Legacy paths:** if the new paths do not exist and old locations exist (`GLOSSARY.md`, `GLOSSARY-MAP.md`, or per-context `src/<context>/GLOSSARY.md` / `src/<context>/docs/adr/`), read from the legacy locations, use them for this session, and tell the user to migrate them (`GLOSSARY.md`/`GLOSSARY-MAP.md` → `docs/agents/`, context ADRs → `docs/contexts/<context>/adr/`). Do not silently move them.

## glossary.md format

One line per term:

```markdown
- **Order** — a customer's request to buy one or more items.
- **Cancellation** — withdrawing an **Order** before fulfillment starts.
- **Invoice** — a request for payment for an **Order**, sent to its **Customer** after delivery.
```

Rules:

- **Be opinionated.** Pick the best word for a concept and list the others to avoid.
- **Keep definitions tight.** One or two sentences max; define what it IS, not what it does.
- **Bold other glossary terms inside a definition.** When a definition mentions another term, write it as `**Order**` and let the sentence around it state how the two relate.
- **Only include project-specific concepts.** General programming concepts (timeouts, error types, utility patterns) don't belong even if the project uses them heavily.
- Glossary only: no implementation details, specs, or scratch notes.
- Use the term consistently in specs, plans, tests, and issues.
- If the code and the glossary disagree, surface the contradiction instead of silently choosing one.

## ADR format

ADRs live in `docs/adr/` and use sequential numbering: `0001-<kebab-case-name>.md`, `0002-<kebab-case-name>.md`, etc. Context-specific ADRs live in `docs/contexts/<context>/adr/`.

```markdown
# 0007 Use Postgres for the write model

We need transactional reads for order writes, and the team already operates Postgres. We use it for the write model and project read models into it.

## Considered Options (optional)

- [Rejected alternative]: why it was rejected.

## Consequences (optional)

- [What becomes easier or harder, and what we accept.]
```

That's it: an ADR can be a short paragraph. The value is recording *that* a decision was made and *why*, not filling out sections. Only add Optional sections when they carry non-obvious value.

Offer an ADR **only when all three are true**:

1. **Hard to reverse** — changing your mind later is expensive.
2. **Surprising without context** — a future reader would ask "why did they do it this way?"
3. **A real trade-off** — there were genuine alternatives and a reason for the choice.

If any condition is missing, skip the ADR; the spec/plan decision section is enough.

### When a decision changes

The code says *what* the app does and stays the source of truth for it. An ADR adds *why*. When the code moves on from an ADR, write a new ADR for the new decision, list the old approach under its Considered Options ("we did this and dropped it, because..."), and delete the old ADR — git keeps it. Also delete any ADR that fails the three-condition bar above.

## Who maintains and uses it

- **grill-me** — primary maintainer: challenges conflicting terms, sharpens fuzzy language, updates `docs/agents/glossary.md`, offers ADRs.
- **improve-architecture** — may add terms or offer ADRs during refactoring.
- **brainstorming / writing-spec / writing-plans / diagnose / triage / code-review** — read the glossary and ADRs; `code-review` reports drift instead of silently rewriting.
- **No separate setup skill** — these files are created on demand, not generated up front.
