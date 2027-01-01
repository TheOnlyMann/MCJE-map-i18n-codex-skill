# MCJE Map i18n Codex Skill

마인크래프트 Java Edition 맵을 한국어로 번역하고 검수하는 Codex 스킬이다. 새 월드에서 번역 문맥을 추출하거나, 기존 리소스팩의 키를 유지하며 한국어 번역을 교정한다.

- [minecraft-map-ko](minecraft-map-ko/SKILL.md)는 작업 범위, 번역 기준, 리소스팩 검증 절차를 정의한다.
- [분석 도구 사용법](minecraft-map-ko/references/analysis.md)은 용어, 대사, 동음 인명, 문맥 일관성, 팩 QA를 다룬다.
- [Parkour Alpine](minecraft-map-ko/references/parkour-alpine.md)과 [Sacred Tree](minecraft-map-ko/references/sacred-tree.md)의 기록은 해당 맵에서만 사용한다.

## 설치

이 저장소는 스킬을 관리한다. 월드 추출과 자동 검증에는 별도의 [translation](https://github.com/TheOnlyMann/translation) Python 도구가 필요하다. 원본 맵과 번역 결과는 포함하지 않는다.

```text
maps/
├── .agents/skills/            이 저장소의 루트
│   └── minecraft-map-ko/
│       ├── SKILL.md
│       ├── agents/
│       └── references/
└── translation/               Python 도구 저장소
    ├── main.py
    ├── analyze.py
    └── requirements.txt
```

새 PC에서는 GitHub 저장소 접근 권한과 Python 3.11을 준비한다. PowerShell에서 원하는 작업 폴더로 이동한 다음 아래 명령을 실행한다. 이미 있는 저장소의 복제 단계는 건너뛴다. 기존 `.agents/skills`에 다른 스킬이 있으면 덮어쓰지 않도록 먼저 확인한다.

```powershell
git clone https://github.com/TheOnlyMann/MCJE-map-i18n-codex-skill.git .agents/skills
git clone https://github.com/TheOnlyMann/translation.git translation
```

분석에는 `translation`의 `0fb5d66`에서 추가된 `analyze.py`가 필요하다. 해당 파일이 없으면 분석 도구가 포함된 버전을 먼저 확보한다. 기존 Anaconda 환경을 쓰는 경우 아래 가상환경 생성은 생략하고 해당 환경의 Python으로 실행한다.

```powershell
Set-Location translation
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py --help
.\.venv\Scripts\python.exe analyze.py --help
Set-Location ..
```

## Codex Desktop에서 사용

두 저장소의 상위 폴더인 `maps`를 프로젝트로 연다. 새 채팅에서 `$minecraft-map-ko`를 명시하고 실제 입력 경로와 작업 범위를 지정한다. 스킬이 보이지 않으면 `.agents/skills/minecraft-map-ko/SKILL.md` 위치를 확인하고 앱을 다시 시작한다.

**월드 추출**

```text
$minecraft-map-ko
translation/world/input/adventure.zip을 분석해 줘.
translation/world/output/adventure에 새 월드와 번역 문맥을 만들고
직접 번역할 문구와 비교 조건으로 보호한 문구를 구분해 줘.
```

**한국어 번역과 검증**

```text
$minecraft-map-ko
translation/world/output/adventure의 translation_units.jsonl을 참고해
ko_kr.json을 작성하고 리소스팩을 재생성해 줘.
한국어 누락과 월드 키 참조를 검사하고 추출 경고를 따로 보고해 줘.
```

**기존 리소스팩 검토**

```text
$minecraft-map-ko
translation/world/input/pack.zip의 원문과 한국어를 비교해 줘.
화자별 말투와 용어 불일치 후보를 근거와 함께 제시하고 파일은 수정하지 마.
```

팩만 제공하면 실제 월드에서의 호출 위치나 대화 분기를 확인하지 못할 수 있다. 자동 QA 이후에도 표지판 줄바꿈, 책의 페이지 넘침, 이름에 의존하는 퀘스트는 게임에서 확인한다.

## 업데이트

`maps`에서 두 저장소를 별도로 갱신한다. 로컬 변경이 있으면 먼저 해당 저장소의 상태를 확인한다.

```powershell
git -C .agents/skills pull --ff-only
git -C translation pull --ff-only
```
