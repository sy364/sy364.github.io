# sy364.github.io

GitHub Pages와 Jekyll로 만든 블로그입니다. 주소: https://sy364.github.io

## 글 쓰기

`_posts/2026-12-24-my-post.md`처럼 `연-월-일-영문제목.md` 이름으로 파일을 만들고, `main`에 커밋하면 배포됩니다. GitHub 웹에서 바로 추가해도 됩니다.

```markdown
---
title: 글 제목
description: 목록에 보일 한 줄 요약
tags: [태그1, 태그2]
---

본문
```

카테고리에 넣으려면 `category: paper`처럼 id를 적습니다. id와 이름은 `_data/categories.yml`에 있습니다.

`published: false`가 있는 글은 블로그에 보이지 않습니다. 단, 이 저장소는 공개라서 파일 자체는 누구나 볼 수 있습니다.

날짜가 미래인 글은 그 날짜 이후 다시 배포될 때까지 보이지 않습니다.

## 고칠 곳

| 바꿀 것 | 파일 |
|---|---|
| 블로그 이름, 설명 | `_config.yml` |
| 프로필(이름, 한 줄 소개, 사진) | `_config.yml`의 `profile` |
| 소개 | `about.md` |
| 색, 글꼴 | `assets/css/style.css` |
| 이미지 | `assets/images/` |

## 댓글

[utterances](https://utteranc.es)를 씁니다. 댓글은 이 저장소의 Issues에 저장되며, [앱](https://github.com/apps/utterances)이 저장소에 설치되어 있어야 합니다.
특정 글에서만 끄려면 글 정보에 `comments: false`를 추가하세요.

## 로컬에서 미리보기

```bash
bundle install
bundle exec jekyll serve
```

http://localhost:4000 에서 확인합니다.
