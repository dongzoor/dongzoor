<h1 align="center">조동주</h1>

<p align="center">
  <b>Backend Engineer</b><br>
  렉스젠 SW팀 · 2023.04 ~
</p>

<p align="center">
  <samp>
    <a href="https://github.com/dongzoor/pino-context-kit">pino-context-kit</a> ·
    <a href="mailto:dongjoo@kakao.com">dongjoo@kakao.com</a>
  </samp>
</p>

<br>

교통 단속·관제 시스템의 백엔드를 만듭니다. 설계와 DB 모델링부터 배포·운영까지 맡고, 변경을 받아들일지는 미리 정한 평가 기준과 테스트로 판단합니다.

## 한 일

| 프로젝트 | 내용 | 기술 |
|---|---|---|
| 주정차 단속 플랫폼 | 외부 솔루션의 단속 기록을 받아 운영자가 조회·처리하는 플랫폼. 업무 API, 데이터 수신, CCTV 영상 연동 서버 | Spring Boot · MyBatis · MySQL · NestJS |
| 관제 검색 API | C# 관제 프로그램의 웹 전환. PostgreSQL과 MariaDB를 한 코드베이스로 지원 | NestJS · Kysely |
| 사내 문서 검색 챗봇 | 외부 LLM API를 쓸 수 없는 환경에서 사내 문서를 검색해 출처와 함께 답변 | NestJS · pgvector · Redis · vLLM |
| 교통단속 센터 서버 | 단속 장비가 TCP 2진 프로토콜로 보내는 위반 자료를 수집하는 서버와 업무 API | Go · PostgreSQL |
| 스마트폴 관리 플랫폼 | 가로등·전광판·스피커 등 6종 장비 연동. 이벤트를 큐로 비동기 처리하고 실패 시 재시도 | NestJS · Prisma · Redis |
| 차량 데이터 처리 파이프라인 | 실시간 차량 데이터 처리 구간 개선 | Node.js · MariaDB |

업무 코드는 사내 저장소에 있어 공개하지 않습니다.

## 기술

| | |
|---|---|
| **주력** | TypeScript · Node.js · NestJS · Prisma |
| **프로젝트 경험** | Go · Java · Spring Boot · MyBatis |
| **데이터베이스** | PostgreSQL · MariaDB · MySQL · Redis |

## 공개 저장소

**[pino-context-kit](https://github.com/dongzoor/pino-context-kit)**
요청 ID 같은 값을 한 번 지정하면 그 범위의 모든 로그에 붙여 주는 라이브러리입니다. Node.js(AsyncLocalStorage + Pino)와 Java(SLF4J MDC) 두 가지로 제공하고, npm에 배포돼 있습니다.
