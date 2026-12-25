# User Guide / Benutzerhandbuch / راهنمای کاربر

**Risk Assessment Toolkit — by Iman Rashidi, Dipl.-Ing. | HSE Security QC Project Management | Essen, NRW**

- ▶️ **Live app / Live-App / برنامه زنده:** https://iman-rashidi.github.io/risk-assessment-toolkit/
- 📘 **README:** [README.md](README.md)
- 💻 **GitHub:** https://github.com/Iman-Rashidi/risk-assessment-toolkit
- 🌐 **Website:** https://iman-rashidi.github.io/ · **ORCID:** https://orcid.org/0009-0009-2167-8236 · **LinkedIn:** https://www.linkedin.com/in/dipl-ing-iman-rashidi/
- 🎬 **Promo video:** https://iman-rashidi.github.io/risk-assessment-toolkit/promo-video.svg

---

## Deutsch

### 1. App öffnen und Sprache wählen
1. Öffnen Sie die Live-App: https://iman-rashidi.github.io/risk-assessment-toolkit/
2. Klicken Sie oben auf **Deutsch**, **English** oder **فارسی**. Die App merkt sich die Sprache in Ihrem Browser.
3. Es ist keine Installation und keine Anmeldung nötig. Daten werden nur lokal in Ihrem Browser gespeichert (localStorage) — exportieren Sie wichtige Ergebnisse regelmäßig.

### 2. Risikoregister verwenden (Schritt für Schritt)
1. Geben Sie im Feld **Hazard / Gefährdung** die Gefährdung ein, z. B. „Funkenflug bei Heißarbeit nahe brennbaren Stoffen“.
2. Tragen Sie **Maßnahmen (Controls)** ein, z. B. „Heißarbeitsfreigabe, Brandwache 60 Minuten, brennbare Stoffe entfernen/abdecken“.
3. Tragen Sie **Verantwortlichen (Owner)** und **Fälligkeitsdatum (Due)** ein.
4. Stellen Sie **L** (Eintrittswahrscheinlichkeit 1–5) und **S** (Schwere 1–5) ein — oder klicken Sie unten in der 5×5-Matrix auf die passende Zelle, dann werden L und S automatisch übernommen.
5. Klicken Sie auf **Risiko hinzufügen**. Der Risikowert L×S erscheint farbig in der Tabelle: 1–4 niedrig (grün), 5–9 mittel (gelb), 10–16 hoch (orange), 17–25 extrem (rot).
6. Mit **✕** löschen Sie eine Zeile. Prüfen Sie nach Umsetzung der Maßnahmen das Restrisiko und passen Sie L/S an bzw. legen Sie einen neuen Eintrag an.

**Beispiel:** Funkenflug, L=3, S=4 → Risikowert **12 (hoch)** → Management-Maßnahme mit Frist und Verantwortlichem; nach Maßnahmen L=2, S=4 → **8 (mittel)**.

### 3. 5×5-Risikomatrix
- Klicken Sie auf eine Zelle: Zeile = Wahrscheinlichkeit, Spalte = Schwere. Die Anzeige zeigt z. B. „L=3 × S=4 = 12“.
- Orientierung: 1 = selten/vernachlässigbar, 3 = möglich/moderat, 5 = fast sicher/katastrophal. Vorlage: [templates/risk-matrix.md](templates/risk-matrix.md).

### 4. Fishbone / Ishikawa 6M
1. Schreiben Sie die **Wirkung (Effect)** in das Feld, z. B. „Bindefehler in der Schweißnaht“.
2. Füllen Sie die sechs Ursachenfelder aus: **Mensch, Maschine, Material, Methode, Messung, Milieu/Umgebung**.
3. Das Diagramm aktualisiert sich sofort. Markieren Sie die wahrscheinlichsten Ursachen und prüfen Sie sie mit Nachweisen (z. B. WPS, Prüfprotokolle) — erst dann die Grundursache festlegen. Vorlage: [templates/fishbone-ishikawa-6m.md](templates/fishbone-ishikawa-6m.md).

**Beispiel Bindefehler:** Mensch = Technik/Ermüdung; Maschine = instabiler Lichtbogen; Material = feuchte Elektroden; Methode = WPS-Parameter nicht eingehalten; Messung = keine VT/UT dokumentiert; Milieu = Wind/Kälte/schlechtes Licht.

