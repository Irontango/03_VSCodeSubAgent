# RC카 PWM/GPIO 모터 제어 오픈소스 프로젝트 동향 — 2026-12-07 격주 리서치 (4회차)

> 이전 회차: 2026-08-17(1회차) → 2026-10-12(2회차) → (3회차, 10-26 예정이었으나 본 문서 시리즈에는 미수록) → **2026-12-07(4회차, 본 문서)**

## 핵심 요약 (3줄)

1. 기존 라이브러리 생태계는 이번 회차에도 **대체로 정체 유지** — gpiozero는 2.0.1.post3(2026-07-27) 이후 변화 없음(단 changelog.rst 문서 미갱신 발견), RpiMotorLib는 2026-05-11 커밋 이후 7개월째 패키지 버전 정체, pigpio는 Pi5 미지원 Issue #589가 여전히 Open인 가운데 **Buildroot 프로젝트가 2026-05-29 pigpio 패키지를 완전히 제거**하는 등 생태계 이탈이 가속.
2. PID 제어 루프 공백은 **3회차에 이어 이번 회차에도 "재사용 가능한 전용 라이브러리" 기준으로는 미해소** — ros2_control 계열(ros2_rpi_pwm_hardware_interface, lidarbot, diffbot)과 범용 pid_controller 패키지가 조합 가능한 부품으로 확인되었으나, RC카 전용으로 바로 쓸 수 있는 완성형 라이브러리는 아니므로 **"부분적 해소"로 평가**(상세 근거는 3절).
3. 신규 프로젝트는 **robot-hat(PyPI v2.6.0, 2026-08-02 발행 확인됨)** 1건만 1차 소스 수준으로 검증되었고, 나머지(OpenClaw Navigation 가이드, SaraKit)는 라이브러리가 아니거나 출처 URL이 확인되지 않아 참고용으로만 기재.

---

## 1. 기존 라이브러리 생태계 현황 업데이트

| 항목 | 상태 | 비고 |
|---|---|---|
| gpiozero | **유지(정체)** — 최신 버전 2.0.1.post3, PyPI 업로드 2026-07-27, 10-12 이후 신규 버전 없음 | changelog.rst 문서에는 post3 내역이 **누락**되어 있으나, 이는 GitHub Releases 미작성과 함께 "메인테이너가 문서화를 하지 않은 것"으로 확인됨(§5 참조). 태그(v2.0.1.post3/post2/post1) 자체는 실존. |
| RpiMotorLib (gavinlyonsrepo) | **유지(정체 심화)** — 최신 커밋 2026-05-11(d39d390, 문서/예제 수정), PyPI 패키지 버전은 4.0.0(2026-03-21)에서 변화 없음 | 패키지 버전 기준 **7개월째 정체**. 소유자 표기는 "gavinlyonsrepo"(개인 계정명)이며 레포명과 혼동 주의. |
| pigpio (joan2937) | **유지 + 신규 악화 신호** — Issue #589(Pi5 미지원) 여전히 Open | **신규 확인**: Buildroot가 2026-05-29 커밋으로 pigpio 패키지를 완전히 제거(사유: Pi5 미지원, Debian testing 제거, gcc15 빌드 깨짐). 배포판 생태계에서의 이탈이 구체적 증거로 확인된 첫 사례. |
| pigpio-rp5 (kshetline) | **확인 불가(상충 유지)** | 커밋 히스토리 기준 최신 커밋은 2021-03-02. UI상 "Updated" 표시 날짜는 자료별로 2024-06-24 / 2025-05-20로 서로 불일치하여 **인용하지 않음**. 결론은 "코드 기준 2021년 이후 비활성"으로만 기재. |
| nick-hunter/Raspberry_Pi_TB6612FNG_Python | **유지(장기 비활성)** — MIT, 11★/6forks, 마지막 업데이트 2018-01-22 | 약 8년 가까이 비활성 상태 지속. |

