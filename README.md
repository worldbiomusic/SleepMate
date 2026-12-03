# 이젠 잘 때도 됐잖아 — SleepMate

> 수면 기록과 하루의 문맥(일정·할 일·앱 사용·기분)을 함께 보고, **지금 할 행동 하나**를 먼저 제안하는 iPhone · Apple Watch 수면 AI 에이전트

평택대학교 AI융합대학원 · AI융합응용연구Ⅰ 프로젝트 (2025216012 이정한)

| 아침 | 낮 | 밤 | 왜 이런 제안? |
|:---:|:---:|:---:|:---:|
| <img src="https://raw.githubusercontent.com/worldbiomusic/SleepMate/screenshots/n1-now-morning.png" width="190"> | <img src="https://raw.githubusercontent.com/worldbiomusic/SleepMate/screenshots/n2-now-day.png" width="190"> | <img src="https://raw.githubusercontent.com/worldbiomusic/SleepMate/screenshots/n3-now-night.png" width="190"> | <img src="https://raw.githubusercontent.com/worldbiomusic/SleepMate/screenshots/n5-why.png" width="190"> |

## 무엇을 하나요
| 시간 | 하는 일 |
|---|---|
| 아침 | 지난밤을 "조금 부족해요"처럼 한 단어로 알려 주고, 30초 음성 요약과 **오늘의 한 가지**를 제안 |
| 낮 | 일정·할 일·쉬는 시간을 시각 순서로 **다음 3가지**만 보여 줌 |
| 밤 | 취침까지 남은 시간, 오늘 밤 앱 사용량, **오늘은 여기까지** 버튼, 호흡·수면 소리 |
| 기상 | 내일 첫 일정·준비·이동 시간으로 기상 알람 시각을 계산 |

그 밖에: 논문 근거(DOI)가 붙은 **수면 전략 11개**, AI와 대화하며 하는 **첫 설정(나에게 맞추기)**, 4층 구조의 **나에 대한 기억**, Apple Watch 앱

## AI 구조 — 규칙 → Jev → Claude
| 단계 | 언제 | 예 | 속도 |
|---|---|---|---|
| 규칙 | 답이 분명할 때 | 수면 5시간 미만 → 자세한 요약 필요 | 즉시 |
| Jev (경량 판단 AI) | 짧은 판단 (예/아니오·선택·점수) | 지금 말을 걸까? 이 할 일은 집중 작업일까? 오늘 밤 어떤 소리? | 약 74ms |
| Claude Haiku | 자연스러운 글이 필요할 때만 | 아침 요약 · 추천 3개 · 음성 원고, 첫 설정 인터뷰 | 약 3.5초 |

- 실행 전에는 **GUARD**가 권한·알림 횟수를 확인합니다 (EVENT → REASON → GUARD → ACT).
- Claude는 도구 호출 형식(forced tool use)으로 받아서 항상 같은 구조의 결과가 옵니다.
- Jev는 iPhone 12 Pro에서 쓸 수 없는 온디바이스 AI 자리를 대신합니다. 지원 기기에서는 Apple Foundation Models(iOS) · Gemini Nano(Android)로 바꿀 수 있게 판단 문항을 분리해 두었습니다.

## 문맥(Context) 관리 — 나에 대한 기억 4층
| 층 | 내용 | 보관 |
|---|---|---|
| 1 실시간 | 지금 시각, 취침까지, 열린 앱, 오늘 밤 앱 사용 | 저장 안 함 (매번 계산) |
| 2 일일 에피소드 | 하루 한 장: 수면 · 기분 · 앱 사용 · 개입과 결과 | 60일 |
| 3 장기 패턴 | "월요일 밤엔 평균 75분 늦게 자요" — 신뢰도 · 근거 수 · 시간이 지나면 흐려짐(반감기) | 계속 갱신 |
| 4 사용자 선언 | 취침 목표, 목표 수면, 앱 한도 — 추론이 덮어쓰지 않음 | 설정 |

수집 → 통합(패턴 계산) → 꺼내기(스냅샷) → 배움(개입 결과)의 순환입니다. 기억은 아이폰 안에만 두고, Claude에는 신뢰도 높은 습관 문장 3개까지, Jev에는 예/아니오 수준만 보냅니다. 사용자는 기억을 보고, 확인하고, 잊게 할 수 있습니다.

## Mac 없이 만든 방법
```
Claude(코드 작성) → GitHub push → GitHub Actions macOS runner
   ├─ 빌드: 서명 없는 IPA (+ ad-hoc 서명으로 권한 포함, 비밀번호 zip)
   ├─ 시뮬레이터 스크린샷 → screenshots 브랜치 (화면 확인용)
   ├─ 셀프 테스트 330개 · 실제 API 라이브 테스트
   └─ 데모 영상 녹화
Windows PC + Sideloadly(무료 Apple ID) → iPhone 12 Pro 설치 → 사용해 보고 피드백
```
- 프로젝트 파일은 XcodeGen(`project.yml`)으로 만듭니다.
- API 키는 저장소 Secrets(`JEV_API_KEY`, `CLAUDE_API_KEY`, `IPA_PASSWORD`)에만 두고 빌드할 때 넣습니다.

## 설치 (무료 Apple ID)
1. Actions → `Build unsigned IPA` → Artifacts에서 `SleepMate-ipa-N` 받기 → 압축 풀기 (IPA_PASSWORD)
2. Windows: iTunes(웹 설치판) + Sideloadly → 아이폰 연결 → IPA 끌어다 놓고 Start
3. 아이폰: 설정 → 개인정보 보호 및 보안 → **개발자 모드** 켜기, 설정 → 일반 → VPN 및 기기 관리 → **신뢰**
4. 무료 계정으로 설치한 앱은 **7일 뒤** 다시 설치해야 합니다.

무료 계정에서는 HealthKit 직접 연결이 막혀서 **단축어로 수면 기록 가져오기**를 씁니다 → [docs/shortcut-guide.md](docs/shortcut-guide.md)

## 폴더
```
project.yml                 XcodeGen 설정
SleepMate/Sources/
  Now/        지금 화면 (아침·낮·밤·시작 모드, 왜 이런 제안?)
  Scenario01/ 오늘 계획 · 02/ 취침 준비 · 04/ 기상 알람 · 05/ 수면 리포트
  AI/         Jev 클라이언트 · Jev 판단 4가지      ClaudeClient.swift  Claude 요약
  Memory/     기억 엔진 (에피소드 · 패턴 · 스냅샷)  Core/  Context · 에이전트 · 설정
  Strategy/   근거 기반 전략 11개 · 대화형 첫 설정   Usage/ 앱 사용 시간 (단축어 자동화)
  Notion/     오늘·내일 할 일(읽기 전용)            Sound/ 수면 사운드
  Testing/    테스트 모드 · 셀프 테스트 · 라이브 API 테스트
SleepMateWatch/              Apple Watch 앱
.github/workflows/           build-ipa · screenshots · live-api-test · demo-video
docs/                        시나리오 기능 지도 · 단축어 설정 안내
```

## 한계와 다음 단계
- 무료 Apple ID: HealthKit 직접 연결, Screen Time API(FamilyControls), TestFlight 배포처럼 Apple 권한이 필요한 기능은 유료 개발자 계정에서 정식으로 쓸 수 있습니다. 지금은 단축어 자동화로 대신합니다.
- 웰니스 도구이며 의료 진단을 대신하지 않습니다. 치료가 필요해 보이는 답에는 전문가 상담을 권합니다.
