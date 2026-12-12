# 소프트웨어 개발 포트폴리오

웹 인터랙션, AI 백엔드, 임베디드 제어를 개발합니다.

## 대표 프로젝트

### Hyper-AutoPark-Rover · 자동 주차 로버 팀 프로젝트

카메라와 거리 센서를 이용해 주차 구역을 찾고, 차체를 정렬한 뒤 전면 주차하는 로버입니다.

- **마커 인식** · OpenCV로 ArUco 마커를 검출합니다. 웹캠 테스트 앱에서 마커 ID와 화면 중심 기준 오차를 확인할 수 있습니다. [PR #13](https://github.com/yumina0616/Hyper-AutoPark-Rover/pull/13) · [병합 코드 변경](https://github.com/yumina0616/Hyper-AutoPark-Rover/commit/07cb8080ca992f6f3a3bd070543ed8b9edcb0c26)
- **정지 판단** · 전면 주차는 정렬·접근·완료 단계로 진행합니다. 새 카메라 프레임과 거리 측정값이 모두 들어올 때만 정지 조건을 갱신하며, 단위 테스트는 상태 전이 시나리오 8개를 다룹니다. [PR #24](https://github.com/yumina0616/Hyper-AutoPark-Rover/pull/24) · [병합 코드 변경](https://github.com/yumina0616/Hyper-AutoPark-Rover/commit/ddc48cb0dd36536f07fa9aa7311d9d1aab52695a)
- **주차 흐름 통합** · 비콘 탐색, 마커 정렬, 전면 주차가 순서대로 진행되며 장애물·센서 오류·시간 초과 시 주행을 중단합니다. 자동 테스트 결과와 실물 주행에서 추가 검증이 필요한 항목은 PR에 정리되어 있습니다. [PR #27](https://github.com/yumina0616/Hyper-AutoPark-Rover/pull/27) · [병합 코드 변경](https://github.com/yumina0616/Hyper-AutoPark-Rover/commit/352a3d2b0f8abc63aa5a30f04f00ed2e21212b23)

https://github.com/user-attachments/assets/63d4a7c1-523d-41b0-a645-7eec4c9d3fee



### ARISE · 학교 소방안전 훈련

학생이 소화기 탐색·진압·대피를 연습하는 웹 프로토타입입니다. 27개 화면을 데이터로 관리하며, 미션 상태에 따라 다음 조작을 할 수 있습니다. 웹 데모에서 세 미션을 순서대로 체험할 수 있습니다.

**JavaScript · Pointer Events · GitHub Pages** · [웹 데모](https://leejunseokhuswcon.github.io/ARISE/) · [구현과 검증 기록](https://github.com/leejunseokhuswcon/ARISE)

[![ARISE 시작 화면과 소화기 탐색·진압·대피 미션](https://raw.githubusercontent.com/leejunseokhuswcon/ARISE/main/docs/images/arise-overview.jpg)](https://github.com/leejunseokhuswcon/ARISE)

### 주워람 · 할인 정보 탐색 서비스

음식점·카페·패션 브랜드의 할인과 프로모션을 한곳에서 찾아볼 수 있는 서비스입니다. 할인 랭킹과 카테고리로 혜택을 탐색하고, 행사 상세에서 할인 기간과 이용 조건을 확인할 수 있습니다.

**웹 프로토타입 · Next.js · TypeScript** · [프로젝트 소개](https://github.com/leejunseokhuswcon/zuworam-portfolio) · [공개 웹 서비스](https://zupzup.site/) · [App Store](https://apps.apple.com/kr/app/%EC%A3%BC%EC%9B%8C%EB%9E%8C/id6835474086) · [공식 인스타그램 · 카드뉴스·릴스](https://www.instagram.com/zuworam/)

<p>
  <img width="42%" alt="주워람 서비스 소개 이미지, 홈과 카테고리 탐색" src="https://github.com/user-attachments/assets/f199155b-83cb-43ab-867d-db2b1f18cfd1" />
  &nbsp;
  <img width="42%" alt="주워람 서비스 소개 이미지, 오늘의 할인 랭킹과 할인 카드" src="https://github.com/user-attachments/assets/0bb83dfe-27c1-44fe-afc9-00b04ac8e68d" />
</p>

<sub>홈과 할인 랭킹을 보여주는 프로젝트 소개 이미지</sub>

### StayPet · AI 반려동물 라이프 시뮬레이션

반려동물 사진으로 캐릭터를 생성하는 백엔드 PoC입니다. FastAPI와 워커가 요청 접수와 생성 처리를 나누고, 모의 생성기와 실제 생성기가 같은 API 계약을 사용합니다. 업로드와 생성 작업을 확인하는 테스트가 저장소에 있습니다.

**Python · FastAPI · PostgreSQL** · [프로토타입과 API 문서](https://github.com/leejunseokhuswcon/staypet) · [테스트 코드](https://github.com/leejunseokhuswcon/staypet/tree/main/backend/tests)

### Q-Rover Study · 거리 센서와 카메라를 결합한 로버

Arduino UNO Q의 MPU가 카메라 객체 인식을, MCU가 거리 판정과 모터 정지를 처리합니다. 두 입력 중 하나가 장애물을 감지하면 제동합니다. 실습 가이드에는 각 입력을 독립적으로 확인하는 방법이 있습니다.

**Arduino UNO Q · C++ · Python** · [제어 구조와 실습 가이드](https://github.com/leejunseokhuswcon/q-rover-study)

## 공개 기여 기록

[공개 PR 모아보기](https://github.com/search?q=is%3Apr+is%3Apublic+author%3Aleejunseokhuswcon&type=pullrequests)와 프로젝트별 변경 내역을 모았습니다.

| 저장소 | 코드 변경과 PR | 작성자별 커밋 기록 |
| --- | --- | --- |
| Hyper-AutoPark-Rover | [#13 마커 인식](https://github.com/yumina0616/Hyper-AutoPark-Rover/pull/13) · [#24 전면 주차 정지](https://github.com/yumina0616/Hyper-AutoPark-Rover/pull/24) · [#25 main 동기화](https://github.com/yumina0616/Hyper-AutoPark-Rover/pull/25) · [#27 주차 흐름 통합](https://github.com/yumina0616/Hyper-AutoPark-Rover/pull/27) | [커밋 보기](https://github.com/yumina0616/Hyper-AutoPark-Rover/commits/main/?author=leejunseokhuswcon) |
| ARISE | [웹 프로토타입](https://github.com/leejunseokhuswcon/ARISE/commit/3fe00d3e5c95693b752a3cce14f6e48581d9d69c) · [GitHub Pages 배포](https://github.com/leejunseokhuswcon/ARISE/commit/fb2b5cf5683106621c2470b102119cde46cedb68) | [커밋 보기](https://github.com/leejunseokhuswcon/ARISE/commits/main/?author=leejunseokhuswcon) |
| StayPet | [캐릭터 생성 API·워커·테스트 초기 구현](https://github.com/leejunseokhuswcon/staypet/commit/afe8c301098801135bfb37ad8961f9055a9fa7fc) | [커밋 보기](https://github.com/leejunseokhuswcon/staypet/commits/main/?author=leejunseokhuswcon) |
| Q-Rover Study | [1차시 모터 구동](https://github.com/leejunseokhuswcon/q-rover-study/commit/5cb1e6ef5c233eb1222e2d788fc6c596a20ccf38) · [2차시 센서·비전 통합](https://github.com/leejunseokhuswcon/q-rover-study/commit/d853a5b0e4fe947fc31317a96406584642c43647) | [커밋 보기](https://github.com/leejunseokhuswcon/q-rover-study/commits/main/?author=leejunseokhuswcon) |
| hello-world | [#1 README 실습](https://github.com/leejunseokhuswcon/hello-world/pull/1) | [커밋 보기](https://github.com/leejunseokhuswcon/hello-world/commits/main/?author=leejunseokhuswcon) |