### 5. FMEA-RPN-Rechner
1. Tragen Sie **Fehlerart, Auswirkung und Ursache** ein.
2. Bewerten Sie **S** (Schwere), **O** (Auftreten) und **D** (Entdeckung), jeweils 1–10. **RPN = S × O × D** wird sofort berechnet.
3. Tragen Sie **Maßnahmen** ein und klicken Sie auf **FMEA-Zeile hinzufügen**.
4. Priorisieren Sie hohe RPN — aber: **S ≥ 9 erfordert immer Maßnahmen**, auch bei niedriger RPN. Nach Maßnahmen neu bewerten.

**Beispiel:** Bindefehler, S=8, O=4, D=5 → **RPN 160** → WPS prüfen, Vorwärmung kontrollieren, VT + UT → neu S=8, O=2, D=3 → **RPN 48**. Vorlage: [templates/fmea.md](templates/fmea.md).

### 6. Export und Druck
- **Export CSV:** Risikoregister als CSV (Excel-kompatibel).
- **Export JSON:** Register + FMEA als JSON zur Weiterverarbeitung/Sicherung.
- **Drucken / PDF:** Druckansicht öffnen und als PDF speichern — geeignet für Schichtübergabe und Dokumentation.

### 7. Feedback geben
- Wählen Sie unten in der App die wichtigsten Funktionen aus, schreiben Sie Ihre Idee dazu und klicken Sie auf **Feedback als GitHub-Issue senden** (GitHub-Konto nötig), oder kommentieren Sie auf LinkedIn. Siehe auch [CONTRIBUTING.md](CONTRIBUTING.md).

### 8. Checklisten-Vorlage
- Für Tätigkeit/Schicht: [templates/risk-checklist.md](templates/risk-checklist.md) kopieren, Gefährdungen ankreuzen, Maßnahmen nach Hierarchie (beseitigen → ersetzen → technisch → organisatorisch → PSA) festlegen, offene Punkte schriftlich an die Folgeschicht übergeben.

---

## English

### 1. Open the app and choose your language
1. Open the live app: https://iman-rashidi.github.io/risk-assessment-toolkit/
2. Click **Deutsch**, **English** or **فارسی** at the top. The app remembers your language in your browser.
3. No installation or sign-in is required. Data is stored only locally in your browser (localStorage) — export important results regularly.

### 2. Use the risk register (step by step)
1. Enter the **hazard**, e.g. “Hot-work sparks near flammable materials”.
2. Enter **controls**, e.g. “Hot-work permit, 60-minute fire watch, remove/cover flammables”.
3. Enter the **owner** and **due date**.
4. Set **L** (likelihood 1–5) and **S** (severity 1–5) — or click the matching cell in the 5×5 matrix below and L/S are filled in automatically.
5. Click **Add risk**. The score L×S appears colour-coded: 1–4 low (green), 5–9 medium (yellow), 10–16 high (orange), 17–25 extreme (red).
6. Delete a row with **✕**. After implementing controls, review the residual risk and adjust L/S or add a new entry.

**Example:** Hot-work sparks, L=3, S=4 → score **12 (high)** → management action with owner and deadline; after controls L=2, S=4 → **8 (medium)**.

### 3. 5×5 risk matrix
- Click a cell: row = likelihood, column = severity. The display shows e.g. “L=3 × S=4 = 12”.
- Guide: 1 = rare/negligible, 3 = possible/moderate, 5 = almost certain/catastrophic. Template: [templates/risk-matrix.md](templates/risk-matrix.md).

### 4. Fishbone / Ishikawa 6M
1. Type the **effect**, e.g. “Lack of fusion in the weld seam”.
2. Complete the six cause fields: **Manpower, Machine, Material, Method, Measurement, Environment**.
3. The diagram updates instantly. Mark the most likely causes and verify them with evidence (e.g. WPS, inspection records) before confirming a root cause. Template: [templates/fishbone-ishikawa-6m.md](templates/fishbone-ishikawa-6m.md).

**Welding example:** Manpower = technique/fatigue; Machine = unstable arc; Material = damp electrodes; Method = WPS parameters not followed; Measurement = no VT/UT recorded; Environment = wind/cold/poor lighting.

### 5. FMEA RPN calculator
1. Enter **failure mode, effect and cause**.
2. Score **S** (severity), **O** (occurrence) and **D** (detection), each 1–10. **RPN = S × O × D** is calculated instantly.
3. Enter **actions** and click **Add FMEA row**.
4. Prioritise high RPN — but **S ≥ 9 always requires action**, even with a low RPN. Re-score after actions.

**Example:** Lack of fusion, S=8, O=4, D=5 → **RPN 160** → verify WPS, control preheat, VT + UT → new S=8, O=2, D=3 → **RPN 48**. Template: [templates/fmea.md](templates/fmea.md).

