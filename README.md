# SpeakingCoachForge

**Status: candidate concept — product implementation and release readiness are deferred.**

SpeakingCoachForge is a proposed voice-first English-speaking practice concept with localized conversation scenarios and personalized practice feedback on fluency, pronunciation, and conversational confidence. Intended learners, buyers, target languages/accents, and measurable learning outcomes require direct validation before product behavior is implemented.

This repository is a prepared engineering foundation only. It does not conduct speaking sessions, score pronunciation, assess fluency, or provide verified language-learning outcomes. Speech processing is intended to rely on VoxPipe where appropriate; no production speech service, learner dataset, benchmark, or validated pedagogy is connected.

## Proposed learning experience

Subject to learner and educator evidence, the concept may combine:

- Scenario-based speaking practice grounded in real communication contexts.
- Localized prompts and vocabulary appropriate to a defined learner level.
- Practice feedback on selected aspects of fluency, pronunciation, and conversational clarity.
- Progress reflection based on transparent, repeatable measures rather than unsupported scores.

These are candidate experience areas, not implemented features. Feedback must disclose uncertainty and distinguish automated suggestions from human assessment.

## Speech-processing boundary

VoxPipe is the proposed shared speech-processing dependency where appropriate. SpeakingCoachForge should consume versioned VoxPipe contracts for supported speech capabilities rather than build a duplicate transcription, diarization, or speech infrastructure stack.

No integration or service availability is assumed. Any future integration requires verified ownership, API/version compatibility, permissions, latency/error behavior, data-processing terms, and operational status.

## Learner privacy and voice-data rights

Voice recordings and transcripts can contain sensitive personal information. Before any learner data is processed, the product needs:

- Clear, informed consent for microphone access, recording, transcription, storage, and external processing.
- User-visible controls to pause/stop recording, review, export, and delete data.
- Defined retention periods and deletion behavior across derived transcripts, logs, backups, and processors.
- Privacy and security controls for recordings, transcripts, account data, and cross-tenant access.
- A specific decision on whether minors are in scope, with appropriate safeguards if they are.
- Documented rights and restrictions for any data used to train, evaluate, or improve models.

No voice recording or learner-data processing is authorized by the repository-creation decision.

## Evaluation and learning boundaries

Pronunciation and fluency feedback must be validated against human-reviewed references across the intended languages, accents, proficiency levels, and recording conditions. Evaluation must report uncertainty, coverage, bias/error analysis, and known limitations.

Practice feedback must remain distinct from formal language certification, admissions, employment decisions, or other high-stakes assessment. Do not rank accents or equate one accent with correctness. No learner assessment accuracy or learning outcome is currently established.

## Readiness gates

Product implementation remains deferred until the project has:

1. A named accountable owner and direct evidence for distinct learners/buyers and validated practice workflows.
2. A defined learning model, proficiency framework, target languages/accents, and measurable outcomes.
3. A clear speech-processing boundary and versioned contracts with VoxPipe; no duplicate transcription/diarization engine.
4. Explicit consent and user controls for microphone access, recording, transcription, storage, external processing, retention/deletion, and export.
5. Privacy and security controls for voice recordings, transcripts, account data, minors (if in scope), and cross-tenant access.
6. Validated pronunciation/fluency evaluation with human-reviewed reference data, accent/language coverage, uncertainty, bias/error analysis, and limits on scoring.
7. Clear separation between practice feedback and formal language certification or high-stakes assessment.
8. Permissioned evaluation fixtures, reproducible tests, learning-outcome studies, safety review, and security testing.
9. Evidence of non-overlap with shared speech, language, learning, communication, and AI-evaluation capabilities, plus an approved distribution/support/naming strategy.

See [product readiness](docs/PRODUCT-READINESS.md) and [project positioning](docs/project-positioning.md) for the current decision and evidence requirements.

## Explicit non-claims

SpeakingCoachForge does not currently claim:

- Validated pronunciation or fluency scoring accuracy.
- Formal language certification or high-stakes assessment capability.
- Guaranteed improvement in fluency, pronunciation, confidence, or learning outcomes.
- Native-like pronunciation or objective accent ranking.
- A production speech-processing integration, learner dataset, or validated pedagogy.

## Repository and engineering foundation

The repository includes a shared engineering baseline and agent guidance inherited from the GitHub Repository Bootstrap template. Those files provide repository governance and development scaffolding; they are not SpeakingCoachForge product capabilities. Product-specific documentation and decisions remain repository-owned.

For contribution and repository workflow requirements, start with [AGENTS.md](AGENTS.md). Do not interpret engineering scaffolding, templates, or Skills as evidence of speech-processing or learning functionality.
