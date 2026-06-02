# 🛡️ AI 워터마크 클리너 (AI Watermark Cleaner)

AI 모델(LLM)이 텍스트 생성 시 은밀하게 삽입하는 **보이지 않는 유니코드 워터마크 문자**를 실시간으로 탐지하고 정제해 주는 초경량 웹 도구입니다. 

이 프로젝트는 Cheng Lou의 고속 텍스트 레이아웃 라이브러리인 `pretext`를 활용하여, 대용량 텍스트 입력 시에도 브라우저 리플로우(Reflow) 없이 실시간으로 UI 높이를 정교하게 동기화합니다.

---

## 🚀 주요 기능

* **5가지 숨겨진 워터마크 실시간 탐지**:
    * 제로 너비 문자 (Zero-Width Characters: `U+200B` ~ `U+200F`)
    * 단어 결합자 (Word Joiner: `U+2060` ~ `U+2064`)
    * 변형 선택자 (Variation Selectors: `U+FE00` ~ `U+FE0F`)
    * 양방향 텍스트 제어 문자 (Bidi Control: `U+202A` ~ `U+202E`)
    * 결합 발음 구별 기호 (Combining Diacritical Marks: `U+0300` ~ `U+036F`)
* **원클릭 클리닝**: 가시적인 공백이나 일반 문자는 그대로 유지한 채, 숨겨진 추적용 특수 문자만 완벽하게 제거합니다.
* **`pretext` 기반 레이아웃 최적화**: 캔버스 기반의 초고속 텍스트 높이 계산 엔진을 적용하여, 대량의 텍스트가 들어가거나 브라우저 크기가 바뀔 때 버벅임 없는 부드러운 반응형 UI를 제공합니다.
* **독립형 실행**: Tailwind CSS 등 외부 UI 프레임워크를 사용하지 않고 순수 CSS와 ESM 패키지 로더만으로 작동하여 매우 가볍습니다.

---

## 🛠️ 기술 스택

* **Frontend**: HTML5, Vanilla CSS3 (Pure Style)
* **Core Library**: `@chenglou/pretext` (via esm.sh CDN)
* **Script Module**: ES Modules (`type="module"`)

---

## 📦 시작하기

이 프로젝트는 별도의 빌드 과정이나 `npm install` 설치가 필요 없는 단일 HTML 파일로 구성되어 있습니다.

1. 이 레포지토리의 `index.html` 코드를 다운로드하거나 복사합니다.
2. 브라우저에서 `index.html` 파일을 더블 클릭하여 실행합니다.
3. 왼쪽 입력창에 ChatGPT, Claude 등 AI가 생성한 텍스트를 붙여넣고 결과를 확인하세요.

---

## 💻 코드 구조 예시

`pretext` 라이브러리를 활용해 화면 리플로우 없이 텍스트 높이를 동적으로 맞추는 핵심 로직입니다.

```javascript
import { prepare, layout } from '[https://esm.sh/@chenglou/pretext](https://esm.sh/@chenglou/pretext)';

function adjustHeights() {
    const inputWidth = input.clientWidth - 30;
    const LINE_HEIGHT_PX = 14 * 1.6;

    if (input.value) {
        // 1. 캔버스 기반 텍스트 사전 분석 (pre-wrap 서식 보존)
        const preparedIn = prepare(input.value, '14px "Pretendard"', { whiteSpace: 'pre-wrap' });
        
        // 2. DOM에 직접 그리거나 연산하지 않고 레이아웃 높이 계산 (0.0002ms 소요)
        const layoutIn = layout(preparedIn, inputWidth, LINE_HEIGHT_PX);
        
        // 3. 계산된 정밀한 픽셀 높이를 UI에 즉각 투영
        input.style.height = Math.max(350, layoutIn.height + 30) + 'px';
    }
}
