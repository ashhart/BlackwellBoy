# BlackwellBoy's own GitHub, funding and account record

Public records checked on 7 December 2026 via GitHub's public REST API, public repository files, `blackwellboy.github.io`, `github.com/sponsors/Blackwellboy`, Hugging Face's public model API, and the [public post index](../Blackwellboy-public-post-index.md). All timestamps are UTC. Every claim below links to the underlying public commit, repository, page or X post.

This note tests BlackwellBoy's own public footprint against the standards he applies to Ash Hart and MiaLab in his [2 October article](2026-10-02-blackwellboy-article.txt), his [3 December article](2026-12-03-blackwellboy-article.txt), and his December X posts.

## 1. Account age and dormancy: "born old" and "sleeper"

In his 3 December article, BlackwellBoy highlighted two patterns as proof of a manufactured operation:

- *"The account that was born old. The GitHub account behind the projects was created in 2021 and sat dormant for five years. It was renamed in 2026 and became the brand. A five-year-old account with no history is a way of looking established without ever having been established. The age is real. The history is not."* ([3 December article](2026-12-03-blackwellboy-article.txt))
- *"The sleeper account. One persona account was created in July 2022, then sat empty for four years. It posted a handful of political and stock replies in late 2024 and early 2025, then pivoted in June 2026 and began posting around a hundred times a day."* ([3 December article](2026-12-03-blackwellboy-article.txt))

His own accounts show the same pattern:

