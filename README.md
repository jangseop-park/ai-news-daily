# 📰 AI 뉴스 데일리

> 마지막 업데이트: 2026-12-18

# AI 뉴스 — 2026-12-18

## 🔥 GitHub Trending (Python)

- [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills): Google이 공식 공개한 Gemini API·SDK용 agent skill 모음임. 모델 호출이나 에이전트 연동 방법을 코딩 에이전트가 바로 참고할 수 있게 정리됨.
- [hindsightai/hindsight](https://github.com/hindsightai/hindsight): 경험에서 학습하는 AI 에이전트용 메모리 시스템임. 과거 대화와 작업 기록을 쌓아 두고 다음 행동에 반영하며, 이번 주에만 star 7.9k개가 늘어남.
- [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent): Nous Research의 오픈소스 에이전트로, 사용자와 함께 성장한다는 컨셉임. 사용할수록 skill과 기억이 쌓이는 개인 비서형 구조임.
- [Wan-Video/Wan2.1](https://github.com/Wan-Video/Wan2.1): 오픈소스 대규모 영상 생성 모델 Wan 시리즈의 2.1 버전임. 텍스트·이미지로 영상을 만들 수 있으며, 후속 버전인 Wan2.2도 함께 트렌딩 중임.
- [apache/superset](https://github.com/apache/superset): Apache의 오픈소스 데이터 시각화·탐색 플랫폼임. SQL로 데이터를 탐색하고 대시보드를 만들 수 있는 BI 도구로, 꾸준히 인기 있음.

## 📄 Hugging Face Papers

- [BOXBOX: 장시간 성능 최적화를 위한 재귀적 harness 자기개선](https://huggingface.co/papers/2611.09218)
  정답이 없는 열린 과제에서 에이전트 harness를 스스로 계속 개선하는 방법임. 기존 오프라인 harness 최적화는 정답 레퍼런스가 필요했는데, BOXBOX는 장시간 실행 중 나온 trajectory와 피드백으로 harness를 재귀적으로 고침.
- [Apriel Agent Preview: 엔터프라이즈 에이전트를 위한 효율적 post-training](https://huggingface.co/papers/2612.25636)
  gemma4-26B-A4B-it를 post-training한 open-weight 엔터프라이즈 에이전트 모델임. 약 12,500 GPU-hour라는 적은 compute로 업무용 에이전트 성능을 끌어올리면서 기본 모델의 범용 능력도 유지함.
- [DeFormer: 4개 stem을 넘어서는 latent 기반 음원 분리](https://huggingface.co/papers/2612.27220)
  음악 믹스를 보컬·드럼 등 4개가 아니라 12개 악기군 stem으로 분리하는 모델임. 소스 간 상호작용을 모델링하고 희소·편향된 라벨에 맞춘 학습법으로 객관·주관 평가 모두 baseline을 넘음.
- [Lorikeet: 파노라마 촬영·인식·편집을 위한 통합 멀티모달 모델](https://huggingface.co/papers/2612.26249)
  파노라마 관련 13개 작업(촬영·인식·편집)을 하나의 멀티모달 모델로 통합함. 스티칭 전 듀얼 어안 이미지와 equirectangular 입력을 모두 받고, 작업별 head 없이 prompt만으로 처리함.
- [RoVeRSI: 배치 데이터 스트림의 노이즈 피드백으로 하는 rolling 검증 재귀적 자기개선](https://huggingface.co/papers/2612.25282)
  에이전트가 노이즈 섞인 사용자 피드백으로 계속 개선되도록, 변경안을 제안한 뒤 이후 과제에서 검증하는 rolling 방식임. held-out 성능이 baseline보다 좋음.

## 🦉 GeekNews

- [AI 시대, 현장 배치 엔지니어(FDE)의 채용 공고가 400% 증가한 이유](https://www.youtube.com/watch?v=Xa6rrKzNTIg)
  고객과 직접 일하며 문제 발견부터 설계·개발·배포까지 책임지는 FDE 채용 공고가 1년 새 400% 늘어남. AI 도입이 결국 현장 맞춤 구현에 달려 있어 이런 역할 수요가 급증했다는 분석임.
- [Opensky - OpenAI Skydive의 오픈소스 대안](https://github.com/saadkamal/opensky)
  macOS·Windows·Linux에서 음성이나 텍스트로 여러 앱을 오가며 컴퓨터를 조작하는 오픈소스 AI 에이전트임. '검색 버튼 가리켜 줘'처럼 말하면 화면을 보고 바로 수행함.
- [메이커의 시간표, 에이전트의 시간표 - AI로 코딩은 빨라졌는데 왜 더 바빠졌을까?](https://franciscotrindade.me/blog/makers-schedule-agents-schedule/)
  Paul Graham의 메이커/매니저 시간표 개념을 확장한 글임. 여러 에이전트가 번갈아 사람의 개입을 요구하면서 하루가 잘게 쪼개지는 '에이전트 시간표' 때문에 코딩은 빨라져도 더 바빠진다고 분석함.
- [문제를 푸는 AI가 놓치는 것 - 어떤 문제를 풀어야 하는가](https://www.fast.ai/posts/2026-12-09-problem-finding/)
  fast.ai 공동창업자 Rachel Thomas의 글임. AI가 주어진 문제 풀이에만 집중하면서, 어떤 문제를 풀지 찾는 과정과 직접 해결하며 얻는 성장·만족감을 놓치게 된다고 지적함.
- [설레지 않는 가중치는 버리세요 - LLM을 미세 조정하는 삭제 튜닝](https://ianbarber.blog/2026/11/18/this-weight-does-not-spark-joy/)
  LLM의 gate 가중치 일부만 0으로 만들고 나머지는 그대로 두는 Deletion Tuning 기법을 소개함. 어떤 가중치를 지울지만 학습하는 방식이라 가볍게 동작을 바꿀 수 있음.

---
## 📅 이전 날짜

- [2026-12-17](data/2026-12-17.md)
- [2026-11-27](data/2026-11-27.md)
- [2026-11-26](data/2026-11-26.md)
- [2026-11-25](data/2026-11-25.md)
- [2026-11-24](data/2026-11-24.md)
- [2026-11-23](data/2026-11-23.md)
- [2026-11-22](data/2026-11-22.md)
- [2026-11-21](data/2026-11-21.md)
- [2026-11-20](data/2026-11-20.md)
- [2026-11-18](data/2026-11-18.md)
- [2026-11-17](data/2026-11-17.md)
- [2026-11-16](data/2026-11-16.md)
- [2026-11-15](data/2026-11-15.md)
- [2026-11-14](data/2026-11-14.md)
- [2026-11-13](data/2026-11-13.md)
- [2026-11-12](data/2026-11-12.md)
- [2026-11-11](data/2026-11-11.md)
- [2026-11-10](data/2026-11-10.md)
- [2026-11-09](data/2026-11-09.md)
- [2026-11-08](data/2026-11-08.md)
- [2026-11-07](data/2026-11-07.md)
- [2026-11-06](data/2026-11-06.md)
- [2026-11-05](data/2026-11-05.md)
- [2026-11-04](data/2026-11-04.md)
- [2026-11-03](data/2026-11-03.md)
- [2026-11-02](data/2026-11-02.md)
- [2026-11-01](data/2026-11-01.md)
- [2026-10-31](data/2026-10-31.md)
- [2026-10-30](data/2026-10-30.md)