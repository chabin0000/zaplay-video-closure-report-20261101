# ZAPLAY VIDEO 작동 원리 및 서비스 종료 보고서

작성일: 2026년 11월 1일 (한국 시간)  
대상: 로컬 폴더 `유튜브 짭`의 Independent Video Search Prototype / ZAPLAY VIDEO  
목적: 서비스가 어떻게 구성되고 작동했는지 설명하고, 운영 종료 결과를 남긴다.

> 이 저장소는 서비스 종료 기록을 보관한다. 온라인 서비스는 폐쇄했고 전용 Google Cloud 프로젝트의 삭제 요청을 접수했다. 후속 사용자 요청에 따라 `.git`을 포함한 로컬 프로젝트 전체와 휴지통의 관련 항목을 바탕화면의 `삭제 폴더`에 모았다. 해당 폴더의 최종 삭제는 사용자가 직접 수행한다. 실제 소스 코드, 실행 환경, 영상 파일, 인증 정보는 이 보고서 저장소에 보관하지 않는다. 최종 상태는 [종료 기록](CLOSURE.md), 검증 근거는 [증거 목록](EVIDENCE.md)에서 확인한다.

## 1. 이 사이트가 하던 일

ZAPLAY VIDEO는 YouTube 공개 영상의 제목·채널·썸네일 등을 검색하고, 선택한 영상을 운영자의 Windows PC에서 MP4로 준비해 자체 플레이어에 전달하는 웹 프로토타입이었다. 검색 결과를 원본 YouTube 페이지에서 열 수도 있었으며, PC에서 사용자가 직접 선택한 로컬 영상은 브라우저 안에서만 재생했다.

화면은 HTML·CSS와 일반 JavaScript로 만들었고 Vite로 빌드했다. 최종 메인 진입점은 Google Apps Script(GAS)의 웹 앱이었다. 검색 API와 미디어 제어 API는 서로 다른 Cloudflare Worker가 담당했고, 영상 추출·다운로드·MP4 준비는 Node.js와 yt-dlp·FFmpeg가 설치된 홈 PC에서 수행했다. 따라서 정적인 웹 화면만 남아 있어도 PC 서버가 멈추면 새 영상 준비와 재생은 작동하지 않는 구조였다.

기능에는 검색·추가 페이지, 영상 재생·다운로드, 이전/다음 영상, 한 영상 반복, 연속재생, 다음에 재생 대기열, 추천 영상, 저장한 동영상, 나중에 보기, 사용자 재생목록과 JSON 내보내기·가져오기가 있었다. 사용자 로그인과 계정 간 보관함 동기화는 구현하지 않았다.

## 2. 전체 구성

```mermaid
flowchart TD
    U[사용자 브라우저] -->|웹 앱 접속| GAS[Google Apps Script HTML Service]
    GAS -->|HTML·CSS·JS 반환| U
    U -->|검색어·페이지 토큰| SEARCH[검색 Cloudflare Worker]
    SEARCH --> KV[검색 결과 KV 캐시]
    SEARCH -->|일반 검색| YT[YouTube Data API v3]
    SEARCH -->|할당량 제한 시 대체 검색| SD[SearchRelay Durable Object]
    PC[홈 PC Node.js 서버] <-->|PC가 먼저 연결하는 인증된 WebSocket| SD
    U -->|준비·상태·재생·다운로드| MW[미디어 Cloudflare Worker]
    MW -->|현재 터널 주소 조회| MD[MediaRelay Durable Object]
    PC -->|터널 주소·진행 상태| MD
    MW -->|HTTP Range 응답 중계| T[Cloudflare Quick Tunnel]
    T --> PC
    PC --> TOOL[yt-dlp / FFmpeg / ffprobe]
    TOOL --> CACHE[PC MP4 캐시]
    PC -. 선택적 기존 게시 경로 .-> FH[Firebase 영상 Hosting]
    U -. 기존 정적 화면 .-> FS[Firebase 화면 Hosting]
```

중요한 구분은 제어 정보와 영상 본문이다. Durable Object는 연결·상태·현재 PC 터널 주소를 관리했다. 최종 `direct` 재생 경로의 큰 영상 본문은 제어용 Durable Object를 거치지 않고 Worker가 PC 터널의 HTTP 응답을 직접 전달했다. 여기서 direct는 브라우저가 PC로 직접 접속한다는 뜻이 아니라, Firebase에 재게시하는 단계를 기다리지 않는다는 뜻이다.

