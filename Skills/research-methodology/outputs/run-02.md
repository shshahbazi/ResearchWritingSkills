# خروجی آزمون ۰۲: روش پژوهش و متدولوژی

- تاریخ: 2026-12-28
- عامل اجراکننده: Codex — مدل `gpt-6.1-sol`
- مهارت: [SKILL.md](../SKILL.md)
- ورودی: [input-02.md](../tests/input-02.md)

## متن خروجی

شرح روش:

Liu et al. (2023) used HumanEval, which contains 164 Python tasks with function signatures, problem descriptions, reference implementations, and initial tests. To expand the test inputs, ChatGPT received the reference implementation and example inputs and generated new seed inputs. Type-aware mutation then modified these inputs to produce additional test inputs.

For the selected GPT-4 evaluation, one solution was generated per task using greedy decoding. Differential testing compared the generated code's outputs with those of the reference implementation on the test inputs. Performance was reported as greedy pass@1.

موارد اصلاح:

| عبارت یا ادعای متن اولیه | اصلاح و دلیل |
| --- | --- |
| GPT-4 ورودی‌های اولیهٔ آزمون را تولید کرد. | در اطلاعات ارائه‌شده، ChatGPT ورودی‌های اولیه را تولید می‌کند؛ GPT-4 مدلِ مورد ارزیابی است. |
| جهش روی کد تولیدشده اعمال شد. | جهش آگاه از نوع روی ورودی‌های آزمون اعمال می‌شود تا ورودی‌های بیشتری ساخته شود. |
| ChatGPT دربارهٔ صحت پاسخ‌ها داوری کرد. | مبنای بررسی صحت، مقایسهٔ خروجی کد با خروجی پیاده‌سازی مرجع در آزمون تفاضلی است. |
| برای GPT-4، تعداد ۲۰۰ پاسخ در دمای 0.8 تولید شد. | ارزیابی منتخب GPT-4 از تولید greedy و یک پاسخ برای هر مسئله استفاده می‌کند. تنظیم ۲۰۰ نمونه در دماهای 0.2، 0.4، 0.6 و 0.8 برای بسیاری از مدل‌های دیگر گزارش شده است. |

ترتیب مراحل در شرح روش، دریافت مسائل و مواد اولیه، تولید ورودی‌های اولیه با ChatGPT، گسترش آن‌ها با جهش، تولید پاسخ GPT-4 و سپس مقایسه با پیاده‌سازی مرجع است.

این متن، خلاصهٔ مراحل موجود است. برای تکرار دقیق، نسخهٔ مدل‌ها و داده‌ها، متن پرامپت‌ها، تعداد و تنظیمات تولید ورودی‌های آزمون، محیط اجرا، معیار قبولی و حد زمان اجرای آزمون‌ها را ارائه کنید؛ این جزئیات در خلاصه مشخص نشده‌اند.

[ارزیابی این خروجی](review-02.md)
