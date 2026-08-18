# 표적 생성 엔진 사양 (TARGETING) — ISS-001

대상: `dt/wildfire_dt_v01.html`

**목적**: 화선 30km와 자산 40여 대가 동시에 돌아가는 상황에서, "**지금 어디에 물을 부어야 하는가**"를 사람이 눈으로 찾게 두지 않는다. 시스템이 표적 목록을 만들고 순위를 매기고 타격 시점을 계산한다.

구조는 3단으로 분리한다. 각 단이 답하는 질문이 다르다.

| 엔진 | 질문 | 산출 |
|---|---|---|
| **FIRE-GOSPEL** | 무엇을 **지켜야** 하는가 | 구조물 위험도 목록 |
| **FIRE-LAVENDER** | 어디를 **때려야** 하는가 | 화선 세그먼트 확산기여도 |
| **DROP-WINDOW** | **언제** 때려야 하는가 | 살포 최적창 |

> **설계 원칙 (기존 SPEC_AGENTIC 계승)**: 이 엔진은 **표적을 제안**할 뿐 집행하지 않는다.
> 가역 조치(살포 순서 재배열·자원 재배정)는 자동, **비가역 조치(마을 방어선 포기·인명 구역 진입)는 상신**한다.
> 표적 점수는 **항상 근거 3요소로 분해 표시**한다. 점수만 있고 근거가 없는 표적은 렌더하지 않는다.

---

## 1. FIRE-GOSPEL — 구조물 표적 (보호 우선순위)

### 1-1. 보호대상 자산 신설

현행은 마을 1곳이 `(1750,-650)` 하드코딩이다. 다개체로 확장한다.

```js
const PROTECTED = [
  {id:'V-01', name:'마을회관',   x:1750, z:-650, kind:'residential', pop:180, radius:320},
  {id:'P-01', name:'변전소',     x:1180, z:-1420, kind:'power',      pop:0,   radius:180, cascade:'전력회랑'},
  {id:'F-01', name:'주유소',     x:2050, z:-380,  kind:'hazmat',     pop:4,   radius:120, cascade:'연료 폭발'},
  {id:'C-01', name:'요양원',     x:1620, z:-980,  kind:'care',       pop:62,  radius:200, evacTime:1800},
  {id:'T-01', name:'통신중계탑', x:900,  z:-820,  kind:'comms',      pop:0,   radius:90,  cascade:'관제 링크'},
  {id:'H-01', name:'문화재 사찰',x:2380, z:-1150, kind:'heritage',   pop:0,   radius:150, irreplaceable:true}
];
```

- 3D 씬에 심볼 배치(기존 `village` 그룹 옆). CSS2D 라벨 + 위험도 배지.
- 기존 `villageDistance` 계산은 **V-01 항목으로 대체**하되 반환 키는 유지(회귀 방지).

### 1-2. 위험도 산출 `gospelScore(asset, stats, w)`

0~100. 4개 항을 가중합한다.

| 항 | 가중 | 산식 |
|---|---|---|
| **도달 임박도** `arrival` | 0.40 | 화선 최근접점 거리 ÷ 풍향 투영 확산속도 → ETA(분). ETA 0분=100, 30분↑=0 |
| **인명 노출** `exposure` | 0.30 | `pop` 정규화. 대피 미완료 시 ×1.5. `evacTime`이 ETA보다 길면 ×2.0 (대피 불가) |
| **연쇄 파급** `cascade` | 0.20 | `cascade` 필드 존재 시 60, `hazmat` 80, 없으면 0 |
| **대체 불가** `irreplaceable` | 0.10 | 문화재·중계탑 등 100, 그 외 0 |

**ETA 계산은 풍향 투영이 핵심이다.** 단순 직선거리는 틀린다 — 풍하측 자산은 가깝지 않아도 먼저 닿는다.

```js
// 화선 최근접점에서 자산으로 향하는 벡터와 풍향의 내적으로 실효 확산속도 산출
const toAsset = normalize(asset - nearestFirePoint);
const windVec = fromDir(w.windDir);
const spreadRate = BASE_SPREAD * (0.3 + 0.7 * Math.max(0, dot(toAsset, windVec)))
                 * (1 + (40 - w.effHumidity) / 40);   // 실효습도 낮을수록 가속
const etaMin = distance / spreadRate / 60;
```

### 1-3. 출력

```
▮ FIRE-GOSPEL — 구조물 표적
  V-01 마을회관   위험도 92  ETA 14분  [인명180·대피중]
  P-01 변전소     위험도 88  ETA 21분  [연쇄:전력회랑]
  C-01 요양원     위험도 85  ETA 26분  [대피 32분 필요 ⚠ 부족]
```

`C-01`처럼 **대피시간 > ETA**면 자동 조치 불가 → `DECISION_REQUIRED` 상신.

---

## 2. FIRE-LAVENDER — 화선 세그먼트 스코어링 (타격 우선순위)

