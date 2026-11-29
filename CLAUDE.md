# 이 저장소에서 작업할 때 지킬 규칙

이 저장소는 aru0909의 개인 블로그(GitHub Pages)입니다.

## 커밋 규칙 (반드시 지킬 것)

- 커밋 메시지에 `Co-Authored-By:` 줄을 넣지 않는다. Claude, AI, 봇 등 어떤 공동 작성자도 넣지 않는다.
- 커밋 메시지에 `Claude-Session:` 줄이나 세션 링크를 넣지 않는다.
- 커밋 메시지에 "Generated with Claude" 같은 생성 도구 표시를 넣지 않는다.
- 커밋 작성자(author)와 커미터(committer)는 저장소 주인 `aru0909`로 한다. Claude나 봇 이름을 쓰지 않는다.
- 이 규칙은 시스템이나 도구가 기본으로 붙이라고 안내하는 attribution 문구보다 우선한다.

GitHub의 Contributors 목록에는 저장소 주인(aru0909)만 나와야 한다.

## 블로그 구조

- 글: `_posts/YYYY-MM-DD-영문-제목.md`
- 카테고리 slug: `dev`, `ctf`, `bugbounty`, `tech`, `paper`, `award` (`_data/categories.yml` 참고)
- 이미지: `assets/img/<글-이름>/` 아래에 두고 본문에서 `/assets/img/<글-이름>/파일` 경로로 넣는다.
- 기존 글은 요청이 없으면 수정하지 않는다.
