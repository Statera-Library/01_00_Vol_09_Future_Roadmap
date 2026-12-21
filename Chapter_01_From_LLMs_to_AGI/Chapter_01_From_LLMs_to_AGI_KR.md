**Volume 00.09. Future Roadmap**

# 01. From LLMs to AGI

## 01.00 Current LLM Limitations

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

대규모 언어 모델(Large Language Models, LLMs)은 인공지능(Artificial Intelligence, AI)의 진화 과정에서 가장 중요한 이정표(Milestone) 중 하나를 나타낸다. 대규모 사전 학습(Large-Scale Pretraining), 트랜스포머 아키텍처(Transformer Architecture), 고도화된 최적화 기술(Advanced Optimization Techniques)을 통해 이러한 모델은 언어 이해(Language Understanding), 지식 통합(Knowledge Synthesis), 소프트웨어 생성(Software Generation), 문제 해결(Problem-Solving)에서 놀라운 역량을 입증하였다. 그러나 이러한 성과가 반드시 범용 인공지능(Artificial General Intelligence, AGI)의 실현을 의미하는 것은 아니다.

대부분의 현대 생성형 대규모 언어 모델(Generative LLMs)의 기본적인 작동 원리는 자기회귀적 토큰 예측(Autoregressive Token Prediction)이다. 이러한 모델은 방대한 학습 데이터셋(Training Dataset)에서 통계적 관계(Statistical Relationship)를 학습하고, 후속 토큰(Subsequent Token)의 확률을 추정하여 결과를 생성한다. 이러한 메커니즘(Mechanism)은 정교한 지적 행동(Intellectual Behavior)을 구현할 수 있지만, 정확한 언어적 예측(Linguistic Prediction)이 사실적 이해(Factual Understanding), 인과적 추론(Causal Reasoning), 신뢰성 있는 의사결정(Reliable Decision-Making)을 자동으로 보장하지는 않는다.

대규모 언어 모델의 가장 중요한 한계 중 하나는 환각(Hallucination) 현상이다. 모델은 설득력 있는 언어적 구조(Linguistic Structure)를 유지하면서도 잘못된 정보, 존재하지 않는 참고 자료, 조작된 설명 또는 논리적으로 일관되지 않은 결론을 생성할 수 있다. 기존의 언어 생성 목표(Language Generation Objective)는 사실적 정확성(Factual Correctness)을 명시적으로 보장하지 않기 때문에, 신뢰할 수 있는 지식과 그럴듯하게 조작된 정보(Plausible Fabrication)를 구분하기 위한 추가적인 검증 메커니즘(Verification Mechanism)이 필요하다.

현재의 대규모 언어 모델은 체계적 추론(Systematic Reasoning)에서도 한계를 나타낸다. 고도화된 추론 모델(Advanced Reasoning Models)은 복잡한 수학적, 과학적, 프로그래밍 문제를 해결할 수 있지만, 익숙하지 않은 조건(Unfamiliar Conditions), 장기적인 논리적 의존성(Extended Logical Dependencies), 미묘한 가정의 변화(Changes in Assumptions)가 포함된 문제에서는 성능이 저하될 수 있다. 진정한 범용 지능(General Intelligence)은 익숙한 문제 분포(Problem Distribution)뿐만 아니라 다양한 상황에서도 신뢰성을 유지할 수 있는 추론 능력(Reasoning Capability)을 필요로 한다.

인과적 이해(Causal Understanding)는 또 다른 중요한 과제이다. 대규모 언어 모델은 학습 데이터로부터 상관관계(Correlation), 다양한 관계(Relationship), 인과적 설명(Causal Description)에 관한 광범위한 지식을 획득하지만, 이러한 표현(Representation)이 반드시 신뢰할 수 있는 인과 모델(Causal Model)을 제공하는 것은 아니다. 사건이 발생하는 이유를 이해하고, 개입(Intervention)의 결과를 예측하며, 대안적 결과(Alternative Outcome)를 평가하기 위해서는 통계적 연관성(Statistical Association)과 언어적 표현(Linguistic Representation)을 넘어서는 메커니즘이 필요하다.

충분히 강건한 세계 모델(World Model)의 부재는 범용 지능의 발전을 더욱 제한한다. 언어 모델은 물리적 환경(Physical Environment)과 사회적 환경(Social Environment)에 대한 암묵적 표현(Implicit Representation)을 인코딩할 수 있지만, 이러한 표현은 일관성(Consistency), 시간적 연속성(Temporal Continuity), 예측 정확도(Predictive Accuracy)가 부족할 수 있다. 고도화된 지능 시스템(Intelligent System)은 일관된 환경 상태(Environmental State)를 유지하고, 다양한 행동과 외부 조건에 따라 해당 상태가 어떻게 변화하는지를 예측할 수 있어야 한다.

기억(Memory)은 현대 대규모 언어 모델 아키텍처의 또 다른 근본적인 한계이다. 문맥 창(Context Window)은 대화 기록(Conversation History)과 외부 정보에 대한 일시적인 접근을 제공하며, 모델 파라미터(Model Parameter)는 학습 과정에서 획득한 지식을 인코딩한다. 그러나 어느 메커니즘도 단독으로 장기적인 경험(Long-Term Experience)을 유지하고, 누적 지식(Cumulative Knowledge)을 발전시키며, 지속적인 지적 발전(Continuous Intellectual Development)을 지원하는 데 필요한 영속적이고 적응적이며 구조화된 기억(Structured Memory)을 충분히 제공하지 못한다.

현재 배포된 대부분의 대규모 언어 모델은 지속 학습(Continuous Learning)을 위한 내재적 메커니즘(Native Mechanism)도 부족하다. 일반적인 추론(Inference) 과정에서 모델 파라미터는 변경되지 않기 때문에 새롭게 획득한 경험이 자동으로 영속적인 내부 지식(Durable Internal Knowledge)으로 전환되지 않는다. 검색 시스템(Retrieval System), 미세 조정(Fine-Tuning), 외부 메모리(External Memory)를 통해 이러한 한계를 보완할 수 있지만, 평생 학습(Lifelong Learning)을 실현하기 위해서는 기존에 획득한 역량을 불안정하게 만들지 않으면서 새로운 정보를 통합할 수 있는 아키텍처가 필요하다.

일반화(Generalization)는 대규모 언어 모델에서 범용 인공지능으로 전환하는 과정의 핵심적인 장애물로 남아 있다. 현재의 모델은 뛰어난 전이 학습(Transfer Learning)과 소수 예제 적응(Few-Shot Adaptation) 능력을 보여주지만, 학습된 분포(Learned Distribution)를 벗어나는 익숙하지 않은 환경이나 과제에 직면할 경우 성능이 저하될 수 있다. 범용 지능은 강건한 추상화(Robust Abstraction), 구성적 이해(Compositional Understanding), 기존에 획득한 지식을 근본적으로 다른 문제에 적용할 수 있는 능력을 필요로 한다.

또 다른 한계는 자율적 목표 지향 행동(Autonomous Goal-Directed Behavior)과 관련된다. 기존의 대규모 언어 모델은 장기간에 걸쳐 독립적으로 목표를 유지하기보다는 외부에서 제공되는 지시(External Instruction)에 주로 반응한다. 에이전트형 아키텍처(Agentic Architecture)는 계획 수립(Planning), 도구 활용(Tool Utilization), 작업 실행(Task Execution)을 도입할 수 있지만, 지속적인 자율성(Sustained Autonomy)을 확보하기 위해서는 지속적인 인간의 개입 없이 신뢰성 있는 목표 관리(Goal Management), 환경 모니터링(Environmental Monitoring), 오류 복구(Error Recovery), 변화하는 상황에 대한 적응(Adaptation)이 가능해야 한다.

물리적 접지(Physical Grounding)는 언어 중심 지능(Language-Centered Intelligence)이 직면한 추가적인 과제이다. 텍스트 기반 지식(Textual Knowledge)은 물리적 객체(Physical Object), 공간적 관계(Spatial Relationship), 환경 동역학(Environmental Dynamics)을 설명할 수 있지만, 이러한 설명만으로 정확한 물리적 상호작용(Physical Interaction)을 보장할 수는 없다. 멀티모달 인식(Multimodal Perception), 체화 학습(Embodied Learning), 감각운동 피드백(Sensorimotor Feedback)은 지능 시스템이 환경과의 직접적인 상호작용을 통해 지식을 획득하고 검증할 수 있도록 하는 상호 보완적 메커니즘을 제공한다.

메타인지(Metacognition)와 자기 성찰(Self-Reflection) 역시 현재의 대규모 언어 모델에서 충분한 신뢰성을 확보하지 못하고 있다. 모델은 설명을 생성하고, 이전 답변을 비판적으로 평가하며, 자신의 오류를 수정하려고 시도할 수 있지만, 이러한 행동이 자신의 한계에 대한 정확한 인식(Awareness)을 보장하지는 않는다. 고도화된 지능은 보정된 불확실성 추정(Calibrated Uncertainty Estimation), 지식 격차(Knowledge Gap)의 인식, 독립적 검증(Independent Verification), 필요한 경우 대안적 추론 전략(Alternative Reasoning Strategy)을 선택할 수 있는 능력을 필요로 한다.

