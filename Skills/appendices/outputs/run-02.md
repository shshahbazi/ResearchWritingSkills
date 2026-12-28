# خروجی آزمون ۰۲: ضمائم

- تاریخ: 2026-12-28
- عامل اجراکننده: Codex — مدل `gpt-6.1-sol`
- مهارت: [SKILL.md](../SKILL.md)
- ورودی: [input-02.md](../tests/input-02.md)

## متن خروجی

### Reference audit

The two appendix callouts are reversed. Both materials are available, but each callout points to the other item.

| Original callout | Supplied material and title | Availability | Required action |
| --- | --- | --- | --- |
| “The detailed score comparison is provided in Appendix A” | Appendix B: Selected Score Comparison | Present as a six-model excerpt from Table 3, page 7 | Move the excerpt to the main Results section as Table 1 and replace the callout. Describe it as a selected comparison. |
| “The decoding settings are summarized in Appendix B” | Appendix A: Summary of Code-Generation Settings | Present as a short settings summary | Move the summary to the Methods section and remove the appendix callout. Preserve its limited scope. |

The score decreases should appear in the main findings alongside the unchanged StableLM-7B score.

### Revised main text

#### Methods: summary of decoding settings

The supplied evaluation summary specifies greedy decoding, with one response generated per problem and a temperature of 0. The paper’s default generation limit is 512 new tokens (Liu et al., 2023). This summary covers only the supplied settings; additional protocol details are outside its scope.

#### Results: selected score comparison

Table 1 presents selected greedy pass@1 scores from Liu et al. (2023). Five of the six selected models scored lower on HumanEval+ than on HumanEval. GPT-4 decreased from 88.4% to 76.2%, and StarCoder-15B decreased from 34.1% to 29.3%. StableLM-7B scored 2.4% on both benchmarks.

**Table 1. Selected greedy pass@1 scores on HumanEval and HumanEval+.**

| Model | HumanEval | HumanEval+ |
| --- | --- | --- |
| GPT-4 | 88.4% | 76.2% |
| Phind-CodeLlama-34B | 71.3% | 67.1% |
| WizardCoder-CodeLlama-34B | 73.2% | 64.6% |
| ChatGPT | 73.2% | 63.4% |
| StarCoder-15B | 34.1% | 29.3% |
| StableLM-7B | 2.4% | 2.4% |

Source: selected entries from Liu et al. (2023), Table 3, page 7. All values are percentages. This excerpt contains six models and does not reproduce the complete source table.

### Proposed appendix organization

No appendices are needed for these supplied materials.

- **Former Appendix A:** Place the brief settings summary in Methods, where it helps readers understand the reported evaluation. Retain its description as a summary without adding unprovided protocol details.
- **Former Appendix B:** Place the compact six-row table in Results as Table 1. Keep the score decreases and the unchanged score in the accompanying Results text because both belong to the main findings.

Remove both original appendix callouts. The revised Results text refers to Table 1, and the settings appear directly in Methods. No appendix callout remains unresolved in the revised text.

[ارزیابی این خروجی](review-02.md)
