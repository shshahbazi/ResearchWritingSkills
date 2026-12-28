---
name: research-methodology
description: "Write or audit a research methods section from the procedures actually performed. Use to explain study design, data selection, materials, procedures, and analysis, or to request missing details needed to understand and repeat the study."
---

# Research Methodology

Describe how the research question was investigated clearly enough for another researcher to understand the design and repeat the relevant procedures. Keep the objective, the method, and any artifact produced distinct.

## Inputs

Obtain the research question, design, study context, and available record of the procedures performed. Depending on the study, this includes:

- Data or participant sources, eligibility, selection or sampling, and sample size.
- Materials, instruments, models, software, and relevant versions.
- Preparation steps, conditions, settings, and comparison procedures.
- The sequence of collection, generation, experimentation, or observation.
- Analysis steps, metric definitions, and aggregation or decision rules.
- Constraints or permissions that materially affect the reported procedure.

Use the appropriate subset for computational, observational, qualitative, experimental, or other research. Do not force participant sampling onto a study that uses a fixed benchmark, or experimental terminology onto an observational design.

## Procedure

1. **Establish the status of the work.** Separate completed procedures from a proposed design. For a completed study, use the actual research record. Do not reconstruct an ideal procedure from the desired findings.

2. **Check design alignment.** State how the design addresses the research question and what kind of evidence it can provide. Distinguish a method adopted from prior work from a method introduced by the current researchers.

3. **Audit data selection and materials.** Explain where the data or participants came from, which units were included or excluded, and how selection occurred. Describe instruments and preparation at the level needed to understand their role. Identify an unavailable instrument or protocol instead of recreating it.

4. **Describe the procedure in executable order.** Organize the account around inputs, steps, and outputs. For each important stage, explain what was done and why it was needed. Use subheadings or a compact overview when they clarify a complex process.

5. **Make the analysis reproducible.** Define the outcomes or metrics, preprocessing and transformations, comparisons, analysis methods, and aggregation rules. For computational generation studies, relevant details may include model version, prompt formatting, samples per task, decoding settings, randomness, and the estimator used. Request only the details material to the particular design.

6. **Keep the technical body complete.** A familiar method may be compressed in the abstract, but its main-text description still needs the implementation choices that affect replication. Refer to a supplied appendix for extensive detail while keeping the main procedure understandable.

7. **Revise terminology and attribution.** Use consistent names for data, stages, and measures. Make clear who performed each action. Past tense usually suits completed procedures; present tense may describe a framework or established operation. Report known constraints honestly without inventing their causes.

## Missing details

When sampling, selection, or an analysis step is absent, identify the exact omission and ask focused questions. For selection, these may concern the source, inclusion criteria, selection rule, and number of units. For analysis, they may concern the operation, metric definition, settings, or aggregation.

Explain why each missing detail matters for understanding or repetition. Do not supply a plausible default as though it were used. If a partial methods draft is useful, label it incomplete and keep unresolved questions outside the prose. Present any requested design suggestions separately from the record of completed work.

## Deliverable

Provide a methods section with study-appropriate subheadings and citations for supplied adopted methods. If completion is blocked, return the missing-detail requests and an optional partial draft. Add a compact record of unresolved replication details when several omissions remain.

## Quality checks

A reader should be able to identify the design, selection of units, materials, procedural order, and analysis rules that matter to the research question. Every procedural claim must come from the supplied record. Essential omissions must remain explicit, and the section must distinguish planned work, completed work, and methodological limitations.

## Trial files

- [Prepared input](tests/input-01.md)
- [Test procedure and assessment criteria](tests/test-01.md)
