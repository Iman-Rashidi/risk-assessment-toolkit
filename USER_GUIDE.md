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


---

# Full Explanation: Purpose, Workflow, Standards & Limitations

## Deutsch — Zweck, Arbeitsablauf, Normengrundlage und Grenzen

### Zweck der Software
Das Risk Assessment Toolkit hilft Teams in HSE, Security, Qualitätskontrolle (QC), Projektmanagement und Schichtbetrieb, Gefährdungen und Fehlerarten strukturiert zu erfassen, Risiken einheitlich zu bewerten, Ursachen zu analysieren, Maßnahmen mit Verantwortlichen und Fristen zu verfolgen und Ergebnisse für Übergaben, Audits und Entscheidungen zu dokumentieren. Es verbindet Risikoregister, 5×5-Matrix, Fishbone/Ishikawa 6M, FMEA und Checklisten in einer dreisprachigen Oberfläche (DE/EN/FA).

### Empfohlener Arbeitsablauf (Workflow)
1. **Kontext festlegen:** Tätigkeit, Bereich, Schicht, Beteiligte, relevante Verfahren/Freigaben und Akzeptanzkriterien klären (angelehnt an ISO 31000: Kontext, Risikokriterien).
2. **Gefährdungen/Fehlerarten identifizieren:** Checkliste durchgehen, Begehung/Beobachtung, Erfahrungen und Vorfälle einbeziehen; bei Problemen Fishbone 6M und 5× Warum nutzen.
3. **Risiko analysieren:** Wahrscheinlichkeit (L) und Schwere (S) in der 5×5-Matrix bewerten; bei Prozess-/Produktfehlern zusätzlich FMEA mit S/O/D und RPN.
4. **Risiko bewerten:** Risikowert/RPN mit Kriterien vergleichen, Prioritäten setzen, hohe Schwere (S ≥ 9 in FMEA) immer behandeln.
5. **Maßnahmen nach Hierarchie festlegen:** beseitigen → ersetzen → technische Maßnahmen → organisatorische Maßnahmen/Freigaben → PSA. Verantwortlichen und Frist eintragen.
6. **Umsetzen und Restrisiko prüfen:** Wirksamkeit kontrollieren, L/S bzw. S/O/D neu bewerten, offene Punkte eskalieren.
7. **Dokumentieren und übergeben:** CSV/JSON/PDF exportieren, Schichtübergabe schriftlich, Änderungen und Entscheidungen nachvollziehbar festhalten.
8. **Überwachen und verbessern:** Fristen, Vorfälle, Audits und Feedback auswerten; Bewertung bei Änderungen (MOC), neuen Erkenntnissen oder nach Vorfällen aktualisieren (PDCA, ISO 45001).

### Wie die einzelnen Abschnitte funktionieren
- **Risikoregister:** Zentrale Liste aller Risiken mit Gefährdung, Maßnahmen, Verantwortlichem, L×S-Wert, Frist. So bleibt sichtbar, was offen, hoch priorisiert oder überfällig ist. Daten bleiben lokal im Browser; Export dient als Sicherung/Übergabe.
- **5×5-Matrix:** Visuelle Priorisierung. L (1–5) × S (1–5) = 1–25. Farben helfen bei Entscheidungen, ersetzen aber keine fachliche Beurteilung der Schwere und der Exposition.
- **Fishbone/Ishikawa 6M:** Ursachenanalyse in Mensch, Maschine, Material, Methode, Messung, Milieu. Wirkung rechts, Ursachen links sammeln, wahrscheinlichste Ursachen markieren und mit Nachweisen prüfen.
- **5× Warum:** Von der Wirkung ausgehend fünfmal „Warum?“ fragen, bis eine beeinflussbare Grundursache erreicht ist. Beispiel: Bindefehler → zu geringe Wärmeeinbringung → Parameter nicht eingehalten → WPS nicht am Arbeitsplatz → Dokumentenlenkung fehlt → Prozess der Bereitstellung verbessern. Jede Antwort mit Fakten belegen, nicht raten.
- **FMEA (IEC 60812):** Systematische Analyse von Fehlerarten, Auswirkungen, Ursachen und vorhandenen Kontrollen. S/O/D jeweils 1–10, RPN = S×O×D. Maßnahmen senken vor allem O (Auftreten) und D (Entdeckung); S sinkt nur durch Design-/Prozessänderung. Nach Maßnahmen neu bewerten.
- **Checkliste:** Sicherstellt, dass typische Gefährdungen (mechanisch, elektrisch, chemisch, Brand, Höhe, enge Räume, Heißarbeit, Security, Umwelt, menschliche Faktoren, Qualität, Notfall) nicht vergessen werden.
- **Export/Druck:** CSV für Tabellenkalkulation, JSON für Weiterverarbeitung, PDF für Übergabe/Audit. Vor dem Teilen personenbezogene/vertrauliche Daten entfernen.
- **Feedback-Abschnitt:** Funktionen auswählen und als GitHub-Issue senden; hilft, die Software an realen HSE-/QC-/Security-Bedürfnissen auszurichten.

