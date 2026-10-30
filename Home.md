# 마중 사용 안내

마중은 운전자와 탑승자가 만날 장소, 도착 시간, 준비 상태를 함께 확인하는 서비스다.
차량에는 마중 앱을 설치하고, 휴대전화에서는 웹을 연다. 탑승자 휴대전화에 별도 앱을 설치할 필요는 없다.

- 웹 접속: **https://majung.cloud**
- 내 픽업과 사람 찾기: **https://majung.cloud/account**
- 차량 앱: [차량 저장소의 Releases](https://github.com/majung-team/majung-vehicle-app/releases)에서 설치 파일과 버전을 확인한다. 현재는 공식 Pleos 에뮬레이터에서 시험한다.

처음이라면 아래 순서로 읽으면 된다.

1. [차량 앱 설치와 처음 설정](https://github.com/majung-team/majung/wiki/차량-앱-설치)
2. [휴대전화에서 마중 요청하기](https://github.com/majung-team/majung/wiki/웹에서-시작하기)
3. [두 사람이 함께 테스트하기](https://github.com/majung-team/majung/wiki/함께-테스트하기)

웹 주소만 열어도 사용할 수 있지만, 차량 앱이 실행 중이고 내비에서 경로가 확인돼야 위치와 도착 시간을 볼 수 있다. 아직 실차에서 검증한 서비스는 아니다.

코드 구조와 운영 확인은 [아키텍처](https://github.com/majung-team/majung/blob/main/docs/architecture.md), [배포 확인](https://github.com/majung-team/majung/blob/main/docs/runtime-2026-10-29.md), [개발 규칙](https://github.com/majung-team/majung/blob/main/CONTRIBUTING.md)을 참고한다.

현재 개발은 승준이 혼자 이어간다. 초기 기여와 실제 반영은 [개발 현황과 PR 근거](https://github.com/majung-team/majung/blob/main/docs/development-status.md)를 본다.

## 최신 시연 · 10월 29일

https://github.com/user-attachments/assets/e181fcc1-599f-47e9-ac96-98135dae2f24

링크 참여 → SDK ETA → 준비 완료 → 수동 도착 → 탑승 완료를 약 41초로 촬영했다. 로컬 API로 시험용 픽업을 미리 만든 영상이며 실차·실제 휴대전화 시연은 아니다. [촬영 조건과 재현 방법](https://github.com/majung-team/majung/blob/main/docs/pickup-demo.md)

## 제출 자료

[제출 안내](https://github.com/majung-team/majung/blob/main/docs/submission-guide.md) · [제출 점검표](https://github.com/majung-team/majung/blob/main/docs/submission-checklist.md)

현재 APK는 [0.2.14-preview](https://github.com/majung-team/majung-vehicle-app/releases/tag/v0.2.14-preview.20261029)다. 접수양식은 대표자가 수정한 비공개 원본을 사용한다. 추가 테스트는 보류하고 제출 자료를 정리하며, 실차·휴대전화 전체 픽업 시험은 완료로 표시하지 않는다.
