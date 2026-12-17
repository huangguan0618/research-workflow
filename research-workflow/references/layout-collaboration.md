# Layout and collaboration

Choose paths based on actual project needs. A small project may need only README, status, source, tests, and a data/experiment inventory. Grow into the following roles rather than creating empty folders:

| Role | Typical home | Contract |
|---|---|---|
| Project entry | README | question, ownership, quick start, navigation |
| Durable knowledge | docs/concepts, docs/implementation | definitions, assumptions, interfaces, architecture |
| Intent and progress | docs/plans, docs/tracking | future acceptance vs dated observed status |
| Research records | experiments or docs/experiments | experiment IDs, manifests, outcomes and links |
| Reusable methods | src | maintainable logic separated from launch scripts |
| Entry points | scripts | launch, scoring, analysis, verification; archive historical scripts separately |
| Tests | tests | label structural, unit, integration and scientific tests |
| Inputs | data | definitions and provenance; raw/large/restricted assets in suitable storage |
| Outputs | external storage or ignored outputs | stable manifests and retention, not implicit Git history |
| External work | third_party | provenance, versions, license, local changes and update method |

Audit existing material before proposing a migration. Inventory active references, configs, imports, tests, CI, links, and archived path assumptions. Map old to new paths and separate mechanical changes from behavior. Verify relevant paths and report what was not executed. Preserve historic records and patch bases; do not silently rewrite old evidence. Check artifact retrievability and access before deleting or ignoring anything. Ignore rules do not remove already tracked data.

For parallel tasks assign ownership and coordinate shared interfaces. Use separate branches, worktrees and output directories for conflicting work; read-only shared assets are useful. Worktrees share repository metadata and are not a security boundary. Fixed revision checkouts help long-running jobs; record dirty changes when clean snapshots are impossible. Merge or PR practices depend on the team and actual permissions; recommendations are not evidence that branch protection exists.
