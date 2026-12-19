# 📰 AI 뉴스 데일리

> 마지막 업데이트: 2026-12-20

# AI 뉴스 — 2026-12-20

## 🔥 GitHub Trending (Python)

- [google/GNM](https://github.com/google/GNM): Google이 공개한 파라메트릭 인체 모델과 인식(perception) 스택 오픈 생태계임. 첫 결과물로 머리 모델 GNM Head를 공개함. 아바타·얼굴 추적·3D 재구성 연구에 바로 쓸 수 있음.
- [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills): Claude Code·Codex·Cursor·Gemini CLI에서 재사용 가능한 AI 에이전트 스킬 3,800여 개 모음임. AAS Core로 로컬 카탈로그 검색 기능도 제공함.
- [openbq-org/OpenBB](https://github.com/openbq-org/OpenBB): 애널리스트·퀀트·AI 에이전트를 위한 오픈 금융 데이터 플랫폼임. 주식·경제 데이터를 한 인터페이스로 불러와 분석할 수 있음.
- [Anil-matcha/open-skydive](https://github.com/Anil-matcha/open-skydive): 음성과 화면 인식을 결합한 오픈소스 Mac 에이전트임. 말로 지시하면 Mac이 직접 조작함. OpenAI Skydive의 오픈소스 대안 성격임.
- [CloakHQ/CloakBrowser](https://github.com/CloakHQ/CloakBrowser): 소스 레벨 fingerprint 패치로 봇 탐지를 우회하는 stealth Chromium임. Playwright를 그대로 대체(drop-in)할 수 있어 스크래핑·에이전트 브라우징에 쓰임.

## 📄 Hugging Face Papers

- [능력 한계에서 학습하기: 정책 기반 과제 합성으로 스스로 개선하는 검색 에이전트](https://huggingface.co/papers/2612.28290)
  35B 파라미터 검색 에이전트가 스스로 만든 질문과 비동기 강화학습으로 로컬 웹 유사 코퍼스에서 학습함. 자기 능력 한계 근처 난이도의 과제를 합성해 long-horizon 검색 정확도를 높이고 벤치마크에서 강한 성능을 보임.
- [체화된 유동 지능 벤치마크 (Flint)](https://huggingface.co/papers/2612.29393)
  낯선 3D 환경에서 1인칭 시각만으로 목표를 추론하고 장치를 조작해 해결하는 능력을 평가하는 Flint 벤치마크(물리 퍼즐 283개)를 제안함. 사전 정보 없이 환경 구조를 파악해야 하며, frontier 모델도 이 능력이 아직 크게 부족함을 보여줌.
- [A²-JEPA: 연속 예측에서 결과 예측으로, JEPA 월드 모델의 행동 동역학 학습](https://huggingface.co/papers/2612.28528)
  action excitation과 action inference를 결합해 JEPA 월드 모델이 행동의 결과를 학습하도록 함. 전문가 시연 범위를 벗어난 목표에서도 goal-conditioned planning 성능이 향상됨.
- [Joint Discrete Diffusion (JoDD)](https://huggingface.co/papers/2612.29437)
  discrete diffusion 언어 모델은 한 스텝에서 토큰을 독립 샘플링해 적은 스텝에서 품질이 급락함. 고정된 backbone에 작은 linear-chain CRF 헤드를 붙여 토큰 간 결합 분포를 정확히 모델링함. low-rank 파라미터화로 오버헤드가 작음.
- [FaithProfile-Bench: LLM 추천 시스템 사용자 프로필의 충실도 평가](https://huggingface.co/papers/2612.28814)
  LLM이 생성한 자연어 사용자 프로필이 실제 이용 기록에 충실한지 평가하는 벤치마크임. 정적·시간적 충실도를 구분하고, 기록 순서를 뒤집어 비교하는 counterfactual 평가기로 시간 관련 오류를 잡아냄.

## 🦉 GeekNews

- [AI 검색의 '새로운' SEO 기법 7가지, 뿌리는 웹보다 오래됐다](https://ahrefs.com/blog/everything-old-in-seo-is-new-again/)
  AI 검색 최적화 원리는 도서관학·인지심리학·정보검색 연구에서 나왔음. Ahrefs가 브랜드 7.5만 개를 분석한 결과 Google AI Overviews 노출과의 상관계수는 웹상 브랜드 언급(0.664)이 백링크(0.218)의 약 3배였음. 한 번의 순위보다 반복 질문 시 등장 비율을 보는 게 유용함.
- [Google, 병렬 에이전트 실행에 최적화한 Gemini Helium 공개](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
  Gemini Hydrogen 최고 점수와 동률이면서 출력 토큰을 40% 넘게 줄인 모델임. 100만 토큰 컨텍스트, 입력 $1.50/출력 $7.50(100만 토큰당). Neon이 계획하고 Helium 25개가 동시에 게임을 테스트해 버그 4개를 고친 데모를 공개함. 환각도 절반 가까이 줄었다고 함.
- [AI 시대에 뛰어난 엔지니어가 되는 법 - 미첼 하시모토는 어떤 코드를 직접 읽을까?](https://www.youtube.com/watch?v=qHrXR1KYVjg)
  Ghostty 개발자 Mitchell Hashimoto는 명세가 명확하고 결과를 독립 검증할 수 있으면 AI 코드를 거의 안 읽고, 핵심 기반(libghostty)은 모든 변경을 검토함. 큰 작업을 100개 넘는 작은 작업으로 쪼개 에이전트 수십 개를 돌림. 신입에겐 OS·네트워크 원리와 에이전트 지휘 연습을 권함.
- [Anthropic이 같은 제품을 직접 만든다면, 스타트업은 어떻게 이길 수 있을까?](https://pivotal.substack.com/p/the-rebel-playbook)
  Windkey 창업자 Abraham Thomas의 글임. 모델 기업은 코딩 도구 성공을 모든 산업에 복제하려 하지만, 현장별 예외·관행 파악이 필요함. 스타트업은 여러 회사 모델을 작업별로 조합하고, 고객 신뢰로 문서화 안 된 업무 절차를 제품에 녹여 선순환을 만들 수 있음.
- [Astigmo - 내 난시에 맞춰 진화시킨 코딩 폰트](https://healeycodes.com/evolving-a-coding-font-for-astigmatism)
  세로 번짐 난시를 모사한 뒤 폰트 465종으로 학습한 신경망이 세 글자 중 가운데를 얼마나 맞히는지로 가독성을 평가함. Claude Opus 5.5가 약 10시간 동안 후보 폰트 243개를 진화시켜 il1I·0Oo 구분이 쉬운 폰트를 만듦.

---
## 📅 이전 날짜

- [2026-12-19](data/2026-12-19.md)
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