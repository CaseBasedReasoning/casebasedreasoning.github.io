---
title: CBR and Large Language Models
---

# CBR and Large Language Models

This page collects current work on combining Case-Based Reasoning (CBR) with Large Language Models (LLMs) and other generative AI. The research runs in two directions:

* **CBR for LLMs**: cases, case-based memory, retrieval and adaptation make LLM-based systems more reliable, explainable and efficient.
* **LLMs for CBR**: LLMs help build, run and maintain CBR systems, such as acquiring knowledge for the knowledge containers or working inside the 4R cycle (Retrieve, Reuse, Revise, Retain).

The categories below follow the research directions identified by the CBR-LLM working group. Each entry appears under the category it contributes to most. Many papers touch several. Within each category, entries are listed newest first.

**Contributing:** this list is maintained by the CBR community. To add a paper, open a pull request on [GitHub](https://github.com/CaseBasedReasoning/casebasedreasoning.github.io) that edits `cbr_llm.md`, or open an issue with the reference.

*Last updated: December 2026. Covers the ICCBR 2024–2026 main proceedings and the CBR-LLM workshops.*

## Contents

1. [Surveys and Position Papers](#surveys-and-position-papers)
2. [Case-Based Memory and Guided Generation](#case-based-memory-and-guided-generation)
3. [Accuracy and Dehallucination](#accuracy-and-dehallucination)
4. [Explainability and Trust](#explainability-and-trust)
5. [Operational Efficiency](#operational-efficiency)
6. [LLMs for CBR](#llms-for-cbr)
7. [Workshops and Events](#workshops-and-events)

## Surveys and Position Papers

Overviews of how CBR and LLMs relate, and arguments for why LLMs need explicit memory and symbolic structure.

* K. Bach, F. Brand, D. Leake, M. Lenz, R. Bergmann, et al. (2025). [Case-Based Reasoning Meets Large Language Models: A Research Manifesto for Open Challenges and Research Directions](https://hal.science/hal-05006761). Preprint, hal-05006761.
* H. Zhan, Y. Wu, J. Ding, B. Xu, L. Yang, H. Lin (2025). Case-Based Reasoning in Generative Agents: Review and Prospect. *ICCBR 2025*, LNAI 15662, pp. 172–186. [doi:10.1007/978-3-031-96559-3_12](https://doi.org/10.1007/978-3-031-96559-3_12)
* K. Hatalis, D. Christou, V. Kondapalli (2025). [Review of Case-Based Reasoning for LLM Agents: Theoretical Foundations, Architectural Components, and Cognitive Integration](https://arxiv.org/abs/2504.06943). arXiv:2504.06943.
* M. W. Floyd, D. Leake, D. H. Ménager, I. D. Watson, K. Wilkerson (2025). Levels of AI Memory – and Case-Based Ways for LLMs to Ascend Them. *ICCBR 2025 Workshops*, [CEUR-WS Vol. 3993](https://ceur-ws.org/Vol-3993/), pp. 2–14.
* M. Pink, Q. Wu, V. A. Vo, J. Turek, J. Mu, A. Huth, M. Toneva (2025). [Position: Episodic Memory is the Missing Piece for Long-Term LLM Agents](https://arxiv.org/abs/2502.06975). arXiv:2502.06975.
* K. J. Hammond, D. B. Leake (2023). Large Language Models Need Symbolic AI. *NeSy 2023*, CEUR-WS Vol. 3432, pp. 204–209.

## Case-Based Memory and Guided Generation

**CBR for LLMs.** Cases as long-term or episodic memory for LLMs and LLM agents, reuse of successful prompts and their completions, and case-based guidance of multi-step generation, planning, tool use and agentic workflows.

*Open challenges:* aligned prompts, context window limits, domain and adaptation knowledge.

* H. Cui, J. Wang, G. Tang, A. F. Ba (2026). Case-Based Prompt Learning for SO2 Pump Scheduling. *ICCBR 2026*, LNAI 16780, pp. 255–269. [doi:10.1007/978-3-032-33865-5_16](https://doi.org/10.1007/978-3-032-33865-5_16)
* Z. Zhang, Y. Liao, C. Chen, J. He, D. Wu, Q. Yu, Y. Gao, J. Yang, K. Zhang, E. S. Chng, X. Zhong (2026). TextBFGS: A Case-Based Reasoning Approach to Code Optimization via Error-Operator Retrieval. *ICCBR 2026*, LNAI 16780, pp. 301–316. [doi:10.1007/978-3-032-33865-5_19](https://doi.org/10.1007/978-3-032-33865-5_19)
* R. Wang, T. Ma, Y. Wu, J. Zhang, X. Wang (2026). NegLLM: Enhancing Strategic LLM Negotiation Agents with Case-Based Reasoning. *ICCBR 2026*, LNAI 16780, pp. 317–333. [doi:10.1007/978-3-032-33865-5_20](https://doi.org/10.1007/978-3-032-33865-5_20)
* Y. Zhang, A. Zheng (2026). Beyond Trajectory: Explicit Case-Based Memory for Decision-Making in Multimodal GUI Agents. *ICCBR 2026*, LNAI 16780, pp. 334–353. [doi:10.1007/978-3-032-33865-5_21](https://doi.org/10.1007/978-3-032-33865-5_21)
* R. Pang, T. Lan, L. Liu, P. Tong, S. Cao, X. Zhang (2026). Case-Based Calibration of Adaptive Reasoning and Execution for LLM Tool Use. *ICCBR 2026*, LNAI 16780, pp. 371–387. [doi:10.1007/978-3-032-33865-5_23](https://doi.org/10.1007/978-3-032-33865-5_23)
* R. Bergmann, F. Brand, M. Lenz, L. Malburg (2025). EXAR: A Unified Experience-Grounded Agentic Reasoning Architecture. *ICCBR 2025*, LNAI 15662, pp. 3–17. [doi:10.1007/978-3-031-96559-3_1](https://doi.org/10.1007/978-3-031-96559-3_1)
* P. Anokhin, N. Semenov, A. Sorokin, D. Evseev, A. Kravchenko, M. Burtsev, E. Burnaev (2025). AriGraph: Learning Knowledge Graph World Models with Episodic Memory for LLM Agents. *IJCAI 2025*, pp. 12–20.
* Z. Fountas, M. Benfeghoul, A. Oomerjee, F. Christopoulou, G. Lampouras, H. Bou-Ammar, J. Wang (2025). Human-Inspired Episodic Memory for Infinite Context LLMs. *ICLR 2025*.
* S. Guo, C. Deng, Y. Wen, et al. (2024). [DS-Agent: Automated Data Science by Empowering Large Language Models with Case-Based Reasoning](https://arxiv.org/abs/2402.17453). *ICML 2024*.

## Accuracy and Dehallucination

**CBR for LLMs.** Grounding LLM output in retrieved cases: case-based retrieval-augmented generation (RAG), multi-level and fine-grained retrieval, and using cases to validate, calibrate and repair LLM output.

*Open challenges:* validation requirements, relevance and precision in generation.

* L. Jayawardena, N. Wiratunga, I. Nkisi-Orji, D. Nicol (2026). Case-Based Adaptation and Retrieval-Augmented Self-reflection for Multi-label Classification. *ICCBR 2026*, LNAI 16780, pp. 67–82. [doi:10.1007/978-3-032-33865-5_5](https://doi.org/10.1007/978-3-032-33865-5_5)
* J. Zhou, Z. Zhou (2026). Retrieving Precedents, Adapting Tool Plans, and Revising Judgments: Case-Based Reasoning for Zero-Shot Multimodal Harmful Content Detection. *ICCBR 2026*, LNAI 16780, pp. 354–370. [doi:10.1007/978-3-032-33865-5_22](https://doi.org/10.1007/978-3-032-33865-5_22)
* S. Zhang (2026). ProtoCase: Case-Based Repair for LLM-Generated Security Protocol Models. *ICCBR 2026*, LNAI 16780, pp. 388–404. [doi:10.1007/978-3-032-33865-5_24](https://doi.org/10.1007/978-3-032-33865-5_24)
* L. Yin, D. Leake (2026). Capturing LLM Cases for RAG Reuse. *Workshop on Memory-Based Reasoning for Responsible GenAI, ICCBR 2026*. In press.
* R. Abeyratne, N. Wiratunga, K. Martin, I. Nkisi-Orji, L. Jayawardena (2025). AlignLLM: Alignment-Based Evaluation Using Ensemble of LLMs-as-Judges for Q&A. *ICCBR 2025*, LNAI 15662, pp. 21–36. [doi:10.1007/978-3-031-96559-3_2](https://doi.org/10.1007/978-3-031-96559-3_2)
* X. Ge, J. Xu (2025). Integrating Case-Based Reasoning with LLM for Expense Fraud Detection. *ICCBR 2025*, LNAI 15662, pp. 52–66. [doi:10.1007/978-3-031-96559-3_4](https://doi.org/10.1007/978-3-031-96559-3_4)
* X. Hu, L. Tong, J. Yang, L. Xue, K. Huang, G. Xiao (2025). Fuzzy Symbolic Reasoning for Few-Shot KBQA: A CBR-Inspired Generative Approach. *ICCBR 2025*, LNAI 15662, pp. 96–110. [doi:10.1007/978-3-031-96559-3_7](https://doi.org/10.1007/978-3-031-96559-3_7)
* K. Wilkerson, D. Leake (2025). Case Hallucinations and Steps Toward Repair. *ICCBR 2025 Workshops*, [CEUR-WS Vol. 3993](https://ceur-ws.org/Vol-3993/), pp. 43–54.
* N. Wiratunga, R. Abeyratne, L. Jayawardena, K. Martin, S. Massie, I. Nkisi-Orji, R. Weerasinghe, A. Liret, B. Fleisch (2024). CBR-RAG: Case-Based Reasoning for Retrieval Augmented Generation in LLMs for Legal Question Answering. *ICCBR 2024*, LNAI 14775, pp. 445–460. [doi:10.1007/978-3-031-63646-2_29](https://doi.org/10.1007/978-3-031-63646-2_29)
* B. Feng, H. Gao, P. Zhang, J. Zhang (2024). CBR-Ren: A Case-Based Reasoning Driven Retriever-Generator Model for Hybrid Long-Form Numerical Reasoning. *ICCBR 2024*, LNAI 14775, pp. 111–126. [doi:10.1007/978-3-031-63646-2_8](https://doi.org/10.1007/978-3-031-63646-2_8)

## Explainability and Trust

**Both directions.** Cases as explanations for LLM output, LLMs that enrich, personalise or combine case-based explanations with other kinds of explanation, and case-based methods for fairness and alignment of generated text.

*Open challenges:* interpretability and trust in generation, explanation enrichment, combined XAI strategies.

* R. Abeyratne, N. Wiratunga, K. Martin, I. Nkisi-Orji (2026). Explaining AlignLLM: Case Alignment in LLM-as-a-Judge Systems. *ICCBR 2026*, LNAI 16780, pp. 187–202. [doi:10.1007/978-3-032-33865-5_12](https://doi.org/10.1007/978-3-032-33865-5_12)
* S. Soundararajan, S. J. Delany (2026). GenWriter 2.0: A Hybrid Case-Based and LLM Rewriting Approach for Mitigating Implicit Gender Cues in Text. *ICCBR 2026*, LNAI 16780, pp. 220–235. [doi:10.1007/978-3-032-33865-5_14](https://doi.org/10.1007/978-3-032-33865-5_14)
* Á. Bastardo-Rojas, M. Caro-Martínez (2025). Visual Question Answering to Generate Case-Based Explanations for Image Classification. *ICCBR 2025*, LNAI 15662, pp. 37–51. [doi:10.1007/978-3-031-96559-3_3](https://doi.org/10.1007/978-3-031-96559-3_3)
* L. Jayawardena, A. Liret, N. Wiratunga, I. Nkisi-Orji, B. Fleisch (2025). Context Driven Multi-query Resolution Using LLM-RAG to Support the Revision of Explainability Needs. *ICCBR 2025*, LNAI 15662, pp. 111–125. [doi:10.1007/978-3-031-96559-3_8](https://doi.org/10.1007/978-3-031-96559-3_8)
* T. Tel, M. Minor (2025). Utilizing the Structure of Process Models for Guided Generation of Explanatory Texts. *ICCBR 2025*, LNAI 15662, pp. 157–171. [doi:10.1007/978-3-031-96559-3_11](https://doi.org/10.1007/978-3-031-96559-3_11)
* M. Caro-Martínez, J. A. Recio-García, B. Díaz-Agudo, J. Darias, N. Wiratunga, K. Martin, A. Wijekoon, I. Nkisi-Orji, D. Corsar, P. Pradeep, D. Bridge, A. Liret (2024). iSee: A Case-Based Reasoning Platform for the Design of Explanation Experiences. *Knowledge-Based Systems* 302:112305.
* M. Minor, E. Kaucher (2024). Retrieval Augmented Generation with LLMs for Explaining Business Process Models. *ICCBR 2024*, LNAI 14775, pp. 175–190. [doi:10.1007/978-3-031-63646-2_12](https://doi.org/10.1007/978-3-031-63646-2_12)
* E. Queipo-de-Llano, M. Ciurcau, A. Paz-Olalla, et al. (2024). Explainable Classification System for Hip Fractures: A Hybrid CBR+LLM Surrogate Approach. *ICCBR 2024 Workshops*, [CEUR-WS Vol. 3708](https://ceur-ws.org/Vol-3708/), pp. 65–80.
* Q. Z. Chen, A. X. Zhang (2023). [Case Law Grounding: Using Precedents to Align Decision-Making for Humans and AI](https://arxiv.org/abs/2310.07019). arXiv:2310.07019.

## Operational Efficiency

**CBR for LLMs.** Compact, task-relevant case bases that reduce prompt size and model calls, case-based distillation of LLM knowledge, and coordination between large and small models.

*Open challenge:* computational complexity and size of LLMs.

* M. Xie, Y. Xu, J. Li (2026). From Redundancy to Precision: Constructing a Compressed Tree-Based Experiential Case Base for LLMs. *ICCBR 2026*, LNAI 16780, pp. 405–420. [doi:10.1007/978-3-032-33865-5_25](https://doi.org/10.1007/978-3-032-33865-5_25)
* W. Dong, S. Huang, C. Wang, G. Zhang, Y. Ji (2026). A Large-Small Model Coordination Framework Based on Tactical Case-Based Reasoning Reward Machine for Adversarial Game Scenarios. *ICCBR 2026*, LNAI 16780, pp. 455–471. [doi:10.1007/978-3-032-33865-5_28](https://doi.org/10.1007/978-3-032-33865-5_28)
* H. Liu, Q. Liu, L. Wu, M. Shi, Z. Cui (2025). Offline-to-Online: Case-Based Knowledge Distillation with Large Language Models for Reinforcement Learning. *ICCBR 2025*, LNAI 15662, pp. 142–156. [doi:10.1007/978-3-031-96559-3_10](https://doi.org/10.1007/978-3-031-96559-3_10)

## LLMs for CBR

**LLMs for CBR.** LLMs as knowledge engineers that fill the knowledge containers (vocabulary, cases, similarity and adaptation knowledge), LLMs inside steps of the 4R cycle, and LLMs that turn CBR results into readable output.

*Open challenges:* the knowledge acquisition bottleneck, specialisation of CBR algorithms to particular domains.

* Z. Wilkerson, D. Leake, D. Crandall (2026). Combining Deep Learning and Large Language Models for Retrieval-Based Image Classification. *ICCBR 2026*, LNAI 16780, pp. 119–134. [doi:10.1007/978-3-032-33865-5_8](https://doi.org/10.1007/978-3-032-33865-5_8)
* C. B. Rauch, R. O. Weber (2026). Component-Aware Case Retrieval for Professional Ethics with Ontology-Constrained LLM Extraction. *ICCBR 2026*, LNAI 16780, pp. 203–219. [doi:10.1007/978-3-032-33865-5_13](https://doi.org/10.1007/978-3-032-33865-5_13)
* K. Wilkerson, D. Leake (2026). Hallucinations Considered Helpful: Increasing Case Base Competence with LLM-Hallucinated Cases. *ICCBR 2026*, LNAI 16780, pp. 270–284. [doi:10.1007/978-3-032-33865-5_17](https://doi.org/10.1007/978-3-032-33865-5_17)
* R. Regulagedda, N. Bangalore Krupashankar, D. Leake (2026). Keep Adaptation Simple: Implicit vs. Explicit Adaptation for LLM-Based CBR. *ICCBR 2026*, LNAI 16780, pp. 285–300. [doi:10.1007/978-3-032-33865-5_18](https://doi.org/10.1007/978-3-032-33865-5_18)
* C. Chen, Y. Cao, X. Liu, B. Liu, Y. Wang, X. Wang, Q. Liu (2026). CBR-PAR: LLM-Augmented Case-Based Reasoning for Provenance-Based Alert Reduction. *ICCBR 2026*, LNAI 16780, pp. 539–559. [doi:10.1007/978-3-032-33865-5_33](https://doi.org/10.1007/978-3-032-33865-5_33)
* F. Ghazouani, F. Giustozzi, F. Le Ber (2025). LLM-Driven Case-Base Populating for Structuring and Integrating Restoration Experiences. *ICCBR 2025*, LNAI 15662, pp. 67–80. [doi:10.1007/978-3-031-96559-3_5](https://doi.org/10.1007/978-3-031-96559-3_5)
* M. Lenz, M. Hoffmann, R. Bergmann (2025). LLsiM: Large Language Models for Similarity Assessment in Case-Based Reasoning. *ICCBR 2025*, LNAI 15662, pp. 126–141. [doi:10.1007/978-3-031-96559-3_9](https://doi.org/10.1007/978-3-031-96559-3_9)
* F. Brand, L. Malburg, R. Bergmann (2024). Large Language Models as Knowledge Engineers. *ICCBR 2024 Workshops*, [CEUR-WS Vol. 3708](https://ceur-ws.org/Vol-3708/), pp. 3–18.
* K. Wilkerson, D. Leake (2024). On Implementing Case-Based Reasoning with Large Language Models. *ICCBR 2024*, LNAI 14775, pp. 404–417. [doi:10.1007/978-3-031-63646-2_26](https://doi.org/10.1007/978-3-031-63646-2_26)
* M. Lenz, R. Bergmann (2023). Case-Based Adaptation of Argument Graphs with WordNet and Large Language Models. *ICCBR 2023*, LNCS 14141, pp. 263–278. Springer.

## Workshops and Events

* **CBR-LLM 2024**: Workshop on Case-Based Reasoning and Large Language Model Synergies, at ICCBR 2024, Mérida, Mexico. Proceedings: [CEUR-WS Vol. 3708](https://ceur-ws.org/Vol-3708/).
* **CBR-LLM 2025**: Second Workshop on Case-Based Reasoning and Large Language Model Synergies, at ICCBR 2025. Proceedings: [CEUR-WS Vol. 3993](https://ceur-ws.org/Vol-3993/).
* **Memory-Based Reasoning for Responsible GenAI**: workshop at ICCBR. Proceedings in preparation.

See also [Meetings](./meetings.md) and [Textual Case-Based Reasoning](./textual_cbr.md).
