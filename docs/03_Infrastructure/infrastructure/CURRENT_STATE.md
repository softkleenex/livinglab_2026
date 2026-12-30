# MDGA - 현재 인프라스트럭처 현황 (Current State)

본 문서는 MDGA 프로젝트가 현재 의존하고 운영되고 있는 라이브 환경의 인프라스트럭처 컴포넌트를 상세히 기술합니다.

## 0. 운영 상태 (2026-12-30 기준)

프로젝트 종료에 따라 백엔드와 DB는 중지된 상태입니다. 아래 1~5절은 운영 당시의 구성입니다.

| 구성 요소 | 상태 | 비고 |
|---|---|---|
| Frontend (Cloudflare Pages) | 접속 가능 | API를 사용하는 기능은 동작하지 않음 |
| Backend (Render `mdga-api`) | 중지 (Suspended) | 2026-12-30 수동 중지, 요청 시 503 반환 |
| Database (Supabase) | 일시정지 (Paused) | 대시보드 재개 기한 2027-07-09, 이후에는 데이터 다운로드만 가능 |

재가동 절차는 [배포 가이드 4절](./DEPLOYMENT_GUIDE.md#4-서비스-재가동-절차)을 참고하세요.

### 작업 기록: 2026-12-30 - Render 서버 종료 알림 해결
*   **요약:** 반복되던 `Exited with status 1` 알림의 원인을 확인하고 서비스를 중지.
*   **내용:** Supabase가 일시정지되어 DB 접속이 실패했고, import 시점의 `create_all()` 예외로 서버 프로세스가 종료됨. `backend/app/core/database.py`에서 접속 실패(`OperationalError`)를 로그로 남기고 기동을 계속하도록 수정.
*   **결과:** DB가 없는 환경에서 수정 전 exit 1, 수정 후 정상 기동 및 `/health` 200 (`"database": "disconnected"`) 확인. 이 수정은 Render에 아직 배포되지 않음.
*   **이슈:** DB가 필요한 API는 Supabase를 재개해야 동작함. 테스트 `test_get_object_with_data_entries`는 수정 전후 동일하게 실패(원인 미조사).

## 1. Frontend: Cloudflare Pages
*   **유형:** Global Edge CDN & Static Site Hosting
*   **배포 단위:** `dist/` (Vite Build Output)
*   **특징 및 이유:**
    *   글로벌 엣지 네트워크를 통한 매우 빠른 초기 로딩 속도 보장.
    *   무제한에 가까운 대역폭(Bandwidth) 제공으로 트래픽 스파이크에 강함.
    *   GitHub과 직접 연동되어 Main 브랜치 푸시 시 자동 빌드 및 배포(CI/CD) 기본 제공.
    *   SSL/TLS 인증서 자동 갱신 및 적용.

## 2. Backend: Render.com (Web Service)
*   **유형:** Managed Container Service (PaaS)
*   **배포 단위:** `Dockerfile` (Python 3.11 환경)
*   **설정 및 특징:**
    *   **Start Command:** `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
    *   **Environment Variables:** 데이터베이스 DSN, 각종 API Key(Gemini, 기상청, Google Drive) 주입.
    *   **Auto-Deploy:** GitHub Webhook을 통해 Main 브랜치 업데이트 시 자동 배포.
    *   **Health Check & E2E Testing:** `/api/v1/health` 엔드포인트를 통해 컨테이너 상태 모니터링. 추가적으로 `test_production.py` E2E 테스트 스크립트를 통해 Render 배포 환경에서의 통합 플로우가 상시 검증되고 있습니다.

## 3. Database: Supabase (Managed PostgreSQL)
*   **유형:** Database as a Service (DBaaS)
*   **버전:** PostgreSQL 15+
*   **특징 및 구성:**
    *   완전 관리형 RDBMS로, 자동 백업(Daily) 및 복구(Point-in-Time Recovery) 지원.
    *   커넥션 풀링(Connection Pooling, PgBouncer 내장)을 통해 FastAPI의 비동기 세션 부하 분산.
    *   Alembic을 활용한 마이그레이션 적용 및 `DB_SCHEMA.md`에 정의된 3NF 스키마 유지 (`DataAPIKey` 등 최신 스키마 포함).
    *   (선택적) RLS(Row Level Security)를 활성화하여 DB 레벨에서의 데이터 접근 통제 가능.

## 4. Data Lake & File Storage: Google Drive
*   **유형:** Cloud File Storage
*   **접근 방식:** Google Drive API (REST API)
*   **특징 및 사용 이유:**
    *   비용 효율성: 초기 MVP 및 소규모 서비스 운영 시 AWS S3 대비 비용 효율적이며, 관리자(농업 기관 등)가 Drive UI를 통해 원본 파일(사진, CSV)을 직관적으로 확인 가능.
    *   **보안 스코프:** `https://www.googleapis.com/auth/drive.file` 스코프를 사용. 이는 애플리케이션(MDGA)이 직접 업로드하거나 생성한 파일/폴더에만 접근을 허용하여, 사용자의 전체 드라이브 데이터를 읽지 못하도록 하는 최소 권한(Least Privilege) 원칙 준수.
    *   **데이터 맵핑:** Drive에서 반환받은 `file_id`와 `webViewLink`를 Supabase `data_entries` 테이블에 저장하여 관계형 데이터와 비정형 데이터를 연결.

## 5. AI & External Services
*   **Google Gemini 2.5 Pro Vision:** 멀티모달 파서 (비정형 데이터 -> 정형 JSON). Render 백엔드에서 API 형태로 호출.
*   **공공데이터포털 (기상청):** Render 백엔드 내부 스케줄러(APScheduler)가 주기적으로 호출하여 날씨 데이터를 동기화.
