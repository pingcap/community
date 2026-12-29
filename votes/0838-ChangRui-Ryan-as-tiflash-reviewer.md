# A Vote for ChangRui-Ryan as TiFlash Reviewer

## Proposal

I ([@windtalker](https://github.com/windtalker)) nominate [@ChangRui-Ryan](https://github.com/ChangRui-Ryan) as a TiFlash reviewer and call for a vote. I recommend him particularly for reviews of join execution, expression evaluation, and aggregation.

As of December 22, 2026, he has authored [16 pull requests merged into TiFlash `master`](https://github.com/pingcap/tiflash/pulls?q=is%3Apr+is%3Amerged+author%3AChangRui-Ryan+base%3Amaster+merged%3A%3C%3D2026-12-22) and [filed 17 issues](https://github.com/pingcap/tiflash/issues?q=is%3Aissue+author%3AChangRui-Ryan+created%3A%3C%3D2026-12-22).

His executor changes show the kind of attention to edge cases I look for in a reviewer.

* **Hash joins.** He made eligible joins skip the probe input when the build side is empty ([#11001](https://github.com/pingcap/tiflash/pull/11001)). He then [reported an MPP failure](https://github.com/pingcap/tiflash/issues/11092) where skipping an exchange receiver could close the tunnel while senders were still writing. He restricted the optimization to local inputs and added regression tests that verify the receiver still consumes all rows ([#11104](https://github.com/pingcap/tiflash/pull/11104)).
* **Expression evaluation.** He implemented short-circuit evaluation for `AND` and `OR` ([#11085](https://github.com/pingcap/tiflash/pull/11085)). His tests cover SQL `NULL` semantics, shared subexpressions, and cases where an expression must still raise an error.
* **Aggregation.** He made HashAgg reuse collation sort keys when the same string appears in multiple rows. He added benchmarks and correctness tests alongside the change ([#10978](https://github.com/pingcap/tiflash/pull/10978)).

He has also [reviewed five TiFlash pull requests by other authors](https://github.com/pingcap/tiflash/pulls?q=is%3Apr+reviewed-by%3AChangRui-Ryan+-author%3AChangRui-Ryan+created%3A%3C%3D2026-12-22), including changes to [hash table statistics](https://github.com/pingcap/tiflash/pull/11076#pullrequestreview-5138274717) and [UTF-8 decoding](https://github.com/pingcap/tiflash/pull/11442#pullrequestreview-6326661454).

He has worked on MPP execution in both projects, [reporting join statistics from TiFlash](https://github.com/pingcap/tiflash/pull/11124) and [supporting MPP joins with TiCI scans in TiDB](https://github.com/pingcap/tidb/pull/67145). The TiDB team [approved his reviewer nomination](https://github.com/pingcap/community/pull/830) in October 2026.

## Deadline

The vote will remain open for at least 3 days.

## Scope

Active TiFlash maintainers have binding votes under the [New Reviewer voting rules](../teams/README.md#actions).

## Result

See [pingcap/community#838](https://github.com/pingcap/community/pull/838) for the vote.