## 3. 구성 요소별 책임

| 위치 | 역할 | 핵심 파일 |
|---|---|---|
| `src/` | 검색, 플레이어, 추천, 보관함, 다운로드 UI | `main.js`, `api.js`, `media-api.js` |
| `gas/` | 메인 웹 앱과 빌드된 단일 HTML | `Code.js`, `appsscript.json`, `Index.html` |
| `worker/` | YouTube 검색, KV 캐시, 검색 대체 경로 | `src/index.js`, `wrangler.jsonc` |
| `media-worker/` | PC 연결·상태 제어, direct 영상 프록시 | `src/index.js`, `src/direct-stream.js` |
| `media-server/` | 검색 대체, 영상 다운로드·변환·캐시·Range 응답 | `src/server.js`, `media-service.js`, `job-store.js` |
| `media-hosting/` | 기존 Firebase 영상 게시용 정적 루트 | `firebase.json`, `public/` |
| `scripts/` | GAS 빌드, PC 서버·터널 관리, 자동 시작, 측정 | `build-gas.mjs`, `media-supervisor.mjs` |
| `transport-spike/` | 과거 R2·Range 전달 실험용 코드 | `src/index.js`, `wrangler.jsonc` |
| `functions/` | 과거 Firebase Functions 참고 코드 | `index.js` |
| `tests/` | 검색·미디어·추천·보관함·자동 시작 검증 | 13개 테스트 파일 |

`functions/` 코드가 존재한다는 사실은 운영에서 실행되었다는 뜻이 아니다. README와 실제 프론트엔드 주소는 검색 Worker를 가리켰다. 폐쇄 전 조회에서도 두 Google Cloud 프로젝트의 Cloud Functions API는 비활성 상태로 응답했다.

## 4. GAS가 화면을 전달한 방식

`gas/Code.js`의 `doGet()`은 `HtmlService.createHtmlOutputFromFile("Index")`로 화면을 반환하고 제목과 viewport를 지정했다. manifest는 V8 실행 환경, 배포 사용자 권한 실행, 익명 접근 가능한 웹 앱으로 설정되어 있었다.

`scripts/build-gas.mjs`는 Vite로 `src/main.js`를 IIFE 형식으로 묶고, CSS와 JavaScript를 원래 HTML 안에 삽입해 `gas/Index.html`을 만들었다. 홍보 이미지도 inline import로 포함했다. 그러므로 GAS가 Firebase 사이트를 iframe으로 불러오는 방식이 아니라, 앱 화면과 실행 코드를 자체 HTML로 전달했다.

GAS HTML Service의 처리와 충돌하지 않도록 빌드에서는 template literal 지원을 비활성화하고, 삽입할 스크립트와 스타일의 닫는 태그를 이스케이프했다. 빌드 결과에 `/src/`, `/assets/`, module script가 남아 있으면 실패하도록 검사했다. 배포는 `clasp push`와 기존 deployment ID 갱신으로 이루어졌다. 폐쇄 직전에는 HEAD 배포와 버전 14의 웹 앱 배포가 조회되었다.

페이지를 열면 빠른링크 홍보 대화상자가 표시되었고 닫기와 Escape로 닫을 수 있었다. 홈은 검색 화면으로 시작했다. `access-gate.js`라는 과거 파일도 남아 있었지만, 조사한 현재 `main.js`에서는 이를 import하지 않았다. 해당 파일을 현재 서비스의 로그인 기능으로 해석하면 안 된다.

## 5. 검색 한 번이 처리되는 과정

1. 사용자가 검색어를 입력하면 `search-ui.js`가 검색 상태를 표시하고 `api.js`가 Worker의 `/api/search?q=...`에 요청했다. 추가 결과는 `pageToken`으로 요청했다.
2. Worker는 검색어를 정리하고 길이와 페이지 토큰을 검사했다. 최소 길이는 2자이며 100자를 넘는 입력도 거부했다.
3. 검색어·페이지 토큰·검색 파라미터를 SHA-256으로 묶어 KV 키를 만들었다. 기본 검색 단위는 동영상 20개였다.
4. 신선한 캐시가 있으면 YouTube 요청을 생략했다. 캐시가 없으면 `youtube/v3/search`를 호출하고, `youtube/v3/videos`로 길이·조회 수·설명 등의 메타데이터를 보강했다.
5. 응답은 프론트엔드가 공통으로 쓰는 `videoId`, `title`, `channelTitle`, `thumbnail`, `youtubeUrl` 등의 구조로 정리했다. 추가 정보를 얻지 못한 경우와 값이 실제 0인 경우를 구분했다.
6. 정상 응답은 결과 배열과 다음 페이지 토큰을 돌려주고 UI가 카드로 표시했다. 정상 HTTP 코드라도 `items` 배열이 없으면 빈 결과로 숨기지 않고 오류로 처리했다.

