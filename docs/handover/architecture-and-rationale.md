# 아키텍처 및 설계 의도 (Architecture & Rationale)

> 전체 구조 개요는 [docs/architecture.md](../architecture.md), 패치별 버전 적용표는 [docs/patches-and-gotchas.md](../patches-and-gotchas.md)를 함께 참고한다.

## 1. 프로젝트 개요

- **무엇인가:** Sixtar Gate STARTRAIL 버전·네트워크 우회 모드. 오프라인/서버 미구동 환경에서 버전 체크와 서버 통신을 우회하고 즐겨찾기·언락 등 데이터를 로컬 처리한다.
- **종류:** MelonLoader 게임 모드 (Harmony 패치 25개, `NetworkPatches` / `DataPatches` / `UIPatches`).
- **버전 단일 출처:** 현재 버전은 `SixtarBypassMod.cs`의 `ModInfo.Version` 한 곳에서만 관리하며, `MelonInfo` / `AssemblyInfo` / 로그가 모두 이 값을 참조한다.

## 2. 설계 의도와 우회 사유 (Rationale)

- **`PatchAll` 금지 + 격리 적용 (`PatchRegistry`):** Harmony `PatchAll`은 패치 하나가 예외를 내면 뒤 패치가 전부 적용되지 않는다. 게임 업데이트로 타입/파라미터가 바뀌어도 나머지 패치는 살려야 해서 `[assembly: HarmonyDontPatchAll]` + 개별 `try/catch`로 적용한다.
- **`[OptionalPatch]` → `N/A`:** 버전에 따라 없는 메서드를 막는 패치(신버전 전용 6개, 구/신 중 한쪽만 쓰는 `Deserialize*` 2개 중 1개)를 `FAIL/SKIP`로 보고하면 진짜 문제가 묻힌다. 서버 사본 기준 예상 리포트는 **적용 18 / 해당 없음 7**이다 (정적 예상, 인게임 **미확인**).
- **리플렉션 탐색 (`FindType` 및 필드 리플렉션):**
  - `Type.GetType`은 다른 어셈블리의 타입을 어셈블리 한정 이름 없이 찾지 못해 `Assembly-CSharp` 타입에 항상 `null`을 반환한다 → 로드된 어셈블리 전체를 뒤지는 `FindType`(캐시, `Assembly-CSharp` 우선)을 사용한다.
  - 버전별로 사라지는 필드(`Util.tracks` / `RhythmGameUtils.trackDatas`, `runtimeCheck`)는 컴파일 타임 참조 대신 리플렉션으로 접근해, 해당 필드가 없는 버전에서 패치가 JIT 실패하지 않게 한다.
- **Prefix 대체 vs Finalizer 폴백:**
  - 서버 요청 차단은 원본이 실행되면 안 되므로 **Prefix 대체**를 쓴다.
  - 방어용(`LoadFavorites`, `Deserialize*`)은 원본이 정상이면 원본 결과(사용자 데이터)를 살리려고 **Finalizer 폴백**을 쓴다.
  - 곡 목록(`GetTrackDataListFromCSV`)은 **Prefix 대체**를 사용한다(모든 곡을 목록에 노출, 파일에서 CSV 읽기). 원본을 막는 정확한 이유는 **미확인**.
- **`GetRemoteVersion` = 207:** 원격 에셋번들 버전 고정값. 로컬 번들을 최신으로 취급시키려는 값이며 기준은 **미확인**.
- **`MelonGame(null, null)` 유지:** 개발사/게임명을 지정하면 불일치 시 모드가 아예 로드되지 않을 위험이 있어 인게임 검증 없이 바꾸지 않았다. 대신 `ManagerWebRequest` 타입이 없으면(다른 게임) 패치를 시도하지 않는다.
