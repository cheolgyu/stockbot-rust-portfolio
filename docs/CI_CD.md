# GitHub Actions CI/CD | 공통 ARM64 기반과 산출물별 배포

이 프로젝트에서는 CI/CD를 **자동 빌드·패키징·배포**에 사용했습니다. [전체 구성도와 공통 이미지의 4개 분기](../README.md)는 루트 README에서 볼 수 있습니다. 공개 검토 사본의 workflow는 비활성 상태이며, 아래 내용은 보존한 코드·설정의 연결을 설명합니다.

## 1. 공통 빌드 → 서비스별 확장 → 실행 이미지

[공통 ARM64 Rust 툴체인·linker·sccache](../aws/base-aarch64.dockerfile#L1-L18)에서 다음과 같이 분기했습니다.

| 분기 | 선행 빌드·서비스 빌드 | 최종 산출물 |
| --- | --- | --- |
| API | [API와 공유 crate 선행 빌드](../aws/base-aarch64-site-api.dockerfile#L1-L17) → [변경 소스 빌드](../site-api/dockerfile#L1-L55) | 별도 실행 단계에 API 바이너리 복사 |
| 배치 | [배치와 공유 crate 선행 빌드](../aws/base-aarch64-batch.dockerfile#L1-L20) → [변경 소스 빌드](../batch/dockerfile#L1-L49) | 배치 실행 이미지 |
| 스케줄러 | [batch_exe 선행 빌드](../aws/base-aarch64-batch_exe.dockerfile#L1-L18) → [변경 소스 빌드](../batch_exe/dockerfile#L1-L46) | 스케줄러 실행 이미지 |
| 웹 | [공통 base에 wasm32·Trunk·Node/Tailwind 추가](../site/dockerfile#L1-L42) → `trunk build --release` | `site/dist`의 WASM·JS·CSS·HTML |

공통·서비스별 선행 빌드 이미지는 Dockerfile 주석의 별도 build/push 절차로 준비합니다. 네 workflow가 이 기반 전체를 자동 재빌드하는 구조는 아닙니다. 별도 WASM base 레시피도 있지만 현재 `site/dockerfile`은 공통 base에서 직접 도구를 설치합니다.

Rust 컴파일에는 **sccache + S3 설정**, Docker 레이어에는 **Buildx S3 cache-from/cache-to 설정**을 나눠 사용합니다. API는 레이어 `no-cache: true`이고 다른 세 workflow에는 S3 레이어 캐시가 설정되어 있습니다. 캐시의 성능 개선 수치는 이 공개 사본에서 측정하지 않았습니다.

## 2. 네 workflow의 차이

| workflow | 빌드·산출물 | 배포 경로 |
| --- | --- | --- |
| [site-api.yml](../.github/workflows/site-api.yml#L42-L86) | QEMU/Buildx `linux/arm64` → ECR `latest`·SHA 이미지 | `run.sh + appspec.yml + .env.prod`의 tgz → S3 → CodeDeploy |
| [batch_exe.yml](../.github/workflows/batch_exe.yml#L41-L84) | QEMU/Buildx `linux/arm64` → ECR `latest`·SHA 이미지 | tgz → S3 → CodeDeploy |
| [batch.yml](../.github/workflows/batch.yml#L39-L68) | QEMU/Buildx `linux/arm64` → ECR `latest`·SHA 이미지 | 이미지 발행까지. 배치 호스트가 부팅 시 pull |
| [site.yml](../.github/workflows/site.yml#L42-L71) | Docker 로컬 이미지 `--load` → `site/dist` 추출 | 정적 파일을 S3에 업로드. 웹 이미지의 ECR push 단계는 없음 |

각 workflow는 해당 서비스 디렉터리의 `main` 변경과 수동 실행을 받습니다. 현재 경로 필터는 공유 crate·공통 base 변경 시 관련 서비스 전체를 자동 빌드하도록 묶여 있지는 않습니다. 원본의 개발 이력과 Actions 실행 기록은 원본 저장소 초대 후 별도로 검토할 수 있습니다.

### CodeDeploy가 하는 일

ECR에 올린 실행 이미지와 S3로 전달하는 배포 묶음을 나눴습니다. CodeDeploy는 [API appspec](../aws/codedeploy/site-api/appspec.yml#L4-L16)과 [스케줄러 appspec](../aws/codedeploy/batch_exe/appspec.yml#L4-L16)에 따라 파일을 배치하고 `AfterInstall`에서 `run.sh`를 실행합니다.

- [API 컨테이너 교체](../aws/codedeploy/site-api/run.sh#L2-L19): ECR 로그인 → pull → 기존 컨테이너 stop/rm → Docker network 연결 → 포트 80 실행.
- [스케줄러 컨테이너 교체](../aws/codedeploy/batch_exe/run.sh#L2-L13): 이미지 교체 후 기존 `ec1` network와 포트 81로 실행.

SHA 태그도 발행하지만 두 배포 스크립트의 pull 대상은 `latest`입니다. 따라서 현재 정의를 커밋 고정 배포·무중단 전환·자동 롤백으로 설명하지 않습니다.

## 3. 배치용 EC2 기동·정지

당시 DB / API+스케줄러 / 배치 전용으로 EC2 3역할을 구성했습니다. 배치 실행은 매번 새 인스턴스를 생성하는 방식이 아니라 **기존 배치 인스턴스에 작업 조건을 전달하고 기동·정지하는 경로**입니다.

1. [스케줄러가 시각·요일·당일 중복 조건을 확인](../batch_exe/src/kr/timer.rs#L64-L95)하고 [POST /batch 요청](../batch_client/src/lib.rs#L24-L43)을 보냅니다.
2. [API가 실행계획 ID를 생성하고 시작 스크립트 실행](../site-api/src/handler/batch.rs#L50-L77) → [조건·계획 ID를 user-data에 넣고 기존 EC2 기동](../site-api/script/ec2-start.sh#L39-L72).
3. 호스트의 [systemd 서비스](../aws/batch/stockbot-batch.service#L1-L9) → [user-data를 실행계획 env로 변환, ECR pull, `docker run --env-file`](../aws/batch/stockbot-batch-start.sh#L17-L59).
4. [배치 정상 완료 후](../batch/src/main.rs#L47-L55) [DELETE /batch/{plan ID}](../batch_client/src/lib.rs#L46-L68) 요청 → [API가 EC2 정지 및 계획 상태 갱신](../site-api/src/handler/batch.rs#L89-L107).

스케줄러 heartbeat는 [PostgreSQL `system.info.dt`에 직접 UPDATE](../batch_exe/src/kr/timer.rs#L111-L123)합니다. API는 [이 시각을 읽어 웹에 제공](../site-api/src/handler/system.rs#L19-L35)합니다. heartbeat는 전체 배치 성공을 뜻하지 않으며, 오류 경로의 종료·인스턴스 정지는 별도 보완이 필요합니다.

## 4. Docker Compose로 연결한 개발 환경

[개발 Compose](../docker-compose.yml#L2-L74)는 batch·site-api·PostgreSQL을 연결하고, 코드·공유 모델 bind mount, DB 데이터와 배치 Cargo named volume, API의 [cargo-watch](../dev-dockerfile/docker-dev-site-api.dockerfile#L18-L23)를 사용합니다. API와 DB 포트는 각각 8081·5432이며 env 파일로 환경을 나눕니다. 웹 서비스는 주석 상태입니다.

운영 DB에는 [별도 Compose](../aws/docker-compose-db.yml#L1-L17)가 있고, API·스케줄러·배치는 개별 배포/부팅 스크립트가 실행합니다. 개발 Compose의 배치 Dockerfile 참조, 레거시 테스트 Compose의 환경 경로·DB 버전 차이는 정비가 필요합니다. `depends_on`만으로 DB의 준비 완료를 보장하는 설정은 아닙니다.

공개 사본의 계정·버킷·인스턴스·호스트 값은 예시입니다. 이 문서는 코드와 설정의 구조를 설명하며, 현재 AWS 자원 가동·컨테이너 실행·공개 사본 배포 완료를 검증한 결과가 아닙니다.
