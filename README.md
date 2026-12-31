## 👋 About Me
보험사 채널계 / 백엔드 개발자

Interests: `Web`, `AX`, `Model Serving & Operation`<br/>

## 💼 Experience

<details>
<summary><a href="https://github.com/uriyyo/fastapi-pagination"><b>fastapi-pagination</b></a> · 오픈소스 기여 (2026.12)</summary>

- Cassandra 커서 페이지네이션에 이전 페이지 이동(`previous_page`) 추가 ([#582](https://github.com/uriyyo/fastapi-pagination/issues/582), [PR #2179](https://github.com/uriyyo/fastapi-pagination/pull/2179), merged, [0.17.1](https://github.com/uriyyo/fastapi-pagination/releases/tag/0.17.1)에 포함)
  - 앞으로만 이동하는 드라이버의 paging state 한계를, 방문한 페이지 상태를 커서에 기록하는 방식으로 해결
  - 앞뒤 이동과 잘못된 커서 처리를 테스트로 검증

</details>

<details>
<summary><a href="https://github.com/vllm-project/vllm"><b>vLLM</b></a> · 오픈소스 기여, 공동 저자 (2026.12)</summary>

- 스트리밍 세션의 prefill 통계 수정 PR을 리뷰하며 선점(preemption) 시 누락되는 경우를 발견 ([#78840](https://github.com/vllm-project/vllm/issues/78840), [PR #78884](https://github.com/vllm-project/vllm/pull/78884))
  - 선점으로 KV가 해제된 세션은 다음 턴에 캐시 블록을 다시 찾는데, 세션 업데이트 시점에 기록한 통계는 이를 반영하지 못함을 확인
  - `allocate_slots()` 성공 후 턴마다 한 번 기록하는 방식을 제안해 그대로 반영되었고, 해당 시나리오가 회귀 테스트로 추가됨
  - 수정 커밋에 공동 저자(Co-authored-by)로 등재

</details>

<details>
<summary><a href="https://github.com/codehubbers/OrbitOS"><b>OrbitOS</b></a> · 오픈소스 Core Contributor (2026.12 ~ 현재)</summary>

- 웹 기반 데스크톱 OS (Next.js, React, MongoDB, Socket.IO) · [Live](https://orbitos.codehubbers.com)
- Notes 앱 "다른 이름으로 로컬 저장" 버그 원인 분석 및 수정 ([#257](https://github.com/codehubbers/OrbitOS/issues/257), [PR #260](https://github.com/codehubbers/OrbitOS/pull/260), merged)
  - React 상태 업데이트가 다음 렌더에 반영되는 탓에 이전 파일명을 읽는 stale closure 문제를 확인
  - 수정 전 실패·수정 후 통과하는 Jest 회귀 테스트로 검증, 테스트 간 localStorage 오염 문제도 함께 해결

</details>

<details>
<summary><b><a href="https://www.insweek.co.kr/news/articleView.html?idxno=72488"> 보험사 채널계</a> 백엔드 개발자</b> (2026.05 ~ 현재)</summary>

- 가입 제안 모듈 개발
- 데이터 모델링, 청약 제안서 생성 API 담당
- 사내 AX 시스템 설계 및 개발

</details>

<details>
<summary><a href="https://www.syu.ac.kr/swuniv/?p=8637"><b>SW중심대학 창업동아리</b></a> 베드락 회장 (2025.09 ~ 2026.02)</summary>

- 웹 서비스 기획·개발 리딩 및 팀 프로젝트 총괄

</details>

<details>
<summary><a href="https://www.syu.ac.kr/?p=74087"><b>인공지능 연구실</b></a> 연구원 · 김종완 교수 (2024.06 ~ 2025.06)</summary>

- 여러 연구실이 같이 쓰는 학과 GPU 서버의 학습 환경 구축·운영·장애 해결
- 보건학과·상담심리학과와 융합 연구 ([당뇨병 예측](https://doi.org/10.37675/jat.2025.00710), [도박중독 예측](https://koreascience.kr/article/CFKO202433161957876.pdf))

</details>

## 🏆 Awards
- 2026.12 [서울관광 프롬프톤](https://www.seoulcity.co.kr/news/articleView.html?idxno=553204) (서울관광재단) 수상
- 2026.11 [예비전력분야 혁신 아이디어 공모전](https://www.yebigun1.mil.kr/dmobis/cop/bbs/selectBoardArticle.do#LINK) (국방부) 동원참모부장상
- 2025.12 [일정 시각화 SW](https://www.cros.or.kr/page.do?w2xPath=/ui/twc/mycop/reginf/regInf_dt.xml) (한국저작권위원회) 저작권 등록
- 2025.07 [TOPCIT 시험](https://www.syu.ac.kr/swuniv/2025/07/08/2025%ed%95%99%eb%85%84%eb%8f%84-1%ed%95%99%ea%b8%b0-topcit-%ec%84%b1%ec%a0%81-%ec%9a%b0%ec%88%98-%ec%9e%a5%ed%95%99%ea%b8%88-%eb%aa%85%eb%8b%a8/) (SW 중심대학) 성적 우수 장학금
- 2024.11 [동계 학술대회](https://kips.or.kr/societyAwards) (KIPS) 은상

## 📜 Certifications
- 2026.11 ADsP
- 2025.10 TOPCIT 634점
- 2025.09 정보처리기사
- 2020.11 네트워크관리사 2급

## 📄 Papers

- **한포진 vs 무좀 이미지 감별 + XAI shortcut 검증** (진행 중)

<details>
<summary><a href="https://doi.org/10.37675/jat.2025.00710"><b>기계학습을 이용한 확장형 건강 데이터 기반의 개인화 당뇨병 예측 기법</b></a> · KCI 등재 (2025)</summary>

- 국민건강영양조사(KNHANES) 7,380명 데이터, 변수 구성 및 ML 알고리즘 파트 담당
- 적정기술학회지 Vol.11 No.3 (DOI 10.37675/jat.2025.00710)

</details>

## 🎓 Activities

- [스마일게이트 퓨처랩 '2024 AI서비스 위클리톤'](https://newsroom.smilegate.com/en/lab/2024AIweeklyton) 수료 (2024.07)

<details>
<summary><b>진해 CERT 근무</b> (2021.04 ~ 2022.10)</summary>

- 방화벽 로그 관제, 일 수만 건 이벤트 중 실제 침해 건 선별·검증

</details>

## 🥇 Baekjoon Tier
[![Solved.ac 프로필](http://mazassumnida.wtf/api/generate_badge?boj=creepereye)](https://solved.ac/creepereye)