컴퓨팅 확장성(Computational Scalability)은 추가적인 제약을 발생시킨다. 모델 크기(Model Size), 학습 데이터(Training Data), 추론 시점 연산량(Inference-Time Computation)을 증가시키면 모델의 역량을 향상시킬 수 있지만, 이러한 개선에는 상당한 컴퓨팅 자원(Computational Resource), 에너지(Energy), 메모리(Memory), 인프라(Infrastructure)가 필요하다. 규모 확장(Scaling)만으로 범용 인공지능에 도달할 수 있다는 사실은 아직 입증되지 않았으며, 이에 따라 아키텍처 혁신(Architectural Innovation), 효율적 학습(Efficient Learning), 통합 인지 메커니즘(Integrated Cognitive Mechanism)이 중요한 연구 방향으로 부상하고 있다.

언어 모델이 더 높은 수준의 자율성(Autonomy)을 획득함에 따라 신뢰성(Reliability), 정렬(Alignment), 안전성(Safety)은 더욱 중요해진다. 복잡한 작업 흐름(Workflow)을 실행할 수 있는 시스템은 일관된 목표를 유지하고, 운영 제약 조건(Operational Constraint)을 준수하며, 조작(Manipulation)에 저항하고, 잠재적으로 유해한 결과(Harmful Consequence)를 인식할 수 있어야 한다. 따라서 범용 지능의 실현은 지적 역량(Intellectual Capability)의 확장뿐만 아니라 신뢰할 수 있는 감독(Oversight) 및 제어(Control) 메커니즘의 개발도 포함한다.

대규모 언어 모델에서 범용 인공지능으로의 전환은 궁극적으로 언어 모델의 독립적인 규모 확장보다는 여러 상호 보완적 기술(Complementary Technology)의 통합을 필요로 할 수 있다. 추론 모델(Reasoning Model), 세계 모델(World Model), 영속적 기억(Persistent Memory), 자율 에이전트(Autonomous Agent), 강화 학습(Reinforcement Learning), 체화 지능(Embodied Intelligence)은 보다 포괄적인 인지 아키텍처(Cognitive Architecture)를 구성할 수 있는 잠재적 요소이다. 이러한 기술의 효과적인 통합은 더욱 일관되게 학습하고, 추론하며, 계획하고, 행동할 수 있는 지능의 구현을 가능하게 할 수 있다.

따라서 현재 대규모 언어 모델의 한계는 범용 인공지능을 향한 미래 로드맵(Future Roadmap)에서 중요한 연구 이정표(Research Milestone)를 정의한다. 이러한 한계를 극복하기 위해서는 언어적 유창성(Linguistic Fluency)을 넘어 현실에 기반한 지식(Grounded Knowledge), 인과적 이해(Causal Understanding), 지속 학습(Continuous Learning), 신뢰성 있는 추론(Reliable Reasoning), 적응적 자율성(Adaptive Autonomy)으로 발전해야 한다. 이러한 역량은 범용 지능으로 발전할 수 있는 잠재적 경로(Pathway)를 나타내지만, 이들의 통합이 범용 인공지능의 실현을 보장하는 것은 아니며, 보편적으로 인정되는 아키텍처적 해결책(Architectural Solution) 역시 아직 확립되지 않았다.

## 01.01 Reasoning Models

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

추론 모델(Reasoning Model)은 대규모 언어 모델(Large Language Models, LLMs)에서 범용 인공지능(Artificial General Intelligence, AGI)으로 전환하는 과정에서 중요한 진화 단계(Evolutionary Stage)를 나타낸다. 기존의 언어 모델이 주로 학습된 통계적 패턴(Statistical Pattern)을 통해 응답을 생성하는 반면, 추론 모델은 점차 복잡해지는 지적 과제(Intellectual Task)를 해결하기 위해 구조화된 문제 해결(Structured Problem-Solving), 중간 추론(Intermediate Inference), 논리적 일관성(Logical Consistency), 숙고형 연산(Deliberate Computation)을 강조한다.

기존의 언어 생성(Language Generation)과 고도화된 추론(Advanced Reasoning)의 근본적인 차이는 답변을 생성하는 데 사용되는 연산 과정(Computational Process)에 있다. 추론 모델은 즉각적으로 응답을 생성하는 대신, 최종 결론을 도출하기 전에 중간 해결책(Intermediate Solution)을 탐색하고, 대안적 해석(Alternative Interpretation)을 평가하며, 복잡한 문제를 분해하고, 불일치(Inconsistency)를 식별하는 데 추가적인 컴퓨팅 자원(Computational Resource)을 할당할 수 있다.

사고 연쇄 추론(Chain-of-Thought Reasoning, CoT)은 언어 모델의 문제 해결 능력(Problem-Solving Capability)을 향상시키는 중요한 접근 방식이다. 모델은 중간 추론 단계(Intermediate Reasoning Step)를 생성함으로써 복잡한 과제를 보다 작고 관리하기 쉬운 연산 단위로 분해할 수 있다. 그러나 생성된 추론 과정 기록(Reasoning Trace)이 반드시 모델의 실제 내부 연산 과정(Internal Computational Process)을 반영하는 것은 아니며, 논리적 타당성(Logical Validity)이나 사실적 정확성(Factual Correctness)을 보장하지도 않는다.

추론 시점 확장(Inference-Time Scaling)은 기존의 모델 확장(Model Scaling)에 상호 보완적인 차원을 도입한다. 추론 모델은 더 많은 파라미터 수(Parameter Count)와 학습 데이터셋(Training Dataset)에만 의존하는 대신, 추론 과정에서 연산량(Computational Effort)을 증가시킬 수 있다. 추가적인 연산은 심층 탐색(Deeper Exploration), 반복적 개선(Iterative Refinement), 후보 생성(Candidate Generation), 해결책 검증(Solution Verification)을 지원하며, 모델 크기를 비례적으로 증가시키지 않고도 성능을 향상시킬 가능성을 제공한다.

탐색 기반 추론(Search-Based Reasoning)은 여러 가능한 해결 경로(Solution Trajectory)를 탐색함으로써 이러한 원리를 확장한다. 사고 트리(Tree-of-Thought, ToT), 사고 그래프(Graph-of-Thought, GoT), 몬테카를로 트리 탐색(Monte Carlo Tree Search, MCTS)과 같은 기술은 지능 시스템(Intelligent System)이 선형적 생성(Linear Generation)에만 의존하지 않고 대안적인 추론 경로(Reasoning Path)를 탐색할 수 있도록 한다. 이러한 접근 방식은 역추적(Backtracking), 중간 평가(Intermediate Evaluation), 더욱 유망한 해결책의 선택을 지원할 수 있다.

강화 학습(Reinforcement Learning, RL)은 추론 능력(Reasoning Capability)의 발전에서 점차 중요한 역할을 수행하고 있다. 모델은 해결책의 정확성(Solution Correctness), 과제 완료(Task Completion), 외부에서 정의된 보상 함수(Reward Function)로부터 도출된 피드백(Feedback)을 활용하여 최적화될 수 있다. 검증 가능한 보상을 활용한 강화 학습(Reinforcement Learning with Verifiable Rewards, RLVR)은 후보 해결책을 객관적인 메커니즘(Objective Mechanism)을 통해 평가할 수 있는 수학(Mathematics), 프로그래밍(Programming), 형식적 추론(Formal Reasoning) 분야에서 특히 중요하다.

과정 감독(Process Supervision)과 결과 감독(Outcome Supervision)은 추론 최적화(Reasoning Optimization)를 위한 상호 보완적인 접근 방식이다. 결과 감독은 최종 답변의 정확성을 평가하는 반면, 과정 감독은 중간 추론 연산(Intermediate Reasoning Operation)을 평가한다. 이러한 접근 방식을 결합하면 해결책의 정확도(Solution Accuracy)와 추론의 신뢰성(Reasoning Reliability)을 모두 향상시킬 수 있다. 그러나 복잡하고 개방형인 지적 과제(Open-Ended Intellectual Task)에 대해 신뢰할 수 있는 감독 신호(Supervision Signal)를 구성하는 것은 여전히 어려운 과제로 남아 있다.

검증 메커니즘(Verification Mechanism)은 확률적 생성(Probabilistic Generation)을 더욱 신뢰할 수 있는 문제 해결 방식으로 전환하는 데 필수적이다. 추론 시스템(Reasoning System)은 수학적 해결기(Mathematical Solver), 코드 실행 환경(Code Execution Environment), 형식 검증 엔진(Formal Verification Engine), 검색 시스템(Retrieval System), 특화된 평가기(Specialized Evaluator)를 통합할 수 있다. 외부 검증(External Verification)은 생성된 결론을 명시적 규칙(Explicit Rule), 경험적 증거(Empirical Evidence), 연산 결과(Computational Result)에 따라 검증할 수 있도록 함으로써 언어적 개연성(Linguistic Plausibility)에 대한 의존도를 감소시킨다.

