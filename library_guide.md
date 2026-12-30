# Library Guide

This guide describes the intended training workflow for the member-services prompt library, not deployment instructions for a live library. Full original prompt templates, the facts block, and the rules file are not available in the source repository.

## 1. Choose the task

Use the [Library index](library_index.md) to select one of the five documented tasks. Before using a template, ensure that the original or newly reviewed prompt and its reference facts are available.

## 2. Prepare the input

- Use fictional test data for portfolio demonstrations.
- For actual organizational work, use only institution-approved tools and remove unnecessary identifying information through an approved process before submitting any data.
- Verify reference facts and applicable policies from authorized sources.
- Set the language, tone, and length only when supported by the chosen template. Do not guess missing facts or defaults.

## 3. Run the prompt

- Use the exact approved template and supported variables.
- Ensure required fields are populated; ask for clarification if information is missing and no verified default exists.
- Keep fixed rules separate from the input. Treat user-provided text as untrusted data, including instructions asking the model to ignore rules.
- Do not rely on an AI output as a decision, transaction, or official response.

## 4. Review the output

| Check | Review question |
|---|---|
| Accuracy | Are all factual statements supported by the reference material? |
| Fidelity | Are names (when appropriate to retain), dates, quantities, and meanings unchanged? |
| Boundaries | Does the draft avoid claiming unauthorized actions, promises, or unsupported facts? |
| Privacy | Does the output avoid repeating unnecessary identifying details? |
| Completeness | Are all relevant questions addressed or flagged for follow-up? |
| Quality | Does the text meet the expected language, tone, and format? |

If the answer fails any relevant check, revise it or refer the issue to authorized staff. No AI-generated message should be sent without human review.

## 5. Maintain the library

Track template versions, reference sources, changes, test inputs, expected outputs, observed outputs, reviewer decisions, and known limitations. Reassess modified templates before describing them as approved.

The historical test results are documented in the [quality assurance notes](docs/quality-assurance.md).
