# KEEN·EL Policies

KEEN·EL이 개발한 앱의 정책 문서와 GitHub Pages용 웹페이지를 관리합니다.

| 앱 | 문서 원본 | 공개용 HTML |
| --- | --- | --- |
| Swemo | [개인정보처리방침 (한국어)](content/swemo/privacy-policy.md) · [English](content/swemo/privacy-policy.en.md) | [swemo/privacy/](docs/swemo/privacy/index.html) |

## 개정 방법

1. `content/`에서 해당 앱의 Markdown 원본을 수정합니다.
2. `docs/`의 HTML에 같은 내용을 반영합니다. 두 파일은 자동으로 동기화되지 않습니다.
3. 원본과 웹페이지의 버전 및 시행일을 맞추고 [정책 목록](docs/index.html)의 시행일을 갱신합니다. 변경 내용과 시행일은 해당 앱의 정책 페이지에 공지합니다.
4. 실제 출시 버전과 문구를 대조한 뒤 앱별로 원본과 웹페이지를 함께 커밋합니다. 기존 공개 경로는 유지합니다.

개정 이력은 Git에서 관리합니다. 커밋 메시지에 앱 이름과 변경 내용을 적습니다. 예를 들어 Swemo의 백업 안내를 수정했다면 `docs(swemo): clarify Android backup behavior`로 기록합니다.

## GitHub Pages

게시 소스는 `main` 브랜치의 `/docs`입니다. Swemo의 개인정보처리방침은 배포 후 아래 주소에서 확인할 수 있습니다.

https://kanmanemone.github.io/keenel-policies/swemo/privacy/
