# 핵심 훅 시그니처와 주입 파이프라인 (Hooks & Pipeline)

> 전체 패치 표 및 PowerShell 리플렉션 시그니처 확인 스니펫은 [docs/patches-and-gotchas.md](../patches-and-gotchas.md)를 참고한다.

## 1. Melon 특성 및 주입 파이프라인

- **Melon 특성:**
  - `MelonInfo(typeof(SixtarBypassMod), ModInfo.Name, ModInfo.Version, "Hwa-young-wang")`
  - `MelonGame(null, null)`
  - `HarmonyDontPatchAll`
- **주입 파이프라인:**
  1. `OnInitializeMelon`
  2. `LogGameAssemblyFingerprint` (MVID 기록/비교)
  3. `IsTargetGameLoaded` (`ManagerWebRequest` 타입 존재 여부 확인)
  4. `ApplyContainer(Network/Data/UI)` (컨테이너의 `[HarmonyPatch]` 중첩 클래스를 자동 순회)
  5. `PrintReport` (콘솔 + `UserData\SixtarBypass.report.txt`)

## 2. 패치 구조 및 바인딩 규칙

- 각 패치 클래스는 `Prepare()`(대상 탐색, 없으면 `false`) / `TargetMethod()` / `Prefix|Finalizer` 구조를 따른다.
- **주의:** Prefix 파라미터 이름은 원본 메서드의 파라미터 이름과 같아야 Harmony가 정상 바인딩한다.

## 3. 서버 사본 실측 시그니처 (발췌)

대상: `H:\Sixtar Gate STARTRAIL server\Sixtar Gate STARTRAIL_Data\Managed\Assembly-CSharp.dll`

- `ManagerWebRequest.FetchServer(Action<bool> onComplete)`
- `ManagerWebRequest.RequestItemUnlock(string _itemID, Action<bool> onComplete)`
- `ManagerWebRequest.GetHighScoreList(TrackWithLevel twl, Action<ScoreList> callback)`
- `ManagerWebRequest.GetUnityQuestServer()` / `ManagerWebRequest.GetUnityQuestServer(Action<URLPort> onComplete)` (오버로드 2개)
- `UserAccountModule.LoadUnlockCache() -> SXGT_UnlockCache`
- `UserAccountModule.SaveUnlockCache(SXGT_UnlockCache uc)`
- `UserAccountModule.LoadFavorites() -> SXGT_Favorites`
- `CheckTutorial(...) -> bool`
- `Util.GetTrackDataListFromCSV()`
- `Util.DeserializeItemInfoFromCSV() -> Dictionary<string, List<UnlockableItemInfo>>`
- `UpdateChecker.Check(Action onLatestVersion, Action onRequireUpdate)`

> 전체 표는 [docs/patches-and-gotchas.md](../patches-and-gotchas.md)를 확인한다.
