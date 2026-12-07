---
title: CBR and Large Language Models
---

# CBR and Large Language Models

This page collects current work on combining Case-Based Reasoning (CBR) with Large Language Models (LLMs) and other generative AI. The research runs in two directions:

* **CBR for LLMs**: cases, case-based memory, retrieval and adaptation make LLM-based systems more reliable, explainable and efficient.
* **LLMs for CBR**: LLMs help build, run and maintain CBR systems, such as acquiring knowledge for the knowledge containers or working inside the 4R cycle (Retrieve, Reuse, Revise, Retain).

The categories below follow the research directions identified by the CBR-LLM working group. Each entry appears under the category it contributes to most. Many papers touch several.

**Contributing:** this list is maintained by the CBR community. To add a paper, open a pull request on [GitHub](https://github.com/CaseBasedReasoning/casebasedreasoning.github.io) that edits `cbr_llm.md`, or open an issue with the reference.

*Last updated: December 2026*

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

* K. Hatalis, D. Christou, V. Kondapalli (2025). [Review of Case-Based Reasoning for LLM Agents: Theoretical Foundations, Architectural Components, and Cognitive Integration](https://arxiv.org/abs/2504.06943). arXiv:2504.06943.
* H. Zhan, Y. Wu, J. Ding, B. Xu, L. Yang, H. Lin (2025). Case-Based Reasoning in Generative Agents: Review and Prospect. *ICCBR 2025*, pp. 172–186. Springer.
* M. W. Floyd, D. Leake, D. H. Ménager, I. D. Watson, K. Wilkerson (2025). Levels of AI Memory – and Case-Based Ways for LLMs to Ascend Them. *ICCBR 2025 Workshops*, [CEUR-WS Vol. 3993](https://ceur-ws.org/Vol-3993/), pp. 2–14.
* M. Pink, Q. Wu, V. A. Vo, J. Turek, J. Mu, A. Huth, M. Toneva (2025). [Position: Episodic Memory is the Missing Piece for Long-Term LLM Agents](https://arxiv.org/abs/2502.06975). arXiv:2502.06975.
* K. J. Hammond, D. B. Leake (2023). Large Language Models Need Symbolic AI. *NeSy 2023*, CEUR-WS Vol. 3432, pp. 204–209.

## Case-Based Memory and Guided Generation

**CBR for LLMs.** Cases as long-term or episodic memory for LLMs and LLM agents, reuse of successful prompts and their completions, and case-based guidance of multi-step generation, planning and agentic workflows.

*Open challenges:* aligned prompts, context window limits, domain and adaptation knowledge.

* S. Guo, C. Deng, Y. Wen, et al. (2024). [DS-Agent: Automated Data Science by Empowering Large Language Models with Case-Based Reasoning](https://arxiv.org/abs/2402.17453). *ICML 2024*.
* P. Anokhin, N. Semenov, A. Sorokin, D. Evseev, A. Kravchenko, M. Burtsev, E. Burnaev (2025). AriGraph: Learning Knowledge Graph World Models with Episodic Memory for LLM Agents. *IJCAI 2025*, pp. 12–20.
* Z. Fountas, M. Benfeghoul, A. Oomerjee, F. Christopoulou, G. Lampouras, H. Bou-Ammar, J. Wang (2025). Human-Inspired Episodic Memory for Infinite Context LLMs. *ICLR 2025*.

## Accuracy and Dehallucination

**CBR for LLMs.** Grounding LLM output in retrieved cases: case-based retrieval-augmented generation (RAG), multi-level and fine-grained retrieval, and using case structure to validate output and repair hallucinations.

*Open challenges:* validation requirements, relevance and precision in generation.

* N. Wiratunga, R. Abeyratne, L. Jayawardena, et al. (2024). CBR-RAG: Case-Based Reasoning for Retrieval Augmented Generation in LLMs for Legal Question Answering. *ICCBR 2024*, LNCS 14775, pp. 445–460. Springer.
* B. Feng, H. Gao, P. Zhang, et al. (2024). CBR-Ren: A Case-Based Reasoning Driven Retriever-Generator Model for Hybrid Long-Form Numerical Reasoning. *ICCBR 2024*, LNCS 14775, pp. 111–126. Springer.
* M. Minor, E. Kaucher (2024). Retrieval Augmented Generation with LLMs for Explaining Business Process Models. *ICCBR 2024*, LNCS 14775, pp. 175–190. Springer.
* K. Wilkerson, D. Leake (2025). Case Hallucinations and Steps Toward Repair. *ICCBR 2025 Workshops*, [CEUR-WS Vol. 3993](https://ceur-ws.org/Vol-3993/), pp. 43–54.
* L. Yin, D. Leake (2026). Capturing LLM Cases for RAG Reuse. *Workshop on Memory-Based Reasoning for Responsible GenAI, ICCBR 2026*. In press.

## Explainability and Trust

**Both directions.** Cases as explanations for LLM output, and LLMs that enrich, personalise or combine case-based explanations with other kinds of explanation.

*Open challenges:* interpretability and trust in generation, explanation enrichment, combined XAI strategies.

* M. Caro-Martínez, J. A. Recio-García, B. Díaz-Agudo, J. Darias, N. Wiratunga, K. Martin, A. Wijekoon, I. Nkisi-Orji, D. Corsar, P. Pradeep, D. Bridge, A. Liret (2024). iSee: A Case-Based Reasoning Platform for the Design of Explanation Experiences. *Knowledge-Based Systems* 302:112305.
* E. Queipo-de-Llano, M. Ciurcau, A. Paz-Olalla, et al. (2024). Explainable Classification System for Hip Fractures: A Hybrid CBR+LLM Surrogate Approach. *ICCBR 2024 Workshops*, [CEUR-WS Vol. 3708](https://ceur-ws.org/Vol-3708/), pp. 65–80.
* Q. Z. Chen, A. X. Zhang (2023). [Case Law Grounding: Using Precedents to Align Decision-Making for Humans and AI](https://arxiv.org/abs/2310.07019). arXiv:2310.07019.

## Operational Efficiency

**CBR for LLMs.** Compact, task-relevant cases to reduce prompt size and model calls, case-based distillation, and fine-tuning smaller models on structured cases.

*Open challenge:* computational complexity and size of LLMs.

This category is still largely open. Contributions are especially welcome.

## LLMs for CBR

**LLMs for CBR.** LLMs as knowledge engineers that fill the knowledge containers (vocabulary, cases, similarity and adaptation knowledge), LLMs inside steps of the 4R cycle, and LLMs that turn CBR results into readable output.

*Open challenges:* the knowledge acquisition bottleneck, specialisation of CBR algorithms to particular domains.

* F. Brand, L. Malburg, R. Bergmann (2024). Large Language Models as Knowledge Engineers. *ICCBR 2024 Workshops*, [CEUR-WS Vol. 3708](https://ceur-ws.org/Vol-3708/), pp. 3–18.
* K. Wilkerson, D. Leake (2024). On Implementing Case-Based Reasoning with Large Language Models. *ICCBR 2024*, LNCS 14775, pp. 404–417. Springer.
* M. Lenz, R. Bergmann (2023). Case-Based Adaptation of Argument Graphs with WordNet and Large Language Models. *ICCBR 2023*, LNCS 14141, pp. 263–278. Springer.

## Workshops and Events

* **CBR-LLM 2024**: Workshop on Case-Based Reasoning and Large Language Model Synergies, at ICCBR 2024, Mérida, Mexico. Proceedings: [CEUR-WS Vol. 3708](https://ceur-ws.org/Vol-3708/).
* **CBR-LLM 2025**: Second Workshop on Case-Based Reasoning and Large Language Model Synergies, at ICCBR 2025. Proceedings: [CEUR-WS Vol. 3993](https://ceur-ws.org/Vol-3993/).
* **Memory-Based Reasoning for Responsible GenAI**: workshop at ICCBR. Proceedings in preparation.

See also [Meetings](./meetings.md) and [Textual Case-Based Reasoning](./textual_cbr.md).
