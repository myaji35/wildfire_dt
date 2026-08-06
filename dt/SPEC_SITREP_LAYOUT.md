# SITREP 레이아웃 정리 — 세로 잘림 해소

대상: dt/wildfire_dt_v01.html
문제: 지휘콘솔 모드 우패널(#tacOrbat)에 SITREP 블록이 8개(SITREP상황요약·RESCUE·COMMS·WATER·AIR·ORBAT·THROUGHPUT)로 늘어, 화면 세로를 넘겨 ORBAT·THROUGHPUT이 스크롤 없이는 안 보인다. 정보를 만들어놓고 못 보는 상태.

## 해결: 접기/펼치기(collapsible) 섹션 + 밀도 조정

### 1. 각 SITREP 섹션을 접을 수 있게
- 각 .sitrep-section 의 .sitrep-title(▮ SITREP, ▮ RESCUE 등)을 클릭하면 그 섹션 본문이 접힌다/펼쳐진다.
- 제목 옆에 ▾(펼침)/▸(접힘) 표시.
- 기본 펼침/접힘 상태:
  · 펼침(기본): SITREP 상황요약, AIR 공역, WATER 수원
  · 접힘(기본): COMMS, RESCUE, ORBAT, THROUGHPUT
  (핵심 상황·공역·수원은 항상 보이고, 상세는 필요시 펼침)
- 접힘/펼침 상태는 updateSitrep 등이 innerHTML을 매 프레임 다시 그려도 **유지**되어야 한다. 섹션별 상태를 전역 collapsedSections Set 등으로 보관하고, 렌더 후 복원하거나, 각 섹션에 data-key를 부여해 상태 적용.

### 2. 밀도 조정
- .sitrep-row min-height, padding, font-size를 약간 더 조여 세로 절약(가독성 해치지 않는 선에서).
- 섹션 간 여백 축소.

### 3. 스크롤 유지
- 다 펼쳐도 넘치면 #tacOrbat(또는 우패널)이 세로 스크롤(overflow:auto 이미 있음). 스크롤바 얇게.
- 단, 기본 상태(핵심만 펼침)에서는 스크롤 없이 다 보이는 것이 목표.

### 4. 하단 카고그리드/큐/KPI
- 지휘콘솔 모드에선 이미 #tacOrbat만 보이고 나머지(fleetGrid 등)는 숨겨짐(.tac-mode #rightPanel>div:not(#tacOrbat){display:none}). 유지.

## 검증 기준
1. 지휘콘솔 기본 상태에서 SITREP·AIR·WATER가 스크롤 없이 보인다
2. COMMS/RESCUE/ORBAT/THROUGHPUT 제목 클릭시 펼쳐진다
3. 접기/펼침 상태가 시뮬 진행(매프레임 재렌더) 중에도 유지된다
4. 제목에 ▾/▸ 토글 표시
5. 기존 SITREP 내용·경보색·값 갱신 정상 동작
6. 콘솔 에러 0
