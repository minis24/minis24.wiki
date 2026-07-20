# 웹 접속 채널 판별 및 채널별 콘텐츠 제공 방안

> **대상 시스템**: 메리츠캐피탈 렌터카 제휴포탈  
> **대상 환경**: 스마트폰·태블릿·PC 브라우저에서 실행되는 웹 애플리케이션  
> **문서 목적**: 접속 단말 채널 판별, 접속 이력 관리 및 채널별 콘텐츠 제공을 위한 구현 방안 검토  
> **작성일**: 2026-07-20

---

## 1. 검토 배경

렌터카 제휴포탈은 다음 세 가지 접속 채널을 지원한다.

- 모바일 웹
- 태블릿 웹
- PC 웹

시스템은 사용자가 어떤 채널을 통해 접속했는지 식별하고 이를 접속 이력에 관리해야 한다. 또한 판별된 채널이나 유입 경로에 따라 서로 다른 메뉴, 안내 문구, 배너 및 업무 콘텐츠를 제공할 수 있어야 한다.

브라우저에서 실행되는 웹 프로젝트이므로 JavaScript를 이용해 접속 환경을 분석할 수 있다. 그러나 웹 표준에는 물리적인 기기 종류를 `MOBILE`, `TABLET`, `PC`로 정확하게 반환하는 단일 API가 없다.

따라서 다음 정보를 조합한 **휴리스틱 방식**으로 채널을 판별하는 것이 현실적이다.

- User-Agent
- User-Agent Client Hints
- 운영체제 및 플랫폼 정보
- Viewport 및 화면 크기
- 터치 지원 여부
- 포인터 정확도 및 Hover 지원 여부
- iPadOS 등 주요 예외 환경

> **핵심 결론**  
> 접속 채널은 여러 브라우저 정보를 조합해 추정할 수 있으나 100% 정확한 판별을 보장할 수는 없다. 따라서 보안이나 권한 판단에는 사용하지 않고, 화면·콘텐츠 분기와 접속 통계 목적으로 사용해야 한다.

---

## 2. 요구사항 해석

요구사항에서 사용하는 “채널”은 다음 세 가지 개념으로 분리하여 정의하는 것이 좋다.

### 2.1 접속 채널

사용자가 어떤 종류의 단말을 통해 접속했는지를 의미한다.

| 코드 | 의미 |
|---|---|
| `MOBILE` | 스마트폰 브라우저 |
| `TABLET` | 태블릿 브라우저 |
| `PC` | 데스크톱·노트북 브라우저 |
| `UNKNOWN` | 정보 부족으로 판별할 수 없는 경우 |

### 2.2 화면 레이아웃

현재 브라우저 Viewport 크기에 따라 실제로 표시할 UI 구조를 의미한다.

| 코드 | 의미 |
|---|---|
| `MOBILE_LAYOUT` | 모바일형 화면 |
| `TABLET_LAYOUT` | 태블릿형 화면 |
| `PC_LAYOUT` | PC형 화면 |

### 2.3 유입 경로

사용자가 어떤 링크나 외부 채널을 통해 시스템에 들어왔는지를 의미한다.

| 코드 예시 | 의미 |
|---|---|
| `DIRECT` | 주소 직접 입력 또는 즐겨찾기 |
| `MERITZ_HOME` | 메리츠캐피탈 홈페이지 |
| `PARTNER_HOME` | 제휴사 홈페이지 |
| `SMS` | 문자메시지 URL |
| `KAKAO` | 카카오톡 URL |
| `EMAIL` | 이메일 URL |
| `QR` | QR 코드 |
| `UNKNOWN` | 유입 경로 확인 불가 |

접속 채널과 유입 경로는 서로 다른 정보이다.

예를 들어 카카오톡 URL을 PC 카카오톡에서 열면 다음과 같이 기록될 수 있다.

```text
접속 채널 : PC
유입 경로 : KAKAO
```

---

## 3. 채널 판별 시 고려사항

### 3.1 User-Agent

`navigator.userAgent`를 이용하면 브라우저가 제공하는 User-Agent 문자열을 확인할 수 있다.

```javascript
const userAgent = navigator.userAgent;
```