검색 Worker의 캐시는 기본 1시간 동안 신선한 결과로 사용하고, 이후 추가 24시간을 오래된 결과의 대체 사용 구간으로 보관했다. 같은 Worker isolate에서 동시에 들어온 동일 검색은 하나의 진행 중 Promise로 합쳤다. 이는 해당 isolate 안의 중복 요청 억제이며 전 세계 모든 요청을 하나로 합치는 전역 잠금은 아니다.

응답 헤더 `X-Search-Cache`에는 `HIT`, `MISS`, `COALESCED`, `STALE`, `FALLBACK` 등의 상태를 넣었다. 검색 요청의 응답 본문 자체는 `private, no-store`로 반환했으며, 공유 캐시는 Worker가 KV에 별도로 관리했다. 일시적인 재시도 대상 상태는 한 번 더 시도하되, 오류를 무한 반복하지 않도록 제한했다.

## 6. YouTube API 제한 때의 대체 검색

검색 API의 할당량 또는 속도 제한이 감지되면 사용 가능한 오래된 KV 결과를 우선 반환했다. 첫 페이지에 쓸 오래된 결과도 없으면 홈 PC의 yt-dlp 검색으로 넘어갈 수 있었다. 모든 종류의 검색 오류가 이 대체 경로로 전환되는 것은 아니었다.

홈 PC의 `SearchRelayClient`가 검색 Worker의 `/relay/connect`로 WebSocket을 먼저 열었다. 연결 후 공유 secret으로 인증하고, Worker의 `SearchRelay` Durable Object는 인증된 PC 연결로 검색 요청과 요청 ID를 전달했다. PC에서 검색을 실행하고 결과를 같은 연결로 돌려주므로 이 대체 검색에는 PC의 공개 IP나 별도 검색용 터널 주소가 필요하지 않았다.

PC 검색 서비스는 영상 준비 대기열과 별도로 동작했고 기본 동시 작업 수는 2개였다. 결과를 40개 단위로 확보해 20개씩 전달하며, 세션은 기본 5분·최대 50개로 제한했다. 대체 경로의 `zf1` 페이지 토큰은 Worker에서 검색어 해시와 offset을 HMAC으로 서명·검증했다. Worker의 대체 검색 대기 제한은 10초였다. PC가 꺼져 있거나 연결이 끊기면 이 대체 기능도 사용할 수 없었다.

## 7. 사용자가 영상을 누른 뒤 재생되기까지

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant W as 미디어 Worker
    participant D as MediaRelay
    participant P as PC 서버
    participant F as yt-dlp·FFmpeg
    B->>W: POST /api/media/direct/prepare (videoId)
    W->>D: 현재 PC 터널 주소 조회
    D-->>W: origin·최근 갱신 시각
    W->>P: 터널로 준비 요청 (Prefer: wait=8)
    P->>P: 캐시·진행 중 작업 확인
    P->>F: 추출·다운로드·MP4 준비
    P-->>W: ready 또는 처리 중 상태
    W-->>B: mediaId·상태·진행률
    B->>W: 필요하면 status 폴링
    B->>W: stream 요청 (Range)
    W->>P: 같은 Range 전달
    P-->>W: MP4 부분 응답 (206 등)
    W-->>B: 영상 응답 스트림