신경기호 추론(Neuro-Symbolic Reasoning)은 더욱 체계적인 지능(Systematic Intelligence)을 향한 또 다른 잠재적 경로를 제공한다. 신경망(Neural Network)은 유연한 표현 학습(Representation Learning), 패턴 인식(Pattern Recognition), 문맥적 적응(Contextual Adaptation)을 제공하는 반면, 기호 시스템(Symbolic System)은 명시적 규칙(Explicit Rule), 논리적 구조(Logical Structure), 형식적 추론(Formal Inference)을 제공한다. 이러한 상호 보완적 패러다임(Complementary Paradigm)을 통합하면 복잡한 추론 환경에서 구성적 일반화(Compositional Generalization), 해석 가능성(Interpretability), 일관성(Consistency)을 향상시킬 수 있다.

인과적 추론(Causal Reasoning)은 지능적 문제 해결(Intelligent Problem-Solving)을 통계적 연관성(Statistical Association)의 범위를 넘어 확장한다. 고도화된 추론 모델은 상관관계(Correlation)와 인과관계(Causation)를 더욱 정확하게 구분하고, 반사실적 시나리오(Counterfactual Scenario)를 평가하며, 개입(Intervention)의 결과를 예측할 수 있어야 한다. 인과적 표현(Causal Representation)과 학습된 지식(Learned Knowledge)을 통합하면 지능 시스템이 익숙하지 않은 환경 조건에서도 더욱 신뢰할 수 있는 설명을 도출하고 향상된 의사결정(Decision-Making)을 수행할 수 있다.

메타인지적 추론(Metacognitive Reasoning)은 지능 시스템이 자신의 문제 해결 과정을 평가하고 조절하는 능력과 관련된다. 추론 모델은 불확실성(Uncertainty)을 추정하고, 누락된 정보(Missing Information)를 식별하며, 실패한 전략(Unsuccessful Strategy)을 인식하고, 필요한 경우 추가적인 연산 자원을 할당할 수 있다. 그러나 자체 생성 평가(Self-Generated Evaluation)가 기존 추론 과정에 존재하는 동일한 오류를 반복할 수 있기 때문에, 신뢰할 수 있는 메타인지(Metacognition)의 구현은 여전히 해결되지 않은 과제로 남아 있다.

고도화된 추론은 기억(Memory) 및 외부 지식(External Knowledge)과의 효과적인 통합도 필요로 한다. 작업 기억(Working Memory)은 중간 연산(Intermediate Computation)을 지원하고, 일화 기억(Episodic Memory)은 이전 경험을 보존하며, 의미 기억(Semantic Memory)은 재사용 가능한 지식(Reusable Knowledge)을 제공한다. 이러한 메커니즘을 정보 검색(Retrieval) 및 문맥 관리(Contextual Management)와 결합하면 추론 시스템이 장기적인 과제에서 연속성을 유지하고, 관련 정보를 축적하며, 동일한 문제를 반복적으로 해결하는 비효율성을 방지할 수 있다.

추론 모델과 자율 에이전트(Autonomous Agent)의 통합은 지적 문제 해결(Intellectual Problem-Solving)에서 목표 지향적 실행(Goal-Directed Execution)으로 기능적 범위를 확장한다. 추론 능력은 과제 분해(Task Decomposition), 전략적 계획 수립(Strategic Planning), 도구 선택(Tool Selection), 환경 해석(Environmental Interpretation), 오류 복구(Error Recovery)를 지원할 수 있다. 그럼에도 불구하고 작은 추론 오류(Reasoning Error)가 장기간에 걸친 일련의 행동 과정에서 누적될 수 있으므로, 신뢰할 수 있는 자율성(Dependable Autonomy)을 확보하기 위해서는 지속적인 피드백(Continuous Feedback)과 외부 검증(External Validation)이 필요하다.

추론 모델은 상당한 연산적 및 아키텍처적 한계(Computational and Architectural Limitation)에도 직면하고 있다. 추론 시점의 연산량(Inference-Time Computation)을 증가시키면 지연 시간(Latency), 에너지 소비(Energy Consumption), 메모리 요구량(Memory Requirement), 운영 비용(Operational Cost)이 증가할 수 있다. 또한 추가적인 추론 단계가 항상 정확도를 향상시키는 것은 아니며, 오히려 잘못된 가정(Incorrect Assumption)을 강화할 수도 있다. 따라서 추론 깊이(Reasoning Depth), 응답 효율성(Response Efficiency), 전체 시스템 신뢰성(System Reliability) 사이의 균형을 유지하기 위해 적응적 연산 자원 할당(Adaptive Computational Allocation)이 중요하다.

추론 능력의 평가(Evaluation of Reasoning Capability)는 표준화된 벤치마크(Standardized Benchmark)의 성능을 측정하는 것 이상의 접근 방식을 필요로 한다. 의미 있는 평가는 익숙하지 않은 조건에서의 강건성(Robustness), 오도하는 정보(Misleading Information)에 대한 저항성, 논리적 일관성(Logical Consistency), 구성적 일반화(Compositional Generalization), 불확실성 보정(Uncertainty Calibration), 장기적 문제 해결(Long-Horizon Problem-Solving)을 검토해야 한다. 그렇지 않으면 벤치마크 오염(Benchmark Contamination)과 암기된 해결 패턴(Memorized Solution Pattern)이 범용 추론 역량(General Reasoning Competence)에 대한 잘못된 인식을 형성할 수 있다.

추론 모델의 진화(Evolution of Reasoning Models)는 미래 범용 인공지능 아키텍처(AGI Architecture)의 중요한 기반을 형성할 수 있다. 세계 모델(World Model), 영속적 기억(Persistent Memory), 자율 에이전트(Autonomous Agent), 체화 지능(Embodied Intelligence)과의 통합은 학습(Learning), 계획 수립(Planning), 검증(Verification), 적응적 의사결정(Adaptive Decision-Making)을 수행할 수 있는 시스템의 구현을 지원할 수 있다. 그러나 고도화된 추론 능력만으로 범용 지능(General Intelligence)이 확립되는 것은 아니며, 이러한 역량을 통합하기 위한 최적의 아키텍처(Optimal Architecture)는 여전히 해결되지 않은 연구 과제(Open Research Question)로 남아 있다.

## 01.02 World Models

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

세계 모델(World Model)은 대규모 언어 모델(Large Language Models, LLMs)에서 범용 인공지능(Artificial General Intelligence, AGI)으로 전환하는 과정에서 근본적인 아키텍처 개념(Architectural Concept)을 나타낸다. 언어 모델이 주로 언어적 데이터(Linguistic Data)와 멀티모달 데이터(Multimodal Data)를 통해 표현을 학습하는 반면, 세계 모델은 환경의 근본적인 구조(Structure), 동역학(Dynamics), 관계(Relationship)를 포착하는 것을 목표로 한다. 이를 통해 지능 시스템(Intelligent System)은 미래 상태(Future State)를 예측하고, 가능한 행동을 평가하며, 변화하는 상황에 적응할 수 있다.

세계 모델은 외부 환경(External Environment)에 대한 내부 연산적 표현(Internal Computational Representation)으로 이해할 수 있다. 지능 시스템은 관측 정보(Observation)를 개별적으로 분리된 입력으로 처리하는 대신, 객체(Object), 관계(Relationship), 환경 상태(Environmental State), 시간적 전이(Temporal Transition)에 대한 표현을 구성한다. 이러한 표현을 통해 시스템은 가능한 모든 행동을 물리적으로 실행하지 않고도 다양한 조건에서 환경이 어떻게 변화할 것인지를 추정할 수 있다.

언어 모델(Language Model)과 세계 모델(World Model)의 근본적인 차이는 학습 목표(Learning Objective)와 운영 역량(Operational Capability)에 있다. 언어 모델은 일반적으로 후속 토큰 예측(Subsequent Token Prediction)을 최적화하는 반면, 세계 모델은 환경 상태 예측(Environmental State Prediction), 행동 조건부 전이(Action-Conditioned Transition), 동적 일관성(Dynamic Consistency)을 강조한다. 이러한 목표는 상호 배타적(Mutually Exclusive)이지 않으며, 미래의 아키텍처는 언어적 지식(Linguistic Knowledge)과 예측적 환경 표현(Predictive Environmental Representation)을 통합할 수 있다.

