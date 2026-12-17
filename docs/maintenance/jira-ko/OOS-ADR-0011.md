## OOS-ADR-0011: 빈 OOS 페이지를 반환하지 않고 제자리에서 재사용

- **원제**: Reuse emptied OOS pages in place instead of deallocating them
- **상태**: `accepted` (2026-11-30 OOS 오너가 [CBRD-28281](https://jira.cubrid.org/browse/CBRD-28281) 에서 채택, 구현 [PR #8493](https://github.com/CUBRID/cubrid/pull/8493))
- **Last updated**: `2026-12-17`
- **개정·대체 관계**: `OOS-ADR-0008` 결정 5 끝 문장·결과 7(fast path 유지·공급), `OOS-ADR-0009` 결정 3(vacuum fast path 유지)과 `OOS-ADR-0010` 결정 3(2단계 반환 회수)·결정 4와 결과 1(재시작·오버플로 후 lap)을 개정; `OOS-CONTEXT.md` §4 성장 게이트·vacuum fast path 항목 개정. 2026-11-05 미팅의 fast path 유지 결정을 뒤집는다. 불변식("재사용 가능한 빈 페이지가 있으면 새 섹터를 예약하지 않는다")은 그대로다. `OOS-ADR-0012` (2026-12-17 채택)가 원문 결정 9와 결과 8을 개정해, `unknown` 파일의 성장 한 번은 최대 512쪽만 검사하고 다음 성장이 이어서 검사한다. 그 lap이 끝날 때까지 불변식에 제한된 예외가 있다.
- **관련 CBRD**: [CBRD-28281](https://jira.cubrid.org/browse/CBRD-28281), [CBRD-27925](https://jira.cubrid.org/browse/CBRD-27925), [CBRD-27872](https://jira.cubrid.org/browse/CBRD-27872)
- **원문(GitHub SoT)**: [docs/adr/0011-reuse-emptied-pages-in-place.md](https://github.com/vimkim/cubrid-oos-context/blob/main/docs/adr/0011-reuse-emptied-pages-in-place.md) (기준 커밋 `6c35ce2`)

### 배경

`OOS-ADR-0010` 은 빈 페이지를 찾으면 `file_dealloc` sysop(OOS 헤더 페이지 WRITE 래치 점유)으로 파일 관리자에 반환한 뒤 곧바로 두 번째 sysop의 `file_alloc` 으로 다시 받아 초기화한다. 영구 파일 섹터는 `file_destroy` 에서만 디스크로 돌아가므로 이 반환·재할당 왕복과 헤더 래치 경합, 그리고 vacuum fast path의 빈 페이지 목록 전달(`emptied_vpids`)이 불필요한 비용으로 지적되었다(`OOS-ADR-0010` 후속 2단계 계획). 2026-11-11 제안, 2026-11-23 미검증 항목 검증, 2026-11-30 PR #8493 코드 리뷰(U-1) 반영 후 채택되었다. 채택은 설계 확정이며 PR #8493 병합을 뜻하지 않는다(채택 시점 Draft).

### 결정

1. **반환 없는 제자리 재사용**: 성장 경로가 `emptied-page set` 이나 lap에서 빈 페이지를 찾으면 `file_dealloc` 과 헤더 페이지 래치 없이 **그 자리에서 바로 쓴다**. OOS 데이터 페이지 반납은 `file_destroy` 에서만 수행한다.
2. **조건부 WRITE 래치 아래 검증 및 즉시 제거**: 조건부 WRITE fix로 `PAGE_OOS`·파일 소유·레코드 없음·공간 충분 여부를 검증하고(bestspace 힌트 조회도 같은 검증), 꺼낸 즉시 그 래치 아래에서 집합에서 제거한다. 바쁜 페이지는 집합에 남는다.
3. **redo-only 재초기화**: 삭제된 슬롯으로 공간이 부족한 빈 페이지는 `RVPGBUF_NEW_PAGE` (redo-only)로 재초기화한 뒤 쓴다(빈 OOS 페이지를 대상으로 하는 undo는 존재하지 않음).
4. **성장 순서**: 파일별 성장 잠금 아래에서 집합 → (헤더 추정치가 빈 페이지를 약속하면) bestspace sync → (`unknown` 이면) lap → 집합 재확인 → `file_alloc` 순으로 진행한다.
5. **빈 페이지의 bestspace 캐시 제외**: 삭제 후 빈 페이지는 전역 `OOS_BESTSPACE_CACHE` (1,000칸)에 넣지 않고 집합에만 넣어 반쯤 찬 페이지가 캐시에서 밀려 파일이 5% 커지는 현상을 방지한다.
6. **vacuum fast path 제거**: `oos_reclaim_empty_pages`, `vacuum_oos_reclaim_empty_pages`, `oos_delete` 의 `emptied_vpids` 목록 전달을 제거한다.
7. **lap이 찾은 빈 페이지를 집합에 넘김 (원문 결정 9, PR #8493 리뷰 U-1 반영)**: 파일이 `unknown` (집합 4,096쪽 상한 초과, 집합 유실, 재시작)일 때 lap은 저장된 커서부터 페이지를 READ 래치로 확인해 비어 있음이 증명된 페이지를 **모두** 그 래치 아래에서 집합에 넣는다. 집합에는 VPID만 들어가며, 그 페이지를 꺼내는 성장이 조건부 WRITE 래치로 다시 검증한다. 집합이 가득 차면 lap은 다음 빈 페이지를 직접 가져가 커서로 저장하고 멈추며 `unknown` 을 다시 설정하므로, 집합이 비워진 뒤의 lap이 그 다음 페이지부터 이어간다. 그 결과 lap은 성장마다 1회가 아니라 **집합을 다시 채울 때마다 약 1회**(빈 페이지 E개에 `ceil(E / (limit + 1))` 회), 합계로는 파일 전체를 약 한 번 훑는다. 기본 상한·빈 페이지 12,000쪽 debug 빌드 probe에서 lap 수가 7,904 → 2로 줄었다. 재시작 후 첫 lap은 첫 빈 페이지에서 멈추지 않고 집합이 찰 때까지 걷기 때문에 비용이 한 번의 성장에 몰리지만 전체 작업량은 늘지 않는다.
8. **집합 검사의 재개 (원문 결정 10)**: 집합 검사는 마지막으로 고른 페이지 다음부터 이어서 보고 처음으로 한 번만 되돌아가므로, 바쁜 원소는 고를 때마다가 아니라 성장당 한 번만 지나간다(모든 OOS 파일이 공유하는 bestspace mutex 아래 비용).
9. **측정 (`b24fe8741e` 대 `94ed2ea46`, 2026-11-11)**: DML 로그 레코드 1,000건당 10,166 → 6,241(-39%), `file_alloc`/`file_dealloc` 1,283/240 → 0/0, 대량 UPDATE 중앙값 개선(2,000행 128.8 → 110.8ms, 6,000행 385.8 → 334.0ms), 섹터 수 동일(32 / 94). 이 측정은 결정 9·10 이전이며, 집합 상한을 넘는 vacuum 대량 DELETE 뒤 대형 파일(약 100,000쪽)에서 release 빌드 base 대 head INSERT 시간은 **측정하지 않았다**. 그 경우의 근거는 원문 결정 9의 lap 수 상한이다.

### 검토한 대안 및 채택 전 검증

- **현행 `OOS-ADR-0010` 유지 vs `OOS-ADR-0011` 채택**: `CBRD-28281` 에서 심의한 쟁점은 다음과 같이 정리되었다 — (1) 2026-11-05 미팅의 fast path 유지 결정은 이번 채택으로 변경, (2) 빈 페이지가 재사용·파일 삭제 전까지 할당 상태로 남아 `SHOW HEAP OOS`·`spacedb` 사용 페이지 수가 커지는 점은 정상 동작으로 수용, (3) fast path 제거 후 vacuum drain 시간이 0.34s → 2.4s로 길어진 원인은 fast path의 `file_dealloc` 로그가 다음 로그 블록을 채워 닫아 주던 부수 효과가 사라진 것으로 규명되었고, 대기 없는 연속 churn에서 무한 증가나 vacuum backlog는 없었다(2026-11-23), (4) 재초기화 로그 직후 INSERT 전 크래시는 PR #8493 테스트(`42637ef730`)로 검증되었다.
- **lap이 첫 빈 페이지만 가져가는 방식(채택 전 구현)**: 집합 상한 초과나 재시작 뒤 성장마다 파일 전체 lap이 반복되어(빈 페이지 12,000쪽에서 성장 12,000회 중 7,904회) PR #8493 코드 리뷰 U-1로 지적되어 원문 결정 9로 대체했다.

### 결과 및 영향

- 로그·저장 포맷 변경 없이 DML 중 페이지 반납/할당 sysop과 fast path 배관 코드를 제거한다. 빈 페이지 재사용 비용은 조건부 WRITE fix와 소유 확인뿐이다.
- 집합 상한 초과나 재시작 뒤 첫 성장들이 원문 결정 9의 lap 비용(합계 약 `ceil(E / (limit + 1))` 회)을 파일 성장 잠금 아래에서 부담하며, 같은 파일의 동시 성장은 lap을 기다린다.
- PR #8493은 2026-12-16 `develop` 에 병합되었다(`71fa3bcf84`).
