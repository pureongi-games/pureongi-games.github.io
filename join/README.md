# join/ — 시냇가(Brookleaf) 함께 읽기 초대 페이지

`https://pureongi-games.github.io/join/?j=<초대 값>` 로 열리는 한 장짜리 정적 페이지예요.

- 초대 값: `1.<계획 id>.<yyyymmdd>.<base64url 모임 이름>` (모임 이름은 비어도 돼요)
- 안드로이드: `intent://join?j=…;scheme=sinaetga;package=com.jeongdaehyun.malsseumgarden;…` 로 앱을 열고, 앱이 없으면 Google Play(설치 참조 값에 초대 값 포함)로 가요.
- 초대 값이 없거나 잘못되면 앱 소개와 Google Play 링크만 보여요.
- 서버·쿠키·추적 도구·외부 스크립트가 없어요. 읽은 기록은 각자 휴대폰에만 남아요.
- 계획 id 목록(`PLAN_IDS`)과 계획 이름은 앱 `index.html` 의 `PLANS`·`planNames` 와 같게 맞춰 주세요.
- `icon.png`(한국어)·`icon-en.png`(그 밖의 언어)는 시냇가 앱 아이콘이에요.
- `og.png`(1200×630)은 메신저 링크 미리보기 그림이에요. 설치 참조 값은 `utm_source=together&utm_medium=invite&utm_campaign=<계획 id>&j=<초대 값>` (초대 값이 없으면 `utm_campaign=none`) 이에요.
