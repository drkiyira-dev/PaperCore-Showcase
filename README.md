<div align="center">

<img src="assets/papercore-logo.png" alt="PaperCore" width="240" />

# PaperCore

**Read the paper. Check the evidence. Refine the claim.**

English · [简体中文](README.zh-CN.md) · [한국어](readme-kr.md)

</div>

PaperCore is a research workspace developed by **Zhu Houzhen (朱厚臻)**. Read a paper beside the conversation, return to the original passages, and distinguish supported findings from questions that still need work.

## Current development version

**PaperCore 2.3** organizes a whole question into shared material preparation, at most two concurrent analysis tasks, and an independent final review. Follow-up questions check source versions and changed conditions before reusing earlier work. The interface supports original-document navigation, citation links, saved conversations and export.

The current 2.3 flow uses uploaded originals; required references must also be attached. External literature search is not yet integrated into this flow. Older research checkpoints cannot be resumed directly as 2.3 runs. Cloud model analysis needs separately configured providers; switching off Web search does not make analysis fully offline.

The 15-minute limit is an execution budget, **not a promise to finish or correctly answer every paper question**. Recent recorded successes involved known papers, prior checked material and targeted fixes. Blind acceptance on unseen papers and independent human evaluation remain incomplete.

## Research preview — December 26, 2026

**These experiments are offline only.** In targeted simulations, a prototype selected which parts of a figure to enlarge within a budget and verified the source before citing an earlier reading. Both mechanisms passed those simulations. The prototype failed **all nine original acceptance checks (0/9 passed)**. Trials with real data and deployment have not been approved.

A separate prototype tested how to keep research guidance distinct from evidence in a paper. It has not been connected to the application, and no records were added to the live knowledge base.

The draft evaluation plan calls for separate approval of internal research evaluation and independent blind testing. Neither has been approved or started.

## Archive recheck — December 5, 2026

After the original local test inputs were restored, **all 331 checks across the 22 affected test files passed, with zero failures and zero skips**. This includes all **189 previously skipped checks**. These figures describe the affected-file rerun, not a new full-suite result.

The archives remain local and are not uploaded to GitHub. A source-only application checkout can still skip checks when those inputs are absent. These software regression results do not establish CoreLM quality acceptance or completion of human beta acceptance.

## Research and availability

CoreLM remains a research initiative. The historical 396-example training run did not pass quality acceptance; the v1.4 member kit updates tools, not model quality. No CoreLM model has been released or deployed.

Regional accounts, budget controls and the invited beta remain separate development services. Participant acceptance and final beta release approval are pending. The November 6 provider-review deadline has expired. **Public hosting and real payments are not enabled.**

## Current interface previews

Parts of the website design draw inspiration from [Anthropic](https://www.anthropic.com/)'s website.

All four images below were newly captured in **Google Chrome on December 5, 2026**, from isolated local builds. The workspace was empty; no papers, conversations, credentials or participant accounts were loaded. These are interface previews, not evidence of a publicly hosted service.

<img src="assets/website-preview.png" alt="English website — complete page, navigation through footer (1600 × 4669)." width="1000" />

*English website — complete page, navigation through footer (1600 × 4669).*

<img src="assets/workspace-v2.jpg" alt="PaperCore 2.3 workspace — complete empty desktop homepage, shown in Chinese (1600 × 1100)." width="1000" />

*PaperCore 2.3 workspace — complete empty desktop homepage, shown in Chinese (1600 × 1100).*

<img src="assets/beta-preview.png" alt="China invited-beta website — complete local preview (1600 × 4467)." width="1000" />

*China invited-beta website — complete local preview (1600 × 4467).*

<img src="assets/yanheng-preview.png" alt="砚衡 · PaperCore 中国版 (Yanheng) — separate brand preview, not a launched service (1600 × 4010)." width="1000" />

*砚衡 · PaperCore 中国版 (Yanheng) — separate brand preview, not a launched service (1600 × 4010).*

## Project and feedback

This repository contains project descriptions and interface images only. Application source, training code, data, weights and credentials remain private.

Reading scenarios and suggestions are welcome in [Issues](https://github.com/drkiyira-dev/PaperCore-Showcase/issues). Please do not include unpublished papers, account information or API keys.

## Copyright

Copyright © 2026 朱厚臻 (Zhu Houzhen). All rights reserved.

PaperCore is proprietary software. Public display does not grant an open-source license to the software, original text or images. See [LICENSE](LICENSE).

---

<div align="center"><sub>PaperCore / Read with evidence.</sub></div>
