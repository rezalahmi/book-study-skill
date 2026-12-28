<div dir="rtl" lang="fa">

# مهارت مطالعهٔ کتاب با هوش مصنوعی (book-study)

مهارت `book-study` به دستیار هوش مصنوعی شما می‌گوید چطور کتاب‌های PDF یا DOCX را فصل‌به‌فصل بررسی کند. پردازش هر فصل به‌صورت جداگانه کمک می‌کند مصرف توکن کمتر شود. پاسخ‌ها به‌طور پیش‌فرض فارسی هستند، مگر اینکه زبان دیگری بخواهید.

برای هر فصل، این مهارت خروجی‌های قابل دانلود زیر را آماده می‌کند:

- خلاصه‌ای منسجم در ۱۵۰ تا ۴۰۰ کلمه، شامل مفاهیم کلیدی، استدلال‌ها، مثال‌ها و نکات کلیدی
- فلش‌کارت تعاملی (۸ تا ۱۵ کارت) در یک فایل HTML که بدون اینترنت هم در مرورگر باز می‌شود
- ۵ تا ۱۰ سؤال مروری چندگزینه‌ای و تشریحی، همراه با پاسخ‌نامه
- واژه‌نامهٔ تخصصی (Glossary): اصطلاحات فنی فصل با اصطلاح اصلی به زبان منبع (معمولاً انگلیسی)، معادل فارسی، و توضیح کوتاه و روشن به فارسی

## تکنیک‌های یادگیری فعال

- بازیابی فعال (Retrieval Practice): پاسخ به سؤال‌ها بدون نگاه کردن به متن
- تکرار با فاصله (Spaced Repetition): پیشنهاد زمان‌بندی برای مرور فلش‌کارت‌ها
- تکنیک فاینمن (Feynman Technique): توضیح مفاهیم به زبان ساده
- پرسش‌سازی (Question Generation): تشویق به ساختن سؤال از متن
- ارتباط‌سازی (Elaboration): پیوند دادن مطالب به دانش قبلی یا زندگی واقعی
- خلاصه فعال (Active Summarization): نوشتن یا بازنویسی خلاصه با کلمات خود خواننده

## ساختار مخزن

- فایل [SKILL.md](SKILL.md): دستورالعمل‌های مهارت برای دستیار هوش مصنوعی
- فایل [references/flashcard-template.html](references/flashcard-template.html): قالب فلش‌کارت‌های تعاملی

## روش استفاده

پوشهٔ این مخزن را، با حفظ ساختار فایل‌ها، به پوشهٔ مهارت‌های دستیار هوش مصنوعی خود (مثل Cursor، Claude یا Grok Bot) اضافه کنید. اگر دستیار شما از مهارت‌ها پشتیبانی نمی‌کند، متن `SKILL.md` را در گفتگو قرار دهید و فایل `references/flashcard-template.html` را هم پیوست کنید.

سپس فایل PDF یا DOCX کتاب را به دستیار بدهید و بگویید کدام فصل را می‌خواهید بخوانید. اگر تشخیص فصل‌ها مبهم باشد، دستیار محدودهٔ صفحات را از شما می‌پرسد. برای استفاده از فلش‌کارت‌ها، فایل HTML خروجی را در مرورگر باز کنید.

</div>

---

## English summary

**book-study** is an AI agent skill for studying PDF or DOCX books chapter by chapter to keep token usage low. For each chapter, it produces a 150–400 word summary, 8–15 interactive flashcards in a single offline HTML file, 5–10 review questions with an answer key, and a technical glossary (source term, Persian equivalent, and a short Persian explanation), using six active learning techniques. Output is in Persian unless another language is requested. Copy the folder into your agent's skills directory, or provide `SKILL.md` together with `references/flashcard-template.html`.
