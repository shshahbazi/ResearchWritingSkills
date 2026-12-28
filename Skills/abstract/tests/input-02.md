# ورودی آزمون ۰۲: چکیده

فقط اطلاعات زیر را مبنا قرار دهید. بستهٔ زیر به مقایسهٔ GPT-4 در Liu et al. (2023) محدود است؛ چکیدهٔ اولیه برای آزمون نوشته شده است.

**زمینه و هدف:** مجموعه‌آزمون‌های محدود ممکن است کد نادرست را درست ارزیابی کنند. هدف، مقایسهٔ نمرهٔ صحت عملکردی GPT-4 در HumanEval و HumanEval+ است.

**روش:** هر دو مجموعه شامل همان ۱۶۴ مسئلهٔ Python هستند. در ارزیابی GPT-4 از تولید greedy و شاخص greedy pass@1 استفاده شده است. HumanEval+ آزمون‌های گسترده‌تری دارد؛ مقاله همچنین اصلاح پیاده‌سازی‌های مرجع را گزارش می‌کند.

**یافتهٔ اصلی:**

| مدل و شاخص | HumanEval | HumanEval+ |
| --- | --- | --- |
| GPT-4؛ greedy pass@1 | 88.4% | 76.2% |

**برداشت قابل پشتیبانی:** ارزیابی با آزمون‌های اولیه می‌تواند صحت کد را بیش‌برآورد کند. این مقایسه شاهدی برای بهبود یا افت توانایی خود مدل در تولید کد نیست و صحت کد برای تمام ورودی‌های ممکن را اثبات نمی‌کند.

**چکیدهٔ اولیه:**

> Software has become important in many areas of everyday life, and programming is an important activity in the development of software systems. Researchers have therefore devoted substantial attention to tools that can generate code from descriptions written in natural language. Large language models are among the tools now used for this purpose, and evaluating their outputs requires suitable programming problems and tests. HumanEval provides Python tasks for this kind of assessment, while HumanEval+ supplies a more extensive evaluation. This study compared GPT-4 on the same 164 Python tasks under greedy decoding. Greedy pass@1 was 88.4% on HumanEval and 76.2% on HumanEval+. The remaining sections describe the evaluation and its context in detail. We conclude by discussing the implications of the comparison and possible improvements to code evaluation.

چکیده را به یک بند انگلیسی ۱۰۰ تا ۱۲۵ واژه‌ای بازنویسی کنید. هدف، روش، هر دو نمره و برداشت اصلی را حفظ کنید. شمار واژه را جداگانه بنویسید؛ هر واحد جداشده با فاصله یک واژه شمرده می‌شود.