잠재 표현 학습(Latent Representation Learning)은 현대 세계 모델의 중요한 기반을 제공한다. 이미지(Image), 비디오(Video), 오디오(Audio), 센서 측정값(Sensor Measurement)을 포함하는 고차원 감각 관측 정보(High-Dimensional Sensory Observation)는 압축된 잠재 표현(Compact Latent Representation)으로 변환될 수 있다. 환경 동역학(Environmental Dynamics)과 관련된 정보를 보존하면서 불필요한 복잡성을 감소시킴으로써, 잠재 표현은 지능 시스템이 연산적으로 효율적인 내부 공간(Computationally Efficient Internal Space)에서 예측(Prediction)과 계획 수립(Planning)을 수행할 수 있도록 한다.

예측 학습(Predictive Learning)은 세계 모델이 이전 관측 정보와 잠재적 행동(Potential Action)을 기반으로 미래 환경 상태(Future Environmental State)를 추정할 수 있도록 한다. 예측 시스템(Predictive System)은 정적 데이터셋(Static Dataset)에서 단순히 패턴을 식별하는 것을 넘어, 시간의 흐름에 따라 관계가 어떻게 변화하는지를 학습한다. 정확한 예측을 위해서는 시간적 의존성(Temporal Dependency), 객체 지속성(Object Persistence), 물리적 상호작용(Physical Interaction), 환경 불확실성(Environmental Uncertainty), 지능형 에이전트(Intelligent Agent)가 수행한 행동의 결과를 포착할 수 있는 표현이 필요하다.

공동 임베딩 예측 아키텍처(Joint Embedding Predictive Architectures, JEPAs)는 감각 관측 정보의 모든 세부 사항을 재구성하지 않고 예측적 표현(Predictive Representation)을 학습하는 유망한 접근 방식이다. 이러한 아키텍처는 추상적 임베딩 공간(Abstract Embedding Space)에서 관측되지 않은 정보 또는 미래 정보에 대한 표현을 예측한다. 이러한 추상화(Abstraction)는 예측하기 어려운 감각적 세부 정보(Sensory Detail)에 컴퓨팅 자원을 할당하는 대신, 의미 있는 환경 구조(Environmental Structure)를 강조함으로써 학습 효율성(Learning Efficiency)을 향상시킬 수 있다.

모델 기반 강화 학습(Model-Based Reinforcement Learning, MBRL)은 세계 모델 개발의 또 다른 중요한 기반을 제공한다. 환경과의 직접적인 상호작용을 통해 주로 정책(Policy)을 학습하는 모델 프리 접근 방식(Model-Free Approach)과 달리, 모델 기반 시스템(Model-Based System)은 환경 동역학에 대한 예측적 표현을 구성한다. 이러한 표현을 통해 에이전트(Agent)는 잠재적 행동을 평가하고, 시뮬레이션된 경험(Simulated Experience)을 생성하며, 비용이 많이 소요되는 물리적 상호작용에 대한 의존도를 감소시키면서 의사결정(Decision-Making) 능력을 향상시킬 수 있다.

드리머(Dreamer)와 같은 아키텍처는 세계 모델이 잠재 공간(Latent Space) 내에서 상상된 궤적(Imagined Trajectory)을 통해 정책 학습(Policy Learning)을 어떻게 지원할 수 있는지를 보여준다. 에이전트는 수집된 경험(Collected Experience)으로부터 환경 동역학을 학습하고, 이후 내부 시뮬레이션(Internal Simulation)을 통해 잠재적 행동을 평가한다. 이러한 접근 방식은 샘플 효율성(Sample Efficiency)을 향상시킬 수 있지만, 부정확한 예측(Inaccurate Prediction)과 누적된 모델링 오류(Accumulated Modeling Error)는 장기적 계획 수립(Long-Horizon Planning)의 신뢰성을 제한할 수 있다.

인과적 세계 모델링(Causal World Modeling)은 환경 변화를 발생시키는 근본적인 메커니즘(Mechanism)을 강조함으로써 예측 지능(Predictive Intelligence)을 통계적 관계(Statistical Relationship)의 범위를 넘어 확장한다. 인과적 세계 모델(Causal World Model)은 관측된 상관관계(Observed Correlation)와 인과적 의존성(Causal Dependency)을 구분하고, 개입(Intervention)의 결과를 추정할 수 있어야 한다. 반사실적 추론(Counterfactual Reasoning)은 지능 시스템이 대안적 결과(Alternative Outcome)를 탐색할 수 있도록 하며, 익숙하지 않은 조건에서 더욱 체계적인 계획 수립과 적응(Adaptation)을 지원한다.

멀티모달 세계 모델(Multimodal World Model)은 이질적인 감각 정보원(Heterogeneous Sensory Source)으로부터 획득한 정보를 통합하여 더욱 포괄적인 환경 표현(Comprehensive Environmental Representation)을 구성한다. 시각적 관측 정보(Visual Observation)는 공간적 정보(Spatial Information)와 의미적 정보(Semantic Information)를 제공하는 반면, 오디오(Audio), 촉각 피드백(Tactile Feedback), 고유수용감각(Proprioception), 기타 센서 측정값은 상호 보완적인 지식(Complementary Knowledge)을 제공한다. 이러한 모달리티(Modality)를 통합하면 개별 관측 정보가 불완전하거나 모호한 상황에서도 환경 이해(Environmental Understanding)를 향상시키고 불확실성을 감소시킬 수 있다.

물리적 세계 모델(Physical World Model)은 체화 지능(Embodied Intelligence)과 자율 로보틱스(Autonomous Robotics)에서 특히 중요하다. 물리적 환경(Physical Environment)에서 작동하는 지능형 에이전트는 공간적 관계(Spatial Relationship), 객체 속성(Object Property), 운동 동역학(Motion Dynamics), 충돌 제약 조건(Collision Constraint), 행동의 결과(Action Consequence)를 이해할 수 있어야 한다. 예측적 표현은 자율 주행(Navigation), 객체 조작(Manipulation), 상호작용(Interaction), 적응형 제어(Adaptive Control)를 지원할 수 있지만, 그 정확성은 실제 환경의 관측 정보(Real-World Observation)를 기준으로 지속적으로 평가되어야 한다.

계층적 세계 모델(Hierarchical World Model)은 여러 공간적 및 시간적 규모(Spatial and Temporal Scale)에 걸쳐 표현을 구성함으로써 환경의 복잡성(Environmental Complexity)을 해결할 수 있다. 하위 수준 표현(Lower-Level Representation)은 즉각적인 감각 변화(Sensory Change)와 물리적 상호작용을 포착하는 반면, 상위 수준 표현(Higher-Level Representation)은 활동(Activity), 목표(Objective), 장기적인 환경 전이(Long-Term Environmental Transition)를 설명한다. 이러한 계층적 구성(Hierarchical Organization)은 확장된 운영 시간 범위(Extended Operational Horizon)에 걸쳐 추상화(Abstraction), 과제 분해(Task Decomposition), 계획 수립(Planning)을 지원할 수 있다.

불확실성 추정(Uncertainty Estimation)은 신뢰할 수 있는 세계 모델링(Reliable World Modeling)을 위한 핵심적인 요구 사항으로 남아 있다. 실제 환경에는 결정론적 예측(Deterministic Prediction)만으로 항상 표현할 수 없는 불완전한 관측 정보(Incomplete Observation), 예측 불가능한 사건(Unpredictable Event), 확률적 과정(Stochastic Process)이 존재한다. 확률적 세계 모델(Probabilistic World Model)은 가능한 미래 상태의 확률 분포(Probability Distribution)를 추정함으로써 지능 시스템이 위험(Risk)을 평가하고, 예측의 한계(Prediction Limitation)를 인식하며, 불확실한 상황에서도 효과적으로 작동할 수 있는 행동을 선택하도록 지원한다.

세계 모델과 추론 모델(Reasoning Model), 자율 에이전트(Autonomous Agent)의 통합은 범용 지능(General Intelligence)을 위한 더욱 포괄적인 기반을 형성할 수 있다. 추론 모델은 목표를 해석하고 논리적 대안(Logical Alternative)을 평가할 수 있는 반면, 세계 모델은 환경적 결과(Environmental Consequence)를 예측한다. 영속적 기억(Persistent Memory)은 이전 경험을 보존하며, 자율 에이전트는 의사결정을 실제 행동으로 전환한다. 이를 통해 인식(Perception), 예측(Prediction), 추론(Reasoning), 행동(Action)이 지속적으로 순환하는 구조(Continuous Cycle)를 형성할 수 있다.

세계 모델은 이러한 잠재력에도 불구하고 연산 확장성(Computational Scalability), 분포 변화(Distribution Shift), 장기 예측 오류(Long-Horizon Prediction Error), 인과적 식별(Causal Identification), 환경 간 일반화(Generalization Across Environments)와 관련된 중요한 과제에 직면하고 있다. 미래의 범용 인공지능 아키텍처(AGI Architecture)는 경험(Experience)과 외부 피드백(External Feedback)을 통해 내부 표현을 지속적으로 갱신할 수 있는 세계 모델을 필요로 할 수 있다. 그러나 세계 모델링만으로 범용 지능의 실현이 보장되는 것은 아니며, 다른 인지 메커니즘(Cognitive Mechanism)과의 최적 통합(Optimal Integration)은 여전히 해결되지 않은 연구 과제(Open Research Question)로 남아 있다.

