# 시냇가 성경극장 (Brookleaf Bible Theater) — 앱 회차 목록

- `episodes.json`: 앱이 읽는 회차 목록 (계약: malsseum-garden `dist/v25_성경극장/episodes_schema.md`, schemaVersion 1).
- `<id>/<lang>.mp4`: 언어별 전체 편 (ko 개역한글 · en BSB · es RV1909 · pt Bíblia Livre · zh/zht 和合本). 1080×1920, H.264 + AAC, 12MB 이하.
- `<id>/thumb.jpg`: 글자 없는 공통 썸네일(540×960, 앱 목록용). `thumb.<lang>.jpg`: 언어별 제목이 들어간 썸네일(`thumbs` 필드, 앱이 무시해도 됨).
- 전체 편은 앱 전용입니다. YouTube에는 40~60초 예고편만 올립니다.
- 회차 내리기: 그 회차의 `state` 를 `"hidden"` 으로 바꿉니다.
- Bíblia Livre © Diego Santos, Mario Sérgio e Marco Teles — CC BY 3.0 BR. 그림·소리는 모두 코드로 만들었습니다.
- `youtube.ko/en` 는 YouTube 예고편(40~60초) id 입니다(전체 편 아님).
