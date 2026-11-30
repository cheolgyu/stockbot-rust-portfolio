> 원본 저장소와 개발 이력을 보고 싶으시면, 이력서의 연락처로 GitHub 초대에 사용할 이메일 주소를 알려 주세요. 확인 후 초대하겠습니다.

# Stockbot Rust | 공통 배치 설계·비동기 처리·SQL·Rust/WASM 웹·AWS 배포

국내 주가와 거래량을 모아 여러 해의 가격 흐름·기간별 통계를 같은 기준으로 비교하는 개인 리서치 도구입니다. **수집 → Rust Job/Step → PostgreSQL 가공·집계 → Actix API → Yew/Rust WASM 조회·운영 화면**을 연결했습니다.

Spring Batch의 Job/Step 개념을 참고한 **Rust 공통 배치 실행 구조**, 수집·계산·저장을 연결하는 **생산자·소비자 파이프라인**, **Rust/WASM 웹과 컴포넌트 CSS**, **Docker 빌드 기반과 GitHub Actions 4개 배포 경로**를 직접 구성했습니다.

이 저장소는 원본 `cheolgyu/stockbot-rust`의 **main 18c1f8e**를 복사해 공개 검토용으로 정리한 소스 스냅샷입니다. 운영 식별값·주소·자격증명 참조는 예시 값으로 바꿨고, 원본의 PR·Actions 실행 기록·전체 개발 이력은 가져오지 않았습니다. 원본은 비공개이며 위 안내에 따라 검토 초대를 요청할 수 있습니다.

## 전체 시스템 구성

아래는 소스와 배포 설정에 나타난 구성입니다. EC2는 **DB / API·스케줄러 / 배치의 3역할**로 나눴으며, 현재 실행 중인 자원이나 공개 사본의 배포 완료를 나타내지는 않습니다.

```mermaid
flowchart TB
  subgraph Dev[개발 환경]
    Compose["Docker Compose<br/>batch · site-api · PostgreSQL"]
  end
  Git["GitHub 소스"]
  Compose -->|소스 변경·커밋| Git
  subgraph CI[GitHub Actions - 4개 workflow]
    Native["site-api · batch · batch_exe<br/>QEMU + Buildx / linux-arm64"]
    WebBuild["site<br/>Trunk / Rust-WASM + CSS"]
  end
  Git --> Native
  Git --> WebBuild
  subgraph AWS[AWS - 배포 및 실행 구성]
    ECR["ECR<br/>API · 배치 · 스케줄러 이미지"]
    DeployS3["S3 배포 묶음<br/>run.sh + appspec + 환경 파일"]
    CD[CodeDeploy]
    WebS3["S3<br/>웹 정적 산출물 dist"]
    subgraph AppHost[EC2 - API와 스케줄러]
      API["Docker / Actix API"]
      Timer["Docker / batch_exe"]
    end
    DB["EC2 - PostgreSQL<br/>시세 · 집계 · 실행계획 · 이력"]
    Worker["EC2 - 배치<br/>systemd → Docker / Rust Job-Step"]
  end
  Native --> ECR
  Native -->|API와 스케줄러| DeployS3
  DeployS3 --> CD
  CD -->|AfterInstall 컨테이너 교체| API
  CD -->|AfterInstall 컨테이너 교체| Timer
  ECR -->|pull| API
  ECR -->|pull| Timer
  ECR -->|부팅 후 pull| Worker
  WebBuild --> WebS3
  Browser["브라우저<br/>Yew · Rust-WASM · CSS"]
  WebS3 -->|정적 웹 산출물| Browser
  Browser <-->|HTTP / JSON| API
  API <-->|조회·계획·이력| DB
  Timer -->|heartbeat 기록| DB
  Timer -->|POST /batch 실행 요청| API
  API -->|user-data 설정·시작 / 정지| Worker
  External["Naver HTTP · KRX Excel"] --> Worker
  Worker <-->|시세 조회·결과와 이력 저장| DB
  Worker -->|완료 요청 DELETE /batch/id| API
```

