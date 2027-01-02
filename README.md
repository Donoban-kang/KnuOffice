# KnuOffice 내려받기

### [최신 버전 내려받기 (Windows)](https://github.com/Donoban-kang/KnuOffice/releases/latest/download/KnuOffice-Setup.exe)

지난 버전과 바뀐 내용은 [릴리스 페이지](https://github.com/Donoban-kang/KnuOffice/releases/latest)에 있습니다.

KnuOffice는 워드, 엑셀, 파워포인트, PDF, 한글(HWP·HWPX), 마크다운 등의 문서를 한 창에서 열고 고치는 무료 데스크톱 프로그램입니다. 한글 문서는 HWPX로 저장합니다. HWP 파일은 열 수 있고, 저장하면 원본은 그대로 두고 새 HWPX 파일을 만듭니다. AI의 도움을 받아 문서를 고칠 수 있고, 여러 AI에게 일을 나누어 맡기는 멀티에이전트 화면이 있습니다.

> 개인이 만든 프로그램이며, 특정 대학이나 기관의 공식 프로그램이 아닙니다. 시험판이므로 중요한 문서는 사본을 만들어 두고 쓰세요.

## 사용 설명 영상

[사용 설명 영상 내려받기(0.14.7 기준, 8분 10초, 12MB)](https://github.com/Donoban-kang/KnuOffice/raw/main/2027-01-02-KnuOffice-사용설명-0.14.7.mp4)

설치, AI 연결, 한글 문서 쓰기, 멀티에이전트, 0.14.7에서 달라진 점을 차례로 보여 줍니다. 링크를 누르면 영상 파일을 받으며, 받은 파일을 열어 보면 됩니다. 화면 속 AI의 답은 예시이고, 목소리는 AI가 만든 음성입니다.

## 설치

인쇄해서 나눠 줄 수 있는 [한 장짜리 설치 안내(PDF)](2027-01-02-KnuOffice-설치안내-0.14.7.pdf)도 있습니다.

64비트(x64) Windows 10과 11용입니다.

1. 이전 버전이 있으면 Windows 설정 → 앱에서 KnuOffice를 먼저 제거합니다.
2. 위의 링크에서 `KnuOffice-Setup.exe`를 받아 실행합니다.
3. "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**을 누릅니다. 설치 파일에 코드 서명이 없어서 나오는 창입니다. 기관 PC에서는 전산 담당자의 안내를 먼저 따르세요.

설치 파일은 이 페이지에서만 받으세요. 프로그램이 새 버전을 스스로 찾지 않으므로, 새 버전도 이 페이지에서 받습니다.

## AI 연결

| 방법      | 필요한 것                                | 문서 내용이 가는 곳   |
| --------- | ---------------------------------------- | --------------------- |
| 구독 연결 | 쓰고 있는 Claude, ChatGPT 등의 구독      | 고른 AI 회사          |
| 내장 AI   | 메모리 8GB 이상, 모델 3.3~7.0GB 내려받기 | PC 밖으로 나가지 않음 |

ChatGPT 구독으로 쓰려면 PC에 OpenAI의 Codex 프로그램을 설치하고 ChatGPT 계정으로 로그인합니다. 연결은 설정 → AI → ChatGPT (Codex)에서 합니다.

내장 AI는 설정 → AI → 내장 AI에서 받습니다. 메모리 8GB용 모델(Gemma 4 E2B)은 글만 써 주고 문서를 직접 고치지 못합니다. 고쳤다고 답하더라도 문서는 그대로입니다. AI의 답과 고친 내용은 꼭 확인하세요.

개인정보나 비공개 문서를 외부 AI에 보내기 전에는 소속 기관의 규정을 확인하세요.

## 만든이와 문의

- 원본: 이음오피스
- 만든이: 강원대학교 강돈호, 멀티에이전트 기능 확장
- 피드백이나 기타 문의사항: kdonho@kangwon.ac.kr

아래 원본 프로그램의 제작자에게는 KnuOffice에 관해 문의하지 말아 주세요.

## 라이선스와 출처

KnuOffice는 [이음오피스(IeumOffice)](https://github.com/pblsketch/ieumoffice)를 고친 것이고, 이음오피스는 [GenOffice](https://github.com/genspark-ai/genoffice)를 고친 것입니다. 멀티에이전트 화면과 내장 AI 등을 더했습니다. 두 프로그램의 제작자는 KnuOffice를 만들거나 보증하지 않습니다.

Apache License 2.0(`LICENSE.txt`)을 따릅니다. 출처 표시는 `NOTICE.txt`, 함께 든 다른 프로그램의 라이선스는 `THIRD-PARTY-NOTICES.txt`에 있습니다. 제품 이름은 각 소유자의 상표입니다.
