# 📅 모일까? · moilkka

> 🥉 **2023 경상국립대학교 창업동아리 프로젝트 3위**

“이번 주에 다 같이 언제 만날 수 있을까?”

모일까는 여러 사람의 일정을 비교하고 약속을 정하는 웹 서비스입니다. 모임을 만든 뒤 참여자별 시간표와 캘린더를 살펴보고 예약을 관리할 수 있습니다.

**팀 프로젝트** · [나른](https://github.com/wnsfus123) — 팀장, 프로젝트 진행 및 개발 참여

## 기술 구성

| 영역 | 사용 기술 |
| --- | --- |
| 화면 및 사용자 입력 | JavaScript, React, Ant Design |
| 데이터 연동 | Supabase |
| 배포 설정 | Vercel |

## 화면별 코드

| 하고 싶은 일 | 관련 화면 |
| --- | --- |
| 모임 만들기와 일정 확인 | [이벤트 생성](src/CreateEvent.js) · [대시보드](src/EventDashboard.js) |
| 날짜와 시간 비교 | [캘린더](src/CalendarPage.js) · [시간표](src/TimetablePage.js) |
| 만남과 예약 관리 | [만날까](src/MannalkaPage.js) · [예약](src/BookingPage.js) |

## 로컬 실행

Node.js와 npm을 준비하고 [.env.example](.env.example)을 참고해 로컬 환경 변수를 설정합니다. 브라우저에 전달되는 값에는 서버용 비밀 키를 넣지 마세요.

```sh
npm install
npm start
```

빌드는 `npm run build`, 테스트는 `npm test`로 실행합니다. 외부 인증과 데이터 연동에는 별도 서비스 설정이 필요합니다.

[API](api) · [Supabase](supabase) · [배포 설정](vercel.json)

<details>
<summary>이전 개발 메모와 MySQL 기록</summary>

```text
- React (react, react-dom)
- 
- UI 라이브러리 (antd, react-select, react-calendar, react-datepicker)
- 
- 상태 관리 (recoil, zustand)
- 
- 네트워킹 (axios, socket.io, socket.io-client)
- 
- 날짜 처리 (date-fns, moment, dayjs)
mysql> CREATE TABLE IF NOT EXISTS notifications (
    ->   id INT PRIMARY KEY AUTO_INCREMENT,
    ->   message VARCHAR(255) NOT NULL,
    ->   kakaoId VARCHAR(20) NOT NULL,
    ->   createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    -> );
```

</details>
