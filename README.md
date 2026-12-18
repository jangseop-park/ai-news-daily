# 📰 AI 뉴스 데일리

> 마지막 업데이트: 2026-12-19

# AI 뉴스 — 2026-12-19

## 🔥 GitHub Trending (Python)

- [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai): AI 에이전트(Claude, GPT, Copilot 등)가 150개 이상의 보안 도구를 자율 실행하게 해주는 MCP 서버임. 침투 테스트·버그바운티 자동화용이며 오늘 하루 521스타 받음.
- [BerriAI/litellm](https://github.com/BerriAI/litellm): 100개 이상의 LLM API를 OpenAI 포맷으로 호출하게 해주는 AI 게이트웨이임. Rust 코어 + Python SDK 구조로 비용 추적·가드레일·로드밸런싱 지원함.
- [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading): 홍콩대 HKUDS의 개인용 트레이딩 에이전트임. 자연어로 전략을 설명하면 리서치·백테스트·매매 아이디어 생성을 에이전트가 처리함.
- [langgenius/dify](https://github.com/langgenius/dify): 에이전트 워크플로·RAG 파이프라인을 노코드로 구성하는 오픈소스 LLM 앱 플랫폼임. 클라우드·VPC·셀프호스팅 배포 모두 지원함.
- [NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo): NVIDIA의 Physics-AI 오픈소스 프레임워크임. 물리 시뮬레이션 대체 모델(neural operator, GNN 등) 연구·학습·배포를 지원함.

## 📄 Hugging Face Papers

- [AASIST4: 파운데이션 모델·데이터·벤치마크 전반의 음성 딥페이크 탐지 대규모 연구](https://huggingface.co/papers/2612.23279)
  W2V-BERT 2.0 프론트엔드에 AASIST 그래프 백엔드를 키워 붙인 음성 딥페이크 탐지기임. 40개 넘는 언어, 42개 코퍼스의 2.6만 시간 데이터로 학습함. 15개 공개 벤치마크 통합 EER 4.05%로 기존 최고(16.3%)보다 4배 낮음. 80개 넘는 모델을 비교해 보니 프론트엔드가 성능에 가장 중요했음.
- [ARC-AGI-3D: 3D 시뮬레이션 환경에서 추상적 목표 기반 과제 수행 벤치마크](https://huggingface.co/papers/2612.28817)
  물리 기반 3D 환경 12개 씬, 48개 과제로 에이전트가 추상적 지시만 보고 규칙 발견·계획·기억·돌발 대응을 해내는지 평가함. 고수준 의사결정 트랙과 로봇 관절·그리퍼를 직접 제어하는 Native 트랙으로 나뉨. 사람 20명과 비교한 결과 에이전트와 사람 사이 격차가 큼.
- [FEAL: 에이전트 실험실을 위한 첫 번째 시험](https://huggingface.co/papers/2612.25628)
  실험 장비를 직접 다루는 AI 에이전트가 측정 실패를 알아채고 안전하게 멈출 수 있는지 평가하는 벤치마크임. 실제 측정 기록으로 가상 실험을 만들고, 유익한 측정 선택·오염 데이터 탐지·안전 중단 능력을 봄. 예: 염색이 안 된 빈 현미경 이미지를 보고 세포 0개라고 보고하는지 확인함.
- [OctoPhys: 동시 발생 사건의 직교 분리로 물리적으로 그럴듯한 영상 생성](https://huggingface.co/papers/2612.29445)
  여러 물리 현상이 동시에 일어나는 장면에서 영상 생성 모델이 사건을 뒤섞는 문제(예: 향 연기가 숟가락에서 나옴)를 해결함. 사건 간 간섭을 줄이는 직교성 목표와 사건별 물리 정합성 목표를 함께 씀. VideoPhy2·Physics-IQ 등에서 물리적 타당성이 크게 향상됨.
- [Ageval: 장시간 실행 에이전트를 위한 조합형·내구성 평가 프레임워크](https://huggingface.co/papers/2612.28044)
  몇 시간씩 도는 에이전트 평가용 프레임워크임. 과제 로직·하네스·실행 환경·모델 설정을 플러그인 슬롯으로 분리해 조합 비교가 쉬움. 대화 이력과 환경 상태를 함께 저장해 중단돼도 이어서 실행 가능함.

## 🦉 GeekNews

- [OpenCode 2.6.0, Electron 대신 Rune으로 네이티브 데스크톱·웹 UI 구현](https://opencode.ai/changelog/v2.6.0)
  오픈소스 코딩 에이전트 OpenCode가 Electron+SolidJS UI를 Rust와 Rune으로 다시 만듦. 데스크톱 앱 실행 시 Chromium을 띄우지 않아 가볍고 빨라짐.
- [초기 스타트업은 언제부터 광고비를 써야 할까?](https://gtm.stage2.capital/p/when-is-the-right-time-to-start-spending)
  HubSpot에서 10년간 유료 광고를 맡았던 Rex Gelb의 조언임. 목표 고객을 정하고 그들이 제품을 계속 쓰는지(리텐션) 확인한 다음에야 광고를 소규모로 시험하라고 권함.
- [Mistral 5 Nano·Flash 공개 - GPU 한 장으로 돌리는 오픈 웨이트 모델](https://mistral.ai/news/mistral-5/)
  Mistral이 NVIDIA와 공동 개발한 오픈 웨이트 모델 2종을 프리뷰로 공개함. 둘 다 100만 토큰 컨텍스트와 한국어 포함 다국어를 지원하고 GPU 한 장으로 구동 가능함.
- [Claude Conjectures - AI와 과학자가 함께 세운 생물학 가설 270건 공개](https://www.anthropic.com/conjectures)
  Anthropic이 자사 과학자와 Claude가 함께 세운 생물학 가설 270건을 공개함. 두 달간 수천 개의 Claude 에이전트가 공개 데이터를 분석해 도출했고, 외부 검증 연구에 최대 1억 달러를 지원함.
- [Amazon Chronos-3 - 미래를 자연어로도 설명해주는 시계열 예측 모델](https://huggingface.co/amazon/chronos-3-base)
  매출·서버 부하·전력 소비 같은 시계열 데이터를 추가 학습 없이(zero-shot) 예측하는 파운데이션 모델임. 예측 결과를 자연어로 설명하는 기능이 추가됨.

---
## 📅 이전 날짜

- [2026-12-18](data/2026-12-18.md)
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