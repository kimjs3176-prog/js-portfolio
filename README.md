# JS 포트폴리오

작업물 6개(AIS, 특허 기술소개영상 스킬, 국유특허 업무 보조 MCP, 내규똑똑, 유니코팜, 농해수위 인사이트)를 카드 그리드로 소개하는 정적 웹페이지입니다.

- `index.html` 한 파일과 `shots/`(카드 스크린샷), `og.jpg`(공유 미리보기 이미지)로 이루어져 있습니다. 빌드 과정이 없습니다.
- 카드를 누르면 뒤집히며 해당 서비스가 새 탭으로 열립니다.

## 배포(GitHub Pages)

주소: https://kimjs3176-prog.github.io/js-portfolio/

- `main`에 푸시하면 `.github/workflows/pages.yml`이 `index.html`·`og.jpg`·`shots/`만 골라 GitHub Pages에 올립니다.
- 처음 한 번만 저장소 **Settings → Pages → Build and deployment → Source**를 **GitHub Actions**로 고릅니다.
- 페이지 안의 경로는 모두 상대 경로라 `/js-portfolio/` 아래에서도 그대로 동작합니다. 새 파일을 넣을 때도 `/`로 시작하는 경로는 쓰지 마세요.

## 스크린샷 갱신

각 서비스 화면이 바뀌면 1440×900으로 다시 찍어 `shots/`의 같은 이름(1200×750 JPEG)으로 바꿉니다.
