# 서비스 종료 기록

요청일 및 작업일: 2026-11-01 (Asia/Seoul)  
판정: **온라인 서비스 종료 확인. 후속 요청으로 `.git`까지 포함한 프로젝트 전체를 바탕화면의 `삭제 폴더`에 모았다. 사용자가 해당 폴더를 직접 삭제할 예정이다. Google Cloud의 최종 소거는 제공자 처리 대상이며 이 작업에서 확인하지 않았다.**

## 후속 요청: 직접 삭제할 폴더로 이동

2026-11-01 사용자는 삭제 대상 파일을 `삭제 폴더`라는 새 폴더에 모으고 본인이 직접 삭제하겠다고 요청했다. 이에 바탕화면의 `삭제 폴더/유튜브 짭`으로 남아 있던 `.git`과 휴지통에 있던 프로젝트 항목 27개를 모두 옮겼다. 이전에 삭제가 거부된 `.git`은 이동 작업에는 성공했다.

종료 작업용 임시 `ops` 폴더와 Startup launcher 진입 로그도 같은 `삭제 폴더`에 모았다. 보고서의 로컬 사본과 GitHub 저장소는 삭제 대상 밖에 보관했다. 원래 프로젝트 폴더는 비어 있으며, 해당 프로젝트에서 휴지통으로 보냈던 항목도 휴지통에 남아 있지 않다.

이동 후 프로젝트 폴더에는 32,964개 파일, 합계 43,500,362,905바이트가 있었다. 최초 측정 후 Git 내부 기록 1개(41바이트)가 추가된 상태다. 보고서에 보관한 원본 소스·설정 74개 파일의 SHA-256을 새 위치에서 다시 계산했고 모두 일치했다. 자세한 확인 결과는 [relocation-verification.json](relocation-verification.json)에 있다.

이로써 파일을 한 폴더에 모으라는 후속 요청은 완료했다. 파일의 영구 삭제 자체는 수행하지 않았고 사용자에게 맡겼다. 아래의 삭제 권한 오류와 휴지통 이동 설명은 **최초 종료 작업 당시의 기록**이다.

## 보고서 보관

