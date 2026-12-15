# ARGUS Protocol

**ARGUS** (*Analytical Rigor Guided by a Universal and Systematic protocol*) is an open, versioned protocol for the critical analysis of argumentative texts. This plugin packages the ARGUS Skill, the execution wrapper that lets Claude apply the published protocol step by step and declare what it did.

- **Protocol:** ARGUS V5.1.0
- **Skill wrapper:** 1.0.0
- **Author:** François Vadrot
- **Website:** https://www.argus-protocol.org
- **Source:** https://github.com/argus-analysis/argus

## What it does

An ARGUS analysis examines a text's integrity, framing, presuppositions, argument structure, sources, omissions, standards of proof, quantitative claims and interpretive closure, then states a bounded final judgment. The procedure is fixed in advance, so two analyses made with the same version can be compared and audited.

The Skill supports four uses:

- a full analysis of one argumentative text;
- **ARGUS Light**, a shorter execution defined by the protocol;
- **ARGUS-Corpus**, for several related texts;
- a fidelity check of a secondary text against an available primary source.

## How to use it

The Skill activates only on an explicit request. An ordinary summary or critique does not trigger it.

> Analyze this text with ARGUS.

> Analyze this text with ARGUS Light.

> Analyze these texts as a corpus with ARGUS.

Paste the text or attach the document. For an analysis independent of earlier ones, start a new conversation.

## What the plugin contains and runs

The plugin contains one Skill and its reference files, all plain Markdown:

- `skills/argus/SKILL.md`: execution instructions;
- `skills/argus/references/argus-protocol-fr.md`: the normative French protocol, byte-identical to the published V5.1.0 source;
- `skills/argus/references/execution-rules.md`, `output-template-fr.md`, `versions-fr.md`: execution guidance, default output structure and version history;
- `skills/argus/wrapper-versions.md`: wrapper history.

It has no hook, no MCP server, no script and no executable code. It sends nothing to ARGUS, to its author or to any third party, and stores nothing. See the [privacy policy](PRIVACY.md). When the protocol calls for external verification of a claim, Claude uses the web search already available in the conversation, if any, and labels what was verified and what was not.

## Limits

ARGUS is an aid to critical reading. Executions by different models, or by the same model twice, can diverge. A complete analysis depends on the context and output capacity of the conversation, on faithful ingestion of the document and on access to the sources needed for verification. When the environment cannot support a complete run, the Skill says so instead of presenting a truncated analysis as complete.

The normative protocol is in French. Audited translations in English, Spanish, German, Italian and Portuguese are published in the repository and on the website.

## Versioning

The protocol, the Skill wrapper and this plugin package are versioned separately. A new plugin version never changes an ARGUS conclusion unless it ships a new protocol version, which is then named here.

## Licence

The whole plugin, including the Skill wrapper, the bundled ARGUS Protocol and this documentation, is published under Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0). See the `LICENSE` file in this folder.
