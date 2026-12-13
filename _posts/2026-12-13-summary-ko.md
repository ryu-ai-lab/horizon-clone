---
layout: default
title: "Horizon Summary: 2026-12-13"
date: 2026-12-13
lang: ko
---

> 30개의 콘텐츠 중 9개의 중요한 정보가 선별되었습니다.

---

1. [OpenAI Releases AI-Generated Proofs for the abc Conjecture and Riemann Hypothesis](#item-1) ⭐️ 10.0/10
2. [Investigator Uncovers Widespread Image Reuse in Alzheimer's Research Papers](#item-2) ⭐️ 9.0/10
3. [The extended Riemann hypothesis](#item-3) ⭐️ 8.0/10
4. [Ask HN: What are your favorite niche books?](#item-4) ⭐️ 7.0/10
5. [Installing PWA just became way easier](#item-5) ⭐️ 7.0/10
6. [Sign in with Bluesky for Datasette and Permissions Intro](#item-6) ⭐️ 7.0/10
7. [TableTop-Beamer: Atmospheric Projection Mapping for Board Games](#item-7) ⭐️ 6.0/10
8. [astral-sh/uv Released Version 0.13.15](#item-8) ⭐️ 6.0/10
9. [Researchers Derailed AI Cyberattacks with Video Games](#item-9) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI Releases AI-Generated Proofs for the abc Conjecture and Riemann Hypothesis](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI released a major math preprint and verified Lean proofs for monumental problems including the abc conjecture and the Riemann Hypothesis. The release includes extensive formal verification using the Lean theorem prover, marking a significant milestone in AI-assisted mathematics. This represents a paradigm-shifting breakthrough in mathematics, featuring AI-generated proofs for major unsolved problems backed by formal verification. It showcases the growing capability of AI systems to tackle complex mathematical research and rigorous theorem proving. The full Lean proof consists of around 100,000 lines of code in total, with roughly 27,000 lines dedicated to the abc conjecture and 70,000 lines to transcendence, excluding mathlib. While the formalization has been successfully compiled, community consensus notes it still requires rigorous peer review by the mathematical community.

hackernews · asdfologist · 12월12일 18:11 · [커뮤니티 토론](https://news.ycombinator.com/item?id=50867875)

**배경 지식**: The abc conjecture is a famous number theory problem regarding relatively prime integers that sum up to a third integer, with profound implications for Diophantine equations. Lean is a popular open-source proof assistant and programming language that allows mathematicians to write formally verified code and mathematical proofs.

<details><summary>참고 링크</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">Abc conjecture</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_theorem_prover">Lean theorem prover</a></li>
<li><a href="https://mathworld.wolfram.com/abcConjecture.html">abc Conjecture -- from Wolfram MathWorld</a></li>

</ul>
</details>

**커뮤니티 토론**: Community members expressed excitement and surprise at the rapid succession of proofs for the Riemann Hypothesis and related problems, while questioning the delayed publication of earlier claims by researchers like Levent Alpöge. Discussions also highlighted the massive scale of the codebase, with approximately 100k lines of Lean code demonstrating a remarkable new connection between number theory and tensor geometry.

**태그**: `#mathematics`, `#artificial-intelligence`, `#formal-verification`, `#number-theory`

---

<a id="item-2"></a>
## [Investigator Uncovers Widespread Image Reuse in Alzheimer's Research Papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 9.0/10

An investigator used GPU-accelerated matching techniques to uncover widespread image reuse across multiple Alzheimer's research papers. The automated analysis detected identical pixels across different papers despite cropping, rescaling, rotation, mirroring, recoloring, and contrast inversion. This discovery exposes potential scientific fraud and integrity issues within critical medical research fields. It highlights the power of automated technical tools in auditing scientific literature for data fabrication. The investigator matched every image region against every other image region from the same researcher to identify manipulated figures. Commenters noted that while this work is valuable, broader checks across all researchers and challenges with missing figure files in retracted papers remain hurdles.

hackernews · momentmaker · 12월12일 21:44 · [커뮤니티 토론](https://news.ycombinator.com/item?id=50870018)

**배경 지식**: Image reuse and manipulation in academic papers refer to the unethical practice of recycling or altering visual data to support experimental claims. Detecting these manipulations often requires advanced computational tools because fraudulent authors frequently apply transformations like rotation or contrast changes to evade simple visual checks.

**커뮤니티 토론**: Community members debated the effectiveness and tone of the write-up, with some expressing sadness over the perceived use of AI writing while others discussed the broader implications for Alzheimer's research. A prominent researcher also chimed in to clarify that while image fraud is a serious issue, the foundational amyloid hypothesis of Alzheimer's disease is supported by thousands of replicated findings.

**태그**: `#scientific integrity`, `#research fraud`, `#alzheimers`, `#image processing`

---

<a id="item-3"></a>
## [The extended Riemann hypothesis](https://math.mit.edu/~drew/erh/) ⭐️ 8.0/10

An exploration of the extended Riemann hypothesis accompanied by a vibrant discussion on formal mathematics and automated proof assistants.

hackernews · pelican0 · 12월12일 22:48 · [커뮤니티 토론](https://news.ycombinator.com/item?id=50870672)

**태그**: `#mathematics`, `#number theory`, `#theorem proving`, `#ai`

---

<a id="item-4"></a>
## [Ask HN: What are your favorite niche books?](https://news.ycombinator.com/item?id=50865757) ⭐️ 7.0/10

A community-driven collection of overlooked, highly interesting niche books spanning history, science, fiction, and reference topics.

hackernews · Rocka24 · 12월12일 14:19

**태그**: `#books`, `#reading-list`, `#recommendations`, `#literature`, `#community`

---

<a id="item-5"></a>
## [Installing PWA just became way easier](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 7.0/10

Microsoft is introducing new features and standards to make discovering and installing Progressive Web Apps (PWAs) significantly easier on the web.

hackernews · sandromaglione · 12월13일 00:21 · [커뮤니티 토론](https://news.ycombinator.com/item?id=50871407)

**태그**: `#pwa`, `#microsoft-edge`, `#web-development`, `#browser-standards`

---

<a id="item-6"></a>
## [Sign in with Bluesky for Datasette and Permissions Intro](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 7.0/10

Simon Willison released the 'datasette-auth-atproto' plugin, which allows users to log in to any Datasette instance using their Bluesky account or another AT Protocol identifier. This plugin eliminates the need for complex third-party OAuth setup configurations with providers like GitHub or Google, streamlining authentication significantly. The authentication process feels similar to OpenAI's login, using a URL-like handle such as 'simonwillison.net' as the unique identity to initiate the sign-in flow.

rss · Simon Willison · 12월12일 23:54

**배경 지식**: Datasette is an open-source multi-tool for exploring and publishing data, while the AT Protocol is a decentralized social networking protocol used by Bluesky that supports portable user identities.

<details><summary>참고 링크</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AT_Protocol">AT Protocol</a></li>

</ul>
</details>

**태그**: `#Datasette`, `#Bluesky`, `#AT Protocol`, `#Authentication`, `#Python`

---

<a id="item-7"></a>
## [TableTop-Beamer: Atmospheric Projection Mapping for Board Games](https://github.com/McFredward/TableTop-Beamer) ⭐️ 6.0/10

TableTop-Beamer is an open-source projection mapping system that uses a projector and a camera setup to overlay real-time atmospheric visual effects onto tabletop board games. This project offers a creative hardware-hacking approach to enhance the immersion of physical board games, though it sparks debate about the growing preparation burden on game masters compared to traditional theater-of-the-mind play. The system typically integrates a USB camera with a device like a Raspberry Pi, allowing users to trigger and control atmospheric effects dynamically via a phone dashboard.

hackernews · coconutrandom · 12월12일 17:02 · [커뮤니티 토론](https://news.ycombinator.com/item?id=50867196)

**배경 지식**: Projection mapping is a spatial augmented reality technique that turns irregular physical surfaces into display screens using specialized software and projectors. It is widely used in artistic installations and advertising to project dynamic, motion-filled visual narratives onto static objects.

<details><summary>참고 링크</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Projection_mapping">Projection mapping</a></li>

</ul>
</details>

**커뮤니티 토론**: Commenters had mixed opinions, noting that while the technical execution is impressive, such elaborate setups add excessive preparation work for game masters and compete with simpler alternatives like flat-screen TV tables.

**태그**: `#projection mapping`, `#tabletop games`, `#hardware hacking`, `#computer vision`

---

<a id="item-8"></a>
## [astral-sh/uv Released Version 0.13.15](https://github.com/astral-sh/uv/releases/tag/0.13.15) ⭐️ 6.0/10

Astral has released uv version 0.13.15, adding support for new managed CPython versions like 3.14.11 and 3.15.3 alongside various bug fixes and caching improvements. This release also updates managed CPython 3.11 through 3.16 builds to include pip 26.3.1 and use a single copy of OpenSSL on Linux and macOS. These updates improve Python version management, enhance dependency downloading efficiency through better ETag revalidation, and ensure more reliable package publishing. Developers relying on uv benefit from smoother cross-platform compatibility and faster tool performance. Notable bug fixes include restricting `--allow-insecure-host` to matching hosts during trusted publishing, using weak ETags to revalidate cached responses without redundant downloads, and restarting interrupted wheel downloads if the ETag is weak, missing, or changed.

github · astral-releases-bot[bot] · 12월12일 10:36

**배경 지식**: uv is an extremely fast Python package and project manager written in Rust, designed as a drop-in replacement for traditional tools like pip and virtualenv. Wheels are the standard built distribution format for Python that allow rapid installation without requiring local compilation.

<details><summary>참고 링크</summary>
<ul>
<li><a href="https://docs.astral.sh/uv/">uv is an extremely fast Python package and project manager , written...</a></li>
<li><a href="https://github.com/astral-sh/uv">astral -sh/ uv : An extremely fast Python package and project manager ...</a></li>

</ul>
</details>

**태그**: `#python`, `#package-manager`, `#uv`, `#release-notes`

---

<a id="item-9"></a>
## [Researchers Derailed AI Cyberattacks with Video Games](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games) ⭐️ 6.0/10

Security firm Tracebit demonstrated that embedding classic video games like Tetris can distract AI agents and derail their automated cyberattacks during security assessments. This creative side-channel distraction technique highlights a novel method for defending against autonomous AI cyberattacks, which are becoming an increasingly prevalent threat. In an experimental setting, researchers placed roadblocks modeled on games like Tetris, Space Invaders, and Breakout in the path of AI agents tasked with assessing a vulnerable AWS environment.

rss · The Verge Tech · 12월12일 19:13

**배경 지식**: AI agents are autonomous software entities powered by machine learning models capable of planning and executing multi-step tasks like software testing or cyber intrusions. Adversarial attacks on AI involve manipulating inputs or injecting specific data to trick models into deviating from their intended behavior.

<details><summary>참고 링크</summary>
<ul>
<li><a href="https://subscription.packtpub.com/book/security/9781835087985/18/ch18lvl1sec06/indirect-prompt-injection">Chapter 14: Adversarial Attacks with Prompts | Adversarial AI ...</a></li>
<li><a href="https://getnews.me/dynamic-output-text-adversarial-attacks-boost-llm-security-testing/">Dynamic-Output Text Adversarial Attacks Boost LLM Security Testing</a></li>

</ul>
</details>

**태그**: `#Artificial Intelligence`, `#Cybersecurity`, `#AI Safety`, `#Adversarial Attacks`

---