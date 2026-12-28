# 동원축산 동덕이 공식 랜딩페이지 — GitHub Pages 배포 가이드

이 폴더는 그대로 GitHub Pages(무료 웹 호스팅)에 올리면 바로 열리는 정적 웹사이트예요.
서버·프로그램 설치 없이 **파일 업로드만으로** 인터넷 주소가 생깁니다.

```
dongwon_github_pages/
├── index.html              ← 랜딩페이지 본체 (Brand Guide v1.0 테마)
├── README.md               ← 이 안내문
├── .nojekyll               ← (빈 파일) GitHub Pages가 모든 파일을 그대로 서빙하도록 함
└── assets/
    ├── emblem-green.svg / emblem-yellow.svg   ← 동덕이 얼굴 심볼(벡터)
    ├── apple-touch-icon.png / emblem-green-512.png / og-card.jpg
    ├── char_wave · char_front · char_side · char_sit · char_back.png  ← 동덕이 캐릭터
    ├── exp_happy · exp_thumb · exp_tray · exp_box · exp_surprise · exp_sleep.png ← 표정 6종
    ├── brand-package.jpg     ← 공식 크림+초록 띠 라벨 패키징 목업
    ├── p1~p7 제품 사진 7장 · food-* 조리 예시 6장
```

## 3분 배포 순서

> 이미 `CyberWoo-spec/dongwon-dongduck` 저장소에 올라가 GitHub Pages로 공개되어 있어요.
> 아래 순서는 나중에 새 저장소로 다시 배포할 때 참고하세요.

### ① 저장소 만들기
1. https://github.com 접속 → 로그인
2. 오른쪽 위 **+** → **New repository**
3. Repository name에 영문 이름 입력 (예: `dongwon-dongduck`)
4. **Public** 선택 → 맨 아래 **Create repository** 클릭

### ② 파일 올리기
1. 새로 만든 저장소 화면에서 **uploading an existing file** 링크 클릭
   (안 보이면 Add file → Upload files)
2. 이 폴더 안의 파일을 **전체 선택해서 끌어다 놓기**
   - `index.html`, `README.md`, `assets` 폴더
   - `.nojekyll` 은 숨김 파일이라 드래그에 빠질 수 있어요. 빠졌으면: **Add file → Create new file** → 파일 이름에 `.nojekyll` 입력 → 내용은 비운 채 **Commit changes**
3. 아래 **Commit changes** 클릭 (1~2분 걸려요)

### ③ GitHub Pages 켜기
1. 저장소 상단 **Settings** → 왼쪽 메뉴 **Pages**
2. Build and deployment → Source: **Deploy from a branch**
3. Branch: **main** / **/ (root)** 선택 → **Save**
4. 1~2분 뒤 페이지 상단에 주소가 나와요:
   `https://<깃허브 아이디>.github.io/<저장소 이름>/`

## 배포 후 확인할 것
- **휴대폰**에서 주소를 열어 **전화 버튼(`tel:`)**, **문자 버튼(`sms:`)**, **문의 문구 복사** 버튼을 눌러 보세요.
- **이 사이트의 인터넷 주소**: https://cyberwoo-spec.github.io/dongwon-dongduck/
- **카카오톡 공유 미리보기**: `index.html`의 `og:url`, `og:image`가 위 주소로 이미 들어가 있어요. 저장소 이름을 바꾸면 이 두 줄도 새 주소로 바꿔 주세요.
- **수정할 때**: GitHub 저장소에서 `index.html` → 연필 아이콘(Edit) → 고치고 Commit, 또는 파일을 다시 Upload 해 덮어쓰기.
- **폰트**: 본문·제목 모두 jsDelivr CDN의 `Pretendard`를 불러옵니다(인터넷 연결 시 자동 적용, 오프라인은 시스템 폰트로 대체). 제목은 고딕·자간 좁게(Brand Guide v1.0).

## 브랜드 v1.0 규칙 요약
- **공식 명칭**: `동원축산 동덕이` · `DONGWON LIVESTOCK · DONGDEOGI` · 검색/지도명 `동원축산 동덕이 (양산 물금)`
- **슬로건**: “덕분에, 맛있게.” (EN “Delicious, thanks to Duck.” / JP “おかげさまで、美味しく。”)
- **컬러(6:3:1)**: 동덕 그린 `#14532D` · 크림 `#FFF6E5` · 부리 옐로 `#FFC53D` · 스카프 레드 `#D94335`(작은 포인트만) · 차콜 `#222222` · 새싹 그린 `#7FB069` (파란색 금지 — 동원그룹 혼동 방지)
- **로고**: 그림자·그라데이션·테두리·비율 변형·고기 사진 위 직배치 금지(크림 띠/단색 위), 전신 캐릭터와 얼굴 심볼을 나란히 크게 겹치지 않기
- **표현 규칙**: 건강 효능 과장 표현, 원료와 무관한 인증·효능 문구는 사용하지 않습니다.

## 문의 버튼 정보
- 전화: `055-381-5252` (대표전화·납품문의 055-381-5252, 5282 · FAX 055-383-2451)
- 주문·문의 문자: `010-7707-7289` — 견적 폼 제출·문의함·제품 상세·세트 카드·하단 문의 섹션의 문자 버튼(`sms:01077077289`)이 모두 이 번호로 열리고, 문의 내용이 문자 앱에 자동으로 채워집니다.
- 사업자등록번호 248-24-00480 · 대표 김소정 · 경남 양산시 물금읍 오봉로 86