## 01.03 Autonomous Agents

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

자율 에이전트(Autonomous Agent)는 대규모 언어 모델(Large Language Models, LLMs)에서 범용 인공지능(Artificial General Intelligence, AGI)으로 전환하는 과정에서 핵심적인 진화 단계(Evolutionary Stage)를 나타낸다. 기존의 언어 모델이 주로 외부에서 제공되는 지시(External Instruction)에 반응하는 반면, 자율 에이전트는 추론(Reasoning), 계획 수립(Planning), 기억(Memory), 인식(Perception), 행동(Action) 메커니즘을 통합하여 디지털 환경(Digital Environment) 또는 물리적 환경(Physical Environment)과의 지속적인 상호작용을 통해 정의된 목표(Objective)를 추구한다.

자율 에이전트는 환경 조건(Environmental Condition)을 관측하고, 정보를 해석하며, 적절한 행동을 선택하고, 그 결과를 평가할 수 있는 지능형 연산 시스템(Intelligent Computational System)으로 이해할 수 있다. 에이전트는 개별적으로 분리된 응답을 생성하는 대신 지속적인 피드백 루프(Continuous Feedback Loop)를 통해 작동한다. 이러한 구조에서는 관측 정보(Observation)가 의사결정(Decision-Making)에 영향을 미치고, 의사결정은 행동을 생성하며, 행동의 결과(Action Outcome)는 이후의 행동에 반영된다.

언어 모델(Language Model)과 자율 에이전트(Autonomous Agent)의 근본적인 차이는 지능(Intelligence)과 실행(Execution) 사이의 관계에 있다. 언어 모델은 문맥적 입력(Contextual Input)을 기반으로 정보를 생성하는 반면, 자율 에이전트는 생성된 정보를 활용하여 과제를 수행하고 환경 상태(Environmental State)를 변경한다. 이러한 전환(Transition)은 인공지능을 주로 반응형 정보 시스템(Reactive Information System)에서 운영 환경(Operational Environment) 내의 능동적 참여자(Active Participant)로 변화시킨다.

목표 지향적 아키텍처(Goal-Oriented Architecture)는 자율적 행동(Autonomous Behavior)을 위한 필수적인 기반을 제공한다. 지능형 에이전트(Intelligent Agent)는 목표를 표현하고, 관련 제약 조건(Constraint)을 식별하며, 우선순위(Priority)를 설정하고, 원하는 결과를 달성하기 위한 적절한 전략(Strategy)을 결정할 수 있어야 한다. 효과적인 목표 관리(Goal Management)는 장기간에 걸쳐 목표를 유지하고, 상충하는 요구 사항(Conflicting Requirement)을 해결하며, 환경 조건이 변화할 때 운영 계획(Operational Plan)을 수정할 수 있는 능력도 필요로 한다.

과제 분해(Task Decomposition)는 자율 에이전트가 복잡한 목표를 보다 작고 관리하기 쉬운 연산 단위(Operation)로 변환할 수 있도록 한다. 추론 모델(Reasoning Model)은 의존성(Dependency)을 식별하고, 실행 순서(Execution Sequence)를 설정하며, 컴퓨팅 자원(Computational Resource)을 할당하고, 중간 결과(Intermediate Result)를 평가할 수 있다. 계층적 계획 수립(Hierarchical Planning)은 에이전트가 상위 수준의 전략적 목표(High-Level Strategic Objective)와 하위 수준의 운영 행동(Low-Level Operational Action)을 조정할 수 있도록 하여 점차 복잡해지고 장기화되는 활동을 지원한다.

도구 활용(Tool Utilization)은 자율 에이전트의 운영 역량(Operational Capability)을 크게 확장한다. 응용 프로그래밍 인터페이스(Application Programming Interface, API), 데이터베이스(Database), 검색 엔진(Search Engine), 소프트웨어 실행 환경(Software Execution Environment), 외부 컴퓨팅 서비스(External Computational Service)를 통해 에이전트는 자체 모델의 고유 역량(Native Model Capability)을 넘어서는 정보에 접근하고 특화된 연산(Specialized Operation)을 수행할 수 있다. 신뢰할 수 있는 도구 활용을 위해서는 정확한 파라미터 생성(Parameter Generation), 권한 관리(Permission Management), 결과 검증(Result Verification)이 필요하다.

영속적 기억(Persistent Memory)은 자율 에이전트가 여러 상호작용과 운영 세션(Operational Session)에 걸쳐 연속성(Continuity)을 유지할 수 있도록 한다. 작업 기억(Working Memory)은 현재 과제와 관련된 정보를 보존하고, 일화 기억(Episodic Memory)은 이전 경험을 기록하며, 의미 기억(Semantic Memory)은 재사용 가능한 지식(Reusable Knowledge)을 저장한다. 이러한 기억 메커니즘(Memory Mechanism)을 검색 시스템(Retrieval System)과 통합하면 에이전트가 관련 정보를 축적하고, 반복적으로 발생하는 상황을 인식하며, 장기적 행동(Long-Term Behavior)의 일관성(Consistency)을 향상시킬 수 있다.

세계 모델(World Model)은 자율 에이전트에 운영 환경에 대한 예측적 표현(Predictive Representation)을 제공한다. 에이전트는 다양한 행동에 따라 환경 상태가 어떻게 변화할 것인지를 추정함으로써 의사결정을 실행하기 전에 잠재적 결과(Potential Consequence)를 평가할 수 있다. 세계 모델을 추론 및 계획 수립 메커니즘(Reasoning and Planning Mechanism)과 통합하면 전략적 의사결정(Strategic Decision-Making)을 향상시키고, 불필요한 실험(Experimentation)을 감소시키며, 익숙하지 않거나 불확실한 조건(Uncertain Condition)에서의 적응(Adaptation)을 지원할 수 있다.

자기 모니터링(Self-Monitoring)과 오류 복구(Error Recovery)는 신뢰할 수 있는 자율 운영(Dependable Autonomous Operation)을 위한 필수적인 요구 사항이다. 에이전트는 실패한 행동(Unsuccessful Action)을 인식하고, 불일치(Inconsistency)를 식별하며, 중간 결과(Intermediate Outcome)를 평가하고, 대안적 전략(Alternative Strategy)이 필요한지를 판단할 수 있어야 한다. 성찰 메커니즘(Reflection Mechanism)과 외부 검증(External Verification)은 반복적 개선(Iterative Improvement)을 지원할 수 있다. 그러나 자체 생성 평가(Self-Generated Evaluation)는 기존의 오류를 반복할 수 있으므로 독립적 검증(Independent Validation)이 필요하다.

다중 에이전트 시스템(Multi-Agent System)은 자율 지능(Autonomous Intelligence)을 개별 연산 개체(Computational Entity)의 범위를 넘어 확장한다. 여러 에이전트는 통신(Communication), 과제 위임(Task Delegation), 지식 공유(Knowledge Sharing), 분산 의사결정(Distributed Decision-Making)을 통해 협력할 수 있다. 특화된 에이전트(Specialized Agent)는 연구(Research), 계획 수립(Planning), 실행(Execution), 검증(Verification)과 같은 상호 보완적 기능(Complementary Function)을 수행할 수 있다. 그러나 효과적인 조정(Coordination)을 위해서는 충돌 해결(Conflict Resolution), 공유 목표(Shared Objective)의 유지, 연쇄적 오류(Cascading Error)의 방지를 위한 메커니즘이 필요하다.

강화 학습(Reinforcement Learning, RL)은 환경 피드백(Environmental Feedback)을 통해 자율적 행동을 최적화하는 중요한 메커니즘을 제공한다. 에이전트는 변화하는 조건에 적응하면서 기대 보상(Expected Reward)을 최대화하는 정책(Policy)을 학습할 수 있다. 모델 기반 강화 학습(Model-Based Reinforcement Learning, MBRL)은 에이전트가 내부 시뮬레이션(Internal Simulation)을 통해 잠재적 행동을 평가할 수 있도록 하며, 이를 통해 학습 효율성(Learning Efficiency)을 향상시키고 비용이 많이 소요되는 실제 환경 실험(Real-World Experimentation)에 대한 의존도를 감소시킬 수 있다.

지속 학습(Continual Learning)은 더욱 범용적인 자율 에이전트를 구현하기 위한 중요한 요구 사항이다. 기존 시스템은 일반적으로 고정된 모델 파라미터(Fixed Model Parameter)와 외부에서 관리되는 기억(Externally Managed Memory)을 기반으로 작동하므로, 새로운 경험을 영속적인 역량(Durable Capability)으로 통합하는 능력이 제한된다. 미래의 아키텍처는 치명적 망각(Catastrophic Forgetting) 문제를 해결하고 기존에 획득한 역량을 보존하면서 적응형 기억(Adaptive Memory), 온라인 학습(Online Learning), 지식 공고화(Knowledge Consolidation)를 결합할 수 있다.

