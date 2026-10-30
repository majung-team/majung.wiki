# 개발 현황과 PR 근거

현재 이후 개발·검증·배포는 송승준이 혼자 이어간다. 초기 분담과 성모 작성 코드는 기여 기록으로 남긴다.
PR 작성자가 승준이라는 이유만으로 포함된 성모 기여를 지우지 않는다.

- [기능별 PR·작성 커밋·남은 확인](https://github.com/majung-team/majung/blob/main/docs/development-status.md)
- [운영 버전·확인 범위](https://github.com/majung-team/majung/blob/main/docs/runtime-2026-10-29.md)
- [남은 개발·실기기 검증](https://github.com/majung-team/majung/blob/main/docs/remaining-work.md)
- [노션 역할표](https://app.notion.com/p/10-4026da9ae26a80c6bb08c5550c5d02be)

코드 반영·운영 배포·시험 서버·SDK 에뮬레이터·실제 휴대전화·실차 결과를 구분한다.
SDK 내비 취소 후 안내 유지 현상과 익명 지표 집계는 남아 있다. 첫 사용 안내·동의·철회와 공개 처리방침은 반영됐다. 실제 휴대전화 전체 픽업·푸시 배너·LTE·실차 검증과는 구분한다.

10월 29일: 차량 0.2.14-preview의 첫 사용 안내·동의와 제안 카드, 웹 같은 탭 초대 재접속, 서버 블루·그린·공유 세션을 반영했다. 노션 07~10과 GitHub 근거를 대조했다. 기본 흐름 영상은 약 41초로 촬영했다. 실제 휴대전화 전체 픽업·푸시 배너·LTE는 별도 확인 대상이다.

## 10월 30일 갱신

실제 아이폰 Chrome에서 로그인·탭 이동·검색·재접속을 확인하고 [웹 #73](https://github.com/majung-team/majung-web/pull/73)의 입력 확대·빈 목록 보완을 배포했다. 추가 테스트는 보류하고 제출 자료를 정리한다. 미확인 시험을 완료로 바꾸지는 않는다.

[차량 #83](https://github.com/majung-team/majung-vehicle-app/pull/83)의 경유지 식별자 대조·경로·ETA·재연결 시험은 통과했다. SDK 원본 좌표 0 응답은 공식 문의 후 답변 대기다.

대표자가 직접 수정한 공식 접수양식을 기준본으로 유지한다. 참가신청서·기획 내용·동의서는 같은 비공개 DOCX에서 관리하며, 원본의 문장과 구성을 다시 생성하지 않는다. 연락처와 서명은 Wiki에 올리지 않는다. [제출 자료 안내](https://github.com/majung-team/majung/blob/main/docs/submission-guide.md)