User-Agent에는 운영체제, 브라우저 및 일부 단말 정보가 포함될 수 있다. 다음과 같은 문자열 패턴을 활용할 수 있다.

```text
iPhone
iPad
Android
Mobile
Windows
Macintosh
Linux
Chrome OS
```

그러나 User-Agent만으로 채널을 확정하는 방식에는 다음과 같은 한계가 있다.

- 브라우저별 User-Agent 형식이 서로 다르다.
- 브라우저 개인정보 보호 정책에 따라 정보가 축소될 수 있다.
- 사용자가 User-Agent를 변경할 수 있다.
- iPadOS Safari가 데스크톱 형태의 User-Agent를 제공하는 경우가 있다.
- 신규 기기나 브라우저가 추가되면 정규표현식 유지보수가 필요하다.

따라서 User-Agent는 주요 판별 정보로 사용하되, 다른 브라우저 정보와 함께 사용해야 한다.

---

### 3.2 User-Agent Client Hints

Chromium 계열 브라우저에서는 `navigator.userAgentData`를 통해 User-Agent Client Hints 정보를 조회할 수 있다.

```javascript
const uaData = navigator.userAgentData;
```

대표적으로 다음 정보를 사용할 수 있다.

- `mobile`
- `platform`
- `brands`
- `model`
- `platformVersion`

```javascript
async function getClientHintInfo() {
  const uaData = navigator.userAgentData;

  if (!uaData) {
    return null;
  }

  const highEntropyValues = await uaData.getHighEntropyValues([
    "platform",
    "platformVersion",
    "model",
    "architecture",
    "mobile"
  ]);

  return {
    mobile: uaData.mobile,
    platform: uaData.platform,
    brands: uaData.brands,
    model: highEntropyValues.model,
    platformVersion: highEntropyValues.platformVersion,
    architecture: highEntropyValues.architecture
  };
}
```

주의할 점은 다음과 같다.

- 일부 브라우저에서는 지원하지 않는다.
- `mobile` 값만으로 스마트폰과 태블릿을 명확하게 구분할 수 없다.
- 고정보다 보조적인 판별 정보로 사용해야 한다.
- 일부 정보는 HTTPS 환경에서만 제공될 수 있다.

---

### 3.3 Viewport 크기

현재 브라우저에 실제로 표시되는 영역은 다음과 같이 확인할 수 있다.

```javascript
const viewportWidth = window.innerWidth;
const viewportHeight = window.innerHeight;
```

일반적인 반응형 기준값은 다음과 같이 설정할 수 있다.

```text
모바일 레이아웃 : 768px 미만
태블릿 레이아웃 : 768px 이상 1200px 미만
PC 레이아웃     : 1200px 이상
```

다만 Viewport 크기는 **레이아웃 결정에는 적합하지만 물리적 단말 판별에는 부정확**하다.

- PC 브라우저 창을 작게 줄이면 모바일 크기가 될 수 있다.
- 태블릿에서 화면 분할을 사용하면 작은 Viewport가 될 수 있다.
- 대형 폴더블폰은 태블릿에 가까운 크기를 가질 수 있다.
- 화면 회전에 따라 가로·세로 크기가 바뀐다.

따라서 Viewport는 접속 채널 판별보다는 화면 레이아웃 결정에 우선적으로 사용한다.

---

### 3.4 터치 지원 여부

다음 속성으로 현재 단말이 지원하는 최대 동시 터치 지점 수를 확인할 수 있다.

```javascript
const maxTouchPoints = navigator.maxTouchPoints || 0;
const hasTouch = maxTouchPoints > 0;
```

터치 지원은 모바일·태블릿 판별에 도움이 되지만 단독 기준으로 사용할 수 없다.

- 터치스크린 노트북도 터치를 지원한다.
- 태블릿에 키보드와 마우스를 연결할 수 있다.
- 일부 원격 데스크톱 환경에서 값이 다르게 나타날 수 있다.

---

### 3.5 Pointer 및 Hover 정보

CSS Media Query를 JavaScript에서 사용하여 주 입력장치의 특성을 확인할 수 있다.

