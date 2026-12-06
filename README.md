# 박동민 포트폴리오

서울사이버대학교 'GitHub 포트폴리오' 과목의 개인 사이트입니다. 직접 만든 서비스 3개(TeraB, recordWEB, comax)를 사례로 정리했습니다.

- 사이트: <https://idenn207.github.io/>
- 이전 Code Editor 페이지: 태그 `legacy-code-editor`

## 구조

빌드, 의존성, 프레임워크 없이 HTML, CSS, JS만 씁니다.

```
index.html                   홈
projects/terab/index.html    TeraB 사례
projects/recordweb/index.html  recordWEB 사례
projects/comax/index.html    comax 사례
plan/index.html              제작 계획
404.html                     없는 페이지
css/style.css                공통 스타일
js/main.js                   모바일 메뉴, 목차 활성화
assets/                      실제 화면, 공유 이미지, 글꼴, 파비콘
robots.txt, sitemap.xml      검색 정보
.nojekyll                    Pages의 Jekyll 처리 끔
```

공통 머리글과 바닥글은 각 HTML에 그대로 들어 있습니다. 바꿀 때는 모든 HTML을 함께 고칩니다.

recordWEB과 TeraB 제품 이미지는 실제 화면을 바탕으로 생성·가공했습니다. 채널·계정 정보와 개인 사진을 중립적인 콘텐츠로 교체했고, TeraB는 PC와 Android 기기 조합으로 구성했습니다. 개인정보가 포함된 원본은 배포 파일에 넣지 않습니다. comax는 기존 디자인을 바탕으로 프로젝트 설정과 CLI를 함께 표현한 제품 이미지로 재구성했습니다. 기능과 구현 상태는 각 프로젝트의 코드·문서에 근거해 설명합니다.

생성 결과는 1536×1024 WebP로 제공합니다. 화면의 원본 구조를 참고한 랜딩용 제품 이미지이며, 코드 구현의 근거는 상세의 커밋 고정 링크입니다. 원본 생성 PNG는 별도로 보존하고 배포용 WebP만 포함했습니다.

`assets/fonts/PretendardVariable.woff2`를 로컬 제공하며 SIL OFL 라이선스는 `Pretendard-LICENSE.txt`에 포함했습니다. Coupin의 민트·스카이 토큰과 옅은 그라데이션, 반투명 머리글, 화면 그림자를 참고했습니다. 본문 16px, 메타 정보 14px, 화면 캡션 13px를 기준으로 합니다. 모션 감소 설정에서는 등장과 이동 효과를 끕니다.

## 로컬 실행

경로가 `/`에서 시작하므로 저장소 루트에서 정적 서버를 띄웁니다.

```bash
python -m http.server 8000
```

<http://localhost:8000/> 을 엽니다. 이 서버는 `404.html`을 자동으로 보여 주지 않으므로 직접 주소로 확인합니다.

## 배포

`main` 브랜치 루트를 GitHub Pages로 배포합니다. Settings > Pages에서 Source를 `Deploy from a branch`, 브랜치를 `main`, 폴더를 `/ (root)`로 둡니다. `main`에 push하면 반영됩니다.

이 저장소는 계정 루트 사이트입니다. `/Code_Editor_purejs_v2/`와 `/ui-ux-programming/`은 별도 저장소에서 배포되므로 이 저장소에 복사하거나 Pages 설정을 바꾸지 않습니다.

## 버전 규칙

버전은 `Major.Minor.Patch` 형식이며 변경은 `/plan/`의 변경 기록에도 적습니다. 발견된 버그는 issue로 관리합니다.

- `Major`: 사이트 전체 구조나 디자인을 바꿀 때
- `Minor`: 페이지나 절을 추가할 때
- `Patch`: 문구와 오류를 고칠 때

커밋 메시지는 Conventional Commits 형식에 한국어로 쓰고, 본문에 바꾼 이유를 적습니다.
