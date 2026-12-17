---
id: OOS-ADR-0011
status: accepted
last_updated: 2026-12-17
jira_issues:
  - CBRD-28281
  - CBRD-27925
  - CBRD-27872
---

# Reuse emptied OOS pages in place instead of deallocating them

> **Amends** [ADR-0008](0008-reclaim-oos-chains-after-the-delete-is-final.md) decision 5 (last sentence) and consequence 7 (the reclaimer feeds the vacuum fast path), [ADR-0009](0009-reclaim-empty-pages-before-growth-not-while-idle.md) decision 3 (keep the vacuum fast path) and [ADR-0010](0010-arm-growth-reclaim-with-emptied-pages.md) decision 3 (check set members with the two-phase reclaim). Decision 9 also amends the lap of ADR-0010 decision 4 and its Consequence 1 (one whole-file lap after a restart or overflow). It amends [OOS-CONTEXT.md](../../OOS-CONTEXT.md) §4: the growth gate and the vacuum fast path bullets. The invariant is unchanged: an OOS file reserves a new sector only when no reusable empty page exists ([ADR-0009](0009-reclaim-empty-pages-before-growth-not-while-idle.md) decision 2).
>
> **Amended by [ADR-0012](0012-bound-the-growth-lap-per-growth.md) (accepted 2026-12-17).** A growth of an unknown file checks at most 512 pages and the next growth resumes there, so the lap of decision 9 and Consequence 8 no longer walks until the set fills or the file ends. The invariant has a bounded exception while such a lap is in progress.

Accepted by the OOS owner on 2026-11-30 for CBRD-28281, implemented by `CUBRID/cubrid` PR #8493. Acceptance reverses the decision of the 2026-11-05 meeting to keep the vacuum fast path (ADR-0009 decision 3). Accepted design does not mean merged code: PR #8493 was a draft at acceptance.

Decision history: proposed on 2026-11-11 for CBRD-27925 and CBRD-28281 as step 2 of the plan in ADR-0010 "Follow-up: in-place reuse". The owner chose reuse-first on 2026-11-06 and sequenced it after ADR-0010 on 2026-11-09. The CBRD-27872 measurement (decision 8) followed on 2026-11-11, and a verification of the open technical points on 2026-11-23 (see Evidence). The code review of PR #8493 (finding U-1) showed that without the fast path a growth lap could run on every growth after a set overflow or a restart; the PR adopted the fix in decisions 9 and 10 before acceptance.

## Context

With ADR-0010, a growth that finds an empty page in the emptied-page set returns it to the file manager and then takes it back:

- It READ-fixes the page, takes the OOS stats header page WRITE latch, WRITE-fixes the page again, and deallocates it in its own system operation. The header latch is held until that system operation commits.
- The following `file_alloc` takes the same page back in a second system operation and initializes it again.
- The vacuum fast path does the same deallocation for the pages a delete batch emptied, at the end of the batch. It needs a list of emptied pages threaded from `oos_delete` through the vacuum heap code.

Every OOS INSERT takes the same header WRITE latch to look up its page, so a deallocation on the INSERT path makes other INSERTs of the file wait. A deallocation also frees no space: a permanent file returns sectors to the disk only in `file_destroy` (ADR-0009 Context), so the only user of a deallocated OOS page is the next allocation of the same file.

The growth arena (candidate C) modeled reuse-first: the growth writes into the empty page under the WRITE latch it validated the page with, and the page is never deallocated. It kept the rule and the size bound in all four settings (with and without crashes, with and without writes during a growth), with no system operation per reuse. Three variants failed: no validation under the latch (writes into a deallocated page), late removal from the set (the file grows to the cap), and no reinitialization of a page whose dead slots leave no room (the rule fails).

## Decision

