<p align="center">
  <img src="assets/logo.svg" width="120" height="120" alt="InkOS Logo">
  <img src="assets/inkos-text.svg" width="240" height="65" alt="InkOS">
</p>

<h1 align="center">자율 소설 집필 CLI AI 에이전트</h1>

<p align="center">
  <a href="https://www.npmjs.com/package/@actalk/inkos"><img src="https://img.shields.io/npm/v/@actalk/inkos.svg?color=cb3837&logo=npm" alt="npm version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
  <a href="https://nodejs.org/"><img src="https://img.shields.io/badge/node-%3E%3D20.0.0-brightgreen.svg" alt="Node.js"></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-5.x-3178C6.svg?logo=typescript&logoColor=white" alt="TypeScript"></a>
</p>

<p align="center">
  <a href="README.md">中文</a> | <a href="README.en.md">English</a> | <a href="README.ja.md">日本語</a> | 한국어
</p>

---

소설을 자율적으로 집필하고, 감사하고, 퇴고하는 오픈소스 CLI AI 에이전트 — 사람이 검토하는 게이트를 통해 제어권을 유지합니다. LitRPG, 진급 판타지, 이세계, 로맨타지, SF 등 다양한 장르를 지원합니다. 이어쓰기, 스핀오프, 팬픽, 스타일 모방 워크플로우가 내장되어 있습니다.

**InkOS Studio 출시!** — `inkos studio`를 실행하면 로컬 웹 워크벤치가 시작됩니다. 책 관리, 챕터 검토 및 편집, 실시간 집필 진행 상황, 시장 레이더, 분석, AI 탐지, 스타일 분석, 장르 관리, 데몬 제어, 진실 파일 편집 — CLI의 모든 기능을 이제 시각적으로 사용할 수 있습니다.

**영어 소설 집필 네이티브 지원!** — 전용 페이싱 규칙, 피로 단어 목록, 감사 차원을 갖춘 10개의 영어 내장 장르 프로파일. `--lang en`을 설정하고 바로 시작하세요.

## 빠른 시작

### 설치

```bash
npm i -g @actalk/inkos
```

### OpenClaw로 사용하기 🦞

