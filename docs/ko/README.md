# 2FA 테마 템플릿

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · **[한국어](README.md)** ·
[Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · [Bahasa Indonesia](../id/README.md) · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

[2FA](https://github.com/wuzf/2fa) 2.0.0 이상에서 전체 프런트엔드 테마 v2 (`themeApiVersion: 2`, `kind: "app"`, SDK API 1) 를 만들기 위한 템플릿입니다. 바로 설치할 수 있으며 계정 그룹 보기와 목록 보기, 검색, 정렬, 서비스 필터, 현재 코드와 다음 코드 복사, 카운트다운, HOTP 카운터와 오류 처리, 계정 메뉴, **관리** 페이지, 상태 메시지, 버전 및 프로젝트 링크, 15개 언어, 밝은 모드와 어두운 모드, 키보드 조작을 지원합니다. 디자인은 쉽게 바꿀 수 있도록 단순하게 구성했습니다.

## 1. 준비 사항

- [Node.js](https://nodejs.org/) 20 이상
- [git](https://git-scm.com/)

## 2. 내 저장소 만들기

GitHub에서 **Use this template → Create a new repository** 버튼을 누르거나 다음 명령으로 복제하세요.

```sh
git clone https://github.com/wuzf/2fa-theme-template my-2fa-theme
cd my-2fa-theme
```

`LICENSE` 파일에서 `Copyright (c) 2026 2FA Theme Contributors` 의 저작권자 이름을 본인 이름으로 바꾸세요.

## 3. 의존성 설치

```sh
npm ci
```

## 4. 개발용 미리보기

```sh
npm run dev
```

<http://127.0.0.1:4201> 에 접속하세요. 포트가 사용 중이면 `PORT=4300 npm run dev` 로 시작하세요. 개발 환경은 예제 계정과 모의 시계를 사용합니다. 호출만 기록하고 실제로 복사하거나 저장하지 않습니다. 호스트 문구는 영어로만 표시됩니다. 레이아웃을 조정한 뒤 10단계에서 실제 환경을 확인하세요.

상단 링크로 어두운 모드, 중국어, 간결한 보기와 로딩 중, 빈 목록, 읽기 실패, 로그아웃, 로그인 미확인, 오프라인 동기화 대기, 계정 숨김, HOTP 확인 대기 상태를 시험하세요. 주소에 `?state=offline&scheme=dark&lang=zh-CN` 같은 매개변수를 붙여도 됩니다.

## 5. 파일 구조와 수정할 부분

| 경로                    | 용도                                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------------ |
| `theme.config.js`       | **여기서 시작하세요.** ID, 이름, 버전, 제작자, 설명, 스타일 파일과 설정을 담은 매니페스트입니다. |
| `src/theme.js`          | 페이지 구조, 계정 카드, 상태 메시지와 이벤트를 정의합니다. `Customise:` 표시를 찾으세요.         |
| `src/menu.js`           | **관리** 페이지의 그룹, 그룹별 호스트 기능과 순서를 정합니다.                                    |
| `src/i18n.js`           | 15개 언어의 테마 문구, 호스트 번역 키와 대체 영어 문구입니다.                                    |
| `src/hostAppearance.js` | 호스트 대화 상자, 메뉴, 알림의 색상과 모서리, 글꼴을 `tokens.css` 와 맞춥니다.                   |
| `src/styles/tokens.css` | 밝은 모드와 어두운 모드별 색상, 글꼴, 간격 변수입니다.                                           |
| `src/styles/theme.css`  | 레이아웃 및 구성 요소 스타일입니다.                                                              |
| `dev/`                  | 패키지에 포함되지 않는 개발 환경입니다.                                                          |
| `scripts/`              | 빌드, 개발 서버, 호스트 검증 및 테스트 스크립트입니다.                                           |
| `tests/`                | 테스트입니다.                                                                                    |

1. `theme.config.js` 에서 `id`, `name`, `author`, `description` 항목을 바꾸고 `version` 은 `0.1.0` 으로 시작하세요. `id` 는 같은 테마의 버전을 식별하므로 배포 후 변경하지 마세요.
2. `src/theme.js` 의 `#/theme/my-2fa-theme/` 를 `#/theme/<id>/` 로 바꾸고 `package.json` 의 `name` 도 수정하세요.
3. `src/styles/tokens.css` + `src/hostAppearance.js` 두 파일의 색상을 맞추세요. 테스트에서 비교합니다.
4. 클래스 접두사 `tpl-` 를 바꾸려면 JS, CSS, 테스트를 함께 수정하세요.

## 6. 검증과 정상 작동을 위한 규칙

- **코드를 직접 계산하지 마세요.** 스냅샷의 `otp.current` / `otp.next` 값만 표시하세요. 한 번의 클릭 안에서 `await` 없이 `sdk.otp.readCopyTarget()` → `sdk.otp.copy()` 순서로 호출하세요. 티켓을 그대로 반환하고 캐시하거나 복제하거나 직접 만들지 마세요.
- 추가, 편집, 삭제, 가져오기, 내보내기, 설정, 로그인과 로그아웃은 `sdk.host.open()` 으로 호스트 대화 상자를 여세요. `/api/` 를 직접 호출하지 마세요.
- **HOTP를 자동 재시도하지 마세요.** 결과가 불분명하거나 확인 대기 중이면 상태를 보여 주고 사용자가 **카운터 상태 확인** (`sdk.otp.reconcile()`) 버튼을 누르게 하세요.
- 모든 의존성을 포함하세요. CDN, 원격 글꼴, 이미지, CSS, JS를 불러올 수 없습니다. JS, CSS, JSON, PNG, JPEG, WebP, GIF, WOFF2 및 `licenses/` 아래 TXT만 허용됩니다. HTML, SVG, 소스 맵은 제외하세요.
- 배포된 패키지의 모든 파일은 공개됩니다. 키, 토큰, 개인 정보를 넣지 마세요.
- 호스트 대화 상자에 영향이 없도록 `.tpl-theme` 안에만 스타일을 적용하세요. `:hover` 는 `@media (hover: hover)` 안에만 쓰고 `@media (hover: none)` 안에서 같은 선택자에 `:active` 를 지정하세요. `[hidden] { display: none !important }` 과 눈에 띄는 `:focus-visible` 을 유지하세요.
- 테마 문구는 15개 언어로 제공하고 호스트 기능 이름은 `sdk.i18n.t(key)` 로 가져오세요.
- v2 설정 레이블은 언어별로 바꿀 수 없는 단일 문자열입니다. `"信息密度 / Density"` 처럼 중국어와 영어를 병기하세요.
- `#/theme/<id>/...` 경로만 사용하세요. Service Worker 등록, 캐시 삭제, `location.reload()` 호출은 금지됩니다. 새로고침은 `sdk.lifecycle.requestReload()` 를 사용하세요.
- 로그인 미확인 및 로그아웃 상태에는 해당 로그인 경로를 제공하세요. 예제 데이터로 실제 상태를 대체하지 마세요.

## 7. 테스트

```sh
npm test
```

`npm test` 는 `tests/` 의 파일을 각각 별도 프로세스에서 순차 실행합니다. 한도는 각각 512 MB와 180초입니다. `node --test tests/` 로 한꺼번에 실행하면 DOM 비교 실패 시 Node가 happy-dom의 전체 객체 그래프를 출력해 메모리가 부족해질 수 있습니다. 같은 한도로 파일명을 필터링할 수 있습니다.

```sh
npm test -- menu-order
```

파일 하나를 직접 실행할 때도 메모리 한도를 지정하세요.

```sh
node --max-old-space-size=512 --test tests/menu-order.test.js
```

DOM 요소는 `assert.ok(a === b)` 로 비교하고 `assert.equal(a, b)` 는 피하세요. `HOST_ROOT` 가 없으면 호스트가 필요한 테스트는 건너뜁니다(9단계). `npm run format:check` 로 형식을 검사하고 `npm run format` 으로 정리하세요.

## 8. 빌드

```sh
npm run build
```

결과물은 패키지, 체크섬, 매니페스트 순으로 `dist/2fa-theme.zip`, `dist/2fa-theme.zip.sha256`, `dist/2fa-theme.json` 입니다. 실제 바이트로 파일 목록과 크기, SHA-256을 계산해 같은 소스에서 같은 ZIP을 만듭니다. `src/` 전체가 포함됩니다. 글꼴과 이미지는 `assets/` 에, 라이선스는 `licenses/` 에 두세요. `LICENSE` 는 `licenses/LICENSE.txt` 로 포함됩니다.

## 9. 본 프로젝트로 검증

템플릿과 같은 상위 디렉터리에 2FA를 복제하고 의존성을 설치하세요.

```sh
git clone https://github.com/wuzf/2fa ../2fa
npm ci --prefix ../2fa
```

실제 호스트의 가져오기 기능으로 패키지를 검증하고 호스트 스크립트와 연동해 테스트하세요.

```sh
HOST_ROOT=../2fa npm run test:host
HOST_ROOT=../2fa npm test
```

Windows PowerShell

```powershell
$env:HOST_ROOT = '../2fa'
npm run test:host
npm test
```

`test:host` 성공 시 테마 ID와 내용의 해시인 `packageId` 가 표시됩니다.

## 10. 내 인스턴스에 가져와 확인

내 2FA에서 **모양과 테마 → 테마 가져오기** 메뉴를 열고 `dist/2fa-theme.zip` 을 선택하세요. 설치 후 예제 데이터로 미리 보고(5분간 유효) **모양 적용** 버튼을 누른 뒤 확인하세요.

- 너비 320 / 390 / 768 / 1440, 밝은 모드와 어두운 모드, 긴 이름과 여러 언어.
- 그룹 보기와 목록 보기, 모든 정렬 방식, 검색과 서비스 필터.
- 현재 및 다음 코드 복사, HOTP 복사와 카운터 확인.
- 계정 메뉴와 **관리** 페이지의 모든 항목, 키보드 조작과 대화 상자를 닫은 후 포커스 복원.
- 편집 저장, 오프라인 동기화 대기 알림, 로그아웃과 재로그인.
- 문제가 생기면 `https://your-domain/?safeMode=1` 에서 테마를 잠시 끌 수 있습니다.

## 11. 배포

- **개인 카탈로그**를 쓰려면 공개 GitHub 저장소의 `main` 루트에 `catalog.json` 을, `themes/<id>/2fa-theme.zip` 에 패키지를 두세요. 공식 카탈로그의 `npm run catalog` 로 색인을 생성할 수 있습니다. 사용자는 **모양과 테마 → 테마 카탈로그** 메뉴에 `owner/repository` 를 추가해 설치합니다.
- **공식 커뮤니티 카탈로그**에는 [wuzf/2fa-theme-mytheme](https://github.com/wuzf/2fa-theme-mytheme) 의 `CONTRIBUTING.md` 에 따라 `themes/<id>/` 에 `2fa-theme.zip`, `theme.json`, `LICENSE` 파일을 넣고 PR을 제출하세요.

## 12. 테마 업데이트

`id` 는 유지하고 `theme.config.js` 의 `version` 을 올리세요(SemVer, `0.1.0` → `0.2.0`). 다시 빌드해 가져오거나 카탈로그 패키지를 교체하세요. 같은 ID의 패키지는 기존 버전을 대체합니다. 사용자 설정을 보존하려면 `key` 와 유형을 유지하세요. `capabilities` 를 추가하면 자동 업데이트가 중단됩니다.

## 13. 참고 문서

- [THEME_APP_SDK.md](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md) 에서 마운트 인터페이스, 패키지 형식, SDK 스냅샷과 메서드, 호스트 기능과 배포 전 점검표를 확인하세요.
- [THEMES.md](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) 에서 설치, 카탈로그, 자동 업데이트와 안전 모드를 확인하세요.

## 라이선스

템플릿은 [MIT](../../LICENSE) 라이선스로 배포됩니다. `LICENSE` 의 저작권자를 본인으로 바꾸고 타사 글꼴과 이미지 등의 라이선스를 `licenses/` 에 넣으세요.