배포 연결은 [workflow 4개](.github/workflows), 실행 연결은 [배치 실행 API](site-api/src/handler/batch.rs#L45-L106), [EC2 부팅 후 컨테이너 실행](aws/batch/stockbot-batch-start.sh#L17-L59), [스케줄러](batch_exe/src/kr/timer.rs#L30-L123)에서 확인할 수 있습니다.

## 먼저 볼 구현

| 경험 | 해결한 문제와 바로 볼 코드 |
| --- | --- |
| 공통 배치 설계 | **실행 절차와 이력 관리를 공통화하고, 수집·계산·집계를 Job/Step으로 조립**. [Job 등록](batch/src/main.rs#L62-L75) · [JobRun](batch/src/utils/batch/job.rs#L14-L39) · [StepBuilder](batch/src/utils/batch/step.rs#L10-L49) |
| 수집·웹 스크래핑 | **HTTP 응답·Excel·HTML을 입력 형식별로 수집·파싱하고 내부 모델로 변환**. [Naver 응답 파싱](batch/src/downloader/naver/parer_file.rs#L16-L73) · [KRX OTP→Excel](batch/src/downloader/krx/krx_download.rs#L53-L110) · [HTML CSS 선택자](batch/src/job/input_news/naver/scraping.rs#L93-L185) |
| 비동기 처리 | **DB 조회 생산자와 bound 계산·저장 소비자를 분리하고, 채널 대기와 완료 합류를 구성**. [용량 1 채널·다중 소비자](batch/src/job/bound/step_bound_upsert.rs#L25-L106) · [계산·UPSERT](batch/src/job/bound/step_bound_upsert.rs#L114-L192) |
| 시계열·분석 SQL | [거래일 RANK](batch/init/init-2-tick.x_tick.sql#L12-L42), [종목별 LAG](batch/init/init-8-hist.price_chg.sql#L33-L74), [월·주·분기 UNION ALL·순위](batch/init/init-7-agg_vol.sql#L57-L109), [CTE·윈도 집계·반복 빈도](batch/init/init-7-agg_vol.sql#L134-L241) |
| 테이블·조회 설계 | [종목·시세 복합키·날짜 파티션](batch/init/init-1.sql#L9-L128), [bound 스키마](batch/init/init-2-bound.sql#L14-L47), [실행이력 FK](batch/init/init-0-system.sql#L2-L25) |
| 배치 운영 조회 | [실행이력 저장](batch/src/utils/batch/model.rs#L7-L52) → [Actix 로그 조회](site-api/src/handler/system.rs#L57-L85) → [WASM Job/Step 이력 표](site/src/components/table/tb_batch_log.rs#L152-L200) |
| API·모듈 | 9개 workspace crate, [공유 BatchParams·utoipa 계약](batch_model/src/app_type/batch_run_type.rs#L1-L44), [OpenAPI·Swagger UI](site-api/src/main.rs#L55-L125) |
| Rust/WASM 웹·CSS | **분석 목록·종목 상세·운영 화면을 Rust로 구현하고 검색·정렬·페이징과 API를 연결**. [Yew 진입점](site/src/main.rs#L11-L15) · [공통 레이아웃](site/src/app.rs#L122-L151) · [직접 작성한 CSS](site/src/asset/css/input_tailwind.css#L64-L112) |
| Docker·Compose | **공통 툴체인 → 서비스별 선행 빌드 → 실행 이미지**, 웹은 WASM 정적 산출물로 분기. [공통 base](aws/base-aarch64.dockerfile#L1-L18) · [개발 Compose](docker-compose.yml#L2-L74) |
| GitHub Actions CI/CD | **API·배치·스케줄러·웹 4개를 산출물과 배포 방식에 따라 분리**. [API](.github/workflows/site-api.yml) · [배치](.github/workflows/batch.yml) · [스케줄러](.github/workflows/batch_exe.yml) · [WASM 웹](.github/workflows/site.yml) |

## 1. Spring Batch 개념을 참고한 Rust 공통 배치 설계

수집·bound 계산·각종 집계는 처리 내용과 실행 순서가 다릅니다. 작업별로 중복되기 쉬운 **실행 전후 기록과 단계 호출은 공통부에 두고, 업무 로직은 Job/Step 구현으로 확장**했습니다. 참고한 개념은 [Spring Batch의 Job/Step 및 Reader·Processor·Writer](https://docs.spring.io/spring-batch/reference/step/chunk-oriented-processing/configuring.html)입니다.

| 계층 | 직접 구현한 책임 | 코드 |
| --- | --- | --- |
| `BatchBuilder` | 서로 다른 Job을 `Vec<Box<dyn JobRun + Sync>>`에 등록하고 순서대로 실행. Batch ID 생성과 전체 시작·종료 시간 관리 | [등록·실행](batch/src/utils/batch/batch.rs#L15-L59) |
| `JobRun` | 기본 `exec`가 시작 기록 → 개별 Job의 `run` → 정상 종료 기록을 감쌈. 개별 Job은 필요한 Step을 조합 | [공통 실행 절차](batch/src/utils/batch/job.rs#L14-L39) |
| `StepBuilder<T: Step>` | 시작 기록 → `read` → `process` → `write` → 정상 종료 기록을 공통 절차로 실행 | [제네릭 실행기와 Step trait](batch/src/utils/batch/step.rs#L10-L49) |
| `TbBatch` | 같은 `batch_id`에 Job/Step 이름과 시각·소요시간을 기록해 API·운영 화면과 연결 | [이력 모델과 INSERT](batch/src/utils/batch/model.rs#L7-L52) |

실제 [기본 배치 등록](batch/src/main.rs#L62-L75)은 `JobInputData → JobBound → JobAggCP → JobAggVol → JobAggBound → JobRateByDate`의 **6개 Job**입니다. [수집 Job](batch/src/job/input_data/job_config.rs#L21-L54)은 종목 상세 → 종목 상태 → 가격 수집 → 등락 가공 Step을, [bound Job](batch/src/job/bound/job_config.rs#L13-L32)은 거래일 축 설정 → 구간 계산·저장 → 조회용 가공 Step을 조립합니다. 새로운 작업은 `Step` 구현 → Job 조합 → `BatchBuilder` 등록으로 추가합니다.

Job/Step 호출은 `await`로 **순서대로 진행**하며, 작업 안에서 동시 처리가 필요한 부분은 아래 생산자·소비자로 분리했습니다. 현재 `read/process/write`는 프로젝트의 단계 규약이며, 일부 Step은 `process` 안에서 저장까지 수행합니다. 공통 chunk 트랜잭션·체크포인트·자동 재시작은 별도 구현이 필요합니다.

## 2. 작업 재료 준비와 계산·저장을 겹치는 비동기 처리

종목별 시세 조회와 이미 읽은 데이터의 계산·저장을 연결하기 위해 **생산자가 처리 재료를 만들고 여러 소비자가 나눠 처리하는 파이프라인**을 구성했습니다. 채널을 복제한 소비자는 같은 작업을 모두 받는 것이 아니라 수신한 작업을 분담합니다.

```mermaid
flowchart LR
  P["생산자 1개<br/>종목 × 시가·종가·고가·저가 SQL 조회"]
  Q["bounded 채널 - 용량 1<br/>시세 배열 + 종목 ID + 가격 종류"]
  C["여러 소비자<br/>MakeBound 구간·기울기 계산"]
  D["PostgreSQL<br/>hist.bound UPSERT"]
  P -->|send.await| Q -->|recv.await| C --> D
```

- **작업 단위:** [종목·가격 종류별 기존 bound 시작일](batch/src/job/bound/utils.rs#L53-L74)을 구하고, [그 이후 시세를 거래일 순으로 조회](batch/src/job/bound/utils.rs#L14-L47)해 배열과 식별값을 전달합니다.
- **속도 차이 조절:** [용량 1의 채널에 `send().await`](batch/src/job/bound/step_bound_upsert.rs#L36-L79)하므로 소비자가 밀리면 생산자도 기다립니다. 채널에 대기 중인 배열 수를 제한하며, 소비자가 처리 중인 배열·전체 메모리를 1개 분량으로 제한하는 구조는 아닙니다.
- **처리 분담:** 소비자 수는 [`max(1, 종목 수 × 4 / 100)`](batch/src/job/bound/step_bound_upsert.rs#L85-L95)로 정합니다. 각 소비자는 [`MakeBound::run()`으로 구간·기울기를 계산](batch/src/job/bound/hist_make_bound.rs#L13-L97)하고, [`(code_id, line, p1x)` 충돌 시 기존 행을 갱신](batch/src/job/bound/step_bound_upsert.rs#L157-L192)합니다.
- **단계 완료:** 소비자를 먼저 모두 생성한 뒤 [각 `JoinHandle`과 생산자 종료를 대기](batch/src/job/bound/step_bound_upsert.rs#L90-L106)해 정상 경로에서 후속 Step으로 넘어갑니다. 계산은 Tokio 소비자 안의 동기 함수이며 별도 CPU 전용 풀은 없습니다.

[Naver 가격 수집](batch/src/job/input_data/setp_price_naver.rs#L87-L191)도 생산자·소비자로 나눴지만, 전달하는 것은 **시세 배열이 아닌 종목 ID와 다운로드 파일 경로**입니다. 생산자가 순차 HTTP 다운로드·파일 저장을 하고, 여러 소비자가 이전 파일을 파싱·UPSERT하도록 작업을 겹쳤습니다. [한 파일의 가격 목록은 트랜잭션으로 저장](batch/src/job/input_data/setp_price_naver.rs#L199-L220)합니다. 이 경로는 전송을 별도 태스크로 생성하므로, 용량 16의 채널만으로 전체 대기 태스크 수까지 제한하지는 않습니다.

## 3. 입력 형식에 따라 수집과 파싱 분리

네트워크 요청·원본 파일과 외부 형식을 다루는 파서·내부 저장 모델을 나눴습니다. 수집기와 파서의 변경을 공통 Job/Step 실행 절차와 분리한 구성입니다.

| 입력 | 수집 → 변환 → 저장 연결 |
| --- | --- |
| Naver 시세 HTTP 응답 | [종목별 마지막 저장일 조회](batch/src/job/input_data/setp_price_naver.rs#L31-L62) → [요청·파일 저장](batch/src/downloader/naver/naver_download.rs#L15-L46) → [인용부호·빈 값 정리 후 날짜·가격·거래량을 `AddPrice`로 변환](batch/src/downloader/naver/parer_file.rs#L16-L82) → [종목·거래일 기준 UPSERT](batch/src/job/input_data/setp_price_naver.rs#L194-L220) |
| KRX Excel | [OTP 발급 → 파일 다운로드 POST](batch/src/downloader/krx/krx_download.rs#L53-L110) → [Sheet1 파싱·종목 상태 모델 연결](batch/src/job/input_data/setp_code_state.rs#L42-L111) |
| Naver 뉴스 HTML | [날짜 범위·페이지 순회, `news_area` 및 날짜·매체·제목·링크 선택자 파싱](batch/src/job/input_news/naver/scraping.rs#L93-L185). 이 모듈은 기본 배치 미등록·소비자 await 누락이 남은 별도 구현 |

## 4. 조회·운영 웹도 Rust/WASM으로 구현

`site`는 **Yew의 클라이언트 렌더링과 yew-router를 사용하는 Rust/WASM SPA**입니다. 주가 분석 목록·종목별 상세·배치 운영 화면을 컴포넌트로 나누고, **Tailwind CSS와 직접 작성한 컴포넌트 CSS**로 화면을 구성했습니다.

| 구현한 부분 | 설계와 확인할 코드 |
| --- | --- |
| 화면과 공통 레이아웃 | [Rust 렌더러 진입점](site/src/main.rs#L11-L15) → [NavBar·SideNav·페이지 영역·맨 위로 버튼](site/src/app.rs#L122-L151) → [분석·종목·운영 화면 라우팅](site/src/route.rs#L14-L56) |
| 화면폭별 배치·직접 작성한 CSS | [검색 영역·가로 스크롤 표·페이징 스타일](site/src/asset/css/input_tailwind.css#L64-L112), [앱·사이드 메뉴·스크롤·종목 상세 레이아웃](site/src/asset/css/input_tailwind.css#L152-L277), [화면폭에 따른 메뉴 상태](site/src/app.rs#L156-L238) |
| 검색·정렬·페이지 조회 | [검색 조건 변경 → URL 쿼리 반영 → 비동기 API 재조회](site/src/pages/bound.rs#L80-L148). [공통 GetURI](site/src/impl_param/mod.rs#L69-L97)와 [gloo-net 요청](site/src/request/mod.rs#L63-L87)을 연결 |
| Rust 모델 공유 | [`batch_model`의 검색 파라미터·`PageResult<T>`](batch_model/src/site/res/mod.rs#L12-L41)를 웹과 Actix API에서 함께 사용. [웹 의존성](site/Cargo.toml#L18-L37) · [API 의존성](site-api/Cargo.toml#L15-L18) |
| 상세 안의 여러 목록에서 페이징 재사용 | [종목 상세의 가격·bound·집계 목록 구성](site/src/pages/code_detail/code_detail.rs#L148-L178). URL 고정 상태에서도 각 목록을 넘기도록 [라우터 직접 의존 대신 `Callback<usize>`로 페이징 분리](site/src/components/paging/mod.rs#L9-L20) |
| 배치 운영 화면 | [실행계획·이력 컴포넌트 조합](site/src/pages/system.rs#L25-L30) → [Batch·Job·Step·소요시간 표](site/src/components/table/tb_batch_log.rs#L152-L200) |

[Trunk 입력에서 Rust와 CSS를 연결](site/index.html#L4-L17)하고, [`trunk build --release`](site/dockerfile#L32-L42)로 브라우저용 정적 산출물을 만듭니다. 현재 사본의 `site` 구현을 설명한 것이며 별도 실험 디렉터리와 구분합니다.

## 5. Docker 공통 기반에서 4개 빌드 경로로 확장

**툴체인·ARM64 linker·sccache를 공통 이미지에 모으고, API·배치·스케줄러는 각자의 선행 빌드층으로 확장**했습니다. 서비스 최종 이미지에는 빌드 결과 바이너리를 복사하고, 웹 분기는 wasm32·Trunk·Node/Tailwind를 추가해 정적 파일을 만듭니다.

```mermaid
flowchart TB
  Base["공통 stockbot-base<br/>Rust + ARM64 툴체인·linker + sccache"]
  Base --> APIPre["API 선행 빌드 이미지<br/>API + 공유 crate"]
  Base --> BatchPre["배치 선행 빌드 이미지<br/>배치 + 공유 crate"]
  Base --> TimerPre["스케줄러 선행 빌드 이미지<br/>batch_exe + 공유 crate"]
  Base --> Web["웹 빌드 단계<br/>wasm32 + Trunk + Node/Tailwind"]
  APIPre --> APIBuild["API 소스 반영·빌드"] --> APIRun["API 실행 이미지"]
  BatchPre --> BatchBuild["배치 소스 반영·빌드"] --> BatchRun["배치 실행 이미지"]
  TimerPre --> TimerBuild["스케줄러 소스 반영·빌드"] --> TimerRun["스케줄러 실행 이미지"]
  Web --> Dist["dist<br/>WASM · JS · CSS · HTML"]
```

그림의 연결을 확인할 코드: [공통 기반](aws/base-aarch64.dockerfile#L1-L18) → 선행 빌드 [API](aws/base-aarch64-site-api.dockerfile#L1-L17) / [배치](aws/base-aarch64-batch.dockerfile#L1-L20) / [스케줄러](aws/base-aarch64-batch_exe.dockerfile#L1-L18) → 최종 [API](site-api/dockerfile#L1-L55) / [배치](batch/dockerfile#L1-L49) / [스케줄러](batch_exe/dockerfile#L1-L46). [웹 Dockerfile](site/dockerfile#L1-L42)은 공통 base에서 직접 분기합니다. 공통·선행 빌드 이미지는 별도 준비하는 레시피이고 아래 4개 workflow가 이 기반 전체를 매번 자동 갱신하는 것은 아닙니다.

### 개발용 Docker Compose

[개발 Compose](docker-compose.yml#L2-L74)는 **batch·site-api·PostgreSQL 3개 서비스**를 묶습니다. 소스·공유 crate·수집 파일을 bind mount하고, `pg-data`로 DB 데이터와 `cargo_home`으로 배치의 Cargo 저장소를 유지합니다. API는 [cargo-watch](dev-dockerfile/docker-dev-site-api.dockerfile#L18-L23)로 소스 변경을 반영합니다. 웹 서비스 정의는 주석 상태입니다.

운영 DB에는 [별도 DB Compose](aws/docker-compose-db.yml#L1-L17)가 있고, API·스케줄러·배치는 아래 EC2 배포·부팅 스크립트에서 각각 `docker run`합니다. 개발 Compose의 배치 Dockerfile 참조와 별도 테스트 Compose의 환경 경로는 현재 사본에서 정비가 필요하므로, 그대로 원클릭 실행 가능한 구성으로 설명하지 않습니다.

## 6. GitHub Actions 4개와 AWS 배포 경로

각 workflow는 해당 서비스 경로의 `main` 변경과 수동 실행을 받습니다. **네이티브 실행 이미지 3개와 웹 정적 산출물 1개**를 배포 대상에 맞게 나눴습니다.

| workflow | 빌드와 산출물 | 배포·실행 연결 |
| --- | --- | --- |
| [API](.github/workflows/site-api.yml#L35-L86) | QEMU·Buildx `linux/arm64` → ECR에 `latest`·커밋 SHA 태그 push | `run.sh + appspec.yml + 환경 파일`을 S3의 tgz로 전달 → CodeDeploy → [EC2 API 컨테이너 교체](aws/codedeploy/site-api/run.sh#L2-L19) |
| [배치](.github/workflows/batch.yml#L31-L68) | QEMU·Buildx `linux/arm64` → ECR에 `latest`·커밋 SHA 태그 push | 배치 EC2 부팅 시 [systemd](aws/batch/stockbot-batch.service#L1-L9) → [이미지 pull·실행계획 env 주입·Docker 실행](aws/batch/stockbot-batch-start.sh#L17-L59) |
| [스케줄러](.github/workflows/batch_exe.yml#L35-L84) | QEMU·Buildx `linux/arm64` → ECR에 `latest`·커밋 SHA 태그 push | S3 배포 묶음 → CodeDeploy → [EC2 스케줄러 컨테이너 교체](aws/codedeploy/batch_exe/run.sh#L2-L13) |
| [웹](.github/workflows/site.yml#L38-L71) | Docker 내부 Trunk 빌드 → 로컬 이미지에서 `site/dist` 추출 | WASM·JS·CSS·HTML을 S3에 정적 업로드. 웹 이미지는 ECR에 push하지 않음 |

배치 실행은 **스케줄러 → API 시작 요청 → 기존 배치 EC2의 user-data 설정·기동 → 부팅 후 이미지 실행 → 완료 API → 인스턴스 정지**로 연결합니다. 스케줄러 heartbeat는 DB에 기록하고 [웹 첫 화면에서 조회](site/src/pages/home.rs#L38-L75)합니다. [실행·종료 API](site-api/src/handler/batch.rs#L45-L106) · [스케줄러 heartbeat](batch_exe/src/kr/timer.rs#L111-L123) · [배치 완료 요청](batch/src/main.rs#L47-L55).

컴파일 캐시와 Docker 레이어 캐시를 나눠 설정했으며, API의 레이어 `no-cache`와 다른 workflow의 S3 레이어 캐시를 구분했습니다. 커밋 태그는 발행하지만 현 배포 스크립트는 `latest`를 pull합니다. 공유 crate·기반 이미지 변경의 자동 트리거, 테스트 게이트·무중단 배포·자동 롤백은 추가 보완 범위입니다. 상세 연결은 [CI/CD 문서](docs/CI_CD.md)에서 확인할 수 있습니다.

## 시스템을 더 읽기

- [SQL·테이블 구조와 데이터 흐름](docs/SQL_AND_SCHEMA.md): 윈도 함수·다단계 집계·복합키·FK·파티션·조회 모델.
- [수집·웹 스크래핑과 배치 운영 조회](docs/COLLECTION_AND_OPERATIONS.md): 입력 형식·재수집·생산자/소비자·실행이력·계획·heartbeat.
- [GitHub Actions CI/CD와 ARM64 공통 빌드](docs/CI_CD.md): 공통 기반과 서비스별 확장, 산출물별 배포 경로.
- [원본·공개 사본 비교 기록](PUBLIC_SOURCE_PROVENANCE.json): 기준 커밋, 파일별 원본/공개 해시와 공개용 변환.

## 원본과 공개 사본의 범위

원래 Rust 구현은 2022-2025년 작업입니다. 2026년 AI 에이전트 보조 Axum·React 후속 작업은 원본의 다른 브랜치이며 이 main 사본과 구분합니다. 공개 사본의 GitHub Actions 실행은 비활성화했고 workflow·Docker·배포 스크립트는 설계 검토용으로 보존했습니다. 이 사본에서 AWS 배포를 실행한 결과는 없습니다.

뉴스 HTML 모듈은 구현이 있지만 기본 배치에 등록되지 않았고 소비자 await 누락도 남았습니다. 날짜 파티션의 연말 경계·LAG 증분 첫 행·기존 bound 꼬리 재계산은 보완 과제입니다. 이 구조는 개인 분석 도구이며 투자 성과나 대규모 서비스 운영 실적을 뜻하지 않습니다.
