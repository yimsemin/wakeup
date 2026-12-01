# AGENTS.md

## 프로젝트 목적

Wakeup은 데스크톱 브라우저에서 Screen Wake Lock으로 화면을 켜 두는 정적 웹앱이다. 제품 사양은 [기획서](docs/PLANNING.md)를 따른다.

## 변경 원칙

- 핵심 기능의 정확성과 실제 상태 표시를 장식이나 부가 기능보다 우선한다.
- 순수 HTML, CSS, JavaScript만 사용한다.
- 프레임워크, 번들러·트랜스파일러 같은 빌드 도구, 외부 라이브러리, 외부 폰트 및 CDN을 추가하지 않는다. `package.json`에 의존성을 두지 않는다. 빌드는 Node 내장 모듈만 사용하는 `scripts/build.mjs`로 배포 파일을 내용 변경 없이 복사하는 것으로 한정한다.
- 요청하지 않은 기능, 호환성 우회책, 빌드·배포 자동화를 선제적으로 추가하지 않는다. SEO 관련 태그·파일은 [`docs/PLANNING.md`](docs/PLANNING.md) 3.6절에 정의된 범위로 한정하고 그 밖으로 확장하지 않는다. CI는 정적 검사 워크플로 하나로 한정한다. 배포 파일을 추가·삭제하면 `scripts/build.mjs`의 복사 목록도 함께 고친다.

## 기능 안전성

- `navigator.wakeLock.request("screen")`의 성공 여부와 `WakeLockSentinel`의 `release` 이벤트를 기준으로 상태를 표시한다.
- 실제 Wake Lock이 없을 때 `활성` 상태를 표시하지 않는다.
- 사용자가 중지했거나 타이머가 끝난 뒤에는 가시성 변경만으로 자동 재시작하지 않는다.
- 백그라운드 타이머 제한을 고려해 실제 Wake Lock 활성 구간의 시작·종료 시각 차이를 누적하고, 잠금이 없는 동안에는 활성 시간과 남은 시간을 진행하지 않는다.
- 지원하지 않는 브라우저에서 비디오 재생 같은 우회 기법을 사용하지 않는다.
- 타이머 종료 알림음은 Web Audio로 만든 짧은 단발음으로 제한한다. 외부 오디오 파일, 배경음, 지속 재생, 자리비움 방지용 무음 재생을 두지 않고, AudioContext는 사용자 조작에서 생성한다.
- ‘작은 창으로 열기’는 `window.open`과 같은 출처 `postMessage`로 구현 범위를 제한한다. 수신 시 `event.origin`을 확인한다.

## 데이터 및 오프라인

- 쿠키, `localStorage`, `sessionStorage`, IndexedDB에 사용자 설정이나 행동을 기록하지 않는다. 알림음 크기·테마 선택 같은 조절값도 세션 한정 메모리 값으로만 두고 저장하지 않는다.
- Service Worker Cache Storage에는 앱 자체의 정적 파일만 저장한다.
- 앱 셸 파일의 내용이나 목록을 변경하면 `sw.js`의 캐시 버전을 갱신한다. 작업 중 파일을 고칠 때마다 올리지 않고, 앱 셸 파일이 포함된 커밋을 만들 때 그 커밋에서 한 번만 올린다(한 커밋에서 +1).
- 분석, 광고, 원격 로깅 및 사용자 추적 코드를 추가하지 않는다.
- 앱 실행에 필요한 모든 파일은 같은 출처에서 제공한다.
- 다른 사이트로 나가는 링크(프로젝트 저장소, 문의 창구 등)는 허용한다. 링크는 자원을 로드하지 않으므로 외부 의존성이 아니다. 새 탭으로 열고 `rel="noopener"`를 붙인다. 외부 폼이나 위젯을 페이지에 삽입(iframe·스크립트)하는 것은 이 예외에 포함되지 않는다.

## UI 및 번역

