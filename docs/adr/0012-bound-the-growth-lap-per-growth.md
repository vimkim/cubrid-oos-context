---
id: OOS-ADR-0012
status: accepted
last_updated: 2026-12-17
jira_issues:
  - CBRD-27872
---

# Bound the growth lap per growth, and let an unknown file grow by a bounded amount meanwhile

> **Amends** [ADR-0009](0009-reclaim-empty-pages-before-growth-not-while-idle.md) decision 2 (no new sector while a reusable empty page exists) and the sector check of its decision 4, and [ADR-0011](0011-reuse-emptied-pages-in-place.md) decision 9 and Consequence 8 (a lap walks until the set fills or the file ends). It amends [OOS-CONTEXT.md](../../OOS-CONTEXT.md) §4: the empty-page reclaim invariant, the growth gate, and "Lap for an unknown file".

Accepted by the OOS owner on 2026-12-17 for CBRD-27872. The owner approved the direction on 2026-12-16 (a fixed budget per growth with a resumed cursor, and N = 512 as an internal constant) and the wording after the implementation was measured. PR #8493 (ADR-0011) merged on 2026-12-16; the implementation is engine commit `34018118e4` on top of it, in draft [PR #9299](https://github.com/CUBRID/cubrid/pull/9299). Accepted design does not mean merged code.

## Context

The emptied-page set is in memory only, so after a restart every OOS file is unknown. The first growth of such a file laps: under the file's growth lock it READ-fixes the data pages until the set fills or the file ends. With fewer empty pages than the set holds (4,096), which includes none, that is every data page of the file.

Measured on 2026-12-16 at PR #8493 head `2ed095bb64`, release build, 16 KB pages, 256 MB buffer:

| OOS pages | First INSERT after a restart, page fetches | Time, median (n = 9) | Second INSERT, page fetches |
| --- | --- | --- | --- |
| about 20,000 | 20,081-20,097 | 276 ms | 29 |
| about 80,000 | 80,085-80,101 | 603 ms | 29 |

The fetch count follows the file size. Seven other sessions that needed a new page in the same file waited for that one lap: 247-287 ms and 629-842 ms. The host was shared and loaded, so only the fetch counts compare across runs.

A bound on the pages one growth checks cannot keep ADR-0009 decision 2 as written. A growth that stops before the end of the file does not know whether an empty page lies further on. It must either keep reading or allocate.

## Terms

- **N**: the lap budget, the most data pages one growth checks in the lap.
- **Episode**: the time from a file becoming unknown (restart, set loss, set overflow) until a lap that started after it has covered the file.
- **Step**: the part of an episode's lap that one growth runs.
- **P**: the data pages of the file when the episode ends.
- **Expansion**: one `file_perm_expand`, which reserves sectors when the file has no free page left.

## Decision

1. **A growth of an unknown file runs one step of at most N data pages.** The growth order of ADR-0011 decision 5 is unchanged: the set, the bestspace sync, the lap step, the set again, then `file_alloc`. A growth that takes a page from the set runs no step. The step treats each page as ADR-0011 decision 9 says: empty and busy pages go to the set.
2. **The next step resumes where the last one stopped.** The episode records where its lap started. It walks the sector bitmap in ascending VPID order, wraps at most once, and ends when it is back at its start. If the set is full, the step takes the next empty page itself and stops there, as in ADR-0011 decision 9. Such a page is not lost.
3. **Only a complete lap clears the unknown mark.** If the set lost a page during the episode (overflow or a failed insertion), the file stays unknown and a new episode starts. A step that runs out of budget never clears the mark. A page that becomes empty during an episode enters the set directly (ADR-0010 decision 2).
4. **The invariant becomes:** an OOS file allocates a new page only when it knows of no reusable empty page. In a known file there is then none, so the file reserves no new sector while a reusable empty page exists (ADR-0009 decision 2). During an episode, the file can allocate up to `ceil(P / N)` pages while empty pages that the lap has not reached still exist.
5. **Those pages can cost one expansion.** They come first from the free pages the file already reserved (F). If F is smaller than the number needed, and in particular if F = 0 when the episode starts, the file expands although an unreached empty page exists. One expansion is then enough for the episode while `ceil(P / N)` is not more than the pages of one expansion. With N = 512 this holds up to about 16 million pages (about 250 GB with 16 KB pages). An expansion adds 1% of the file's sectors, at least one, and at most what the partial sector table in the file header page holds (about 500 sectors with 16 KB pages). A larger file can need more than one.
6. **N = 512, an internal constant.** It is not a system parameter. Unit tests can override it, with values of 2 or more: a growth adds at most one page, so a step must check more than one to finish. The measurement of the implementation (see Evidence) gave no reason to change it. The value can change later without a new ADR if decision 5 still holds.
7. **Tests follow decisions 4 and 5.**
   - The page check of ADR-0009 decision 4 is unchanged: the peak stays within the first peak plus max(2 pages, 10%). With N = 512, `ceil(P / N)` is always inside that allowance.
   - A refill with no episode reserves no sector beyond the first peak, as before.
   - A refill that runs during an episode may exceed the first peak by one expansion. The test states that size: `max(1, floor(sectors / 100))` sectors. A later refill of the same size, after the episode has ended and with no restart in between, must add none.

