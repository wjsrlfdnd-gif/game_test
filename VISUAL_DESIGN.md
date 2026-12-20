# 시각 디자인 요약 정책 (VISUAL_DESIGN.md)

## 방향성
- **장르·판타지**: 2.5D HD-2D 다크 아케이드 전략 타워 디펜스
- **팔레트 역할**:
  - 배경/패널: 딥 네이비·슬레이트 (`--hud-bg-deep: #050811`, `--hud-panel-top`, `--hud-panel-bot`)
  - 주요 강조(재화·출격·활성 탭): 앰버/골드 (`#fbbf24`, `#f59e0b`)
  - 전술/정보 프레임: 시안/스카이 (`#38bdf8`)
  - 위험/보스/한계 초과: 로즈/레드 (`#f43f5e`, `#be123c`) — 색약 보정(`deuteranopia`/`protanopia`) 시 오렌지/스카이로 치환
  - 등급 구분(색상 + 도형 병행): 일반(`●`), 희귀(`◆`), 레어(`▲`), 영웅(`■`), 전설(`★`), 신화(`✦`), 초월(`❖`)

## 레이어(`z-index`) 스케일
- `--z-hud: 10` → `--z-banner: 20` → `--z-toast: 30` → `--z-popover: 40` → `--z-modal: 200` → `--z-rotate: 300` → `--z-splash: 400` → `--z-confirm: 500` → `--z-ota: 600`

## 모션·이펙트 원칙
- 모달 래퍼에는 `backdrop-filter` 대신 정적 고대비 틴트 배경(`rgba(2, 6, 23, 0.88~0.90)`)을 사용.
- OS `prefers-reduced-motion: reduce` 및 인게임 `reduceMotion` 토글 모두 지원하며, 신화/초월 `screenFlash` 휘도 알파를 기본 `0.28`, 감소 모드 `0.06`으로 제한.
- 전투 중 `H` 키 또는 설정 → 접근성 탭에서 **Zero-HUD** 모드로 전환 가능.

## 버튼 3단 디자인 체계
- **핵심 연타 액션** (`#btnStartStageBattle`, `#btnSummon`, `#btnSummon5`, `#btnBatchMerge`): **챔퍼(사선 컷) + 3D 아케이드 베벨 눌림 효과** (`::before`/`::after`에만 `clip-path` 적용해 배지·포커스 링 비절단 유지)
- **전투 스킬·소모품** (`#btnBountyBoss`, `#btnAllUltimate`, `#btnAutoBountyToggle`, 소모품 3종, `#btnGambleRare`): **방패/육각 엠블럼 + `conic-gradient` 쿨다운 스윕**
- **로비 탭·헤더·보조·모달** (`#lobbyTabBar`, `#settingsTabBar`, `#headerActionBtns`, 모달 주요 버튼): **메탈릭 코너 브래킷(`┌ ┐ └ ┘`)** 다중 그라데이션 프레임