### Normengrundlage (Orientierung, keine Zertifizierung)
- **ISO 31000 (Risikomanagement):** Prinzipien, Rahmenwerk und Prozess — Kontext, Identifikation, Analyse, Bewertung, Behandlung, Überwachung, Kommunikation. Das Toolkit folgt dieser Logik.
- **ISO 45001 (Arbeitsschutz-Managementsystem):** Gefährdungen ermitteln, Risiken und Chancen bewerten, Maßnahmenhierarchie anwenden, Beteiligung der Beschäftigten, PDCA und dokumentierte Information.
- **IEC 60812 (FMEA/FMECA):** Verfahren zur Analyse von Fehlerarten und -auswirkungen; Grundlage für S/O/D, RPN und Maßnahmenverfolgung in diesem Toolkit.
- **Ishikawa-Diagramm:** Qualitätswerkzeug zur strukturierten Ursachenanalyse (6M).
- **5× Warum:** Einfache Ursachenanalyse-Methode aus dem Qualitätsmanagement.
- **Hierarchie der Maßnahmen:** Wirksamste Maßnahmen zuerst — Beseitigung und technische Lösungen vor organisatorischen Maßnahmen und PSA, weil PSA von korrekter Nutzung abhängt.
Hinweis: Normen sind urheberrechtlich geschützt; hier werden nur ihre Konzepte in eigenen Worten zusammengefasst. Für verbindliche Anforderungen die Originalnormen und geltenden Vorschriften heranziehen.

### Grenzen — kein Ersatz für Sifa/Fachkraft oder Recht
- Das Toolkit ersetzt **keine** Fachkraft für Arbeitssicherheit (Sifa), keinen Betriebsarzt, keine befähigten/qualifizierten Personen, keine Rechtsberatung und keine behördlichen Genehmigungen/Freigaben.
- Es ersetzt keine gesetzlich geforderte Gefährdungsbeurteilung (z. B. nach ArbSchG/BetrSichV/GefStoffV in Deutschland), keine Betriebsanweisungen, Unterweisungen, Prüfungen oder Erlaubnisscheine.
- Bewertungen sind subjektiv und hängen von Datenqualität, Erfahrung und Kriterien ab. Gleiche RPN kann unterschiedliche Risiken bedeuten; hohe Schwere immer gesondert behandeln.
- Die App speichert nur lokal im Browser, hat keine Benutzerverwaltung, keine Revisionssicherheit und keine automatische Sicherung. Für verbindliche Dokumentation betriebliche Systeme und Freigabeprozesse nutzen.
- Bei unmittelbarer Gefahr: Arbeit stoppen, Bereich sichern, Vorgesetzte/Fachkräfte informieren und Notfallverfahren befolgen.

## English — Purpose, Workflow, Standards Basis and Limitations

### Purpose of the software
The Risk Assessment Toolkit helps teams in HSE, security, quality control (QC), project management and shift operations to record hazards and failure modes in a structured way, score risks consistently, analyse causes, track actions with owners and due dates, and document results for handovers, audits and decisions. It combines a risk register, 5×5 matrix, Fishbone/Ishikawa 6M, FMEA and checklists in a trilingual interface (DE/EN/FA).