- [별도 GitHub 저장소](https://github.com/chabin0000/zaplay-video-closure-report-20261101)에 비공개로 업로드했다.
- 원본 프로젝트에 삭제를 시작하기 전에 첫 보고서 커밋 `8539e9a4286fdaae30a5e486b0a326677ce8c1e5`를 push하고 원격 브랜치에서 확인했다.
- 작동 원리 보고서 20개 절, 원본 파일 74개 해시, 과거 재생 측정 3건, 종료 검증 자료를 보관한다.
- 보고서의 로컬 사본은 삭제 대상 밖의 `Documents/Project-Closure-Reports/zaplay-video-20261101/report`에 있다.

## 완료한 운영 종료

| 대상 | 수행 결과 | 사후 확인 |
|---|---|---|
| GAS 웹 앱 | 버전 14 배포 삭제, Google Drive 연결 도구로 원본 스크립트 영구 삭제 | Drive 파일 API 404, 기존 웹 앱 URL 404 |
| 검색 Worker | `chabin-video-search-api` 삭제 | Worker 목록에서 없음, 공개 API 404 |
| 미디어 Worker | `chabin-video-media-control` 삭제 | Worker 목록에서 없음, healthz 404 |
| Durable Objects | 위 Worker의 `SearchRelay`, `MediaRelay` namespace 제거 | 대상 namespace 0개 |
| 검색 KV | `SEARCH_CACHE` namespace 삭제 | namespace 목록에서 없음 |
| Firebase 화면 | `zaplayvideo`와 기본 사이트 트래픽 중지 | 두 URL 모두 404 |
| Firebase 부가 사이트 | `zaplayvideo` 사이트 자체 삭제 | 삭제 API 성공 |
| 기본 화면 Hosting 배포 | 조회된 버전 13개 삭제 | 삭제 실패 0개 |
| Firebase 영상 Hosting | 트래픽 중지, 아직 삭제되지 않은 버전 2개 삭제 | 영상 사이트 URL 404, 삭제 실패 0개 |
| Google API keys | 두 전용 프로젝트의 키 3개 삭제 요청 접수 | 각 요청 HTTP 200과 작업 ID 기록 |
| 전용 Google Cloud 프로젝트 2개 | 삭제 요청 접수 | 둘 다 `DELETE_REQUESTED` |
| 홈 PC 미디어 서버·감독 프로세스 | 프로젝트의 관리 스크립트로 중지 | `running=false`, `supervising=false`, `paused=true` |
| 자동 시작 | 해당 예약 작업·HKCU Run·Startup launcher 제거 | Startup launcher 없음, 진입 로그도 휴지통 이동 |
| 공용 ZAPLY 서버 관리자 | 활성 설정과 기본 빌드에서 영상 서버 경로 제거, 해당 설정이 없으면 영상 항목을 생략하도록 수정 | 재빌드 성공, 실행 프로세스 확인, 기존 34개 관리 테스트 통과 |

영상 Hosting 버전 조회에는 이미 `DELETED`인 항목을 포함해 311개 메타데이터가 보였다. 이 중 남아 있던 2개를 삭제했다. 311개 영상을 새로 삭제했다는 뜻은 아니다.

GAS의 HEAD 배포는 별도 삭제 요청에 `Read-only deployments may not be deleted`로 응답했다. 이후 스크립트 원본 자체를 영구 삭제했고 파일 API와 실제 웹 앱 URL이 404가 되어 운영 종료를 확인했다. 이를 아직 살아 있는 웹 앱으로 계산하지 않았다.

## 실제 주소 검증

2026-11-01 00:51 한국 시간 무렵, 다음 6곳에 새 HTTP 요청을 보내 모두 **404**를 확인했다.

- `https://zaplayvideo.web.app/`
- `https://chabin-video-search-ddf493.web.app/`
- `https://zaplay-media-20260901.web.app/`
- 검색 Worker의 `/api/search`
- 미디어 Worker의 `/healthz`
- 기존 GAS 웹 앱의 `/exec`

정확한 URL, 조회 시각, 응답과 삭제 작업 결과는 [closure-verification.json](closure-verification.json)에 있다.

## 최초 종료 작업 당시의 로컬 파일 처리와 남은 항목

원래 프로젝트에는 파일 32,963개가 있었고, 파일 크기 합계는 약 43.5GB였다. 이 합계는 논리적 파일 크기이며 디스크에서 실제로 새로 확보된 용량을 측정한 값이 아니다.

자동 승인 검토가 원래 프로젝트 폴더의 **영구 삭제** 명령을 `blocked by policy`로 거부했다. 세부 거부 사유는 제공되지 않았다. 따라서 영구 삭제를 강행하지 않고 Windows 휴지통 삭제를 사용했다. 상위 폴더 전체 이동은 다른 프로세스 사용 오류로 실패해, 경로를 검증한 뒤 바로 아래 항목별로 휴지통에 보냈다.

28개 최상위 항목 중 27개가 휴지통으로 이동했다. 여기에는 `src`, `gas`, 두 Worker 코드, `media-server`, 다운로드·게시된 영상 캐시, `.runtime` 로그·프로젝트 secret 파일, `node_modules`, 빌드 결과와 설정이 포함된다. 원래 경로에서는 이 서비스의 프로그램을 실행할 수 있는 소스와 도구가 제거되었다. 휴지통에는 복원 가능한 데이터가 남으며, **영구 소거했다고 표현하지 않는다.**

`.git` 디렉터리는 Windows 파일 작업에서 `Attempted to perform an unauthorized operation`으로 거부되어 남았다. ACL 조회에서 현재 실행 그룹은 읽기·실행 권한만 갖고 있었다. 권한을 우회하거나 변경하지 않았다. 사용자 작업 브랜치는 최초 커밋 전이고 원격 저장소가 없었으나, **Codex 내부 `refs/codex/turn-diffs/captures/.../base`와 Git 객체·임시 파일이 실제로 존재했다.** 남은 파일은 1,512개, 합계 22,060,652,072바이트(약 22.1GB)였다. `git count-objects`는 loose object 1,474개와 임시 garbage 19개를 보고했다. 이 안에 원본의 사본이 포함될 수 있으므로 단순한 빈 Git 메타데이터라고 표현하지 않는다.

이 시점에는 해당 디렉터리와 상위 폴더의 삭제가 완료되지 않았다. 이후 위의 후속 요청에 따라 `.git`과 휴지통 항목을 새 삭제 대상 폴더로 모았다. 최초 항목별 처리 결과는 [local-recycle-results.json](local-recycle-results.json)에 있다.

Startup 폴더의 이 서비스 전용 launcher 진입 로그도 휴지통으로 이동했다. 사용자 전체 휴지통을 비우거나 다른 프로젝트의 파일을 삭제하지 않았다.

## 제공자 처리 대기와 확인 한계

Google Cloud 프로젝트 삭제 API는 두 프로젝트를 `ACTIVE`에서 `DELETE_REQUESTED`로 변경했다. 이는 삭제 요청 접수와 운영 종료 상태이며 제공자의 최종 데이터 소거 완료 증명은 아니다. [Google의 프로젝트 삭제 API 설명](https://docs.cloud.google.com/resource-manager/reference/rest/v1/projects/delete)에 따르면 최종 삭제가 끝날 때까지 프로젝트 상태 조회가 가능하다.

R2 실험 Worker는 폐쇄 전 목록에 없었고, R2 API는 활성화 필요 오류를 반환했다. R2를 새로 활성화하지 않았으며, 버킷을 열람·삭제했다는 주장을 하지 않는다.

다른 사용자의 브라우저 보관함, 이미 다운로드한 MP4, 제공자 내부 보존 로그나 백업까지 원격 회수·소거한 것은 아니다. 운영자 측 주소가 응답하지 않는다는 사실과 모든 사본의 영구 소거는 구분한다.
