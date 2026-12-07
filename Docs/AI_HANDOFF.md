# AI 인수인계 — HATI : Undercity (2026-12-07 기준)

> 새 계정의 AI에게: 이 파일을 먼저 읽고, 그다음 `README.md`와 `Docs/COMMIT_CONVENTION.md`를 읽으세요.
> 아래는 지난 세션(2026-11-24 ~ 11-26)에서 정해진 규칙과 진행 상황입니다.

## 1. 프로젝트 한 줄 요약
- **HATI : Undercity** — 컨셉 기획서 『HATI – 남겨진 자들의 기록』 기반, 23세기 셸터 도시 **최하층** 레벨디자인 포트폴리오.
- 엔진: **Unreal Engine 5.8**, 3인칭 액션 어드벤처, 씬 3개.
- 진행 순서: 블록아웃 → 플레이테스트 → 아트 패스. **지금은 블록아웃·테스트 단계** (디테일은 플레이테스트 이후).
- 사용자 역할: 기획/아트 · 배경/테크니컬 아트. 작업 기간 초안 2026-11-24 → 2027-04-07 (마감은 아직 미정).
- 로컬 경로: `E:\Project\UE5_HATI_Undercity`
- 저장소: https://github.com/JiwonEnv/UE5-HATI-Undercity-LevelDesign

## 2. 사용자와 일하는 방식 (중요)
- **모든 설명은 한국어로**, 쉬운 말로. 사용자는 PCG Biome 등을 배우는 중이라 그림/시각 자료로 설명하면 좋아함.
- **커밋 메시지는 한글**: `<타입>(<스코프>): <제목>` — 제목만 보고 무엇을 했는지 알 수 있어야 함. "수정", "업데이트" 같은 막연한 제목 금지.
  - 타입: feat / fix / level / art / docs / refactor / perf / tools / chore / revert
  - 스코프: scene1~3 / dev / blockout / pcg / bp / char / ui / audio / config
  - 제목 50자 이내, 명사형 끝맺음(추가/수정/조정/변경), 마침표 없음. 본문 = 이유 + 결과 + 수치.
  - 자세한 내용: `Docs/COMMIT_CONVENTION.md`
- **브랜치에서 작업 → PR로 main에 병합.** 브랜치 이름은 `<타입>/<영어-케밥>` (예: `art/exposure-setup`).
- 사용자가 직접 고친 내용(Notion 레이아웃 등)은 **반드시 먼저 읽고 보존**한 뒤 수정.

## 3. Git 현재 상태
- 현재 브랜치: `art/exposure-setup` (깨끗함, 원격에 푸시됨)
- **열린 PR #4** "Lumen 노출 범위 확장과 맵별 Post Process Volume 규칙 추가" — 아직 병합 안 됨
  - `chore(config)`: `r.EyeAdaptation.CachedLightingPreExposure=6` (Lumen 캐시 노출 범위 EV -6~14)
  - `art(dev)`: 실외 테스트 맵에 `PPV_Global` 추가 (EV100 10~14), `Tools/setup_post_process.py` 추가
- 병합된 PR: #1 PCG Biome 테스트 맵, #2 커밋 규칙 문서, #3 `_Template` 폴더 정리

## 4. 폴더·맵 규칙
- 우리 작업물은 전부 `Content/HATI/`, 템플릿에서 온 것은 `Content/_Template/` (직접 수정하지 않음).
- 테스트 맵 (`Content/HATI/Maps/Dev`): `L_Dev_ScaleGym`(치수), `L_Dev_Sandbox`(시작 맵), `L_Dev_PCGBiome`(실내), `L_Dev_PCGBiome_Outdoor`(셸터 바깥)
- `Maps/Scenes`(씬 1~3 실제 레벨)는 **아직 비어 있음**.
- 블록아웃 머티리얼 색 규칙, 스케일 기준, 조명·노출 규칙은 README에 정리되어 있음.
- 에셋 이동 시 "Not checked-out or writable" 오류 = LFS `lockable` 때문에 읽기 전용 → 파일 속성에서 해제.
- 재생성 스크립트: `Tools/setup_blockout.py`, `setup_pcg_biome_test.py`, `setup_pcg_biome_outdoor.py`, `setup_post_process.py`
  - 실행: `UnrealEditor.exe HATI_Undercity.uproject -ExecutePythonScript="Tools/<스크립트>.py"`
  - 주의: `-ExecutePythonScript`는 자동 종료됨 → 계속 띄우려면 `unreal.EditorPythonScripting.set_keep_python_script_alive(True)`

