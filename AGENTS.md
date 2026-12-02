# AGENTS.md

## 프로젝트 목적

Wakeup은 데스크톱 브라우저에서 Screen Wake Lock으로 화면을 켜 두는 정적 웹앱이다. 제품 사양은 [기획서](docs/PLANNING.md)를 따른다.

## 변경 원칙

- 핵심 기능의 정확성과 실제 상태 표시를 장식이나 부가 기능보다 우선한다.
- 순수 HTML, CSS, JavaScript만 사용한다.
- 프레임워크, 번들러·트랜스파일러 같은 빌드 도구, 외부 라이브러리, 외부 폰트 및 CDN을 추가하지 않는다. `package.json`에 의존성을 두지 않는다. 빌드는 Node 내장 모듈만 사용하는 `scripts/build.mjs`로 배포 파일을 내용 변경 없이 복사하는 것으로 한정한다.
- 요청하지 않은 기능, 호환성 우회책, 빌드·배포 자동화를 선제적으로 추가하지 않는다. SEO 관련 태그·파일은 [`docs/PLANNING.md`](docs/PLANNING.md) 3.6절에 정의된 범위로 한정하고 그 밖으로 확장하지 않는다. CI는 Wakeup 정적 검사와 ysm 공통 기여 검사로 한정한다. 배포 파일을 추가·삭제하면 `scripts/build.mjs`의 복사 목록도 함께 고친다.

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
- 커밋·PR 제목은 한국어를 권장한다.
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

정적 검사에서는 빌드에 앱 셸 파일이 모두 들어 있는지와 기준 커밋 대비 앱 셸 변경에 캐시 이름 갱신이 있는지도 확인한다. `main` 푸시 범위의 커밋 제목은 봇이 만든 커밋을 제외하고 `.githooks/commit-msg`로 검사한다. [공통 기여 검사](.github/workflows/ysm-contribution.yml)는 PR 제목과 PR·커밋의 AI 표식을 확인한다. `main`과 `develop`에 `ysm-contribution-policy`를 필수 검사로 등록하는 절차는 [공통 기여 검사 표준](https://github.com/yimsemin/ysm-skills/blob/main/baseline/project-standard.md#기여-검사-적용)을 따른다.

[CODEOWNERS](.github/CODEOWNERS)는 GitHub Actions 워크플로와 `CODEOWNERS` 변경의 담당자를 지정한다. 쓰기 권한자가 한 명인 동안에는 유지관리자가 해당 파일의 변경을 병합 전에 직접 검토한다.

HTML을 변경하면 기본 문법도 확인한다. 시작, 중지, 타이머 종료, 자동 해제, 재요청, 언어 전환 및 오프라인 흐름을 검증한다.

<!-- ysm-baseline:start rev=2270854182 -->
## 공통 작업 규칙

이 구역은 [`ysm-skills` 프로젝트 적용 표준](https://github.com/yimsemin/ysm-skills/blob/main/baseline/project-standard.md)에 따라 갱신한다. 프로젝트 고유 규칙과 채택한 [조건부 기준](https://github.com/yimsemin/ysm-skills/blob/main/baseline/conditional-rules.md)은 관리 구역 밖에 둔다.

- Git 훅은 `core.hooksPath=.githooks`로 활성화한다. 커밋 메시지와 PR 제목·본문에는 기여자와 봇 모두 AI 표식·트레일러를 넣지 않는다. PR이 필요한 보호 브랜치에서는 GitHub 기여 검사를 필수로 둔다.
- 저장소 내부 작업 브랜치는 `feat/`, `fix/`, `docs/`, `chore/`, `ci/` 뒤에 kebab-case를 권장한다. 커밋·PR 제목은 `<type>(<선택 scope>): <요약>` 형식을 따른다.
- `main`과 `develop`은 PR로 갱신한다. `main`의 첫 커밋과 쓰기 권한자가 한 명인 저장소의 직행 선언은 예외다. 보호 브랜치와 태그의 강제 변경은 팀의 승인과 [표준에 명시된 보호 절차](https://github.com/yimsemin/ysm-skills/blob/main/baseline/project-standard.md#git-예외와-프로젝트별-설정)를 따른다.
- Dependabot이 지원하는 의존성 또는 외부 GitHub Actions를 실제로 사용하는 활성 저장소에는 Dependabot을 설정한다. Dependabot PR은 유지관리자가 검토 후 승인해 병합하고 작업 브랜치를 정리한다. 자동 병합은 금지한다.
- 프로젝트 전용 의존성, 가상환경, 캐시와 생성물을 프로젝트 폴더에 둔다. 폴더를 삭제하면 프로젝트 전용 설치물과 파일도 함께 삭제되는 구성을 유지한다.
- 비밀값과 개인·운영 데이터는 Git에 넣지 않는다. GitHub Actions는 기본 읽기 권한을 쓰고 필요한 작업에만 쓰기 권한을 준다. 포크 PR에 시크릿을 노출하지 않는다.
<!-- ysm-baseline:end -->
