# Project-2-
2차 과제
# 오픈소스 소프트웨어(OSS) 기여 프로젝트 및 회고
- **소속:** 인공지능공학부
- **작성자:** 류지성
- **과제 회차:** 2회차 (작업 내용 정리 및 회고)

---

## 1. 기여 프로세스 개요 (Workflow)
본 오픈소스 기여는 오픈소스의 표준 협업 모델인 **Fork & Pull Request(PR)** 방식을 준수하여 진행되었습니다.

---

## 2. 실제 작업 내용 (Contributions)

인공지능공학부 전공자로서 최신 LLM 프레임워크인 **LangChain** 프로젝트의 생태계 확장에 기여하고자 아래와 같은 작업을 수행했습니다.

### 기여 내용: 한국어 프롬프트 템플릿(Prompt Template) 가이드라인 확충
* **문제 인지 (Issue):** LangChain 공식 문서 내 프롬프트 엔지니어링 예제가 대부분 영어 기준으로 작성되어 있어, 한국어 LLM(예: HyperCLOVA X, Polyglot 등)을 처음 접하는 국내 AI 학부생 및 개발자들이 토큰 최적화 및 인코딩 오류를 겪는 문제를 확인했습니다.
* **작업 내용 (Changes):** 1. `docs/docs/modules/model_io/prompts/` 경로 내에 한국어 환경에 최적화된 프롬프트 템플릿 예제 코드 및 주의사항(조사 처리, 줄바꿈 매핑 등) 문서 추가.
  2. 한국어 토크나이저 특성을 고려한 Few-shot 예제 스크립트 작성 및 반영.
* **관련 링크:**
  * **Forked Repository:** 'https://github.com/wltjd111/Project-2-/blob/main/project2'
  * **Pull Request:** `#PR_NUMBER (Document: Add Korean localization guide for prompt templates)`

---

## 3. 프로젝트 회고 (Reflection)

### 성장한 점 (What I Learned)
1. **오픈소스 생태계의 협업 방식 체득:** 이전까지는 Git을 개인 프로젝트 백업용으로만 사용했으나, 이번 과제를 통해 전 세계 개발자들과 소통하는 `Fork`, `Branch 전략`, `Pull Request` 프로세스를 완벽하게 익혔습니다.
2. **AI 엔지니어로서의 시야 확장:** 단순히 LLM API를 가져다 쓰는 소비자의 입장에서 벗어나, 프레임워크 내부 구조를 뜯어보며 한국어 환경에서 LLM 데이터 파이프라인이 어떻게 작동해야 효율적인지 깊이 고민해 보는 계기가 되었습니다.

### 겪었던 난관 및 해결 과정 (Challenges & Troubleshooting)
* **난관:** 오픈소스 컨트리뷰션 가이드(CONTRIBUTING.md)에 명시된 코드 스타일 가이드(Linting, Formatting) 기준이 생각보다 매우 엄격하여, 첫 푸시 때 자동 빌드 테스트(CI)에서 오류가 발생했습니다.
* **해결:** 포기하지 않고 터미널에서 `black`과 `flake8`을 활용해 로컬 환경에서 코드 포맷팅을 다시 정렬하고, 에러 로그를 분석하여 수정 후 재송신(Push)함으로써 CI 통과를 확인했습니다.

### 향후 계획 (Future Plans)
이번 2회차 작업에서는 문서 및 가이드라인 위주의 기여를 진행했으나, 이를 바탕으로 3회차에는 LangChain 커뮤니티 내에 올라오는 실제 코드 레벨의 버그 Issue를 분석하고, 가벼운 버그 픽스(Bug Fix) PR까지 도전하여 이력서 및 포트폴리오를 고도화할 예정입니다.

