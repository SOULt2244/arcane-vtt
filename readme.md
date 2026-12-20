<div align="center">

# ✦ Arcane VTT

**A Zero-Dependency, Single-File, Offline-First Virtual Tabletop (VTT) for D&D 5e**  
*Built from scratch through **Vibe Coding** (AI-Assisted Development) — Crafted with an Obsidian & Gold aesthetic.*

[🇬🇧 English](#-english) • [🇮🇷 فارسی](#-فارسی) • [🚀 Live Demo](https://soult2244.github.io/arcane-vtt/)

</div>

---

## 🇬🇧 English

### About the Project
**Arcane VTT** started from a simple need at the gaming table: a fast, mobile-friendly, RTL-ready Virtual Tabletop without heavy frameworks or complex setups. Built entirely using **Vibe Coding** workflows, it packs over **15,000 lines of vanilla HTML, CSS, and JavaScript** into a single self-contained file—combining a custom 3D physics dice engine, real-time multiplayer sync, voice chat, synced ambient music, tactical maps, and full DM moderation tools.

### ✨ Key Features (v1.0)
* **Smart D&D 5e Character Sheet:** Error-proof 4-step character creation wizard (Point Buy, Standard Array, 4d6), automatic stat/modifier calculations, bilingual Spellbook, inventory management, Short/Long Rest mechanics, and automated Death Saving Throws.
* **Custom 3D Dice Engine (Zero External Libraries):** Powered by pure Canvas 2D vector & quaternion math, supporting up to 12 simultaneous 3D dice (with overflow handling for high-dice spells like *Fireball*), procedural Web Audio API sound effects, and mobile shake-to-roll.
* **Online Table & DM Dashboard:** Real-time synchronization via **Supabase Realtime**, built-in voice chat (**LiveKit**), Fullscreen & Classic DM Dashboards, Initiative tracker, 2D Tactical Map with Fog of War, group/individual XP & Milestone controls, and server-secured private Whispers.
* **Synced Ambient Music & Atmosphere:** Built-in royalty-free soundscapes (*Combat*, *Tavern*, *Dungeon*, *Adventure*) controlled by the DM and synced across all players via Realtime Broadcast, featuring smooth **2-second crossfades**, browser autoplay handling, and an **independent player volume slider** (separate from voice chat).
* **Table Moderation & Room Lifecycle:**
  * **Smart Bilingual Profanity Filter:** Normalizes Persian/Arabic characters and English leetspeak to block inappropriate messages before they hit the database, sending silent DM-only alerts.
  * **DM Kick & Unban:** Instantly disconnects a player from LiveKit voice chat, removes them from the room, and prevents immediate re-entry (with an unban option).
  * **DM Voice Controls:** Individual player **Mute/Unmute** and **Mute All** for storytelling moments, with privacy-preserving unmute (unlocks the mic without auto-enabling it).
  * **End Session & Auto-Cleanup:** DMs can cleanly close a room at the end of a session (disconnecting voice/music and returning players to the lobby), backed by an automated **Supabase `pg_cron`** midnight job that purges abandoned/inactive rooms.
* **Responsive Mobile & Desktop UX:** Native RTL layout, fixed mobile bottom navigation bar, desktop keyboard shortcuts, and an in-app 5e quick-reference cheat sheet.

### 🛠 Architecture & Engineering Highlights
* **Single-File Architecture:** Zero build tools, zero npm dependencies—runs directly on GitHub Pages.
* **Backend & Security:** Powered by Supabase (PostgreSQL, Realtime Broadcast, Edge Functions, `pg_cron`) with strict **Row Level Security (RLS)** and `SECURITY DEFINER` RPC functions.
* **Traffic Optimization:** Adaptive polling and incremental tactical map syncing, reducing database egress by **over 98%**.

### 🚀 Roadmap
* **v2.0 — Platform & World Builder:**
  * [ ] Separate Player & DM accounts and dashboards
  * [ ] Campaign & One-Shot discovery and session booking system
  * [ ] **Scenario & World Builder:** Create custom Homebrew worlds with custom races, classes, spells, and leveling systems beyond D&D 5e
  * [ ] Full multi-language support (English / Persian toggle)
* **v3.0 — Arcane Map Maker:**
  * [ ] Interactive drag-to-draw map studio (forests, rivers, roads, mountains)
  * [ ] One-click dynamic terrain transformations (e.g., turning a mountain into an active volcano mid-session) and live weather/lighting effects

---

<div dir="rtl">

## 🇮🇷 فارسی

### درباره پروژه
**Arcane VTT** از یک نیاز واقعی سر میز بازی‌های نقش‌آفرینی متولد شد: یک میز بازی مجازی (Virtual Tabletop) سریع، فارسی، راست‌به‌چپ و کاملاً بهینه برای موبایل و دسکتاپ بدون نیاز به نصب و تنظیمات پیچیده. این پروژه به‌طور کامل با رویکرد **وایب کدینگ (Vibe Coding)** و کمک ایجنت‌های هوش مصنوعی ساخته شده و بیش از **۱۵٬۰۰۰ خط کد** را در یک فایل تک‌صفحه‌ای (Single-File) با تم *Obsidian & Gold* یکپارچه کرده است.

### ✨ امکانات نسخه ۱.۰
* **شیت کاراکتر هوشمند D&D 5e:** ویزارد ۴ مرحله‌ای ضدخطا (Point Buy، Standard Array و 4d6)، محاسبات خودکار Modifierها، کتاب جادو (Spellbook) دوزبانه، مدیریت کوله‌پشتی، استراحت کوتاه/طولانی و ردیاب خودکار Death Saving Throws.
* **موتور تاس‌ریزی سه‌بعدی (بدون کتابخانه خارجی):** پیاده‌سازی‌شده با ریاضیات برداری و Quaternion روی Canvas 2D، پشتیبانی تا ۱۲ تاس هم‌زمان (همراه با محاسبه سرریز برای جادوهای پرتاس مثل Fireball)، افکت‌های صوتی رویه‌ای (Web Audio API) و پرتاب تاس با تکان دادن موبایل.
* **میز آنلاین و داشبورد DM:** همگام‌سازی زنده با **Supabase Realtime**، چت صوتی داخلی (**LiveKit**)، داشبورد تمام‌صفحه و کلاسیک DM، مدیریت Initiative، نقشه تاکتیکی دوبعدی با Fog of War، سیستم مدیریت XP گروهی/فردی و Milestone، و پیام‌های مخفی (Whispers) امن‌شده در سمت سرور.
* **موسیقی اتمسفریک هماهنگ (Synced Ambient Music):** پخش ترک‌های اختصاصی و بدون کپی‌رایت برای حال‌وهوای مختلف بازی (*مبارزه حماسی، میخانه، دانجن ترسناک و ماجراجویی*) با کنترل یک‌کلیک توسط DM، تغییر نرم **Crossfade دو ثانیه‌ای** و اسلایدر ولوم مستقل برای هر بازیکن (جدا از صدای ویس‌چت).
* **ابزارهای مدیریت، امنیت و چرخه عمر اتاق:**
  * **فیلتر هوشمند کلمات نامناسب (فارسی و انگلیسی):** نرمال‌سازی حروف عربی/فارسی و جایگزینی‌های عددی انگلیسی، مسدودسازی پیام قبل از ثبت در دیتابیس و ارسال هشدار مخفی فقط برای DM.
  * **اخراج بازیکن (Kick):** قطع فوری ویس‌چت LiveKit، خروج بازیکن از میز و جلوگیری از ورود مجدد (همراه با لیست اخراجی‌ها و دکمه رفع اخراج).
  * **کنترل ویس‌چت توسط DM:** بی‌صدا کردن تکی (Mute) و **سکوت جمعی (Mute All)** هنگام روایت داستان، همراه با حفظ حریم خصوصی (در حالت رفع بی‌صدا، میکروفون خودکار روشن نمی‌شود و فقط قفلش باز می‌شود).
  * **پایان جلسه و پاک‌سازی خودکار:** امکان بستن کامل اتاق توسط DM در پایان بازی (قطع ویس‌چت و موزیک و بازگشت بازیکن‌ها به لابی) به همراه جاب خودکار نیمه‌شب (**Supabase `pg_cron`**) برای پاک‌سازی اتاق‌های غیرفعال و رهاشده.
* **تجربه کاربری موبایل و دسکتاپ:** طراحی استاندارد RTL، نوار تب ثابت پایین صفحه در موبایل، کلیدهای میانبر دسکتاپ و برگه تقلب قوانین ۵e.

### 🛠 معماری و نکات فنی
* **معماری تک‌فایل (Single-File):** بدون نیاز به فریم‌ورک یا Build Tool؛ آماده اجرا روی GitHub Pages.
* **بک‌اند و امنیت:** استفاده از Supabase (Postgres + Realtime Broadcast + Edge Functions + `pg_cron`) با سیاست‌های سخت‌گیرانه **RLS** و توابع `SECURITY DEFINER` RPC.
* **بهینه‌سازی ترافیک:** Polling تطبیقی و حذف دانلود تکراری نقشه تاکتیکی با بیش از **۹۸٪ کاهش مصرف ترافیک (Egress)**.

### 🚀 نقشه راه (Roadmap)
* **نسخه ۲.۰ — پلتفرم جامع و سناریوسازی:**
  * [ ] ثبت‌نام و داشبورد اختصاصی برای **بازیکنان** و **DMها**
  * [ ] بخش معرفی و **رزرو کمپین‌ها و وان‌شات‌ها**
  * [ ] **استودیوی سناریوسازی (World Builder):** ساخت دنیای اختصاصی با نژادها، کلاس‌ها، جادوها و سیستم لول‌بندی دلخواه خارج از محدودیت‌های ۵e
  * [ ] پشتیبانی کامل از حالت دوزبانه (فارسی / انگلیسی)
* **نسخه ۳.۰ — استودیوی مپ‌سازی تعاملی (Arcane Map Maker):**
  * [ ] کشیدن سریع جنگل، رودخانه، جاده و کوه با موس یا لمس انگشت
  * [ ] تغییرات پویا با یک کلیک (مثل تبدیل کوه به آتشفشان فعال وسط بازی) و افکت‌های آب‌وهوا و نورپردازی

</div>