InkOS는 [OpenClaw](https://clawhub.ai/narcooo/inkos) 스킬로 게시되어 있어, 호환 에이전트(Claude Code, OpenClaw 등)에서 호출할 수 있습니다:

```bash
clawhub install inkos          # ClawHub에서 설치
```

npm으로 설치하거나 레포를 클론한 경우, `skills/SKILL.md`가 이미 포함되어 있어 ClawHub 별도 설치 없이 🦞가 직접 읽을 수 있습니다.

설치 후, Claw는 `exec`을 통해 InkOS 원자 명령어와 컨트롤 서피스 작업(`plan chapter` / `compose chapter` / `draft` / `audit` / `revise` / `write next`)을 `--json` 출력으로 구조화된 의사결정에 활용할 수 있습니다. 권장 흐름은 `author_intent.md` 또는 `current_focus.md`를 업데이트하고, `plan` / `compose`를 실행한 뒤 `draft`와 전체 `write next` 파이프라인 중 선택하는 것입니다. [ClawHub](https://clawhub.ai)에서 `inkos`를 검색해도 찾을 수 있습니다.

### 설정

**옵션 1: 전역 설정 (권장, 최초 1회)**

```bash
inkos config set-global \
  --lang en \
  --provider <openai|anthropic|custom> \
  --base-url <API 엔드포인트> \
  --api-key <API 키> \
  --model <모델명>

# provider: openai / anthropic / custom (OpenAI 호환 프록시는 custom 사용)
# base-url: API 공급자 URL
# api-key: API 키
# model: 모델명
```

`--lang en`은 모든 프로젝트의 기본 집필 언어를 영어로 설정합니다. `~/.inkos/.env`에 저장됩니다. 이후 새 프로젝트는 별도 설정 없이 바로 작동합니다.

**옵션 2: 프로젝트별 `.env`**

```bash
inkos init my-novel     # 프로젝트 초기화
# my-novel/.env 편집
```

```bash
# 필수
INKOS_LLM_PROVIDER=                               # openai / anthropic / custom (OpenAI 호환 API는 custom 사용)
INKOS_LLM_BASE_URL=                               # API 엔드포인트
INKOS_LLM_API_KEY=                                 # API 키
INKOS_LLM_MODEL=                                   # 모델명

# 언어 (전역 설정 또는 장르 기본값 사용)
# INKOS_DEFAULT_LANGUAGE=en                        # en / zh / ko

# 선택
# INKOS_LLM_TEMPERATURE=0.7                       # 온도
# INKOS_LLM_MAX_TOKENS=8192                        # 최대 출력 토큰
# INKOS_LLM_THINKING_BUDGET=0                      # Anthropic 확장 사고 예산
```

프로젝트 `.env`는 전역 설정을 덮어씁니다. 덮어쓸 필요가 없다면 생략하세요.

**옵션 3: 멀티 모델 라우팅 (선택)**

에이전트별로 다른 모델 할당 — 품질과 비용의 균형:

```bash
# 에이전트별로 다른 모델/공급자 할당
inkos config set-model writer <model> --provider <provider> --base-url <url> --api-key-env <ENV_VAR>
inkos config set-model auditor <model> --provider <provider>
inkos config show-models        # 현재 라우팅 확인
```

명시적으로 설정되지 않은 에이전트는 전역 모델로 폴백합니다.

### v0.6 업데이트

**구조화 상태 + 훅 거버넌스 + 길이 거버넌스**

장편 소설 집필의 세 가지 구조적 문제를 해결합니다: **20챕터 이후 컨텍스트 비대로 인한 속도 저하 및 400 에러** (Settler 전체 주입 → JSON 델타 + 선택적 검색), **훅이 축적만 되고 해소되지 않아 이행률 ~0%** (Planner 스케줄링 + Settler 사각지대 수정 + 감사 부채 추적), **단어수 50%+ 이탈 및 노멀라이저의 챕터 파괴** (LengthSpec + 안전망).

- 파이프라인이 10개 에이전트로 업그레이드: Planner, Composer, Observer, Reflector, Normalizer 추가
- 진실 파일이 `story/state/*.json`으로 이동 (Zod 검증); Settler가 전체 마크다운 대신 JSON 델타 출력; 기존 책 자동 마이그레이션
- Node 22+에서 관련성 기반 검색을 위한 SQLite 시간 메모리 데이터베이스
- Planner가 훅 진행과 이행 스케줄링을 위한 `hookAgenda` 생성; Settler 작업 집합이 휴면 부채까지 포함하도록 확장
- 가짜 훅 진행을 방지하는 `mention` 시맨틱; 훅 부채를 감사하는 `analyzeHookHealth`; 중복 훅을 차단하는 `evaluateHookAdmission`
- 길이 거버넌스: `LengthSpec` + 파괴적 정규화에 대한 안전망이 있는 Normalizer 단일 패스 교정
- 사용자 `INKOS_LLM_MAX_TOKENS`가 전역 캡 역할; `llm.extra`의 예약된 키 자동 제거
- 챕터 간 반복 탐지, 대화 중심 가이던스, 영어 변형 브리핑, 다중 캐릭터 장면 저항
- 챕터 요약 중복 제거, ESM node:sqlite 수정, 전각 괄호 지원 통합
- 이중 언어 CLI 출력 및 로깅

### 첫 번째 책 쓰기

영어 장르 프로파일은 기본적으로 영어를 사용합니다. 장르를 선택하고 바로 시작하세요:

```bash
inkos book create --title "The Last Delver" --genre litrpg     # LitRPG 소설 (기본 영어)
inkos write next my-book          # 다음 챕터 집필 (전체 파이프라인: 초고 → 감사 → 퇴고)
inkos status                      # 상태 확인
inkos review list my-book         # 초고 검토
inkos review approve-all my-book  # 일괄 승인
inkos export my-book --format epub  # EPUB 내보내기 (스마트폰/킨들에서 읽기)
```

언어는 기본적으로 장르별로 설정됩니다. `--lang en` 또는 `--lang zh`로 명시적으로 덮어쓸 수 있습니다. `inkos genre list`로 모든 사용 가능한 장르와 기본 언어를 확인하세요.

<p align="center">
  <img src="assets/screenshot-terminal.png" width="700" alt="터미널 스크린샷">
</p>

---

## 영어 장르 프로파일

InkOS에는 10개의 영어 네이티브 장르 프로파일이 내장되어 있습니다. 각 프로파일에는 장르별 규칙, 페이싱, 피로 단어 탐지, 감사 차원이 포함됩니다:

| 장르 | 주요 메커니즘 |
|------|-------------|
| **LitRPG** | 수치 시스템, 성장 스케일링, 스탯 진행 |
| **진급 판타지** | 성장 스케일링, 수치 시스템 불필요 |
| **이세계** | 시대 고증, 세계 대비, 문화적 이방인 |
| **선협** | 성장 스케일링, 경지 진행 |
| **시스템 아포칼립스** | 수치 시스템, 생존 메커니즘 |
| **던전 코어** | 수치 시스템, 성장 스케일링, 영토 관리 |
| **로맨타지** | 감정 아크, 듀얼 POV 페이싱 |
| **SF** | 시대 고증, 기술 일관성 |
| **타워 클라이머** | 수치 시스템, 층 진행 |
| **코지 판타지** | 저강도 페이싱, 편안함 우선 톤 |

이중 언어 창작자를 위해 5개의 중국 웹소설 장르(현환, 선협, 도시, 공포, 기타)도 지원합니다.

모든 장르에는 **피로 단어 목록**이 포함됩니다 (예: LitRPG의 경우 "delve", "tapestry", "testament", "intricate", "pivotal") — 감사자가 이를 자동으로 플래그하여 산문이 다른 AI 생성 소설처럼 읽히지 않도록 합니다.

---

## 주요 기능

### 33차원 감사 + AI 흔적 제거

연속성 감사자 에이전트는 모든 초고를 33개 차원에서 검사합니다: 캐릭터 기억, 자원 연속성, 훅 이행, 아웃라인 준수, 서사 페이싱, 감정 아크 등. 내장된 AI 언어 감지가 "LLM 특유의 어투" — 과다 사용 단어, 단조로운 문장 패턴, 과도한 요약 — 를 자동으로 잡아냅니다. 감사 실패 시 자동 퇴고 루프가 시작됩니다.

AI 흔적 제거 규칙이 Writer 에이전트 프롬프트에 내장되어 있습니다: 피로 단어 목록, 금지 패턴, 스타일 지문 주입 — 소스에서 AI 흔적을 줄입니다. `revise --mode anti-detect`는 기존 챕터에 전용 안티 탐지 재작성을 실행합니다.

### 스타일 복제

`inkos style analyze`는 참조 텍스트를 분석하여 통계적 지문(문장 길이 분포, 단어 빈도 패턴, 리듬 프로파일)과 LLM이 읽을 수 있는 스타일 가이드를 추출합니다. `inkos style import`는 이 지문을 책에 주입합니다 — 이후 모든 챕터가 해당 스타일을 따르고, Reviser가 이를 감사합니다.

### 크리에이티브 브리핑

`inkos book create --brief my-ideas.md` — 브레인스토밍 메모, 세계관 문서, 캐릭터 시트를 전달하세요. Architect 에이전트가 처음부터 발명하는 대신 브리핑을 기반으로 구축하며 (`story_bible.md`와 `book_rules.md` 생성), 브리핑을 `story/author_intent.md`에 저장하여 책의 장기 의도가 초기화 이후에도 사라지지 않도록 합니다.

### 입력 거버넌스 컨트롤 서피스

모든 책에는 이제 두 개의 장기 마크다운 컨트롤 문서가 있습니다:

- `story/author_intent.md`: 장기적으로 이 책이 나아가야 할 방향
- `story/current_focus.md`: 다음 1-3챕터가 집중해야 할 것

집필 전에 다음을 실행할 수 있습니다:

```bash
inkos plan chapter my-book --context "먼저 멘토 갈등으로 주의를 되돌려라"
inkos compose chapter my-book
```

이를 통해 `story/runtime/chapter-XXXX.intent.md`, `context.json`, `rule-stack.yaml`, `trace.json`이 생성됩니다. `intent.md`는 사람이 읽을 수 있는 계약서이고, 나머지는 실행/디버그 산출물입니다. `plan` / `compose`는 로컬 문서와 상태만 컴파일하므로 API 키 설정 전에도 실행할 수 있습니다.

### 길이 거버넌스

`draft`, `write next`, `revise`는 이제 동일한 보수적인 길이 거버너를 공유합니다:

- `--words`는 정확한 수치 약속이 아닌 목표 범위를 설정합니다
- 한국어/중국어 챕터는 기본적으로 `zh_chars`; 영어 챕터는 `en_words`
- 챕터가 소프트 범위를 벗어나면 InkOS가 하드 컷 대신 교정 정규화 패스를 1회 실행할 수 있습니다
- 1회 패스 후에도 하드 범위를 벗어나면 InkOS는 여전히 저장하지만 결과와 챕터 인덱스에 길이 경고 및 텔레메트리를 표시합니다

### 이어쓰기

`inkos import chapters`는 기존 소설 텍스트를 가져와 7개의 진실 파일(세계 상태, 캐릭터 매트릭스, 자원 원장, 플롯 훅 등)을 자동으로 역설계하고, `Chapter N` 및 커스텀 분할 패턴을 지원하며, 재개 가능한 임포트를 제공합니다. 임포트 후 `inkos write next`로 이야기를 원활하게 이어갑니다.

### 팬픽

`inkos fanfic init --from source.txt --mode canon`은 원본 자료에서 팬픽 책을 생성합니다. 네 가지 모드: canon(충실한 이어쓰기), au(대체 우주), ooc(캐릭터 이탈), cp(커플링 중심). 캐논 임포터, 팬픽 전용 감사 차원, 설정 일관성 유지를 위한 정보 경계 컨트롤이 포함됩니다.

### 멀티 모델 라우팅

에이전트마다 다른 모델과 공급자를 사용할 수 있습니다. Writer는 Claude (창작력 우수), Auditor는 GPT-4o (저렴하고 빠름), Radar는 로컬 모델 (무료). `inkos config set-model`로 에이전트별 설정; 설정되지 않은 에이전트는 전역 모델로 폴백합니다.

### 데몬 모드 + 알림

`inkos up`은 스케줄에 따라 챕터를 집필하는 자율 백그라운드 루프를 시작합니다. 파이프라인은 중요하지 않은 문제에 대해 완전 무인으로 실행되며, 사람의 검토가 필요할 때 일시 중지합니다. Telegram 및 Webhook을 통한 알림 (HMAC-SHA256 서명 + 이벤트 필터링). `inkos.log`에 로그 기록 (JSON Lines), `-q`로 조용한 모드.

### 로컬 모델 호환성

OpenAI 호환 엔드포인트(`--provider custom`)를 지원합니다. 스트림 자동 폴백 — SSE가 지원되지 않으면 InkOS가 자동으로 동기 모드로 재시도합니다. 폴백 파서가 소형 모델의 비표준 출력을 처리하고, 스트림 중단 시 부분 콘텐츠 복구가 작동합니다.

### 안정성

모든 챕터는 자동 상태 스냅샷을 생성합니다 — `inkos write rewrite`로 어떤 챕터든 집필 전 상태로 롤백할 수 있습니다. Writer는 집필 전 체크리스트(컨텍스트 범위, 자원, 보류 훅, 리스크)와 집필 후 결산 테이블을 출력하며, Auditor가 둘 다 교차 검증합니다. 파일 잠금으로 동시 집필을 방지합니다. 집필 후 검증에는 챕터 간 반복 탐지와 자동 스팟 수정이 포함된 11개 하드 규칙이 포함됩니다.

훅 시스템은 Zod 스키마 검증을 사용합니다 — `lastAdvancedChapter`는 정수여야 하고, `status`는 open/progressing/deferred/resolved만 가능합니다. LLM의 JSON 델타는 영속화 전에 `applyRuntimeStateDelta`(불변 업데이트)와 `validateRuntimeState`(구조 검사)를 통해 처리됩니다. 손상된 데이터는 전파되지 않고 거부됩니다.

사용자 설정 `INKOS_LLM_MAX_TOKENS`는 이제 모든 API 호출의 전역 캡 역할을 합니다. `llm.extra`의 예약된 키(max_tokens, temperature 등)는 실수로 덮어쓰는 것을 방지하기 위해 자동으로 제거됩니다.

---

## 작동 방식

각 챕터는 사람의 개입 없이 여러 에이전트가 순서대로 생성합니다:

<p align="center">
  <img src="assets/screenshot-pipeline.png" width="800" alt="파이프라인 다이어그램">
</p>

| 에이전트 | 역할 |
|---------|-----|
| **Radar** | 플랫폼 트렌드와 독자 선호도를 스캔하여 이야기 방향을 안내 (플러그인 가능, 생략 가능) |
| **Planner** | 작가 의도 + 현재 포커스 + 메모리 검색 결과를 읽어 챕터 의도 생성 (must-keep / must-avoid) |
| **Composer** | 모든 진실 파일에서 관련성 높은 컨텍스트를 선택하고 규칙 스택과 런타임 산출물 컴파일 |
| **Architect** | 챕터 구조 계획: 아웃라인, 장면 비트, 페이싱 목표 |
| **Writer** | 컴파일된 컨텍스트에서 산문 생성 (길이 제어, 대화 중심) |
| **Observer** | 챕터 텍스트에서 9개 카테고리의 사실을 과다 추출 (캐릭터, 위치, 자원, 관계, 감정, 정보, 훅, 시간, 물리적 상태) |
| **Reflector** | JSON 델타 출력 (전체 마크다운 아님); 코드 레이어에서 Zod 스키마 검증 후 불변 쓰기 |
| **Normalizer** | 챕터 길이를 목표 범위로 조정하는 단일 패스 압축/확장 |
| **연속성 감사자** | 7개의 표준 진실 파일에 대해 초고를 33차원 검사 |
| **Reviser** | 감사자가 발견한 문제를 수정 — 중요한 문제는 자동 수정, 나머지는 사람 검토를 위해 플래그 |

감사 실패 시 파이프라인은 모든 중요한 문제가 해결될 때까지 자동으로 퇴고 → 재감사 루프에 진입합니다.

### 표준 진실 파일

모든 책은 7개의 진실 파일을 단일 진실 소스로 유지합니다:

| 파일 | 목적 |
|------|-----|
| `current_state.md` | 세계 상태: 캐릭터 위치, 관계, 지식, 감정 아크 |
| `particle_ledger.md` | 자원 회계: 수량과 소멸 추적이 포함된 아이템, 돈, 보급품 |
| `pending_hooks.md` | 열린 플롯 실마리: 심어진 복선, 독자에 대한 약속, 미해결 갈등 |
| `chapter_summaries.md` | 챕터별 요약: 캐릭터, 주요 사건, 상태 변화, 훅 역학 |
| `subplot_board.md` | 서브플롯 진행 보드: A/B/C 라인 상태 추적 |
| `emotional_arcs.md` | 감정 아크: 캐릭터별 감정 추적 및 성장 |
| `character_matrix.md` | 캐릭터 상호작용 매트릭스: 만남 기록, 정보 경계 |

연속성 감사자는 모든 초고를 이 파일들과 대조하여 검사합니다. 캐릭터가 목격하지 않은 것을 "기억"하거나, 두 챕터 전에 잃어버린 무기를 꺼내면 감사자가 잡아냅니다.

v0.6.0부터 진실 파일의 권위 있는 소스가 마크다운에서 `story/state/*.json`(Zod 스키마 검증)으로 이동했습니다. Settler는 더 이상 전체 마크다운 파일을 출력하지 않으며 — 영속화 전에 불변 적용 및 구조 검증되는 JSON 델타를 생성합니다. 마크다운 파일은 사람이 읽을 수 있는 투영으로 유지됩니다. 기존 책은 첫 실행 시 자동 마이그레이션됩니다.

Node 22+에서는 SQLite 시간 메모리 데이터베이스(`story/memory.db`)가 자동으로 활성화되어 역사적 사실, 훅, 챕터 요약의 관련성 기반 검색을 지원합니다 — 전체 파일 주입으로 인한 컨텍스트 비대를 방지합니다.

<p align="center">
  <img src="assets/screenshot-state.png" width="800" alt="진실 파일 스냅샷">
</p>

### 컨트롤 서피스와 런타임 산출물

7개의 진실 파일 외에도, InkOS는 가드레일과 커스터마이징을 검토 가능한 컨트롤 문서로 분리합니다:

- `story/author_intent.md`: 장기 작가 의도
- `story/current_focus.md`: 단기 방향 조정
- `story/runtime/chapter-XXXX.intent.md`: 챕터 목표, keep/avoid 목록, 갈등 해소
- `story/runtime/chapter-XXXX.context.json`: 이 챕터에 선택된 실제 컨텍스트
- `story/runtime/chapter-XXXX.rule-stack.yaml`: 우선순위 레이어 및 오버라이드 관계
- `story/runtime/chapter-XXXX.trace.json`: 이 챕터의 컴파일 추적

브리핑, 아웃라인 노드, 책 규칙, 현재 요청이 더 이상 하나의 프롬프트 덩어리로 뭉쳐지지 않습니다; InkOS가 먼저 컴파일하고, 그 다음 집필합니다.

### 집필 규칙 시스템

Writer 에이전트에는 ~25개의 범용 집필 규칙(캐릭터 묘사, 서사 기법, 논리적 일관성, 언어 제약, AI 흔적 제거)이 있으며, 모든 장르에 적용됩니다.

그 위에 각 장르는 전용 규칙(금지 사항, 언어 제약, 페이싱, 감사 차원)을 가지며, 각 책은 자체 `book_rules.md`(주인공 성격, 수치 상한, 커스텀 금지 사항), `story_bible.md`(세계관), `author_intent.md`(장기 방향), `current_focus.md`(단기 방향)를 가집니다. `volume_outline.md`는 여전히 기본 계획으로 작동하지만, v2 입력 거버넌스에서는 더 이상 현재 챕터 의도를 자동으로 덮어쓰지 않습니다.

## 사용 모드

InkOS는 동일한 원자 작업을 공유하는 세 가지 상호작용 모드를 제공합니다:

### 1. 전체 파이프라인 (단일 명령어)

```bash
inkos write next my-book              # 초고 → 감사 → 자동 퇴고, 한 번에
inkos write next my-book --count 5    # 챕터 5개 순서대로 집필
```

`write next`는 이제 기본적으로 `plan -> compose -> write` 거버넌스 체인을 사용합니다. 이전 프롬프트 조합 경로가 필요하면 `inkos.json`에 명시적으로 설정하세요:

```json
{
  "inputGovernanceMode": "legacy"
}
```

기본값은 이제 `v2`입니다. `legacy`는 명시적 폴백으로 사용할 수 있습니다.

### 2. 원자 명령어 (조합 가능, 외부 에이전트 친화적)

```bash
inkos plan chapter my-book --context "먼저 멘토 갈등에 집중하라" --json
inkos compose chapter my-book --json
inkos draft my-book --context "던전 보스 조우와 파티 역학에 집중하라" --json
inkos audit my-book 31 --json
inkos revise my-book 31 --json
```

각 명령어는 독립적으로 단일 작업을 수행합니다. `--json`은 구조화된 데이터를 출력합니다. `plan` / `compose`는 입력을 제어하고; `draft` / `audit` / `revise`는 산문과 품질 검사를 처리합니다. 외부 AI 에이전트가 `exec`을 통해 호출하거나 스크립트에서 사용할 수 있습니다.

### 3. 자연어 에이전트 모드

```bash
inkos agent "던전 세계에서 힐러 클래스인 주인공이 나오는 LitRPG 소설 써줘"
inkos agent "다음 챕터 써줘, 보스 전투와 전리품 분배에 집중해"
inkos agent "주문 하나만 쓸 수 있는 마법사에 관한 진급 판타지 만들어"
```

18개의 내장 도구(write_draft, plan_chapter, compose_chapter, audit_chapter, revise_chapter, scan_market, create_book, update_author_intent, update_current_focus, get_book_status, read_truth_files, list_books, write_full_pipeline, web_fetch, import_style, import_canon, import_chapters, write_truth_file)가 있으며, LLM이 tool-use를 통해 호출 순서를 결정합니다. 권장 에이전트 흐름은: 먼저 컨트롤 서피스를 조정하고, `plan` / `compose`를 실행한 뒤 초고 단독 또는 전체 파이프라인 집필을 선택하는 것입니다.

## CLI 레퍼런스

| 명령어 | 설명 |
|--------|-----|
| `inkos init [name]` | 프로젝트 초기화 (name 생략 시 현재 디렉토리 초기화) |
| `inkos book create` | 새 책 생성 (`--genre`, `--chapter-words`, `--target-chapters`, `--brief <file>`, `--lang en/zh`) |
| `inkos book update [id]` | 책 설정 업데이트 (`--chapter-words`, `--target-chapters`, `--status`, `--lang`) |
| `inkos book list` | 모든 책 목록 |
| `inkos book delete <id>` | 책과 모든 데이터 삭제 (`--force`로 확인 건너뜀) |
| `inkos genre list/show/copy/create` | 장르 보기, 복사, 생성 |
| `inkos plan chapter [id]` | 다음 챕터의 `intent.md` 생성 (`--context` / `--context-file`로 현재 방향 조정) |
| `inkos compose chapter [id]` | 다음 챕터의 `context.json`, `rule-stack.yaml`, `trace.json` 생성 |
| `inkos write next [id]` | 전체 파이프라인: 다음 챕터 집필 (`--words`로 덮어쓰기, `--count`로 배치, `-q` 조용한 모드) |
| `inkos write rewrite [id] <n>` | n번 챕터 재집필 (상태 스냅샷 복원, `--force`로 확인 건너뜀) |
| `inkos draft [id]` | 초고만 집필 (`--words`로 단어 수 덮어쓰기, `-q` 조용한 모드) |
| `inkos audit [id] [n]` | 특정 챕터 감사 |
| `inkos revise [id] [n]` | 특정 챕터 퇴고 |
| `inkos agent <instruction>` | 자연어 에이전트 모드 |
| `inkos review list [id]` | 초고 검토 |
| `inkos review approve-all [id]` | 일괄 승인 |
| `inkos status [id]` | 프로젝트 상태 |
| `inkos export [id]` | 책 내보내기 (`--format txt/md/epub`, `--output <경로>`, `--approved-only`) |
| `inkos fanfic init` | 원본 자료에서 팬픽 책 생성 (`--from`, `--mode canon/au/ooc/cp`) |
| `inkos config set-global` | 전역 LLM 설정 (~/.inkos/.env) |
| `inkos config set-model <agent> <model>` | 에이전트별 모델 오버라이드 (`--base-url`, `--provider`, `--api-key-env`) |
| `inkos config show-models` | 현재 모델 라우팅 확인 |
| `inkos doctor` | 설정 문제 진단 (API 연결 테스트 + 공급자 호환성 힌트) |
| `inkos detect [id] [n]` | AIGC 탐지 (`--all`로 모든 챕터, `--stats`로 통계) |
| `inkos style analyze <file>` | 참조 텍스트 분석으로 스타일 지문 추출 |
| `inkos style import <file> [id]` | 책에 스타일 지문 임포트 |
| `inkos import chapters [id] --from <path>` | 이어쓰기용 기존 챕터 임포트 (`--split`, `--resume-from`) |
| `inkos analytics [id]` / `inkos stats [id]` | 책 분석 (감사 통과율, 주요 이슈, 챕터 순위, 토큰 사용량) |
| `inkos studio` | 웹 워크벤치 시작 (`-p`로 포트 지정, 기본값 4567) |
| `inkos up / down` | 데몬 시작/중지 (`-q` 조용한 모드, `inkos.log`에 자동 기록) |

`[id]`는 프로젝트에 책이 하나뿐일 때 자동 감지됩니다. 모든 명령어는 구조화된 출력을 위해 `--json`을 지원합니다. `draft` / `write next` / `plan chapter` / `compose chapter`는 방향 조정을 위해 `--context`를 받고, `--words`로 목표 챕터 크기를 덮어씁니다. `book create`는 크리에이티브 브리핑 전달을 위해 `--brief <file>`을 지원합니다 — Architect가 처음부터 생성하는 대신 아이디어를 기반으로 구축합니다. `plan chapter` / `compose chapter`는 실시간 LLM이 필요하지 않으므로 API 설정을 마치기 전에 제어된 입력을 검사할 수 있습니다.

## 로드맵

- [x] ~~`packages/studio` 웹 UI 워크벤치 (Vite + React + Hono)~~ — 출시됨, `inkos studio` 실행
- [ ] 인터랙티브 픽션 (분기 서사 + 독자 선택)
- [ ] 부분 챕터 개입 (챕터 절반 재작성 + 진실 파일 연쇄 업데이트)
- [ ] 커스텀 에이전트 플러그인 시스템

## 기여하기

기여를 환영합니다. 이슈 또는 PR을 열어주세요.

```bash
pnpm install
pnpm dev          # 모든 패키지 워치 모드
pnpm test         # 테스트 실행
pnpm typecheck    # 코드 내보내기 없이 타입 체크
```

## 스타 히스토리

<a href="https://www.star-history.com/#Narcooo/inkos&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Narcooo/inkos&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Narcooo/inkos&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=Narcooo/inkos&type=date&legend=top-left" />
 </picture>
</a>

## Repobeats

![Alt](https://repobeats.axiom.co/api/embed/024114415c1505a8c27fb121e3b392524e48f583.svg "Repobeats analytics image")

## 기여자

<a href="https://github.com/Narcooo/inkos/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Narcooo/inkos" />
</a>

## 라이선스

[MIT](LICENSE)
