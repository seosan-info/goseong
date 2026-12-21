# goseong

## 배포·정비 (2026-12-21)

- GitHub `seosan-info/goseong` 공개 저장소 개통 · GitHub Pages(`main /`) 활성화 · `https://seosan-info.github.io/goseong/`
- `index.html` 인라인 DATA 를 `data/*.json` 으로 외부화(2MB 이하 경량화), `tools/gen_guide.py` 가 `data/*.json` 을 읽도록 패치
- 지도: Leaflet/OSM 제거 → NAVER Maps API v3(`ncpKeyId=rsoqu5pd31`), `naverBusUrl` 모바일(`m.map.naver.com/bus/search`)·PC 분기
- 9번째 탭 `🎁 무료퀴즈`(free-quiz 링크)로 통일, 2026-12-21 기준 만료 할인·종료 축제 정리·신규 할인 반영


경남 고성군 생활정보 — https://seosan-info.github.io/goseong/

- 병의원·약국 / 마트·편의 / 운동·체육 / 놀이터·키즈 / 아이 나들이 / 축제·공연 / 내주변할인 / 버스·시외 / 🎁 무료퀴즈
- 병의원·약국: 카카오맵 공개 자료 + 진료과목·영업시간 표기 교차확인 (97곳)
- 상가·편의·운동·키즈: 카카오맵 공개 자료(2026-12-13), 놀이터·공원은 도시공원 표준데이터 보강(32곳)
- 버스: 국토교통부 TAGO 고성군(도시코드 38340) 농어촌버스 45개 노선 · 정류장 845곳
- 시외: 고성여객자동차터미널 시간표(2026-12 정리) 기준 13개 방면 · 고성군에는 철도역이 없습니다
- 축제·공연: 고성군·경남 12월 축제지도 + 주변 지역 공식 안내(고성군청 기준 차로 2시간 이내)
- 할인: 2026년 12월 공용 마스터에서 고성 매장이 확인된 31개 브랜드(39개 지점)
