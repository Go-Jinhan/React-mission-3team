# 3팀 자기소개 페이지

![React](https://img.shields.io/badge/React-18.3.1-61DAFB?logo=react&logoColor=white&labelColor=61DAFB)
![React Router](https://img.shields.io/badge/React_Router-6.27-CA4245?logo=reactrouter&logoColor=white&labelColor=CA4245)
![Create React App](https://img.shields.io/badge/Create_React_App-5.0.1-09D3AC?logo=createreactapp&logoColor=white&labelColor=09D3AC)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black&labelColor=F7DF1E)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white&labelColor=1572B6)
![Team](https://img.shields.io/badge/Team-6명-blue?labelColor=2563EB)

> 코드잇 풀스택 3기 · React 팀 협업 과제
> 팀원 각자의 소개 페이지를 React Router로 연결한 팀 자기소개 웹 사이트입니다.

## 프로젝트 개요

| 항목 | 내용 |
| --- | --- |
| 프로젝트명 | 3팀 자기소개 페이지 (react-mission-3team) |
| 목적 | React 컴포넌트 설계, 라우팅, 오픈 API 연동, GitHub 협업 경험 |
| 구성 | 메인 페이지(`/`)에서 팀원별 소개 페이지로 이동하는 SPA |
| 팀원 | 김두봉(팀장), 김혁진, 박지흔, 임예지, 최종훈, 배진한 |

현재 라우팅에 연결된 팀원 페이지는 종훈, 진한, 혁진, 예지 4개입니다. 김두봉, 박지흔 페이지는 코드에 아직 없습니다.

## 주요 기능

- **메인 페이지** (`MainPage.js`): 히어로 영역과 팀원별 이동 버튼, 팀원 명단 푸터
- **클라이언트 사이드 라우팅**: `react-router-dom`의 `BrowserRouter`, `Routes`, `Route`, `Link`로 페이지 전환
- **팀원별 소개 페이지**: 팀원마다 폴더를 나눠 독립적으로 개발하고 한 앱에서 조합
- **오픈 API 연동**
  - Picsum Photos: 랜덤 이미지 (진한, 혁진, 종훈)
  - Giphy: 스티커 GIF (예지)
  - Spotify Embed: 음악 임베드 (예지)
  - OpenAI Completions API: ChatGPT 질문 UI (진한)

## 담당 파트 (배진한)

`src/Jinhan/` 폴더 전체와 `/Jinhan` 라우트 연결을 담당했습니다.

| 컴포넌트 | 역할 |
| --- | --- |
| `Jinhan.js` | 헤더, 메인, 푸터를 조합하는 페이지 루트 컴포넌트 |
| `JinhanHeader.js` | `useEffect`와 `fetch`로 Picsum 랜덤 이미지를 불러와 상단 이미지로 표시 |
| `JinhanMain.js` | 자기소개 텍스트와 ChatGPT 질문 폼. `useState`로 입력, 응답, 로딩 상태를 관리하고 `fetch`로 OpenAI API를 호출하며 로딩 중에는 버튼을 비활성화 |
| `JinhanFooter.js` | Picsum 랜덤 이미지 3장을 불러와 하단 갤러리로 표시 |
| `*.css` | 각 컴포넌트 전용 스타일 |

### 알려진 한계

- `JinhanMain.js`의 `apiKey`가 빈 문자열이라 키를 넣기 전에는 ChatGPT 응답이 동작하지 않습니다. 이 경우 응답 영역에 `Fake였습니다.`가 표시됩니다.
- 사용한 모델 `text-davinci-003`은 OpenAI에서 종료된 모델이라 호출이 실패할 수 있습니다.
- API 키를 프론트엔드 코드에 두면 브라우저에 노출됩니다. 실서비스에서는 서버를 거쳐야 합니다.
- 이미지 상태가 중복된 `useState`/`useEffect`로 작성돼 있어 이후 커스텀 훅이나 배열 상태로 정리할 수 있습니다.

## 기술 스택

| 구분 | 기술 | 버전 |
| --- | --- | --- |
| UI 라이브러리 | React | ^18.3.1 |
| 라우팅 | react-router-dom | ^6.27.0 |
| 빌드 도구 | react-scripts (Create React App) | 5.0.1 |
| 언어 | JavaScript (ES6+), JSX | - |
| 스타일 | CSS | - |
| 테스트 | @testing-library/react, jest-dom, user-event | ^13.4.0, ^5.17.0, ^13.5.0 |
| 성능 측정 | web-vitals | ^2.1.4 |
| 외부 API | Picsum Photos, Giphy, Spotify Embed, OpenAI | - |

## 폴더 구조

```
React-mission-3team
├── package.json
├── README.md
├── public/
└── src/
    ├── index.js            # 앱 진입점
    ├── App.js              # 라우팅 설정
    ├── App.css
    ├── MainPage.js         # 메인 페이지 (팀원 이동 버튼)
    ├── MainPage.css
    ├── Jinhan/             # 배진한
    │   ├── Jinhan.js
    │   ├── JinhanHeader.js / .css
    │   ├── JinhanMain.js   / .css
    │   └── JinhanFooter.js / .css
    ├── HyuckJin/           # 김혁진
    │   ├── HyuckJin.js
    │   ├── Intro.js
    │   ├── FirstImpression.js
    │   ├── Progress_temp.js
    │   └── RandomImg.js
    ├── JongHun/            # 최종훈
    │   ├── JongHun.js
    │   ├── JongHunName.js
    │   ├── JongHunIntro.js
    │   ├── JongHunIntro2.js
    │   ├── TeamFirstImpression.js
    │   └── UseGetApi.js
    └── Yeji/               # 임예지
        ├── Yjmain.js
        ├── yejiintro.js
        ├── hobby.js
        ├── data.js
        └── api.js
```

## 라우팅

| 경로 | 페이지 |
| --- | --- |
| `/` | 메인 페이지 |
| `/JongHun` | 최종훈 소개 |
| `/Jinhan` | 배진한 소개 |
| `/HyuckJin` | 김혁진 소개 |
| `/Yeji` | 임예지 소개 |

## 실행 방법

Node.js와 npm이 필요합니다.

```bash
# 저장소 클론
git clone https://github.com/Jin-coding-333/React-mission-3team.git
cd React-mission-3team

# 의존성 설치
npm install

# 개발 서버 실행 (http://localhost:3000)
npm start

# 프로덕션 빌드
npm run build
```

ChatGPT 질문 기능을 사용하려면 `src/Jinhan/JinhanMain.js`의 `apiKey`에 본인의 OpenAI API 키를 넣어야 합니다. 키는 커밋하지 마세요.

## 협업 방식

- 팀원별 폴더를 나눠 작업하고 브랜치와 Pull Request로 `main`에 병합했습니다.
- `App.js`와 `MainPage.js`에서 팀원별 페이지를 한곳에 연결했습니다.
