# ilhoelec-blog

여행과 일상에서 정리한 글을 올리는 블로그입니다.
GitHub Pages로 배포합니다: https://ilhoelec-dev.github.io/ilhoelec-blog/

## 구조

- `index.html` — 글 목록(첫 화면)
- `posts/` — 글 (예: `posts/2027-01-gangneung-haemaji.html`)
- `assets/style.css` — 사이트 공통 스타일

## 새 글 추가하기

1. `posts/`에 `연-월-제목.html` 이름으로 파일을 만들고, 기존 글의 머리 부분(link 경로 `../assets/style.css`, 돌아가기 링크 `../index.html`)을 그대로 복사한다.
2. `index.html`의 목록(`ul.post-list`)에 항목 하나를 추가한다.
3. 커밋하고 `main`에 올리면 1~2분 뒤 사이트에 반영된다.
