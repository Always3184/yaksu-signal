# 약수역 신호등 🚦

서울 지하철 3·6호선 약수역 일대의 횡단보도 보행신호 잔여시간을 5초마다 보여 주는 단일 HTML 페이지입니다.

- 공개 주소: <https://always3184.github.io/yaksu-signal/>
- 지도: 약수역 1~10번 출구 전체, '우리 집' 위치, 두 교차로(1번 · 4·5번 출구 / 2번 · 중앙 사거리)의 횡단보도
- 데이터: 서울특별시 T-Data 「(실시간) 신호제어기 신호정보 및 잔여시간 현시 정보 서비스」 (data_id=10381) · CC BY
- 출근 경로 추천: 「🚌 9번 출구 최적 경로」 카드 — 2번 사거리 실시간 신호로 아래쪽(3→6→9) · 위쪽(3→1·2→9) · 4→5번 먼저(4·5→6→9) 세 경로의 도보·대기 시간을 추정해 가장 빠른 길을 알려 줍니다(보행 1.3m/s, 실측 주기 약 170초 기준 추정).
- 지도 데이터: © OpenStreetMap contributors (ODbL)

## 구성

- `index.html` — 페이지 전체(지도 SVG 포함, 외부 스크립트·폰트 없음)
- `icon.svg` · `icon-192.png` · `icon-512.png` · `apple-touch-icon.png` · `favicon.png` — 홈 화면 바로가기용 신호등 아이콘(빨간 정지·초록 보행)
- `manifest.json` — PWA 매니페스트(홈 화면에 추가 시 이름 '약수역 신호등', standalone 표시)
- 실시간 데이터는 Cloudflare Worker 프록시(`yaksu-signal-proxy.yaksu-signal-cs.workers.dev`)를 거쳐 받습니다. 서울시 인증키는 Worker Secret에만 저장되어 있으며 이 저장소에는 없습니다.
- T-Data 응답(JSON)은 페이지 안에서 정규화합니다: 보행등 상태(`*PdsgStatNm`), 잔여시간(`*PdsgRmdrCs / 10`), 송신 시각(`trsmYear/Mt/Dy/Tm/Ms`, KST) 기준 60초를 넘기면 '송신 지연'으로 표시합니다.

## 주의

참고용 데이터입니다. 실제 횡단보도 신호등을 반드시 확인하세요.
