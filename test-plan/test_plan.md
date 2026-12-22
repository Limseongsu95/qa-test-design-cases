# 웹 회원가입 및 사용자 인증 기능 — 테스트 계획서 (Test Plan)

## 1. 문서 개요
- **대상 서비스:** 가상의 웹 커머스 플랫폼 (회원가입 / 로그인 / 인증 모듈)
- **문서 목적:** 배포 전 기능·비기능 품질 기준을 정의하고, 제한된 일정 내 효율적인 테스트 범위와 전략을 수립하기 위함
- **작성자:** 임성수 (QA)

---

## 2. 테스트 범위 (Scope)

### In-Scope (테스트 포함)
- 이메일 기반 회원가입 폼 유효성 검증 (필수값, 형식, 길이 경계값)
- 중복 이메일 가입 차단 및 예외 안내 문구 검증
- 비밀번호 정책(길이, 대소문자/숫자/특수문자 조합) 검증
- 주요 OS·브라우저·디바이스 환경별 크로스 브라우징 호환성 (Pairwise 적용)

### Out-of-Scope (테스트 제외)
- 소셜 로그인(OAuth) 외부 제공자 내부 서버 로직
- 대규모 부하/스트레스 성능 테스트 (별도 성능 테스트 단계에서 수행)

---

## 3. 테스트 전략 및 설계 기법
- **동등 분할 (Equivalence Partitioning, EP):** 유효/무효 입력 그룹을 나누어 대표값으로 중복 테스트 최소화
- **경계값 분석 (Boundary Value Analysis, BVA):** 이메일(RFC 5321/5322 기준 최대 320자), 비밀번호 길이 등 결함이 집중되는 경계 조건 집중 검증
- **페어와이즈 (Pairwise / All-Pairs):** OS, 브라우저, 해상도 조합을 직교 배열로 압축하여 최소 케이스로 최대 커버리지 확보

---

## 4. 테스트 환경 (Test Environment)
| 구분 | 환경 |
| --- | --- |
| **OS** | Windows 11, macOS, Android, iOS |
| **Browser** | Chrome (최신), Safari (최신), Edge (최신), Firefox (최신) |
| **Viewport** | Desktop (1920x1080), Mobile (390x844) |
| **Defect Tracking** | Jira (Severity / Priority 기준 관리) |

---

## 5. 진입 및 종료 기준 (Entry / Exit Criteria)

### 진입 기준 (Entry Criteria)
- 개발 환경(QA Staging) 배포 완료 및 Smoke Test 통과
- 테스트 데이터(유효/중복/비정상 계정) 사전 준비 완료

### 종료 기준 (Exit Criteria)
- 계획된 테스트 케이스(TC) **100% 실행 완료**
- **Blocker / Critical** 등급 결함 **0건**
- Major 등급 결함 해결 완료 또는 릴리즈 협의(Known Issue 등록) 완료

---

## 6. 리스크 및 대응 방안 (Risks & Mitigation)
| 리스크 | 영향도 | 대응 방안 |
| --- | --- | --- |
| 외부 이메일 인증 서버 지연 | 중 | 테스트 환경에서 Mock 또는 테스트 전용 수신함 활용 |
| 배포 일정 촉박으로 전수 테스트 불가 | 상 | 우선순위(High/Critical) TC 및 Pairwise 핵심 조합 우선 실행 |