### Recommended workflow
1. **Establish the context:** define task, area, shift, people involved, relevant procedures/permits and acceptance criteria (following ISO 31000: context and risk criteria).
2. **Identify hazards/failure modes:** use the checklist, walk-downs/observations, experience and incident history; for problems use Fishbone 6M and 5 Whys.
3. **Analyse the risk:** score likelihood (L) and severity (S) in the 5×5 matrix; for process/product failures also run FMEA with S/O/D and RPN.
4. **Evaluate the risk:** compare score/RPN with your criteria, set priorities, always address high severity (FMEA S ≥ 9).
5. **Define controls by hierarchy:** eliminate → substitute → engineering controls → administrative controls/permits → PPE. Assign an owner and due date.
6. **Implement and check residual risk:** verify effectiveness, re-score L/S or S/O/D, escalate open items.
7. **Document and hand over:** export CSV/JSON/PDF, hand over in writing between shifts, keep changes and decisions traceable.
8. **Monitor and improve:** review deadlines, incidents, audits and feedback; update the assessment after changes (MOC), new knowledge or incidents (PDCA, ISO 45001).

### How each section works
- **Risk register:** central list of all risks with hazard, controls, owner, L×S score and due date, so open, high-priority or overdue items stay visible. Data stays local in your browser; export is your backup/handover.
- **5×5 matrix:** visual prioritisation. L (1–5) × S (1–5) = 1–25. Colours support decisions but do not replace professional judgement on severity and exposure.
- **Fishbone/Ishikawa 6M:** cause analysis across Manpower, Machine, Material, Method, Measurement and Environment. Effect on the right, causes on the left; mark likely causes and verify them with evidence.
- **5 Whys:** starting from the effect, ask “Why?” five times until you reach a cause you can influence. Example: lack of fusion → heat input too low → parameters not followed → WPS not at the workplace → document control missing → improve the provision process. Support every answer with facts, do not guess.
- **FMEA (IEC 60812):** systematic analysis of failure modes, effects, causes and existing controls. S/O/D each 1–10, RPN = S×O×D. Actions mainly reduce O (occurrence) and D (detection); S only falls through design/process change. Re-score after actions.
- **Checklist:** ensures typical hazards (mechanical, electrical, chemical, fire, height, confined space, hot work, security, environment, human factors, quality, emergency) are not forgotten.
- **Export/print:** CSV for spreadsheets, JSON for further processing, PDF for handover/audit. Remove personal/confidential data before sharing.
- **Feedback section:** select features and send them as a GitHub Issue; this helps align the software with real HSE/QC/security needs.

### Standards basis (guidance, not certification)
- **ISO 31000 (risk management):** principles, framework and process — context, identification, analysis, evaluation, treatment, monitoring, communication. The toolkit follows this logic.
- **ISO 45001 (occupational health & safety management):** identify hazards, assess risks and opportunities, apply the hierarchy of controls, worker participation, PDCA and documented information.
- **IEC 60812 (FMEA/FMECA):** procedure for failure mode and effects analysis; basis for S/O/D, RPN and action tracking in this toolkit.
- **Ishikawa diagram:** quality tool for structured cause analysis (6M).
- **5 Whys:** simple root-cause method from quality management.
- **Hierarchy of controls:** most effective controls first — elimination and engineering solutions before administrative controls and PPE, because PPE depends on correct use.
Note: standards are copyrighted; only their concepts are summarised here in our own words. Consult the original standards and applicable regulations for binding requirements.

### Limitations — not a substitute for a safety specialist (Sifa) or legal advice
- This toolkit does **not** replace a qualified occupational safety specialist (Sifa in Germany), an occupational physician, competent/qualified persons, legal advice, or official approvals/permits.
- It does not replace legally required risk assessments (e.g. under ArbSchG/BetrSichV/GefStoffV in Germany), operating instructions, training/instruction, inspections or permits to work.
- Scores are subjective and depend on data quality, experience and criteria. The same RPN can mean different risks; always treat high severity separately.
- The app stores data only locally in the browser, with no user management, no revision-proof audit trail and no automatic backup. Use company systems and approval processes for binding documentation.
- In imminent danger: stop work, secure the area, inform supervisors/specialists and follow emergency procedures.

## فارسی — هدف، گردش کار، مبنای استانداردها و محدودیت‌ها

