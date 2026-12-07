---
layout: default
title: "Horizon Summary: 2026-12-07"
date: 2026-12-07
lang: ko
---

> 26개의 콘텐츠 중 9개의 중요한 정보가 선별되었습니다.

---

1. [Tencent's Open-Source Models Solve Open Math Problems Using Lean](#item-1) ⭐️ 8.0/10
2. [NSA weighing restrictions on AI-powered cryptography work](#item-2) ⭐️ 8.0/10
3. [Datasette Apps - build custom HTML+JS apps against your data in Datasette (Datasette Advent Day 6)](#item-3) ⭐️ 8.0/10
4. [LLM UI smells and how to avoid them](#item-4) ⭐️ 7.0/10
5. [Cracking the cryptogram in a Zürich law firm's window](#item-5) ⭐️ 7.0/10
6. [How fast can you break an elliptic curve?](#item-6) ⭐️ 7.0/10
7. [Claude now burns your own tokens preparing bug reports for Anthropic](#item-7) ⭐️ 7.0/10
8. [Lutnick Meddled in Nvidia Probes So Much That His Deputies Went to FBI](#item-8) ⭐️ 6.0/10
9. [Apple could build an App Store for AI agents](#item-9) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Tencent's Open-Source Models Solve Open Math Problems Using Lean](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent released its open-source Hy4 models and HyProver multi-agent system, which successfully solved 65 open mathematical problems out of 140 benchmark challenges. The standalone Hy4 model solved 52 problems directly, while the remaining 13 were solved when paired with the HyProver theorem-proving system. This breakthrough demonstrates that open-source AI models can serve as reliable research assistants for complex scientific tasks when integrated with formal verification tools. It highlights the growing utility of trial-and-error feedback loops in expanding the boundaries of AI-driven mathematical discovery. The Hy4 flagship model utilizes a Mixture-of-Experts architecture with 770 billion total parameters and 49 billion active parameters per token. The system leverages the Lean theorem prover as a verification feedback loop to ensure logical consistency and correctness during the reasoning process.

hackernews · iamjs · 12월6일 16:04 · [커뮤니티 토론](https://news.ycombinator.com/item?id=50784883)

**배경 지식**: Lean is an open-source proof assistant and functional programming language used for software verification and formalizing mathematical proofs. Multi-agent systems like HyProver coordinate specialized AI agents to collaborate on tasks such as literature searches, problem reformulation, and conjecturing.

<details><summary>참고 링크</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lean_theorem_prover">Lean theorem prover</a></li>
<li><a href="https://github.com/Tencent-Hunyuan/Hyra-results/tree/main/AI4Science/hyprover">Hyra-results/AI4Science/hyprover at main · Tencent-Hunyuan ...</a></li>
<li><a href="https://huggingface.co/tencent/Hy4">tencent / Hy 4 · Hugging Face</a></li>

</ul>
</details>

**커뮤니티 토론**: Community members expressed amazement at the results given that Hy4's baseline intelligence index trails behind some competitors, while emphasizing that Lean's trial-and-error feedback loop was the true driving force behind solving the problems. Some participants also noted that even smaller open-source models could achieve notable mathematical discoveries when equipped with proper harness frameworks.

**태그**: `#Artificial Intelligence`, `#Mathematics`, `#Theorem Proving`, `#Open Source Models`, `#Lean`

---

<a id="item-2"></a>
## [NSA weighing restrictions on AI-powered cryptography work](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

The NSA is reportedly weighing restrictions on AI-driven cryptography research, sparking intense discussion among technologists regarding security, sovereignty, and the future of encryption.

hackernews · m-hodges · 12월6일 20:29 · [커뮤니티 토론](https://news.ycombinator.com/item?id=50787397)

**태그**: `#NSA`, `#Cryptography`, `#Artificial Intelligence`, `#Cybersecurity`, `#Public Policy`

---

<a id="item-3"></a>
## [Datasette Apps - build custom HTML+JS apps against your data in Datasette (Datasette Advent Day 6)](https://simonwillison.net/2026/Dec/6/datasette-apps/) ⭐️ 8.0/10

Simon Willison introduces Datasette Apps, a new plugin enabling users to build custom sandboxed HTML and JavaScript applications that query attached databases directly within Datasette.

rss · Simon Willison · 12월6일 21:40

**태그**: `#datasette`, `#javascript`, `#html`, `#data-visualization`, `#plugins`

---

<a id="item-4"></a>
## [LLM UI smells and how to avoid them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) ⭐️ 7.0/10

A widely discussed guide originally intended for AI agents identifies common anti-patterns in LLM-generated user interfaces and discusses how to avoid them.

hackernews · supermatt · 12월6일 13:36 · [커뮤니티 토론](https://news.ycombinator.com/item?id=50783703)

**태그**: `#AI`, `#UI/UX`, `#LLM`, `#Design`, `#Web Development`

---

<a id="item-5"></a>
## [Cracking the cryptogram in a Zürich law firm's window](https://www.dogatekin.com/blog/zurich-cryptogram/) ⭐️ 7.0/10

An analysis and walkthrough of cracking a mysterious cryptogram found in the window of a Zürich law firm.

hackernews · thetrustworthy · 12월6일 16:20 · [커뮤니티 토론](https://news.ycombinator.com/item?id=50785014)

**태그**: `#cryptography`, `#puzzles`, `#ciphers`, `#recreational-programming`

---

<a id="item-6"></a>
## [How fast can you break an elliptic curve?](https://ecdlp.live/) ⭐️ 7.0/10

An interactive platform exploring elliptic curve discrete logarithm problems sparked a discussion on the practical costs of breaking curves with varying security bits.

hackernews · grittygrease · 12월6일 17:44 · [커뮤니티 토론](https://news.ycombinator.com/item?id=50785772)

**태그**: `#Cryptography`, `#Elliptic Curves`, `#Security`, `#Blockchain`

---

<a id="item-7"></a>
## [Claude now burns your own tokens preparing bug reports for Anthropic](https://twitter.com/game00dev/status/2129709935953076495) ⭐️ 7.0/10

Users discuss a recent Claude update that automatically consumes user tokens to draft and send bug reports and feedback to Anthropic.

hackernews · bennydog224 · 12월6일 22:53 · [커뮤니티 토론](https://news.ycombinator.com/item?id=50788769)

**태그**: `#Claude`, `#Anthropic`, `#AI`, `#Privacy`, `#Token Consumption`

---

<a id="item-8"></a>
## [Lutnick Meddled in Nvidia Probes So Much That His Deputies Went to FBI](https://newrepublic.com/post/218584/lutnick-intefered-nvidia-probes-deputies-fbi) ⭐️ 6.0/10

Reports allege that Howard Lutnick interfered so heavily in Nvidia regulatory probes that his deputies felt compelled to report the actions to the FBI.

hackernews · cdrnsf · 12월6일 20:21 · [커뮤니티 토론](https://news.ycombinator.com/item?id=50787332)

**태그**: `#politics`, `#nvidia`, `#regulation`, `#corruption`, `#government`

---

<a id="item-9"></a>
## [Apple could build an App Store for AI agents](https://www.theverge.com/ai-artificial-intelligence/1051081/apple-ai-agent-app-store) ⭐️ 6.0/10

Reports suggest Apple is considering creating a dedicated App Store section or platform for third-party AI agents integrated with Siri.

rss · The Verge Tech · 12월6일 19:11

**태그**: `#Apple`, `#AI Agents`, `#App Store`, `#Siri`, `#Artificial Intelligence`

---