# pytableau roadmap

Updated October 3, 2026. Released baseline: **3.0.0**.

The [roadmap overview #146](https://github.com/weisberg/pytableau/issues/146) tracks
30 scoped work items with measurable acceptance, dependencies, priorities and limits.
The canonical repository documentation is in [PR #147](https://github.com/weisberg/pytableau/pull/147),
with a commit-pinned [complete plan](https://github.com/weisberg/pytableau/blob/ca15eec12e6466bf3999a41cc059a3e2bb0c0a0c/docs/roadmap.md)
and [machine-readable manifest](https://github.com/weisberg/pytableau/blob/ca15eec12e6466bf3999a41cc059a3e2bb0c0a0c/docs/roadmap.json).
The PR is subject to the repository's developer-review/merge procedure. This wiki page
is a navigation summary; the linked plan and issues hold the detailed scope.

| Horizon | Work items | Goal |
|---|---|---|
| [3.0.x hardening](https://github.com/weisberg/pytableau/milestone/14) | 6 | Native rendering evidence, reproducible fixtures, platform/release checks and integrity corrections |
| [3.1 operational confidence](https://github.com/weisberg/pytableau/milestone/15) | 9 | Transport/metadata completeness, drift, merge API, CLI/contracts, governance, agents and typing |
| [3.2 authoring/accessibility](https://github.com/weisberg/pytableau/milestone/16) | 6 | Verified layouts, panes/calculations, templates, accessibility, grammar and formatting |
| [3.3 fleet scale/promotion](https://github.com/weisberg/pytableau/milestone/17) | 5 | Recovery durability, bounded concurrency, incremental lineage, governed deployment and streaming extracts |
| [Research](https://github.com/weisberg/pytableau/milestone/18) | 4 | Telemetry evidence, bounded XML transforms, three-way/delta patches and optional adapters |

These are proposed release sequences with **no committed dates or assigned owners**.
M/L sizes are relative scope, not elapsed-time estimates. Semver controls placement:
patch releases fix existing behavior; new APIs require a minor release and changed
compatibility contracts require a major release. Research requires a go/no-go decision.

## Immediate P0 work

- [R01 #119](https://github.com/weisberg/pytableau/issues/119): licensed native rendering acceptance and an explicit feature/version matrix.
- [R02 #120](https://github.com/weisberg/pytableau/issues/120): redistributable, pinned native corpus in ordinary CI checkouts.
- [R04 #122](https://github.com/weisberg/pytableau/issues/122): archive protections and bounded XML parsing.
- [R29 #144](https://github.com/weisberg/pytableau/issues/144): reject unsafe current merges before mutation; full reconciliation is [R05 #123](https://github.com/weisberg/pytableau/issues/123) in 3.1.
- [R30 #145](https://github.com/weisberg/pytableau/issues/145): preserve native styles in Git cleaning; the current implementation deletes style blocks.

3.0 already shipped the patch, scoped reference, semantic validation, migration journal,
extract contract and authoring foundations. This roadmap does not mark them unfinished.
Desktop/Server rendering acceptance remains unverified; static accessibility checks
cannot certify the rendered experience, permission-filtered metadata cannot establish
site-wide no drift, and telemetry correlations cannot establish causation.

The three pre-existing open proposals were retained and updated: drift [#102](https://github.com/weisberg/pytableau/issues/102),
accessibility [#111](https://github.com/weisberg/pytableau/issues/111) and telemetry [#104](https://github.com/weisberg/pytableau/issues/104).
Thirteen historical milestones were archived after their remaining work was reassigned.
Their closure preserves planning history and does not certify all old hypothetical APIs.

Close roadmap work only with implementing PRs, acceptance evidence, tests/docs and
explicit release status. Reconcile the plan, issues and milestones at planning/release
reviews; no recurring automation or owner assignment is created by this policy.
