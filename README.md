<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=2F6B4F&fontColor=FFFFFF&height=180&section=header&text=조주영의%20GitHub&fontSize=42"/>
</p>

# 👋 안녕하세요! 금융권 데이터 분석과 AI를 공부하는 조주영입니다.

<div align="center">

**수학 전공, 경제학 부전공.** 옵션 가격결정, 금융 이상거래 탐지, 한국어 악성 댓글 분류 프로젝트를 정리해 두었습니다.

[![Blog](https://img.shields.io/badge/Blog-FF5722?style=for-the-badge&logo=tistory&logoColor=white)](https://jju71.tistory.com/)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=notion&logoColor=white)](https://app.notion.com/p/40704b3d5d7b81a9ad35efc005ca5952)

</div>

---

## 📊 금융공학 · 데이터

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![QuantLib](https://img.shields.io/badge/QuantLib-1F4E79?style=for-the-badge)

</div>

- **옵션 가격결정:** Black-Scholes 폐쇄해, 앤티세틱 몬테카를로, Crank-Nicolson 유한차분, QuantLib 검증
- **데이터 처리:** pandas · NumPy · Jupyter Notebook

---

## 🤖 AI & Machine Learning

<div align="center">

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

</div>

- **시계열 분류:** PyTorch LSTM
- **한국어 분류:** KLUE BERT 미세조정, Hugging Face Transformers
- **평가·시각화:** scikit-learn · Matplotlib

---

## 🛠 Web

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

</div>

---

## 🏆 프로젝트에서 확인한 결과

| 분야 | 내용 |
|------|------|
| 옵션 가격결정 | 폐쇄해와 QuantLib 가격 차이가 표준 케이스에서 $10^{-14}$ 수준 |
| 금융 이상거래 탐지 | 검증 데이터에서 이상 거래 Recall 99.29% |
| 한국어 악성 댓글 분류 | 테스트 F1 0.8020 |

---

## 📂 대표 프로젝트

### 📈 Option_Price
> 무배당 유럽형 옵션을 세 가지 방법으로 가격하고 QuantLib으로 검증한 Python 라이브러리

`Python` `NumPy` `SciPy` `QuantLib` `pytest`

[저장소](https://github.com/JuYoung710/Option_Price)

---

### 🔎 LSTM_FDS
> 출금계좌별 거래 이력을 LSTM으로 학습해 금융 이상거래를 탐지한 프로젝트 (검증 Recall 99.29%)

`Python` `PyTorch` `LSTM` `pandas` `scikit-learn`

[저장소](https://github.com/JuYoung710/LSTM_FDS)

---

### 💬 Transformer_Malicious-comment-detection
> KLUE BERT를 미세조정해 한국어 악성 댓글을 분류한 프로젝트 (테스트 F1 0.8020)

`Python` `KLUE BERT` `Hugging Face` `PyTorch`

[저장소](https://github.com/JuYoung710/Transformer_Malicious-comment-detection)

---

### 🤖 project-workflow-agent
> 여섯 개의 AI 에이전트가 기획부터 배포까지 소프트웨어 개발을 진행하고, 사용자가 주요 단계를 검토·승인하는 서비스 Orbit (개발 에이전트의 코드 생성과 대화 기반 수정 담당)

`Python` `LangGraph` `FastAPI` `React` `SQLite` `Docker`

[저장소](https://github.com/JuYoung710/project-workflow-agent)

---

## 👥 팀 프로젝트

- [project-workflow-agent](https://github.com/JuYoung710/project-workflow-agent): 여섯 개의 AI 에이전트가 기획부터 배포까지 소프트웨어 개발을 진행하고, 사용자가 주요 단계를 검토·승인하는 서비스 Orbit (개발 에이전트의 코드 생성과 대화 기반 수정 담당)
- [routa](https://github.com/JuYoung710/routa): 서울 당일 여행 코스를 추천하는 웹 서비스 (장소 검색, 여행 조건 선택 화면 담당)
- [faceID](https://github.com/JuYoung710/faceID): 웹캠으로 얼굴을 등록하고 전이학습 모델로 실시간 식별하는 과제 (데이터셋 추가, EfficientNet 실험 담당)
- [X_project-main](https://github.com/JuYoung710/X_project-main): React와 Express로 만든 게시판 (댓글 수정·삭제, 버튼 표시, URL 복사 담당)
- [WebRTC-](https://github.com/JuYoung710/WebRTC-): WebRTC 기반 온라인 스터디 룸 (room.js 담당)
- [PE-Mal-Program](https://github.com/JuYoung710/PE-Mal-Program): Windows PE 파일을 정적 분석해 악성 여부와 유형을 분류하는 웹 애플리케이션 (모델 학습 실행)
- [naksang-zero](https://github.com/JuYoung710/naksang-zero): 남는 스마트폰 카메라로 고령자 낙상을 감지하고 보호자에게 알리는 서비스 (기능 테스트·QA 담당)

---

## ✍️ Experience & Education

| | |
|---|---|
| 🎓 **서울여자대학교** | 수학 전공, 경제학 부전공 · 2026년 2월 졸업 |
| 💼 **기업금융 인턴** | 회계 지식으로 기업을 분석·자문하고, 자금 조달용 사업계획서 작성 |
| 📚 **KDT** | 프로그래밍 기초, 웹, AI 모델 학습, LLM, AI 에이전트 |
| 🤝 **금융감독원 금융봉사단** | 초·중학생 금융 기초, 어르신 핀테크 교육 |

---

## 실습

- [practice](https://github.com/JuYoung710/practice): 수업과 개인 실습으로 만든 저장소를 모아 둔 곳

---

<div align="center">

📝 [기술 블로그](https://jju71.tistory.com/) · 📁 [노션 포트폴리오](https://app.notion.com/p/40704b3d5d7b81a9ad35efc005ca5952)

</div>