### هدف نرم‌افزار
مجموعه ابزار ارزیابی ریسک به تیم‌های HSE، امنیت، کنترل کیفیت (QC)، مدیریت پروژه و عملیات شیفتی کمک می‌کند تا خطرات و حالت‌های خرابی را به‌صورت ساخت‌یافته ثبت کنند، ریسک‌ها را یکدست امتیاز دهند، علت‌ها را تحلیل کنند، اقدامات را با مسئول و مهلت پیگیری کنند و نتایج را برای تحویل شیفت، ممیزی و تصمیم‌گیری مستند کنند. این ابزار ثبت ریسک، ماتریس ۵×۵، استخوان ماهی/ایشیکاوا 6M، FMEA و چک‌لیست‌ها را در رابط سه‌زبانه (آلمانی/انگلیسی/فارسی) ترکیب می‌کند.

### گردش کار پیشنهادی
۱. **تعیین زمینه:** فعالیت، محدوده، شیفت، افراد درگیر، رویه‌ها/مجوزهای مرتبط و معیارهای پذیرش را مشخص کنید (مطابق ISO 31000: زمینه و معیارهای ریسک).
۲. **شناسایی خطرات/حالت‌های خرابی:** از چک‌لیست، بازدید/مشاهده، تجربه و سابقه حوادث استفاده کنید؛ برای مسائل از 6M و ۵ چرا بهره ببرید.
۳. **تحلیل ریسک:** احتمال (L) و شدت (S) را در ماتریس ۵×۵ امتیاز دهید؛ برای خرابی‌های فرایند/محصول FMEA با S/O/D و RPN نیز انجام دهید.
۴. **ارزیابی ریسک:** امتیاز/RPN را با معیارها مقایسه کنید، اولویت‌بندی کنید و شدت بالا (در FMEA، S ≥ 9) را همیشه رسیدگی کنید.
۵. **تعیین اقدامات بر اساس سلسله‌مراتب:** حذف ← جایگزینی ← کنترل‌های مهندسی ← کنترل‌های اداری/مجوزها ← تجهیزات حفاظت فردی. مسئول و مهلت تعیین کنید.
۶. **اجرا و بررسی ریسک باقی‌مانده:** اثربخشی را بررسی کنید، L/S یا S/O/D را دوباره امتیاز دهید و موارد باز را ارجاع دهید.
۷. **مستندسازی و تحویل:** خروجی CSV/JSON/PDF بگیرید، تحویل بین شیفت‌ها را کتبی انجام دهید و تغییرات و تصمیم‌ها را قابل ردیابی نگه دارید.
۸. **پایش و بهبود:** مهلت‌ها، حوادث، ممیزی‌ها و بازخورد را بررسی کنید؛ پس از تغییرات (MOC)، دانش جدید یا حوادث ارزیابی را به‌روز کنید (PDCA، ISO 45001).

### هر بخش چگونه کار می‌کند
- **ثبت ریسک:** فهرست مرکزی همه ریسک‌ها با خطر، اقدامات، مسئول، امتیاز L×S و مهلت تا موارد باز، با اولویت بالا یا سررسیدگذشته دیده شوند. داده‌ها فقط محلی در مرورگر می‌مانند؛ خروجی، پشتیبان/تحویل شماست.
- **ماتریس ۵×۵:** اولویت‌بندی بصری. L (۱ تا ۵) × S (۱ تا ۵) = ۱ تا ۲۵. رنگ‌ها به تصمیم کمک می‌کنند اما جای قضاوت حرفه‌ای درباره شدت و مواجهه را نمی‌گیرند.
- **استخوان ماهی/ایشیکاوا 6M:** تحلیل علت در نیروی انسانی، ماشین، مواد، روش، اندازه‌گیری و محیط. اثر در راست، علت‌ها در چپ؛ علت‌های محتمل را مشخص و با شواهد بررسی کنید.
- **۵ چرا:** از اثر شروع کنید و پنج بار «چرا؟» بپرسید تا به علتی قابل‌کنترل برسید. مثال: عدم ذوب و اتصال ← حرارت ورودی کم ← عدم رعایت پارامترها ← نبود WPS در محل کار ← نبود کنترل مستندات ← بهبود فرایند تأمین. هر پاسخ را با واقعیت پشتیبانی کنید، حدس نزنید.
- **FMEA (IEC 60812):** تحلیل نظام‌مند حالت‌های خرابی، اثرها، علت‌ها و کنترل‌های موجود. S/O/D هر یک ۱ تا ۱۰، RPN = S×O×D. اقدامات عمدتاً O (وقوع) و D (شناسایی) را کاهش می‌دهند؛ S فقط با تغییر طراحی/فرایند کم می‌شود. پس از اقدامات دوباره ارزیابی کنید.
- **چک‌لیست:** تضمین می‌کند خطرات معمول (مکانیکی، برقی، شیمیایی، آتش، ارتفاع، فضای محدود، کار گرم، امنیت، محیط زیست، عوامل انسانی، کیفیت، اضطراری) فراموش نشوند.
- **خروجی/چاپ:** CSV برای صفحه‌گسترده، JSON برای پردازش بیشتر، PDF برای تحویل/ممیزی. پیش از اشتراک، داده‌های شخصی/محرمانه را حذف کنید.
- **بخش بازخورد:** قابلیت‌ها را انتخاب و به‌صورت GitHub Issue ارسال کنید؛ این کار نرم‌افزار را با نیازهای واقعی HSE/QC/امنیت همسو می‌کند.

