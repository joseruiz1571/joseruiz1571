# Jose Ruiz-Vazquez

GRC Engineer. I turn control language into gates that run and evidence a stranger can check: policy-as-code tests that fail closed, continuous control testing on a live domain, Cosign-signed evidence and OSCAL. Across these projects the controls map to SOC 2, ISO 27001, CMMC Level 2, HIPAA, NIST SP 800-53 and NIST AI RMF. I also build evidence for AI agents, recording what an agent was allowed to do and what it did so an auditor can verify it.

Ten years in public library leadership at Austin Public Library taught me to give unstructured knowledge a shape other people can query. I apply that to controls, risk and agent behavior.

Open to GRC Engineer, GRC Analyst and AI governance roles, Austin hybrid or remote, in English and Spanish. The full portfolio is at [builtbyjrv.com](https://builtbyjrv.com).

The AI governance stack is inventory ([mltrack](https://github.com/joseruiz1571/mltrack)) → cards ([governance-card-stack](https://github.com/joseruiz1571/governance-card-stack)) → evidence and custody ([Colophon](https://github.com/joseruiz1571/colophon)) → assurance ([mlassure](https://github.com/joseruiz1571/mlassure), finished and archived at v0.6.1).

## Featured

| Project | What it is |
|---------|------------|
| [**drift-sentinel**](https://github.com/joseruiz1571/drift-sentinel) | Continuous control testing on a live domain I own: six controls every six hours, append-only verdicts, and a report for any date since the first scan. The first scan failed three of six controls, and that report is still public next to the current one. |
| [**cgep-capstone**](https://github.com/joseruiz1571/cgep-capstone) | Certified GRC Engineer capstone on AWS: five OPA/Rego policies with 17 passing tests gate every Terraform plan, with Cosign-signed evidence under S3 Object Lock and OSCAL mapped to CMMC Level 2 and NIST 800-171. All 8 gaps addressed; the README says which two parts stay open. |
| [**colophon**](https://github.com/joseruiz1571/colophon) | Records what an AI agent was allowed to do, what it tried and what was refused, in a signed session packet anyone can verify. v0.3.0, TypeScript. |
| [**mlassure**](https://github.com/joseruiz1571/mlassure) | Finished reference implementation, archived at v0.6.1. Assesses AI systems against NIST SP 800-53 on recorded fixtures, and fails any run whose verdict cites evidence it never retrieved. |
| [**control-wording-study**](https://github.com/joseruiz1571/control-wording-study) | A measurement: reword a NIST SP 800-53 control without changing what it asks, and one in four automated verdicts changed. Frozen logs, one command to rebuild the tables, and a second assessor on the same strings. |
| [**mltrack**](https://github.com/joseruiz1571/mltrack) | AI model inventory mapped to NIST AI RMF and SR 11-7, behind a fail-closed CI gate. |
| [**governance-card-stack**](https://github.com/joseruiz1571/governance-card-stack) | Model, System, and Agent Cards on one OSCAL spine, so posture is data a pipeline can gate on. The Agent Card is complete; the Model and System Card schemas are stubs. |
| [**grc-pipeline-challenge**](https://github.com/joseruiz1571/grc-pipeline-challenge) | GRC Engineering Club 6-week pipeline challenge on GCP (third place): fail-closed controls and signed evidence an assessor can traverse. [Case study](https://github.com/joseruiz1571/grc-pipeline-challenge/blob/main/PORTFOLIO-CASE-STUDY.md). |

## Contributions

| Project | What I contributed |
|---------|--------------------|
| [**claude-grc-engineering**](https://github.com/GRCEngClub/claude-grc-engineering) | GRC Engineering Club framework registry. Merged: [NIST AI RMF 1.0 starter plugin](https://github.com/GRCEngClub/claude-grc-engineering/pull/213), [NIST AI 600-1 GenAI Profile starter plugin](https://github.com/GRCEngClub/claude-grc-engineering/pull/218), [SCF API canonical-host cleanup](https://github.com/GRCEngClub/claude-grc-engineering/pull/219), [gcp-inspector v1 finding fixtures](https://github.com/GRCEngClub/claude-grc-engineering/pull/233), [EU AI Act starter plugin](https://github.com/GRCEngClub/claude-grc-engineering/pull/322), [automated plugin-rule tests and --help fixes](https://github.com/GRCEngClub/claude-grc-engineering/pull/324). |
| [**ov-poc-standard**](https://github.com/LFDT-ProofOfControl/ov-poc-standard) | Proof-of-Control standard for AI agent systems (LF Decentralized Trust). Merged: [auditor evidence for a missing file](https://github.com/LFDT-ProofOfControl/ov-poc-standard/pull/91), [crosswalk corrections](https://github.com/LFDT-ProofOfControl/ov-poc-standard/pull/85). |
| [**cgegcp**](https://github.com/joseruiz1571/cgegcp) and [**cgeaz**](https://github.com/joseruiz1571/cgeaz) | My Certified GRC Engineer capstones on Google Cloud and Azure, extended from the club's course repos. Passed December 2026. |

## Writing

**[Controlled Vocabulary](https://controlledvocabulary.substack.com)**: AI governance and safety through a library and information science lens. The thinking behind the code above.

Selected:

- [Forcing an LLM to Cite Its Evidence](https://controlledvocabulary.substack.com/p/forcing-an-llm-to-cite-its-evidence): the citation-guard invariant mlassure enforces, in essay form
- [Why AI Governance Stays in Prose](https://controlledvocabulary.substack.com/p/why-ai-governance-stays-in-prose): why the field ships documents instead of data
- [How Library Science Principles Power Community AI Literacy](https://publiclibrariesonline.org/2026/07/how-library-science-principles-power-community-ai-literacy/): *Public Libraries*, May/June 2026

## Connect

- **Substack:** [controlledvocabulary.substack.com](https://controlledvocabulary.substack.com)
- **Portfolio:** [builtbyjrv.com](https://builtbyjrv.com)
- **LinkedIn:** [linkedin.com/in/joseruiz1571](https://linkedin.com/in/joseruiz1571)
- **GRC Engineering Club:** President, Austin Chapter
- **Location:** Austin, Texas
