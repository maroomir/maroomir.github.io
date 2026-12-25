# maroomir.github.io

maroomir가 직접 만들어 내놓은 앱의 소개, 개인정보 처리방침, 문의처를 모아 둔 사이트입니다. 주소는 https://maroomir.github.io 입니다.

## 페이지

| 주소 | 파일 | 담긴 것 |
|---|---|---|
| `/` | `index.html` | 프로젝트 목록 |
| `/jobping/` | `jobping/index.html` | jobping 소개와 문의처 |
| `/jobping/privacy/` | `jobping/privacy/index.html` | jobping 개인정보 처리방침 |

`jobping/screens/`의 앱 화면은 Google Play에 올리는 스크린샷을 폭 540px로 줄인 것입니다. 스토어 그림을 바꾸면 함께 바꿉니다.

`style.css`는 모든 페이지가 함께 씁니다. `.nojekyll`은 GitHub Pages가 파일을 가공하지 않고 그대로 내보내게 합니다.

## 지키는 것

- **주소를 바꾸지 않습니다.** `/jobping/privacy/`는 jobping 앱 안의 링크와 Google Play Console에 들어 있습니다.
- 빌드 과정이 없습니다. 손으로 쓴 HTML과 CSS뿐이고, `main`에 올리면 그대로 사이트가 됩니다.
- 스크립트, 외부 글꼴, 방문 분석 도구를 넣지 않습니다.
- 처리방침은 앱이 실제로 하는 일과 같아야 합니다. 앱이 자료를 다루는 방식이 바뀌면 처리방침을 먼저 고치고, 시행일과 "바뀐 내역"에 적습니다.

## 프로젝트를 더할 때

1. `<프로젝트>/index.html`을 만듭니다. `jobping/index.html`을 복사해 고치면 됩니다.
2. `style.css`에 프로젝트의 색을 한 줄 더합니다. 어두운 화면의 색도 함께 적습니다.

   ```css
   .newapp {
     --brand: #0a7f5a;
   }
   ```

3. 그 페이지의 `<body>`와 `index.html`의 목록 항목에 같은 이름의 클래스를 붙입니다.

## 미리 보기

주소가 `/`로 시작하므로 파일을 바로 열지 않고 서버로 엽니다.

```sh
python3 -m http.server 8000
```