```

`media-api.js`의 기본 모드는 `direct`였다. 영상 ID가 준비되면 브라우저는 `/api/media/direct/stream/{mediaId}`를 video 요소의 source로 설정했다. `mediaId`는 캐시·작업의 내부 식별자이며, YouTube의 11자리 영상 ID와 항상 같은 값은 아니다.

PC 서버는 같은 영상의 준비 작업이 이미 있으면 이를 공유했다. 사용자가 배경 준비 중인 영상을 직접 선택하면 기존 작업을 foreground로 승격했다. 이미 준비한 파일이 캐시에 있으면 다운로드 없이 반환했다. 준비 요청에 `Prefer: wait=8`을 전달해 짧은 작업은 같은 HTTP 요청에서 완료 상태를 받을 수 있었고, 그렇지 않으면 프론트엔드가 상태를 반복 확인했다. direct 모드의 기본 폴링 간격은 300ms, 준비 대기 전체 상한은 20분이었다.

진행 상태에는 `status`, `stage`, `overallProgress`, `stageProgress`, `duration` 등이 들어갔다. 단계는 대기, 원본 확인, 다운로드, 처리, 마무리, 완료 또는 오류로 바뀌었다. 이 백분율은 처리 단계별 추정 진행률이므로 남은 시간을 정확히 예측하는 수치는 아니었다.

## 8. PC에서 MP4를 만드는 방법

`MediaService`는 먼저 yt-dlp로 원본 메타데이터와 재생 가능한 포맷 주소를 추출했다. H.264 영상과 AAC 음성을 우선 선택해, 가능한 경우 재인코딩 대신 컨테이너를 MP4로 다시 묶었다. 크기 추정치가 상한을 넘으면 더 낮은 화질 후보를 확인했다.

정확한 크기를 아는 HTTPS `googlevideo.com` 원본은 영상·음성을 병렬로 받는 빠른 경로를 사용할 수 있었다. 기본 청크는 4MiB이며 파일당 연결은 최대 4개였다. 응답의 Range와 크기를 확인하고 디스크의 해당 위치에 쓰므로 PC 메모리에 영상 전체를 모을 필요가 없었다. 범위를 지원하지 않거나 검증·재포장이 실패하면 yt-dlp 다운로드로 돌아갔다.

일반 yt-dlp 경로는 최초 추출한 메타데이터를 `--load-info-json`으로 재사용했고, fragment 다운로드 동시 수는 8이었다. 재시도 가능한 네트워크 오류에는 기본 최대 두 번 다운로드를 시도했다. 다음 시도에서는 새 추출로 만료된 원본 주소를 갱신할 수 있었다. 메타데이터 임시 파일은 작업 후 제거했다.

다운로드 후 ffprobe로 코덱을 확인했다. H.264는 영상 복사, 다른 영상 코덱은 libx264 변환을 사용했다. 음성이 AAC이면 복사하고 그렇지 않으면 AAC로 변환했으며, 음성이 없는 영상도 처리했다. FFmpeg의 `+faststart`는 MP4의 재생 메타데이터를 앞쪽에 배치해 파일 시작 부분을 받은 브라우저가 재생을 시작하기 쉽게 했다. 완성 전에는 partial 파일로 두고 성공 후 최종 파일명으로 바꾸었다. 실패 시 관련 임시 파일을 정리했다.

## 9. 영상 전달과 탐색

PC의 Express 서버는 MP4 파일의 Range 요청을 처리했다. 유효한 부분 요청은 `206 Partial Content`, 잘못된 범위는 `416` 등으로 처리하며 `Content-Range`, `Content-Length`, `Accept-Ranges`를 이용했다. 사용자가 재생 위치를 옮기면 브라우저는 해당 바이트 범위를 새로 요청할 수 있었다.

미디어 Worker는 `Range`, `If-Range`를 PC 쪽으로 전달하고 필요한 영상 응답 헤더를 브라우저에 노출했다. 준비 요청 본문은 16KiB로 제한했고 영상 ID 형식을 확인했다. 프록시 대상은 정해진 형태의 HTTPS `trycloudflare.com` 주소로 제한했으며, 저장된 PC 주소가 90초 넘게 갱신되지 않았으면 PC offline으로 처리했다. 예상치 못한 원본 리다이렉트도 따라가지 않았다.

실제 전송 경로에는 PC의 업로드 회선, Quick Tunnel, Cloudflare Worker가 모두 포함된다. 따라서 MP4가 이미 있어도 이 경로 중 하나가 끊기면 재생이 중단될 수 있다. 최종 구조는 완전한 클라우드 영상 호스팅 서비스가 아니라 홈 PC 의존형 서비스였다.

## 10. Firebase의 역할과 세 가지 재생 모드

| 모드 | 영상 경로 | 특성 |
|---|---|---|
| `direct` (기본) | 브라우저 → 미디어 Worker → PC Quick Tunnel | Firebase 게시 완료를 기다리지 않음 |
| `quick-tunnel` | 브라우저 → 설정된 PC 터널 URL | 브라우저가 터널에 직접 접근해야 함 |
| `firebase` | 제어 요청 후 게시된 Firebase MP4 URL | 영상 게시·배포 완료 뒤 재생 |

기존 화면 Hosting은 독립 프로젝트 `chabin-video-search-ddf493` 안의 기본 사이트와 `zaplayvideo` 사이트였다. 별도 영상 Hosting 프로젝트는 `zaplay-media-20260901`이었다. 화면 Hosting 설정에는 검색 Worker로 보내는 `/api/search` 리다이렉트, SPA의 index.html rewrite, 캐시 방지·기본 보안 헤더가 있었다.

Firebase 영상 게시기는 준비한 파일을 `public/media/{videoId}.mp4`로 복사하고 manifest를 갱신한 뒤 Hosting 배포를 실행했다. 여러 게시 요청은 직렬화했다. 게시 경로의 파일당 상한은 500MiB이고 활성 영상 합계 상한은 2GiB였다. 합계가 상한을 넘으면 오래된 게시 영상부터 제거했다. 과거 Hosting 버전 정리 코드도 있었다.

PC 캐시 정책과 Firebase 게시 정책은 별개였다. 캐시 관리자 기본 전체 상한은 10GiB, 일반 단일 파일 상한은 2GiB였지만, 서버에서 Firebase 게시를 활성화하면 준비 파일 상한으로 500MiB를 사용했다. README의 500MiB 설명만 보고 내부 모든 모듈의 상한이 동일하다고 이해하면 안 된다. 캐시 코드에 남은 2시간 TTL 상수는 호환용이며 정상 파일을 단순히 2시간 후 지우는 기준으로 사용하지 않았다.

## 11. 추천 영상의 계산 방식

추천은 학습한 신경망 모델이나 YouTube 계정의 개인화 피드를 호출하는 방식이 아니었다. 현재 제목·채널·길이, 브라우저에 저장된 시청·저장 정보, 추가 검색 결과를 조합하는 규칙과 점수 계산이었다. 화면 오른쪽에 기본 최대 8개를 표시했다.

제목의 의미 없는 단어를 덜어낸 뒤 단어 겹침, 주제 분류, 같은 채널, 저장·시청 관심사를 점수에 반영했다. 관심사는 저장 영상과 10초 이상 본 영상에서 가져왔다. 이미 본 영상, 이미 노출한 영상, 최근 같은 채널이 반복된 후보에는 감점을 주고 숨긴 영상은 제외했다. 후보를 고를 때는 이미 선택된 후보와의 유사성도 감점해 다양성을 확보했다.

후보 수집에는 현재 문맥, 같은 분야, 관심사, 인접 분야의 발견 검색을 함께 사용했다. 같은 채널과 가수의 과다 노출을 제한했지만, 결과가 매우 부족할 때 채널 제한을 일부 완화해 목록을 채우는 경로도 있었다. 규칙은 프로그래머가 정한 가중치이므로 추천 품질이 객관적으로 검증되었다는 뜻은 아니다.

음악은 제목의 가수·곡 정보를 정규화해 같은 곡의 가사·라이브·커버 업로드를 중복 후보에서 제외했다. 최근 들은 같은 곡을 다시 고르지 않고, 추천 목록에서는 같은 가수를 최대 두 곡으로 제한했다. 보통 길이의 음악을 듣던 중 아주 짧은 클립이나 긴 모음으로 바뀌지 않도록 길이 조건도 적용했다. 오디오 지문을 쓰지 않으므로 제목에 정보가 부족한 동일 곡을 완벽하게 구분하지 못한다. README에는 AudioMuse-AI와 Soundalike의 공개 설계를 참고했다고 명시되어 있었다.

## 12. 연속재생·대기열·미리 준비

`playback-session.js`는 현재 영상, 대기열, 추천, 이전 재생 이력, 이번 세션에서 본 영상, 연속재생·반복 설정을 관리했다. 다음 영상은 대기열을 먼저 보고, 일반 재생이면 아직 방문하지 않은 추천 후보를 선택했다. 명시적 재생목록은 목록 끝에서 멈추며 추천으로 무한 확장하지 않았다.

연속재생이 켜져 있고 현재 재생이 준비되면 다음 후보 한 개만 배경 준비했다. 화면의 추천 전체를 다운로드하지 않았다. 서버 기본 동시 준비 수는 2개였고, 배경 작업이 모든 슬롯을 차지하지 않게 하여 직접 선택한 요청에 여유를 남겼다. 사용자 선택은 foreground 우선 처리했다.

브라우저에는 현재 video 요소 외에 대기용 video 요소를 두었다. 다음 영상이 준비되면 대기 요소에 버퍼링하고, 전환 시 조건이 맞으면 이미 버퍼가 있는 요소를 활성 요소로 교체했다. 전체 화면처럼 요소 교체가 곤란한 조건에서는 기존 요소를 유지했다. revision과 취소 신호는 사용자가 다른 영상을 고른 뒤 오래된 비동기 응답이 현재 화면을 덮어쓰는 일을 막는 데 사용했다. 브라우저 자동재생 정책이 재생을 막으면 사용자에게 재생 버튼을 누르도록 안내했다.

## 13. 보관함과 사용자 데이터

저장한 동영상, 나중에 보기, 사용자 재생목록은 `zaplay-video-library-v1`이라는 localStorage 키에 저장했다. 저장 대상은 영상 ID와 제목·채널·썸네일 등의 메타데이터이며 MP4 파일 자체가 아니었다. 가져오기 시 데이터 형식, ID, URL, 중복과 크기를 제한했다. 사용자 재생목록을 포함해 최대 102개 목록, 목록당 최대 500개 항목으로 정규화했다.

추천 정보는 `zaplay-video-recommendations-v1`에 보관했다. 시청 이력은 최대 80개, 숨김 ID는 100개, 노출 ID는 120개였고, 10초 미만 시청은 누적 후 기준에 도달할 때 저장했다. 연속재생 설정도 별도 localStorage 키로 유지했다. 메모리상의 대기열과 이전 재생 순서는 계정 기반 서버 데이터가 아니었다.

GAS와 Firebase는 origin이 다르고 브라우저·기기도 서로 저장 공간이 다르므로 자동 동기화되지 않았다. JSON 내보내기와 가져오기가 이동 수단이었다. 서버 종료나 운영자 PC 폴더 삭제만으로 다른 사용자의 브라우저 저장 공간을 원격 삭제할 수는 없다. 사용자가 이미 내려받은 영상도 사이트 폐쇄로 회수되지 않는다.

## 14. 로컬 파일과 다운로드

로컬 파일은 사용자가 고른 File 객체에 `URL.createObjectURL()`을 적용해 video 요소에서 열었다. 파일 본문을 서버로 올리지 않았으며, 다른 파일로 전환하거나 해제할 때 Blob URL을 revoke했다. 브라우저가 해당 코덱을 지원하지 않으면 오류 안내를 표시했다.

원격 영상 다운로드는 준비된 MP4를 가져왔다. `showSaveFilePicker`를 지원하면 파일 쓰기 스트림으로 바로 보낼 수 있었다. GAS iframe 등에서 선택기가 거부되거나 지원되지 않으면 응답을 최대 500MiB까지 받아 Blob URL과 다운로드 링크를 사용했다. 후자의 경로는 파일 크기에 비례한 브라우저 메모리를 사용하므로 저사양 기기에서 부담이 될 수 있었다. 응답이 HTML·JSON이거나 전송 크기가 맞지 않으면 성공으로 처리하지 않았다.

현재 영상의 좋아요 수는 재생 준비와 별도로 PC의 메타데이터 조회 기능으로 얻었다. 10분 캐시와 동시 조회 제한을 사용했고, 비공개이거나 얻지 못한 값은 실제 0과 구분했다.

## 15. PC가 계속 동작하도록 한 장치

`start-media-tunnel.ps1`는 프로젝트 경로를 기준으로 도구와 runtime 디렉터리를 찾고, 사용 가능한 로컬 포트를 선택했다. 폐쇄 직전 기록된 포트는 8789였다. 감독 스크립트는 Node 서버와 cloudflared Quick Tunnel을 실행하고 상태를 확인하며, 실패한 하위 프로세스를 지연 후 다시 시작하는 기능을 제공했다.

PC가 받은 임시 터널 주소는 runtime 파일과 검색 KV의 runtime 키에 게시하는 기존 경로가 있었고, 미디어 relay도 인증된 연결을 통해 최신 origin을 전달했다. 터널 주소가 바뀌어도 고정 Worker 주소를 통해 PC를 찾게 하는 목적이었다.

로그인 후 자동 시작은 `Chabin Video Media Supervisor`라는 예약 작업을 우선 사용했다. 예약 작업을 쓸 수 없으면 사용자 Startup 폴더의 launcher로 대체했고, HKCU Run 값도 이전 설치와 정리 대상으로 다루었다. `media-paused` 파일은 수동 중지 상태를 표시해 자동 재기동을 억제했다. 따라서 폴더만 지우기 전에 자동 시작과 감독 프로세스를 먼저 정리하는 것이 필요했다.

## 16. API와 저장소의 범위

| 인터페이스 | 용도 | 실행 주체 |
|---|---|---|
| `GET /api/search` | 검색과 다음 페이지 | 검색 Worker |
| `/relay/connect` | 인증된 PC의 outbound WebSocket | 각 Worker와 PC |
| `POST /api/media/direct/prepare` | 캐시 확인·준비 시작 | Worker → PC |
| `GET /api/media/direct/status/{mediaId}` | 준비 상태 | Worker → PC |
| `GET/HEAD /api/media/direct/stream/{mediaId}` | Range 재생 | Worker → PC |
| `GET/HEAD /api/media/direct/download/{mediaId}` | MP4 다운로드 | Worker → PC |
| `/api/media/prepare`, `/status/{videoId}` | 기존 Firebase 게시 제어 | MediaRelay와 PC |
| `GET /api/media/metadata/{videoId}` | 현재 영상 통계 | MediaRelay와 PC |
| `GET /healthz` | 서비스 상태 진단 | 미디어 Worker / PC |

검색 Worker에는 YouTube API 키와 검색 fallback 인증 secret이 필요했고, 미디어 Worker와 PC에는 relay 인증 secret이 필요했다. 값은 Worker secret 및 로컬 runtime 파일에 두었으며 이 보고서에는 넣지 않았다. CORS 허용 목록은 브라우저 origin을 제한하는 장치이며 사용자 계정 인증과 동일하지 않다. 서비스에는 사용자별 서버 권한 체계나 다중 사용자 격리 데이터베이스가 없었다.

검색어와 영상 ID는 서버로 전달되었다. 보관함과 추천 시청 이력은 브라우저에 저장했지만, Worker 관측과 PC 작업 로그는 별도로 존재했다. 따라서 '서버에 사용자 데이터가 전혀 없다'는 설명은 정확하지 않다. 로그에는 작업 ID·상태·일부 메타데이터 등이 남을 수 있었다.

## 17. 성능 기록과 검증 결과

폐쇄 전인 2026년 11월 1일 한국 시간에 `node --test tests/*.test.js`를 실행한 결과 **175개 통과, 실패 0개, 건너뜀 0개**였다. 실행 시간은 약 4.57초였다. 검색 페이지·추천·보관함·미디어 제어·Range·다운로드·게시 제한·Windows 자동 시작 관련 로직을 포함한다. 모의 서버·fixture를 사용하는 검증이며 현재 YouTube 원본 전체, 모든 기기, 장기 운영 안정성을 증명하지 않는다. 이번 종료 작업에서 실제 영상 다운로드나 브라우저 종합 성능 실험을 새로 수행하지 않았다.

로컬에는 2026년 9월 29일 UTC에 실행한 GAS 클릭부터 첫 디코딩 프레임까지의 과거 측정 기록도 있었다. 비교 파일의 세 cold-cache 사례는 다음과 같다. 원본 수치는 [선별한 과거 측정 자료](historical-playback-measurements.json)에 보관한다.

| 영상 길이 | 개선 전 | 개선 후 | 기록의 캐시 조건 |
|---|---:|---:|---|
| 약 596.5초 | 30.739초 | 7.530초 | PC 영상 캐시 cold |
| 약 596.6초 | 11.902초 | 8.417초 | PC 영상 캐시 cold |
| 약 634.6초 | 7.567초 | 7.133초 | PC 영상 캐시 cold |

세 사례는 약 10분 영상의 10초 이내 시작이라는 당시 목표에 도달한 기록이다. 표본 3개와 특정 시점·회선·코덱의 관측이므로 모든 영상이 10초 안에 시작한다는 보장은 아니다. 종료 시점의 신규 성능 수치로 사용해서도 안 된다.

## 18. 폐쇄 전 확인한 운영 리소스

| 서비스 | 식별 | 조사 결과 |
|---|---|---|
| GAS | `ZAPLAY VIDEO` 웹 앱 | HEAD와 버전 14 배포 조회 |
| Cloudflare Worker | `chabin-video-search-api` | 존재 확인 |
| Cloudflare Worker | `chabin-video-media-control` | 존재 확인 |
| Cloudflare KV | `SEARCH_CACHE` | 검색 Worker 설정의 namespace와 일치 |
| Firebase/GCP | `chabin-video-search-ddf493` | Independent Video Search, 화면 사이트 2개 |
| Firebase/GCP | `zaplay-media-20260901` | ZAPLAY VIDEO Media, 영상 사이트 1개 |
| Google API key | Video Search YouTube API Key | 첫 프로젝트의 YouTube 전용 제한 키 메타데이터 조회 |
| R2 실험 Worker | `chabin-video-media-spike` | 현재 Worker 목록에 없음 |
| R2 | 계정 조회 | API가 R2 활성화 필요로 응답하여 현재 버킷 목록 확인 불가 |
| Git | 원래 프로젝트 | 원격 저장소 없음, 사용자 브랜치는 최초 커밋 전; Codex 내부 snapshot ref와 객체는 존재 |

R2 실험 코드가 남아 있다는 이유만으로 실제 R2 버킷이나 운영 영상 저장소가 존재했다고 단정하지 않았다. 관련 Worker는 현재 목록에 없고 R2 API는 `Please enable R2 through the Cloudflare Dashboard`를 반환했다. 서비스 종료에 R2를 새로 활성화할 필요는 없다.

## 19. 운영상의 한계

운영 PC의 전원·로그인·네트워크, yt-dlp의 원본 사이트 대응, FFmpeg 처리 시간, 임시 터널, Cloudflare, Google API와 GAS를 함께 의존했다. 어느 한 부분이 실패해도 검색 또는 영상 준비가 제한될 수 있었다. 많은 사용자를 위한 분산 작업 시스템·CDN 원본 저장소·계정 기반 보관함으로 확장한 상태는 아니었다.

검색 API 할당량과 추천의 추가 검색은 서로 영향을 줄 수 있었다. 캐시와 fallback은 일부 실패를 줄이는 장치였지만 무제한 검색을 보장하지 않았다. 코덱 변환이 필요한 영상, 큰 영상, 네트워크 제한, 브라우저 파일 선택기·자동재생·전체 화면 정책도 사용자 경험에 영향을 주었다. 코드와 로컬 테스트만으로 관리형 Chromebook 등 특정 실제 기기에서의 전체 동작을 보증하지 않는다.

## 20. 종료 기록의 읽는 방법

이 문서는 삭제 전에 읽은 코드·설정, 인증된 서비스의 목록 조회, 폐쇄 직전 테스트 및 남아 있던 측정 파일을 바탕으로 작성했다. 현재 소스의 기능과 과거 측정 결과를 구분했다. 원본 소스 74개 파일의 경로·행 수·크기·SHA-256을 [source-inventory.json](source-inventory.json)에 남겼다. 해시는 삭제 전 파일의 식별 근거이며 소스 복원 자료가 아니다.

보고서는 운영 폴더 바깥과 별도 GitHub 저장소에 먼저 보관하고, 그 다음 사이트·Worker·자동 시작·전용 클라우드 프로젝트·로컬 파일을 정리한다. 실제 수행 여부와 검증 결과, 완료할 수 없었던 범위는 [CLOSURE.md](CLOSURE.md)에 기록한다.

## 참고

- 구현 근거: 위 구성 요소 표의 로컬 소스와 설정, 삭제 전 파일 해시 목록.
- 설계 참고로 원래 README에 기재된 자료: [AudioMuse-AI 알고리즘](https://github.com/NeptuneHub/AudioMuse-AI/blob/main/docs/ALGORITHM.md), [Soundalike](https://github.com/yassinsolim/soundalike). 이 보고서에서는 해당 외부 구현의 현재 동작을 검증하지 않았다.
- 종료 절차 확인: [Apps Script 배포 삭제 API](https://developers.google.com/apps-script/api/reference/rest/v1/projects.deployments/delete), [Cloudflare Worker 삭제 API](https://developers.cloudflare.com/api/resources/workers/subresources/scripts/methods/delete/).
