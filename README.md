# 스핀노트 (SpinNote) — LP바 QR 주문 · 신청곡 실시간 웹앱

LP바 테이블 QR로 열리는 주문·신청곡 웹앱입니다. Vercel 정적 호스팅 + Supabase REST 폴링으로
손님 · 사장님 · 마스터 화면이 실시간(2~2.5초 폴링)으로 이어져요.

| 화면 | 주소 | 설명 |
|---|---|---|
| 손님 | `/midnight?t=3` (또는 `/?t=3`) | 메뉴 후불 주문 · LP 신청곡 · 지금 도는 판 · 오늘의 선곡표 |
| 사장님 | `/admin` | 주문 접수·정산 · 자동으로 틀기 · 지금 도는 판 · ＋ 새 LP · 메뉴/사진 관리 · QR 카드 · 오류 문의 |
| 마스터 | `/master` | 입점 가게 관리(중복 slug 차단) · KPI 카드 탭 상세 · 사장님 문의함 |

- 데이터: Supabase 프로젝트 `ivihcewzvcqurvmqwgqv` 의 `spinnote_*` 테이블만 사용 (기존 `gongmozip_*`, `meongnyang_*` 무변경)
- 배포: 이 저장소 `main` 푸시 → Vercel 자동 배포 (프레임워크 Other · 빌드 없음)
