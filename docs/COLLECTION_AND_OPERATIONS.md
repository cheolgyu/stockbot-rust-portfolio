# 수집·웹 스크래핑과 배치 운영 조회

## 1. 입력 형식별 수집과 내부 모델 변환

기본 배치는 [Naver HTTP 시세 요청](../batch/src/downloader/naver/naver_download.rs#L15-L46)을 파일로 보관하고 [날짜·가격·거래량을 AddPrice로 파싱](../batch/src/downloader/naver/parer_file.rs#L16-L73)합니다. JSON 계열 응답의 인용부호·빈 값 형식을 정리하며, 종목별 최종 저장일과 upsert로 재수집을 다룹니다.

KRX는 [OTP 발급 → 파일 POST](../batch/src/downloader/krx/krx_download.rs#L53-L110)를 공통 수집기로 나누고 [Excel Sheet1을 파싱해 종목 상태와 연결](../batch/src/job/input_data/setp_code_state.rs#L42-L111)합니다. 네트워크 I/O·외부 형식·내부 저장 모델의 경계를 나눈 경험입니다.

뉴스에는 [HTML news_area·date·media·title·link 선택자 파서](../batch/src/job/input_news/naver/scraping.rs#L93-L185)와 날짜 범위·페이지 반복을 구현했습니다. 다만 기본 main 미등록과 소비자 `.await` 누락으로 현재 운영 수집 완료 기능에는 포함하지 않습니다.

## 2. 생산자·소비자와 작업 완료

### 2-1. Naver: 다운로드 파일 준비와 파싱·저장 분리

[종목별 마지막 저장 거래일](../batch/src/job/input_data/setp_price_naver.rs#L31-L62)을 기준으로 HTTP 응답을 파일로 내려받고, `Command::Set { code_id, fnm }`을 채널에 넣습니다. 여러 소비자는 파일을 읽어 `AddPrice` 목록으로 파싱하고 `(code_id, dt)` 기준 UPSERT를 수행합니다. **다운로드와 이미 내려받은 파일의 파싱·저장을 겹치는 구조**이며, HTTP 다운로드 자체는 한 생산자의 루프 안에서 순차 실행합니다.

| 구분 | 구현과 코드 |
| --- | --- |
| 생산자·메시지 | [HTTP 다운로드·파일 저장 → 종목 ID·파일 경로 전송](../batch/src/job/input_data/setp_price_naver.rs#L99-L140) |
| 채널·소비자 수 | [용량 16](../batch/src/job/input_data/setp_price_naver.rs#L87-L88), [최소 1개이며 전체 종목 수 / 100으로 산정](../batch/src/job/input_data/setp_price_naver.rs#L146-L161) |
| 소비자 | [파일 파싱 → DB 저장](../batch/src/job/input_data/setp_price_naver.rs#L166-L191). 메시지마다 한 파일의 `Vec<AddPrice>`를 전달받아 저장 |
| 저장 경계 | [한 파일의 가격 목록을 하나의 트랜잭션으로 저장](../batch/src/job/input_data/setp_price_naver.rs#L194-L220) |
| 후속 처리 | [공통 Step의 write에서 등락 가공 프로시저 호출](../batch/src/job/input_data/setp_price_naver.rs#L65-L70) |

생산자와 소비자 JoinHandle은 [종료를 기다립니다](../batch/src/job/input_data/setp_price_naver.rs#L157-L161). 다만 [채널 전송은 별도 spawn](../batch/src/job/input_data/setp_price_naver.rs#L124-L137)하므로, 버퍼 용량 16이 전송 대기 태스크 수나 전체 메모리의 상한은 아닙니다.

### 2-2. Bound: 시세 조회 → 구간 계산 → UPSERT

`read`에서 [종목별·가격 종류별 기존 bound 시작일](../batch/src/job/bound/utils.rs#L53-L74)을 준비합니다. 생산자는 종목과 시가·종가·고가·저가를 순회하며 [시작일 이후 시세를 거래일 순으로 조회](../batch/src/job/bound/utils.rs#L14-L47)합니다. 소비자에게 넘기는 것은 **시세 배열·종목 ID·가격 종류**이며, 계산부는 DB 조회 대신 이 입력을 받습니다.

| 구분 | 구현과 코드 |
| --- | --- |
| 메시지·채널 | [`(Vec<PriceWithConvertDate>, i64, PriceType)`와 용량 1 채널](../batch/src/job/bound/step_bound_upsert.rs#L25-L40) |
| 생산자 역압 | [생산자가 직접 `tx.send(...).await`](../batch/src/job/bound/step_bound_upsert.rs#L49-L79). 소비자가 밀리면 다음 조회로 넘어가기 전에 대기 |
| 여러 소비자 | [`max(1, 종목 수 × 4 / 100)`개 생성](../batch/src/job/bound/step_bound_upsert.rs#L85-L95). 복제한 수신자들이 작업을 나눠 처리 |
| 계산·저장 | [`MakeBound::run()` → 결과가 있으면 UPSERT](../batch/src/job/bound/step_bound_upsert.rs#L114-L154), [(code_id, line, p1x) 충돌 시 갱신](../batch/src/job/bound/step_bound_upsert.rs#L157-L192) |
| 완료 합류 | [소비자들을 먼저 생성한 뒤 JoinHandle 대기, 이어 생산자 대기](../batch/src/job/bound/step_bound_upsert.rs#L90-L106). 정상 경로에서 Step 완료 후 다음 Step으로 진행 |

채널 용량은 대기 중인 메시지 수를 제한합니다. 메시지가 시세 배열이므로 소비 중인 배열·생산자가 준비 중인 배열까지 포함한 고정 메모리 한도를 뜻하지는 않습니다. `MakeBound::run()`은 Tokio 소비자 태스크 안의 동기 계산이며 별도 CPU 전용 풀은 사용하지 않습니다. 소비자 수에는 CPU·DB pool 기준 상한이 없고, 처리량·메모리·실행시간 개선 수치는 별도 측정이 필요합니다.

Bound의 결과 저장은 [개별 UPSERT](../batch/src/job/bound/step_bound_upsert.rs#L161-L192)로 실행됩니다. Naver 파일 저장의 트랜잭션과 달리 종목별 bound 결과 전체를 감싸는 `begin/commit`은 주석 상태입니다. 두 경로가 공유하는 것은 [Step 규약과 공통 실행 절차](../batch/src/utils/batch/step.rs#L10-L49)이며, 메시지·트랜잭션 경계는 작업별로 구현했습니다.

## 3. 실행이력 저장 → API → Rust/WASM 운영 화면

별도 ELK/Loki 같은 중앙 로그서버를 둔 구조는 아닙니다. [system.batch와 batch_step FK](../batch/init/init-0-system.sql#L2-L25)로 실행 부모와 Job/Step 기록을 나누고 [공통 모델의 시각·소요시간 INSERT](../batch/src/utils/batch/model.rs#L7-L52)를 실행 절차에서 사용합니다. Job/Step 시작·종료는 append 형태이고 Batch 부모의 완료 시각은 갱신합니다.

[이력 JOIN·정렬·페이지 조회 DAO](../site-api/src/dao/system_dao.rs#L30-L84) → [GET /system/logs/batch](../site-api/src/handler/system.rs#L57-L85) → [배치·Job·Step·소요시간·시작/종료 표](../site/src/components/table/tb_batch_log.rs#L152-L200)로 이어집니다. [운영 페이지는 실행계획과 이력 표를 함께 표시](../site/src/pages/system.rs#L25-L30)합니다.

`tracing`·Actix Logger는 프로세스 로그를 맡습니다. 원본의 오류 반환·unwrap 경로는 종료 기록을 남기지 못할 수 있어 실패 완료·재시작 보장으로 확대하지 않습니다.

## 4. 실행계획과 스케줄러 상태

[START/EXIT 계획의 생성·갱신·조회](../site-api/src/dao/cmd_dao.rs#L15-L92)와 API를 연결했습니다. 스케줄러는 평일·시각·당일 중복 조건을 확인하고 [heartbeat 시각을 system.info에 갱신](../batch_exe/src/kr/timer.rs#L111-L123)합니다. 화면에서 마지막 갱신 시각을 조회할 수 있으며 이 값이 실제 전체 배치 성공의 증명은 아닙니다.
