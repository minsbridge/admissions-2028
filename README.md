# 2028 대입 자료 찾기

대학별 2028학년도 시행계획과 공식 발표를 검색하고 원문 출처를 확인하는 페이지입니다. 로그인 없이 쓸 수 있습니다.

- 주소: https://admissions-2028.vercel.app/ (Vercel 배포. 이 저장소의 `main`이 바뀌면 자동으로 다시 배포됩니다.)
- 자료: [구글 시트](https://docs.google.com/spreadsheets/d/16TjvrDn_qQrgQm2mJYQ8u_8hqxtmdtErENBRvRBtxTk/edit)의 '자료' 탭. 줄을 추가하거나 고치면 페이지를 새로 열 때 반영됩니다. 방법은 '사용법' 탭에 있습니다.

## 스피카 Spica (`spica/`)

대학 53곳의 3년 합격자 성적, 해마다 바뀐 모집요강, 2028학년도 전형을 학과별로 비교하는 페이지입니다.

- 주소: https://admissions-2028.vercel.app/spica/ (예전 주소 `/cuts/`로 들어와도 이어집니다.)
- 자료: `spica/data.json`(합격자 성적), `spica/chg.json`(바뀐 요강), `spica/plan.json`(2028 전형). 구글 시트와는 연결되어 있지 않습니다.
- 성적은 각 대학이 발표한 입시결과에서 옮겼습니다. 5등급 값은 추정이며 계산 방법과 한계는 페이지 아래에 있습니다. 비영리로만 쓸 수 있습니다.

## 시트를 다른 계정으로 옮길 때

1. 시트에서 파일 > 사본 만들기를 하고, 사본을 '링크가 있는 모든 사용자 보기'로 공유합니다.
2. `index.html`에서 `SHEET_ID`와 `SHEET_GID`를 새 시트 주소의 값으로 바꿉니다. 주소의 `/d/` 뒤가 ID, `gid=` 뒤가 GID입니다.

구글 시트를 읽지 못하면 `index.html` 안에 든 2026-12-23 저장본이 대신 보입니다.

## 출처와 이용 조건

대학 시행계획 자료는 봉일천고 전중수 선생님의 [2028 대입전형 시행계획 요약](https://2023swhs3rd-a11y.github.io/2028plan/)을 항목별로 고쳐 옮긴 것입니다. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ko)에 따라 출처를 밝히고 비영리로만 쓸 수 있습니다. 지원 전에는 반드시 대학의 2028학년도 모집요강을 확인하세요.