- 글자 크기, 타이포그래피와 여백, 한국어 어절 줄바꿈 및 접근성은 [`docs/PLANNING.md`](docs/PLANNING.md) 8절을 따른다.
- 첫 방문자가 절전 방지와 타이머의 현재 상태와 종료를 알아볼 수 있도록 텍스트로 표시한다. 화면 전체에서 용어와 단위를 통일하고, 키보드 포커스와 보조기기 알림을 보존한다.
- 색상은 `styles.css`의 색 변수로 정의한다. 값을 바꾸거나 추가하면 라이트(`:root`), 시스템 다크 모드, 명시적으로 선택한 다크 모드의 세 블록을 함께 맞춘다.
- 한국어와 영어 사용자 문구는 `app.js`의 `COPY`에서 같은 의미의 키와 치환 변수로 관리한다. 문구를 바꿀 때 해당하는 초기 한국어 HTML과 FAQ 구조화 데이터도 맞춘다. `data-i18n`은 본문, `data-i18n-content`는 메타 정보, `data-i18n-aria`는 접근성 라벨에 쓴다.
- 화면 문구의 표준 용어는 [용어집](docs/GLOSSARY.md)을 따르고, 조작 안내에는 화면에 표시되는 버튼·메뉴 이름을 인용한다. 상태 표시와 재시도는 상태 값으로, 오류는 안정적인 오류 종류로 분기한다.
- 영어 문구에서 "wake lock" 같은 개발 용어는 표준 기능 이름을 말할 때만 쓰고, 상태·시간 표시는 "keep the screen awake" 계열로 통일한다.
- 언어 URL 매개변수는 `lang=ko`와 `lang=en`만 허용한다.
- 서비스명은 `Wakeup`으로 유지하고 한 줄 설명은 [`docs/PLANNING.md`](docs/PLANNING.md)를 기준으로 한다.
- SEO 범위와 FAQ·구조화 데이터 문구 규칙은 [`docs/PLANNING.md`](docs/PLANNING.md) 3.6절이 기준이다.

## 저장소 및 배포

- `develop`은 Cloudflare Pages 미리보기 브랜치다. 작업 브랜치는 `develop`에서 따고, 작업 PR은 PR 제목과 본문을 사용해 `develop`에 squash 병합한다. 정식 배포 브랜치 `main`은 `develop` → `main` 릴리스 PR을 merge commit으로 병합해 갱신한다. 두 브랜치 모두 브랜치 보호가 `static-checks` 통과를 요구한다.
- 릴리스 병합으로 생긴 이력 차이는 유지한다. `develop`을 거치지 않은 변경이 `main`에 생겼을 때만 `main` → `develop` PR을 만든다.
<!-- ysm:commit-lang=ko -->
- 프로젝트의 기본 적용 작업에는 로컬 stage와 커밋을 포함한다.
- push 전에 원격에 없는 커밋을 검토하고 같은 목적의 커밋을 정리한다. 정리 전 백업 브랜치를 만들고 정리한 목록을 사용자에게 보여 승인받는다.
- `main`에 병합되면 Cloudflare Pages가 자동 배포한다(`develop`·작업 브랜치 미리보기 배포는 Cloudflare 대시보드 설정을 따른다). 버전 태그, GitHub 릴리스, CHANGELOG 파일, 코드 내 버전 문자열은 두지 않는다. `sw.js`의 `CACHE_NAME`은 캐시 무효화 카운터일 뿐 버전이 아니다.

### Cloudflare Pages 설정

GitHub 저장소를 연결하고 빌드 명령은 `npm run build`, 출력 폴더는 `dist`로 설정한다. Web Analytics는 비활성화한다. HSTS와 Service Worker의 재검증 정책은 `_headers`에 설정하고, 응답 헤더는 Cloudflare Pages에서 확인한다.

## 로컬 실행 및 검사

