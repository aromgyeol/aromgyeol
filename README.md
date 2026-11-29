# 아롬결 AROM GYEOL — 김아름 원장

창원 상남동 아롬결의 시술 안내 · 포트폴리오 원페이지 사이트입니다.

- 공개 주소: https://aromgyeol.github.io/aromgyeol/
- 구성: `index.html` 한 장 + `assets/` 이미지. 별도 빌드 없이 그대로 올리면 됩니다.

## 폴더

| 경로 | 내용 |
| --- | --- |
| `index.html` | 사이트 전체 (디자인·문구·링크) |
| `assets/profile.jpg` | 김아름 원장 프로필 (히어로·화이트 수트) |
| `assets/director-1.jpg`, `director-2.jpg`, `director-3.jpg` | 김아름 원장 블랙 수트 스튜디오 프로필 3컷 (원장 소개 갤러리, 3:4 / 945×1260) |
| `assets/aromgyeol-logo-cream.png` | 아롬결 로고 락업 · 크림(원장 소개 섹션) |
| `assets/aromgyeol-logo-deep.png` | 아롬결 로고 락업 · 크림 딥(푸터) |
| `assets/aromgyeol-logo.png` | 아롬결 로고 락업 · 크림 배경 보관본 |
| `assets/aromgyeol-mark.png` | 로고 마크(여자 옆얼굴 라인아트) · 헤더·히어로 배지 |
| `assets/og-image.png` | 카톡·SNS 공유 미리보기 이미지 |
| `assets/favicon-32.png`, `assets/apple-touch-icon.png`, `assets/icon-192.png`, `assets/icon-512.png` | 파비콘·앱 아이콘 |
| `assets/sugaring-before.jpg` / `sugaring-after.jpg` | 인중 슈가링 전후 |
| `assets/sugaring-underarm-before.jpg` / `-after.jpg` | 겨드랑이 슈가링 전후 |
| `assets/brow-tattoo-before.jpg` / `-after.jpg` | 눈썹 반영구 전후 |
| `assets/brow-men-before.jpg` / `-after.jpg` | 남성 눈썹 반영구 전후 |
| `assets/brow-wax-before.jpg` / `-after.jpg` | 눈썹 왁싱 전후 |
| `assets/lip-before.jpg` / `-after.jpg` | 입술 반영구 전후 |

## 로고

- 최종 로고(로즈골드 A + 옆얼굴 일러스트 + 모던 고딕체 `아롬결`) 기준으로 자산을 만들었습니다.
- 마크·아이콘은 흰 원 안에, 락업(크림·크림딥)은 각 섹션 배경색 위에 흰 배경을 multiply로 합성해 이음새가 없습니다.
- 원장 소개 락업은 태그라인(`반영구 메이크업 | 슈가링 왁싱 | 에너지 테라피`)을 뺀 3단 구성, OG 이미지에는 태그라인까지 포함합니다.

## 시술 전후 사진 바꾸기 / 추가하기

- 세로 사진은 **4:5**(800×1000), 눈썹처럼 넓은 사진은 **4:1**(1000×250)로 맞추면 카드 프레임과 어긋나지 않습니다.
- `index.html`의 `figure.ba-item` 안 `img`의 `src`만 바꾸면 됩니다.
- 새 카드를 추가할 때는 기존 `article.ba` 하나를 복사해 제목·설명·이미지 경로를 바꾸고, 넓은 사진 카드에는 `ba--wide` 클래스를 붙입니다.
- 고객 얼굴이 나오지 않도록 시술 부위만 담는 크롭을 유지해 주세요.

## 문구·링크

- 전화번호, 운영시간, 가격처럼 확인되지 않은 정보는 일부러 넣지 않았습니다. 확인된 내용만 추가해 주세요.
- 네이버 예약: `https://booking.naver.com/booking/13/bizes/1111899`
- 네이버 지도: `https://map.naver.com/p/entry/place/1501246963`
- 1:1 카카오톡 문의: `https://open.kakao.com/o/syUxveZi`
- 샵 인스타그램: `https://www.instagram.com/eddybeauty_j.luri`
- 슈가링 인스타그램: `https://www.instagram.com/sugar365_changwon/`
- 아카데미 인스타그램: `https://www.instagram.com/eddy_academy_changwon`

## 색상

| 이름 | 값 |
| --- | --- |
| 크림 | `#FAF5F0` |
| 크림 딥 | `#FAECE1` |
| 딥브라운 (글자) | `#3D2E27` |
| 로즈골드 | `#C08D74` / `#A9715A` |