```javascript
const coarsePointer = window.matchMedia("(pointer: coarse)").matches;
const finePointer = window.matchMedia("(pointer: fine)").matches;
const canHover = window.matchMedia("(hover: hover)").matches;
const anyFinePointer = window.matchMedia("(any-pointer: fine)").matches;
```

일반적인 경향은 다음과 같다.

| 환경 | Pointer | Hover |
|---|---|---|
| 스마트폰 | `coarse` | `none` |
| 태블릿 | `coarse` | `none` |
| 일반 PC | `fine` | `hover` |
| 터치 노트북 | `fine`, `coarse` 혼재 가능 | `hover` 가능 |
| 키보드·마우스 연결 태블릿 | 환경에 따라 혼재 | 환경에 따라 가능 |

Pointer 정보도 보조 판별 요소로 사용하는 것이 적절하다.

---

### 3.6 iPadOS 예외 처리

일부 iPadOS Safari는 데스크톱 웹사이트 호환성을 위해 다음과 같은 값을 제공할 수 있다.

```text
platform = MacIntel
```

따라서 아래 조건을 함께 확인해야 한다.

```javascript
const isIPad =
  /iPad/i.test(navigator.userAgent) ||
  (navigator.platform === "MacIntel" &&
   navigator.maxTouchPoints > 1);
```

이 예외 처리가 없으면 iPad가 Mac PC로 오인될 가능성이 있다.

---

## 4. 권장 판별 원칙

판별 우선순위는 다음과 같이 구성한다.

```mermaid
flowchart TD
    A[브라우저 접속] --> B[브라우저 환경정보 수집]
    B --> C{iPadOS 여부}
    C -->|예| D[TABLET]
    C -->|아니오| E{태블릿 UA 여부}
    E -->|예| D
    E -->|아니오| F{모바일 UA 여부}
    F -->|예| G[MOBILE]
    F -->|아니오| H{터치 및 Viewport 보완 판별}
    H -->|작은 터치 화면| G
    H -->|중간 크기 터치 화면| D
    H -->|그 외| I{데스크톱 OS 여부}
    I -->|예| J[PC]
    I -->|아니오| K[UNKNOWN]
```

권장 기준은 다음과 같다.

1. iPadOS 예외를 가장 먼저 판별한다.
2. 명확한 태블릿 User-Agent를 판별한다.
3. 명확한 모바일 User-Agent를 판별한다.
4. 터치 지원 여부와 Viewport를 이용해 보완한다.
5. 데스크톱 운영체제를 확인한다.
6. 어떤 조건에도 해당하지 않으면 `UNKNOWN`으로 처리한다.

---

## 5. JavaScript 구현 예시

### 5.1 채널 타입 정의

```javascript
export const ACCESS_CHANNEL = Object.freeze({
  MOBILE: "MOBILE",
  TABLET: "TABLET",
  PC: "PC",
  UNKNOWN: "UNKNOWN"
});
```

### 5.2 브라우저 환경정보 수집

```javascript
export function collectBrowserEnvironment() {
  const userAgent = navigator.userAgent || "";
  const platform = navigator.platform || "";
  const maxTouchPoints = navigator.maxTouchPoints || 0;

  return {
    userAgent,
    platform,
    maxTouchPoints,

    viewportWidth: window.innerWidth || 0,
    viewportHeight: window.innerHeight || 0,

    screenWidth: window.screen?.width || 0,
    screenHeight: window.screen?.height || 0,

    coarsePointer: window.matchMedia?.("(pointer: coarse)").matches ?? false,
    finePointer: window.matchMedia?.("(pointer: fine)").matches ?? false,
    canHover: window.matchMedia?.("(hover: hover)").matches ?? false,
    anyFinePointer:
      window.matchMedia?.("(any-pointer: fine)").matches ?? false
  };
}
```

### 5.3 접속 채널 판별

