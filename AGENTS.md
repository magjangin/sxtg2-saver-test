# sxtg2 saver test (AGENTS.md)

> 최종 갱신 2026-11-22 (v1.9.3 작업, 2026-12-01 릴리스 규칙 반영). **빌드 성공과 게임 DLL 시그니처 정적 대조까지만 완료했으며 인게임 검증은 미실시 상태이다.**

Sixtar Gate STARTRAIL의 오프라인·서버 미구동 환경에서 버전 체크와 서버 통신을 우회하고 즐겨찾기·언락 등을 로컬 처리하는 MelonLoader 모드(`SixtarBypassMod.dll`, Harmony 패치 25개)이다.
Unity `2020.3.9f1` Mono x64 / MelonLoader `0.7.3` Open-Beta / .NET Framework 4.7.2 구형 csproj 기반이며, 스팀 라이브러리 밖 수동 사본(`H:\Sixtar Gate STARTRAIL server`)을 대상으로 하므로 Build ID/`.acf` 자동 업데이트 영향을 받지 않는다.

## 핵심 불변 규칙 (Always-On Invariants)

1. **기본 빌드·배포 대상:** `H:\Sixtar Gate STARTRAIL server`(실측 `Assembly-CSharp.dll` 549,888 bytes)를 대상으로 빌드·배포한다(`custom mode` 사본의 `sxtg2.dll`과 혼동 금지).
2. **로컬 디컴파일 신뢰 금지:** `Assembly-CSharp/`(gitignore)는 신구 버전이 혼재되어 있으므로 시그니처 근거로 쓰지 말고, 실제 대상 DLL을 PowerShell 리플렉션으로 열어 확인한다.
3. **`PatchAll` 금지 및 격리 적용:** `[assembly: HarmonyDontPatchAll]`을 유지하고 `PatchRegistry` 개별 `try/catch` 및 `[OptionalPatch]`(`N/A` 보고)로 패치한다.
4. **리플렉션 탐색 & 파라미터 이름 일치:** `Type.GetType` 대신 `FindType`을 쓰고, 버전별 가변 필드(`Util.tracks`, `runtimeCheck` 등)는 리플렉션으로 접근하며, Prefix 파라미터 이름은 원본과 정확히 일치시킨다.
5. **버전 단일 출처:** 현재 버전은 `SixtarBypassMod.cs`의 `ModInfo.Version` 한 곳에서만 관리한다(`MelonInfo`/`AssemblyInfo`/로그/태그 `vX.Y.Z` 연동).
6. **GitHub 릴리스 에셋 규칙:** 빌드된 `.dll` 파일 자체를 개별 에셋으로 첨부한다. zip으로 묶지 않는다(2026-12-01 사용자 지시).

## 빌드 · 테스트 · 실행

```powershell
# 빌드 + 배포 (기본 게임 폴더: H:\Sixtar Gate STARTRAIL server)
.\build.bat
# 게임 폴더 지정 또는 pause 생략(자동화)
.\build.bat "D:\Games\Sixtar Gate STARTRAIL"
$env:NO_PAUSE=1; .\build.bat
# 배포 없이 빌드만 (Git Bash에서는 /nologo 대신 -nologo 사용)
dotnet build "sxtg2 saver test\sxtg2 saver test.csproj" -c Release
```

- **산출물 및 배포 경로:** `sxtg2 saver test\bin\Release\SixtarBypassMod.dll` → `<GameDir>\Mods\SixtarBypassMod.dll` (새 `.cs`는 와일드카드 자동 포함).
- **인게임 검증:** 아직 미실시. 실행 후 `MelonLoader\Latest.log` (`적용 18 / 해당 없음 7 / 건너뜀 0 / 실패 0`), `UserData\SixtarBypass.report.txt`, `SixtarBypass.fingerprint.txt`를 확인해야 한다.

## 상세 문서 라우팅 (docs/handover/)

| 문서 | 다루는 내용 |
| --- | --- |
| [environment-and-build.md](docs/handover/environment-and-build.md) | 게임 사본 2종 비교(`server`/`custom mode`), 런타임·참조 경로, 빌드/배포 명령, GitHub 릴리스 규칙 |
| [architecture-and-rationale.md](docs/handover/architecture-and-rationale.md) | 프로젝트 개요, `PatchRegistry`·`[OptionalPatch]`·리플렉션·Prefix/Finalizer·`MelonGame(null, null)` 설계 사유 |
| [hooks-and-pipeline.md](docs/handover/hooks-and-pipeline.md) | Melon 특성, `OnInitializeMelon`~`PrintReport` 주입 파이프라인, 패치 구조, 서버 사본 실측 시그니처 발췌 |
| [dead-ends-and-verification.md](docs/handover/dead-ends-and-verification.md) | 실패 이력 8건(ESC 먹통 등 Dead Ends) 및 다음 작업자용 인게임 검증 체크리스트 |
| [README.md](README.md) · [CHANGELOG.md](CHANGELOG.md) | 저장소 소개 및 버전별 변경 이력 |
| [docs/architecture.md](docs/architecture.md) · [docs/patches-and-gotchas.md](docs/patches-and-gotchas.md) | 기존 아키텍처 개요 및 전체 패치 버전 적용표·리플렉션 확인 스니펫 |