### مبنای استانداردها (راهنما، نه گواهی)
- **ISO 31000 (مدیریت ریسک):** اصول، چارچوب و فرایند — زمینه، شناسایی، تحلیل، ارزیابی، درمان، پایش، ارتباطات. این ابزار از همین منطق پیروی می‌کند.
- **ISO 45001 (مدیریت ایمنی و بهداشت شغلی):** شناسایی خطرات، ارزیابی ریسک‌ها و فرصت‌ها، سلسله‌مراتب کنترل‌ها، مشارکت کارکنان، PDCA و اطلاعات مستند.
- **IEC 60812 (FMEA/FMECA):** روش تحلیل حالت خرابی و اثرهای آن؛ مبنای S/O/D، RPN و پیگیری اقدامات در این ابزار.
- **نمودار ایشیکاوا:** ابزار کیفیت برای تحلیل ساخت‌یافته علت‌ها (6M).
- **۵ چرا:** روش ساده تحلیل علت ریشه‌ای از مدیریت کیفیت.
- **سلسله‌مراتب کنترل‌ها:** مؤثرترین کنترل‌ها اول — حذف و راه‌حل‌های مهندسی پیش از کنترل‌های اداری و تجهیزات حفاظت فردی، زیرا تجهیزات حفاظت فردی به استفاده صحیح وابسته است.
توجه: استانداردها دارای حق نشر هستند؛ در اینجا فقط مفاهیم آن‌ها با کلمات خودمان خلاصه شده است. برای الزامات الزام‌آور به متن اصلی استانداردها و مقررات مربوط مراجعه کنید.

### محدودیت‌ها — جایگزین متخصص ایمنی (Sifa) یا مشاوره حقوقی نیست
- این ابزار جایگزین متخصص واجد شرایط ایمنی شغلی (Sifa در آلمان)، پزشک طب کار، افراد صلاحیت‌دار، مشاوره حقوقی یا مجوزها/تأییدهای رسمی **نمی‌شود**.
- جایگزین ارزیابی‌های ریسک الزامی قانونی (مانند ArbSchG/BetrSichV/GefStoffV در آلمان)، دستورالعمل‌های کاری، آموزش، بازرسی‌ها یا مجوزهای کار نمی‌شود.
- امتیازها ذهنی‌اند و به کیفیت داده، تجربه و معیارها بستگی دارند. RPN یکسان می‌تواند ریسک‌های متفاوتی باشد؛ شدت بالا را همیشه جداگانه رسیدگی کنید.
- برنامه داده‌ها را فقط محلی در مرورگر ذخیره می‌کند، مدیریت کاربر، مسیر ممیزی تغییرناپذیر و پشتیبان‌گیری خودکار ندارد. برای مستندات الزام‌آور از سیستم‌ها و فرایندهای تأیید شرکت استفاده کنید.
- در خطر فوری: کار را متوقف کنید، محدوده را ایمن کنید، سرپرستان/متخصصان را مطلع کنید و رویه‌های اضطراری را دنبال کنید.