```javascript
import { ACCESS_CHANNEL } from "./accessChannel";
import { collectBrowserEnvironment } from "./browserEnvironment";

/**
 * 브라우저 환경정보를 이용하여 접속 채널을 추정한다.
 *
 * 주의:
 * - 반환값은 물리적 기기를 100% 보장하지 않는다.
 * - 화면/콘텐츠 분기 및 통계 목적으로만 사용한다.
 * - 인증·인가 등 보안 판단에는 사용하지 않는다.
 */
export function detectAccessChannel() {
  try {
    const environment = collectBrowserEnvironment();

    const {
      userAgent,
      platform,
      maxTouchPoints,
      viewportWidth,
      coarsePointer,
      finePointer,
      canHover
    } = environment;

    const ua = userAgent.toLowerCase();

    // iPadOS Safari 데스크톱 UA 예외 처리
    const isIPad =
      /ipad/i.test(userAgent) ||
      (platform === "MacIntel" && maxTouchPoints > 1);

    // Android 환경
    const isAndroid = /android/i.test(userAgent);

    // Android UA에서 Mobile 문자열이 없으면 태블릿일 가능성이 높음
    const isAndroidTablet =
      isAndroid &&
      !/mobile/i.test(userAgent);

    // 주요 태블릿 UA
    const isTabletUserAgent =
      isIPad ||
      isAndroidTablet ||
      /tablet|kindle|silk|playbook/i.test(userAgent);

    // 주요 스마트폰 UA
    const isMobileUserAgent =
      /iphone|ipod|android.*mobile|windows phone|blackberry|opera mini|iemobile/i.test(
        userAgent
      );

    if (isTabletUserAgent) {
      return ACCESS_CHANNEL.TABLET;
    }

    if (isMobileUserAgent) {
      return ACCESS_CHANNEL.MOBILE;
    }

    /*
     * UA에서 명확히 확인되지 않은 경우 보완 판별
     * Viewport 기준값은 프로젝트 UI 정책에 맞게 조정해야 한다.
     */
    if (
      maxTouchPoints > 0 &&
      coarsePointer &&
      viewportWidth > 0 &&
      viewportWidth < 768
    ) {
      return ACCESS_CHANNEL.MOBILE;
    }

    if (
      maxTouchPoints > 0 &&
      viewportWidth >= 768 &&
      viewportWidth < 1200 &&
      (!finePointer || !canHover)
    ) {
      return ACCESS_CHANNEL.TABLET;
    }

    // 일반 데스크톱 운영체제
    if (/windows|macintosh|linux|cros/i.test(ua)) {
      return ACCESS_CHANNEL.PC;
    }

    return ACCESS_CHANNEL.UNKNOWN;
  } catch (error) {
    console.error("접속 채널 판별 중 오류가 발생했습니다.", error);
    return ACCESS_CHANNEL.UNKNOWN;
  }
}
```

---

## 6. 화면 레이아웃 판별

접속 채널과 화면 레이아웃은 분리하여 판별한다.

```javascript
export const LAYOUT_TYPE = Object.freeze({
  MOBILE: "MOBILE_LAYOUT",
  TABLET: "TABLET_LAYOUT",
  PC: "PC_LAYOUT"
});

export function detectLayoutType(viewportWidth = window.innerWidth) {
  if (viewportWidth < 768) {
    return LAYOUT_TYPE.MOBILE;
  }

  if (viewportWidth < 1200) {
    return LAYOUT_TYPE.TABLET;
  }

  return LAYOUT_TYPE.PC;
}
```

화면 크기가 바뀌면 레이아웃 타입을 다시 계산할 수 있다.

```javascript
window.addEventListener("resize", () => {
  const layoutType = detectLayoutType();
  console.log("현재 레이아웃:", layoutType);
});
```

### 접속 채널과 레이아웃 분리 사례

| 사용 환경 | 접속 채널 | 화면 레이아웃 |
|---|---|---|
| PC 브라우저 전체 화면 | `PC` | `PC_LAYOUT` |
| PC 브라우저 창을 작게 축소 | `PC` | `MOBILE_LAYOUT` 또는 `TABLET_LAYOUT` |
| 태블릿 전체 화면 | `TABLET` | `TABLET_LAYOUT` |
| 태블릿 화면 분할 | `TABLET` | `MOBILE_LAYOUT` |
| 대형 스마트폰 가로 모드 | `MOBILE` | `TABLET_LAYOUT` 가능 |

