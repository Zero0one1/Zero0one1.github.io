---
layout: homepage
---

<p class="jump-menu"><a href="#news">News</a> · <a href="#publications">Publications</a> · <a href="#portfolio">Portfolio</a> · <a href="#experience">Experience</a> · <a href="#teaching">Teaching</a> · <a href="#service">Service</a></p>

👋 Hi, I'm Ruishi, a Ph.D. student in Computer Science at the National University of Singapore (NUS), where I am fortunate to be advised by [Prateek Saxena](https://www.comp.nus.edu.sg/~prateeks/) in the [KISP Lab](https://kisp-nus.github.io/).

I work toward **building and verifying secure software**.
My Ph.D. work focuses on **trustworthy translation of C to safe Rust with LLM agents**, making the translations correct and secure ([NDSS'27](#ndss27), [ACToR](https://arxiv.org/abs/2510.03879), [NDSS'25](https://www.ndss-symposium.org/wp-content/uploads/2025-1407-paper.pdf)).
I am now extending this to **program verification**.
Earlier, I worked on making Python-to-JavaScript translation correct ([PLDI'25](https://dl.acm.org/doi/10.1145/3729287), [FSE'23](https://dl.acm.org/doi/10.1145/3611643.3616322)) and on automated vulnerability discovery ([CCS'20](https://dl.acm.org/doi/10.1145/3372297.3423360)).
[See more about our projects.](https://kisp.comp.nus.edu.sg/projects/apt/)

**I am on the job market** (Ph.D. expected Jun 2027) for research and engineering roles. 📄 [CV](/files/CV_Ruishi_Li.pdf)
{: .callout}

Before NUS, I received my M.S. from the University of Chinese Academy of Sciences, advised by [Kai Chen](https://kaichen.org/), and my B.E. from Wuhan University.

## News

- **2026 Dec** – Released a tutorial, [*C to Verified Rust*](https://edu.kisp-lab.org/c-to-verified-rust/): memory bugs that stay exploitable after translation to safe Rust, and how Verus proofs rule them out.
- **2026 Dec** – *Safe But Not Secure* accepted to **NDSS 2027**.
- **2026 Dec** – [*ACToR*](https://github.com/kisp-nus/ACToR), our **adversarial multi-agent** C-to-Rust translator (>90% test pass rate on real-world C utilities), accepted to the **PAgE @ POPL 2027** workshop.
- **2026 Jun–Sep** – Software Engineering Intern (PhD) at **Uber**, Amsterdam.

{% include publications.html %}

## Portfolio

- **2026 Dec** – **C to verified Rust** (tutorial): a Heartbleed-style over-read and a temporal memory bug, translated to safe Rust, become memory-safe yet stay exploitable; Verus specifications and proofs rule them out. [Tutorial](https://edu.kisp-lab.org/c-to-verified-rust/) · [Code](https://github.com/Zero0one1/c-to-verified-rust-tutorial)
- **2025 Nov – now** – **CUDD in safe Rust**: agents port CUDD (71 KLoC C) to safe Rust; all 468 APIs differential-tested in lockstep against C; agent-driven formal verification in progress. [Code](https://github.com/Zero0one1/cudd-rust)
- **2024 Jul** – **Borrow checking for C**: an intermediate language that enables Rust-style borrow checking on C code.
- **2023 Dec** – **Fuzzing Rust FFI crates** (course project): detected 5 of 10 known unsoundness bugs and found 1 new one.
- **2023 Aug** – **Sound C/Rust FFI bridge**: an FFI layer for mixed C/Rust programs that guards the soundness of safe Rust.

## Experience

- **Uber**, Amsterdam – *Software Engineering Intern (PhD)*, Developer Platform, Jun–Sep 2026.
  Translated internal Python libraries to Rust and integrated them back into Python via FFI (~7× speedup).

## Teaching

Teaching Assistant, **CS3235 Computer Security**, NUS (instructor: Prateek Saxena)
- AY2022/23: designed a Rust assignment, implementing the Nakamoto protocol from a skeleton.
- AY2023/24: designed a C-to-Rust translation project, translating C programs to Rust against test cases.

## Service

- Artifact Evaluation Committee: PLDI 2026
- Journal reviewer: ACM Transactions on Software Engineering and Methodology (TOSEM), 2026

## Outside research

I enjoy swimming 🏊, squash 🎾, and pilates 🧘.
