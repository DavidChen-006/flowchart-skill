# Example: refund-eligibility decision flow

A tiny, generic demonstration of the logic-first method. The point of this
example is **the table comes first** — the `.mmd` is just a projection of it.

## Phase 1 — the decision table (built and verified *before* drawing)

Two binary conditions, so the completeness check requires all `2² = 4` rows to
be addressed. None left undecided:

| Within 30 days? | Item unopened? | Outcome |
|---|---|---|
| yes | yes | Approve full refund |
| yes | no  | Issue store credit |
| no  | yes | Deny (past window) |
| no  | no  | Deny (past window) |

**Verification:** 4/4 rows present (count check passes); no two rows give a
different outcome for the same inputs (conflict check passes); adversarial pass
— "what if the item is a final-sale item?" would be a 3rd condition and a new
column, so a real system would extend the table rather than guess. This demo
deliberately scopes to the two conditions.

## Phase 3 — the render

[`example.mmd`](./example.mmd) is the Mermaid projection of that table. Every
node traces back to a row; every decision edge is labeled (`yes` / `no`).

Render it yourself:

```bash
npx -y -p @mermaid-js/mermaid-cli mmdc -s 3 -i example.mmd -o example.png
```

(The generated `example.png` is intentionally git-ignored — it is output, not
source.)