### 6. Export and print
- **Export CSV:** risk register as CSV (Excel-compatible).
- **Export JSON:** register + FMEA as JSON for further processing/backup.
- **Print / PDF:** open the print view and save as PDF — suitable for shift handover and documentation.

### 7. Give feedback
- Select the most important features at the bottom of the app, add your idea and click **Send feedback via GitHub Issue** (GitHub account required), or comment on LinkedIn. See also [CONTRIBUTING.md](CONTRIBUTING.md).

### 8. Checklist template
- For each task/shift: copy [templates/risk-checklist.md](templates/risk-checklist.md), tick hazards, define controls by hierarchy (eliminate → substitute → engineering → administrative → PPE) and hand open items over to the next shift in writing.

---

## فارسی

### ۱. باز کردن برنامه و انتخاب زبان
۱. برنامه زنده را باز کنید: https://iman-rashidi.github.io/risk-assessment-toolkit/
۲. در بالای صفحه روی **Deutsch**، **English** یا **فارسی** کلیک کنید. برنامه زبان شما را در مرورگر به خاطر می‌سپارد.
۳. نیازی به نصب یا ورود نیست. داده‌ها فقط به‌صورت محلی در مرورگر شما ذخیره می‌شوند (localStorage) — نتایج مهم را مرتب خروجی بگیرید.

### ۲. استفاده از ثبت ریسک (گام‌به‌گام)
۱. **خطر** را وارد کنید، مثلاً «جرقه‌های کار گرم نزدیک مواد قابل اشتعال».
۲. **اقدامات کنترلی** را وارد کنید، مثلاً «مجوز کار گرم، نگهبانی آتش ۶۰ دقیقه، حذف/پوشاندن مواد قابل اشتعال».
۳. **مسئول** و **مهلت** را وارد کنید.
۴. **L** (احتمال وقوع ۱ تا ۵) و **S** (شدت ۱ تا ۵) را تنظیم کنید — یا روی خانه مناسب در ماتریس ۵×۵ کلیک کنید تا L و S خودکار پر شوند.
۵. روی **افزودن ریسک** کلیک کنید. امتیاز L×S با رنگ نمایش داده می‌شود: ۱ تا ۴ کم (سبز)، ۵ تا ۹ متوسط (زرد)، ۱۰ تا ۱۶ زیاد (نارنجی)، ۱۷ تا ۲۵ بسیار زیاد (قرمز).
۶. با **✕** یک ردیف را حذف کنید. پس از اجرای اقدامات، ریسک باقی‌مانده را بررسی و L/S را اصلاح کنید یا ردیف جدید بسازید.

**مثال:** جرقه کار گرم، L=3 و S=4 → امتیاز **۱۲ (زیاد)** → اقدام مدیریتی با مسئول و مهلت؛ پس از اقدامات L=2 و S=4 → **۸ (متوسط)**.

### ۳. ماتریس ریسک ۵×۵
- روی یک خانه کلیک کنید: ردیف = احتمال، ستون = شدت. نمایش مثلاً «L=3 × S=4 = 12» است.
- راهنما: ۱ = نادر/ناچیز، ۳ = ممکن/متوسط، ۵ = تقریباً قطعی/فاجعه‌بار. قالب: [templates/risk-matrix.md](templates/risk-matrix.md)

### ۴. استخوان ماهی / ایشیکاوا 6M
۱. **اثر/مسئله** را بنویسید، مثلاً «عدم ذوب و اتصال در درز جوش».
۲. شش دسته علت را کامل کنید: **نیروی انسانی، ماشین، مواد، روش، اندازه‌گیری، محیط**.
۳. نمودار فوراً به‌روز می‌شود. محتمل‌ترین علت‌ها را مشخص و با شواهد (مانند WPS و سوابق بازرسی) بررسی کنید، سپس علت ریشه‌ای را تأیید کنید. قالب: [templates/fishbone-ishikawa-6m.md](templates/fishbone-ishikawa-6m.md)

**مثال جوشکاری:** نیروی انسانی = تکنیک/خستگی؛ ماشین = قوس ناپایدار؛ مواد = الکترود مرطوب؛ روش = عدم رعایت پارامترهای WPS؛ اندازه‌گیری = ثبت‌نشدن VT/UT؛ محیط = باد/سرما/نور ضعیف.

### ۵. ماشین‌حساب RPN در FMEA
۱. **حالت خرابی، اثر و علت** را وارد کنید.
۲. **S** (شدت)، **O** (وقوع) و **D** (شناسایی) را از ۱ تا ۱۰ امتیاز دهید. **RPN = S × O × D** فوراً محاسبه می‌شود.
۳. **اقدامات** را وارد و روی **افزودن ردیف FMEA** کلیک کنید.
۴. RPN بالا را در اولویت بگذارید — اما **S ≥ 9 همیشه نیازمند اقدام است**، حتی با RPN پایین. پس از اقدامات دوباره ارزیابی کنید.

