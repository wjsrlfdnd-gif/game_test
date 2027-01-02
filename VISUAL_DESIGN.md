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
- **모달·오버레이 성능**: 모달 래퍼 및 중첩 배지·슬라이더에 `backdrop-filter` 대신 정적 고대비 틴트 배경을 사용(`rcd` v20 정리 완료).
- **색약 보정 캔버스 연동**: `protanopia`/`deuteranopia`/`tritanopia` 설정이 DOM 텍스트뿐 아니라 캔버스 몬스터 HP바·보호막·보스 태그·유닛 등급 마크(`● ◆ ▲ ■ ★ ✦ ❖`)에도 동일하게 반영됨.
- **버튼 실루엣 통일 (v20)**: 전투 컨트롤 바(`#battleControlBar`)는 단정한 챔퍼(사선 컷) 실루엣으로 통일하고, 쿨다운 스윕(`conic-gradient`)을 적용. 대표 스킬(`#btnBountyBoss`, `#btnAllUltimate`)도 8각 컷으로 인접 프레임 침범 없이 정돈.
- **로비/모바일 안정화 (v20)**: `1280×720` 전투 사이드바 미선택 시 빈 영역 자동 축소(`.sel-empty`), `844×390` 출격 버튼 `44px` 보장 및 토스트 상단 분리, 선택 유닛 퀵바 `grid-row: 4` 분리, `390×844` 세로 전투 헤더·로비 5탭 아이콘/라벨 상하 정돈.
- **도감·용어 일관성 (v20)**: `relic` 슬롯 명칭을 **`🏺 성물`**로 전 구간 통일(`유물` 제거), 도감 모달 2열 확장으로 긴 이름·설명 잘림 해소, 로비 설정 모달 내 전투 전용 버튼(`일시정지`/`재시작`) 숨김.
- OS `prefers-reduced-motion: reduce` 및 인게임 `reduceMotion` 토글 모두 지원하며, 신화/초월 `screenFlash` 휘도 알파를 기본 `0.28`, 감소 모드 `0.06`으로 제한.
- 전투 중 `H` 키 또는 설정 → 접근성 탭에서 **Zero-HUD** 모드로 전환 가능.

## 버튼 3단 디자인 체계
- **핵심 연타 액션** (`#btnStartStageBattle`, `#btnSummon`, `#btnSummon5`, `#btnBatchMerge`): **챔퍼(사선 컷) + 3D 아케이드 베벨 눌림 효과** (`::before`/`::after`에만 `clip-path` 적용해 배지·포커스 링 비절단 유지)
- **전투 스킬·소모품** (`#btnBountyBoss`, `#btnAllUltimate`, `#btnAutoBountyToggle`, 소모품 3종, `#btnGambleRare`): **방패/육각 엠블럼 + `conic-gradient` 쿨다운 스윕**
- **로비 탭·헤더·보조·모달** (`#lobbyTabBar`, `#settingsTabBar`, `#headerActionBtns`, 모달 주요 버튼): **메탈릭 코너 브래킷(`┌ ┐ └ ┘`)** 다중 그라데이션 프레임
