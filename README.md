# 📰 AI 뉴스 데일리

> 마지막 업데이트: 2026-12-17

# AI 뉴스 — 2026-12-17

## 🔥 GitHub Trending (Python)

- [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon): 레드팀 작업용 자율 해킹 에이전트임. 정찰부터 침투 테스트까지 여러 단계를 에이전트가 알아서 수행하며, 하루 만에 star 2.6k개가 늘어남.
- [jamwithai/production-agentic-rag-course](https://github.com/jamwithai/production-agentic-rag-course): 프로덕션 수준의 Agentic RAG 시스템을 단계별로 만들어 보는 실습 코스임. 검색, 에이전트 워크플로, 배포까지 실전 구성을 다룸.
- [google-research/timesfm](https://github.com/google-research/timesfm): Google Research가 만든 시계열 예측용 사전학습 foundation model임. 추가 학습 없이 zero-shot으로 다양한 시계열을 예측할 수 있음.
- [commaai/openpilot](https://github.com/commaai/openpilot): 로보틱스용 운영체제를 표방하는 오픈소스 프로젝트임. 300개 이상 차종의 운전자 보조 시스템(ADAS)을 업그레이드해 줌.
- [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows): 공개된 n8n 자동화 워크플로를 대량으로 모아 둔 컬렉션임. AI 에이전트·업무 자동화 템플릿을 검색해서 바로 가져다 쓸 수 있음.

## 📄 Hugging Face Papers

- [지금 중요한 건 무엇인가? 멀티턴 인간-AI 대화에서 attention 불일치 분석](https://huggingface.co/papers/2612.11568)
  LLM 답변 안에서 사용자가 지금 당장 집중하는 부분을 예측하는 게 여전히 어렵다는 걸 분석한 연구임. 예측한 관심 포인트를 답변 앞쪽에 배치하면 대화 턴 수가 줄고 과제 완료율이 올라감.
- [시행착오를 넘어: 신뢰할 수 있는 Omni-Modal 영상 생성으로의 전환](https://huggingface.co/papers/2612.25958)
  PixVerse-Omni를 공개함. 2K 해상도 90초 영상을 네이티브로 생성하는 첫 모델이라고 주장하며, 하나의 backbone으로 텍스트·이미지·멀티모달 레퍼런스 기반 생성과 편집을 모두 처리함.
- [Pull-Push Vector Quantization: 보조 loss 없이 모든 code 학습하기](https://huggingface.co/papers/2612.21769)
  codebook loss와 commitment loss 대신 Gaussian kernel로 reconstruction gradient를 모든 code에 전달하는 VQ 기법임. 죽는 code 없이 VQ tokenizer 학습이 좋아지고 autoregressive 이미지 생성 품질도 올라감.
- [과거와 현재의 조화: 상호보완적 On-Policy 증류 기반 스트리밍 영상 이해](https://huggingface.co/papers/2612.26075)
  StreamDuo 제안함. 과거 맥락을 보는 history teacher와 실시간 teacher를 하나의 student로 증류해서, 고정된 메모리 안에서 스트리밍 영상을 이해하도록 함.
- [Cosmos-Latent-Policy: 비디오 foundation model은 latent 공간의 행동 정책 학습자임](https://huggingface.co/papers/2612.23913)
  고정된 video world model 안에 가벼운 latent gateway와 action expert를 붙여서, 영상을 생성하지 않고도 로봇을 제어하는 방식임. 시뮬레이션과 실제 로봇 모두에서 좋은 성능을 냄.

## 🦉 GeekNews

- [Ask HN: AI로 코딩하면서 점점 멍청해지는 걸 어떻게 막을 수 있을까요?](https://news.ycombinator.com/item?id=50906074)
  AI 덕에 생산성이 크게 올랐지만, 그 속도가 당연한 기대치가 되면서 AI 작업 로그를 대충 훑고 넘기게 된다는 주니어 개발자의 고민임. 직접 구현해 보는 시간을 따로 두는 등 역량을 지키는 방법들이 댓글로 공유됨.
- [AI 시대에 WebAssembly를 다시 주목해야 하는 이유](https://sarah.dev/blog/recalculating-how-we-use-webassembly/)
  Wasm 도입의 걸림돌이던 툴체인 설정과 언어 간 연동을 이제 AI가 대신 해 줌. 동시에 AI 에이전트가 생성한 코드를 안전하게 돌릴 가벼운 sandbox로도 Wasm이 주목받는다는 내용임.
- [AI 에이전트를 위한 루프 엔지니어링의 9가지 원칙](https://jonathannen.com/principles-of-loop-engineering/)
  AI가 자율적으로 작업하고 결과를 평가해서 고치는 과정을 반복하게 설계하는 '루프 엔지니어링' 원칙을 정리한 글임. 측정 가능한 목표 설정, 빠른 피드백 등 9가지 원칙을 제시함.
- [풀 리퀘스트를 없애고 장점만 남기기](https://delta.dev/blog/pull-requests-the-good-parts)
  Zed가 만든 AI 코딩 협업 도구 Delta 팀은 오픈소스 저장소를 빼면 몇 달째 PR 없이 협업 중임. PR의 장점인 리뷰와 맥락 공유만 살리고 대기 시간은 없앤 방식을 소개함.
- [CI 속도를 3배 높인 방법](https://glass.ramp.com/news/how-we-made-our-ci-3x-faster)
  Glass 개발팀이 두 달 만에 전체 CI 빌드 시간을 6분에서 1분 50초로 줄인 과정임. 프론트엔드만 바꾸면 약 50초 만에 모든 검사 결과를 받을 수 있게 됨.

---
## 📅 이전 날짜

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
- [2026-10-29](data/2026-10-29.md)