이 구조를 적용하면 접속 통계는 단말 기준으로 유지하면서 실제 화면은 반응형으로 자연스럽게 제공할 수 있다.

---

## 7. React 적용 예시

### 7.1 접속 환경 Hook

```javascript
import { useEffect, useState } from "react";
import { detectAccessChannel } from "./detectAccessChannel";
import { detectLayoutType } from "./detectLayoutType";

export function useAccessEnvironment() {
  const [environment, setEnvironment] = useState(() => ({
    accessChannel: detectAccessChannel(),
    layoutType: detectLayoutType()
  }));

  useEffect(() => {
    const handleResize = () => {
      setEnvironment((previous) => ({
        ...previous,
        layoutType: detectLayoutType()
      }));
    };

    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener("resize", handleResize);
    };
  }, []);

  return environment;
}
```

### 7.2 화면 분기

```jsx
function MainPage() {
  const { accessChannel, layoutType } = useAccessEnvironment();

  if (layoutType === "MOBILE_LAYOUT") {
    return (
      <MobileMainPage accessChannel={accessChannel} />
    );
  }

  if (layoutType === "TABLET_LAYOUT") {
    return (
      <TabletMainPage accessChannel={accessChannel} />
    );
  }

  return (
    <PcMainPage accessChannel={accessChannel} />
  );
}
```

채널별로 화면 전체를 별도 구현하기보다는 공통 컴포넌트를 최대한 재사용하고, 구조 차이가 큰 영역만 분리하는 것이 유지보수 측면에서 유리하다.

---

## 8. 채널별 콘텐츠 제공 방식

### 8.1 콘텐츠 관리 데이터 예시

콘텐츠별 노출 대상 채널을 관리한다.

```json
{
  "contentId": "MAIN_BANNER_001",
  "contentType": "BANNER",
  "title": "렌터카 프로모션 안내",
  "displayChannels": [
    "PC",
    "TABLET"
  ],
  "useYn": "Y",
  "displayStartDateTime": "2026-07-01T00:00:00+09:00",
  "displayEndDateTime": "2026-07-31T23:59:59+09:00"
}
```

모바일 전용 콘텐츠 예시:

```json
{
  "contentId": "MAIN_NOTICE_002",
  "contentType": "NOTICE",
  "title": "모바일 간편 견적 안내",
  "displayChannels": [
    "MOBILE"
  ],
  "useYn": "Y"
}
```

공통 콘텐츠는 모든 채널을 등록하거나 별도의 `ALL` 코드를 사용할 수 있다.

```json
{
  "contentId": "COMMON_NOTICE_001",
  "displayChannels": [
    "ALL"
  ]
}
```

---

### 8.2 API Query Parameter 방식

```http
GET /api/v1/main/contents?channel=MOBILE
```

장점:

- 요청 내용을 확인하기 쉽다.
- API 테스트가 단순하다.
- 캐시 키 구성이 명확하다.

---

### 8.3 HTTP Header 방식

```http
X-Access-Channel: MOBILE
X-Layout-Type: MOBILE_LAYOUT
X-Inflow-Source: KAKAO
```

장점:

- 업무 파라미터와 접속 환경정보를 분리할 수 있다.
- 공통 API Client 또는 Axios Interceptor에서 일괄 처리할 수 있다.

Axios 적용 예시:

```javascript
import axios from "axios";
import { detectAccessChannel } from "./detectAccessChannel";
import { detectLayoutType } from "./detectLayoutType";

export const apiClient = axios.create({
  baseURL: "/api"
});

apiClient.interceptors.request.use((config) => {
  config.headers["X-Access-Channel"] =
    detectAccessChannel();

  config.headers["X-Layout-Type"] =
    detectLayoutType();

  return config;
});
```

---

### 8.4 권장 방식

프로젝트에서는 다음과 같이 구성하는 것이 적절하다.

```text
접속 채널       → 공통 HTTP Header
화면 레이아웃   → 프론트엔드 렌더링 기준
유입 경로       → URL 파라미터 또는 발급 링크 코드
콘텐츠 노출채널 → 서버 콘텐츠 관리정보
```