The rule applies to every file that grows through `oos_grow`. Since CBRD-26929 that includes Internal LOB files.

## Consequences

1. After a restart, one growth checks at most N pages in the lap, whatever the file size. Concurrent growers of the file wait for a step, not for a whole-file lap.
2. The lap of a file without empty pages spreads over about `P / N` growths. The total number of page checks is about the same. Each step collects and sorts the sector table again, which costs time in proportion to the file's sectors. At about 80,000 pages this took about 94 µs, 3% of a step, so the implementation does not keep the table for the episode. The budget does not bound this cost: it grows with the file.
3. A multi-chunk INSERT can run one step per chunk that needs a new page. The bound is per growth, not per INSERT.
4. **The allowance is per episode, and a restart starts a new one.** The cursor is in memory, so a server that restarts again before `ceil(P / N)` growths begins at the start of the file each time. Empty pages near the end can then stay unreached, and each such episode can allocate up to its number of growths. This lasts until an episode completes. The empty pages are not lost: the first complete lap finds them.
5. Extra pages are not returned to the disk (ADR-0009 Context). They hold live records, and become reusable when those are deleted.
6. No log record, disk format, system parameter, or SQL behavior changes. The state stays in memory.

## Alternatives not chosen

- **Keep the whole-file lap.** It keeps the invariant exactly, and the first INSERT after a restart keeps scaling with the file.
- **Pace the budget by the free pages (F), to finish the lap before an expansion.** It avoids most expansions, but it still needs the exception when F is small, plus a new file-manager getter and a pacing rule. The gain is at most one expansion per episode.
- **Lap only when a sector reservation is due.** It keeps the sector rule, and moves the whole-file cost to that growth.
- **Save "no empty page" at a clean shutdown.** A clean restart would cost nothing. A crash restart would still lap the whole file, and it needs a header field and a way to detect a crash. It stays possible as a later addition.

The per-allocation bound with a resumed check was first proposed in the review of [PR #7990](https://github.com/CUBRID/cubrid/pull/7990#discussion_r4399899312) (R3).

## Evidence

- Reproduction: the table in Context. It shows the cost of the whole-file lap, not this decision.
- Measurement of this decision, 2026-12-16: engine `34018118e4` against its base `71fa3bcf84`, release builds, 16 KB pages, 256 MB buffer, n = 11 restarts per build and size. The host was shared and loaded, so the fetch counts are the comparison basis and the times are indicative.

  | OOS pages | First INSERT after a restart, page fetches (median), base / new | Time (median), base / new | INSERT during the episode, time (median), base / new |
  | --- | --- | --- | --- |
  | about 20,000 | 20,098 / 600 | 258.0 ms / 11.2 ms | 3.5 ms / 11.7 ms |
  | about 80,000 | 80,102 / 604 | 772.1 ms / 9.5 ms | 1.7 ms / 7.5 ms |

  With 8 concurrent growers after a restart, the slowest took 861.6 ms before and 79.4 ms after at about 80,000 pages (median of 6 rounds). The episode lasted about 157 INSERTs at that size, and INSERTs after it took the normal time.
- Not measured: files above about 80,000 pages, reads from a cold disk, HA replication, and a crash during an episode.
- Expansion size: `file_perm_expand` and `file_create` in `src/storage/file_manager.c`, read at PR #8493 head `efa2811271`. The size limit in decision 5 is computed from that code, not observed.
