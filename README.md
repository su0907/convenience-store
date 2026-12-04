# 🏪 편의점 근태 및 인수인계 관리 시스템 - Backend

편의점 점장과 아르바이트생을 위한 **출퇴근, 근무 스케줄, 급여, 인수인계 관리 서비스**의 API 서버입니다.
웹(점장용)과 모바일 앱(직원용)이 이 서버를 함께 사용합니다.

| 저장소 | 설명 |
|---|---|
| **convenience-store** (현재) | Spring Boot API 서버 |
| [convenience-store-frontend](https://github.com/su0907/convenience-store-frontend) | React 웹 (점장용 관리 화면) |
| [convenience-store-app](https://github.com/su0907/convenience-store-app) | React Native 앱 (직원용) |

## 주요 기능
- **위치 기반 출퇴근**: 매장 좌표에서 500m 안에 있을 때만 출근할 수 있도록 Haversine 공식으로 거리를 계산
- **지각 자동 감지**: 출근 시각을 그날 스케줄과 비교해, 늦으면 점장에게 텔레그램 알림 전송
- **AI 인수인계 분석**: 인수인계 내용을 로컬 LLM(Ollama)이 분석해 재고 부족, 시설 문제, 고객 불만 같은 이상 상황을 감지하면 텔레그램으로 알림
- **급여 계산**: 출퇴근 기록과 시급으로 월 급여를 계산하고, 주 근무시간에 따른 주휴수당까지 반영
- **스케줄, 공지사항** 관리
- **인증**: JWT 로그인, BCrypt 비밀번호 암호화, 점장(MANAGER)과 직원(STAFF) 권한 구분

## 기술 스택
| 구분 | 기술 |
|---|---|
| Language | Java |
| Framework | Spring Boot, Spring Security, Spring Data JPA, WebClient |
| Database | MySQL |
| 인증 | JWT (jjwt) |
| 외부 연동 | Telegram Bot API, Ollama (로컬 LLM) |

## 구조
도메인별로 패키지를 나눠 controller, service, repository, entity, dto 계층을 구성했습니다.
```
src/main/java/com/convenience/store/
├── domain/
│   ├── user/         # 회원가입, 로그인, 직원 관리
│   ├── attendance/   # 출퇴근, 지각 감지
│   ├── schedule/     # 근무 스케줄
│   ├── salary/       # 급여, 주휴수당 계산
│   ├── handover/     # 인수인계 + AI 분석
│   ├── notice/       # 공지사항
│   └── store/        # 매장 위치
└── global/
    ├── security/     # JWT 필터, 인증
    └── config/       # Security, CORS, Telegram, Ollama 설정
```

## API
| 기본 경로 | 설명 |
|---|---|
| `/api/auth` | 회원가입, 로그인 |
| `/api/users` | 직원 조회 |
| `/api/attendance` | 출근(`/clock-in`), 퇴근(`/clock-out`), 오늘/내 기록 조회 |
| `/api/schedule` | 스케줄 등록, 조회, 수정, 삭제 |
| `/api/salary` | 급여 계산(`/calculate/{userId}`), 조회 |
| `/api/handover` | 인수인계 작성, 조회 |
| `/api/notice` | 공지사항 CRUD |
| `/api/store` | 매장 위치 등록, 조회 |

## 실행 방법
```bash
# 1. MySQL에 convenience_store 데이터베이스 생성

# 2. 설정 파일 준비
cp src/main/resources/application-local.yml.example src/main/resources/application-local.yml
#    DB 비밀번호, JWT 시크릿, 텔레그램 봇 토큰 입력

# 3. (선택) AI 인수인계 분석을 쓰려면 Ollama 설치 후 모델 받기
ollama pull hermes3

# 4. 실행
./gradlew bootRun --args='--spring.profiles.active=local'
```
