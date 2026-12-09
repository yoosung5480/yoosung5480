<h1 align="center">정유성 · AI Engineer</h1>
<p align="center">PyTorch로 모델을 학습하고, LangGraph와 FastAPI로 LLM 서비스를 개발합니다.</p>
<p align="center"><a href="https://yoosung5480.github.io/portfolio/">포트폴리오</a></p>

## Tech Stack

**Languages**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![C](https://img.shields.io/badge/C-586C83?style=flat-square&logo=c&logoColor=white) ![Java](https://img.shields.io/badge/Java-8B483C?style=flat-square&logo=openjdk&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![SQL](https://img.shields.io/badge/SQL-52677A?style=flat-square)

**Modeling & Serving**  
![PyTorch](https://img.shields.io/badge/PyTorch-B63C27?style=flat-square&logo=pytorch&logoColor=white) ![Hugging Face Transformers](https://img.shields.io/badge/Hugging%20Face%20Transformers-80600C?style=flat-square&logo=huggingface&logoColor=white) ![vLLM](https://img.shields.io/badge/vLLM-374A67?style=flat-square) ![CUDA](https://img.shields.io/badge/CUDA-466900?style=flat-square&logo=nvidia&logoColor=white)

**Backend & Data**  
![FastAPI](https://img.shields.io/badge/FastAPI-087E75?style=flat-square&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-B72C5F?style=flat-square&logo=pydantic&logoColor=white) ![asyncio](https://img.shields.io/badge/asyncio-36658C?style=flat-square&logo=python&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-166B41?style=flat-square&logo=mongodb&logoColor=white)

**Development**  
![Linux](https://img.shields.io/badge/Linux-424B54?style=flat-square&logo=linux&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-1767A2?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-BC402B?style=flat-square&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2368A5?style=flat-square&logo=githubactions&logoColor=white)

## Skills

- **모델 학습과 서빙** — LoRA로 비전 모델을 파인튜닝하고 DDP로 여러 GPU에서 학습합니다. LLM 추론 서버에는 vLLM을 사용합니다.
- **문서 검색과 RAG** — BM25로 키워드를 검색하고, FAISS로 임베딩을 검색합니다. 강의 자료에서 답을 찾기 어려울 때는 웹 검색으로 이어지도록 구성했습니다.
- **LLM 평가** — 직접 만든 정답 데이터로 생성 결과를 검증합니다. 임베딩 유사도와 양방향 NLI로 정보 누락을 확인하고, LLM-as-a-Judge로 답변 후보를 비교합니다.
- **실험 자동화** — LangChain과 LangGraph로 학습 코드 실행, 결과 기록, 오류 수정, 재실행을 연결합니다.

## 대표 프로젝트

### [성현회계법인 · 담보물 배분표 자동화](https://github.com/yoosung5480/collateral-agent)

2주 인턴십 동안 회계사가 쓰던 등기부등본, 저당목록, 감정평가서를 대조해 담보물 배분표를 만드는 프로그램을 개발했습니다. 등기부에서 말소된 권리를 걸러내고, 저당목록에 적힌 기계를 감정평가서에서 찾아 평가액을 연결했습니다. 샘플 한 건에서 엑셀을 완성하기까지 268초가 걸렸습니다.

### [HAI · 딥페이크 탐지](https://github.com/yoosung5480/HAI_deepfake_detect)

학습 데이터 구성부터 모델 훈련, 대회 제출용 추론 코드까지 혼자 맡았습니다. 학습 중 일부 배치에서 실제 사진이 한 장도 뽑히지 않아 손실을 계산할 수 없는 문제를 찾아 데이터로더를 수정했습니다. 오프라인 본선에서 6위를 기록했습니다.

### [AutoFineTuner](https://github.com/yoosung5480/AutoFineTuner)

모델 학습 코드를 작성하고 실행 결과를 읽어 다음 실험을 정하는 도구입니다. 실패한 단계의 코드와 오류 기록을 남겨 그 단계부터 다시 실행하게 만들었습니다. Kaggle Titanic에서 첫 실행 점수 0.72727을 반복 실험으로 0.78947까지 올렸고, 2025 오픈소스 개발자대회에서 동상을 받았습니다.

### [UnderTone](https://github.com/yoosung5480/undertone)

지난 대화에서 상대가 했던 말을 찾아 답장을 추천하는 팀 프로젝트입니다. 추천 문장이 정답과 비슷하게 들려도 중요한 사실을 빠뜨리는 경우가 있어, 평가용 대화 6건에서 확인할 항목 12개를 정리했습니다. 두 문장이 서로의 내용을 뒷받침하는지 양방향으로 검사해 정보 누락을 확인했습니다.

### [SpeakNote](https://github.com/2025-Speacknote/speak_note)

강의를 들으며 교수님의 설명을 해당 슬라이드의 주석으로 볼 수 있는 서비스입니다. 3인 팀에서 강의 자료 검색과 FastAPI 서버를 맡았습니다. 후속 실험에서 외부 API 호출을 비동기로 바꿔, 1초 간격으로 보낸 요청 10건이 모두 끝나는 시간을 105.72초에서 17.71초로 줄였습니다.
