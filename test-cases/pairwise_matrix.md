# 크로스 브라우징 테스트 매트릭스 — Pairwise(All-Pairs) 적용

## 1. 적용 목적
모든 변수 조합을 전수 테스트할 경우 발생하는 비용을 줄이기 위해 **Pairwise(페어와이즈)** 기법을 적용했습니다.

- **전수 조합 수:** OS(4) × Browser(4) × Viewport(2) = **32개 케이스**
- **압축 후 조합 수:** **8개 핵심 케이스** (테스트 공수 **75% 절감**, 주요 2-Way 조합 커버리지 확보)

---

## 2. 테스트 변수 (Parameters & Values)
| 변수 | 값 (Values) |
| --- | --- |
| **OS** | Windows 11, macOS, Android, iOS |
| **Browser** | Chrome, Safari, Edge, Firefox |
| **Viewport** | Desktop (1920x1080), Mobile (390x844) |

---

## 3. Pairwise 테스트 실행 매트릭스
| Pair ID | OS | Browser | Viewport | 비고 |
| :--- | :--- | :--- | :--- | :--- |
| **PW-01** | Windows 11 | Chrome | Desktop (1920x1080) | 국내 데스크톱 점유율 1위 조합 |
| **PW-02** | Windows 11 | Edge | Desktop (1920x1080) | Windows 기본 브라우저 호환성 |
| **PW-03** | Windows 11 | Firefox | Desktop (1920x1080) | Gecko 렌더링 엔진 검증 |
| **PW-04** | macOS | Safari | Desktop (1920x1080) | WebKit 엔진 및 폰트/레이아웃 검증 |
| **PW-05** | macOS | Chrome | Desktop (1920x1080) | macOS 환경 크로미움 검증 |
| **PW-06** | Android | Chrome | Mobile (390x844) | Android 기본 모바일 환경 |
| **PW-07** | iOS | Safari | Mobile (390x844) | iOS 노치/Safe Area 및 키보드 UI 검증 |
| **PW-08** | Android | Firefox | Mobile (390x844) | 모바일 대체 브라우저 예외 확인 |
