# 안녕하세요, 범입니다 👋

기상 관측 현업 약 10년 차입니다. 현장에서 반복되던 **관측 자료 품질 문제**를 직접 코드로 풀어 보고 있습니다.
"이 값이 실제 날씨인가, 장비 이상인가"를 자료로 가려내는 것이 관심사이고, 개인 프로젝트로 게임 개발도 하고 있습니다.

프로젝트는 성격에 따라 두 조직으로 나눠 관리합니다.

| 조직 | 분야 |
|---|---|
| [kma-develop](https://github.com/kma-develop) | 기상 관측 자료 품질 진단 도구 |
| [JBgame-develop](https://github.com/JBgame-develop) | 게임 개발 |

## 🌦 기상 관측 도구 · [kma-develop](https://github.com/kma-develop)

| 프로젝트 | 한 줄 소개 | 핵심 | 최신 |
|---|---|---|---|
| [kma-anomaly](https://github.com/kma-develop/kma-anomaly) | ASOS 11년치로 이상 기상과 관측 장비 이상 징후 탐지, 올해 자료를 과거 분포와 비교 | 로버스트 z점수(중앙값·MAD), 풍속계 건강도 지표를 실제 교체 이력 2건과 대조 검증 | v1.3 (2026-12-04) |
| [kma-windrose](https://github.com/kma-develop/kma-windrose) | 월별 바람장미를 직전 10년과 비교해 특이점을 찾고, 원인이 날씨인지 관측 계통인지 진단 | 출현빈도 차이(%p), 방위 회전 추정, 인접 지점 비교, 주 단위 계단 탐지 | v1.2 (2026-12-04) |

**최근 작업 (2026-12)**
- 두 프로젝트가 같은 공통 모듈 `kmacore`(수집·정리, 바람장미 기준, 지점정보, 공통 화면)를 쓰도록 정리
- 여러 지점 선택과 지점 이름 표시, 그래프 라이브러리 내장으로 인터넷 없이 동작
- 바람장미 기준을 기상자료개방포털과 같게 맞추고(정온 0.4 m/s 이하, 16방위, 풍속 4계급), 분포 차이를 출현빈도 %p로 표시
- 저장소를 개인 계정에서 kma-develop 조직으로 옮김

**검증 결과**
- kma-anomaly: 풍속계 이상 징후로 판정한 2개 구간이 실제 장비 교체 이력 2건과 일치
- kma-windrose: 월별 바람장미 집계가 기상자료개방포털 바람장미 자료와 모든 칸에서 소수점 첫째 자리까지 일치

## 🎮 게임 개발 · [JBgame-develop](https://github.com/JBgame-develop)

기상 프로젝트와 분리해 게임 개발 프로젝트를 이 조직에서 관리합니다. 현재 개발 중이며, 공개할 수 있는 단계가 되면 이곳에 소개를 추가하겠습니다.

## 📚 학습 기록

| 저장소 | 한 줄 소개 |
|---|---|
| [linux-study-portfolio](https://github.com/jbeom34/linux-study-portfolio) | 리눅스 학습 기록 |

## 기술
Python (pandas, numpy, requests) · SQLite · FastAPI · Chart.js · WSL2(Ubuntu) · Git/GitHub

## 연락
- GitHub: [@jbeom34](https://github.com/jbeom34)