### 평가
지난 2회차(2026-10-12)에서 이미 "정체 지속"으로 평가된 gpiozero·RpiMotorLib·pigpio는 이번 회차에도 동일 상태를 유지하고 있어 **추세가 고착화**된 것으로 보인다. 다만 pigpio는 단순 정체를 넘어 Buildroot라는 외부 배포 생태계에서 명시적으로 "제외"되는 사건이 발생해, 단순 유지보수 중단을 넘어 **생태계 신뢰도 하락이 구체적 조치로 이어지는 단계**에 들어선 것으로 판단된다(추정·해석 영역이며, 추가 배포판에서의 유사 조치 여부는 다음 회차 확인 필요).

---

## 2. GPIO/PWM 계층 구조 — 변화 없음

지난 회차까지 확인된 계층 구조(상위 gpiozero 활발 / 하위 rpi-lgpio·lgpio 정체하나 안정 / pigpio 사실상 폐기 수순·Pi5 미지원)는 이번 회차 자료에서 추가로 뒤집히는 근거가 없어 **변화 없음**으로 판단한다. 다만 위 1절의 Buildroot 패키지 제거는 "사실상 폐기 수순"이라는 기존 해석적 평가를 뒷받침하는 **구체적 사실 근거**로 격상되었다는 점이 이번 회차의 실질적 추가 정보다.

---

## 3. PID 제어 루프 공백 분석 — "부분적 해소"로 평가

