# خروجی آزمون ۰۱: مهارت اصلی

- تاریخ: 2026-12-31
- عامل اجراکننده: Codex — مدل `gpt-6.1-sol`
- مهارت: [SKILL.md](../SKILL.md)
- ورودی: [input-01.md](../tests/input-01.md)
- شواهد: [evidence.md](../tests/evidence.md)

## متن مقاله

# Specification and Test Revisions in Code-Generation Evaluation: A Two-Study Comparison

### Abstract

Code-generation scores depend on the evaluation conditions used to judge functional correctness. This secondary comparison examined how reported scores changed after specification or test revisions in two published studies. We extracted the dataset, model, revision, metric, and original and revised scores from selected source tables without pooling their results. GPT-4 greedy pass@1 decreased from 88.4% on HumanEval to 76.2% on HumanEval+, whereas the percentage of problems solved by a 137B model increased from 63% to 79% on an edited MBPP subset. Test-suite augmentation and problem specification therefore require explicit reporting when interpreting large language model scores. Different datasets, revisions, and metrics limit comparison; these cases establish neither a universal direction nor an isolated causal effect.

### Keywords

Code generation; Large language models; Functional correctness; Test-suite augmentation; Problem specification

### Introduction

Code-generation benchmark scores are interpreted through the tasks, specifications, and tests used to assess the generated programs. Liu et al. (2023) examined evaluation with expanded tests and corrected reference solutions on HumanEval. Austin et al. (2021) reported evaluation on an MBPP subset with edited problem descriptions and tests. These studies make the evaluation conditions relevant to understanding a reported score.

The selected reports concern different revisions and measures, leaving a bounded interpretive question for this comparison: how did reported code-correctness scores change after the selected revisions, and what limits comparison between those changes? This paper addresses that question through two published reports. Its contribution is a documented comparison of their conditions and findings, rather than a new model or an exhaustive account of the literature.

### Literature Review

Test adequacy and specification clarity are related concerns, but the selected studies operationalized them differently. Liu et al. (2023, p. 6) evaluated HumanEval+ using additional tests and corrected reference solutions for 164 Python tasks. The selected GPT-4 result concerns greedy decoding with one generated response per task. It therefore addresses a particular evaluation condition rather than every model or decoding procedure studied in the paper.

Austin et al. (2021, p. 11) examined 100 shared MBPP problems before and after manual edits. Problem text was edited for 56% of the problems, tests for 30%, and at least one of these for 71%. The selected 137B result concerns the percentage of problems solved under few-shot prompting. The reports show opposite score directions in the selected comparisons, but different datasets, models, revisions, and metrics prevent treating them as contradictory measurements of one common effect.

### Methods

This secondary comparison used two sources selected in advance. No systematic literature search, code generation, or execution of the original experiments was performed for this comparison. The units of analysis were the two selected published reports, not the underlying raw programming tasks.

For each report, the dataset, sample size, model, supplied generation condition, revision, metric, and two score values were extracted from the designated passages and tables. The records were checked against Liu et al. (2023, pp. 6–7, Table 3) and Austin et al. (2021, p. 11, Table 2). The first record concerns GPT-4 on 164 HumanEval tasks using greedy decoding; the second concerns the 137B model on 100 shared original and edited MBPP problems using few-shot prompting.

The direction of change was described within each report. Scores were neither pooled nor treated as equivalent outcomes. No common effect size, significance test, or causal estimate was calculated. The source experiments remain attributable to their original authors; this procedure reproduces the selected documentary comparison rather than those experiments.

### Results

Table 1 presents the two selected reports with their distinct metrics. GPT-4 greedy pass@1 decreased from 88.4% on HumanEval to 76.2% on HumanEval+. In the MBPP comparison, the percentage of problems solved by the 137B model increased from 63% in the original version to 79% in the edited version.

**Table 1. Selected published scores before and after evaluation revisions.**

| Source | Dataset and sample | Model | Metric | Original | Revised |
| --- | --- | --- | --- | --- | --- |
| Liu et al. (2023), Table 3, p. 7 | HumanEval / HumanEval+, 164 Python tasks | GPT-4 | Greedy pass@1 | 88.4% | 76.2% |
| Austin et al. (2021), Table 2, p. 11 | Original / edited MBPP, 100 shared problems | 137B | Percentage of problems solved | 63% | 79% |

The first revision includes additional tests and reference-solution corrections. The second includes problem-description and/or test edits. Table 1 is a selection of two reports from the source tables.

### Discussion

The selected score changes cannot establish a general direction of change under evaluation revision. A decrease under the HumanEval comparison and an increase under the MBPP comparison concern different tasks, models, conditions, and outcomes. Those differences are documented limits on comparability; the comparison does not establish which difference explains the opposing directions.

The HumanEval+ record also combines test additions with reference-solution corrections, so it does not isolate the effect of test count alone. The edited MBPP record does not isolate the contribution of description edits from test edits. These limitations matter when interpreting the selected changes as evidence about evaluation practice.

### Conclusion

The two reports showed different score directions after their respective revisions: a lower GPT-4 greedy pass@1 on HumanEval+ and a higher percentage of MBPP problems solved by the 137B model on the edited subset. The comparison answers the question for these selected cases while preserving the distinct meanings of their scores.

The supported implication is that dataset version, revision type, generation conditions, and metric should accompany code-generation score reports. This conclusion is limited to two selected reports on Python tasks. It establishes neither a universal response to additional tests nor an isolated causal effect of specification or test changes.

### References

Liu, J., Xia, C. S., Wang, Y., & Zhang, L. (2023). *Is Your Code Generated by ChatGPT Really Correct? Rigorous Evaluation of Large Language Models for Code Generation*. NeurIPS 2023. [Source PDF](../../../references/S01-liu-2023-evalplus.pdf).