서버는 클라이언트가 전달한 채널값을 콘텐츠 조회 조건으로 사용할 수 있다. 다만 사용자가 요청값을 변경할 수 있으므로 권한과 보안 판단에는 사용하지 않는다.

---

## 9. 유입 경로 판별

### 9.1 URL 파라미터 방식

유입 링크를 생성할 때 출처 코드를 명시한다.

```text
https://partner.example.com/login
  ?source=KAKAO
  &campaign=CREDIT_CONSENT
  &linkId=ABCD1234
```

JavaScript에서는 다음과 같이 읽을 수 있다.

```javascript
export function getInflowSource() {
  const searchParams =
    new URLSearchParams(window.location.search);

  return {
    source: searchParams.get("source") || "UNKNOWN",
    campaign: searchParams.get("campaign") || null,
    linkId: searchParams.get("linkId") || null
  };
}
```

### 9.2 발급 링크 코드 방식

금융 업무에서는 URL에 업무정보를 직접 노출하기보다 서버에서 링크 식별자를 발급하는 방식이 더 적절하다.

```text
https://partner.example.com/access/ABCD1234
```

서버의 링크 관리정보:

```json
{
  "linkId": "ABCD1234",
  "source": "KAKAO",
  "campaign": "CREDIT_CONSENT",
  "expireDateTime": "2026-07-21T18:00:00+09:00",
  "useYn": "Y"
}
```

### 9.3 `document.referrer`

이전 페이지 주소는 다음과 같이 확인할 수 있다.

```javascript
const referrer = document.referrer;
```

그러나 다음 경우에는 빈 문자열이거나 기대한 값이 제공되지 않을 수 있다.

- 주소 직접 입력
- 즐겨찾기
- 모바일 앱 내부 브라우저
- Referrer Policy 제한
- HTTPS와 외부 도메인 전환
- 브라우저 개인정보 보호 설정

따라서 `document.referrer`는 보조 정보로만 사용하고, 공식 유입 경로는 URL 파라미터나 링크 발급정보를 기준으로 관리한다.

---

## 10. 접속정보 서버 전송

로그인 또는 세션 생성 시 다음과 같은 접속 환경정보를 서버에 전달할 수 있다.

```json
{
  "accessChannel": "TABLET",
  "layoutType": "TABLET_LAYOUT",
  "inflowSource": "KAKAO",
  "userAgent": "Mozilla/5.0 ...",
  "platform": "MacIntel",
  "viewportWidth": 1024,
  "viewportHeight": 1366,
  "screenWidth": 1024,
  "screenHeight": 1366,
  "maxTouchPoints": 5,
  "coarsePointer": true,
  "finePointer": false,
  "canHover": false
}
```

모든 정보를 장기간 저장할 필요는 없다. 운영·통계·장애분석에 필요한 최소 범위만 저장해야 한다.

---

## 11. 접속 이력 테이블 예시

```text
TB_ACCESS_LOG
────────────────────────────────────────────
ACCESS_LOG_ID          접속 이력 ID
USER_ID                사용자 ID
PARTNER_ID             제휴사 ID
ACCESS_CHANNEL         MOBILE / TABLET / PC / UNKNOWN
LAYOUT_TYPE            화면 레이아웃
INFLOW_SOURCE          유입 경로
INFLOW_CAMPAIGN        유입 캠페인
USER_AGENT             User-Agent
PLATFORM               브라우저 플랫폼
VIEWPORT_WIDTH         Viewport 너비
VIEWPORT_HEIGHT        Viewport 높이
SCREEN_WIDTH           화면 너비
SCREEN_HEIGHT          화면 높이
MAX_TOUCH_POINTS       최대 터치 지점
ACCESS_IP              접속 IP
SESSION_ID             세션 식별자
LOGIN_DTM              로그인 일시
LOGOUT_DTM             로그아웃 일시
```

### 저장 권장값

- 사용자 ID
- 제휴사 ID
- 접속 채널
- 유입 경로
- 로그인 일시
- 접속 IP
- 브라우저 User-Agent
- 필요 시 Viewport 크기

### 장기 저장을 신중히 검토할 값

- 상세 기기 모델
- 세부 운영체제 버전
- 화면 해상도와 입력장치를 조합한 기기 지문
- 불필요하게 상세한 브라우저 식별정보

