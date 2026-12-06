# How HH-RLHF Works

**도움이 되면서 해롭지 않은 어시스턴트를 사람의 비교 판단만으로.** 무엇이든 도와주는 모델은 해로운 일도 돕고, 해를 피하는 데만 집중한 모델은 거절만 반복합니다. Anthropic의 「Training a Helpful and Harmless Assistant with Reinforcement Learning from Human Feedback」(Bai 외, 2022)은 도움(helpful)과 무해(harmless) 두 비교 데이터로 선호 모델을 만들고 RLHF로 52B 어시스턴트를 학습하며, 두 목표의 긴장, 보상이 √KL에 비례하는 관계, train/test PM으로 본 과최적화, 매주 데이터를 다시 모으는 반복 온라인 RLHF를 분석했습니다. 이 논문을 따라가며 각 현상을 브라우저에서 직접 계산해 보는 인터랙티브 교육 자료입니다.

🔗 **[데모 바로가기](https://dev-jonghoonpark.github.io/how-hh-rlhf-works/)**

## 다루는 내용

1. **문제** · 도움과 무해는 서로 당긴다, HHH 중 정직을 뺀 이유
2. **전체 그림** · 논문 그림 2 다시 그리기, SFT 대신 맥락 증류, InstructGPT와 비교 표
3. **데이터** · 도움 인터페이스와 레드팀 인터페이스 직접 체험(데모 1), Base·RS·Online 데이터 크기, 워커 약 20명과 일치율 63%
4. **선호 모델** · 점수 차이 = 승률 = Elo(ΔElo ≈ 174·ΔPM, 데모 2), PMP, 보정, HHH 평가 86%와 정직성 실패
5. **도움 + 무해 혼합** · 브라우저에서 학습하는 PM으로 혼합 비율과 모델 크기 실험(데모 3), 손실 가중치 λ
6. **RLHF 설정** · r = PM − 0.001·KL, PPO 하이퍼파라미터, 모델이 만든 프롬프트 369k
7. **보상 ∝ √KL** · KL은 2차·보상은 1차라는 설명, best-of-N과 KL 정규화 최적 정책이 같은 직선 위에 있음(데모 4)
8. **강건성** · train PM과 test PM이 갈라지는 과최적화 장난감 모형(데모 5), 큰 PM이 더 강건한 이유
9. **인질 협상가** · 무해 과최적화와 "더 해로운 답 고르기" 라벨의 한계(데모 6)
10. **반복 온라인 RLHF** · 데이터 분포의 위쪽 꼬리 채우기와 PM 정확도 74·70·67%(데모 7), 통제 실험
11. **정렬 세금 vs 정렬 보너스** · 작은 모델은 손해, 13B·52B는 이득, 요약·코드와 섞기
12. **OOD 탐지** · 단순화 상대 마할라노비스 거리와 outlier exposure(데모 8)
13. **결과와 한계** · Elo, 전문 작가 비교, TruthfulQA, 편향, gaol 사례, 이중 용도, 공공재로서의 정렬 데이터
14. **그 다음** · Constitutional AI(RLAIF)로
15. **정리와 퀴즈 8문항**

## 참고

- Bai et al. (2022), *Training a Helpful and Harmless Assistant with Reinforcement Learning from Human Feedback* — [arXiv:2204.05862](https://arxiv.org/abs/2204.05862)
- Anthropic, *hh-rlhf* 데이터셋 — [github.com/anthropics/hh-rlhf](https://github.com/anthropics/hh-rlhf)
- Askell et al. (2021), *A General Language Assistant as a Laboratory for Alignment* — [arXiv:2112.00861](https://arxiv.org/abs/2112.00861)
- Ouyang et al. (2022), *Training Language Models to Follow Instructions with Human Feedback* — [arXiv:2203.02155](https://arxiv.org/abs/2203.02155)
- Stiennon et al. (2020), *Learning to Summarize from Human Feedback* — [arXiv:2009.01325](https://arxiv.org/abs/2009.01325)
- Gao, Schulman & Hilton (2022), *Scaling Laws for Reward Model Overoptimization* — [arXiv:2210.10760](https://arxiv.org/abs/2210.10760)
- Bai et al. (2022), *Constitutional AI: Harmlessness from AI Feedback* — [arXiv:2212.08073](https://arxiv.org/abs/2212.08073)

[how-ai-works](https://github.com/dev-jonghoonpark/how-ai-works) 시리즈의 일부입니다.
