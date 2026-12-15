# 핸드드립 레시피 계산기 · Pour-over Recipe Calculator

핸드드립 커피를 내릴 때 원두량, 물 양, 추출 순서를 간단히 계산해 주는 작은 웹 앱입니다.
HTML 파일 하나로 되어 있고, 외부 라이브러리나 빌드 과정 없이 브라우저에서 바로 동작합니다.

A small, single-file web app that calculates coffee dose, water amount, and a pour schedule for pour-over brewing.

## 기능 · Features

- 원두량(기본 15g)과 비율 1:N(12–18, 슬라이더 또는 숫자 입력)으로 총 물 양 계산
- 반대 계산: 목표 물 양을 입력하면 필요한 원두량 계산
- 드리퍼 프리셋: Hario V60, Hario V60 Switch, Kalita Origami (드리퍼별 기본 비율과 추출 순서 예시 적용)
- 뜸 물(원두량의 2배), 누적 저울 목표 무게와 대략적인 시간이 담긴 추출 순서 표
- 예상 음용량: 총 물 양에서 원두가 흡수하는 물(약 원두량 × 2)을 뺀 추정치
- 추출 타이머(시작/일시정지/초기화), 시간에 따라 현재 단계 표시
- 라이트 로스트 물 온도 참고값(92–96°C) 안내
- 모바일 화면 대응, 마지막 입력값을 브라우저(localStorage)에 기억

## 사용법 · How to use

1. 온라인: [https://ju92817-code.github.io/pourover-calculator/](https://ju92817-code.github.io/pourover-calculator/) 를 열거나,
   `index.html` 파일을 내려받아 브라우저에서 직접 열어도 됩니다.
2. 드리퍼를 고르고, 원두량 또는 목표 물 양과 비율을 입력합니다.
3. 결과와 추출 순서를 확인하고, 추출을 시작할 때 타이머를 누릅니다.

## 참고 · Note

개인 취미 프로젝트입니다. 비율, 시간, 온도, 예상 음용량은 모두 일반적인 참고값이며, 원두와 분쇄도, 취향에 따라 달라질 수 있습니다.

## License

MIT
