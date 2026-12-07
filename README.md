# 소화기 QR 점검표 (웹 직결)

소화기 원통에 붙이는 QR 스티커를 **휴대폰 기본 카메라**로 찍으면, 파일 뷰어나 보안 경고 없이
해당 소화기의 점검표가 브라우저에서 바로 열립니다.

- 주소: https://kwak-sketch.github.io/fire-extinguisher-qr/
- 소화기 지정: `?fe=FE-001` (대소문자 무관, `fe-1`/`F001` 같은 축약도 인식)
- 예: https://kwak-sketch.github.io/fire-extinguisher-qr/?fe=FE-001

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 점검 프로그램 전체(단일 파일). jsQR·QR생성 라이브러리 인라인 포함, 외부 통신 없음 |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리 없이 그대로 서빙 |

점검 기록은 그 휴대폰 브라우저의 로컬 저장소(localStorage)에 저장됩니다. 서버로 전송되지 않습니다.

## 배포

GitHub Pages — `main` 브랜치 루트(`/`)를 소스로 사용합니다.
`index.html`을 수정해 푸시하면 1~2분 안에 반영됩니다.