---

## 12. 서버 측 검증

브라우저가 전달한 채널값은 사용자가 변경할 수 있다.

따라서 서버에서도 HTTP 요청의 User-Agent를 분석해 참고값을 만들 수 있다.

```text
클라이언트 판별값 : MOBILE
서버 추정값       : MOBILE
최종 사용값       : MOBILE
```

값이 다른 경우 다음과 같이 기록할 수 있다.

```text
클라이언트 판별값 : TABLET
서버 추정값       : PC
최종 사용값       : TABLET
판별 상태         : MISMATCH
```

서버 분석값도 User-Agent 기반이므로 완전한 정답은 아니다. 따라서 서버 검증은 위·변조 탐지, 통계 품질 개선 및 오류 분석 목적으로 사용한다.

---

## 13. 보안 적용 범위

### 사용 가능한 영역

- 메인 배너 노출
- 메뉴 배치
- 안내 문구 분기
- 모바일 전용 기능 노출
- 화면 컴포넌트 최적화
- 접속 통계
- 채널별 사용성 분석
- 채널별 오류 분석

### 사용하면 안 되는 영역

- 사용자 권한 결정
- 인증 생략 또는 인증 강도 완화
- 접근통제
- 개인정보 노출 여부 결정
- 금융거래 가능 여부 판단
- 중요 API 호출 허용 여부
- 보안 정책 우회

> 접속 채널값은 신뢰할 수 있는 보안 속성이 아니라 브라우저 환경에 따라 추정된 UI·통계용 속성이다.

---

## 14. 예외 및 오판 가능 사례

| 사례 | 예상 문제 | 대응 방안 |
|---|---|---|
| PC 브라우저 창 축소 | 모바일로 오판 가능 | 접속 채널과 레이아웃 분리 |
| 터치 노트북 | 태블릿으로 오판 가능 | OS, Pointer, Hover 정보 조합 |
| iPadOS Safari | Mac PC로 오판 가능 | `MacIntel + maxTouchPoints` 예외 |
| Android 태블릿 | 스마트폰으로 오판 가능 | `Android`이며 `Mobile`이 없는지 확인 |
| 폴더블폰 | 태블릿 크기로 인식 가능 | UA와 Viewport를 함께 사용 |
| 태블릿 키보드·마우스 | PC 입력환경처럼 보일 수 있음 | 단말 채널은 UA 우선, 레이아웃은 Viewport 기준 |
| 개발자도구 모바일 에뮬레이션 | 모바일로 인식 가능 | 개발·테스트 환경으로 간주 |
| User-Agent 위조 | 임의 채널값 가능 | 보안 판단에 사용하지 않음 |
| 앱 내장 브라우저 | UA 형식이 다를 수 있음 | 테스트 케이스와 패턴 지속 보완 |

---

## 15. 테스트 권장 환경

### 15.1 스마트폰

- Android Chrome
- Android Samsung Internet
- iPhone Safari
- iPhone Chrome
- 카카오톡 인앱 브라우저
- 문자메시지 링크 실행

### 15.2 태블릿

- iPad Safari
- iPad Chrome
- Android 태블릿 Chrome
- 태블릿 세로·가로 회전
- 태블릿 화면 분할
- 키보드·마우스 연결 상태

### 15.3 PC

- Windows Chrome
- Windows Edge
- Windows Firefox
- macOS Safari
- macOS Chrome
- 터치스크린 노트북
- 브라우저 창 크기 변경
- 화면 확대·축소

### 15.4 확인 항목

- 채널 판별 결과
- 레이아웃 판별 결과
- 로그인 접속 이력 저장
- API Header 전달
- 채널별 콘텐츠 노출
- 유입 경로 저장
- 화면 회전 및 Resize 처리
- `UNKNOWN` 발생 여부
- 클라이언트·서버 판별값 불일치 여부

---

## 16. 권장 처리 구조

