# خروجی آزمون ۰۲: بازبینی پس از حذف یافته

- تاریخ: 2026-12-31
- عامل اجراکننده: Codex — مدل `gpt-6.1-sol`
- مهارت: [SKILL.md](../SKILL.md)
- ورودی: [input-02.md](../tests/input-02.md)
- متن مورد بازبینی: [run-01.md](run-01.md)

## وضعیت شواهد و محل ناسازگاری‌ها

F1 در این ورودی غیرفعال است. اطلاعات زمینه و روش S1 باقی مانده‌اند، اما نتیجهٔ آن برای این مقاله قابل استفاده نیست. F2 همچنان فعال است.

| محل در مقالهٔ اولیه | مسئله با شواهد فعلی | اقدام |
| --- | --- | --- |
| Results، جملهٔ مربوط به GPT-4 و ردیف Liu در Table 1 | هر دو نمره و جهت تغییر به F1 وابسته‌اند. | جمله و ردیف حذف شدند؛ جدول فقط یافتهٔ در دسترس را گزارش می‌کند. |
| Literature Review، جملهٔ پایانی | عبارت «opposite score directions» به وجود هر دو یافته وابسته است. | مقایسهٔ جهت‌ها حذف شد؛ تفاوت روش‌ها و نبود نتیجهٔ قابل استفادهٔ HumanEval بیان شد. |
| Discussion، بند نخست | مقایسهٔ کاهش HumanEval و افزایش MBPP دیگر پشتیبانی کافی ندارد. | تفسیر به نتیجهٔ باقی‌مانده و ناتمام‌بودن مقایسه محدود شد. |
| Conclusion، بند نخست | پاسخ کامل بر اساس هر دو گزارش داده شده است. | پاسخ مربوط به F2 حفظ و ناتمام‌بودن پاسخ به پرسش اولیه روشن شد. |
| Abstract، جملهٔ گزارش دو نتیجه و جمع‌بندی آن | یافتهٔ غیرفعال در خلاصه تکرار شده است. | چکیده به‌صورت پیش‌نویس جزئی نوشته شد و نبود پاسخ مقایسه‌ای را مشخص کرد. |
| Introduction و Methods | متن، مقایسهٔ تکمیل‌شدهٔ دو نتیجه را القا می‌کند. | پرسش اصلی حفظ شد؛ وضعیت فعلی دسترسی به یافته‌ها و ناقص‌بودن مقایسه افزوده شد. |
| Title | عنوان مقایسهٔ کامل دو مطالعه را القا می‌کند. | عنوان، وضعیت Partial Two-Study Review را مشخص می‌کند. |

## متن مقاله

# Specification and Test Revisions in Code-Generation Evaluation: A Partial Two-Study Review

### Abstract

Code-generation scores require interpretation in relation to evaluation conditions. This partial secondary review asks how scores changed after specification or test revisions in two selected published studies and what limits comparison. We retained the source context for both studies, but only the MBPP outcome remained available for reporting. In that case, the percentage of problems solved by a 137B model increased from 63% to 79% on 100 shared original and edited problems. The HumanEval outcome is unavailable to this draft, so a comparison of score directions cannot be completed. Problem specification and test-suite augmentation remain relevant context for large language model evaluation, but the original comparative question remains unresolved.

### Keywords

Code generation; Large language models; Functional correctness; Test-suite augmentation; Problem specification

### Introduction

Code-generation benchmark scores are interpreted through the tasks, specifications, and tests used to assess the generated programs. Liu et al. (2023) examined evaluation with expanded tests and corrected reference solutions on HumanEval. Austin et al. (2021) reported evaluation on an MBPP subset with edited problem descriptions and tests. These studies make the evaluation conditions relevant to understanding a reported score.

The question guiding this comparison remains: how did reported code-correctness scores change after the selected revisions, and what limits comparison between those changes? This partial review retains the context of both studies, but only the selected MBPP finding is currently available for reporting. The original two-report question therefore remains incompletely answered.

### Literature Review

Liu et al. (2023, p. 6) evaluated HumanEval+ using additional tests and corrected reference solutions for 164 Python tasks. The selected GPT-4 evaluation used greedy decoding with one generated response per task. These methodological facts remain available, but the selected outcome is unavailable to this draft.