| Account | Public record |
| --- | --- |
| **GitHub (`Blackwellboy`, user ID `76774064`)** | Created **`2020-12-30T10:16:34Z`** — more than three years before NVIDIA announced the Blackwell GPU architecture in March 2024. Zero public repositories exist until **`2026-07-08T12:37:29Z`** (`Hy3-295B-NVFP4-MTP-Dual-DGX-Spark`), **five and a half years** after account creation. [GitHub profile](https://github.com/Blackwellboy) · [GitHub user API](https://api.github.com/users/Blackwellboy) · [Earliest public repo](https://github.com/Blackwellboy/Hy3-295B-NVFP4-MTP-Dual-DGX-Spark) |
| **X (`@Blackwellboy`, joined October 2012)** | Of 3,173 indexed posts in the [public post index](../Blackwellboy-public-post-index.md), **zero** fall between `2022-12-01T11:43:21Z` and `2024-11-26T03:35:38Z` (nearly two full years, including all of 2023). The account posted 51 times in November–December 2024, 54 times across 2025, zero times between `2025-12-14` and `2026-03-24`, then **2,851 times in 2026** (89.9% of all indexed posts): 85 in June, 218 in July, 223 in August, 71 in September, 1,339 in October, 394 in November, and 481 in the first seven days of December. |

## 2. Funding and commercial positioning: "The crowd pays for the hardware"

In his 3 December article he described community-funded, agent-assisted work as a scheme: *"They have sucked in so much community money, and they're sucking money out of people to buy their own equipment, using work built by agents. That is the whole scheme in one sentence. The crowd pays for the hardware. The agents do the work. The person takes the credit."* On X he repeatedly told readers he has no financial stake in his local-AI presence: *"I don’t care about any impact on reputation as it isn’t my source of funds"* ([3 October](https://x.com/Blackwellboy/status/2106522115734397024)) and *"This isnt any sort of revenue source for me"* ([5 October](https://x.com/Blackwellboy/status/2107122401985335549)).

His own public pages solicit community donations for hardware time and advertise paid technical services:

| Surface | Verbatim public text | Source |
| --- | --- | --- |
| **GitHub Sponsors** | *"Sponsorship funds hardware time, longer soaks, and more models characterized."* | [GitHub Sponsors](https://github.com/sponsors/Blackwellboy) |
| **`laguna-s21-lab` README** | *"Support funds hardware time, longer soaks, and more models characterized"* followed by links to GitHub Sponsors and Buy Me a Coffee (`buymeacoffee.com/blackwellboy`), alongside *"the runs, analysis and writeups in this lab are executed by an AI agent (Claude) and reviewed by @Blackwellboy before publication."* | [laguna-s21-lab README](https://github.com/Blackwellboy/laguna-s21-lab/blob/main/README.md) |
| **`model-serving-minefield` README** | Lists both GitHub Sponsors (`github.com/sponsors/Blackwellboy`) and Buy Me a Coffee (`buymeacoffee.com/blackwellboy`). | [model-serving-minefield README](https://github.com/Blackwellboy/model-serving-minefield/blob/main/README.md) |
| **`blackwellboy.github.io`** | Publishes an **"Available for"** services section covering six offerings (including *"Independent claim verification"*, *"Serving and deployment diagnosis"*, and *"Quantization verification"*), links GitHub Sponsors and Buy Me a Coffee, and sets `hireable: true` on his GitHub profile. | [blackwellboy.github.io](https://blackwellboy.github.io/) · [GitHub API](https://api.github.com/users/Blackwellboy) |

## 3. AI-agent authorship across his own repositories

On 3 December he attacked MiaLab over a `Co-authored-by: Cursor` commit and *"work built by agents."* On 5 December he dismissed TensorFold with *"anyone with a few helpers and opus 5 couldn't build tensorfold 😂"* ([Original](https://x.com/Blackwellboy/status/2129272415142477998)). On 2 October he dismissed a public denial as *"All written by AI just like @MiaAI_lab posts"* ([Original](https://x.com/Blackwellboy/status/2106064566136533476)).

A scan of up to the 100 latest commits across each of his **16 non-fork public repositories** (574 commits total, read via GitHub's API on 7 December 2026) found **137 distinct commits** explicitly authored or co-authored by AI agents:

- **132 commits** carry explicit AI `Co-Authored-By:` trailers (186 trailer lines in total across squashed commits):
  - **168** `Claude Opus 5.5`
  - **5** `Claude Opus 4.8`
  - **5** `Claude Fable 5`
  - **4** `Claude`
  - **2** `Claude Fable 5.1`
  - **2** `Cursor Agent`
- **6 commits** list an AI as the **sole Git author** (`5` by `Grok` in `hermes-minefield`, and `1` by `Claude` in `qwen4-be-spark-tp2`, which also carries a `Co-Authored-By: Claude Opus 5.5` trailer).

| Repository (non-fork) | Created (UTC) | Commits scanned | AI co-authored | Sole AI author |
| --- | --- | ---: | ---: | ---: |
| `Hy3-295B-NVFP4-MTP-Dual-DGX-Spark` | `2026-07-08` | 6 | 4 | 0 |
| `MiniMax-M3-2x-DGX-Spark-stock-driver` | `2026-07-10` | 3 | 1 | 0 |
| `laguna-s21-lab` | `2026-07-25` | 57 | 5 | 0 |
| `model-serving-minefield` | `2026-07-27` | 100 | 12 | 0 |
| `Blackwellboy.github.io` | `2026-07-27` | 79 | 0 | 0 |
| `model-serving-minefield-evidence` | `2026-07-29` | 4 | 0 | 0 |
| `qwen38-27b-is-not-one-number` | `2026-08-19` | 58 | 0 | 0 |
| `hermes-minefield` | `2026-08-25` | 22 | 10 | 5 (`Grok`) |
| `hf-vanished` | `2026-09-16` | 100 | 0 | 0 |
| `little-chits` | `2026-10-01` | 100 | 68 | 0 |
| `minicpm-v47-35b-rtx5090` | `2026-10-13` | 6 | 4 | 0 |
| `DeepSeek-V4.1-Flash-1017-BLACKFOLD-TP2` | `2026-10-20` | 8 | 6 (75%) | 0 |
| `qwen4-be-spark` | `2026-12-06` | 15 | 15 (100%) | 0 |
| `qwen4-be-5090` | `2026-12-06` | 3 | 3 (100%) | 0 |
| `qwen4-be-spark-multi` | `2026-12-06` | 3 | 3 (100%) | 0 |
| `qwen4-be-spark-tp2` | `2026-12-06` | 10 | 1 | 1 (`Claude`) |

Selected primary-source commits and artifacts:

| Date (UTC) | Record | Source |
| --- | --- | --- |
| `2026-08-25T02:33:40Z` | Initial 4,368-line plugin commit in `hermes-minefield` carries `Grok` as sole Git author and committer (five commits in that repo carry `Grok` as author). | [Commit `0ffb034c`](https://github.com/Blackwellboy/hermes-minefield/commit/0ffb034c483c10d5f4dd9d65104c6162b98eabc6) |
| `2026-10-02T15:08:41Z` | In his 2 October article crediting local `CYBER-FROST 3.8` for his investigation, the Hugging Face link carries `?utm_source=chatgpt.com`. | [Saved article text](2026-10-02-blackwellboy-article.txt) |
| `2026-10-07T15:59:40Z` and `16:08:32Z` | Two PRs merged in `model-serving-minefield` three days after he ridiculed MiaLab over AI-written docs carry `Co-authored-by: Cursor Agent`. | [Commit `99a3d1a3`](https://github.com/Blackwellboy/model-serving-minefield/commit/99a3d1a364396b854f0e06acbe0b57b76e5a264b) · [Commit `9563deee`](https://github.com/Blackwellboy/model-serving-minefield/commit/9563deee4aba68679c551713273f28fb61b1e6e3) |
| `2026-10-20` to `2026-10-21` | Six of eight commits in his flagship `DeepSeek-V4.1-Flash-1017-BLACKFOLD-TP2` repo carry `Co-Authored-By: Claude Opus 5.5`. | [Commit `d905cf0b`](https://github.com/Blackwellboy/DeepSeek-V4.1-Flash-1017-BLACKFOLD-TP2/commit/d905cf0b9d126da32b9f66907454c1625d78a378) |
| `2026-12-06T19:35:54Z` | One day after mocking Ash over Opus 5, the founding commit of `qwen4-be-spark-tp2` lists `Claude` (`github.com/claude`) as sole Git author and committer, plus `Co-Authored-By: Claude Opus 5.5`. | [Commit `467fb519`](https://github.com/Blackwellboy/qwen4-be-spark-tp2/commit/467fb5191509120dc76bed575e149d1e4730cac9) |

## 4. His own repository disproves his 3 December GitHub author claim

In his 3 December article he wrote: *"GitHub stamps the author email from whoever pushed the commit."* ([3 December article](2026-12-03-blackwellboy-article.txt))

Three days later, on **`2026-12-06T19:35:54Z`**, his own account `Blackwellboy` published `Blackwellboy/qwen4-be-spark-tp2`, whose founding commit [`467fb519`](https://github.com/Blackwellboy/qwen4-be-spark-tp2/commit/467fb5191509120dc76bed575e149d1e4730cac9) is stamped by GitHub with **`Claude`** (`github.com/claude`) as author and committer — not `Blackwellboy`. Likewise, five commits pushed to `Blackwellboy/hermes-minefield` carry **`Grok`** as author and committer ([`0ffb034c`](https://github.com/Blackwellboy/hermes-minefield/commit/0ffb034c483c10d5f4dd9d65104c6162b98eabc6)–[`c27e6e5b`](https://github.com/Blackwellboy/hermes-minefield/commit/c27e6e5b1ccf6da2517a2036ea42d358ed1514d5)). His own repositories directly falsify the premise of his 3 December Git forensics argument.

## 5. His own repositories still credit both Ash Hart and MiaLab

- On **14 October**, BlackwellBoy wrote *"anything by mia is copied junk work"* ([Original](https://x.com/Blackwellboy/status/2110320972435980613)). Six days later, on **20 October**, he published `DeepSeek-V4.1-Flash-1017-BLACKFOLD-TP2`. Its `README.md` still states: *"BLACKFOLD stands on DeepSeek-AI, LibertAIDAI, turboderp, p-e-w, pqhaz, ashhart, bertholomus and the TensorFold contributors, lucataco, tonyd2wild and MiaAI-Lab."* Its `CREDITS.md` opens *"BLACKFOLD puts together other people's work"* and explicitly credits `ashhart` (TensorFold), `MiaAI-Lab` (two-rail and matched-clock notes), and `Mia-AiLab` (earlier EXL3 tensor layout and per-tensor bitrates). [BLACKFOLD README](https://github.com/Blackwellboy/DeepSeek-V4.1-Flash-1017-BLACKFOLD-TP2/blob/main/README.md) · [BLACKFOLD CREDITS](https://github.com/Blackwellboy/DeepSeek-V4.1-Flash-1017-BLACKFOLD-TP2/blob/main/CREDITS.md)
- `Blackwellboy/laguna-s21-lab/README.md` (last pushed 21 November 2026) also still credits `MiaAI-Lab` in its Credits section. [laguna-s21-lab README](https://github.com/Blackwellboy/laguna-s21-lab/blob/main/README.md)
- On **6 December at `15:06:37Z`** — eleven minutes before telling a third party on X they had been *"bot swarmed by ash"* (`15:17:30Z`) — BlackwellBoy modified his Hugging Face model `BlackwellBoy/DeepSeek-V4.1-Flash-1017-BLACKFOLD-EXL3-2.9bpw-TP2`, which carries `gated: auto` and the `tensorfold` tag. [Hugging Face model API](https://huggingface.co/api/models/BlackwellBoy/DeepSeek-V4.1-Flash-1017-BLACKFOLD-EXL3-2.9bpw-TP2)

## 6. Double standards on rapid multi-repo PRs, removed limits and public corrections

- **Eleven repos merged in 75 seconds:** In his 3 December article, he treated three PRs merged across three MiaLab repos within 60 seconds as evidence of an automated operation (*"That is not a person tidying up over a weekend. That is a switch being flipped"*). On **21 November 2026**, between `18:39:24Z` and `18:40:39Z` (**75 seconds**, nine of them within 60 seconds), BlackwellBoy's own account merged secret-scanning PRs across **eleven separate repositories** (`hf-vanished`, `hermes-minefield`, `model-serving-minefield`, `Blackwellboy.github.io`, `DeepSeek-V4.1-Flash-1017-BLACKFOLD-TP2`, `minicpm-v47-35b-rtx5090`, `qwen38-27b-is-not-one-number`, `model-serving-minefield-evidence`, `laguna-s21-lab`, `MiniMax-M3-2x-DGX-Spark-stock-driver`, and `Hy3-295B-NVFP4-MTP-Dual-DGX-Spark`), followed by a twelfth (`little-chits`) at `18:45:18Z`. [First (`18:39:24Z`)](https://github.com/Blackwellboy/hf-vanished/commit/a1f90233812f9d12f3807030b3643851ad7c2b51) · [Eleventh (`18:40:39Z`)](https://github.com/Blackwellboy/Hy3-295B-NVFP4-MTP-Dual-DGX-Spark/commit/b201725e4b97d4aadbae063e97dd2384e44ced4e)
- **Removed numbers and limits sections:** His `about.html` states *"Negative results and corrections stay visible instead of being cleaned out of the story."* On 6–7 December, commits on his new `qwen4-be-*` repos removed earlier Q6_K benchmark numbers from the GPTQ README ([`1279e162`](https://github.com/Blackwellboy/qwen4-be-spark/commit/1279e162ee61063ec38d958193e5dcadcc39cbc7): *"Only numbers measured on the published file"*) and removed Limits sections ([`99c3b2d0`](https://github.com/Blackwellboy/qwen4-be-spark/commit/99c3b2d07a7d10bf6b8208a8222393f525e1cd28): *"drop Limits"*; [`0a3719ec`](https://github.com/Blackwellboy/qwen4-be-5090/commit/0a3719ecf65027c38d36f4f1e319313970cee2c8): *"drop the model-limits section"*).
- **Published forensic motto vs. X conduct:** His `hf-vanished` README opens with *"Facts. Timestamps. Sources. Hashes. Correlation ≠ causation."* On 2 October he wrote *"Pick the single biggest factual error...show the receipt and I’ll correct it."* ([Original](https://x.com/Blackwellboy/status/2106051998328230338)). As of 7 December, neither his false Git author-email claim nor any of his unsupported accusations against Ash, MiaLab, or the twelve accounts he called bots has been corrected on `blackwellboy.github.io/corrections.html` or X. [Corrections page](https://blackwellboy.github.io/corrections.html)
