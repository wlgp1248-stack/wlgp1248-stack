<p align="center">
  <img src="assets/cover.svg" width="100%" alt="THE AX ISSUE — MD가 코딩을 시작했다 · 젝시믹스 MD 안지혜의 AI 업무 자동화 기록">
</p>

<p align="center">
  <img src="assets/contents.svg" width="100%" alt="Contents">
</p>

<br>

<img src="assets/sec-01.svg" width="100%" alt="01 Editor's Letter — 에디터의 말">

> **"매일 아침, 같은 엑셀을 같은 순서로 정리하고 있었다."**

애슬레저 브랜드 **젝시믹스(XEXYMIX)** 에서 MD·상품기획, 온라인몰 운영, 디자인·콘텐츠, 매출 분석을 맡고 있습니다.

2026년 12월, 사내 Claude Code 바이브 코딩 수업에서 처음 깨달았습니다. 코드를 몰라도 *무엇이 반복되는지* 아는 사람이 자동화를 가장 잘할 수 있다는 것. 이 페이지는 비개발자 MD가 AI와 함께 업무를 바꿔 가는 과정을 한 권의 매거진처럼 기록합니다.

<br>

<img src="assets/sec-02.svg" width="100%" alt="02 The Journey — AX 여정">

<p align="center">
  <img src="assets/journey.svg" width="100%" alt="진단 → 설계 → 첫 버전 → 개선 → 심화 → 확장">
</p>

| | | |
| :-- | :-- | :-- |
| ***i.*** | **진단** | 매일 30분~1시간 걸리던 **일일 매출 리포트**를 첫 번째 자동화 대상으로 선정 |
| ***ii.*** | **설계** | AI가 묻고 내가 고르는 방식으로 데이터 출처·보고 형식·지표를 정리 |
| ***iii.*** | **첫 버전** | 예시 데이터로, 엑셀만 넣으면 리포트가 나오는 웹 도구 완성 |
| ***iv.*** | **개선** | 매일 쓰는 사람의 눈으로 UI·UX 30가지를 다듬기 |
| ***v.*** | **심화** | 우먼즈 카테고리 7·14·30일 누적 성과와 매출 기여도 분석 |
| ***vi.*** | **확장** | Git·GitHub로 버전 관리, 외부 AI 스킬을 내 환경에 맞게 고쳐 설치 |

<br>

<img src="assets/sec-03.svg" width="100%" alt="03 Feature Story — 일일 매출 리포트">

<p align="center">
  <img src="assets/feature.svg" width="100%" alt="60분에서 1분으로 — XEXYMIX 일일 매출 리포트">
</p>

**XEXYMIX 일일 매출 리포트** — 자사몰·ERP 주문 엑셀을 끌어다 놓으면 리포트가 완성되는 사내 도구.

- **오늘의 숫자** &nbsp; 일 매출 · 주문 · 객단가를 전일 / 전주 / 7일 평균과 비교하고, 목표 달성률까지
- **상품의 흐름** &nbsp; 베스트·워스트 20, 순위 변동, 급상승·급하락, 연속 미판매 알림
- **깊이 보기** &nbsp; 카테고리 · 프로모션 · 시간대 · 컬러·사이즈 옵션 분석
- **우먼즈 심층** &nbsp; 중분류별 누적 매출, 매출 80%를 만드는 핵심 상품, 기여도 곡선
- **공유까지** &nbsp; 메신저 보고 문구 자동 작성, 엑셀 · PDF 저장
- **안전하게** &nbsp; 데이터는 서버로 보내지 않고 브라우저 안에서만 처리

<br>

<p align="center"><sub><b>PLATE 1</b> &nbsp;—&nbsp; 한눈에 보기 · 오늘의 숫자, 목표 달성률, 14일 추이, 시간대별 매출</sub></p>
<p align="center"><img src="assets/screenshots/01-overview.png" width="100%" alt="일일 매출 리포트 — 한눈에 보기"></p>

<p align="center"><sub><b>PLATE 2</b> &nbsp;—&nbsp; 우먼즈 심층 분석 · 7·14·30일 누적, 중분류별 매출, 매출 80% 핵심 상품</sub></p>
<p align="center"><img src="assets/screenshots/03-women.png" width="100%" alt="우먼즈 심층 분석"></p>

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshots/02-products.png" width="100%" alt="상품 순위 베스트·워스트 20"><br>
      <sub><b>PLATE 3</b> — 상품 순위 · 베스트·워스트 20, 순위 변동</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/screenshots/05-catpromo.png" width="100%" alt="카테고리 프로모션 옵션 분석"><br>
      <sub><b>PLATE 4</b> — 프로모션 성과와 컬러·사이즈 분석</sub><br><br>
      <img src="assets/screenshots/06-summary.png" width="100%" alt="메신저 보고 문구 자동 작성"><br>
      <sub><b>PLATE 5</b> — 메신저 보고 문구 자동 작성</sub>
    </td>
  </tr>
</table>

<sub>— 사내 업무용 도구라 코드는 비공개입니다. 모든 화면은 가상 예시 데이터로 캡처했어요.</sub>

<br>

<img src="assets/sec-04.svg" width="100%" alt="04 The Method — AI와 일하는 법">

| | |
| :-- | :-- |
| **I. &nbsp;문제는 내가 정한다** | 무엇이 반복되고, 어디서 시간이 새는지는 현업만 안다 |
| **II. &nbsp;요구사항은 대화로 다듬는다** | AI가 묻고, 나는 고른다. 번호로 답하면 충분하다 |
| **III. &nbsp;예시 데이터로 먼저 검증한다** | 실제 데이터는 확인이 끝난 뒤에 |
| **IV. &nbsp;쓰는 사람의 눈으로 고친다** | 만족도에 점수를 매기고, 부족한 이유를 말한다 |

<br>

<p align="center">
  <img src="assets/quote.svg" width="100%" alt="반복은 도구에게, 판단은 사람에게.">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-D9432B?style=flat-square&logo=claude&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/Excel-141414?style=flat-square&logo=microsoftexcel&logoColor=white" alt="Excel">
  <img src="https://img.shields.io/badge/HTML-141414?style=flat-square&logo=html5&logoColor=white" alt="HTML">
  <img src="https://img.shields.io/badge/JavaScript-141414?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript">
  <img src="https://img.shields.io/badge/Git-141414?style=flat-square&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub-141414?style=flat-square&logo=github&logoColor=white" alt="GitHub">
</p>

<p align="center"><sub><i>THE AX ISSUE · VOL. 01 · DEC 2026 — to be continued.</i></sub></p>
