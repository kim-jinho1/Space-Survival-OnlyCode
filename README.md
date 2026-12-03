# Space Survival — 소스 코드

대장기 한 대로 출격해 부하기를 모아 편대를 이루고, 적 드론 함대의 웨이브를 뚫고 보스 '공허 모선'까지 가는 탑뷰 뱀서라이크 + 인크리멘탈 게임입니다.
1인 개발 프로젝트의 **C++ 소스만 모은 열람용 저장소**입니다.

- **포트폴리오**: [스페이스 서바이벌 (노션)](https://www.notion.so/372048b7ae348025ba71de2e32fcc07e)
- **플레이 영상**: https://youtu.be/dRA3ABwhdbs
- **스토브 데모**: [스토브 상품 페이지](https://store.onstove.com/ko/games/106279) (2026.11.04 출시)
- **인원 · 기간**: 1명 (프로그래머 1명) · 2026.06.02 ~ 2026.11.04 · 수업 프로젝트로 시작해 이어서 개발
- **엔진**: Unreal Engine 5.8 · C++ (일부 블루프린트)

> 이 저장소는 **코드 열람용**입니다. 에셋(`Content/`)이 빠져 있어서 이 저장소만으로는 빌드되지 않습니다.

## AI 활용

프로젝트 초반의 플레이어 구조는 직접 구현했고, 스토브 데모 준비부터는 구현을 AI 코딩 도구(Claude Code)에 맡겼습니다. 나눠 맡은 일은 아래와 같습니다.

| 작업 | 본인 | Claude Code |
|---|---|---|
| 초반 플레이어 구조 | 직접 설계 · 구현하고 리팩토링 | 보조로만 사용 |
| 이후 기능 구현 | 만들 기능을 정하고, 제시된 안 중에서 고르고, 직접 플레이해 확인 | 작업 계획을 먼저 설명해 승인받은 뒤 코드 작성, 끝나면 무엇을 왜 바꿨는지 기록 |
| 버그 | 플레이하다 발견해 증상 전달, 고칠 범위 결정, 고친 뒤 다시 플레이해 확인 | 원인 찾기, 코드 수정 |

버그 하나를 고친 과정 (적 무리 예고 화살표):

![화살표 버그를 고친 과정 (AI / 나)](docs/ai-process/us_bug.png)

AI 비중이 커서 이후 쌓인 구조를 직접 장악하지 못했습니다. 빠르게 만드는 과정에서 쌓인 기술 부채가 있고, 출시 전에는 리팩토링하지 않았습니다.
작업 규칙(계획 승인 후 수정, 새 문제는 `TODO.md`에만 등록 등)과 사례는 포트폴리오 페이지에 정리해 두었습니다.

## 먼저 볼 코드

기준 폴더는 `Source/US/`입니다.

- **초반에 직접 구현한 부분** — 플레이어 · 적 공통 부모, 체력 · 속성, 상태(Gameplay Tag), 입력, 전투, 경험치를 컴포넌트로 나눈 구조입니다
  - `Agents/USAgent.h` · `Components/USAttributeComponent.h` · `Components/USStateComponent.h` · `Components/USPlayerInputComponent.h` · `Components/USCombatComponent.h` · `Components/USExperienceComponent.h`
- **편대 · 진형** — 대장 이동 방향 기준 슬롯 오프셋으로 진형을 짜고, 진형이 천천히 따라 돌게 합니다. 격추 · 부활 · 편대 강화를 기록해 두었다가 나중에 스폰되는 부하에도 다시 적용합니다
  - `Components/USSquadComponent.h`
- **아군 · 적 등록부** — 월드 서브시스템에 스스로 등록 · 해제하게 해서, 가장 가까운 상대를 매 프레임 `GetAllActorsOfClass` 없이 조회합니다
  - `Core/USTeamSubsystem.h`
- **풀링과 이펙트 상한** — 총알은 `SpawnActor`/`Destroy` 대신 풀에서 꺼내 쓰고, 폭발 이펙트는 종류별 동시 재생 수를 제한해 넘치면 가벼운 판으로 대신 터뜨립니다
  - `Core/USBulletPoolSubsystem.h` · `Core/USFXBudgetSubsystem.h`
- **메타 진행** — 판 사이에 남는 스크랩 · 영구 업그레이드 · 기록을 `GameInstance` 서브시스템이 들고 저장합니다. 맵을 옮겨도 사라지지 않습니다
  - `Progression/USMetaProgressionSubsystem.h`
- **데이터 에셋** — 숫자는 데이터 에셋에, 모양은 블루프린트에 둬서 부하기 종류를 코드 수정 없이 늘릴 수 있게 했습니다
  - `Datas/USAllyTypeData.h`

## 출처

작성 주체별 구분입니다.

| 부분 | 출처 |
|---|---|
| 플레이어 구조 (프로젝트 초반) | 직접 구현 및 리팩토링 |
| 그 외 대부분 (스토브 데모 준비 이후) | Claude Code로 작성, 직접 플레이하며 검수 (나눠 맡은 일은 위 "AI 활용" 표) |

## 의존성 (이 저장소에 포함되지 않음)

Unreal Engine 5.8 · Ultimate Spaceships Creator 에셋 팩
