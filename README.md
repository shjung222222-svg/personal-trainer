# 나만의 1:1 트레이너 (웹 버전)

인바디 수치를 넣으면 오늘 할 운동·세트·무게를 처방해 주는 **설치 없는 단일 HTML 웹앱**입니다.
피클(Pickle) 앱 없이 휴대폰 브라우저(Safari·Chrome)에서 바로 열 수 있습니다.

- 라이브: https://shjung222222-svg.github.io/grade5-simulator/personal-trainer/
- 코드: `index.html` 한 파일 (빌드 도구·서버·외부 라이브러리 없음)
- 추가 파일: `manifest.webmanifest`, `icons/` — 홈 화면에 추가했을 때 아이콘·전체 화면용

## 데이터는 기기 안에만

입력한 인바디 수치, 운동 기록, 체중, 설정은 전부 그 브라우저의 `localStorage`(`ptw.*` 키)에만 저장됩니다.
서버로 보내지 않고, 계정도 없습니다. 브라우저 데이터를 지우면 기록도 함께 지워집니다.

## 홈 화면에 추가

- **iPhone(Safari)**: 공유 → 홈 화면에 추가
- **Android(Chrome)**: ⋮ 메뉴 → 앱 설치 / 홈 화면에 추가

## 고친 뒤 배포

앱 원본은 피클 미니앱 `personal-trainer-wife/index.html`이고, 이 폴더는 일반 브라우저용으로
자동 변환한 결과입니다(피클 앱 전용 상대 경로 미리듣기 → iTunes 미리듣기 주소, PWA 메타 추가).
원본을 고친 뒤에는 변환 스크립트를 다시 실행하고 이 폴더를 커밋·푸시하면 됩니다.
