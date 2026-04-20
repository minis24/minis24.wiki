# Preliminary Q&A (Technical Focus)
## Global Banking App & Lifestyle Services

---

## 1. Global Banking App Scalability

**Q1.**  
글로벌뱅크앱을 단일 채널 구현에 그치지 않고, 향후 개인/기업 채널로 확장 가능한 구조로 설계하셨다고 이해했는데,  
서비스 기능을 채널과 분리하여 재사용 가능하도록 구성한 아키텍처적 접근 방식과  
확장 시 고려한 기술적 기준에 대해 설명 부탁드립니다.

---

## 2. Lifestyle Service Architecture

**Q2.**  
생활서비스를 채널에 종속되지 않는 구조로 설계하기 위해 서비스 레이어를 별도로 분리하신 것으로 보이는데,  
서비스 모듈 단위 구성 방식과 API 중심의 아키텍처 설계 기준,  
그리고 서비스 재사용성을 확보하기 위한 기술적 고려사항에 대해 설명 부탁드립니다.

---

## 3. Channel–Service Integration

**Q3.**  
글로벌뱅크앱과 생활서비스 간 연계를 위해 표준 API 기반 구조를 적용하신 것으로 보이는데,  
채널 애플리케이션과 서비스 간 인터페이스 설계 방식,  
SDK 또는 WebView 활용 여부, 그리고 채널 개발 영향도를 최소화하기 위한 연계 전략에 대해  
구체적으로 설명 부탁드립니다.

---

## 4. Multi-language & Global UI Handling

**Q4.**  
글로벌 서비스 특성을 고려하여 다국어 및 UI/UX를 구조적으로 분리하여 설계하신 것으로 이해되는데,  
i18n 기반 리소스 관리 방식, 언어별 UI 렌더링 처리 구조,  
그리고 RTL 언어 및 폰트 fallback 등 글로벌 환경에서 발생할 수 있는 UI 이슈를  
어떻게 기술적으로 대응하셨는지 설명 부탁드립니다.

---

## 5. Service Scalability & Operational Stability

**Q5.**  
생활서비스를 지속적으로 확장하는 과정에서 서비스 간 의존성과 장애 전파를 최소화하기 위한 구조가 중요할 것으로 보이는데,  
서비스 모듈화 전략, 장애 격리 방안, 그리고 운영 안정성을 확보하기 위한 기술적 설계 기준에 대해  
설명 부탁드립니다.

---

## Key Technical Themes

- API-driven Architecture
- Service Modularization
- Channel Independence
- i18n-based Design
- Scalability & Stability

---

## Strategy Note

This Q&A is designed to:
- Guide evaluators toward architectural and technical discussions
- Emphasize system scalability and structured design
- Reinforce technical leadership in platform-based service implementation