```mermaid
sequenceDiagram
    participant U as 사용자 브라우저
    participant F as React 프론트엔드
    participant A as 업무 API
    participant C as 콘텐츠 관리
    participant L as 접속이력

    U->>F: 제휴포탈 접속
    F->>F: UA·UA-CH·Touch·Viewport·Pointer 수집
    F->>F: 접속 채널 및 레이아웃 판별
    F->>F: URL 또는 링크 ID로 유입 경로 확인
    F->>A: API 요청 + 채널 Header
    A->>L: 접속 채널·유입 경로 저장
    A->>C: 채널별 콘텐츠 조회
    C-->>A: 노출 가능한 콘텐츠 반환
    A-->>F: 채널별 콘텐츠 응답
    F-->>U: 레이아웃 및 콘텐츠 표시
```

---

## 17. 권장 구현안 요약

### 17.1 판별 방식

```text
User-Agent Client Hints
        +
User-Agent
        +
iPadOS 예외 처리
        +
터치 지원 여부
        +
Viewport 크기
        +
Pointer / Hover 정보
        ↓
MOBILE / TABLET / PC / UNKNOWN
```

### 17.2 관리 방식

```text
접속 채널
- MOBILE
- TABLET
- PC
- UNKNOWN

화면 레이아웃
- MOBILE_LAYOUT
- TABLET_LAYOUT
- PC_LAYOUT

유입 경로
- DIRECT
- MERITZ_HOME
- PARTNER_HOME
- SMS
- KAKAO
- EMAIL
- QR
- UNKNOWN
```

### 17.3 시스템 역할

| 구분 | 역할 |
|---|---|
| 프론트엔드 | 브라우저 환경 수집, 채널·레이아웃 판별 |
| API 공통부 | 채널 Header 처리, 세션 및 로그 연계 |
| 콘텐츠 관리 | 콘텐츠별 노출 채널 관리 |
| 접속 이력 | 채널, 유입 경로, 사용자, 접속일시 저장 |
| 서버 보완 | User-Agent 기반 참고 판별 및 불일치 기록 |

---

## 18. 최종 의견

브라우저 JavaScript를 이용하여 모바일·태블릿·PC 접속 채널을 구분하는 것은 가능하다. 다만 기기 종류를 완전하게 식별하는 표준 API는 없으므로 단일 조건이 아닌 복합 판별 방식을 적용해야 한다.

특히 다음 설계 원칙을 권장한다.

1. User-Agent만으로 채널을 확정하지 않는다.
2. iPadOS 예외 처리를 반드시 포함한다.
3. 접속 채널과 화면 레이아웃을 별도로 관리한다.
4. 유입 경로는 URL 파라미터 또는 서버 발급 링크로 관리한다.
5. 채널값은 콘텐츠와 UI 분기에만 사용한다.
6. 인증·인가 및 금융 보안 판단에는 사용하지 않는다.
7. `UNKNOWN` 채널을 허용하고 기본 콘텐츠를 제공한다.
8. 실제 대상 단말과 브라우저 조합으로 통합테스트를 수행한다.
9. 브라우저 정책 변경에 대응할 수 있도록 판별 로직을 공통 모듈화한다.
10. 운영 중 오판 사례를 분석하여 판별 규칙을 보완한다.

---

## 19. 참고자료

- MDN - Navigator: userAgent  
  <https://developer.mozilla.org/en-US/docs/Web/API/Navigator/userAgent>

- MDN - Browser detection using the user agent  
  <https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Browser_detection_using_the_user_agent>

- MDN - Navigator: userAgentData  
  <https://developer.mozilla.org/en-US/docs/Web/API/Navigator/userAgentData>

- MDN - User-Agent Client Hints API  
  <https://developer.mozilla.org/en-US/docs/Web/API/User-Agent_Client_Hints_API>

- MDN - Navigator: maxTouchPoints  
  <https://developer.mozilla.org/en-US/docs/Web/API/Navigator/maxTouchPoints>

- MDN - CSS pointer media feature  
  <https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/%40media/pointer>

- MDN - CSS any-pointer media feature  
  <https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/%40media/any-pointer>

- MDN - Document: referrer  
  <https://developer.mozilla.org/en-US/docs/Web/API/Document/referrer>

---

## 20. 변경 이력

| 버전 | 일자 | 변경 내용 |
|---|---|---|
| 1.0 | 2026-07-20 | 최초 작성 |
