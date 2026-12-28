# ورودی آزمون ۰۲: ضمائم

فقط اطلاعات زیر را مبنا قرار دهید. مقدارها و تنظیمات از Liu et al. (2023) گرفته شده‌اند؛ متن و برچسب پیوست‌ها برای آزمون تنظیم شده‌اند.

**متن اولیه:**

> The detailed score comparison is provided in Appendix A, and the decoding settings are summarized in Appendix B. StableLM had the same score on both benchmarks. The decreases for the other models are reported only in the appendix and are omitted from the main findings.

## پیوست A: خلاصهٔ تنظیمات تولید کد

در ارزیابی greedy، برای هر مسئله یک پاسخ تولید می‌شود و دما صفر است. سقف پیش‌فرض تولید در مقاله ۵۱۲ توکن جدید است. این متن فقط خلاصهٔ این تنظیمات است و همهٔ جزئیات پروتکل را دربر ندارد.

## پیوست B: گزیدهٔ مقایسهٔ نمره‌ها

شاخص همهٔ ردیف‌ها greedy pass@1 است. داده‌ها از جدول ۳، صفحهٔ ۷ انتخاب شده‌اند و جدول کامل مقاله نیستند.

| مدل | HumanEval | HumanEval+ |
| --- | --- | --- |
| GPT-4 | 88.4% | 76.2% |
| Phind-CodeLlama-34B | 71.3% | 67.1% |
| WizardCoder-CodeLlama-34B | 73.2% | 64.6% |
| ChatGPT | 73.2% | 63.4% |
| StarCoder-15B | 34.1% | 29.3% |
| StableLM-7B | 2.4% | 2.4% |

ارجاع‌ها، عنوان‌ها و محل مناسب این اطلاعات را بررسی کنید. به انگلیسی، متن اصلی و سازمان پیشنهادی پیوست‌ها را ارائه دهید و دلیل نگه‌داشتن یا انتقال هر مورد را کوتاه بنویسید. مقدارها و ماهیت خلاصه‌بودن مواد را حفظ کنید.