1. A growth that takes a page from the emptied-page set, or finds an empty page in the lap, **writes into it in place**. It does not deallocate the page, and it holds no header-page latch for it. Only `file_destroy` deallocates OOS data pages.
2. The page is taken under a conditional WRITE fix and validated under that latch: the page is `PAGE_OOS`, it belongs to the file, it holds no record, and it has room for the record. Bestspace hint lookups use the same validation. The latch is held until the caller's write, as for a new page. A page found busy stays in the set; a page found non-empty, retyped, or foreign leaves the set under the latch that shows it; a page found deallocated stays in the set (ADR-0010 decision 3).
3. A taken page leaves the set at once, under the latch it is taken with. The insert also drops it under the same latch.
4. An empty page whose dead slots leave no room for the record is reinitialized as a new OOS page and then reused. The reinitialization is logged redo-only. An undo would set the page type back to unknown, and the page would stay allocated without a type, so no growth could take it again. No undo can target an empty OOS page: chunk deletes are redo-only (ADR-0008), and a page with an INSERT still to undo holds that chunk.
5. Growth order, under the file's growth lock: the emptied-page set, the bestspace sync when the header estimates promise free pages, the lap when the file is unknown, the set again after the lap, then `file_alloc`. The lap READ-checks a page before it WRITE-fixes it, so a page held by a reader does not enter the set as busy.
6. A delete that leaves a page empty removes the page's bestspace entry and adds the page to the emptied-page set only. Empty pages reach inserts through the set. The bestspace cache keeps its fixed number of entries (1,000 for all OOS files) for partly filled pages, because only bestspace hints offer those pages.
7. The vacuum fast path and the emptied-page list it needs are removed: `oos_reclaim_empty_pages`, `vacuum_oos_reclaim_empty_pages`, the sysop commit that collects emptied pages, the thread-local sink, and the `emptied_vpids` parameter of `oos_delete`. The pages a delete empties reach the growth through the set, as ADR-0010 decision 2 requires.
8. Adoption needs the CBRD-27872 measurement against ADR-0010's implementation. INSERT time after churn, including concurrent INSERTs that need a new page, must not be worse, and sector counts and the per-cycle peak page count after churn must not be larger (ADR-0009 decision 4). Result, release builds of `94ed2ea46` (ADR-0010) and `b24fe8741e`, 6 runs of 3 churn cycles per build and row count:

   | Rows | Build | Peak pages, cycles 1 / 2 / 3 | Sectors | UPDATE ms, cycles 2+ (median) |
   | --- | --- | --- | --- | --- |
   | 2,000 | ADR-0010 | up to 1,678 / 1,819 / 1,758 | 32 | 128.8 |
   | 2,000 | this ADR | 2,001 / 2,001 / 2,001 | 32 | 110.8 |
   | 6,000 | ADR-0010 | up to 3,961 / 4,379 / 4,793 | 94 | 385.8 |
   | 6,000 | this ADR | 6,001 / 6,001 / 6,001 | 94 | 334.0 |

   Sector counts are equal. ADR-0010 peaks are snapshots between deallocation and reallocation, so they are lower bounds; this ADR's pages are never deallocated, so its peak is the file's allocated page count, which does not grow after cycle 1. Single and concurrent INSERTs after churn showed no difference. A churn cycle needs about 2,571 fewer page allocations and deallocations, and log records per 1,000 inserts go from 10.2K to 6.2K. Two defects were found and fixed by the measurement: copying the whole set on every growth made a bulk UPDATE 2.6 times slower (`f8cdfca747`), and without decision 6 the file grew 5% after cycle 1 (`b24fe8741e`).

   This measurement predates decisions 9 and 10 and does not cover a vacuum-driven DELETE of more pages than the set holds. For that case, a release-build timing of INSERT after churn on a large file (about 100,000 pages), base against head, was not measured. The evidence for it is the lap-count bound of decision 9 and the debug-build probe cited there.

