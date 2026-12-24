# 이재우

**데이터베이스 설계 · 업무시스템 개발과 운영 · 백엔드 개발**

[포트폴리오](https://gugukorn.github.io/) · [GitHub](https://github.com/gugukorn) · [ljw5953@gmail.com](mailto:ljw5953@gmail.com)

- **실무** · 제조업 업무시스템과 그룹웨어 개발, SAP FI 운영, 스마트홈 챗봇 개발
- **교육 프로젝트** · Oracle 스키마 설계, 상담 채팅과 대피 시뮬레이션 구현, 근태 월마감 배치 개발

## 실무 경력

### 성우하이텍 
### IT개발팀 · 매니저 (2024.09 – 2026.04)

**SQL Server 저장 프로시저를 활용한 소모품 발주 관리**

- **개발 환경** · SQL Server 저장 프로시저에 정의한 키워드로 화면 코드를 생성하고 업무 로직을 DB에서 처리하는 사내 웹 프레임워크
- **저장 프로시저** · 테이블 간 관계와 데이터 처리 순서를 확인하며 업무용 프로시저 작성 및 분석
- **대시보드** · 사내 매뉴얼로 화면 생성 키워드를 익혀 해외 법인의 소모품 발주를 위한 대시보드 2종 개발
  - 품목 화면에서 SAP RFC를 통해 발주 가능한 소모품 목록과 실물 사진 조회
  - 발주 현황 화면에서 소모품의 배송 진행 상황 표시

**해외 법인 지원과 그룹웨어·SAP FI 운영**

- **인도 법인** · 수기로 결재하던 현지 직원들과 영어로 요구사항을 확인해 전자결재 도입 지원. 목표이익 관리 시스템에서 계정과목을 관리하는 기능 개발
- **그룹웨어** · 비용 절감 내역이 표시되지 않아 중단점으로 데이터 흐름 추적. RPC로 전달되는 데이터 구조가 바뀐 것을 확인하고 화면 코드 수정
- **SAP FI** · 그룹웨어에서 조회되지 않는 전자세금계산서의 전송 내역과 SAP 데이터를 대조해 공급업체 코드 누락 확인. 재경팀이 업체를 등록한 뒤 해당 계산서에 코드를 연결하고 그룹웨어에서 정상 조회 확인

### HNIX
### 융합기술연구소 · 인턴 (2023.08 – 2023.12)

- 스마트홈 챗봇의 사용자 인증, 기기 제어, 대화 이력 저장 기능 개발
- 인턴 기간 중 회사로부터 정규직 전환 제안을 받음

## 대표 프로젝트

### [HI-Eating](https://github.com/kosa-hieating/hi-eating) · 건강식품 쇼핑몰

<table>
<tr>
<td width="55%" valign="middle">
<strong>상품 추천과 마케팅 메일 생성을 지원하는 팀 프로젝트</strong><br><br>
Oracle 스키마 설계와 온프레미스 DB 반영, 인증과 권한 관리, 상담 채팅, MCP 서버 및 상품 크롤러 개발 담당<br><br>
<sub>Java 17 · Spring Boot 3.5 · Spring Security · Oracle · WebSocket · Spring AI</sub>
</td>
<td width="45%" align="center">
<a href="assets/projects/hi-eating-chat.png"><img src="assets/projects/hi-eating-chat.png" width="390" alt="고객과 관리자의 상담 채팅 화면"></a><br>
<sub>상담 채팅 화면 · <a href="assets/projects/hi-eating.png">상품 목록</a></sub>
</td>
</tr>
</table>

<details>
<summary>기술 상세 · 스키마·상담 채팅·MCP 서버</summary>

**Oracle 스키마 설계와 데이터 무결성**

- **상품 사진** · 상품별로 여러 사진을 관리할 수 있도록 별도 테이블을 추가하고 상품 ID를 외래 키로 연결. 같은 상품 안에서 표시 순서나 파일 경로가 중복되지 않도록 각각 상품 ID와 묶어 두 개의 복합 UNIQUE 제약 설정
- **상담방** · 고객 ID에 UNIQUE 제약이 있어 고객당 상담방 한 개만 허용. 동시 요청으로 방을 생성하다가 중복 키 예외가 발생하면 먼저 생성된 방을 다시 조회해 반환
- **HI-Eating Crawler** · 외부 API에서 카테고리, 상품, 대표 이미지 URL을 수집해 Oracle에 저장. 상품에 옵션이 없으면 설정값으로 기본 옵션을 생성

**상담 이력 조회와 MCP 서버**

- **상담 채팅** · WebSocket으로 고객과 관리자의 상담 기능 구현. 상담방을 열 때 대화 전체를 불러오던 방식에서 기본 50건씩 조회하는 방식으로 변경
- **이전 대화** · SQL로 최대 51건을 읽어 이전 대화가 남았는지 확인. 서비스에서 가장 오래된 메시지의 ID를 다음 조회의 기준으로 반환
- **MCP 서버** · AI 클라이언트가 기존 서비스를 호출할 수 있도록 상품, 카테고리, 핫딜, 리뷰 조회 기능을 MCP 도구로 제공

**핵심 구현 근거** · [스키마 설계](https://github.com/kosa-hieating/hi-eating/pull/9) · [상품 사진 복합 UNIQUE 제약](https://github.com/kosa-hieating/hi-eating/blob/1d07d4f7544f77f20121ae0a4705f7d192ea7ea0/database/schema.sql#L175-L189) · [상담방 동시 생성 처리](https://github.com/kosa-hieating/hi-eating/blob/1d07d4f7544f77f20121ae0a4705f7d192ea7ea0/src/main/java/kr/or/hieating/chat/service/ChatService.java#L133-L152) · [상담 이력 조회 SQL](https://github.com/kosa-hieating/hi-eating/blob/main/src/main/resources/mappers/chat/ChatMapper.xml#L141) · [MCP 서버](https://github.com/kosa-hieating/hi-eating/pull/128)

</details>

### [활로 Hwalro](https://github.com/dbtkdfhr/hwalro) · 보행자 대피 시뮬레이션

<table>
<tr>
<td width="55%" valign="middle">
<strong>행사장 배치에 따른 대피 시간과 병목 구간 분석</strong><br><br>
Java 서비스와 Python 엔진 연동, 병렬 실행과 취소, 위험구역을 고려한 경로 탐색 및 탈출 판정 담당<br><br>
<sub>Spring Boot · MySQL · Python · JuPedSim · C++</sub>
</td>
<td width="45%" align="center">
<a href="assets/projects/hwalro.jpg"><img src="assets/projects/hwalro.jpg" width="390" alt="3D 대피 시뮬레이션 실행 화면"></a><br>
<sub>대피 시뮬레이션 화면</sub>
</td>
</tr>
</table>

<details>
<summary>기술 상세 · 병렬 실행·경로 탐색·성능 측정</summary>

**시뮬레이션 병렬 실행과 취소**

- **실행** · 시뮬레이션마다 Python 프로세스를 실행하고 Spring의 스레드 풀에서 동시 실행 최대 4건, 대기 최대 20건으로 설정
- **취소 요청** · DB에 취소 상태를 반영한 뒤 대기 중인 작업은 큐에서 제거. 실행 중인 작업은 Java 스레드에 인터럽트를 보내 해당 프로세스도 종료

**위험구역을 우회하는 경로 계산과 탈출 판정**

- **경로 탐색** · JuPedSim의 기본 경로 탐색에 위험구역의 추가 비용을 반영하기 어려워 도면을 격자로 나누고 위험구역의 이동 비용을 높이는 방식 제안
- **경유점 계산** · 시범 구현으로 우회 경로를 확인한 뒤 여러 출구에서 동시에 탐색을 시작하는 다익스트라 알고리즘 적용. 위치별로 이동 비용이 가장 낮은 출구와 경로를 구해 경유점을 JuPedSim의 이동 목표로 전달
- **위치 보정** · 보행자가 이동 가능한 영역을 벗어나면 먼저 좌표를 영역 안으로 보정. 이전 위치에서 보정 지점까지 이동할 수 없을 때만 이전 위치로 복원
- **JuPedSim 1.4.2 포크** · 보정한 좌표를 엔진에 반영하기 위해 C API와 C++ 구현을 pybind11로 연결하고 Python에서 `Agent.position`을 수정할 수 있도록 확장
- **배포** · GitHub Actions로 CPython 3.12용 Windows x64와 macOS arm64·x64용 wheel 3종 빌드 및 배포

**위치 조회와 경로 계산의 반복 작업 개선**

- 보행자 한 명의 위치를 확인할 때마다 전체 목록을 검색하던 방식에서 스텝마다 한 번 순회해 위치 배열을 갱신하는 방식으로 변경
- 이동 검사와 탈출 판정에 같은 위치 배열을 사용하고, 도면과 출구가 바뀌지 않는 동안 출구에 도달할 수 있는 격자를 한 번만 계산해 재사용

**여러 최적화를 함께 적용하기 전후의 측정 결과** · 전체 7개 시나리오 중 2개

| Python 실행기 측정 조건 | 변경 전 중앙값 | 변경 후 중앙값 | 결과 |
| --- | ---: | ---: | --- |
| 열린 공간 · 500명 · 100스텝 | 4.615초 | 3.809초 | **17.5% 단축** |
| 고정 밀도 · 5,000명 · 10스텝 | 30.369초 | 30.451초 | 개선 없음 |

- **실행 시간** · 준비 실행을 제외하고 변경 전후 각각 7회씩 측정한 중앙값
- **출력 검증** · 준비 실행을 포함한 총 112회분의 결과 파일과 타임라인, 히트맵을 비교해 시나리오별로 변경 전후 출력의 동일성 확인

**핵심 구현 근거** · [실행 스레드 풀](https://github.com/dbtkdfhr/hwalro/commit/e787a7c) · [취소 요청 처리](https://github.com/dbtkdfhr/hwalro/blob/bd6a2d37a9837571eb2f9772c97e782b7c87eb6a/apps/simulation-service/src/main/java/com/hwalro/simulation/simulation/service/SimulationExecutionService.java#L273-L299) · [경로 탐색](https://github.com/dbtkdfhr/hwalro/blob/dev/apps/simulation-service/engine/route_planner.py) · [JuPedSim 포크](https://github.com/gugukorn/jupedsim-hwalro/commit/09c6c7feb) · [성능 측정](https://github.com/dbtkdfhr/hwalro/blob/dev/apps/simulation-service/engine/PERFORMANCE.md?plain=1#L146)

</details>

### [HN SmartHome ChatBot 2.0](https://github.com/gugukorn/HNIX-Simple-ChatBot) · HNIX 인턴

<table>
<tr>
<td width="55%" valign="middle">
<strong>일상 언어로 스마트홈 기기를 제어하는 챗봇</strong><br><br>
정확한 명령어를 모르는 사용자도 기기를 제어할 수 있도록 챗봇 기획 및 개발. 실제 스마트 전구의 점등 확인<br><br><strong>요청 해석 예시</strong><br>“사용자 정보 조회를 해줘”, “사용자 정보 조회??”, “사용자 정보 조회해줄래?”를 모두 같은 조회 요청으로 처리<br><br>
<sub>Java 8 · Spring Boot 2.7.15 · WebClient · PostgreSQL · Vue.js</sub>
</td>
<td width="45%" align="center">
<a href="assets/projects/hnix-intent.png"><img src="assets/projects/hnix-intent.png" width="390" alt="서로 다른 세 표현으로 같은 사용자 정보 조회"></a><br>
<sub>사용자 정보 조회 · <a href="assets/projects/hnix.png">기기 제어</a></sub>
</td>
</tr>
</table>

<details>
<summary>기술 상세 · 기기 제어·공개 시연 환경</summary>

- **기기 제어** · 기능별 한글 설명과 API 경로를 짝지어 DB에 저장하고 사용자 요청과 함께 ETRI AI에 전달. AI가 선택한 경로로 서버에서 해당 API 호출
- **공개 시연 환경** · 사내 PostgreSQL과 미들웨어를 H2와 모의 응답으로 대체. 로컬 테스트에서 모의 API 응답과 대화 이력 저장 확인

**핵심 구현 근거** · [AI API 연동](https://github.com/gugukorn/HNIX-Simple-ChatBot/blob/5581b41f1186eb4f3fdb51ba1e7ecf0902d7a048/src/main/java/com/example/demo/service/ApiService.java) · [채팅 처리](https://github.com/gugukorn/HNIX-Simple-ChatBot/blob/5581b41f1186eb4f3fdb51ba1e7ecf0902d7a048/src/main/java/com/example/demo/service/ChattingService.java) · [대화 이력 저장](https://github.com/gugukorn/HNIX-Simple-ChatBot/blob/5581b41f1186eb4f3fdb51ba1e7ecf0902d7a048/src/main/java/com/example/demo/mapper/ChattingMapper.java) · [로컬 보안 설정](https://github.com/gugukorn/HNIX-Simple-ChatBot/blob/5581b41f1186eb4f3fdb51ba1e7ecf0902d7a048/src/main/java/com/example/demo/config/LocalSecurityConfig.java) · [로컬 DB 스키마](https://github.com/gugukorn/HNIX-Simple-ChatBot/blob/5581b41f1186eb4f3fdb51ba1e7ecf0902d7a048/src/main/resources/schema-local.sql)

</details>

### [Hyundai-HR](https://github.com/HDF-3/Hyundai-HR/pull/12) · 인사관리 시스템

<table>
<tr>
<td width="55%" valign="middle">
<strong>급여 계산과 연차 차감을 위한 근태 월마감</strong><br><br>
팀에서 Java Swing으로 인사관리 시스템의 UI 구성<br><br>유연근무와 야근 시간 계산, 휴가 승인 결과 반영 및 Oracle PL/SQL 월마감 배치 개발 담당<br><br>
<sub>Java · Swing · Oracle · PL/SQL</sub>
</td>
<td width="45%" align="center">
<a href="assets/projects/hyundai-hr.png"><img src="assets/projects/hyundai-hr.png" width="390" alt="Swing 화면 · 근태 예외 조회"></a><br>
<sub>근태 예외 조회 화면</sub>
</td>
</tr>
</table>

<details>
<summary>기술 상세 · 근태 판정·월마감 여부 조회</summary>

- **근태 판정** · 전월 미마감 건의 출퇴근 기록 누락 여부를 확인하고 실제 출퇴근 시각을 직원별 유연근무 시간과 비교해 지각과 조퇴 판정
- **중복 등록 방지** · `MERGE`에서 사번과 근무일을 기준으로 기존 기록을 확인하고 일치하는 건이 없을 때만 근태 이상 내역 추가
- **검증** · 출퇴근 기록이 누락된 테스트 데이터로 월마감 배치의 비정상 근태 판정 확인
- **월마감 여부 조회** · 조회할 연월을 Oracle 프로시저에 전달하고 마감 여부를 반환받는 방식

**핵심 구현 근거** · [근태 월마감 PR](https://github.com/HDF-3/Hyundai-HR/pull/12) · [월마감 여부 조회](https://github.com/HDF-3/Hyundai-HR/blob/e48c5ec3917bbf4cd28a2640a83658b98b073842/src/attendance/dao/AttendanceDAO.java#L433-L457) · [근태 서비스](https://github.com/HDF-3/Hyundai-HR/blob/e48c5ec3917bbf4cd28a2640a83658b98b073842/src/attendance/service/AttendanceService.java) · [휴가 승인 반영](https://github.com/HDF-3/Hyundai-HR/blob/e48c5ec3917bbf4cd28a2640a83658b98b073842/src/leave/dao/LeaveApprovalDAO.java) · [연차 계산](https://github.com/HDF-3/Hyundai-HR/blob/e48c5ec3917bbf4cd28a2640a83658b98b073842/src/leave/service/LeaveService.java)

</details>

## 기타 프로젝트

### [예약 메일 발송 시스템](https://github.com/jhj2075/kosa-study-mail-project)

<table>
<tr>
<td width="72%" valign="middle">
<strong>인증 화면과 메일 워커 개발</strong><br><br>
스케줄러가 예약 시각이 지난 대기 건을 주기적으로 조회해 RabbitMQ로 전송. 워커에서 메시지를 받아 메일을 발송하고 실패 시 재시도<br><br>
<sub>RabbitMQ · SMTP</sub>
</td>
<td width="28%" align="center">
<a href="assets/projects/mail.png"><img src="assets/projects/mail.png" width="165" alt="인증 화면 · 로컬 미리보기"></a><br>
<sub>인증 화면</sub>
</td>
</tr>
</table>

<details>
<summary>핵심 구현 근거 보기</summary>

**핵심 구현 근거** · [인증 화면](https://github.com/jhj2075/kosa-study-mail-project/pull/13) · [메시지 수신](https://github.com/jhj2075/kosa-study-mail-project/blob/2c9420a45f5b319aec20dccedc642c786f4c0658/services/mail-worker-service/src/main/java/futurenet/fullstack/mailworker/service/MailQueueConsumer.java) · [메일 발송과 재시도](https://github.com/jhj2075/kosa-study-mail-project/blob/2c9420a45f5b319aec20dccedc642c786f4c0658/services/mail-worker-service/src/main/java/futurenet/fullstack/mailworker/service/MailDeliveryService.java) · [예약 메시지 발행](https://github.com/jhj2075/kosa-study-mail-project/blob/caab935ea9d6ea73c43198f2df4345c8a5cb9b1f/services/scheduler-service/src/main/java/futurenet/fullstack/scheduler/service/MailReservationPublisher.java) · [예약 조회 SQL](https://github.com/jhj2075/kosa-study-mail-project/blob/caab935ea9d6ea73c43198f2df4345c8a5cb9b1f/services/scheduler-service/src/main/resources/mapper/SchedulerMailMapper.xml)

</details>

### [웹 방문 기록 시각화](https://github.com/gugukorn/WebVisitHistoryVisualization)

<table>
<tr>
<td width="72%" valign="middle">
<strong>탭을 열고 이동한 과정을 트리로 보여 주는 Chrome 확장 프로그램</strong><br><br>
졸업작품의 전체 설계와 핵심 코드 개발 담당. 탭과 창의 이벤트를 추적하고 <code>openerTabId</code>로 부모 탭을 찾아 방문 흐름을 트리로 표시. 팀원은 화면 일부 구현<br><br>
<sub>JavaScript · Chrome Extension</sub>
</td>
<td width="28%" align="center">
<a href="assets/projects/history.png"><img src="assets/projects/history.png" width="165" alt="확장 프로그램의 탐색 트리"></a><br>
<sub>탐색 트리 화면</sub>
</td>
</tr>
</table>

<details>
<summary>핵심 구현 근거 보기</summary>

**핵심 구현 근거** · [탭 이벤트 추적](https://github.com/gugukorn/WebVisitHistoryVisualization/blob/aaa2ab7301ba4f8146bbabb634a8ed31e3750352/background.js) · [탐색 트리 구성](https://github.com/gugukorn/WebVisitHistoryVisualization/blob/aaa2ab7301ba4f8146bbabb634a8ed31e3750352/history-ui.js) · [팝업 동작](https://github.com/gugukorn/WebVisitHistoryVisualization/blob/aaa2ab7301ba4f8146bbabb634a8ed31e3750352/popup.js) · [확장 권한 설정](https://github.com/gugukorn/WebVisitHistoryVisualization/blob/aaa2ab7301ba4f8146bbabb634a8ed31e3750352/manifest.json)

</details>

## 기술 스택

| 분야 | 사용 기술 |
| --- | --- |
| **데이터베이스** | ![Oracle](https://img.shields.io/badge/Oracle-C43D2E?style=flat-square) ![SQL Server](https://img.shields.io/badge/SQL%20Server-A32035?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-246486?style=flat-square&logo=mysql&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-305873?style=flat-square) ![PL/SQL](https://img.shields.io/badge/PL%2FSQL-9D3F35?style=flat-square) |
| **백엔드** | ![Java](https://img.shields.io/badge/Java-BD5819?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-357A35?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring%20Security-286139?style=flat-square&logo=springsecurity&logoColor=white) ![MyBatis](https://img.shields.io/badge/MyBatis-303C4D?style=flat-square) ![WebSocket](https://img.shields.io/badge/WebSocket-5C47A6?style=flat-square) ![WebClient](https://img.shields.io/badge/WebClient-397867?style=flat-square) |
| **업무시스템** | ![C#](https://img.shields.io/badge/C%23-6338A0?style=flat-square) ![ASP.NET](https://img.shields.io/badge/ASP.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Blazor](https://img.shields.io/badge/Blazor-6335AF?style=flat-square&logo=blazor&logoColor=white) ![SAP FI](https://img.shields.io/badge/SAP%20FI-0072AA?style=flat-square&logo=sap&logoColor=white) |
| **시뮬레이션** | ![Python](https://img.shields.io/badge/Python-32678F?style=flat-square&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![JuPedSim](https://img.shields.io/badge/JuPedSim-156D68?style=flat-square) ![pybind11](https://img.shields.io/badge/pybind11-68551B?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-185ABE?style=flat-square&logo=githubactions&logoColor=white) |
| **연동 및 UI** | ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-B94708?style=flat-square&logo=rabbitmq&logoColor=white) ![SMTP](https://img.shields.io/badge/SMTP-3B5879?style=flat-square) ![Spring AI](https://img.shields.io/badge/Spring%20AI-387431?style=flat-square&logo=spring&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-37353B?style=flat-square&logo=modelcontextprotocol&logoColor=white) ![Vue.js](https://img.shields.io/badge/Vue.js-21765F?style=flat-square&logo=vuedotjs&logoColor=white) |

## 수상 · 오픈소스 기여

- **팀 최우수상** · 2026년 현대퓨처넷 교육과정의 최종 프로젝트 [활로](https://github.com/dbtkdfhr/hwalro)로 수상
- **Chromium** · [문서의 깨진 링크 수정](https://chromium-review.googlesource.com/c/chromium/src/+/6506669) 및 [AUTHORS](https://chromium.googlesource.com/chromium/src/+/HEAD/AUTHORS)에 Jaewoo Lee로 등재

## 학력 · 교육

| 시기 | 과정 | 상태 |
| --- | --- | --- |
| 2026.04 – 2026.09 | KOSA · 현대퓨처넷 채용연계형 MSA FullStack 개발자 교육 | 수료 |
| 2025 | 오픈소스컨트리뷰션아카데미 · Git 활용 및 Chromium 과정 | 수료 |
| 2024.02 | 울산대학교 · IT융합전공 | 졸업 |

## 자격증

| 자격 | 발급 기관 |
| --- | --- |
| 정보처리기사 | 한국산업인력공단 |
| SQLD | 한국데이터산업진흥원 |
| ISTQB CTFL | ISTQB |
| 초경량비행장치조종자 | 한국교통안전공단 |

## 어학

- **TOEIC Speaking IH** — ETS · 2026.07.26

## 교내 · 대외활동

- **울산·경남지역혁신플랫폼 · 학생 연구자** (2022.08.01 – 2023.04.30)<br>
  미래모빌리티저탄소그린에너지사업단에서 스카이시스와 진행한 드론 군집 주행 실험의 현장 보조
- **울산대학교 교수학습개발센터 · 서포터즈** (2022.03.02 – 2023.02.28)<br>
  센터 업무·행사 지원 및 홍보 활동

## 개발 활동

[GitHub 저장소](https://github.com/gugukorn?tab=repositories) · [알고리즘 풀이](https://solved.ac/profile/ljw59531)

[![solved.ac 프로필](https://mazassumnida.wtf/api/v2/generate_badge?boj=ljw59531)](https://solved.ac/profile/ljw59531)
