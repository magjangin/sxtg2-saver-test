# 환경 · 게임 사본 · 빌드 및 릴리스 (Environment & Build)

> 기준 시점: 2026-11-22 (v1.9.3 작업, 2026-12-01 릴리스 규칙 추가). **"실측"** = 디스크에서 직접 읽은 값, **"미확인"** = 인게임으로 확인해야 하는 항목.

## 1. 저장소 정보

- **원격 저장소:** GitHub `magjangin/sxtg2-saver-test` (`origin`)
- **로컬 미러:** `H:\local-repos\sxtg2 saver test.git` (remote 이름 `local`)
- **참고 문서:** [README.md](../../README.md), [CHANGELOG.md](../../CHANGELOG.md)

## 2. 게임 버전 및 고정 여부

두 개의 게임 폴더가 있고 **이 모드는 `server` 사본을 대상으로 빌드·배포한다** (csproj `GameDir` 기본값, `build.bat` 배포 경로).

| 폴더 | 용도 | `Assembly-CSharp.dll` (실측) | `Mods\` 내용 |
| --- | --- | --- | --- |
| `H:\Sixtar Gate STARTRAIL server` | **이 모드의 빌드 참조 + 배포 대상** | 549,888 bytes, 수정 2026-08-15 | `SixtarBypassMod.dll` |
| `H:\Sixtar Gate STARTRAIL custom mode` | 별개 커스텀 모드(`sxtg2.dll`) 사본. 이 저장소 산출물이 아님 | 479,232 bytes, 수정 2025-11-15 | `sxtg2.dll` |

- 둘 다 스팀 라이브러리 밖의 수동 사본이라 스팀 자동 업데이트(Build ID/`.acf`)의 영향을 받지 않는다. 원본 게임 버전/날짜는 **미확인**.
- 호환 목표: 2022-02-02 ~ 2022-08-04 배포 버전.
- **주의:** 두 폴더의 DLL이 서로 다른 버전이다(예: `UpdateChecker.Check`가 한쪽은 2개, 다른 쪽은 3개 인자). 다른 폴더에서 빌드하려면 `build.bat "<게임 폴더>"` 또는 `/p:GameDir=`를 지정한다.

## 3. 런타임 백엔드 및 참조·디컴파일 경로

- **엔진 / 로더:** Unity **Mono** / Unity `2020.3.9f1` / x64 / MelonLoader `0.7.3` Open-Beta (실측: custom mode `Latest.log`). 게임 폴더의 `MelonLoader\net472\`에 있는 `MelonLoader.dll`, `0Harmony.dll`을 참조한다.
- **게임 관리 어셈블리 참조:** `<GameDir>\Sixtar Gate STARTRAIL_Data\Managed\` (`Assembly-CSharp`, `UnityEngine*`).
- **모드 빌드 사양:** 산출물 `SixtarBypassMod.dll`, 타깃 .NET Framework 4.7.2, **구형 csproj** (SDK-style 아님). `dotnet build`가 그대로 동작함(실측, .NET SDK 10.0.401).
- **로컬 디컴파일 주의:** `Assembly-CSharp/`(gitignore, Lyrebird Studio 저작물)은 시그니처 근거로 믿지 말 것. 신구 버전이 섞여 있다(`ManagerUnlock.cs`가 부르는 `SaveUnlockCache`가 `UserAccountModule.cs`에 없음). 시그니처는 실제 DLL을 PowerShell 리플렉션으로 열어 확인한다 → [docs/patches-and-gotchas.md](../patches-and-gotchas.md)의 스니펫 참고.

## 4. 빌드 명령 및 배포 경로

```powershell
# 빌드 + 배포 (기본 게임 폴더: H:\Sixtar Gate STARTRAIL server)
.\build.bat
# 게임 폴더 지정 / 자동화(pause 생략)
.\build.bat "D:\Games\Sixtar Gate STARTRAIL"
$env:NO_PAUSE=1; .\build.bat
# 배포 없이 빌드만
dotnet build "sxtg2 saver test\sxtg2 saver test.csproj" -c Release
```

- 산출물 `sxtg2 saver test\bin\Release\SixtarBypassMod.dll` → `<GameDir>\Mods\SixtarBypassMod.dll`.
- 참조 경로는 csproj `GameDir` 하나다. 새 `.cs` 파일은 와일드카드로 자동 포함된다.
- Git Bash에서 `dotnet`에 `/nologo`를 주면 경로로 변환되므로 `-nologo`를 쓴다.

## 5. GitHub 릴리스 배포 규칙

- 릴리즈는 GitHub Releases에 `SixtarBypassMod.dll`을 첨부하고, 태그 `vX.Y.Z` = `ModInfo.Version`을 사용한다. 변경 이력은 [CHANGELOG.md](../../CHANGELOG.md)에 기록한다.
- **GitHub 릴리스에 배포할 때는 빌드된 `.dll` 파일 자체를 릴리스 에셋으로 올린다.** zip으로 묶어 올리지 않는다.
- 여러 DLL이 필요하면 각 `.dll`을 개별 에셋으로 첨부한다. (2026-12-01 사용자 지시)
