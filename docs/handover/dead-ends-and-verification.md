# 실패 이력 및 인게임 검증 체크리스트 (Dead Ends & Verification)

> 현재 상태 (2026-11-22, v1.9.3 작업 기준): **빌드 성공과 게임 DLL 시그니처 정적 대조까지만 했고 인게임 검증은 하지 않았다.**

## 1. 시도했다가 실패한 것들 (Dead Ends)

1. **`HarmonyInstance.PatchAll()`:** 패치 하나 예외로 전체가 중단됨 → `HarmonyDontPatchAll` + `PatchRegistry` 격리 적용으로 대체.
2. **`DeserializeInventoryItemFromCSV`를 Prefix로 통째로 대체:** 반환값만 채우고 private static `Util.inventoryItems`를 안 채워서 `NullReferenceException` 발생 → Unity InputSystem이 예외를 삼켜 **ESC 키 먹통**으로만 보임(콘솔 로그 없음). Finalizer 폴백 + 정적 캐시 채우기로 해결.
3. **`Type.GetType("ItemHelper")`:** 어셈블리 한정 이름 없이는 `Assembly-CSharp` 타입에 항상 `null` → 로드된 어셈블리 전체를 검색하는 `FindType`으로 해결.
4. **곡 목록을 예외 시 부분 결과로 캐시:** 일부 곡만 담긴 목록이 영구 캐시됨 → 불완전/빈 결과는 캐시하지 않도록 수정(v1.9.3).
5. **`BGAOffset`을 현재 로케일로 파싱:** 쉼표 소수점 환경에서 `0`으로 파싱됨 → `InvariantCulture` 우선으로 수정(v1.9.3).
6. **`Util.tracks`/`runtimeCheck`를 컴파일 타임 직접 참조:** 필드가 없는 버전에서 패치 전체가 JIT 실패 → 리플렉션 접근으로 수정(v1.9.3).
7. **로컬 디컴파일 폴더(`Assembly-CSharp/`)를 시그니처 근거로 사용:** 신구 버전이 섞여 틀린 결론을 낼 수 있음(`ManagerUnlock.cs`가 부르는 `SaveUnlockCache`가 `UserAccountModule.cs`에 없음 등) → 실제 DLL 리플렉션으로 대체.
8. **`MelonGame`에 개발사/게임명 지정:** 시도하지 않음(로드 실패 위험, 인게임 검증 필요).

## 2. 다음 작업자에게 (인게임 검증 체크리스트 — 모두 **미확인**)

1. 게임 실행 후 `MelonLoader\Latest.log`의 `Patch Report` 확인: 서버 사본 기준 `적용 18 / 해당 없음 7 / 건너뜀 0 / 실패 0` 이어야 한다. `UserData\SixtarBypass.report.txt`, `SixtarBypass.fingerprint.txt` 생성 여부를 확인한다.
2. 타이틀 진입, 곡 선택 화면(곡 목록 전부 노출, 프리뷰/BGM), 인벤토리 열고 닫기(ESC 먹통 재발 없는지), 즐겨찾기 저장/불러오기를 검증한다.
3. 확인되면 인수인계 문서의 **미확인** 항목(`GetRemoteVersion`=207 기준, 곡 목록 Prefix 대체 사유, 원본 게임 날짜)을 실제 내용으로 바꾸고 [CHANGELOG.md](../../CHANGELOG.md)의 "인게임 검증 안 됨" 문구를 제거하며, GitHub 릴리즈의 pre-release 표시를 해제한다.
4. 게임을 갱신한 경우 로그의 `[Env] 게임 어셈블리가 이전 실행과 다릅니다` 경고와 `SKIP`/`FAIL` 항목부터 본다.