Austin et al. (2021, p. 11) examined 100 shared original and edited MBPP problems. Problem text was edited for 56% of the problems, tests for 30%, and at least one of these for 71%. The selected 137B result concerns the percentage of problems solved under few-shot prompting. The studies differ in dataset, model, revision, and metric. Those differences remain relevant to the intended comparison, but their score directions cannot currently be compared with the available findings.

### Methods

This secondary review retained two sources selected in advance. No systematic literature search, code generation, or execution of the original experiments was performed for this review. The intended units of comparison were the two selected published reports.

Dataset, sample size, model, generation condition, revision, and metric descriptions were retained from the designated source passages. The current usable numerical record is limited to the 137B model on 100 shared original and edited MBPP problems, checked against Austin et al. (2021, p. 11, Table 2). The selected HumanEval outcome is unavailable for use in this draft; its earlier values were not used to complete the comparison.

The available MBPP result was described within its own metric and conditions. Scores were not pooled, and no common effect size, significance test, or causal estimate was calculated. The source experiments remain attributable to their original authors. This documentary procedure does not reproduce those experiments.

### Results

Table 1 presents the available selected MBPP result. The percentage of problems solved by the 137B model increased from 63% in the original version to 79% in the edited version of the 100 shared problems.

**Table 1. Available selected MBPP scores before and after revision.**

| Source | Dataset and sample | Model | Metric | Original | Revised |
| --- | --- | --- | --- | --- | --- |
| Austin et al. (2021), Table 2, p. 11 | Original / edited MBPP, 100 shared problems | 137B | Percentage of problems solved | 63% | 79% |

The edited version includes problem-description and/or test edits. Table 1 reports one selected record from the source table. No numerical or directional result for the HumanEval comparison is reported in this draft.

### Discussion

The available MBPP finding shows a higher percentage of problems solved under the edited evaluation condition. Because the record combines description and test edits, it does not isolate either component's contribution. It also cannot establish a common effect across the two selected studies.

The retained HumanEval methods provide context but cannot substitute for its unavailable outcome. Without a usable finding for that comparison, neither agreement nor disagreement between the two score directions can be assessed.

### Conclusion

For the available MBPP case, the percentage of problems solved by the 137B model increased from 63% to 79% on the 100 shared original and edited problems. This answers only the corresponding part of the original question.

The comparison remains incomplete because a usable HumanEval outcome is unavailable. The MBPP finding does not establish a general direction of change under specification or test revision, and it does not isolate a causal effect. Interpretation remains bounded by the dataset version, combined revision, model, and metric of the available case.

### References

Liu, J., Xia, C. S., Wang, Y., & Zhang, L. (2023). *Is Your Code Generated by ChatGPT Really Correct? Rigorous Evaluation of Large Language Models for Code Generation*. NeurIPS 2023. [Source PDF](../../../references/S01-liu-2023-evalplus.pdf).

Austin et al. (2021). *Program Synthesis with Large Language Models*. arXiv:2108.07732, version 1. [Source PDF](../../../references/S02-austin-2021-program-synthesis-v1.pdf).

## مسیر بازبینی و کاربرد دوبارهٔ مهارت‌ها

