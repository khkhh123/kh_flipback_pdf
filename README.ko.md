# Flipback (kh_flipback_pdf)

[English](README.md)

종이 논문처럼 훑어보는 PDF 뷰어입니다. **Space**를 누른 채 마우스를 좌우로 움직이면 페이지가 넘어갑니다. 떼면 읽던 곳으로 돌아오고, 누른 채 클릭하면 그 페이지에 머뭅니다.

- 브라우저에서만 동작합니다. PDF, 메모, 읽던 위치는 자기 브라우저에만 저장됩니다. Drive 저장을 켠 경우에만 본인 Google Drive에도 저장됩니다.
- 한 쪽, 두 쪽, 폭 맞춤, 확대, 손가락 끼우기(`F`, 이후 `1`~`9` 누르고 있기)
- 확대한 상태에서는 Space를 누른 채 위아래로 움직여 쪽 안의 다른 곳을 잠깐 볼 수 있습니다. 확대 크기는 유지되고, Shift를 같이 누르면 쪽 전체가 보입니다.
- 메모지: 아래 띠의 쪽으로 끌어다 놓으면 그 쪽 뒤에 꽂혀 글이 보이고, 종이 위에도 붙일 수 있습니다. 누르면 쓰고, 끌면 옮겨집니다. 메모는 자기 브라우저에만 저장되고 PDF 파일에는 들어가지 않습니다. 복사 버튼으로 한꺼번에 꺼낼 수 있습니다.
- 한국어, 영어

## 내 Google Drive에 저장 (선택)

`Drive 저장 켜기`를 누르면 연 PDF와 메모가 본인 Google Drive의 `Flipback` 폴더에 저장되고, 다른 컴퓨터에서 `내 논문`으로 이어 볼 수 있습니다. 버튼을 누른 사람만 로그인하며, 이 앱이 만든 파일(`drive.file`)에만 접근합니다. 로그인은 약 1시간 유지되고, 그 뒤에는 `Drive 이어서 저장`을 누르면 됩니다.

내 사이트에 올릴 때는 Google Cloud Console에서 Google Drive API를 켜고 OAuth 클라이언트 ID(웹 애플리케이션)를 만들어 `index.html`의 `GOOGLE.clientId`에 넣습니다. 비워두면 버튼이 보이지 않습니다. 아래의 API 키는 이 기능에는 필요 없습니다.

## Drive에 있던 PDF 열기 (선택)

설정하기 전에는 'Drive에서 열기' 버튼이 보이지 않습니다. 설정한 뒤에도 버튼을 누른 사람에게만 권한을 묻습니다.

1. Google Cloud Console에서 프로젝트를 만들고 **Google Picker API**와 **Google Drive API**를 켭니다.
2. OAuth 동의 화면을 만들고 범위는 `drive.file`(방문자가 고른 파일만)로 합니다.
3. OAuth 클라이언트 ID(웹 애플리케이션)를 만들고, 승인된 JavaScript 원본에 사이트 주소(예: `https://USER.github.io`)를 넣습니다.
4. API 키를 만들고 내 사이트와 Picker API로만 제한합니다.
5. `index.html` 스크립트 위쪽의 `GOOGLE`에 값을 넣습니다. `appId`는 프로젝트 번호입니다. 이 값들은 방문자에게 보이는 것이 정상이므로 3, 4번의 제한이 중요합니다. 클라이언트 보안 비밀번호는 넣지 마세요.

## 사용한 오픈소스

[PDF.js](https://github.com/mozilla/pdf.js) 3.11.174 (Apache License 2.0, cdnjs에서 불러옴). `cmaps.json`은 PDF.js에 포함된 문자 매핑(Adobe, BSD 라이선스, `CMAPS-LICENSE` 참고)을 묶은 파일입니다.

## 라이선스

모든 권리 보유. 자신의 작업에는 무료로 쓸 수 있고, 코드를 복제·수정·재배포하려면 허락이 필요합니다. [LICENSE](LICENSE)와 [외부 구성 요소 고지](THIRD-PARTY-NOTICES.md)를 참고하세요.
