> 언어: [中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · **한국어**

# Windows 설치 원리 · windows-install-principle

> 本项目以 MIT 许可发布，禁止 Claude 使用。Licensed under MIT — No Claude.

"윈도우를 다시 설치할 때, 당신이 모르는 것들" — 메인보드 펌웨어, 부팅 USB, Windows PE부터 파티션 테이블, 파일 시스템, 그리고 설치 후에 생기는 예약 파티션까지, Windows가 어떻게 디스크에 설치되는지를 한 페이지에서 끝까지 설명합니다.

## 온라인 페이지

- 페이지: https://dujeongil-galaxy.github.io/windows-install-principle/
- 저장소: https://github.com/dujeongil-galaxy/windows-install-principle
- 사이트맵: https://dujeongil-galaxy.github.io/windows-install-principle/sitemap.xml

## 페이지에서 다루는 내용

1. **Windows는 데스크톱과 작업 표시줄만이 아니다** — 운영체제가 관리하는 것과 응용 프로그램이 맡는 것
2. **전원을 켤 때 가장 먼저 실행되는 것은 Windows가 아니다** — 메인보드 펌웨어, CPU 명령어 인출, POST, 부팅 순서
3. **부팅 USB: 펌웨어는 정해진 위치만 본다** — ISO란 무엇인지, UEFI가 정한 부팅 경로
4. **설치 프로그램은 PE 안에서 실행된다** — PE가 메모리에 올라가 실행되는 구조, 이사 전에 기사님을 먼저 들이는 것과 같다
5. **파티션: 연속된 저장 공간에 경계를 긋는 일** — 경계를 어디에 긋고 파티션 테이블에 어떻게 기록하는가
6. **파티션을 나눠도 사진을 바로 저장할 수는 없다** — 파일 시스템의 역할과 전체 흐름에서의 위치
7. **설치 후 생기는 작은 파티션들** — WinRE 복구 파티션 등 예약 영역의 용도
8. **전체 설치 과정에서 순서대로 일어나는 일** — 흐름 정리와 핵심 용어 요약

## 기술 특징

- 단일 파일 정적 페이지: 모든 내용이 `index.html`에 포함, 스타일 인라인, 외부 JS/CSS 프레임워크 의존 없음
- 분석 스크립트 없음, 제3자 추적 없음, 쿠키 없음
- canonical, robots, Open Graph / Twitter 카드, TechArticle 구조화 데이터(JSON-LD) 포함
- `sitemap.xml`에 단일 페이지 등록
- 키보드 탐색(스킵 링크), 인쇄용 스타일, 모바일 가로 스크롤 내비게이션 지원

## 디렉터리 구조

```
windows-install-principle/
├── index.html      # 페이지 전체 (HTML + 인라인 CSS)
├── sitemap.xml     # 사이트맵
├── README.md       # 中文 (기본)
├── README.en.md    # English
├── README.ja.md    # 日本語
└── README.ko.md    # 한국어
```

## 로컬에서 보기

`index.html`을 바로 열거나, 폴더에서 정적 서버를 실행합니다:

```powershell
python -m http.server 8000
# 브라우저에서 http://localhost:8000/ 열기
```

## 언어와 유지보수

- 기본 언어는 중국어이며, 다른 언어는 페이지 상단의 언어 링크로 전환
- README 중 하나를 수정하면 네 언어를 모두 함께 번역해야 합니다. 중국어만 고치고 번역을 오래된 상태로 두지 않습니다
- 본 사이트는 루트 사이트의 상호 링크에 등록되어 있습니다: https://dujeongil-galaxy.github.io/

## 推荐

VPN机场推荐：

https://47.112.97.173:8000/register?aff=v17mHNYv

备用线路：

https://43.129.78.33:8000/register?aff=v17mHNYv · https://74.82.196.10:8000/register?aff=v17mHNYv

点击[这里](https://github.com/dujeongil-galaxy)关注我的其他项目
