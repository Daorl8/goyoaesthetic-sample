# STRUCTURE — goyoaesthetic-sample (고요에스테틱 GOYO aesthetic)

> 배포 주소(예정): https://goyoaesthetic-sample.lgt3232.workers.dev/ · 레포 Daorl8/goyoaesthetic-sample(**비공개 · 이름 그대로**) · v0.1.0

## 파일
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(뼈대 sample_base + CSS · JS 인라인) · 「Veil Letter」 | ✅ |
| gy-veil.webp · gy-veil-m.webp | 히어로 사진 PC 860×1531 · 모바일 900×820(616541633 신부 뒷모습) | ✅ |
| gy-room.webp | 소개 사진 880×1100(448342462 관리실) | ✅ |
| gy-c1 · gy-c2 · gy-c3.webp | 관리 띠 3장(스톤 팔 · 데콜테 · 등 관리 · 릴스 캡처 크롭) | ✅ |
| gy-veil2.webp · gy-bouquet.webp | 패키지 사진 800×1000 2장 | ✅ |
| gy-curve.webp | 시작 시기 띠 1169×549(곡선 테이블 그림자 · 장식 alt="") | ✅ |
| gy-pretendard.woff2 | Pretendard 300–700 서브셋(화면 글자 + ASCII · ｜) | ✅ |
| gy-questrial.woff2 | Questrial 400 ASCII(워드마크 · 라벨 · 숫자) | ✅ |
| gy-cormorant-i.woff2 | Cormorant Garamond 이탤릭 400–600 ASCII(섹션 영문 제목 · 시작 시기 숫자 · lnum) | ✅ |
| og-gy.jpg | 공유 이미지 1200×630 | ✅ |
| favicon-gy.png | 아이콘 180×180(짙은 올리브 + 아치 마크) | ✅ |
| wrangler.toml | name = goyoaesthetic-sample | 설정 |
| .assetsignore | 뼈대 assetsignore.txt 그대로 | 설정 |
| CHANGELOG.md · STRUCTURE.md | 문서(배포 제외) | ❌ |
| img/ | 사장님 원본 이미지 · _원문.md (배포 제외) | ❌ |

## 페이지 구조
헤더(sticky 흰 · 워드마크 GOYO + 고요에스테틱 · 메뉴 6 · 카카오채널 / 900 미만 + 섹션 링크 줄) → 히어로(PC 7:5 = 흰 판 「울산 웨딩관리 전문」 · GOYO aesthetic 고요에스테틱 · 드레스보다 먼저 준비하는 드레스라인 · 프리미엄 웨딩케어｜원장 1:1 맞춤 관리 · 네 칸 · 카카오채널 문의 · 전화 · 네이버 플레이스 | 베일 사진 / 모바일 사진 위 · 낮은 높이 축소 · 가로 폰 2열) → #about(종이 · 관리실 사진 | 소개 두 줄 + 경력 · 예약) → #care(흰 · 관리 7항목 2열 + 사진 띠 3) → #package(짙은 올리브 · 패키지 6 + 사진 2) → #timing(세이지 · 10 · 15 · 20주 3칸 + 맺음 줄 + 곡선 사진) → #price(흰 · 웨딩관리체험 99,000원 카드 | 시그니처 5 · 10 · 15 · 20주 「변동」 + 예약금 안내) → #visit(종이 · 주소 · 위치 · 주차 · 요일별 영업시간 · 전화 · 카톡 · 플레이스 · 블로그 | 좌표 지도) → 푸터(짙은 올리브) → 모바일 하단 바(카카오채널 · 전화 · 오시는 길)

## 토큰
종이 #F6F6F6 · 흰 #FFFFFF · 선 #DEDEDE · #C9C9C9 · 먹 #1F1F1F · 본문 #454545 · 회색 #6B6B6B · 올리브 #B0B070(선 · 점) · 올리브 글자 #5E6236 · 세이지 #E6E8DA · 짙은 올리브 #2C3021 · #23271A · 크림 #F2F2EC · 어두운 선 #4A4F3B · 세이지 연두 #C6CBA6 · 모서리 2px · --head PC 73 / 모바일 103 / 가로 폰 61