로컬 서버는 개발·검증용이다. [README의 실행 방법](README.md#로컬-실행)으로 저장소 루트를 루프백 주소에서 서빙한다. 일반 사용자는 README의 배포 주소에서 Wakeup을 연다. Node 버전은 `.node-version`을 따른다.

[정적 검사 워크플로](.github/workflows/checks.yml)는 PR과 `main` 푸시에서 실행된다. 로컬에서는 다음 명령을 실행한다.

```sh
node --check app.js
node --check sw.js
node -e "JSON.parse(require('fs').readFileSync('manifest.webmanifest', 'utf8'))"
node scripts/check-copy.mjs
npm run build
git diff --check
```

워크플로에서는 빌드에 앱 셸 파일이 모두 들어 있는지와 기준 커밋 대비 앱 셸 변경에 캐시 이름 갱신이 있는지도 검사한다. `main` 푸시 범위의 커밋 제목은 봇이 만든 커밋을 제외하고 `.githooks/commit-msg`로 검사한다.

HTML을 변경하면 기본 문법도 확인한다. 시작, 중지, 타이머 종료, 자동 해제, 재요청, 언어 전환 및 오프라인 흐름을 검증한다.

<!-- ysm-baseline:start rev=2152269086 -->
## 공통 작업 규칙

이 구역은 공통 규칙을 적용할 때 자동 갱신된다. 이 구역과 관리 파일(`.githooks/`의 `commit-msg`·`pre-commit`·`pre-push`, PR 템플릿)의 변경·점검은 [출처 저장소](https://github.com/yimsemin/ysm-skills)에 요청한다. 프로젝트 고유 규칙은 마커 밖에 쓴다. `develop`·UI·사용자 문구·로컬 서버가 있으면 출처의 [조건부 규칙](https://github.com/yimsemin/ysm-skills/blob/main/baseline/conditional-rules.md) 중 필요한 내용을 마커 밖에 둔다. 충돌하면 공통 규칙을 우선하되, 프로젝트 규칙에 분명한 이점이 있으면 유지하고 애매하면 사용자에게 묻는다. Git 예외는 이 구역에 정한 선언에 한정한다. 소통·판단·검증은 전역 지침을 따른다. 스킬은 설치되어 있으면 쓰고, 없으면 이 규칙을 따른다. 스킬 절차를 프로젝트 문서에 복사하지 않는다.

### Git

#### 승인과 보호

- stage·commit·push·PR·merge는 사용자가 요청할 때만 한다. 승인은 그 요청에만 유효하며, 프로젝트 구역에 선언한 상시 승인은 예외다. 사용자 소유가 아닌 브랜치에 푸시하려면 사용자 요청이 필요하다.
- force push, 푸시한 이력 수정, 브랜치·태그 강제 삭제, 공유 브랜치의 `reset --hard`는 사용자가 이 대화에서 직접 요청해야 한다. 보호 브랜치·태그에는 `YSM_ALLOW_FORCE=1`이 필요하다. 이미 푸시한 작업 브랜치의 재작성은 `--force-with-lease`로만 한다. 푸시 전 로컬 amend·fixup은 가능하다. `--no-verify`로 훅을 우회하지 않는다.
- `main`과 `develop`(있는 경우)은 PR로만 갱신한다. 첫 커밋과 아래 직행 선언이 `main`의 예외다. 커밋·푸시 전에 `core.hooksPath`를 확인하고 필요하면 `git config core.hooksPath .githooks`를 실행한다. 전용 푸시 검사는 `.githooks/pre-push.local`에 둔다.
- Git 예외는 프로젝트 구역에 한 줄씩 선언한다. `<!-- ysm:direct-main -->`과 이유는 쓰기 권한자가 한 명인 저장소에만 둔다. 이 선언은 `main` 직접 커밋·푸시만 허용한다. 커밋·PR 제목 언어는 `<!-- ysm:commit-lang=ko -->` 또는 `<!-- ysm:commit-lang=en -->`로 선언한다(봇 제외).

#### 작업 브랜치와 병합

- 작업 브랜치(`feat/`·`fix/`·`docs/`·`chore/`·`ci/` + kebab-case)는 대상 저장소의 최신 대상 브랜치에서 만든다. 병렬 작업은 브랜치마다 `git worktree`로 분리한다. PR을 열거나 갱신하기 전에 대상 브랜치의 최신 상태를 반영해 검증한다.
- `develop`은 Cloudflare Pages로 배포하거나 사용자가 요청할 때 두고 이유를 프로젝트 구역에 쓴다. 있으면 작업 브랜치를 만들거나 병합하기 전에 프로젝트 구역(없으면 조건부 규칙)의 `develop` 규칙을 확인한다.
- `develop`이 없으면 `main`에 squash 병합한다. squash 메시지는 PR 제목과 본문을 쓴다. rebase 병합은 금지한다. 끝난 작업 브랜치는 로컬·원격에서 지우고 장기 브랜치는 유지한다. 푸시·병합까지 맡으면 로컬·원격이 일치하고 미커밋 변경이 없는 상태로 마친다.

#### 커밋·PR·릴리스

- 커밋은 의미 단위로 만들고, 같은 목적의 후속 수정은 푸시 전에 amend·fixup으로 합친다.
- 제목은 `<type>(<선택 scope>): <요약>`, 72자 이내로 쓰고 마침표로 끝내지 않는다. 허용 type은 `.githooks/commit-msg`를 따른다. 호환을 깨는 변경은 콜론 앞에 `!`를 붙인다. 필요한 이유는 커밋 본문에 쓴다. GitHub 병합에는 로컬 훅이 실행되지 않으므로 PR 제목에도 같은 기준을 확인한다.
- PR 본문은 `.github/pull_request_template.md`를 따르고 생성 후 확인한다. 커밋 메시지와 PR 본문에서 AI 생성 표식과 co-author 트레일러를 뺀다.
- 버전은 설치·다운로드·재현·배포에 구분이 필요할 때만 쓰고, 아니면 태그·CHANGELOG·GitHub Release를 두지 않는다. 쓰는 프로젝트는 변경 이력의 원본(`CHANGELOG.md` 또는 Release 본문)을 프로젝트 구역에 정한다. `CHANGELOG.md`면 사용자가 알아야 할 변경을 그 PR(직행이면 커밋)에서 `[Unreleased]`에 적는다.
- 버전 변경과 릴리스는 사용자가 요청할 때만 하고 버전·변경 이력·annotated 태그(기존 형식, 없으면 `vX.Y.Z`)·GitHub Release를 함께 반영한다(`release-project`).

### 안전

- 공개 가능한 저장소를 유지한다. `.env`, 키·토큰, 개인정보, 개인 절대경로, 개인 취향·운영 데이터, 실제 업무 문서를 저장소에 넣거나 읽어 출력하지 않는다. 환경변수 예시는 값이 없는 `.env.example`만 둔다.
- GitHub Actions는 최상위에 `permissions: contents: read`를 두고 필요한 job에만 쓰기 권한을 준다. `pull_request_target` 사용과 포크 PR에 시크릿 노출을 금지한다.

### 문서

- 루트에는 `README.md`·`AGENTS.md`·`LICENSE`처럼 관례상 필요한 파일만 두고 나머지 문서(사용자가 넣은 입력 문서 포함)는 `docs/`에 둔다.
- 규칙과 사실은 한 곳에 쓰고, 다른 곳에서는 필요할 때만 링크한다. 문서 역할을 나누고 기존 문서에 합치는 것을 우선한다. README는 개요·사용법을, 로드맵은 남은 일만 담되, 전체 기능표(완료·개발 예정·계획 없음)는 둘 수 있고 그 아래 세부 설명은 개발 예정만 쓴다. 날짜를 붙인 현재 수준 표는 두지 않는다.
- `CONTRIBUTING.md`는 외부 기여자용 최소 안내만 둔다.
- 다음에도 쓸 교훈만 문서나 스킬에 남긴다.

### 코드와 테스트

- 중요한 동작과 회귀를 테스트한다. 극단 상황·중복·구현 세부 테스트는 제외하며 빠른 실행만으로 테스트를 남길 이유가 되지 않는다. 통과를 위해 기대값을 현재 결과에 맞추지 않는다.
- 변경으로 쓰지 않게 된 코드·스타일·의존성·테스트는 함께 지운다.

### 의존성과 환경

- 의존성·가상환경·캐시·데이터·설정·로그·결과물을 프로젝트 안에 두어 폴더만으로 복원할 수 있게 한다. 전역·스크래치패드·에이전트 메모리 등 폴더 밖 저장은 사용자가 명시적으로 고른 경우만 허용한다. 작업 중 만들고 지우는 임시 파일은 예외다. 개인·운영 데이터는 폴더 안에 두되 Git에서 제외한다.
- Node 도구는 `package.json`의 `devDependencies`와 `npx`, Python은 `uv`와 프로젝트 `.venv`를 쓴다. 런타임 버전은 `.node-version`과 `.python-version`에만 고정한다. Node는 새로 정할 때 최신 LTS 메이저, Python은 의존성이 모두 지원하는 최신 안정 마이너까지 적는다. 최신 패치는 설치 도구가 받는다. `mise.toml`은 두지 않는다.
- 매니페스트나 워크플로가 있는 활성 저장소에는 출처의 `baseline/dependabot.yml`을 복사해 `.github/dependabot.yml`을 둔다(보관했거나 1년 넘게 커밋이 없으면 제외). Dependabot PR은 요청 시에만 병합하고 해당 브랜치를 지운다. 자동 병합은 금지한다.
- macOS와 Windows에서 동작하는 경로와 LF를 쓴다(`.cmd`는 CRLF).

### 점검

- 방향 전환·큰 변경·커밋 묶음·릴리스 뒤에는 요청이 없어도 바뀐 범위의 문서(낡은 정보·중복·모순·사족, `audit-docs`), 코드·테스트(구조·중복·미사용, 단언 없거나 항상 통과하는 테스트, `tidy-code`), 사용자 문구(`audit-messages`)를 점검한다. 이번 변경이 만든 문제는 고쳐 보고하고, 그 밖의 문제는 제안만 한다. 언어 추가 전에도 문구를 점검한다.
<!-- ysm-baseline:end -->
