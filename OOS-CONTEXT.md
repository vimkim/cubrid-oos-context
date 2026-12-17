# CUBRID OOS (Out-of-row Overflow Storage) — Normative Specification

> Normative specification and single source of truth for required CUBRID OOS behavior.
> Official company JIRA mirror (one-way sync from this SoT): [CBRD-28315](https://jira.cubrid.org/browse/CBRD-28315) (Sub-task of [CBRD-26357](https://jira.cubrid.org/browse/CBRD-26357)).
> Last updated: 2026-12-17 (normative change: [ADR-0012](docs/adr/0012-bound-the-growth-lap-per-growth.md) accepted; a growth of an unknown OOS file checks at most 512 pages, and §4 states the bounded growth this allows until the lap completes). Implementation observations carry their own evidence dates and revisions.

## Authority and reading paths

Requirements in this file are **normative** unless explicitly marked proposed, historical, or outside the stated release scope. An accepted design is a requirement, even when an observed implementation has a conformance gap. Source code establishes behavior at that revision; JIRA establishes ticket workflow state. Neither silently changes accepted requirements.

Keep all required behavior in this canonical file and read it completely when the `cubrid-oos-context` skill loader selects a specification-dependent task. The loader owns file override, complete-read, fingerprint, and reuse policy. Follow these additional pointers only when their condition applies:

| Read when | Reference |
|---|---|
| Comparing an engine/PR with requirements, diagnosing an issue, or checking implementation progress | [Implementation observations](docs/reference/implementation-observations.md): one maintained entry per issue, with dated revision evidence; reverify before making a current-state claim |
| Explaining a superseded rule, earlier milestone, alternative, or optimization proposal | [Design history](docs/reference/design-history.md): non-normative snapshots and proposals |
| Preparing test data or choosing regression coverage | [Test recipes](docs/reference/test-recipes.md): examples and scenarios, with expectations derived from this specification |
| Discussing CDC/flashback historical images | [Historical-value vocabulary](CONTEXT.md), [ADR-0004](docs/adr/0004-durable-oos-supplemental-images.md), [ADR-0005](docs/adr/0005-defer-oos-history-from-the-11-5-merge.md), and [ADR-0007](docs/adr/0007-run-deferred-cdc-regressions-in-qa-regression-only.md); apply the release scope in §5 |
| Needing rationale for page enumeration, LOB eligibility, Expand, the boot storage-format check, reclaim after finality, idle empty-page return, the emptied-page set, in-place reuse, or the bounded lap | [ADR-0001](docs/adr/0001-oos-page-enumeration-non-numerable.md), [ADR-0002](docs/adr/0002-oos-lob-locator-demotion.md), [ADR-0003](docs/adr/0003-oos-expansion-is-opt-in.md), [ADR-0006](docs/adr/0006-reject-pre-stamp-databases-at-boot.md), [ADR-0008](docs/adr/0008-reclaim-oos-chains-after-the-delete-is-final.md), [ADR-0009](docs/adr/0009-reclaim-empty-pages-before-growth-not-while-idle.md), [ADR-0010](docs/adr/0010-arm-growth-reclaim-with-emptied-pages.md), [ADR-0011](docs/adr/0011-reuse-emptied-pages-in-place.md), or [ADR-0012](docs/adr/0012-bound-the-growth-lap-per-growth.md), respectively |

The reference documents contain evidence and rationale. They do not add hidden requirements or replace a complete read of this file. Historical text in a linked report is interpreted under the accepted requirements here.

### Core Terminology

| Term | Definition |
|---|---|
| OOS-backed attribute | A row value represented by an inline stub; a schema column is only eligible |
| OOS value | Complete serialized attribute bytes, excluding chunk headers |
| OOS file / page | `FILE_OOS`; slotted data pages of `DB_PAGESIZE`; at most one file per heap |
| OOS chunk record | One slotted-page record: OOS header plus a payload fragment |
| OOS value chain | One or more chunk records holding one complete value |
| OOS OID | Physical 8B chunk OID: volid 2B, pageid 4B, slotid 2B |
| Head OOS OID | Stub's OID of chunk index 0 |
| Next-chunk link | Header link to the following chunk: its OID and identity stamp |
| OOS inline stub | 24B: head OID 8B, full length 8B, packed head identity stamp 8B |
| Full length | Total serialized value length, excluding all chunk headers |
| HAS_OOS / IS_OOS | Record MVCC flag / attribute VOT flag; true iff the record contains a stub / this entry is a stub |
| OOS Expand | Record-level, eager replacement of every stub; `HEAP_GET_CONTEXT.expand_oos` → `heap_record_replace_oos_oids` |
| OOS Resolve | Attribute-level, lazy value retrieval; `heap_attrvalue_read_oos_inline` → `oos_read` |
| OOS Read | Storage-level `oos_read` reconstructs one chain; distinct from Resolve |
| OOS inline target | Configured byte threshold, or the automatic aligned four-record heap-capacity target, independent of unfill (§1) |
| OOS Demotion | INSERT/UPDATE moves largest eligible values until the target or candidate exhaustion (§1) |
| Numerable file | Tracks allocation order for nth-page access (`file_numerable_find_nth`) |
| Bestspace sync | Tier-3 page sampling recharges hints after cache/best[] misses (§2) |
| Sector-bitmap walk | Enumerates partial/full bitmap data pages (`file_get_all_data_sectors`) rather than nth-page order |
| Mark-delete | Numerable deallocation flags a page-table entry; skipping accumulated entries makes `find_nth` O(n) per call |
| Emptied-page set (빈 페이지 후보 집합) | Per-VFID in-memory set of pages that became empty; arms the growth gate; loss contract in §4 |
| Growth-gate sweep, lap (성장 게이트 sweep) | Incremental cursor-resumed bitmap reclaim at the single growth point, at most 512 pages per growth (§4) |
| Episode (unknown 구간) | Time from a file becoming unknown until a lap that started after it has covered the file (§4) |
| Reclaim intent (회수 의도) | Postponed `(OOS VFID, head OOS OID, head stamp)` that runs the reclaimer only after its deciding transaction or sysop commits (§4) |
| OOS reclaimer (회수기) | Redo-only, rerunnable deletion of a dead value chain: read from the head, delete from the tail, head last (§4) |

---

## 1. What is OOS?

OOS separates large variable-length attribute values from heap records into a dedicated file. The compact heap record holds inline stubs; access to small attributes avoids reading large values. A heap file has at most one lazily created `FILE_OOS` file.

### Trigger Conditions — Largest-First Demotion (CBRD-26776; physical target CBRD-27057)

At INSERT/UPDATE, `heap_attrinfo_determine_disk_layout` applies an incremental demotion policy:

1. **Record gate:** demote only when `header_size + payload_size + mvcc_extra > heap_oos_inline_target_size()`. Use the same target for the trigger and stop. `STORAGE FORCE_OUTLINE` values are selected before this gate (below).
2. **Eligibility:** `is_variable && column_size > OR_OOS_INLINE_SIZE` (strictly greater than **24B**), excluding `STORAGE FORCE_INLINE` columns (below). Demotion must shrink the value's representation. This is type-agnostic, including BLOB/CLOB **locator bytes**; the external LOB payload stays in the LOB subsystem. The OOS serialization path preserves inline-path `db_elo_copy_with_prefix` semantics before writing the locator (ADR-0002).
3. **Order and stop:** consider ordinary candidates before `STORAGE PREFER_INLINE` candidates (§ below); within each group sort by size descending. Demote one at a time, subtracting `column_size` and adding 24B. Stop when the record is at or below the target or candidates are exhausted. Smaller eligible values may remain inline.
4. **Exhausted candidates:** a record may remain above the target. Keep selected values OOS-backed and apply the bigone guard below. With no candidates and no retained stubs, `has_oos` stays false; an ordinary inline record (for example 14KB) remains valid, and a record over the bigone threshold is rejected as below.

`oos_trigger_threshold` configures the same byte threshold for the record gate and demotion stop (CBRD-28062). Its default, `0`, selects the PostgreSQL-style four-record physical-capacity calculation below. Zero never disables OOS. The value is a plain byte count without size units. It applies to user classes only: system-class rows always use the automatic target, so catalog placement never depends on the setting. This matters because `serial_update_serial_object` rewrites a `_db_serial` row in place; a raised target would move an OOS comment back inline, grow the row, and fail NEXT VALUE on a full page (owner decision, 2026-11-19, after review). An explicit value must be from the automatic target through `heap_Maxslotted_reclength` for the database's page size, so the parameter can only raise the target. With the current layout, the range is 988B through 3,948B on a 4KiB page, 2,012B through 8,044B on an 8KiB page, and 4,060B through 16,236B on a 16KiB page. Record sizes are multiples of 4, so a value acts as if rounded down to a multiple of 4. Reject an invalid value during startup, after the database page size is known (server start, createdb, emergency patch). Restore does not check it, because it lays out no records and a failure after the volumes are overwritten would leave a half-restored database; the next ordinary start checks it.

This is a static server parameter. Changes require a server restart or a new standalone process. CS INSERT, UPDATE, and loaddb use the destination server's value. SA operations and SA loaddb use their local process configuration. Existing configuration-section precedence applies, including `[standalone]` overrides. Use matching settings across HA nodes and SA tools when the same placement policy is wanted. Replica apply stores the master image without applying its own demotion threshold; after failover, new writes use the new master's setting.

Changing the setting does not rewrite stored rows. Reads continue to follow each record's OOS flags. INSERT and UPDATE use the newly configured target when laying out a record. Column STORAGE policies and the final bigone guard remain in force at every setting. At the maximum, eligible values in a row larger than the heap limit still move to OOS. A row that remains too large is rejected.

The automatic PostgreSQL-style four-record physical-capacity target is:

```text
records_per_page = 4
page_capacity = heap_nonheader_page_capacity()
oos_inline_target = ALIGN_BELOW(
  (page_capacity - records_per_page * SPAGE_SLOT_SIZE) / records_per_page,
  HEAP_MAX_ALIGN)
```

`heap_nonheader_page_capacity()` excludes the slotted-page header, heap chain record, and its slot. Reserve four user-record slots before dividing, then align down. Exclude `heap_hdr->unfill_space`: this physical target is independent of heap unfill, just as PostgreSQL `MaximumBytesPerTuple(4)` excludes relation fillfactor. Page selection still obeys configured unfill; the formula is not a promise to pack four records on every page.

Current 16KB I/O layout:

```text
IO_PAGESIZE                     16,384B
DB_PAGESIZE                     16,344B (40B file-I/O reservation)
heap_nonheader_page_capacity()  16,268B
four user slots                     16B
(16,268 - 16) / 4 = 4,063B; ALIGN_BELOW(4,063, 4) = 4,060B
```

Four target-sized records fit: `4 × (4,060 + 4) = 16,256 ≤ 16,268`. The next aligned size does not: `4 × (4,064 + 4) = 16,272 > 16,268`. Neither the I/O-page quarter (4,096B) nor raw `DB_PAGESIZE/4` (4,086B) is the accepted target.

**Conservative estimate:** compare using pre-loop `header_size`, recomputed once after demotion. Payload decreases and the header cannot grow, so this is an overestimate: at a VOT BYTE↔SHORT↔INT boundary the loop may over-demote by at most one value, but cannot under-demote relative to that estimate. The final guard still requires a valid slotted-page record or rejection. Worked examples are in [test recipes](docs/reference/test-recipes.md#demotion-worked-examples); former gate/floor values are in [history](docs/reference/design-history.md#supersession-timeline).

### Per-column STORAGE policy (CBRD-26912, CBRD-26067, CBRD-27259)

`STORAGE` applies only to normal attributes of a class; CLASS, SHARED, and VCLASS attributes reject every clause (CBRD-26979). A column persists at most one policy flag (`SM_ATTFLAG_OOS_STORAGE_MASK`). A fixed type is never demoted, so `DEFAULT` and `FORCE_INLINE` both name its default, persist nothing, and print no DDL clause.

| Clause | Variable type | Fixed type |
|---|---|---|
| `DEFAULT`, `PREFER_OUTLINE` | No flag: ordinary candidate | `DEFAULT` accepted; `PREFER_OUTLINE` rejected |
| `PREFER_INLINE` | `SM_ATTFLAG_OOS_PREFER_INLINE` | Rejected |
| `FORCE_INLINE` | `SM_ATTFLAG_OOS_FORCE_INLINE` | Accepted, no flag |
| `FORCE_OUTLINE` | `SM_ATTFLAG_OOS_FORCE_OUTLINE` | Rejected |

- **`PREFER_INLINE`** is an accepted soft hint for the CUBRID 11.5 OOS merge. Its values remain eligible but sort after ordinary candidates, descending by size within each group; demote them as a last resort. Its sole storage-policy effect is the primary sort key in `heap_attrinfo_determine_disk_layout`.
- **`FORCE_INLINE`** (accepted 2026-11-05) forbids demotion: its values are never candidates. A record kept large by them stays inline when it fits; otherwise the bigone guard below rejects the write, whether or not other values were demoted. Never ignore `FORCE_INLINE` to avoid that rejection.
- **`FORCE_OUTLINE`** (accepted 2026-11-05) forces demotion: before the record gate, select every non-NULL value larger than `OR_OOS_INLINE_SIZE` (24B), even when the record is below the target. NULL and smaller values stay inline. If the record still exceeds the target, ordinary demotion of the remaining candidates follows.

Every policy is followed by the ordinary bigone guard.

**Policy changes (accepted 2026-11-05):** ALTER does not relocate stored values; a policy applies when a write lays out the record. A change that gains `FORCE_INLINE` first lays out every existing row under the new policy and fails with `ER_HEAP_OOS_OVERPASS_MAXOBJ_SIZE` if any row would be rejected; it still moves no value (accepted 2026-11-11, PR #8416 review). The check reads the class and every partition and subclass that inherits the column, and it sees every row that exists under its `SCH_M_LOCK`, including rows committed after the ALTER transaction's snapshot; committed deletes are skipped (accepted 2026-11-16, PR #8416 review). Without this check, a value already in OOS that cannot fit inline would make every later UPDATE of its row, and loading its unloaded data, fail. `MODIFY`/`CHANGE` without a `STORAGE` clause keeps the policy while the new type is variable and drops it for a fixed type; a later change back to a variable type does not restore it. An explicit fixed-type `DEFAULT` or `FORCE_INLINE` clears any flag. **Open:** under §3 chain reuse, whether an UPDATE that does not assign a `FORCE_INLINE` column keeps a stub demoted before the policy change. Decide when CBRD-27230 is implemented; the 2026-11-05 inclination is to change such stubs as little as possible.

### bigone Rejection (CBRD-26937, CBRD-27259)

A non-system-class row laid out by `heap_attrinfo_transform_to_disk_internal` is rejected when it would need `REC_BIGONE` (accepted 2026-11-09, replacing the 2026-11-05 allowance of non-OOS `REC_BIGONE`, which existed only because testcases depended on it). The heap layer itself does not check, so writers that skip this layout can still store `REC_BIGONE`: SA compactdb (CBRD-27924), HA replica apply (`xlocator_repl_force` stores the master image), and system-class and root-class (class object) records. OOS stubs combined with `REC_BIGONE` overflow were already unsupported. Large fixed-length values such as `BIT(n)`, or many ≤24B variable values, may keep a demoted record above the bigone threshold. DDL does not check this: `CREATE`, `ALTER ... ADD`/`MODIFY`/`CHANGE`, `UNDER` and `LIKE` accept a class whose fixed-length part alone exceeds the threshold, so every write to it is rejected. A DDL-time check is follow-up work under CBRD-27259, to finish before `feature/oos-merge` merges into `develop` (PR #8416 review, 2026-11-11). `CHAR` is variable-length since CBRD-26663 (verified at PR #7990 head `dcbf09e`) and follows ordinary eligibility. In `heap_attrinfo_transform_to_disk_internal`, reject **after demotion and before any OOS chain insert**:

```text
if (heap_is_big_length(expected_size) && (has_oos || !oid_is_system_class(class_oid)))
  er_set(ER_HEAP_OOS_OVERPASS_MAXOBJ_SIZE); return S_ERROR;
```

The error is `ER_HEAP_OOS_OVERPASS_MAXOBJ_SIZE` (-1388 at PR #7990 head `dcbf09e`, 2026-10-27; numbers shift with `develop` merges). The rejection boundary is `heap_Maxslotted_reclength` (~16KB), not the OOS inline target. OOS-backed records between the target and that boundary are valid when candidates run out. Running the gate before `heap_attrinfo_insert_to_oos` avoids orphan chains on rejection.

**Size estimate and scope (accepted 2026-11-09):** `expected_size` includes the full MVCC header (`OR_MVCC_MAX_HEADER_SIZE`), so a later header change on UPDATE or DELETE cannot turn an accepted record into `REC_BIGONE`. Records within that header slack are rejected even though they would fit today. The causes are `STORAGE FORCE_INLINE` values, large fixed-length values, or many ≤24B values. The earlier `ER_HEAP_BIGONE_WITHOUT_OOS` notification is withdrawn.

---

## 2. Architecture & Design

An OOS file uses slotted pages so multiple chunk records can share a page. Values larger than one page form chains; file/page hints and identity checks serve different roles.

### Record Binary Layout

```text
Heap record: MVCC header | variable offset table (VOT) | fixed columns | variable area
VOT entry: offset_value (30 bits) | RESERVED (1 bit) | IS_OOS (1 bit)
  OR_VAR_BIT_OOS = 0x1: set -> 24B stub at the offset; clear -> inline value
Stub: head OOS OID (8B) | full length (8B bigint) | identity stamp (8B packed LSA)
  OR_OOS_INLINE_SIZE = 24
MVCC flags: bit 0 insert ID; bit 1 delete ID; bit 2 prev-version LSA;
  bit 3 HAS_OOS (OR_MVCC_FLAG_HAS_OOS = 0x08); bit 4 reserved
```

MVCC header-size lookup uses only the lower three bits (`idx & 0x07`); HAS_OOS is metadata and does not change header size.

### Multi-Chunk OOS Chain

When a column value exceeds one OOS page, it's split into chunks stored as a linked list:

```
Insertion order (reverse):
  chunk_2 (tail of value) -> inserted first, next link = NULL
  chunk_1 (middle)        -> inserted second, next link = chunk_2 OID and stamp
  chunk_0 (head of value) -> inserted last, next link = chunk_1 OID and stamp

  Heap record's inline stub stores the head OOS OID and identity stamp of chunk_0.

Read order (forward):
  Follow chain: chunk_0 -> chunk_1 -> chunk_2 -> reassemble value

Each OOS chunk record (32-byte header followed by payload):
  total_data_length (4B) | chunk_index (4B) | next-chunk OID (8B; NULL last)
  next-chunk stamp (8B LOG_LSA; NULL last) | identity_stamp (8B LOG_LSA)
  payload fragment (variable length)

total_data_length is the complete OOS value length and excludes every OOS record header.
```

Each chunk stores the page LSA captured under its write latch before that insert is logged. Stamps are per chunk, not chain-wide; the stub stores the head's stamp and each next link stores the following chunk's stamp (ADR-0008). Insert redo restores the stored stamps from the logged image; a chunk delete has no undo (§4). Pack the stub stamp into one bigint; the header stores raw `LOG_LSA`. Recreate test databases built with older unreleased layouts and use matching install artifacts; boot refuses databases formatted before the storage-format stamp (§5).

**Accepted identity checks (CBRD-26950):** validate the expected head stamp before returning payload or deleting a chain. Under the head latch, tolerate deallocated/retyped pages and missing/reused slots without interpreting another page type as a slotted page. Reads reject stale references with `ER_HEAP_OOS_CORRUPTED_RECORD`, rather than returning another occupant's bytes. The reclaimer compares the head stamp with its reclaim intent and each next chunk's stamp with the link; an absent, deallocated, retyped, or mismatching head is a clean no-op, and the same at a continuation ends the remaining chain. Continuation fixes tolerate deallocated/retyped pages like the head fix. Matching malformed/non-head references and operational failures are errors. Stub parsing, extraction, and replica fixup respect the VOT-defined field width before reading/writing the 24B stub. The stub writer checks the actual `*ptr_varvals` write position, preserving `S_DOESNT_FIT` grow-and-retry behavior.

**Accepted logging policy (2026-09-09):** stamp uniqueness across slot reuse and retry safety require logged operations. Supported no-logging bulk loads may repeat a stamp because skipped appends do not advance page LSA; callers cannot rely on stale-reference discrimination there. Check actual `log_is_no_logging`, not the startup parameter: SA `loaddb --no-logging` enables it after startup. This exception does not weaken the logged guarantee or authorize unsafe stale-reference producers; no alternative identity mechanism is selected.

**Accepted eager-cleanup policy (2026-09-09; amended by ADR-0008):** the reclaimer skips absent/reused heads silently. Eager cleanup completes DML and records a reclaim intent that runs at commit; a skip there emits a diagnostic, and successful calls leave no stray error stack. Matching malformed heads remain errors; operational failures make the reclaimer rerun (§4). Repair progress has one [CBRD-26950 entry](docs/reference/implementation-observations.md#cbrd-26950-identity-stamp-repair).

### Best Page Policy (3-Tier Bestspace — CBRD-26658)

OOS file page 0 holds `OOS_HDR_STATS`: best[10] hints and space estimates, persisted as non-logged hints. The independent `OOS_BESTSPACE_CACHE` uses dual hash tables (VFID→entry, VPID→entry) and its own mutex rather than heap's `bestspace_mutex`.

```text
oos_find_best_page()
  Fix header (WRITE latch), load best[] hints
  -> global VFID cache -> best[10] circular hints
  -> fix candidate with CONDITIONAL_LATCH (zero wait)
  -> on miss, reach the single growth point through the growth gate (§4); under the
     file's growth lock it runs oos_stats_sync_bestspace() (sample pages, max 20%,
     100-page limit; recharge hints/cache and retry) when the header estimates
     promise free pages
```

Fit checks compare `rec_length` directly with `spage_max_space_for_new_record`; its result already accounts for the new slot. Delete/rollback evicts stale VPID cache entries through `oos_stats_del_bestspace_by_vpid`. Recovery rediscovers free space through sync; correctness must survive lost non-logged hints. Conditional latches avoid waiting while choosing a candidate.

**Accepted enumeration (ADR-0001):** `FILE_OOS` is a non-numerable permanent file. Tier-3 sync enumerates pages with a sector-bitmap walk (`file_get_all_data_sectors`), using VPID-based resume rather than nth-page order. Install this before per-page vacuum deallocation. The bitmap is a frozen private-memory snapshot and concurrent deallocation is permitted throughout the walk:

- Fix read-only sampled pages with `OLD_PAGE_MAYBE_DEALLOCATED`; skip `ER_PB_BAD_PAGEID` and count skipped-deallocated-page observations.
- Keep the actual insert/write path on plain `OLD_PAGE`: targeting a freed page there is a bug.
- Use the file manager's bitmap metadata without adding a per-page chain or per-allocation enumeration WAL.

Rationale and rejected alternatives are in [ADR-0001](docs/adr/0001-oos-page-enumeration-non-numerable.md); implementation evidence is under [CBRD-26831](docs/reference/implementation-observations.md#cbrd-26831-page-enumeration).

---

## 3. CRUD Flows

### INSERT

`heap_insert` → `heap_attrinfo_determine_disk_layout` applies §1 demotion/rejection. Create the associated OOS file if absent, then `oos_insert` each selected value and obtain its head OOS OID plus stamp. Build the heap record with 24B stubs, per-attribute IS_OOS flags, and record HAS_OOS; insert it with `spage_insert`. Log both heap and OOS inserts when logging is enabled.

### SELECT: Resolve and Expand

Read the heap record and its flags. Attribute-layer consumers use **Resolve**:
`heap_attrinfo_read_dbvalues` → `heap_attrvalue_read_oos_inline` → `oos_read`, reconstructing only accessed OOS-backed attributes.

Raw-byte consumers require **Expand**: `heap_record_replace_oos_oids` replaces every stub and rebuilds the whole `RECDES`, gated by `HEAP_GET_CONTEXT.expand_oos`. Choose Expand when shipping bytes in client `LC_COPYAREA`, re-inserting into another heap, comparing record bytes, or parsing through `OR_BUF`. Fixed/header/CHN-only or existence checks and attribute-layer consumers use the cheap fetch.

### Visible-version fetch family (CBRD-26847)

These fetchers funnel into `heap_get_visible_version_internal`. Expand is opt-in, as accepted by [ADR-0003](docs/adr/0003-oos-expansion-is-opt-in.md):

| Function | Expands? | Consumer contract |
|---|---|---|
| `heap_get_visible_version` | No | Attribute layer / fixed / header / existence |
| `heap_get_visible_version_expand_oos` | Yes | Raw record bytes |
| `heap_scan_get_visible_version` | No | Heap scan; attribute layer resolves lazily |
| `heap_get_last_version` | No | UPDATE/DELETE latest-version fetch via attribute layer |

New callers must justify the fetch contract. The `_expand_oos` suffix signals that the resulting `RECDES` may leave the attribute layer. The caller census and unloaddb/compactdb gap are maintained under [CBRD-26847](docs/reference/implementation-observations.md#cbrd-26847-fetch-contract-census) and [CBRD-26948](docs/reference/implementation-observations.md#cbrd-26948-raw-byte-fetch-gap).

### UPDATE ownership and chain reuse (CBRD-27230)

**Accepted on 2026-08-13:** reuse existing OOS value chains for attributes **not assigned by the UPDATE statement**. Preserve their entire 24-byte stub, including head OOS OID, length, and identity stamp; reuse requires neither value comparison nor a read/reinsert of those values. Assigned attributes follow ordinary demotion and insertion, even if assigned an equal value.

**Ownership invariant:** an OOS value chain is owned by the newest logical record version that references it. Older versions hold borrowed references through their undo images. Release a dropped chain exactly once through the committing UPDATE's notification, consumed by vacuum, or through vacuum's removal of the row's last version (REMOVE path). Undo images are never a deletion source.

1. Plan reused stubs, newly inserted values, and the list of dropped chain references.
2. Write the new heap record and retain the previous record **as-is** in undo, including its stubs, for rollback and snapshot readers.
3. At UPDATE time, record the dropped `(head OOS OID, expected identity stamp)` pairs in a postpone; statement and savepoint rollback cancel it. The postpone runs after `LOG_COMMIT_WITH_POSTPONE` and appends **`RVOOS_NOTIFY_VACUUM`**; restart recovery reruns it when that record is durable. The notification is an MVCC record logged under the UPDATE's explicit MVCCID; vacuum consumes it only when no active snapshot is older than that MVCCID, then runs the reclaimer (§4). Transaction rollback discards the postpone. Remove the UPDATE undo-image forward-walk deletion path. This postpone (A', accepted 2026-11-05) replaces the earlier commit hook before `logtb_complete_mvcc` (ADR-0008).
4. The reclaimer's CBRD-26950 identity checks make reruns idempotent. Identity checks alone cannot decide whether a shared chain was dropped: borrowed and live stubs can have the same stamp.
5. Include a marker item per reused attribute in replication and replica-side fixup; preserve replica-local OOS references (§4).

DELETE's REMOVE path and the SA/non-MVCC eager path keep their roles but record reclaim intents instead of deleting chunks (§4). Eager cleanup compares old and new references so a chain retained by the post-image survives. Commit notifications do not authorize deleting borrowed chains while older snapshots can still read them.

This supersedes the M1 always-new-chain/exclusive-version ownership rule and the older sharing-check proposal. Acceptance does not establish implementation completion. See the [CBRD-27230 evidence entry](docs/reference/implementation-observations.md#cbrd-27230-update-chain-reuse) and [historical M1 flow](docs/reference/design-history.md#m1-update-and-vacuum).

### DELETE

In MVCC mode, `heap_delete` sets the delete ID and writes the record back to the heap page. Retain stubs and their chains for older readers until vacuum. Do not Resolve OOS values in place: expansion may exceed the 16KB heap-page limit. The SA/non-MVCC eager path records a reclaim intent that runs at commit.

---

## 4. Recovery, Replication & MVCC

### Recovery & Replication Invariants

1. **WAL completeness:** with logging enabled, log every OOS insert/delete and recover the last committed transaction state. The §2 no-logging exception omits recovery and stamp-uniqueness guarantees.
2. **Undo correctness:** UPDATE/DELETE undo retains the previous record as-is with its OOS inline stubs, rather than expanded values. Rollback restores that record with live referenced chains. Snapshot reads reconstruct it via `prev_version_lsa` → undo `RECDES` → `oos_read`; keep borrowed chains alive until MVCC-safe reclamation. Undo is a read/rollback source, never an OOS deletion source.
3. **No orphan chains after UPDATE:** use the accepted §3 ownership and postponed notification contract for dropped chains; retain reused chains. Remove the historical forward-walk mechanism rather than assuming old/new references are disjoint.
4. **DELETE safety:** retain stubs and chains until vacuum can safely remove the row's last version. Do not Resolve OOS values in place during heap DELETE.
5. **Replication completeness:** supply enough information for the replica to reconstruct equivalent values and correct **replica-local** references. Master and replica OOS OIDs may differ.
6. **File association:** each heap file has at most one OOS file; its VFID is stored in the heap header.
7. **No undo of OOS reclaim:** an OOS chunk delete is redo-only and runs only after the transaction or sysop that decided it commits ([ADR-0008](docs/adr/0008-reclaim-oos-chains-after-the-delete-is-final.md)). A slot it frees is reusable at once; no undo writes a deleted chunk back.

### Replication References

The replica performs its own `oos_insert` for newly written values and fixes the heap stub with its own head OOS OID and identity stamp; master physical references must not become replica storage references. The accepted UPDATE-reuse design adds per-attribute reuse markers and replica-side fixup using the replica's retained chain. Value equality is the guarantee, not OID equality.

### Vacuum + OOS

In MVCC mode, UPDATE/DELETE retain chains needed by old readers; cleanup occurs only after visibility permits it. The accepted cleanup sources are committed UPDATE notifications for dropped chains and REMOVE for a row's last version; both run the OOS reclaimer. REMOVE removes the heap record and records the reclaim intent in one sysop; `log_sysop_commit` runs it. The reclaimer reads the chain from the head with the §2 identity checks, stops at the first absent, deallocated, retyped, or mismatching slot, and deletes from the tail with the head last, using redo-only records. After an error or a crash it reruns from the head until the chain is gone; it never drops an error while chunks remain. The SA/non-MVCC eager path records its intent at DML time, runs it at commit, and follows §2 diagnostic policy.

**Reclaim error policy (fail-stop; accepted 2026-11-05 for the first implementation, ADR-0008):** a failed reclaim of a committed intent is never reported as done. The server stops before the postpone is marked run, and restart recovery reruns the durable postpone; no persistent retry queue exists. A user interrupt must not stop a reclaim. Vacuum's notification consumer follows the same rule, except that a shutdown interruption (`ER_INTERRUPTED`) leaves the log block unfinished so vacuum processes it again.

Deleting a **chunk record** frees a slot, which is reusable at once. Reusing an empty **page** is a separate requirement below; no OOS data page of a live file is returned to the file manager. The old forward-walk implementation and its dates/functions live in [design history](docs/reference/design-history.md#m1-update-and-vacuum), with issue-specific progress in [CBRD-26668](docs/reference/implementation-observations.md#cbrd-26668-vacuum-integration) and [CBRD-27237](docs/reference/implementation-observations.md#cbrd-27237-rollback-and-vacuum).

### Empty-Page Reclaim Invariant (CBRD-26786; accepted 2026-08-28)

Every fully emptied OOS data page is reused before its file reserves a new sector: an OOS file reserves a new sector only when no reusable empty page exists **right now** (ADR-0009 decision 2), with one bounded exception while a lap of an unknown file is in progress ([ADR-0012](docs/adr/0012-bound-the-growth-lap-per-growth.md), below). This is an invariant, including the SA/non-MVCC eager path; cache coverage or a best-effort vacuum optimization is insufficient. Returning a page while its file receives no allocation is **not** required ([ADR-0009](docs/adr/0009-reclaim-empty-pages-before-growth-not-while-idle.md), 2026-11-05). Since [ADR-0011](docs/adr/0011-reuse-emptied-pages-in-place.md) (accepted 2026-11-30), an emptied data page is **never deallocated while its file lives**: only `file_destroy` deallocates OOS data pages, and the file's next growth writes into the page in place. `SHOW HEAP OOS` and `spacedb` count such pages as allocated until they are reused. Tests check reuse before growth within a small page allowance, not an idle page-count drop.

The growth gate delivers the invariant ([ADR-0010](docs/adr/0010-arm-growth-reclaim-with-emptied-pages.md) as amended by ADR-0011 and ADR-0012):

- **No vacuum fast path:** ADR-0011 removed it (`oos_reclaim_empty_pages`, `vacuum_oos_reclaim_empty_pages`, and the emptied-page list of `oos_delete`), reversing ADR-0009 decision 3. Neither the reclaimer nor vacuum deallocates a page. A delete that leaves a page empty removes the page's bestspace entry and adds the page to the emptied-page set only, not to the bestspace cache, whose fixed entries stay for partly filled pages.
- **Growth gate:** at the file's single growth point (`oos_grow` since PR #8493; `oos_alloc_page_with_reclaim` before it), use a per-VFID, non-evicting in-memory state `{emptied pages, unknown, lap progress}` under the bestspace mutex. A page enters the emptied-page set where it becomes empty: the chunk delete or recovery delete that leaves it with no record, or any other path that leaves an allocated data page empty. A chunk delete that leaves records on its page arms nothing. One growth per file runs at a time and holds the growth lock through `file_alloc`, in this order: the set, the bestspace sync when the header estimates promise free pages, one lap step when the file is unknown, the set again, then `file_alloc`. Take a set member under a conditional WRITE fix and validate it under that latch: `PAGE_OOS`, owned by the file, no record, and room for the record; bestspace hint lookups validate the same way. Write into the page in place under that latch, which is held until the caller's write; take no header-page latch and run no deallocation for it. A taken page leaves the set at once under that latch, and an insert into a set page also removes it under its WRITE latch. A busy page stays in the set; a page found non-empty, retyped, or foreign leaves it under the latch that shows that; a page found deallocated stays. An empty page whose dead slots leave no room for the record is reinitialized with a redo-only `RVPGBUF_NEW_PAGE` and then reused; no undo can target an empty OOS page (ADR-0008). The set check resumes after the last picked page and wraps to the start once, so within one growth each member is examined at most once under the bestspace mutex that all OOS files share.
- **Lap for an unknown file:** after a restart, a failed set insertion, or overflow of the set limit (4,096 pages), mark the file unknown. Each growth that finds no page in the set or through the bestspace sync then runs one **step** of the lap (ADR-0012): it walks the sector bitmap in VPID order from where the last step stopped and checks at most **512 data pages** (an internal constant). It READ-checks each page, hands every page it proves empty to the set under that latch (the set holds only VPIDs; the growth that picks one re-validates it under the WRITE latch), and adds busy pages to the set. When the set is full, the step takes the next empty page itself and stops there. The lap wraps at most once and ends at its start. Only a lap that covers the whole file clears the mark, and only if the set lost no page since the lap started (overflow or a failed insertion); otherwise the file stays unknown and a new lap starts. An exhausted budget or an error never clears the mark. Hint loss costs laps, never a page; bitmap and on-disk emptiness are authoritative. The gate is the guarantee (ADR-0009).
- **Bounded growth during an episode (ADR-0012):** an episode lasts from the file becoming unknown until a lap that started after it completes. During it, a growth whose step finds no empty page allocates a new page although an empty page may lie further on: at most `ceil(P / 512)` pages per episode for a file of P data pages. They come first from pages the file already reserved. If those run out, or none is free at the start, the file can expand, once per episode for files up to about 16 million pages (about 250 GB at 16 KB pages). An expansion is `max(1, floor(sectors / 100))` sectors, at most about 500. Lap progress is in memory, so a restart before the lap completes starts a new episode with its own allowance. Tests allow this one expansion for a refill that runs during an episode, and none for a later refill of the same size after it.

No LSA reclaim gate defers an empty page: ADR-0008 removed its only reason, the undo of chunk deletes into that page. The removed rule is kept in [design history](docs/reference/design-history.md#reclaim-before-adr-0008). The [ADR-0001 non-numerable enumeration contract](#best-page-policy-3-tier-bestspace--cbrd-26658) is the prerequisite. Revision-specific PR evidence and historical implementation caveats are maintained under [CBRD-26786](docs/reference/implementation-observations.md#cbrd-26786-empty-page-reclaim).

---

## 5. File Lifecycle, Security & Release Scope

### File Lifecycle and TDE

Destroy the associated OOS file when its heap is destroyed on DROP TABLE (`oos_remove_file`). For TDE-enabled classes, apply the class encryption algorithm to an existing OOS file and to a lazily created OOS file **before publishing its VFID**. OOS pages must not leak plaintext. BLOB/CLOB demotion moves locator bytes only; OOS chunk deletion does not delete external LOB files, whose lifecycle remains with the LOB layer (ADR-0002).

### CDC/Flashback: Deferred from the 11.5 Merge

**Accepted on 2026-09-22, ADR-0005:** defer the complete CBRD-26939 OOS-history change from PR #7990 and the CUBRID 11.5 OOS merge: durable supplemental images, reader behavior, compatibility changes, activation machinery, new CDC error handling, and the associated CCI update. Keep disk compatibility **11.5**. Introduce neither an artificial 11.6 disk level nor a per-database activation state to preserve unreleased feature artifacts. Recreate pre-release feature databases/logs when storage/log formats change; those artifacts have no cross-revision compatibility guarantee. Boot enforces recreation with a storage-format stamp ([below](#storage-format-boot-check-adr-0006)).

**Changed 2026-10-27, [ADR-0007](docs/adr/0007-run-deferred-cdc-regressions-in-qa-regression-only.md) (QA agreement):** `cbrd_27064` and `cbrd_27075` are disabled on `develop` CI (private-ex PR #4210 moves them to `shell/_25_unstable/`, which gha-ci skips) and keep running in the QA regression until CBRD-26939 implements OOS + CDC. Do not rewrite their expectations or mask their failures there. Close engine PR #7897 and CCI PR #112 while preserving history, branches, and research; retain PR #7990's testcase PRs for independent non-CDC expectation corrections. The unrelated intermittent `issue_11202_temp_volume_create` failure stays outside this decision.

The PR #7990 correction uses an additive revert and ordinary fast-forward commits. Its decision forbids force-push, amend, rebase, and history rewrite for that correction. After local verification/review, run full PR CI; the two CDC cases now report in the QA regression instead. This is PR #7990 scope, not a Git policy for this documentation repository.

[ADR-0004](docs/adr/0004-durable-oos-supplemental-images.md) retains durability analysis as evidence and a **candidate direction**. Its compatibility/activation contract is superseded for this merge. Encoding, publication ordering, reader failure behavior, and compatibility enforcement require future redesign; the earlier durable-image direction is not an accepted implementation contract. For CDC/flashback discussion, also read [CONTEXT.md](CONTEXT.md) and [ADR-0005](docs/adr/0005-defer-oos-history-from-the-11-5-merge.md).

### Storage-Format Boot Check (ADR-0006)

**Accepted 2026-10-27, [ADR-0006](docs/adr/0006-reject-pre-stamp-databases-at-boot.md):** `disk_format()` stamps `DISK_STORAGE_FORMAT_REVISION` (1 = OOS) into each volume header's `storage_format` (formerly `reserved0`, 0 in earlier 11.x builds). Boot and the emergency patch require equality on volume 0 right after mounting it, before DWB/log recovery, else `ER_BO_INCOMPATIBLE_STORAGE_FORMAT`; `deletedb` does not check. Bump the revision when an unreleased change makes existing databases unreadable. The stamp is not a disk level or activation state, has no upgrade path, and is one-way (older builds still open stamped databases). Page types are append-only (`PAGE_OOS`/`PERF_PAGE_OOS` last). [Evidence](docs/reference/implementation-observations.md#cbrd-26357-storage-format-boot-check).

### Deferred Capabilities and Proposals

The accepted OOS design uses separate value chains per attribute and has no OOS-layer compression requirement, PEEK mode, cross-row/content-equality deduplication, or across-page compaction. Ordered page-fix/deadlock work and broader compression remain future work. Proposed multi-attribute storage, section latches, and CHAR eligibility changes are not accepted requirements. See [design history](docs/reference/design-history.md#proposals-and-deferred-optimizations) for their rationale and dates; UPDATE-unassigned chain reuse is already accepted in §3.

---

## Writing Conventions

- Use the glossary's terms precisely: **OOS OID** names a physical chunk OID, **head OOS OID** names the stub's OID, and **OOS inline stub** names the full 24B representation rather than a pointer/OID.
- Distinguish **OOS value**, **chunk record**, and **value chain**. Use **OOS-backed attribute** for a row value; a schema column is eligible and may remain inline. Use **OOS subsystem** for the whole feature.
- Keep **Expand** (record), **Resolve** (attribute), and **Read** (storage) distinct. Avoid “bulk externalization” for accepted demotion, “indexed/ordered file” for numerable, “full scan/refill” for bestspace sync, “data-sector scan” for sector-bitmap walk, and “full sweep” for cursor-resumed reclaim.
- Describe the gate as the **configured OOS inline target**, whose automatic default is the PG-style four-record heap target, derived by `heap_oos_inline_target_size()` independently of unfill; state eligibility as `> OR_OOS_INLINE_SIZE` (24B). Former `DB_PAGESIZE/8`/512B and raw quarter-page rules are historical.
- Use the accepted [UPDATE ownership invariant](#update-ownership-and-chain-reuse-cbrd-27230); label exclusive-version ownership as historical M1.
- Use **reclaim intent** for the postponed decision and **OOS reclaimer** for the redo-only deletion; neither is a rollback or an undoable cleanup sysop.
- Add a space between inline code and Korean text: `` `oos_read` 는 ``.
- Label implementation, proposal, and history; accepted design does not establish implementation or merge completion. Cite dated observations for progress claims.
- Use `OOS-ADR-NNNN` (e.g., `OOS-ADR-0001` through `OOS-ADR-0012`) when referencing ADRs in JIRA, PRs, and reviews; keep `accepted` and `proposed` status and each ADR's `last_updated` date explicit, and sync changes to [CBRD-28315](https://jira.cubrid.org/browse/CBRD-28315) per [JIRA sync workflow](docs/maintenance/jira-sync.md).