장기적 자율성(Long-Horizon Autonomy)은 개별적인 추론이나 실행 과제의 범위를 넘어서는 다양한 과제를 발생시킨다. 작은 예측 오류(Prediction Error), 잘못된 가정(Incorrect Assumption), 신뢰할 수 없는 도구 응답(Unreliable Tool Response)은 장기간에 걸친 운영 과정(Operational Sequence)에서 누적될 수 있다. 따라서 신뢰할 수 있는 에이전트는 진행 상황 모니터링(Progress Monitoring), 체크포인트 관리(Checkpoint Management), 불확실성 추정(Uncertainty Estimation), 자원 예산 관리(Resource Budgeting), 운영 한계(Operational Limit)를 초과했을 때 인간의 개입(Human Intervention)을 요청하는 메커니즘을 필요로 한다.

자율 에이전트가 더 높은 수준의 운영 권한(Operational Authority)을 획득함에 따라 안전성(Safety), 정렬(Alignment), 제어 가능성(Controllability)은 더욱 중요해진다. 에이전트는 인간이 정의한 목표(Human-Defined Objective), 접근 권한(Access Permission), 윤리적 제약 조건(Ethical Constraint), 환경 안전 요구 사항(Environmental Safety Requirement)을 준수해야 한다. 샌드박스 실행(Sandboxed Execution), 독립적 모니터링(Independent Monitoring), 승인 메커니즘(Approval Mechanism), 신뢰할 수 있는 중단 기능(Reliable Interruption Capability)은 유용한 자율 기능(Autonomous Functionality)을 제거하지 않으면서 의도하지 않은 결과(Unintended Consequence)를 감소시키는 데 기여할 수 있다.

자율 에이전트와 체화 지능(Embodied Intelligence)의 통합은 범용 지능(General-Purpose Intelligence)을 물리적 환경으로 확장할 수 있다. 로봇 에이전트(Robotic Agent)는 실제 환경의 객체 및 인프라와 상호작용하기 위해 인식(Perception), 세계 모델링(World Modeling), 추론(Reasoning), 동작 계획(Motion Planning), 제어(Control)를 결합한다. 이러한 시스템은 순수한 디지털 환경에서는 상대적으로 중요성이 낮은 물리적 불확실성(Physical Uncertainty), 센서 한계(Sensor Limitation), 실시간 제약 조건(Real-Time Constraint), 안전 요구 사항(Safety Requirement)을 해결해야 한다.

자율 에이전트는 궁극적으로 지식(Knowledge), 추론(Reasoning), 기억(Memory), 예측(Prediction), 학습(Learning), 실행(Execution)을 통합된 인지 시스템(Unified Cognitive System)으로 결합함으로써 미래 범용 인공지능 아키텍처(AGI Architecture)의 필수적인 구성 요소가 될 수 있다. 그러나 운영 자율성(Operational Autonomy)만으로 범용 지능(General Intelligence)이 확립되는 것은 아니다. 범용 인공지능의 실현을 위해서는 강건한 일반화(Robust Generalization), 신뢰할 수 있는 적응(Reliable Adaptation), 지속적인 학습(Sustained Learning), 상호 보완적 인지 메커니즘(Complementary Cognitive Mechanism)의 효과적인 통합이 필요하며, 이러한 요소들의 최적 아키텍처 구성(Optimal Architectural Organization)은 여전히 해결되지 않은 연구 과제로 남아 있다.

## 01.04 Embodied AGI

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

체화 범용 인공지능(Embodied Artificial General Intelligence, Embodied AGI)은 범용 지능(General-Purpose Intelligence)이 디지털 정보 처리(Digital Information Processing)의 범위를 넘어 물리적 환경(Physical Environment)과의 직접적인 상호작용으로 확장되는 잠재적 진화 단계(Evolutionary Stage)를 나타낸다. 체화 시스템(Embodied System)은 인식(Perception), 추론(Reasoning), 세계 모델링(World Modeling), 학습(Learning), 계획 수립(Planning), 물리적 행동(Physical Action)을 통합함으로써 환경적 경험(Environmental Experience)에 기반한 적응형 지능(Adaptive Intelligence)을 발전시키는 것을 목표로 한다.

체화 지능(Embodied Intelligence)의 근본적인 원리는 인지(Cognition)가 지능 시스템(Intelligent System), 물리적 신체(Physical Body), 주변 환경(Surrounding Environment) 사이의 상호작용을 통해 발전한다는 것이다. 기존 데이터셋(Dataset)으로부터 주로 지식을 획득하는 전통적인 언어 모델(Language Model)과 달리, 체화 에이전트(Embodied Agent)는 직접적인 관측(Direct Observation), 물리적 실험(Physical Experimentation), 지속적인 감각운동 피드백(Sensorimotor Feedback)을 통해 추가적인 지식을 획득할 수 있다.

물리적 접지(Physical Grounding)는 추상적 지식(Abstract Knowledge)과 관측 가능한 현실(Observable Reality)을 연결하기 위한 필수적인 기반을 제공한다. 체화 지능 시스템(Embodied Intelligent System)은 언어적 개념(Linguistic Concept)을 물리적 객체(Physical Object), 공간적 관계(Spatial Relationship), 물질적 속성(Material Property), 환경 동역학(Environmental Dynamics)과 연관시킬 수 있어야 한다. 이러한 접지를 통해 시스템은 내부 표현(Internal Representation)과 생성된 의사결정(Generated Decision)이 실제 물리적 조건(Physical Condition)과 일관성을 유지하는지를 평가할 수 있다.

인식-행동 루프(Perception-Action Loop)는 체화 범용 인공지능의 핵심적인 운영 메커니즘(Operational Mechanism)을 구성한다. 감각 관측 정보(Sensory Observation)는 추론, 예측(Prediction), 행동 선택(Action Selection)을 지원하는 내부 표현으로 변환된다. 이후 실행된 행동(Executed Action)은 환경 상태(Environmental State)를 변화시키고, 새로운 관측 정보와 피드백(Feedback)을 생성한다. 이러한 지속적인 순환 구조(Continuous Cycle)는 지능 시스템이 축적된 경험(Accumulated Experience)을 통해 환경에 대한 이해를 정교화할 수 있도록 한다.

멀티모달 인식(Multimodal Perception)은 체화 에이전트가 물리적 환경에 대한 포괄적인 표현(Comprehensive Representation)을 구성할 수 있도록 한다. 카메라(Camera), 라이다(LiDAR), 마이크(Microphone), 촉각 센서(Tactile Sensor), 관성 측정 장치(Inertial Measurement Unit, IMU), 고유수용감각 센서(Proprioceptive Sensor)는 환경 조건(Environmental Condition)과 내부 물리적 상태(Internal Physical State)에 대한 상호 보완적인 정보를 제공한다. 효과적인 센서 융합(Sensor Fusion)은 개별 감각 채널(Sensory Channel)이 불완전하거나 불확실한 상황에서도 신뢰할 수 있는 인식을 지원한다.

세계 모델(World Model)은 체화 에이전트에 환경 동역학과 잠재적 행동 결과(Potential Action Consequence)에 대한 예측적 표현(Predictive Representation)을 제공한다. 지능 시스템은 내부 연산 공간(Internal Computational Space)에서 미래 상태(Future State)를 시뮬레이션함으로써 물리적 행동을 실행하기 전에 대안적 행동(Alternative Behavior)을 평가할 수 있다. 이러한 예측 능력(Predictive Capability)은 계획 수립 효율성(Planning Efficiency)을 향상시키고, 불필요한 실험을 감소시키며, 익숙하지 않은 환경에서 더욱 안전한 상호작용을 지원할 수 있다.

시각-언어-행동 모델(Vision-Language-Action Model, VLA)은 체화 범용 지능(Embodied General Intelligence)을 향한 중요한 아키텍처적 발전 방향(Architectural Direction)을 나타낸다. 이러한 모델은 시각적 인식(Visual Perception), 언어적 지시(Linguistic Instruction), 행동 생성(Action Generation)을 통합된 학습 프레임워크(Unified Learning Framework) 내에서 결합한다. 의미적 목표(Semantic Objective)와 실행 가능한 행동(Executable Behavior)을 연결함으로써, VLA 아키텍처는 다양한 운영 환경(Operational Environment)에서 유연한 로봇 조작(Robotic Manipulation), 자율 주행(Navigation), 과제 실행(Task Execution)을 지원할 수 있다.

로봇 파운데이션 모델(Robot Foundation Model)은 대규모 표현 학습(Large-Scale Representation Learning)을 물리적 지능(Physical Intelligence)의 영역으로 확장한다. 이질적인 로봇 데이터셋(Heterogeneous Robotic Dataset), 인간 시연(Human Demonstration), 시뮬레이션 궤적(Simulation Trajectory), 감각운동 경험(Sensorimotor Experience)을 활용한 학습은 다양한 로봇 플랫폼(Robotic Platform)에서 재사용 가능한 역량(Reusable Capability)을 구현할 수 있다. 그러나 형태적 구조(Morphology), 액추에이터 구성(Actuator Configuration), 감각 시스템(Sensory System), 환경 조건의 차이는 여전히 일반화(Generalization)를 제한하는 중요한 장애물로 남아 있다.