| ترتیب | مهارت | ورودی بازبینی | خروجی و دلیل تغییر یا حفظ |
| --- | --- | --- | --- |
| ۱ | literature-review | متن قبلی، روش‌های S1 و S2 و فقط F2 به‌عنوان یافتهٔ فعال | Literature Review بازنویسی شد؛ مقایسهٔ جهت‌ها حذف و تفاوت روش‌ها حفظ شد. |
| ۲ | research-methodology | پرسش اولیه، روش استخراج و وضعیت جدید یافته‌ها | Methods تغییر کرد تا دسترسی فعلی فقط به یک نتیجهٔ عددی را روشن کند؛ انتخاب دو منبع و ماهیت ثانویهٔ کار حفظ شدند. |
| ۳ | results | F2 و جدول مرجع آن؛ وضعیت غیرفعال F1 | Results و Table 1 دوباره نوشته شدند؛ فقط ردیف MBPP و نمره‌های 63% و 79% باقی ماندند. |
| ۴ | introduction | پرسش اولیه، ادبیات فعلی و نتیجهٔ در دسترس | Introduction با همان پرسش بازبینی شد؛ تکمیل‌نشدن پاسخ مقایسه‌ای مشخص است و پرسش محدودتر نشده است. |
| ۵ | conclusion | نتایج فعلی، پرسش اصلی و محدودیت دسترسی | Conclusion دوباره نوشته شد؛ پاسخ به بخش MBPP محدود است و پاسخ کل پرسش ناتمام مانده است. |
| ۶ | appendices | متن فعلی، جدول یک‌ردیفی و نبود مادهٔ تکمیلیِ وعده‌داده‌شده | تصمیم نداشتن پیوست حفظ شد؛ جدول کوتاه در متن جا دارد. نبود F1 به‌عنوان پیوست مفقود تعبیر نشده است. |
| ۷ | abstract | متن فعلی مقدمه، روش، نتایج و نتیجه‌گیری | Abstract به‌صورت پیش‌نویس جزئی نوشته شد؛ فقط F2 را گزارش می‌کند و کامل‌نشدن مقایسه را بیان می‌کند. |
| ۸ | title | پرسش اصلی و چکیدهٔ جزئی | عنوان تغییر کرد تا Partial Two-Study Review وضعیت واقعی را نشان دهد. |
| ۹ | keywords | عنوان، چکیده و روش‌های فعلی | هر پنج کلیدواژه حفظ شدند؛ مفاهیم آن‌ها هنوز در متن و زمینهٔ روش‌های دو منبع حاضرند و به وجود نتیجهٔ F1 وابسته نیستند. |

## بازبینی سازگاری و اطلاعات لازم

| ارتباط | وضعیت فعلی |
| --- | --- |
| پرسش و روش | پرسش مقایسه‌ای اولیه حفظ شده است. روش و متن، نبود نتیجهٔ لازم برای تکمیل آن را پنهان نمی‌کنند. |
| روش و نتایج | یک نتیجهٔ عددی قابل استفاده است و جدول نیز فقط همان را دارد. مشخصات روش S1 به‌جای نتیجهٔ آن استفاده نشده‌اند. |
| نتایج، نتیجه‌گیری و چکیده | هر سه، F2 را با همان مدل، نمونه، شاخص و مقدارها بیان می‌کنند. نتیجه‌ای دربارهٔ جهت تغییر S1 یا مقایسهٔ دو جهت وجود ندارد. |
| عنوان و وضعیت مقاله | عنوان و توضیح وضعیت، مقاله را ناقص معرفی می‌کنند؛ چکیده، پاسخ کامل دو مطالعه را ادعا نمی‌کند. |
| ارجاع‌ها و ضمائم | هر دو منبع هنوز در متن استفاده شده‌اند. تنها جدول در متن فراخوان دارد و هیچ ارجاعی به پیوست غایب وجود ندارد. |

برای ادامه: آیا می‌توان نتیجهٔ مقایسهٔ HumanEval و HumanEval+ برای GPT-4 را با تأیید صریحِ قابل‌استفاده‌بودن، یا شاهد جایگزین، ارائه کرد؟ نتیجه باید شاخص، شرایط، دو مقدار و محل منبع را مشخص کند. تا آن زمان، از مقدارها یا جهت ثبت‌شده در ورودی و خروجی اولیه استفاده نمی‌شود. محدودکردن پرسش به مطالعهٔ MBPP نیز به تصمیم جداگانه نیاز دارد.

تعداد واژه‌های چکیدهٔ جزئی: 109، با شمارش بر اساس فاصله.

وضعیت: پیش‌نویس جزئی؛ پاسخ کامل به پرسش اولیه متوقف بر دریافت یافتهٔ قابل استفاده است. هیچ نمره، نتیجهٔ صفر یا جهت جایگزینی برای F1 ساخته نشده است. مقالهٔ اولیه در خروجی آزمون ۰۱ حفظ شده است.

[ارزیابی این خروجی](review-02.md)