### 2-1. 세그먼트 분할

`firePoints`는 방위각 순 폐곡선이다. 연속 N개(기본 6)씩 묶어 세그먼트로 만든다.

```js
function segments(n = 6) {
  const alive = firePoints.filter(p => p.alive);
  const out = [];
  for (let i = 0; i < alive.length; i += n) {
    const pts = alive.slice(i, i + n);
    if (pts.length < 2) continue;
    out.push({
      id: `SEG-${String(out.length + 1).padStart(2, '0')}`,
      pts,
      cx: mean(pts.map(p => p.x)),
      cz: mean(pts.map(p => p.z)),
      intensity: mean(pts.map(p => p.intensity)),
      length: pathLength(pts)
    });
  }
  return out;
}
```

### 2-2. 확산기여도 `lavenderScore(seg, w, protectedList)`

0~100. **"이 세그먼트를 지금 끄면 전체 피해가 얼마나 줄어드는가"** 를 근사한다.

| 항 | 가중 | 산식 |
|---|---|---|
| **풍하 전파력** `downwind` | 0.35 | 세그먼트 법선과 풍향 내적. 풍하측=100, 풍상측=10 |
| **보호대상 지향** `threat` | 0.30 | 이 세그먼트가 향하는 방향에 있는 PROTECTED의 gospelScore 최댓값 |
| **연료·강도** `fuel` | 0.20 | `intensity` × 지형 경사(상향 경사=가속) |
| **차단 효율** `choke` | 0.15 | 세그먼트 길이 짧을수록↑ (좁은 목이 차단 효율 높음) |

**감점**: 이미 살포된 구역(`suppressions` 잔존)과 겹치면 ×0.3 — **중복 타격 방지**가 이 엔진의 실질 가치다.

### 2-3. 출력

```
▮ FIRE-LAVENDER — 화선 표적
  SEG-07  94/100  풍하 98 · 지향 V-01(92) · 강도 .81   ← 최우선
  SEG-12  71/100  풍하 62 · 지향 P-01(88) · 강도 .74
  SEG-03  22/100  풍상 · 살포 잔존 ×0.3
```

---

## 3. DROP-WINDOW — 살포 최적창

### 3-1. 문제

지금 살포하면 낭비되고, 3분 뒤 살포하면 효과가 2배인 순간이 있다. 판정 요소:

- **풍속**: 높으면 약제가 흩날린다. `windSpeed > 8 m/s` = 효율 급감
- **자원 도달**: 드론 편대가 그 지점에 실제로 닿는 시각
- **약제 지속**: `persist` 안에 화선이 도달해야 의미 있다. 너무 일찍 뿌리면 마른다

### 3-2. 산출 `dropWindow(seg, fleet, w)`

```js
{
  seg: 'SEG-07',
  bestAt: simTime + 180,        // 최적 살포 시각
  reason: '풍속 8.4→2.1 m/s 하강 · 카고 4대 T+3분 도달',
  efficiency: 0.86,             // 0~1
  medium: 'gel',                // 지속 900s — 화선 도달 예상 T+11분 커버
  expiry: simTime + 420         // 이 시각 지나면 재계산 필요
}
```

- **매체 선택 로직**: 화선 도달 ETA > 약제 `persist` 면 더 오래가는 매체로 승격 (물 120s → 폼 420s → 겔 900s).
- 이것이 `ASSETS.media`를 실제로 쓰게 만드는 첫 기능이다(현재 정의만 있고 선택 로직 없음).

---

## 4. 통합 — 표적 목록과 임무 배분

### 4-1. `buildTargetList()` 매 3초 재계산

```
FIRE-GOSPEL  →  보호대상 위험도
      ↓ (threat 항으로 주입)
FIRE-LAVENDER →  화선 세그먼트 순위
      ↓
DROP-WINDOW   →  각 세그먼트의 최적 시각·매체
      ↓
targetList[]  →  가역? → 자동 임무 배분 (드론 재배정)
              →  비가역? → COA 상신 (시뮬 정지)
```

### 4-2. 비가역 판정 — 상신 대상

기존 `agentResponse()`의 `automatic` 분기를 확장한다. 아래는 **자동 집행 금지**:

| 상황 | 이벤트 | 상신 이유 |
|---|---|---|
| 최우선 표적 2개가 자원 경합 (동시 방어 불가) | `TARGET_CONFLICT` | 어느 쪽을 포기할지 = 가치판단 |
| 대피시간 > ETA인 자산 발생 | `EVAC_INFEASIBLE` | 인명 |
| 최우선 세그먼트가 인명 탐지 구역과 겹침 | `TARGET_NEAR_PERSON` | 인명 |
| 마을 방어선 후퇴 제안 | `LINE_WITHDRAW` | 비가역 |

**현행 `includes` 하드코딩을 이벤트 정의의 `reversible: false` 속성으로 전환한다** (앞서 지적한 누락 위험 제거).