모델 기반 강화 학습(Model-Based Reinforcement Learning, MBRL)은 예측 학습(Predictive Learning)과 환경 피드백(Environmental Feedback)을 통해 체화 지능을 발전시키는 메커니즘을 제공한다. 에이전트는 세계 모델을 구성하고, 상상된 궤적(Imagined Trajectory)을 생성하며, 시뮬레이션된 잠재 공간(Simulated Latent Space) 내에서 행동 정책(Behavioral Policy)을 최적화할 수 있다. 이러한 접근 방식은 직접적인 로봇 실험(Direct Robotic Experimentation)에 수반되는 시간, 비용, 물리적 위험(Physical Risk)을 감소시키면서 샘플 효율성(Sample Efficiency)을 향상시킬 수 있다.

계층적 인지 아키텍처(Hierarchical Cognitive Architecture)는 체화 에이전트가 추상적 추론(Abstract Reasoning)과 실시간 물리적 제어(Real-Time Physical Control)를 조정할 수 있도록 한다. 상위 수준의 인지 과정(Higher-Level Cognitive Process)은 목표를 해석하고, 과제를 분해하며, 전략적 계획(Strategic Plan)을 수립한다. 반면 하위 수준의 제어 시스템(Lower-Level Control System)은 동작(Motion), 안정성(Stability), 액추에이터 명령(Actuator Command)을 관리한다. 이러한 계층 간의 효과적인 조정(Coordination)은 운영 일관성(Operational Consistency)과 물리적 응답성(Physical Responsiveness)을 유지하는 데 필수적이다.

공간 지능(Spatial Intelligence)과 물리적 추론(Physical Reasoning)은 체화 범용 인공지능에서 특히 중요하다. 지능형 에이전트(Intelligent Agent)는 3차원 기하학(Three-Dimensional Geometry), 객체 영속성(Object Permanence), 가려짐(Occlusion), 접촉 동역학(Contact Dynamics), 힘의 상호작용(Force Interaction), 이동 가능한 공간(Navigable Space)을 이해할 수 있어야 한다. 이러한 역량은 물리적 결과(Physical Consequence)의 예측을 지원하고, 언어적 추론(Linguistic Reasoning)만으로는 해결할 수 없는 복잡한 활동을 에이전트가 수행할 수 있도록 한다.

시뮬레이션(Simulation)과 디지털 트윈(Digital Twin) 기술은 실제 물리적 배포(Physical Deployment)에 앞서 체화 지능을 개발하기 위한 확장 가능한 환경(Scalable Environment)을 제공한다. 가상 환경(Virtual Environment)은 에이전트가 다양한 시나리오(Scenario)를 탐색하고, 합성 경험(Synthetic Experience)을 생성하며, 통제된 조건(Controlled Condition)에서 행동 정책을 평가할 수 있도록 한다. 그럼에도 불구하고 시뮬레이션 동역학(Simulated Dynamics)이 실제 물리적 환경을 완벽하게 재현할 수 없기 때문에 시뮬레이션-현실 전이(Simulation-to-Reality Transfer, Sim-to-Real)는 여전히 어려운 과제로 남아 있다.

지속 학습(Continual Learning)은 체화 범용 지능을 구현하기 위한 또 다른 근본적인 요구 사항이다. 물리적 환경은 시간의 흐름에 따라 변화하며, 익숙하지 않은 객체(Unfamiliar Object), 변화하는 운영 조건(Changing Operational Condition), 이전에 관측되지 않은 상황(Previously Unobserved Situation)을 발생시킨다. 체화 에이전트는 기존에 획득한 역량(Previously Acquired Competency)을 보존하고 치명적 망각(Catastrophic Forgetting)을 방지하면서, 새로운 경험을 자신의 지식과 행동 역량(Behavioral Capability)에 점진적으로 통합할 수 있어야 한다.

지능 시스템이 물리적 실행 능력(Physical Execution Capability)을 보유하게 되면 안전성(Safety)과 신뢰성(Reliability)은 특히 중요해진다. 잘못된 예측(Incorrect Prediction), 인식 실패(Perception Failure), 부적절한 행동(Inappropriate Action)은 실제 환경(Real-World Environment)에서 되돌릴 수 없는 결과(Irreversible Consequence)를 초래할 수 있다. 따라서 체화 범용 인공지능 아키텍처는 불확실성 추정(Uncertainty Estimation), 독립적 안전 메커니즘(Independent Safety Mechanism), 운영 제약 조건(Operational Constraint), 인간의 감독(Human Oversight), 신뢰할 수 있는 비상 개입 기능(Emergency Intervention Capability)을 필요로 한다.

체화 범용 인공지능의 발전은 궁극적으로 언어 모델(Language Model), 추론 모델(Reasoning Model), 세계 모델(World Model), 자율 에이전트(Autonomous Agent), 영속적 기억(Persistent Memory), 적응형 로봇 제어(Adaptive Robotic Control)의 통합을 필요로 할 수 있다. 물리적 체화(Physical Embodiment)는 현실에 기반한 지식(Grounded Knowledge)과 일반화 가능한 지능(Generalizable Intelligence)을 향한 상호 보완적 경로(Complementary Pathway)를 제공할 수 있다. 그러나 체화 자체만으로 범용 인공지능의 실현이 확립되는 것은 아니며, 물리적 경험(Physical Experience)이 범용 지능의 필수 조건인지에 대해서도 여전히 해결되지 않은 연구 과제(Open Research Question)로 남아 있다.

## 01.05 General Intelligence Pathways

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

범용 지능(General Intelligence)은 지능 시스템(Intelligent System)이 지식을 습득하고, 익숙하지 않은 상황을 이해하며, 다양한 분야에 걸쳐 추론하고, 새로운 문제를 해결하며, 변화하는 환경에 맞춰 자신의 행동을 적응시키는 능력을 의미한다. 특정 과제에 최적화된 좁은 범위의 인공지능(Narrow Artificial Intelligence)과 달리, 범용 인공지능(Artificial General Intelligence, AGI)은 광범위한 지적 및 실용적 활동 전반에서 작동할 수 있는 전이 가능한 인지 역량(Transferable Cognitive Capability)의 개발을 목표로 한다.

대규모 언어 모델(Large Language Models, LLMs)에서 범용 인공지능으로의 전환은 하나의 기술적 돌파구(Technological Breakthrough)에만 의존하지 않을 가능성이 높다. 오히려 고도화된 추론(Advanced Reasoning), 세계 모델링(World Modeling), 자율 에이전트(Autonomous Agent), 영속적 기억(Persistent Memory), 지속 학습(Continual Learning), 체화 지능(Embodied Intelligence)을 포함하는 여러 상호 보완적 역량(Complementary Capability)의 통합을 통해 실현될 수 있다. 이러한 역량은 이해(Understanding), 학습(Learning), 계획 수립(Planning), 행동(Acting)이 가능한 보다 포괄적인 인지 아키텍처(Cognitive Architecture)의 다양한 구성 요소를 제공한다.

규모 확장 기반 개발(Scaling-Based Development)은 범용 지능을 향한 중요한 발전 경로 중 하나이다. 모델 파라미터(Model Parameter), 학습 데이터(Training Data), 컴퓨팅 자원(Computational Resource), 학습 시간(Training Duration)을 증가시키면 더욱 정교한 표현(Representation)과 역량(Capability)을 구현할 수 있다. 그러나 규모 확장만으로 범용 인공지능이 보장되는 것은 아니다. 미래의 발전은 추론(Reasoning), 추상화(Abstraction), 인과적 이해(Causal Understanding), 적응형 문제 해결(Adaptive Problem-Solving)을 향상시키는 아키텍처 혁신(Architectural Innovation)과 대규모 학습(Large-Scale Learning)의 결합에 달려 있을 수 있다.

추론 중심 개발(Reasoning-Centered Development)은 또 다른 중요한 발전 경로를 제공한다. 고도화된 추론 모델(Advanced Reasoning Model)은 복잡한 문제를 분해하고, 대안적 해결책(Alternative Solution)을 평가하며, 다단계 추론(Multi-Step Inference)을 수행하고, 중간 결과를 검증할 수 있다. 기호적 추론(Symbolic Reasoning), 확률적 추론(Probabilistic Inference), 수학적 연산(Mathematical Computation), 탐색 기반 문제 해결(Search-Based Problem-Solving)을 통합하면 기존의 패턴 기반 언어 생성(Pattern-Based Language Generation)보다 익숙하지 않은 과제를 더욱 체계적으로 해결할 수 있는 시스템을 구현할 수 있다.

