# note-blog

공개 블로그용 노트 저장소. `note` 루트 저장소에 submodule로 연결돼 있지만, 이 저장소만으로도 독립적으로 clone/build 할 수 있다.

## 구조

```text
content/
├── security/     # 보안 일반
├── reversing/    # 리버싱
├── pwn/          # pwn / exploit
├── development/  # 개발
└── misc/         # 기타
assets/           # 이미지·첨부 (blog 내부에만 둔다)
```

## 원칙

- 공개 가능한 글만 둔다. 애매하면 `note-private`에 둔다.
- 이미지·첨부는 반드시 `assets/`에 둔다. `private` 저장소 파일을 참조하지 않는다.
- 로컬 절대 경로를 쓰지 않는다.

## Front matter 예시

```yaml
---
title: Linux Kernel Patch Process
date: 2026-07-05
tags: [linux, kernel, security]
status: draft
visibility: public
---
```