### 발견된 자원
- **ros-controls/ros2_controllers — `pid_controller` 패키지**: ROS2 생태계의 범용 PID 컨트롤러. RC카 전용은 아니나 모터 속도/위치 제어 루프에 적용 가능.
- **atticusrussell/ros2_rpi_pwm_hardware_interface**: 라즈베리파이 GPIO PWM용 ros2_control 하드웨어 인터페이스. humble 브랜치, 27 커밋. **PID 자체는 포함하지 않음** — 하드웨어 인터페이스 계층만 제공.
- **TheNoobInventor/lidarbot**: Pi4 + ROS2 Jazzy + TB6612FNG 모터드라이버 + 홀센서 엔코더 조합. diff_drive_controller + EKF 사용 사례로, PID 루프가 ROS2 표준 컨트롤러 조합을 통해 실제로 동작하는 완성형 사례.
- **fjp/diffbot**: ROS1(Noetic) 기반, Pi4B + Teensy3.2 조합. 고수준(ROS Control) + 저수준(Teensy 펌웨어, 부분 구현) 이중 PID 구조.
- **Hackster.io/Instructables 다수 프로젝트**(Team 10's Epic Car, The Kernel Kart, GSA Owls, SuperCars!, Rice Demon Slayers, AutonRoboCar 등): 대부분 대학 수업(ELEC 424류) 과제 프로젝트로 PID 속도제어를 구현하나, 재사용 가능한 "라이브러리" 형태가 아니며 매 학기 유사 프로젝트가 반복 생성되는 패턴으로 확인됨.

### 평가: 부분적 해소
- 지난 2회차까지는 "RC카/모터 제어 전용으로 활발히 유지되는 PID 라이브러리가 전혀 없다"는 완전 공백 평가였다.
- 이번 회차 확인 결과, **ROS2 생태계 조합(범용 pid_controller + GPIO 하드웨어 인터페이스 + diff_drive_controller)으로 PID 제어 루프를 구성하는 길이 실제로 존재**하며, lidarbot·diffbot이 그 구체적 동작 사례임이 확인됐다. 이는 완전 공백에서 "조합 가능한 표준 경로 존재"로의 실질적 변화다.
- 다만 ① `pid_controller`는 RC카 전용이 아닌 범용 패키지이고, ② `ros2_rpi_pwm_hardware_interface`는 PID를 포함하지 않는 인터페이스 계층일 뿐이며, ③ Hackster/Instructables 프로젝트들은 재사용 가능한 패키지가 아닌 1회성 과제물이라는 점에서, "RC카에 바로 적용 가능한 완성형 전용 PID 라이브러리"는 여전히 존재하지 않는다.
- 따라서 본 회차 결론은 **"완전 공백" → "부분적 해소"로 평가를 상향**한다. 단 이 평가는 "ROS2 표준 컴포넌트의 조합으로 공백을 메울 수 있다"는 해석이며, "RC카 전용 통합 PID 라이브러리가 신규 등장했다"는 의미는 아님을 명확히 구분한다.

---

## 4. 신규 프로젝트 (2026 하반기)

| 프로젝트 | 유형 | 상태 |
|---|---|---|
| **robot-hat** (PyPI, v2.6.0) | gpiozero 기반 로봇 HAT 패키지, Motor 클래스 제공 | **확인됨** — 발행일 2026-08-02(PyPI 업로드 시각 기준, source-verifier 교차검증 완료) |
| fast.io "OpenClaw Navigation" 가이드 | gpiozero 기반 RC카 배선/제어 튜토리얼 | 라이브러리가 아닌 튜토리얼 문서. 본 조사에서 원문 URL이 확보되지 않아 **참고용(URL 미확인)**으로만 기재 |
| SaraKit (Pi CM4 캐리어보드) | LEGO RC카 구동용 하드웨어 보드 제품 | SW 오픈소스 프로젝트 범위 밖 — 하드웨어 제품으로 **참고용**. 원문 URL 미확인 |

robot-hat을 제외한 두 항목은 라이브러리 생태계 동향 분석 대상이라기보다 참고 정보에 가까우며, 추가 조사 시 URL 확보가 필요하다.

---

## 5. 소스 검증 메모 (상충·정정 사항)

| 항목 | 판정 | 세부 |
|---|---|---|
| gpiozero changelog | **수정 필요** | post3는 PyPI에 실존(2026-07-27)하지만 changelog.rst 문서에는 해당 내역이 누락되어 있음(문서 미갱신). GitHub Releases 페이지의 "릴리스 없음" 표시는 조회 오류가 아니라, 실제로 메인테이너가 Release 노트를 작성하지 않은 것으로 확인됨(태그 v2.0.1.post3/post2/post1은 존재). |
| pigpio → Buildroot 패키지 제거 | **확인됨** | Buildroot 커밋 4cd487f(2026-05-29) "package/pigpio: remove package"가 joan2937/pigpio#589를 명시적으로 레퍼런스. Debian testing에서의 제거, gcc15 빌드 깨짐도 제거 근거로 적시됨. |
| pigpio-rp5 마지막 활동일 | **확인 불가(상충 유지)** | 커밋 히스토리 기준 최신 커밋은 2021-03-02(신뢰도 높음). UI상 "Updated" 날짜는 2024-06-24 / 2025-05-20로 자료 간 불일치하여 보고서에 인용하지 않음. "코드 기준 2021년 이후 비활성"만 기재. |
| ros2_rpi_pwm_hardware_interface 라이선스 | **수정 필요(정답: Apache-2.0)** | LICENSE 원문 확인 결과 Apache-2.0. README의 MIT 뱃지는 오류(미갱신)이므로 본문에서는 각주로만 언급. |
| RpiMotorLib 최신 커밋 | **확인됨** | d39d390, 2026-05-11, 소유자는 gavinlyonsrepo(오기 주의 — 레포명이 아닌 계정명). 11~12월 신규 커밋 없음. |
| robot-hat 2.6.0 발행일 | **확인됨** | 2026-08-02(PyPI 업로드 시각 기준). |

이번 회차는 2회차(2026-10-12)에서 교훈으로 남긴 "애그리게이터 캐시보다 1차 소스를 우선한다"는 방법론을 유지하여, gpiozero changelog 누락 및 ros2_rpi_pwm_hardware_interface 라이선스 오표기 등 **문서/뱃지 수준의 오류를 원문(LICENSE, changelog.rst, PyPI 업로드 메타데이터) 직접 대조로 걸러냈다.**

---

## 6. 다음 회차 제언 (2026-12-21 예정)

1. **pigpio-rp5(kshetline) 활동 재확인** — 3회차째 상충 상태로 이월 중. 날짜 렌더링 문제의 원인을 구체적으로 특정(캐시 vs. 실제 메타데이터 차이)하거나, "확인 불가"로 최종 종결할지 판단 필요.
2. **PID 제어 루프 "부분적 해소" 평가의 재검증** — lidarbot/diffbot 외 추가 ROS2 조합 사례가 존재하는지 확인하고, 완성형 RC카 전용 패키지가 등장하는지 지속 추적.
3. **Buildroot의 pigpio 제거가 다른 배포판(Debian, Yocto 등)에서도 유사하게 진행되는지** 확인 — 생태계 이탈 추세의 범위를 파악.
4. **fast.io "OpenClaw Navigation" 가이드와 SaraKit 제품의 원문 URL 확보** — 현재 참고용으로만 기재된 상태를 다음 회차에 정식 검증 가능한 형태로 보완.
5. **robot-hat의 유지보수 추이(차기 릴리스 여부)** 확인 — 신규 프로젝트로서 지속성 평가 필요.

---

## 출처 목록

### 1차 소스 (GitHub/PyPI 공식, 교차검증 완료)
- gpiozero PyPI: https://pypi.org/project/gpiozero/ — 최신 버전 2.0.1.post3(2026-07-27) 확인
- gpiozero GitHub (changelog.rst / Releases): https://github.com/gpiozero/gpiozero — post3 내역 changelog 문서 미반영 확인(태그는 존재)
- RpiMotorLib GitHub: https://github.com/gavinlyonsrepo/RpiMotorLib — 최종 커밋 d39d390(2026-05-11), PyPI 패키지 버전 4.0.0(2026-03-21) 이후 정체
- pigpio GitHub Issue #589: https://github.com/joan2937/pigpio/issues/589 — 여전히 Open 상태
- Buildroot 커밋(pigpio 패키지 제거, 4cd487f, 2026-05-29): https://github.com/buildroot/buildroot — Issue #589 레퍼런스, Debian testing 제거/gcc15 빌드 깨짐 근거 명시
- kshetline/pigpio-rp5 GitHub: https://github.com/kshetline/pigpio-rp5 — 커밋 히스토리 기준 최신 커밋 2021-03-02(UI "Updated" 날짜는 상충으로 미인용)
- nick-hunter/Raspberry_Pi_TB6612FNG_Python GitHub: https://github.com/nick-hunter/Raspberry_Pi_TB6612FNG_Python — MIT, 11★/6forks, 마지막 업데이트 2018-01-22
- ros-controls/ros2_controllers GitHub: https://github.com/ros-controls/ros2_controllers — `pid_controller` 패키지
- atticusrussell/ros2_rpi_pwm_hardware_interface GitHub: https://github.com/atticusrussell/ros2_rpi_pwm_hardware_interface — Apache-2.0(LICENSE 원문 기준, README MIT 뱃지는 오류), humble 브랜치, 27 커밋
- TheNoobInventor/lidarbot GitHub: https://github.com/TheNoobInventor/lidarbot — Pi4+ROS2 Jazzy+TB6612FNG+홀센서 엔코더, diff_drive_controller+EKF
- fjp/diffbot GitHub: https://github.com/fjp/diffbot — ROS1(Noetic), Pi4B+Teensy3.2, 이중 PID 구조
- robot-hat PyPI: https://pypi.org/project/robot-hat/ — v2.6.0, 발행일 2026-08-02

### 2차 소스 / 참고용 (원문 URL 미확인 또는 라이브러리 아님)
- Hackster.io / Instructables 다수 프로젝트(Team 10's Epic Car, The Kernel Kart, GSA Owls, SuperCars!, Rice Demon Slayers, AutonRoboCar 등) — 개별 URL 미수록, 대학 수업(ELEC 424류) 과제물 패턴 관찰용
- fast.io "OpenClaw Navigation" 가이드 — 원문 URL 미확인, 참고용
- SaraKit (Pi CM4 캐리어보드, LEGO RC카) — 하드웨어 제품, 원문 URL 미확인, 참고용

### 비고
- "확인 불가/상충" 표기 항목(pigpio-rp5 최근 활동일 등)은 추측 없이 그대로 유지했으며, 향후 회차에서 추가 증거가 확보되기 전까지는 본 평가를 변경하지 않는다.
- 본 보고서는 CLAUDE.md 공통 규칙에 따라 검증된 사실과 미확인/추정 사항을 구분 표기했다.
