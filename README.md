# 📊 Top30 Insight: 전략적 커리어 분석 대시보드

> **"Data-Driven Intelligence for Multidisciplinary Talents"** > 단순한 채용 매칭을 넘어, 당신의 학술적 배경(UBC Statistics), 기술적 숙련도(AI/Data), 그리고 실무 경험을 다학제적 관점에서 분석하여 대한민국 30대 기업으로의 최적의 경로를 제시합니다.

---

## 🎨 Design & Prototype
본 프로젝트의 UI/UX 설계와 대시보드 와이어프레임은 Figma를 통해 제작되었습니다. 전문가급 피그마 디자인을 확인하려면 아래 링크를 클릭하세요.
- [Figma 디자인 보드 바로가기](https://www.figma.com/make/BaxkgXu9Zo1mTFccKznHMO/Career-Analytics-Dashboard?t=7ZFRtDjMgnm4mX6U-20&fullscreen=1)

---

## 🚀 프로젝트 개요 (Project Overview)
**Top30 Insight**는 고스펙·다학제적 인재를 위한 커리어 전략 플랫폼입니다. 사용자의 복합적인 역량(GPA, 전공 가중치, 인턴십 기간 등)을 정량화하여, **사람인(Saramin) Open API**를 통해 수집된 실시간 공고 중 가장 적합한 'Top 5' 포지션을 선별하고 분석합니다.

---

## ✨ 핵심 기능 (Key Features)

### 1. 다학제적 프로필 엔진 (Holistic Profile Input)
단편적인 스펙 입력을 넘어 인재의 '깊이'를 측정합니다.
* **Academic:** 대학교(UBC 등), 전공(통계학), GPA를 통한 학술적 역량 수집.
* **Tech Matrix:** Python, SQL, R 등 기술 스택별 숙련도 입력 (1~5 레벨).
* **Experience Timeline:** 인턴십 및 대외활동의 개수뿐만 아니라, **각 활동의 수행 기간(개월 수)**을 입력하여 경험의 밀도 측정.
* **Soft Skills:** 커뮤니케이션, 리더십 등 본인의 강점인 상위 5개 소프트 스킬 선택.

### 2. 전략적 Top 5 매칭 시스템
* **동적 필터링:** 국내 30대 대기업 공고 중 사용자 프로필과 가장 유사도가 높은 5개 공고 선별.
* **인터랙티브 슬라이더:** 가로형 카드 슬라이더를 통해 매칭된 기업 리스트를 탐색하고 상세 분석할 공고를 선택.

### 3. 나노 인사이트 대시보드 (Nano-Insight Dashboard)
* **Match Fit Gauge:** 최종 합격 확률을 나타내는 직관적인 게이지 차트.
* **Nano Skill Gap Matrix:** 레이더 차트를 통한 내 역량 vs 타겟 직무 요구 역량 비교.
* **Experience Visualization:** 인턴 및 활동 기간을 타임라인 바 형태로 시각화하여 '경험의 지속성' 증명.
* **Certification ROI Roadmap:** 통계적 근거를 바탕으로 합격 기여도가 높은 자격증 추천.

### 4. 실행 가능한 피드백 (Action Center)
* **Direct Pipeline:** 사람인 상세 공고 및 해당 기업의 공식 채용 홈페이지 다이렉트 링크 제공.
* **AI Resume Injection:** LLM(GPT-4o)을 활용해 해당 직무에 최적화된 자소서용 기술 키워드 및 요약 문장 제안.

---

## 🛠 기술 스택 (Tech Stack)

| 구분 | 기술 / 도구 |
| :--- | :--- |
| **Frontend** | Streamlit (Python-based Web Framework) |
| **Design** | Figma (FinTech/Bloomberg-style Dark Mode) |
| **Data Source** | Saramin Open API |
| **AI/LLM** | OpenAI API (GPT-4o) |
| **Analysis** | Python (Pandas, NumPy, Scikit-learn) |

---

## 📈 분석 로직 및 수식 (Scoring Logic)

본 서비스는 UBC 통계학 전공자 특유의 정밀한 분석력을 로직에 담았습니다.

### 1. 학업 가중치 (Academic Weight)
글로벌 명문대 및 핵심 전공(통계 등)에 가중치를 부여합니다.
$$Score_{Academic} = (GPA \times W_{GPA}) + (Univ_{Rank} \times W_{Univ}) + (Major_{Fit} \times W_{Major})$$

### 2. 기간 가중 경험치 (Duration-Weighted Experience)
단순 경험 횟수가 아닌 '경험의 깊이'를 로그 스케일로 적용하여 숙련도를 계산합니다.
$$Score_{Exp} = \sum_{i=1}^{n} (\text{Level}_i \times \log(\text{Duration}_i + 1))$$

### 3. 최종 매칭 유사도 (Final Fit Score)
사용자 역량 벡터와 채용 공고(JD) 벡터 간의 코사인 유사도를 기반으로 최종 점수를 산출합니다.

---

## 🎨 디자인 정체성 (Design Identity)

* **Concept:** "The Bloomberg of Careers" (신뢰감, 정밀함, 데이터 중심)
* **Palette:** * `Background`: Deep Navy (`#0A192F`)
    * `Point`: Cyber Gold (`#FFD700`) - 바나나색의 전문적인 진화
    * `Neutral`: Slate Grey (`#475569`)
* **Layout:** 12컬럼 그리드 시스템, 유리 질감의 글래스모피즘(Glassmorphism) 컴포넌트 적용.

---

## 📝 구현 로드맵 (Roadmap)

1.  **Phase 1:** 사람인 API 연동 및 30대 기업 공고 필터링 로직 구현.
2.  **Phase 2:** 다학제적 역량 수치화 및 매칭 알고리즘 고도화.
3.  **Phase 3:** Streamlit 기반 시각화 대시보드 및 AI 피드백 연동.
4.  **Phase 4:** 실제 배포 및 포트폴리오용 분석 리포트 PDF 출력 기능 추가.

---
**Contact:** UBC Statistics & AI Bootcamp 협업팀  
**Figma Link:** [View Design Board](https://www.figma.com/make/BaxkgXu9Zo1mTFccKznHMO/Career-Analytics-Dashboard?t=7ZFRtDjMgnm4mX6U-20&fullscreen=1)
