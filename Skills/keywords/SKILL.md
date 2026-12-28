---
name: keywords
description: "Select and audit research paper keywords for relevance, searchability, and consistency with the study. Use to refine an initial list, merge synonyms, remove unrelated terms, or identify missing method and domain information."
---

# Research Paper Keywords

Select a concise set of terms that helps the intended audience find the paper and accurately represents its subject, approach, and context.

## Inputs

Obtain the title and abstract, or an equivalent description of the research objective, subject, method, and application context. Obtain the initial keyword list when revising one.

Use supplied venue rules, keyword limits, or a controlled vocabulary when available. Consult the supplied methodology description if the abstract leaves the approach unclear. A keyword list alone may be insufficient to establish the research method.

## Procedure

1. **Identify the concepts worth indexing.** Extract the research problem, relevant field or application context, data or population when distinctive, and the principal methodology. Give priority to terms that express what readers would search for to locate this particular study.

2. **Ground each candidate in the paper.** Locate the phrase or fact supporting it in the supplied title, abstract, or study description. Do not infer a classifier, instrument, or analysis technique from the subject alone. If a necessary method is unspecified, ask which method was used.

3. **Audit every original term.** Give each initial entry one disposition:
   - **Keep:** relevant, sufficiently specific, and useful for retrieval.
   - **Merge:** another entry expresses the same concept; retain one canonical term and identify it.
   - **Remove:** unrelated, redundant without adding a distinct concept, or too broad to help identify the paper.

   Explain the actual reason for each decision. A broad but relevant term is different from an unrelated term.

4. **Resolve synonyms carefully.** Compare meanings in the study's context. Select the wording used consistently in the paper or required by a supplied controlled vocabulary. Preserve genuinely distinct concepts even when they are related. For example, two stages of an analysis pipeline are not automatically synonyms.

5. **Balance specificity and coverage.** Prefer established technical terms over generic words or unusually long phrases that describe only one example. A recognized multiword expression is acceptable. Include enough coverage of problem, context, and method to represent the study without repeating the same idea.

6. **Finalize for the venue.** Follow the requested number, ordering, spelling, and separator conventions. In the absence of a venue rule, five or six terms can be a working target, not a quota. A shorter supported list is preferable to padding it with invented or irrelevant terms.

7. **Check alignment with the abstract.** The selected concepts should appear naturally in the abstract. Suggest a wording adjustment if an important supported concept is absent, but do not insert an unsupported method or turn the abstract into a list of search terms.

## Missing information

When the input contains only candidate terms, request a short study description or abstract if relevance cannot be assessed. Return a provisional list only for concepts already supported by the input. Identify the missing field, such as the analysis method, rather than silently filling it.

Do not claim to have checked a journal vocabulary or indexing database unless that vocabulary was supplied or actually consulted.

## Deliverable

Return:

1. The final or explicitly provisional keyword list.
2. An audit table containing every original entry, its disposition, the retained canonical term where relevant, and a concise reason tied to the study.
3. Any proposed new term with its supporting concept.
4. Specific information needed to resolve uncertain entries.

## Quality checks

Every retained term must describe the study. Synonyms should not occupy separate slots without a clear retrieval benefit. The list should distinguish the work from its broader field, include the method when known and relevant, and satisfy supplied venue rules. Each initial term must have a reasoned decision, including terms that were retained.

## Trial files

- [Prepared input](tests/input-01.md)
- [Test procedure and assessment criteria](tests/test-01.md)
