---
title: 이 블로그에 글 쓰는 법
description: 파일 하나를 추가하면 글이 올라갑니다. 자주 쓰는 마크다운 문법도 함께 정리했습니다.
tags: [블로그, 마크다운]
published: false
---

이 블로그는 GitHub Pages와 Jekyll로 만들었습니다. `_posts` 폴더에 마크다운 파일을 추가하면 글이 됩니다.

## 새 글 추가하기

파일 이름은 `연-월-일-영문제목.md` 형식입니다. 영문 제목은 글 주소로 쓰입니다. 예를 들어 `2026-12-24-how-to-write.md`의 주소는 `/posts/how-to-write/`입니다.

파일 맨 위에는 글 정보를 적습니다.

```yaml
---
title: 글 제목
description: 목록에 보일 한 줄 요약
tags: [태그1, 태그2]
---
```

그 아래에 본문을 쓰고 커밋하면, 보통 1~2분 안에 블로그에 반영됩니다.

## 자주 쓰는 문법

**굵게**, `코드`, [링크](https://docs.github.com/ko/pages)는 이렇게 보입니다.

> 인용문은 줄 앞에 `>`를 붙입니다.

코드 블록에는 언어 이름을 적으면 색이 입혀집니다.

```python
def greet(name: str) -> str:
    # 인사말을 돌려줍니다
    return f"안녕하세요, {name}님!"

print(greet("블로그"))
```

| 문법 | 결과 |
|---|---|
| `## 제목` | 소제목 |
| `- 항목` | 목록 |
| `![설명](/assets/images/사진.png)` | 이미지 |

이미지는 `assets/images` 폴더에 넣고 위 표처럼 불러오면 됩니다.