**مثال:** عدم ذوب و اتصال، S=8 و O=4 و D=5 → **RPN 160** → بررسی WPS، کنترل پیش‌گرمایش، VT + UT → جدید S=8 و O=2 و D=3 → **RPN 48**. قالب: [templates/fmea.md](templates/fmea.md)

### ۶. خروجی و چاپ
- **Export CSV:** ثبت ریسک به‌صورت CSV (سازگار با Excel).
- **Export JSON:** ثبت ریسک + FMEA به‌صورت JSON برای پردازش/پشتیبان‌گیری.
- **چاپ / PDF:** نمای چاپ را باز و به‌صورت PDF ذخیره کنید — مناسب تحویل شیفت و مستندسازی.

### ۷. ارسال بازخورد
- در پایین برنامه مهم‌ترین قابلیت‌ها را انتخاب کنید، ایده خود را بنویسید و روی **ارسال بازخورد از طریق GitHub Issue** کلیک کنید (حساب GitHub لازم است) یا در LinkedIn نظر بدهید. همچنین ببینید: [CONTRIBUTING.md](CONTRIBUTING.md)

### ۸. قالب چک‌لیست
- برای هر فعالیت/شیفت: [templates/risk-checklist.md](templates/risk-checklist.md) را کپی کنید، خطرات را علامت بزنید، اقدامات را بر اساس سلسله‌مراتب (حذف ← جایگزینی ← مهندسی ← اداری ← تجهیزات حفاظت فردی) تعیین کنید و موارد باز را کتبی به شیفت بعدی تحویل دهید.

---

## ⚠️ Safety Disclaimer / Sicherheits-Hinweis / سلب مسئولیت ایمنی

**EN:** This toolkit is a free educational and documentation aid. It does **not** replace a professional risk assessment, applicable laws and regulations, company procedures, permits to work, manufacturer instructions or the judgement of qualified HSE/security/QC professionals. Scores (matrix, RPN) are prioritisation aids, not proof of safety. Always verify hazards, controls and legal requirements on site, involve competent persons, and stop work if there is imminent danger. Use at your own risk; the author accepts no liability for decisions made with this tool.

**DE:** Dieses Toolkit ist eine kostenlose Hilfe für Ausbildung und Dokumentation. Es ersetzt **keine** professionelle Gefährdungsbeurteilung, keine Gesetze und Vorschriften, keine betrieblichen Verfahren, Arbeitserlaubnisse, Herstelleranweisungen oder das Urteil qualifizierter HSE-/Security-/QC-Fachkräfte. Bewertungen (Matrix, RPN) sind Priorisierungshilfen, kein Sicherheitsnachweis. Prüfen Sie Gefährdungen, Maßnahmen und rechtliche Anforderungen immer vor Ort, beziehen Sie sachkundige Personen ein und stoppen Sie die Arbeit bei unmittelbarer Gefahr. Nutzung auf eigenes Risiko; der Autor übernimmt keine Haftung für Entscheidungen mit diesem Werkzeug.

**FA:** این مجموعه ابزار یک کمک آموزشی و مستندسازی رایگان است و جایگزین ارزیابی حرفه‌ای ریسک، قوانین و مقررات، رویه‌های شرکت، مجوزهای کار، دستورالعمل‌های سازنده یا قضاوت متخصصان واجد شرایط HSE/امنیت/QC **نمی‌شود**. امتیازها (ماتریس، RPN) ابزار اولویت‌بندی هستند، نه اثبات ایمنی. همیشه خطرات، اقدامات کنترلی و الزامات قانونی را در محل بررسی کنید، افراد صلاحیت‌دار را درگیر کنید و در صورت خطر فوری کار را متوقف کنید. استفاده با مسئولیت خودتان است؛ نویسنده مسئولیتی در قبال تصمیم‌های گرفته‌شده با این ابزار نمی‌پذیرد.

---

**Author / Autor / نویسنده:** Iman Rashidi, Dipl.-Ing., Essen, NRW — [Website](https://iman-rashidi.github.io/) · [ORCID](https://orcid.org/0009-0009-2167-8236) · [LinkedIn](https://www.linkedin.com/in/dipl-ing-iman-rashidi/) · [README](README.md) · [Live App](https://iman-rashidi.github.io/risk-assessment-toolkit/)