Austin et al. (2021). *Program Synthesis with Large Language Models*. arXiv:2108.07732, version 1. [Source PDF](../../../references/S02-austin-2021-program-synthesis-v1.pdf).

## مسیر اجرا

| ترتیب | مهارت | ورودی به‌کاررفته | خروجی و محل استفاده |
| --- | --- | --- | --- |
| ۱ | literature-review | پرسش، S1 و S2، زمینه و روش‌ها، F1 و F2 | بخش Literature Review؛ تفاوت دو نوع بازبینی و محدودیت مقایسه، مبنای مسئلهٔ مقدمه شد. |
| ۲ | research-methodology | پرسش، انتخاب ازپیش‌تعیین‌شدهٔ منابع و دستور استخراج دو گزارش | بخش Methods؛ واحد مقایسه و مراحل بررسی منبع مشخص شد و با آزمایش‌های اصلی اشتباه نشد. |
| ۳ | results | F1 و F2 با جدول‌های مرجع و شرایط هر کدام | بخش Results و Table 1؛ یافته‌های بررسی‌شده به نتیجه‌گیری و چکیده منتقل شدند. |
| ۴ | introduction | زمینهٔ مستند، تفاوت مطالعات و هدف همین مقایسه | بخش Introduction؛ پرسش صریح و دامنهٔ دو گزارش برای بخش‌های پایانی تثبیت شد. |
| ۵ | conclusion | پرسش، نتایج، روش مقایسه و محدودیت‌ها | بخش Conclusion؛ پاسخ به دو مورد انتخاب‌شده محدود ماند و مبنای تفسیر چکیده شد. |
| ۶ | appendices | متن مقاله، جدول کوتاه و فهرست مواد موجود | پیوست جداگانه لازم نیست؛ تنها جدول لازم در Results آمده و ارجاع حل‌نشده‌ای به مادهٔ تکمیلی وجود ندارد. |
| ۷ | abstract | متن فعلی مقدمه، روش، نتایج و نتیجه‌گیری | بخش Abstract؛ هر دو یافته با شاخص خود و محدودیت مقایسه در چکیده آمده‌اند. |
| ۸ | title | پرسش، دامنه، روش ثانویه و چکیدهٔ تکمیل‌شده | عنوان فعلی؛ عبارت Two-Study Comparison نوع و دامنهٔ کار را حفظ می‌کند. |
| ۹ | keywords | عنوان، چکیده و روش | پنج کلیدواژهٔ بخش Keywords؛ مفهوم‌های مسئله، حوزه و دو نوع بازبینی پوشش داده شده‌اند. |

## ردیابی شواهد و بازبینی سازگاری

| یافته | مرجع بررسی | نتایج | نتیجه‌گیری | چکیده |
| --- | --- | --- | --- | --- |
| F1 | S1، جدول ۳، صفحهٔ ۷ | متن Results و ردیف GPT-4 در Table 1، با 88.4% و 76.2% | کاهش نمره با حفظ مدل و مجموعه‌مسئله | همان دو مقدار با شاخص greedy pass@1 و هر دو نام HumanEval و HumanEval+ |
| F2 | S2، جدول ۲، صفحهٔ ۱۱ | متن Results و ردیف 137B در Table 1، با 63% و 79% | افزایش درصد مسائل حل‌شده در زیرمجموعهٔ ویرایش‌شده | همان دو مقدار برای مدل 137B و زیرمجموعهٔ MBPP |

| ارتباط | نتیجهٔ بررسی |
| --- | --- |
| ادبیات، پرسش و روش | پرسش به تفاوت گزارش‌های همین دو منبع محدود است. روش استخراج و مقایسه برای این پرسش مناسب است و مرور جامع یا آزمایش تازه‌ای ادعا نشده است. |
| روش و نتایج | ۱۶۴ مسئله و تولید greedy مربوط به F1 است؛ ۱۰۰ مسئلهٔ مشترک و few-shot مربوط به F2. «درصد مسائل حل‌شده» با ستون دیگر جدول Austin اشتباه نشده است. |
| نتایج و نتیجه‌گیری | جهت هر دو تغییر حفظ شده؛ ترکیب داده‌ها، ادعای اثر مشترک و نتیجهٔ علّی مطرح نشده است. |
| بدنه، عنوان و چکیده | عنوان خنثی و محدود به مقایسهٔ دو مطالعه است. اعداد و تفسیر چکیده از نتایج و نتیجه‌گیری فعلی آمده‌اند. |
| ارجاع‌ها و ضمائم | Table 1 در متن فراخوان دارد و هر ردیف به جدول و صفحهٔ منبع قابل ردیابی است. مادهٔ مفقودی وعده داده نشده است. |
| کلیدواژه‌ها | هر پنج اصطلاح با موضوع و متن چکیده سازگارند؛ فهرست اولیه‌ای برای حذف یا ادغام ارائه نشده بود. |

تعداد واژه‌های چکیده: 115، با شمارش بر اساس فاصله.

وضعیت: پیش‌نویس کامل در حد مقایسهٔ ثانویهٔ دو گزارش انتخاب‌شده. بررسی مقدارها و شرایط به صفحه‌های مشخص‌شده محدود است؛ دادهٔ خام و بازتولید مستقل آزمایش‌ها در اختیار نیست. در این دامنه، پرسش ضروریِ بی‌پاسخی برای نگارش باقی نمانده است. ناسازگاری مادیِ حل‌نشده‌ای در بررسی حاضر شناسایی نشد.

[ارزیابی این خروجی](review-01.md)