9. **A growth lap hands the empty pages it finds to the set** (adopted in PR #8493 after its code review, finding U-1). Without the fast path, the pages a vacuum burst empties stay allocated. Once the set reaches its limit (4,096 pages), the file is marked unknown, and a lap that took the first empty page it found left the mark set, so every following growth ran another whole-file lap. When the file is marked unknown (set overflow, set loss, or restart), the lap now works as follows:
   - It walks the data pages from the saved cursor. It proves each page empty under a READ latch, adds the page to the set under that latch, and releases the latch. The set holds only VPIDs. The growth that picks a page re-validates it under a conditional WRITE latch (decision 2).
   - When the set is full, the lap takes the next empty page itself, saves it as the cursor, and stops. The file stays unknown, so a later lap resumes after that page once the set has drained.
   - A lap that walks the whole file clears the mark, as before (ADR-0010 decision 4). After the walk, the growth takes a page from the set. The lap also takes an empty page itself when this growth already found that page busy in the set.

   The cost is about one lap per refill of the set, ceil(E / (limit + 1)) laps for E empty pages that the set does not hold, and about one whole-file walk in total, instead of one lap per growth. With the default limit and 12,000 emptied pages, a debug-build probe ran 2 laps instead of 7,904. The first lap after a restart walks until the set fills instead of stopping at the first empty page. That concentrates the cost in one growth; the total work is not larger.

10. **The set check resumes after the last picked page.** Each pick from the set starts after the previously picked VPID and wraps to the start once, to reach pages added below it while the mutex was released. Within one growth each member is examined at most once, so busy members are passed once, not once per pick, under the bestspace mutex that all OOS files share.

## Consequences

1. Reusing an empty page costs one conditional WRITE fix and an ownership check, with no system operation, no header latch, and no extra log record unless the page needs reinitialization.
2. `SHOW HEAP OOS` and `spacedb` count emptied pages as allocated user pages until they are reused or the file is destroyed. This is already true while a file is idle (ADR-0009 Consequence 1). The file's sector count does not change.
3. The bestspace sync now runs under the growth lock. Growers of one file that queue for the lock run their syncs one after another instead of at the same time. An INSERT runs at most one sync instead of up to two. The measurement in decision 8 covers concurrent INSERTs.
4. The reclaimer API for notified chains (CBRD-27781) no longer returns an emptied-page list. Branches that still call it with one need a rebase.
5. No log record type or storage format changes. The reinitialization uses the existing `RVPGBUF_NEW_PAGE` record, redo-only, as the vacuum dropped-files page does.
6. A failed lookup of the file's header page now fails the INSERT. Before, it fell back to `file_alloc`, which reads the same file header.
7. Tests: an emptied page is reused by the next growth and the file does not grow; a reused page leaves the set at once; a busy page stays a candidate; an empty page with dead slots that cannot fit the record is reinitialized and reused, also after the inserting transaction aborts; restart, then one lap and reuse; set overflow, then a lap. Mutations of late removal, no recheck after the lap, no reinitialization, a reinitialization undone by rollback, and dropping a busy page each fail a test. Removing only the drop at take time fails none, because the insert drops the page under the same latch. A churn of inserts and deletes does not grow the file past its first peak; it fails without decision 6. A crash between the reinitialization and the insert was not tested at proposal; PR #8493 added it (`42637ef730`), alone and with an active undo of the same transaction, and the page stays a valid empty OOS page that the next growth reuses. Emptying more pages than the set holds, with and without a simulated restart, refills every page with at most one lap per refill of the set (`51c9de52fc`).
8. After a set overflow or a restart, the first growths pay for the laps of decision 9 under the file's growth lock: about ceil(E / (limit + 1)) laps in total, each walking on from the saved cursor. Concurrent growers of the file wait for each lap.

## Evidence

- Implementation: `CUBRID/cubrid` branch `CBRD-27925-emptied-set`, `5d7eda23c` (remove the fast path), `b8a7e5d74` (reuse in place), `f8cdfca747` (take set members one at a time) and `b24fe8741e` (decision 6), on PR #8434 head `94ed2ea46`. The branch became [PR #8493](https://github.com/CUBRID/cubrid/pull/8493) for CBRD-28281; at acceptance its head was `5ab9901540`, with `51c9de52fc` (decision 9) and `e255bd9e46` (decision 10).
- Verification before acceptance (2026-11-23): `vimkim/my-cubrid-docs` `cbrd-28281/adr-0011-technical-verification.md`. The longer vacuum drain after an UPDATE in the harness (0.34 s to 2.4 s) came from the removed fast path: its `file_dealloc` log records had filled and closed the next log block, which now waits for other log writes. Continuous churn without waits showed no unbounded growth or vacuum backlog, with equal or smaller sector counts. An audit found no undo that targets an empty OOS page.
- Code review: `vimkim/my-cubrid-docs` `cbrd-28281/code-review-pr8493.md`, finding U-1 (a lap on every growth after an overflow or a restart; at the default limit, 7,904 of 12,000 growths lapped in a debug-build probe).
- Model: `vimkim/my-cubrid-docs` `cbrd-27925/growth-arena/c-reuse-first/REPORT.md` and `OosReuseFirst.tla`.
- Measurement: `vimkim/my-cubrid-docs` branch `docs/CBRD-27872-reuse-measure`, `cbrd-27872/growth-cost-reuse-measurement.md`.

The model is a small finite design model. It does not show that code conforms or how much time is saved.