## 5. PCG Biome Core 시험 (Experimental)
- 목적: "바이옴" = 자연이 아니라 **환경 구역**(오염 구역 잡동사니, 폐기물 적치장, 거주 구역 잡동사니). 제외 볼륨/스플라인으로 주 동선·엄폐·이동 경로는 비워 둠.
- 플러그인: PCG, PCGGeometryScriptInterop, PCGBiomeCore, PCGBiomeSample (.uproject에서 켬)
- **실내(메시 바닥) 결과: 0개 생성.** 샘플 제너레이터가 `Get Landscape Data`로 점을 뽑기 때문. Volume의 BP 변수는 `Definition`, `Assets`.
- **실외(랜드스케이프) 결과: 성공, 약 16,700개.** Python으로 랜드스케이프를 못 만들어 Biome Sample 지형을 복사함. 사용자는 셸터 바깥에도 Biome을 쓰고 싶어함.
- 다음 할 일(실내): ① Sampler 그래프를 복사해 메시 표면 샘플링으로 바꾸기 또는 ② 평평한 테스트 랜드스케이프로 원래 흐름 확인 → 자체 폐기물 에셋으로 Definition/Asset 제작, 부모-자식 배치.
- 원칙: 플레이테스트 끝날 때까지 `Maps/Scenes`에 Biome 액터 넣지 않기. 실제 채택 시 플러그인을 프로젝트 `Plugins/`에 복사.

## 6. Notion (작업 기록·기획 문서)
새 계정에서는 Notion 커넥터를 다시 연결해야 하고, 해당 워크스페이스 페이지에 접근 권한이 있어야 합니다.
- **허브**: https://app.notion.com/p/42310d86fdd5808685f6f84480ed99f4 (제목 "HATI : Undercity", 공개 게시 중)
  - 허브 레이아웃은 사용자가 직접 다듬었음 → **수정 전 반드시 fetch해서 현재 상태를 보존**.
  - 상단 타일(이미지만): 작업 일지 · 문서 모음 · 아트 디렉션 · 저장소 · PR 목록. 이미지는 열(column) 안에만 넣기.
  - 왼쪽 "📝 docs" 목록은 한 가지 형식으로 통일 (내부 = 멘션, 외부 = 이모지 + 링크).
- **일지 DB** (실제로 한 일): https://app.notion.com/p/42310d86fdd58165b5b8ee6157db3b83
  - 하루 = 한 행. 제목 "2026-11-25 (수)", 속성 날짜/파트(PCG·블록아웃·조명·폴더 구조·Git·PR·문서·설정)/한 줄 요약.
  - 본문: 작업마다 접는 h3 토글 "① 작업 제목" (**"1."로 시작하지 말 것** — 목록으로 바뀜) → 파트 태그 · 유형 · 상태 · PR 링크 → 무엇을/결과/문제와 해결/남은 일 → 마지막에 "## 다음에 할 일" 체크리스트.
  - 일지와 작업을 별도 DB로 나누지 말 것 (사용자가 거부함).
- **작업 계획 DB** (앞으로 할 일, 간트): https://app.notion.com/p/42310d86fdd58192bd89e00b6c45e8e6
  - 7단계 상위 작업(1 기획·레퍼런스 … 7 결과 정리), 날짜는 초안. 일지에 기록하면 해당 계획 항목을 완료로.
- **문서 모음 DB**: https://app.notion.com/p/42310d86fdd58134acabc88e4add0310 — 컨셉/레벨디자인/블록아웃/라이팅/에셋 기획서(대부분 작성 전), PCG Biome Core 가이드, 작업 가이드.
  - 컨셉 기획서는 원본 PDF(이미지 전용 81쪽)에서 요약한 초안, 8장에 확정 필요 항목 체크리스트.
- **아트 디렉션**: https://app.notion.com/p/42310d86fdd581078eb8d383a6fd7bd4 — 무드보드 갤러리 + 색 팔레트/재질 톤/조명 분위기/형태 언어/하지 말 것.
- **작업 가이드**: https://app.notion.com/p/42310d86fdd5811c9226e59600c821f8 — 규칙이 바뀌면 함께 갱신.

## 7. 다음에 할 만한 일
1. PR #4 검토 후 병합
2. 오늘(작업 재개일) 일지 행 추가, 작업 계획 상태 갱신
3. PCG 실내 메시 바닥 문제 해결 (5장 참고)
4. 씬 1 블록아웃 시작 (`Maps/Scenes`)
5. 무드보드 이미지가 생기면 허브의 임시 타일/사이드 이미지 교체
