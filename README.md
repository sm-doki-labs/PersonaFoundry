<div align="center">

# PersonaFoundry

**기획 브리프 한 장으로 캐릭터 한 명의 외모·영상·페르소나·학습 자산을 만드는 에이전틱 캐릭터 공장**

논문(프리프린트): [Persona Foundry: A Source-Linked Framework Design for AI Persona Construction](https://doi.org/10.5281/zenodo.24052851)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24052851.svg)](https://doi.org/10.5281/zenodo.24052851)
![Python 3.12](https://img.shields.io/badge/python-3.12-3776AB?logo=python&logoColor=white)
![uv](https://img.shields.io/badge/packaging-uv-DE5FE9)
![Ruff](https://img.shields.io/badge/lint-ruff-D7FF64)
![FastAPI](https://img.shields.io/badge/web-FastAPI-009688?logo=fastapi&logoColor=white)
![Status: PoC](https://img.shields.io/badge/status-PoC-orange)

[소개](#소개) · [화면](#화면) · [공정](#공정) · [빠른 시작](#빠른-시작) · [설정](#설정) · [문서](#문서)

<img src="docs/assets/studio/factory-character-graph.png" alt="Foundry 캐릭터 진행 화면" width="860">

</div>

## 소개

PersonaFoundry는 앱에 올릴 캐릭터 한 명을 처음부터 끝까지 만드는 공정을 코드로 옮긴 프로젝트다. 사람이 레퍼런스를 찾고, 이미지를 만들고, 기획을 적고, 영상 모델에 넣고, 페르소나와 학습 데이터를 따로 설계하던 일을 단계별 에이전트가 제안하고 수행한다. 사람은 정해진 관문에서 후보를 고르고, 직접 정의하고, 승인한다.

저장소 이름은 PersonaFoundry이고, Python 패키지는 `character-factory-poc`, 명령은 `cfp`, 화면 이름은 Foundry다.

- **관문 중심 공정.** 에이전트가 후보를 만들고 자동 검사를 거친 결과를 관문에 올린다. 사람이 결정하면 의존이 풀린 단계가 이어서 실행된다.
- **두 갈래.** 없는 인물을 지어내는 오리지널 갈래와, 실존 인물의 원문과 사진에서 출발하는 모티브 갈래가 같은 공정을 함께 쓴다.
- **고정되는 산출물.** 브리프, 외모 명세, 기획서, 프롬프트, 데이터, 학습 결과, 릴리즈 매니페스트는 revision으로 고정한다. 바꿀 때는 새 revision을 만든다.
- **비용 통제.** 유료 호출은 `--execute`가 있어야 실행되고, 기본 실행은 호출 계획만 낸다. 호출과 비용은 원장에 기록한다.
- **오프라인 테스트.** 텍스트·이미지·영상·비전·학습 공급자마다 가짜 어댑터가 있어서, 키와 네트워크 없이 전체 흐름을 테스트한다.
- **Foundry 화면.** 공정 그래프, 받은 일 대기열, 관문 검토 화면, 대화해 보기를 한 서버에서 제공한다.

## 화면

| 전체 캐릭터 | 기획안 고르기(G3) |
|---|---|
| ![전체 캐릭터](docs/assets/studio/factory-overview.png) | ![기획안 고르기](docs/assets/studio/gate-plan-compare.png) |
| 캐릭터마다 사람이 할 일, 지금 단계와 대기 시간, 진행 막대를 한 표로 본다. | 같은 브리프에서 나온 후보 3안을 항목별로 나란히 비교한다. |

| 프롬프트 승인(G6) | 캐릭터 설정 |
|---|---|
| ![프롬프트 승인](docs/assets/studio/gate-prompt-review.png) | ![캐릭터 설정](docs/assets/studio/trait-authoring.png) |
| 표본 응답, 프롬프트 원문, 특질 시트를 보고 승인하거나 수정을 요청한다. | 기본 성격을 적으면 프리셋 행동에서 추가 특질 후보를 추천한다. |

캡처는 2026-11-08에 로컬 서버에서 찍었다. 그 뒤 음성과 테스터 발행 단계가 그래프에 추가됐다. 화면별 사용법은 [공장 화면 안내](docs/guides/agentic-studio.md)에 있다.

## 공정

```mermaid
flowchart LR
    subgraph look["외모"]
        s1["S1 레퍼런스 선별"] -->|G1| s2["S2 기준 사진"]
    end
    subgraph planning["기획"]
        s3["S3 캐릭터 기획"]
    end
    subgraph scene["장면"]
        s4a["S4a 배경 후보"] -->|G4a| s4b["S4b 장면 사실·자세"]
        s4b -->|G4b| s4["S4 완성 이미지"]
    end
    subgraph video["영상"]
        s5["S5 소개 영상"]
        s6["S6 동작 영상"]
    end
    subgraph persona["페르소나"]
        s7["S7 상세 특질"] --> s8["S8 프롬프트"]
    end
    subgraph training["데이터·학습"]
        s9["S9 학습 데이터"] -->|G7| s10["S10 학습·평가"]
    end
    subgraph pkg["패키지"]
        s11["S11 릴리즈 패키지"] -->|G9| release["테스터 발행·앱 내보내기"]
    end
    s2 --> s3
    s2 --> s5
    s3 -->|G3| s4a
    s3 -->|G3| s7
    s4 -->|G4| s6
    s8 -->|G6| s9
    s4 -->|G4| s11
    s5 -->|G5| s11
    s6 -->|G5b| s11
    s8 -->|G6| s11
    s10 -->|G8| s11
```

화살표에 적힌 `G` 번호가 사람 관문이다. 한 갈래가 관문에서 기다리는 동안 의존이 풀린 다른 갈래는 계속 진행한다.

| 묶음 | 단계 | 관문에서 사람이 하는 일 |
|---|---|---|
| 외모 | S1 레퍼런스 선별 → S2 기준 사진 | G1에서 얼굴 한 장을 고른다. S2는 그 얼굴로 외모 명세를 고정한다. |
| 기획 | S3 캐릭터 기획 | G3에서 후보 3안 가운데 하나를 고르고 필요한 칸을 고친다. |
| 장면 | S4a 배경 후보 → S4b 장면 사실·자세 → S4 완성 이미지 | G4a에서 챕터별 배경을, G4b에서 자세를 고르고, G4에서 완성 이미지를 승인한다. |
| 영상 | S5 소개 영상, S6 동작 영상 | G5에서 소개 영상 한 편을 고르고, G5b에서 동작별로 쓸 영상을 정한다. |
| 페르소나 | S7 상세 특질 → S8 프롬프트 | G6에서 표본 응답과 프롬프트를 보고 승인한다. |
| 데이터·학습 | S9 학습 데이터 → S10 학습·평가 | G7a와 G7에서 데이터를 검수하고, G8에서 블라인드 비교로 평가를 승인한다. |
| 패키지 | S11 릴리즈 패키지 → 테스터 발행, 앱 내보내기 | G9에서 출시 전 점검표를 확인하고 승인한다. |

캐릭터를 만들 때 갈래를 정하며, 만든 뒤에는 바꾸지 않는다.

| 갈래 | 출발 자료 | 공정에서 다른 점 |
|---|---|---|
| 오리지널(`--origin original`) | 기획 브리프와 화제성 순위 목록 | S1이 순위 목록에서 외모군을 뽑고, 인물 이름은 내부 기록에만 둔다. |
| 모티브(`--origin motif`) | 사람이 넣은 출처 묶음(원문, 기준 사진, 출처와 사용 범위) | S1 대신 S0 출처 묶음을 G0에서 확인하고, 받은 사진으로 기준 사진을 만든다. 화면에는 "AI 생성 · 본인과 무관한 기술 시연" 표시가 붙는다. |

단계별 입력과 출력, 자동 검사는 [시스템 명세](docs/architecture/spec.md)에 있다.

## 빠른 시작

### 요구 사항

- Python 3.12와 [uv](https://docs.astral.sh/uv/)가 필요하다.
- 화면 테스트를 돌리려면 Node.js가 필요하다.
- 영상의 길이·해상도 실측과 후처리에는 ffmpeg를, 앱 내보내기 적재 확인에는 Docker를 쓴다. 둘 다 해당 기능을 쓸 때만 필요하다.

### 1. 설치

```sh
git clone https://github.com/sm-doki-labs/PersonaFoundry.git
cd PersonaFoundry
uv sync --locked
```

### 2. 키 없이 화면 둘러보기

가짜 공급자로 합성 캐릭터 한 명을 첫 관문까지 돌린 뒤 서버를 띄운다. 유료 호출과 네트워크 호출이 없다.

```sh
uv run python scripts/agentic_demo.py work/demo --port 8766
```

끝에 출력되는 주소를 브라우저에서 연다. 관문을 결정하면 다음 단계가 이어서 실행된다. 모티브 갈래 화면은 `scripts/motif_demo.py`로 같은 방식으로 볼 수 있다.

### 3. 실제 설정으로 서버 띄우기

```sh
cp factory.example.toml factory.toml   # 모델과 단계 설정
cp .env.example .env                   # API 키
uv run cfp web --port 8776
```

진행 화면은 `http://127.0.0.1:8776/studio/factory.html`이다. `factory.toml`과 `.env`는 Git에 올리지 않는다.

### 4. 명령으로 캐릭터 한 명 돌리기

```sh
# 호출 계획만 확인한다
uv run cfp run x --new-slug my-character --until G6 --brief brief.md --probes probes.txt

# 실제로 실행한다(유료 호출)
uv run cfp run x --new-slug my-character --until G6 --brief brief.md --probes probes.txt --execute

# 단계와 관문 상태를 본다
uv run cfp status <character_id>
```

브리프 양식과 관문 결정 방법은 [페르소나 축 실행 안내](docs/guides/persona-runbook.md)에 있다.

## 설정

모델, 단계별 수량, 예산은 `factory.toml`에 적는다. 항목별 설명은 [factory.example.toml](factory.example.toml)의 주석에 있다. 설정 파일에는 키 값을 적지 않고 환경변수 이름만 적는다.

| 환경변수 | 쓰는 곳 | 필수 여부 |
|---|---|---|
| `OPENAI_API_KEY` | 프로필 정리, 설정 검토, 전수 검사 단계와 공식 이미지 생성에 쓴다. | 기획부터 프롬프트까지 돌리려면 필요하다. |
| `GEMINI_API_KEY` | 성격 초안과 최종 말투, 대표 대사 단계에 쓴다. | 기획부터 프롬프트까지 돌리려면 필요하다. |
| `ANTHROPIC_API_KEY` | 일부 단계를 Claude로 직접 부를 때 쓴다. | 선택이다. |
| `XAI_API_KEY` | 영상 생성의 2순위 경로다. 1순위는 `cfp grok login`으로 하는 Grok 로그인이다. | 선택이다. |
| `TYPESAFE_API_KEY` | 대화해 보기에서 답마다 반응 영상을 고를 때 쓴다. | 선택이다. |
| `CFP_DISCORD_WEBHOOK_URL` | 시연 모드가 발행·멈춤·예산 상한을 알릴 때 쓴다. | 선택이다. |
| `FACTORY_IMPORT_TOKEN`, `FACTORY_IMPORT_BASE_URL` | 테스터 전용 미리보기 발행에 쓴다. | 선택이다. |

전체 목록과 발급 위치는 [.env.example](.env.example)에 있다.

## 명령

| 명령 | 하는 일 |
|---|---|
| `cfp run` | 그래프를 따라 지정한 관문까지 자동으로 진행한다. |
| `cfp status` | 캐릭터의 단계와 관문 상태를 보여 준다. |
| `cfp gate import` | 관문 결정을 파일로 넣는다. |
| `cfp review` | 열린 관문을 사람보다 먼저 검토한다. 기본 실행은 호출 계획만 낸다. |
| `cfp web` | Foundry 화면과 API 서버를 띄운다. |
| `cfp data`, `cfp train`, `cfp eval` | 학습 데이터셋, 학습, 평가 단계를 다룬다. |
| `cfp grok` | 영상 생성에 쓰는 Grok 로그인을 관리한다. |
| `cfp demo` | 캐릭터별 시연 모드를 켜고 끈다. 시연 모드는 모든 관문을 자동 승인하고 테스터 전용으로 발행한 뒤 알린다. |
| `cfp preview` | 승인된 패키지를 테스터에게만 보이게 앱에 올리거나 지운다. |
| `cfp motif precheck` | 기준 사진으로 이미지와 영상 공급자를 한 건씩 확인한다. |

전체 명령과 옵션은 `uv run cfp --help`로 본다.

## 프로젝트 구조

```text
.
├── src/character_factory_poc/
│   ├── cli.py          # cfp 명령
│   ├── pipeline/       # 단계 그래프, 오케스트레이터, 관문, 작업 큐
│   ├── stages/         # 단계 구현(s0~s11, 음성, 내보내기)
│   ├── providers/      # 텍스트·이미지·영상·학습 공급자 어댑터와 가짜 어댑터
│   ├── contracts/      # 산출물 계약
│   ├── checks/         # 자동 검사
│   ├── prompts/        # 에이전트 역할 프롬프트
│   └── web/            # API 서버와 관문 화면
├── studio/             # Foundry 화면(HTML·JS)과 화면 테스트
├── tests/              # 오프라인 테스트
├── docs/               # PRD, 명세, 상세 설계, 안내, 상태 기록
├── deploy/             # Railway·AWS 배포 파일
├── scripts/            # 검사, 데모 서버, 배포 스크립트
└── examples/           # 합성 예시 입력
```

실행 결과는 `runs/`에, 임시 작업은 `work/`에 생기며 둘 다 Git에서 제외된다.

## 개발

```sh
scripts/check.sh                       # uv sync, ruff check, ruff format --check, pytest
node --test studio/tests/*.test.cjs    # 화면 테스트
```

테스트는 합성 자료와 가짜 공급자로 네트워크 없이 돈다. 작업 규칙과 세션 시작·종료 절차는 [AGENTS.md](AGENTS.md)에 있으며, 핵심은 다음과 같다.

- 요구사항이 바뀌면 [PRD](docs/product/prd.md), [시스템 명세](docs/architecture/spec.md), [상세 설계](docs/architecture/lld.md) 순서로 고친다.
- 유료 모델 호출과 외부 수집은 실행 전에 예상 호출 수와 비용 상한을 확인한 뒤에만 한다.
- API 키와 토큰 값은 로그, 기록, 대화에 출력하지 않는다.
- 수집한 레퍼런스 이미지 원본과 실제 대화 원문은 Git과 테스트 fixture에 넣지 않는다.

## 배포

자동 배포(CI)는 없다. 깨끗한 커밋에서 아래 스크립트를 직접 실행한다.

| 대상 | 실행 | 안내 |
|---|---|---|
| Railway 시연 서버 | `deploy/railway/deploy.sh` | [Railway 인계 문서](docs/status/handoffs/handoff-2026-11-13-railway.md) |
| AWS(ECS Fargate) 팀 서버 | `scripts/deploy_factory.sh` | [팀용 배포 안내](docs/guides/deploy-aws.md) |

## 현재 상태

PoC 단계이며 단계마다 성숙도가 다르다.

- 오리지널 갈래는 합성 브리프와 가짜 공급자로 S1부터 G9를 거쳐 일회용 DB 적재까지 간다.
- 실제 모델로 한 번 이상 돌려 다음 관문까지 간 단계는 기획(S3), 장면(S4a·S4b·S4), 특질과 프롬프트(S7·S8)다.
- 영상과 모티브 갈래는 실제 생성 경로를 연결해 돌려 봤지만, 품질 검증은 끝나지 않았다.
- 데이터, 학습·평가, 패키지(S9~S11)는 가짜 공급자로 전체 흐름을 확인한 단계다.

단계별 현황은 [현재 상태](docs/status/current-state.md)에, 지금 안 되는 것은 [알려진 문제](docs/status/known-issues.md)에 있다.

## 문서

| 문서 | 내용 |
|---|---|
| [PRD](docs/product/prd.md) | 문제, 사용자, 사용 장면, 목표와 지표, 요구사항, 릴리스 범위를 담는다. |
| [시스템 명세](docs/architecture/spec.md) | 공정 단계와 에이전트, 산출물 계약, ID 체계, 관문과 상태 모델을 담는다. |
| [상세 설계](docs/architecture/lld.md) | 패키지 구조, 명령, 파일 형식, 알고리즘, 테스트를 담는다. |
| [결정 기록](docs/status/decisions.md) | 확정한 결정과 제안을 ID로 구분해 기록한다. |
| [공장 화면 안내](docs/guides/agentic-studio.md) | 화면에서 캐릭터를 만들고 관문을 검토하는 방법을 설명한다. |
| [페르소나 축 실행 안내](docs/guides/persona-runbook.md) | 명령으로 기획부터 프롬프트 승인까지 돌리는 방법을 설명한다. |
| [QLoRA 실행 안내](docs/guides/qlora-run.md) | 승인한 데이터셋으로 학습하고 평가까지 잇는 절차와 비용을 설명한다. |
| [모티브 리허설 안내](docs/guides/twin-rehearsal.md) | 모티브 캐릭터의 준비물, 동의 확인, 실행 순서를 설명한다. |

전체 목록과 읽는 순서는 [문서 인덱스](docs/README.md)에 있다.

## 관련 자료

- 설계 배경은 프리프린트 [Persona Foundry: A Source-Linked Framework Design for AI Persona Construction](https://zenodo.org/records/24052851)에 정리돼 있다. 동료 심사를 거치지 않은 설계 제안이다.
- 학습 데이터 규칙(SNS 재작성, 14유형 분류, 짧은 페르소나 정렬 원칙)은 `gemini-sft-poc` 프로젝트에서 가져왔다.
- 특질 카드 구조(판단 우선순위, 대화 습관, 상황별 변화)는 Stanford 프리셋 라이브러리를 따른다.

다른 저장소의 코드는 import하지 않고, 필요한 기능은 명령행과 HTTP로만 부른다.

## 라이선스

라이선스 파일을 아직 두지 않았다. 코드나 문서를 재사용하려면 저장소 소유자에게 먼저 문의한다.

