# Changelog

This GitHub repository begins with the current stable public state of ARGUS. Earlier protocol history is documented on https://www.argus-protocol.org.

## 2026-12-15 — ARGUS plugin for Claude 1.0.0

- Adds `plugin/`, a Claude directory plugin named `argus-protocol`, displayed as ARGUS Protocol (the name ARGUS is reserved in the directory), packaging ARGUS Skill 1.0.0 (target protocol ARGUS V5.1.0) with `.claude-plugin/plugin.json`, an English README, a licence file and an icon.
- The Skill files in `plugin/skills/argus/` are byte-identical to `skill/V1.0.0/argus/`; the protocol and the wrapper are unchanged.
- Licensing decision: the Skill wrapper and the plugin are published under CC BY-SA 4.0, like the protocol.
- The plugin package has its own version number, independent of the protocol and wrapper versions.
- `plugin/PRIVACY.md`: privacy policy of the plugin (it collects and transmits nothing). `plugin.json` links it, with the Skill page as documentation and the contact page as support.
- `.gitattributes`: the default rule now reads `* text=auto eol=lf`, so files installed from the directory match the validated files on every platform.

## 2026-09-17 — ARGUS Skill 1.0.0

- First stabilized public boundary of the generic ARGUS execution wrapper, targeting ARGUS V5.1.0.
- Separates site-specific Case Study, publication-synthesis and editorial-pipeline conventions from the public wrapper.
- Requires Step 8 corrections that affect Step 7.c mechanisms to propagate into the terminal judgment.
- Hardens the Level 2 / Level 3 execution boundary by requiring effective convergence rather than defect accumulation, with a symmetric demonstration when Level 2 is retained.
- Adds inter-pass state integrity for explicitly frozen findings in multi-pass adjudication, confrontation and consolidation.
- Records 0.7.0 as an unpublished development branch whose publication-specific work was separated before 1.0.0.
- Canonical ZIP: 86,210 bytes; SHA-256 `8e48404edfc95371191825ca77a06c5ce7b62dba71aa85aff415dd2e6a321cef`.

## 2026-09-02 — ARGUS Protocol V5.1.0

- Minor protocol release adding the modal constancy control without changing V5.0.0 categories, thresholds, proof standard or overall procedure.
- Adds a Step 2 modal map and a Step 6 directional test for directional modal retraction.
- Excludes consistent restraint, acknowledged revision and scope partition from defect findings.
- Propagates the new control into Steps 7.a and 7.b; ARGUS Light remains unchanged and does not include the control.
- Published in six languages; French remains the normative source.

## 2026-09-02 — ARGUS Skill 0.6.0

- Stable wrapper targeting ARGUS V5.1.0.
- Formalizes analyst provenance as model, version/build and provider-labelled reasoning intensity, while retaining host and execution-regime metadata.
- Adds restitution guidance for modal-constancy verdicts close to the acknowledged-revision / disguised-retraction boundary.
- Final ZIP uses portable POSIX entry separators and was successfully accepted by Claude.
- Canonical ZIP: 83,231 bytes; SHA-256 `949a375fc3a52b1c402e4026e843cb58a2a5d935253cf4fb3da6324f170ce817`.

## 2026-08-26 — ARGUS Skill 0.5.0

- Controlled migration from Skill 0.4.3 targeting ARGUS V5.0.0; the normative protocol is unchanged.
- Clarifies neutral input: ARGUS does not require a user-supplied analytical question, hypothesis or prior orientation.
- Adds execution metadata for model, host and execution regime.
- Distinguishes wrapper execution from context-only execution.
- Adds publication-layer rules for ARGUS Case Studies without creating a new analytical mode.
- Adds a dedicated wrapper version history.
- Migration passed the complete non-regression control set and final independent audit.

## 2026-08-22 — ARGUS Skill 0.4.3

- Technical portability update targeting ARGUS V5.0.0; the normative protocol is unchanged.
- External source references use Markdown links such as `[S1](URL)` when a usable URL is available, while retaining plain `[S1]` for supplied pieces without a URL.
- The output header can preserve the original or canonical URL of the analyzed object when it is explicitly available.
- Terminal checks now verify portable source links and analyzed-object URLs before delivery.
- The packaged Skill passed structural validation before publication.

## 2026-08-21 — ARGUS Protocol V5.0.0

- Stable V5.0.0 protocol published in six languages.
- Normative French source frozen and checksummed.
- Protocol execution requirements expressed in terms of effective context, output capacity, document ingestion and persistence of instructions rather than a fixed token threshold.
- Corpus, primary-source fidelity, external verification, omission analysis, interpretive-closure classification and quantitative-control rules consolidated in the stable V5 line.

## 2026-08-21 — ARGUS Skill 0.4.2

- Stable execution wrapper targeting ARGUS V5.0.0.
- Wrapper/protocol versioning kept separate.
- Final corrections harden scope handling, Appendix 4 Test A activation and Step 3.E omission controls.
- Tested with ChatGPT 5.6 and Claude Opus 5.
- Known non-substantive limitation: ChatGPT 5.6 may render some Markdown bullet lists with a marker other than the protocol-preferred hyphen.