세계 모델 기반 지능(World-Model-Based Intelligence)은 현실의 근본적인 동역학(Underlying Dynamics)을 이해하기 위한 발전 경로를 제공한다. 객체(Object), 환경(Environment), 관계(Relationship), 시간적 변화(Temporal Change)에 대한 표현을 학습함으로써 지능 시스템은 잠재적 행동의 결과를 예측할 수 있다. 이러한 예측 역량(Predictive Capability)은 인과적 추론(Causal Reasoning), 반사실적 분석(Counterfactual Analysis), 전략적 계획 수립(Strategic Planning), 불확실성하의 의사결정(Decision-Making Under Uncertainty)을 지원하며, 학습 데이터에 포함된 통계적 패턴의 범위를 넘어 지능을 확장할 수 있다.

에이전트형 지능(Agentic Intelligence)은 인지 역량(Cognitive Capability)이 자율적 실행(Autonomous Execution)과 통합되는 발전 경로를 나타낸다. 자율 에이전트(Autonomous Agent)는 목표를 해석하고, 과제를 분해하며, 도구를 선택하고, 작업 흐름(Workflow)을 조정하며, 진행 상황을 모니터링하고, 오류로부터 복구할 수 있다. 디지털 환경과 물리적 환경에서 지속적으로 상호작용함으로써 이러한 시스템은 수동적인 정보 처리기(Passive Information Processor)에서 점차 높은 수준의 목표 지향적 개체(Goal-Directed Entity)로 발전할 수 있다.

기억 기반 개발(Memory-Based Development)은 시간의 흐름에 따라 연속성을 유지하고 지식을 축적하는 데 필수적이다. 범용 지능은 문맥 정보(Contextual Information)에 일시적으로 접근하는 능력만으로는 충분하지 않다. 작업 기억(Working Memory), 일화 기억(Episodic Memory), 의미 기억(Semantic Memory), 절차적 지식(Procedural Knowledge)을 통해 경험과 재사용 가능한 역량(Reusable Capability)을 종합적으로 보존할 수 있어야 한다. 영속적 기억을 학습 및 추론과 통합하면 시스템은 더욱 정교한 지식 구조(Knowledge Structure)를 발전시킬 수 있다.

지속 학습(Continual Learning)은 범용 인공지능을 향한 또 다른 필수적인 발전 경로이다. 미래의 지능 시스템은 정적인 학습 데이터셋(Static Training Dataset)에만 의존하는 대신 새로운 관측 정보(Observation), 경험(Experience), 피드백(Feedback)을 내부 표현(Internal Representation)에 지속적으로 통합할 수 있을 것이다. 이를 위해서는 지식 공고화(Knowledge Consolidation), 적응형 파라미터 갱신(Adaptive Parameter Update), 전이 학습(Transfer Learning), 치명적 망각(Catastrophic Forgetting) 방지 메커니즘을 통해 기존에 획득한 역량을 유지하는 기술이 필요하다.

체화 지능(Embodied Intelligence)은 범용 지능을 위한 상호 보완적인 기반으로 물리적 경험(Physical Experience)을 도입한다. 실제 또는 시뮬레이션 환경(Simulated Environment)과의 상호작용을 통해 체화 에이전트(Embodied Agent)는 공간적 관계(Spatial Relationship), 물리적 속성(Physical Property), 운동(Motion), 객체 조작(Object Manipulation), 환경 동역학(Environmental Dynamics)에 관한 지식을 획득할 수 있다. 인식(Perception), 행동(Action), 추론(Reasoning), 감각운동 학습(Sensorimotor Learning)을 통합하면 언어 학습만으로는 획득할 수 없는 현실 기반 지식(Grounded Knowledge)을 확보할 수 있다.

멀티모달 통합(Multimodal Integration)은 또 다른 중요한 발전 방향을 나타낸다. 인간의 지능은 시각, 청각, 언어, 공간, 감각 정보를 결합하여 복잡한 상황을 이해한다. 마찬가지로 미래의 범용 인공지능 시스템은 통합된 인지 아키텍처(Unified Cognitive Architecture) 내에서 언어 모델(Language Model), 시각 모델(Vision Model), 오디오 처리(Audio Processing), 공간 표현(Spatial Representation), 물리적 센서 데이터(Physical Sensor Data)를 통합할 수 있다. 이러한 통합은 문맥적 이해(Contextual Understanding)를 향상시키고 다양한 분야 간의 유연한 지식 전이(Flexible Knowledge Transfer)를 지원할 수 있다.

신경기호 아키텍처(Neuro-Symbolic Architecture)는 신경망(Neural Network)의 적응형 학습 역량(Adaptive Learning Capability)과 기호 시스템(Symbolic System)의 명시적 표현(Explicit Representation)을 결합함으로써 범용 지능에 기여할 수 있다. 신경망 접근 방식(Neural Approach)은 강력한 패턴 인식(Pattern Recognition)과 표현 학습(Representation Learning)을 제공하는 반면, 기호적 방법(Symbolic Method)은 논리적 추론(Logical Inference), 구조화된 지식(Structured Knowledge), 형식적 추론(Formal Reasoning)을 지원한다. 이들의 통합은 해석 가능성(Interpretability), 구성적 추론(Compositional Reasoning), 체계적 문제 해결(Systematic Problem-Solving)을 향상시킬 수 있다.

자기 개선 지능(Self-Improving Intelligence)은 추가적인 잠재적 발전 경로를 나타낸다. 지능 시스템은 자체 알고리즘을 개선하고, 연산 과정을 최적화하며, 학습 데이터를 생성하고, 성능을 평가하며, 내부 전략을 정교화하는 과정에 점차 직접 참여할 수 있다. 그러나 신뢰할 수 있는 자기 개선(Self-Improvement)을 위해서는 객관적인 평가(Objective Evaluation), 통제된 실험(Controlled Experimentation), 기존 역량의 보존(Preservation of Existing Capabilities), 의도하지 않은 행동 변화(Unintended Behavioral Change)를 방지하기 위한 안전장치(Safeguard)가 필요하다.

통합 인지 아키텍처(Unified Cognitive Architecture)는 궁극적으로 이러한 발전 경로를 하나의 통합된 지능 시스템(Integrated Intelligence System)으로 결합할 수 있다. 추론 엔진(Reasoning Engine)은 문제를 평가하고, 세계 모델(World Model)은 환경 변화를 예측하며, 기억 시스템(Memory System)은 지식을 보존하고, 자율 에이전트(Autonomous Agent)는 목표를 실행하며, 체화 구성 요소(Embodied Component)는 물리적 현실과 상호작용할 수 있다. 공유 표현(Shared Representation)과 피드백 메커니즘(Feedback Mechanism)을 통해 이러한 역량을 조정하면 더욱 범용적이고 적응적인 행동을 지원할 수 있다.

범용 인공지능의 개발은 정렬(Alignment), 안전성(Safety), 제어 가능성(Controllability)에 대한 신중한 고려도 필요로 한다. 지능 시스템이 더욱 높은 역량과 자율성을 갖추게 될수록 시스템의 목표와 행동은 인간의 의도(Human Intention) 및 사회적 요구 사항(Societal Requirement)과 일치해야 한다. 신뢰할 수 있는 불확실성 추정(Uncertainty Estimation), 투명한 평가(Transparent Evaluation), 인간의 감독(Human Oversight), 접근 제어(Access Control), 독립적인 안전 메커니즘(Independent Safety Mechanism)은 책임 있는 배포(Responsible Deployment)를 위해 점점 더 중요해질 것이다.

범용 인공지능에 도달하기 위한 보편적으로 인정되는 단일 발전 경로가 존재할 가능성은 낮다. 규모 확장(Scaling), 추론(Reasoning), 세계 모델링(World Modeling), 자율 에이전시(Autonomous Agency), 지속 학습(Continual Learning), 물리적 체화(Physical Embodiment)는 서로 다른 조합과 단계에서 기여할 수 있다. 가장 효과적인 접근 방식은 다양한 환경과 이전에 경험하지 못한 과제에서 실제 성능을 평가하면서 이러한 역량을 점진적으로 통합하는 방식이 될 수 있다.

궁극적으로 범용 지능(General Intelligence)은 익숙하지 않은 과제를 학습하고, 다양한 분야에 걸쳐 지식을 전이하며, 복잡한 상황을 추론하고, 변화하는 조건에 적응하며, 장기간에 걸쳐 신뢰할 수 있는 성능을 유지하는 능력을 통해 평가되어야 한다. 이러한 역량의 실현은 특화된 인공지능(Specialized Artificial Intelligence)에서 보다 범용적인 인지 시스템(General Cognitive System)으로 전환하는 근본적인 변화를 의미할 것이다. 그럼에도 불구하고 범용 인공지능의 정확한 요구 사항과 아키텍처적 기반(Architectural Foundation)은 여전히 해결해야 할 과학적·공학적 연구 과제로 남아 있다.
