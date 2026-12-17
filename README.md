# whiparan-studio

휘파란 뮤직 스튜디오 관리자 페이지의 **화면만** 올려 둔 정적 페이지입니다.

- 데이터·인증은 Google Apps Script 웹앱 API를 그대로 씁니다. 이 저장소에는 고객·예약·매출
  데이터가 들어 있지 않습니다(초기 시드 데이터 `seed.js` 는 빌드 단계에서 제외됩니다).
- 로그인 전에는 어떤 데이터도 내려오지 않고 로그인 화면만 표시됩니다.

`mini-apps/whiparan-studio/index.html` 이 원본이고, 이 폴더는
`downloads/whiparan-gas/deploy_pages.py` 로 만들어집니다. 직접 고치지 마세요.
