# 타이포그래피 결정서 (TYPOGRAPHY_DECISION.md)

- **적용 상태**: 웹폰트 채택 완료 (Google Fonts CDN 로드 + 시스템 폴백 병행)
- **로컬 `.woff2`/`.ttf` 번들 여부**: 미번들 (경량 단일 웹·OTA 배포 구조상 `Noto Sans KR` 전체 한글 서브셋 용량 부담을 피하기 위해 Google Fonts CDN `display=swap` 방식 사용)

## 역할 매핑

| 역할 | 패밀리 | 가중치 | 적용 대상 |
| :--- | :--- | :---: | :--- |
| **Heading / Emphasis** | `Noto Sans KR` + 시스템 폴백 | 700, 900 | `h1~h4`, 배너, 모달 타이틀, 버튼 핵심 라벨 |
| **Info / Body** | `Noto Sans KR`, `-apple-system`, `BlinkMacSystemFont`, `sans-serif` | 500, 700 | 로비 설명, 퀘스트, 설정 항목, 토스트 |
| **Numeric** | `Chakra Petch`, `Noto Sans KR`, `monospace` (`tabular-nums`) | 600, 700 | 재화(`topAcc*`), 웨이브·타이머·몬스터/유닛 카운터, 키캡, 캔버스 데미지 숫자 |

## 최소 폰트·가독성 정책

- **데스크톱 전투 HUD / 배너 / 토스트**: `max(12px, 0.75rem)` 이상 (보조 라벨 `11px` 이상)
- **모바일 가로모드 (`<= 580px` 높이)**: `11px` 이상 (전투 가시 영역 보호 균형)
- **캔버스 절차적 텍스트**: 모든 캔버스 라벨(`renderGame`, `drawUnitSprite`, `drawMob`)에 `"Chakra Petch", "Noto Sans KR", sans-serif` 통일(`Inter` 제거), `textAlign = 'center'`, `textBaseline = 'middle'`, 외곽선 `rgba(2, 6, 23, 0.92)` 대칭 스트로크 적용.
- **오프라인 폰트 캐싱**: `sw.js`가 `fonts.googleapis.com`·`fonts.gstatic.com` 요청을 Stale-While-Revalidate로 캐싱하여 오프라인 재방문 시에도 타이포그래피 일관성 유지.

## 라이선스 상태

- `Chakra Petch` · `Noto Sans KR`: 모두 **SIL Open Font License 1.1 (OFL-1.1)** — 상세 출처는 [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md) 참고.
- 오프라인 완전 무의존 실행이 필요해질 경우 최소 사용 가중치 서브셋(`.woff2`)만 `assets/fonts/`에 선별 번들하고 `licenses/fonts/`에 원문 라이선스를 추가할 것.
