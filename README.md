# Setmon Backend

> **One moment, every hour** — 좋아요도 댓글도 없는, 나만의 순간 영상 일기

매시 정각 알림이 오면 2초짜리 순간을 찍고, 다음 날 00:10에 서버가 하루치 클립을 한 편의 브이로그로 이어 붙여 주는 **Setmon** 앱의 Backend 입니다.
찍은 하루는 월별 사진 캘린더로 쌓이고, 친구는 서로의 캘린더를 **보기만** 할 수 있습니다.

- Android App: [FE_dev](https://github.com/Team-setmon-dev/FE_dev) — 앱 구조·실행 방법은 FE 레포 README 참고
- 앱 설치 파일(APK): FE_dev 레포 최상위 [`setmon.apk`](https://github.com/Team-setmon-dev/FE_dev/raw/main/setmon.apk)
- API 명세(Notion): [Setmon API](https://app.notion.com/p/031dd00d6f4143d48e50f848360c0c4d)

## 주요 기능

- 인증: 이메일 회원가입·로그인, JWT Access(1시간) / Refresh(14일) 토큰
- 클립: S3 Presigned URL 직접 업로드(10분 유효), 현재 시간대 슬롯 검증, 같은 시간대 재촬영 시 교체, 대표 클립 지정
- 브이로그: 매일 00:10 전날 클립을 FFmpeg로 자동 합성, 클립이 바뀌면 다시 생성, 10분 타임아웃·자동 재시도
- 캘린더: 월별 대표 썸네일, 날짜별 브이로그·시간대별 클립 조회 (본인·수락된 친구만)
- 친구: 친구 코드로 요청·수락·거절·삭제 (보기 전용, 반응 기능 없음)
- 알림: 매시 촬영 알림, 브이로그 완성 알림(FCM), 알림 시간대·on/off 설정
- 사용자: 내 정보, 기기 토큰 등록, 회원 탈퇴

## Tech Stack

- Java 17, Spring Boot 4.1
- Spring Data JPA, MySQL 8
- Spring Security, JWT
- AWS S3, FFmpeg, Firebase(FCM)
- Docker Compose, AWS EC2, GitHub Actions, Docker Hub

## Architecture

- 단일 모듈 구성, 도메인 중심 레이어드 패턴(`controller → service → repository → entity`)
- 도메인 패키지: `auth`, `user`, `friend`, `clip`, `calendar`, `vlog`, `notification`, `storage`, `common`
- 영상 파일은 서버를 거치지 않고 앱이 S3에 직접 올리며, 서버는 메타데이터만 저장합니다.
- 브이로그는 `VlogWorker` 가 작업 큐(`PENDING → PROCESSING → DONE / FAILED`)를 폴링해 비동기로 만듭니다.

## 디렉토리 구조

```text
BE_dev/
├── .github/workflows/deploy.yml   # GitHub Actions CI/CD
├── docs/
│   ├── ERROR_CODES.md             # 에러 코드 명세
│   └── FCM.md                     # FCM 연동 문서
├── src/main/java/com/example/setmon/
│   ├── SetmonApplication.java
│   ├── auth/                      # 회원가입, 로그인, JWT
│   ├── user/                      # 내 정보, 설정, 디바이스 토큰, 탈퇴
│   ├── friend/                    # 친구 요청/수락/거절/목록/삭제
│   ├── clip/                      # Presigned URL, 클립 CRUD, ClipSlotResolver
│   ├── calendar/                  # 월간/일별 캘린더 조회
│   ├── vlog/                      # 브이로그 조회/요청 및 worker/(스케줄러, 워커, FFmpegVlogComposer)
│   ├── notification/              # CaptureReminderScheduler, FCM 발송(FcmPushSender)
│   ├── storage/                   # S3 설정, StorageService, StorageKeys
│   └── common/                    # Security, 전역 예외 처리, 공통 설정(config, entity, tx)
├── src/test/                      # 단위/통합 테스트 및 샘플 mp4
├── Dockerfile
├── docker-compose.yml
├── run-local.sh
└── .env.example
```

## Getting Started

### 요구 사항

- JDK 17
- Docker (로컬 MySQL 컨테이너용)
- FFmpeg
- AWS S3 버킷·액세스 키
- (선택) Firebase 서비스 계정 키 — 없으면 푸시는 실제로 보내지 않고 로그만 남김

### 실행

```bash
# .env 준비 (.env.example 참고)
cp .env.example .env

# 로컬 실행 (MySQL 컨테이너 기동 + .env 로딩 + bootRun)
./run-local.sh

# 빌드
./gradlew clean build

# 테스트 (H2 사용)
./gradlew test
```

## API 문서

서버 실행 후 Swagger UI 에서 확인할 수 있습니다 (`/swagger-ui.html`). 총 19개 REST API.

- API 목록: [docs/API.md](docs/API.md)
- 에러 코드: [docs/ERROR_CODES.md](docs/ERROR_CODES.md) — 모든 에러는 `{"code", "message"}` 형식
- 푸시 알림(FCM) 앱 연동: [docs/FCM.md](docs/FCM.md)

## CI/CD

- `main` 브랜치 push → Gradle 빌드 → Docker 이미지 빌드·Docker Hub 푸시 → EC2에서 `docker compose` 로 배포
- 워크플로 정의: [.github/workflows/deploy.yml](.github/workflows/deploy.yml)

## Troubleshooting

- **FFmpeg 메모리 초과**: 클립을 한 번에 넣어 합성하면 24클립 기준 400MB를 넘겨 서버에서 강제 종료됨 → 클립을 하나씩 같은 형식(.ts)으로 변환한 뒤 재인코딩 없이 이어 붙이는 2단계 방식으로 변경
- **FCM 발송 실패**: Spring Boot가 `httpclient5` / `httpcore5` 를 올리면서 `Not in GZIP format` 오류로 전부 실패 → `build.gradle` 에서 firebase-admin 9.4.3 기준 버전으로 고정
- **작은 서버**: FFmpeg 작업이 매시 알림 스케줄러를 막지 않도록 스케줄러 스레드 풀을 분리하고, FFmpeg가 멈추면 제한 시간 후 강제 종료

## Team

| 이름 | 역할 | 담당 |
|------|------|------|
| 신지후 | FE | UI/UX 디자인, 앱 전체 화면 |
| 이예은 | BE | 서버 API·DB, JWT 인증, 브이로그 작업 큐, 푸시 모듈 |
| 장성환 | Video & Infra | 2초 촬영·업로드, FFmpeg 합성·재시도, AWS·CI/CD |

## License

[MIT License](LICENSE)