### 4-3. 표적 카드 UI

좌측 패널 `#agent` 위에 신설. 상위 3건만 표시하되 **근거 3요소를 항상 병기**한다.

```html
<div class="target-card p1">
  <strong>SEG-07 · 94</strong>
  <span class="basis">풍하 98 · V-01 지향 · 강도 .81</span>
  <span class="window">▸ T+3분 살포 · 겔 · 효율 86%</span>
  <span class="assign">카고 C-04·C-11·C-19 배정</span>
</div>
```

- 순위 변동 시 카드가 **애니메이션으로 재정렬** → 표적 순위가 살아 움직인다는 인상.
- 3D 씬에서 최우선 세그먼트에 **조준 링 + 펄스** 표시. 화면과 목록 정합.

---

## 5. TACMAP 연동

전술지도 모드에 표적 레이어 추가:
- 보호대상: 사각 심볼 + 위험도 숫자. 위험도 80↑ 적색 점멸
- 화선 세그먼트: 순위 1~3위에 번호 배지
- 살포창: 최우선 표적에 카운트다운 `T-2:41`

---

## 6. SITREP 블록 추가

```
▮ TARGETING — 표적
  구조물 최우선   V-01 마을회관 (92) ETA 14분
  화선 최우선     SEG-07 (94) · 겔 · T+3분
  자원 경합       없음
  상신 대기       C-01 요양원 대피 불가 ⚠
```

---

## 7. resetSim 연동

`targetList`, `protectedState`(대피 진행도), `windowCache` 초기화.

---

## 8. 검증 기준

1. 보호대상 6개가 3D·TACMAP·SITREP에 모두 표시된다
2. 위험도가 풍향 변화(1500초 전환) 시 **순위가 실제로 바뀐다** — 단순 거리순이 아님을 증명
3. 화선 세그먼트 순위가 매 3초 갱신되고, 상위 3건이 카드로 표시된다
4. 이미 살포된 구역이 감점되어 순위에서 밀린다 (중복 타격 방지 확인)
5. 살포창이 풍속 하강 구간을 실제로 골라낸다
6. 화선 도달 ETA > 약제 지속시간이면 더 오래가는 매체로 승격된다
7. 모든 표적 카드에 근거 3요소가 병기된다 (근거 없는 점수 표시 0건)
8. `TARGET_CONFLICT` 등 비가역 4종이 자동 집행되지 않고 상신된다
9. `reversible` 속성 기반 분기로 전환되어 `includes` 하드코딩이 제거된다
10. 리플레이 반복 시 초기화, 콘솔 에러 0

---

## 9. 코드 접속 지점 (위임前 실측 확정 · 2026-08-18)

사양의 가정을 `dt/wildfire_dt_v01.html` 실코드로 대조 완료. 아래 이름을 그대로 쓴다.

| 용도 | 실제 심볼 | 비고 |
|---|---|---|
| 화선 점 | `firePoints[] = {x,z,intensity,alive}` | 방위각 순 폐곡선 |
| 기상 | `weatherAt(t)` → `{windDir,windSpeed,effHumidity,condition,...}` | 그대로 사용 |
| 살포 잔존 | `suppressions[] = {x,z,media,radius,persist,time}` | 감점 판정에 사용. `simTime-s.time<s.persist` 필터 기존 존재 |
| 매 프레임 훅 | `updateSim(dt)` | `fireStep(dt)` 직후에 `buildTargetList()` 삽입 |
| 드론 목표 배정 | `fireTarget(d)` | 표적 배정 접속점. 기존 `decisions.rescue` 분기는 **보존** |
| 화선 통계 | `fireStats()` → `{active,perimeter,area,contained,villageDistance}` | **반환 키 변경 금지**(회귀) |
| SITREP | `updateSitrep(stats,w,avgWait,activeCount)` | TARGETING 블록 추가 |
| Agent 판단 | `updateAgentJudgement(stats)` | 최우선 표적 1줄 병기 |
| 이벤트 발행 | `emitEvent({src,type,severity,data,msg})` | `data.kind`로 로그 필터 분류됨 |
| Agent 응대 | `agentResponse(e)` | `automatic` 분기를 `reversible` 속성으로 전환 |
| TACMAP | `renderTacmap()`, `drawTacChrome()` | 표적 레이어 추가 |
| 초기화 | `resetSim()` | targetList/protectedState/windowCache 초기화 |

### 금지 사항 (회귀 방지)
- `fireStats()` 반환 키 변경 금지 — `villageDistance`는 다수 지점에서 참조된다.
- 기존 `decisions.rescue` A/B 분기 로직 삭제 금지.
- 기존 이벤트 17종 응대 테이블 삭제 금지 — **추가만** 한다.
- `firePoints` 자체 구조 변경 금지. 세그먼트는 **파생 계산**으로만 만든다.
- 외부 라이브러리 추가 금지. 빌드 도구 금지. 단일 HTML 유지.
