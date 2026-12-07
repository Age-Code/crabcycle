<div align="center">

# 🦀 CrabCycle (크랩사이클)

### 버려지는 홍게껍질로 새싹보리를 키우는 자동 재배 장치의 제어·관리 플랫폼

**Crab Shell → Fertilizer → Barley Sprout → Hanwoo Forage**

*남아서 버리는 것과 모자라서 사 오는 것을 잇습니다.*

[![Flutter](https://img.shields.io/badge/Flutter-3.9+-02569B?logo=flutter&logoColor=white)](https://flutter.dev/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.6-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com/)
[![ESP32](https://img.shields.io/badge/ESP32-000000?logo=espressif&logoColor=white)](https://www.espressif.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Cloudflare](https://img.shields.io/badge/Cloudflare_Tunnel-F38020?logo=cloudflare&logoColor=white)](https://www.cloudflare.com/)

</div>

---

## 📌 프로젝트 소개

**CrabCycle(크랩사이클)** 은 경북 동해안에서 버려지는 홍게껍질을 비료로 되살려 새싹보리를 키우고, 그 새싹보리를 조사료가 부족한 경북 한우 농가의 보완 조사료로 잇는 지역 자원순환 프로젝트입니다.

이 저장소는 그 가운데 **새싹보리 재배 장치를 제어하고 관찰하는 소프트웨어**를 담고 있습니다. 앱에서 급수·조명을 제어하면 Raspberry Pi가 펌프와 LED를 실제로 움직이고, 센서와 카메라가 재배 상태를 다시 앱으로 보내 줍니다.

> 한동대학교 리빙랩 프로젝트 · 팀 **무빙루프**
> 책임교수: **김세진 교수님**

### 기반 코드

이 저장소의 코드는 2026년 봄학기 캡스톤 디자인 2 프로젝트 **GreenLink**(IoT 기반 식물 성장 서비스)에서 출발했습니다. 모듈 폴더는 `crabcycle_*`로 바꿨지만, 코드 안의 식별자에는 GreenLink 이름이 남아 있습니다. 이름을 바꾸면 운영 중인 서버·장치의 설정을 함께 바꿔야 해서 그대로 두었습니다.

| 남아 있는 이름 | 위치 |
|---|---|
| `com.greenlink.greenlink` | 백엔드 Java 패키지 |
| `GREENLINK_*` | 환경변수 (`.env`, `greenlink.env`) |
| `greenlink-*.service` | Raspberry Pi systemd 서비스 |
| `greenlink.likepigs.shop` | 운영 주소 |

GreenLink에서 물려받은 기능(반려식물 등록, 출석·퀘스트, 도감 등)은 코드에 그대로 있으며, 크랩사이클에 맞춘 기능은 아래 [구현 현황](#-구현-현황)에 구분해 적었습니다.

---

## 🎯 해결하고자 한 문제

같은 경북 안에서 한쪽은 남아서 버리고, 한쪽은 모자라서 사 옵니다.

| 구분 | 현황 |
|---|---|
| **홍게껍질** | 경북 홍게의 약 60%가 포항 어선에서 나오고, 가공 후 남는 껍질은 포항에서만 하루 최대 약 24톤(팀 추정 상한). 수산부산물법의 재활용 지원 대상은 조개류 껍데기 6종뿐이라 게껍질은 제외 |
| **한우 조사료** | 경북은 전국 한우의 21.7%를 사육(전국 1위)하지만 사료작물 생산은 전국의 7.4%. 부족분은 다른 지역과 수입에 의존 |
| **재배 관리** | 새싹보리는 7~10일이면 수확하지만 수분이 85~90%라 곰팡이에 약함. 사람이 계속 들여다봐야 안정적으로 키울 수 있음 |

기존 방식의 한계는 다음과 같습니다.

- 🌾 **볏짚·수입 조사료**: 날씨와 환율에 따라 가격이 크게 변동
- 💧 **수경 새싹 사료 설비**: 비용이 곡물의 2~5배, 사람이 상시 관리
- 🦀 **게껍질 건조·사료화 선행 사례**: 효과를 검증한 자료와 판로 확보가 과제

크랩사이클은 **홍게껍질 비료 + 자동 재배 장치 + 관찰·제어 앱**을 묶어, 효과를 대조 실험으로 검증하면서 사람의 관리 부담을 줄이는 것을 목표로 합니다.

---

## ✨ 주요 기능

### 🌿 앱 / 재배 관리
- 회원가입·로그인 (이메일, Kakao·Google OAuth)
- 씨앗 사용을 통한 내 식물 생성, 별명 설정, 수확
- 식물 성장 상태 조회 (날짜 기준 GROWING / HARVESTABLE / HARVESTED)
- 인벤토리: 씨앗, 화분, 영양제 보유 및 사용 (영양제 1개당 수확까지 1일 단축)
- 화분 장착 (식물당 1개, 자동 교체)
- 수확 도감 (전체 식물 종 대비 수확 이력)

### 🎮 참여 유도 (GreenLink에서 물려받은 기능)
- 출석 체크 및 연속 출석(streak) 기록
- 일간 / 주간 / 월간 / 업적 퀘스트
- 퀘스트 진행도 자동 추적 (출석·수확 등 이벤트 연동)
- 보상 아이템 자동 지급

### 🌡️ IoT 센서 / 모니터링
- **ESP32 토양수분 센서**: 식물별 토양 수분 % 측정 및 자동 업로드
- **Raspberry Pi 환경 센서**: 온도·습도(DHT22), 조도(BH1750) 측정
- **실시간 MJPEG 영상 스트림**: 재배기 전체 화면 영상 제공 (새싹 생육·곰팡이 여부를 원격으로 확인)
- **센서 기록 그래프**: 토양 수분·온도·습도·조도의 24시간/7일 추이
- **장치 상태 표시**: 조명 켜짐/꺼짐, 최근 명령 실행 결과(완료/실패 사유), 센서 장기 미수신 경고

### 💧 원격 제어 / 자동화
- 앱에서 수동 물주기·조명 제어 명령 전송
- Raspberry Pi 릴레이를 통한 LED·펌프 실제 제어
- 센서값 기반 자동 물주기·조명 판단 (AutomationService)
- 데이터 기반 자동화 임계치 학습 (AutomationLearningService)

### 📸 일일 재배 사진 (썸네일)
- Raspberry Pi가 매일 09:00 실시간 영상에서 한 장을 캡처해 업로드
- 백엔드가 서버 디스크(Docker 볼륨)에 저장하고 `/images/**`로 제공
- 앱 홈·식물 상세 화면의 썸네일로 표시 (촬영 날짜 함께 표시)
- 보관 기간(기본 30일)이 지난 사진은 자동 정리, 식물별 최신 사진은 유지

### 🛠️ 관리자
- Thymeleaf 기반 운영 대시보드: 사용자·식물 수, 장치 온라인/오프라인, 최근 명령과 24시간 실패 건수
- 사용자·식물·아이템·퀘스트·IoT 장치 관리

---

## 🏗️ 시스템 아키텍처

```mermaid
flowchart TD
    U[👤 사용자] -->|화면 조작| F[📱 Flutter 앱]
    F -->|JWT REST API| B[🟢 Spring Boot 백엔드]
    B --> DB[(🗄️ MySQL DB)]
    F -->|MJPEG 스트림| PS[📹 Pi 카메라 서버]
    ESP[🔌 ESP32<br/>토양수분 센서] -->|HTTP POST| B
    PI[🍓 Raspberry Pi<br/>환경센서·카메라·릴레이] -->|센서/사진 POST<br/>명령 polling| B
    B -->|제어 명령| PI
    B -->|매일 캡처 사진 저장| IMG[(🖼️ 서버 디스크<br/>/images)]
    F -->|썸네일 조회| IMG
```

### 데이터 흐름

| 흐름 | 경로 |
|---|---|
| **제어 요청** | Flutter → Spring Boot → Raspberry Pi → Relay → Pump/LED |
| **센서 데이터** | ESP32/RPi Sensors → Spring Boot → MySQL → Flutter |
| **식물 사진** | RPi Camera(매일 09:00) → Spring Boot → 서버 디스크 → Flutter 썸네일 |

---

## 🛠️ 기술 스택

<table>
<tr>
<td valign="top" width="50%">

### Frontend
- **Flutter** (Dart `^3.9.2`)
- Material UI
- `http`, `shared_preferences`
- Kakao Flutter SDK
- Google Sign-In

### Backend
- **Spring Boot 4.0.6** (Java 17)
- Spring Security + JWT(jjwt)
- Spring Data JPA
- Thymeleaf (관리자 화면)
- OAuth2 (Kakao / Google)

### Database
- **MySQL**
- Soft delete 기반 관리
- ddl-auto: update

</td>
<td valign="top" width="50%">

### IoT Devices
- **ESP32** + PlatformIO Arduino
  - 토양수분 ADC (GPIO 34)
- **Raspberry Pi**
  - DHT22 (GPIO 4), BH1750 (I2C 0x23)
  - 릴레이 (펌프 GPIO 22 기본·LED GPIO 27)
  - Pi Camera (MJPEG)
- Active-LOW 릴레이 회로

### Infrastructure
- 학교 서버(Windows WSL) **Docker Compose**
- **Cloudflare Tunnel** (HTTPS, `greenlink.likepigs.shop`)
- 사진 저장: 서버 디스크(Docker 볼륨)

</td>
</tr>
</table>

---

## 📂 프로젝트 구조

본 저장소는 **4개 모듈을 단일 모노레포(monorepo)** 로 관리합니다. 각 모듈은 독립적으로 빌드·실행 가능합니다.

```text
crabcycle/
├── crabcycle_back/      # Spring Boot 백엔드 (REST API, 인증, JPA, 관리자 웹)
├── crabcycle_front/     # Flutter 앱 (사용자용 모바일 UI)
├── crabcycle_esp/       # ESP32 펌웨어 (토양수분 센서)
├── crabcycle_pi/        # Raspberry Pi (환경센서, 카메라, 릴레이 제어)
├── scripts/             # 운영 스크립트 (IoT 초기 구성)
└── docs/                # 기술 문서, 발표자료, 판넬
```

각 모듈별 상세 구조와 파일 역할은 `docs/` 폴더 내 다음 문서를 참고하세요.

- `PROJECT_OVERVIEW.md` — 전체 시스템 개요
- `BACKEND.md` — Spring Boot 백엔드
- `FRONTEND.md` — Flutter 앱
- `ESP.md` — ESP32 펌웨어
- `PI.md` — Raspberry Pi
- `DEPLOYMENT.md` — 학교 서버(winserver WSL Docker + Cloudflare 터널) 백엔드 배포 절차
- `INFRASTRUCTURE_SETUP_GUIDE.md` — (참고용, AWS 기준 구 가이드) 서버·DB·DNS·TLS·OAuth·IoT 구축 절차
- `HARDWARE_WIRING.md` — 실제 하드웨어 배선(핀 번호)과 단계별 연결·점검 절차
- `PROJECT_REVIEW.md` — 15가지 관점 점검 결과와 남은 권장 사항
- `API_SPECIFICATION.md` — REST API 명세
- `FUNCTIONAL_SPECIFICATION.md` — 기능 명세

---

## ✅ 현재 코드 검증 기준

2026-11-02 기준으로 다음을 확인했습니다.

- Backend: H2 테스트 프로필 테스트 통과, Docker 이미지 빌드·기동, 운영 서버(`greenlink.likepigs.shop`) 외부 접속 확인
- Flutter: `flutter analyze` 에러 0, 테스트 통과
- Raspberry Pi: 급수 시간 검증·릴레이·명령 워커 unit test 통과 (GPIO 실물 시험은 별도)
- ESP32: PlatformIO 빌드 성공 (실기기 시험은 별도)

현재 Backend와 Pi는 WATER 명령을 모두 **0초 초과, 30초 이하**로 제한하는 fail-closed 정책을 적용하며, 수동/자동 급수는 모두 30초 동안 펌프를 켭니다. `durationSeconds` key가 아예 없을 때만 Pi가 30초를 사용하며, null·문자열·boolean·비유한 수·0 이하·30초 초과 값은 펌프를 켜기 전에 거부하고 명령을 `FAILED`로 보고합니다. 30초는 실제 재배기 운영에 맞춰 정한 값이므로, 펌프나 화분을 바꾸면 유량과 안전 급수량을 다시 측정해 조정하세요. 자세한 산정 방법은 [Raspberry Pi 문서](./docs/PI.md)를 참고하세요.

## 🚀 실행 방법

> 실행 전, 각 모듈에서 필요한 값(JWT secret, DB 접속, OAuth 키, 장치 키 등)을 **외부 설정**으로 주입해야 합니다. 현재 소스와 설정에는 운영 URL·키·자격 정보 계열 값이 일부 포함되어 있으므로, 배포 전 외부화하고 노출 가능성이 있는 값은 교체해야 합니다. 문서에는 실제 값을 기록하지 않습니다.

### 1. Backend (Spring Boot)

```bash
cd crabcycle_back
./gradlew bootRun       # 개발 서버 실행
./gradlew test          # 테스트
./gradlew build         # JAR 빌드
```

**필요 설정**: MySQL 접속 정보, JWT secret, OAuth 클라이언트 설정, 사진 저장 폴더(`GREENLINK_IMAGE_DIR`, 기본 `./data/images`). 운영 배포는 [DEPLOYMENT.md](./docs/DEPLOYMENT.md) 참고

**최초 기동**: 빈 DB면 기본 식물(새싹보리, 수확까지 8일)과 가입 지급 아이템(새싹보리 씨앗, 기본 화분)이 자동 생성됩니다. 이미 운영 중인 DB에는 새싹보리와 씨앗이 추가될 뿐, 기존 식물과 아이템은 그대로 남습니다. ADMIN이 한 명도 없을 때 `GREENLINK_BOOTSTRAP_ADMIN_EMAIL`·`GREENLINK_BOOTSTRAP_ADMIN_PASSWORD`(12자 이상)를 주면 최초 관리자가 생성되며, 생성 후에는 두 환경변수를 제거합니다.

마지막 운영 확인 기록은 JAR를 수동 전송한 뒤 `screen` 세션에서 `java -jar`로 실행하는 방식입니다. Backend systemd unit과 자동 복구는 확인되지 않았습니다.

### 2. Frontend (Flutter)

```bash
cd crabcycle_front
flutter pub get
flutter run             # 디바이스/에뮬레이터 실행
flutter build apk       # Android 빌드
flutter build ios       # iOS 빌드
```

**필요 설정**: API base URL, 카메라 스트림 URL, Kakao/Google OAuth 설정

### 3. ESP32 (PlatformIO)

```bash
cd crabcycle_esp
pio run                 # 빌드
pio run -t upload       # 보드에 업로드
pio device monitor      # 시리얼 모니터
```

**필요 설정**: Wi-Fi SSID/비밀번호, 서버 endpoint, 장치 키

### 4. Raspberry Pi

```bash
cd crabcycle_pi
python3 -m venv .venv
source .venv/bin/activate
# 필요 패키지 설치 (RPi.GPIO, picamera2, adafruit_dht 등)

# 센서 측정 및 업로드
python3 sensor_main.py

# 카메라 MJPEG 스트림 서버
python3 stream_server.py

# 명령 폴링 및 펌프/LED 제어 워커
python3 command_worker.py
```

**필요 설정**: 서버 endpoint, 장치 키, 펌프 GPIO(`GREENLINK_PUMP_GPIO`, 기본 22). 재배기 1대에 식물 1개를 기준으로 하며 카메라는 전체 화면을 사용합니다. 식물 ID(`GREENLINK_USER_PLANT_ID`)는 선택이며, 비워 두면 Backend가 재배기에 연결된 현재 식물에 사진을 붙입니다. 상시 실행 서비스는 `crabcycle_pi/systemd/`, 주기 작업은 `crontab.example`을 사용합니다. (`greenlink.env.example` 참고)

**배선**: 센서·릴레이·펌프·LED를 몇 번 핀에 꽂는지는 [하드웨어 연결 가이드](./docs/HARDWARE_WIRING.md)를 따릅니다.

---

## 📊 구현 현황

| 구분 | 상태 | 비고 |
|---|---|---|
| 회원가입 / 로그인 (일반·OAuth) | ✅ 구현 완료 | Kakao·Google 포함 |
| 식물 등록 / 성장 / 수확 | ✅ 구현 완료 | 날짜 기준 상태 전환 |
| 인벤토리 / 화분 장착 / 영양제 | ✅ 구현 완료 | |
| 출석 / 퀘스트 / 도감 | ✅ 구현 완료 | ATTEND·HARVEST 자동 연동 |
| ESP32 토양수분 측정 | ✅ 구현 완료 | 10분 주기 |
| Pi 환경 센서 / 카메라 스트림 | ✅ 구현 완료 | DHT22, BH1750, MJPEG |
| 수동 / 자동 물주기 · 조명 | ⚠️ 부분 구현 | DeviceCommand 기반, Backend/Pi 양쪽 WATER 30초 상한 적용. 물리 유량 보정 필요 |
| 일일 식물 사진 썸네일 | ✅ 구현 완료 | 매일 09:00 캡처, 서버 디스크 저장, 30일 보관 |
| Admin Dashboard | ✅ 구현 완료 | 운영 현황 대시보드, HttpOnly cookie 로그인 |
| 서버 배포 | ✅ 운영 중 | 학교 서버 Docker + Cloudflare Tunnel (`greenlink.likepigs.shop`) |

### 크랩사이클 전용 기능

재배 실험 결과를 반영해 하나씩 추가하고 있습니다.

| 구분 | 상태 | 비고 |
|---|---|---|
| 새싹보리 기본 작물 | ✅ 구현 완료 | 기본 식물을 새싹보리(수확까지 8일)로, 가입 지급 씨앗을 새싹보리 씨앗으로 변경 |
| 앱·관리자 화면 표기 | ✅ 구현 완료 | 앱 이름과 화면의 서비스 이름을 CrabCycle로 변경 |
| 홍게껍질 비료 투입 기록 | 📝 예정 | 투입량(0·10·20·30g)과 투입일을 재배 기록에 연결 |
| 생육 자동 기록 | 📝 예정 | 지금은 새싹 수를 사람이 세어 기록. 일일 사진으로 대체 |
| 곰팡이·부패 조기 감지 (AI) | 📝 예정 | 카메라 영상 분류. 물 과다 조건에서 전량 폐기한 실험이 계기 |

---

## 🧪 재배 실험 (2026-2학기)

재배 장치와 별도로 진행한 실험 결과입니다. 자동화 기준값을 정하는 근거로 씁니다.

| 실험 | 조건 | 결과 |
|---|---|---|
| 씨앗 양 비교 | 씨앗 100·150·300g, 물 400g | 씨앗 1g당 새싹 7.28 / 6.11 / 3.45개 → **100g이 가장 효율적** |
| 물 양 비교 | 씨앗 200g, 물 400·600·800g | 400g 정상, 600·800g은 곰팡이·부패로 폐기 |
| 홍게껍질 비료 비교 | 비료 0·10·20·30g | 진행 중 |

---

## 🏆 차별점

| 구분 | 볏짚·수입 조사료 | 수경 새싹 사료 설비 | 게껍질 사료화 선행 사례 | **CrabCycle** |
|---|:---:|:---:|:---:|:---:|
| 지역 안에서 생산 | △ | ◯ | ◯ | **◯** |
| 날씨와 무관한 생산 | ✕ | ◯ | ◯ | **◯** |
| 버려지는 수산부산물 활용 | ✕ | ✕ | ◯ | **◯** |
| 센서·카메라 원격 관찰 | ✕ | △ | ✕ | **◯** |
| 앱에서 급수·조명 제어 | ✕ | △ | ✕ | **◯** |
| 대조 실험으로 효과 검증 | ✕ | △ | ✕ | **진행 중** |

원가는 아직 과제입니다. 현재 추정으로는 종자비만 따져도 볏짚의 7~9배 수준이어서, 볏짚을 대체하기보다 조사료가 부족한 시기를 보완하는 용도로 범위를 정했습니다.

---

## 👥 팀

팀 **무빙루프** (한동대학교 리빙랩 프로젝트)

| 이름 | GitHub |
|---|---|
| **박조이** (대표) | |
| **김종혜** | |
| **안광은** | [@Age-Code](https://github.com/Age-Code) |
| **김민제** | [@MinJe21](https://github.com/MinJe21) |

**책임교수**: 김세진 교수님

---

## 📄 문서

자세한 기술 문서는 `docs/` 폴더를 참고하세요. 문서 속 코드 인용에는 기반 코드(GreenLink)의 식별자가 그대로 나옵니다.

- 📐 [시스템 개요](./docs/PROJECT_OVERVIEW.md)
- 🟢 [백엔드 분석](./docs/BACKEND.md)
- 📱 [프론트엔드 분석](./docs/FRONTEND.md)
- 🔌 [ESP32 펌웨어](./docs/ESP.md)
- 🍓 [Raspberry Pi](./docs/PI.md)
- 🚀 [배포 가이드](./docs/DEPLOYMENT.md)
- 🔧 [하드웨어 연결 가이드](./docs/HARDWARE_WIRING.md)
- 🏗️ [신규 인프라 구축·운영 가이드](./docs/INFRASTRUCTURE_SETUP_GUIDE.md)
- 🔗 [API 명세](./docs/API_SPECIFICATION.md)
- 📋 [기능 명세](./docs/FUNCTIONAL_SPECIFICATION.md)

### 프로젝트 자료

- 🎤 [발표자료 (본편 15쪽 + 부록 24쪽)](./docs/CrabCycle_발표자료.pdf) — 문제 정의, 해법, 실험 결과, 근거 자료
- 🖼️ [판넬](./docs/CrabCycle_판넬.pdf) — 전시용 판넬의 축소본 (인쇄용 원본은 용량이 커서 저장소에 넣지 않음)

---

<div align="center">

**🦀 CrabCycle — 버려지는 홍게껍질을 경북 한우의 먹이로 잇는 자원순환 프로젝트**

한동대학교 리빙랩 · 팀 무빙루프

</div>
