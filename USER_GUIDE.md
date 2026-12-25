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


---

# Beginner Field-by-Field Examples, Numbers/Scales & Glossary (DE/EN/FA)

## Deutsch

### Feld für Feld: Genau das eintragen (Schweißen + Security)
| Feld | Genau das eintragen | Schweiß-Beispiel | Security-Beispiel |
|---|---|---|---|
| Gefährdung (Hazard) | Quelle + Situation + wer betroffen ist. Nicht nur „Feuer“. | Funkenflug bei Heißarbeit nahe brennbaren Stoffen, Schweißer und Umgebung betroffen | Unbefugter Zutritt durch offenes Tor in der Nachtschicht |
| Maßnahmen (Controls) | Konkrete Kontrollen nach Hierarchie, keine Floskeln wie „vorsichtig sein“. | Heißarbeitsfreigabe, brennbare Stoffe entfernen/abdecken, Brandwache 60 Min., Feuerlöscher bereit | Tor schließen/verriegeln, Zugangskontrolle, Beleuchtung prüfen, Rundgang dokumentieren |
| Verantwortlich (Owner) | Eine Person/Rolle mit Frist. | Schweißaufsicht, bis Freitag | Security-Schichtleiter, sofort |
| Frist (Due) | Datum, bis wann erledigt. | 2026-01-15 | Heute |
| L 1–5 | Wie wahrscheinlich? Siehe Skala unten. | L=3 möglich | L=4 wahrscheinlich, wenn Tor oft offen |
| S 1–5 | Wie schlimm im schlimmsten glaubwürdigen Fall? | S=4 Brand mit schwerer Verletzung möglich | S=3 Diebstahl/Sachschaden, Verletzung möglich |
| Fishbone Wirkung | Ein klares Problem, kein Sammelthema. | Bindefehler in der Schweißnaht | Wiederholter unbefugter Zutritt |
| 6M Ursachen | Je Feld 1–3 mögliche Ursachen, danach mit Nachweisen prüfen. | Mensch Technik; Maschine Strom; Material feuchte Elektrode; Methode WPS; Messung keine UT; Milieu Wind | Mensch Übergabe lückenhaft; Maschine Schloss defekt; Material Zaun beschädigt; Methode kein Rundgang; Messung Kamera blind; Milieu dunkel |
| FMEA Fehlerart | Wie kann es versagen? Nicht die Ursache hierher. | Bindefehler | Zutrittskontrolle versagt |
| FMEA Auswirkung | Folge für Mensch/Produkt/Anlage. | Festigkeit reduziert, Leckage möglich | Diebstahl, Sabotage, Personengefahr |
| FMEA Ursache | Warum passiert es? | Zu geringe Wärmeeinbringung, WPS nicht eingehalten | Tor nicht verriegelt, keine Kontrolle |
| FMEA S/O/D | Je 1–10, RPN=S×O×D. | S=8 O=4 D=5 RPN=160 | S=7 O=5 D=6 RPN=210 |
| FMEA Maßnahmen | Was senkt O oder D? Verantwortlichen/Frist im Register ergänzen. | WPS prüfen, Vorwärmung, VT+UT | Schloss reparieren, Alarm/Kamera, Rundgang-Checkliste |

**Typische Fehler:** zu allgemein („Gefahr“, „aufpassen“); Ursache und Auswirkung vertauschen; alles mit 3 bewerten; S zu niedrig, um grün zu werden; keine Frist/kein Verantwortlicher; PSA als einzige Maßnahme; nach Maßnahmen nicht neu bewerten; RPN allein entscheiden lassen (S≥9 immer behandeln).

### Alle Zahlen/Skalen
- **Likelihood L:** 1 selten (einmal in 10 Jahren), 2 unwahrscheinlich (einmal in 1–2 Jahren), 3 möglich (ein paar Mal pro Jahr), 4 wahrscheinlich (monatlich), 5 fast sicher (wöchentlich/täglich ohne Maßnahme).
- **Severity S:** 1 vernachlässigbar/keine Verletzung, 2 gering/Erste Hilfe, 3 moderat/ärztliche Behandlung, 4 schwer/Ausfallzeit, 5 katastrophal/Todesfall oder mehrere Schwerverletzte.
- **Risikowert = L×S (1–25):** 🟢 1–4 niedrig beobachten; 🟡 5–9 mittel geplante Maßnahmen mit Frist; 🟠 10–16 hoch Management-Maßnahme, Verantwortlicher, kurze Frist (Funkenflug 3×4=12); 🔴 17–25 extrem stoppen/eskalieren, erst reduzieren (ALARP), dann arbeiten.
- **Restrisiko:** Nach Maßnahmen L/S neu schätzen. Funkenflug 3×4=12 → Freigabe+Brandwache+Entfernen brennbarer Stoffe → L=2 → 2×4=8. S bleibt meist gleich, außer Tätigkeit grundlegend geändert. Restrisiko muss akzeptabel und dokumentiert sein.
- **FMEA S/O/D 1–10:** S Schwere 1 keine, 2–3 gering, 4–6 moderat, 7–8 hoch, 9 sehr hoch/Sicherheit-Recht, 10 gefährlich ohne Warnung. O Auftreten 1 fast unmöglich bis 10 fast unvermeidlich. D Entdeckung 1 fast sicher entdeckt bis 10 fast nie entdeckt (10 ist schlecht!). **RPN=S×O×D (1–1000)**, Prioritäts-Orientierung, keine gesetzliche Schwelle: 1–40 niedrig, 41–100 mittel, 101–200 hoch, über 200 sehr hoch/sofort handeln. **S≥9 immer handeln.** Bindefehler 8×4×5=160 → Maßnahmen → 8×2×3=48. Zutrittskontrolle 7×5×6=210 → Schloss/Alarm/Rundgang → 7×2×3=42. Gleiche RPN ≠ gleiches Risiko, Schwere zählt extra.

### Von null auf hundert (15 Minuten)
1. Sprache wählen. 2. Eine Tätigkeit wählen, z.B. Schweißen am Tor. 3. Gefährdung konkret schreiben. 4. L und S mit Skalen wählen, Matrix-Zelle klicken. 5. Maßnahmen nach Hierarchie schreiben, Verantwortlichen+Frist eintragen, Risiko hinzufügen. 6. Bei Ursachen Fishbone 6M ausfüllen. 7. Bei Fehlerart FMEA S/O/D bewerten, RPN ablesen, Maßnahmen eintragen. 8. Nach Maßnahmen Restrisiko/neue RPN schätzen. 9. CSV/PDF exportieren und an Folgeschicht übergeben. 10. Feedback senden: Welche Funktion fehlt?

### Glossar & Beschriftungs-Audit (jeder Button/jedes Feld)
| Begriff | Bedeutung + Beispiel |
|---|---|
| HSE | Health, Safety & Environment = Gesundheit, Arbeitssicherheit & Umwelt. HSE prüft Heißarbeit/Brandwache. |
| QC | Quality Control = Qualitätskontrolle. QC prüft Schweißnaht mit VT/UT. |
| Security | Schutz vor unbefugtem Zutritt, Diebstahl, Sabotage. Tor, Kamera, Rundgang. |
| Dipl.-Ing. | Diplom-Ingenieur, Titel des Autors Iman Rashidi. |
| NRW | Nordrhein-Westfalen, Bundesland von Essen. |
| Score | Risikowert L×S 1–25, Farbe zeigt Band. |
| ✕ Button | Zeile löschen, kein Papierkorb — vorher exportieren. |
| Export CSV | CSV = Comma-Separated Values, Tabelle für Excel, Datei risk-register.csv. |
| Export JSON | JSON = JavaScript Object Notation, strukturierte Daten für Software/Sicherung. |
| Print/PDF | Druckansicht, als PDF speichern für Übergabe/Audit. |
| 6M | Manpower, Machine, Material, Method, Measurement, Environment = Mensch, Maschine, Material, Methode, Messung, Milieu. |
| FMEA | Failure Mode and Effects Analysis = Fehlerarten- und Auswirkungsanalyse. |
| RPN | Risk Priority Number = Risikoprioritätszahl = S×O×D, 1–1000, Beispiel 160. |
| S/O/D | Severity Schwere, Occurrence Auftreten, Detection Entdeckung, je 1–10, D=10 fast nie entdeckt. |
| PPE/PSA | Personal Protective Equipment = Persönliche Schutzausrüstung, Helm/Handschuhe/Brille, letzte Hierarchiestufe. |
| PDCA | Plan-Do-Check-Act = Planen-Tun-Prüfen-Handeln. |
| ALARP | As Low As Reasonably Practicable = so niedrig wie vernünftigerweise möglich. |
| WPS | Welding Procedure Specification = Schweißanweisung mit Parametern. |
| VT/UT | Visual Testing Sichtprüfung / Ultrasonic Testing Ultraschallprüfung. |
| DOI | Digital Object Identifier, dauerhafter Publikationslink, z.B. 10.5281/zenodo.25642018. |
| ORCID | Open Researcher and Contributor ID, Forscher-ID, z.B. 0009-0009-2167-8236. |
| GitHub Issue | Öffentlicher Feedback-/Aufgaben-Eintrag im Repository. |
| Feedback-Checkboxen | Wichtige Funktionen ankreuzen, Button sendet vorbefülltes Issue. |
| localStorage | Speicher nur in Ihrem Browser, anderer Browser = Daten nicht da. Exportieren! |

## English

### Field by field: exactly what to write (welding + security)
| Field | Write exactly this | Welding example | Security example |
|---|---|---|---|
| Hazard | Source + situation + who is exposed. Not just “fire”. | Hot-work sparks near flammables, welder and area exposed | Unauthorised access through open gate on night shift |
| Controls | Concrete controls by hierarchy, no “be careful”. | Hot-work permit, remove/cover flammables, 60-min fire watch, extinguisher ready | Close/lock gate, access control, check lighting, document patrols |
| Owner | One person/role plus due date. | Welding supervisor, by Friday | Security shift leader, immediately |
| Due | Date by which it must be done. | 2026-01-15 | Today |
| L 1–5 | How likely? See scale below. | L=3 possible | L=4 likely if gate often open |
| S 1–5 | Worst credible outcome? | S=4 fire with serious injury possible | S=3 theft/damage, injury possible |
| Fishbone effect | One clear problem, not a broad topic. | Lack of fusion in weld seam | Repeated unauthorised access |
| 6M causes | 1–3 possible causes per field, verify with evidence. | Manpower technique; Machine current; Material damp electrode; Method WPS; Measurement no UT; Environment wind | Manpower handover gap; Machine lock defect; Material fence damage; Method no patrol; Measurement camera blind spot; Environment darkness |
| FMEA failure mode | How can it fail? Not the cause here. | Lack of fusion | Access control fails |
| FMEA effect | Consequence for people/product/plant. | Reduced strength, possible leak | Theft, sabotage, danger to people |
| FMEA cause | Why does it happen? | Heat input too low, WPS not followed | Gate not locked, no checks |
| FMEA S/O/D | Each 1–10, RPN=S×O×D. | S=8 O=4 D=5 RPN=160 | S=7 O=5 D=6 RPN=210 |
| FMEA actions | What reduces O or D? Add owner/due date in register. | Verify WPS, preheat, VT+UT | Repair lock, alarm/camera, patrol checklist |

**Common mistakes:** too vague (“danger”, “be careful”); mixing up cause and effect; scoring everything 3; lowering S to turn green; no owner/due date; PPE as only control; not re-scoring after actions; deciding by RPN alone (always act on S≥9).

### All numbers/scales
- **Likelihood L:** 1 rare (once in 10 years), 2 unlikely (once in 1–2 years), 3 possible (a few times a year), 4 likely (monthly), 5 almost certain (weekly/daily without controls).
- **Severity S:** 1 negligible/no injury, 2 minor/first aid, 3 moderate/medical treatment, 4 major/lost-time, 5 catastrophic/fatal or multiple serious injuries.
- **Risk score = L×S (1–25):** 🟢 1–4 low monitor; 🟡 5–9 medium planned actions; 🟠 10–16 high management action (hot-work sparks 3×4=12); 🔴 17–25 extreme stop/escalate, reduce first (ALARP).
- **Residual risk:** re-score after controls, 3×4=12 → 2×4=8. S usually stays unless task fundamentally changes. Must be acceptable and documented.
- **FMEA S/O/D 1–10:** S 1 none to 10 hazardous without warning; O 1 almost impossible to 10 almost inevitable; D 1 almost certain detection to 10 almost never detected (10 is bad!). **RPN=S×O×D (1–1000)**, priority guide not legal threshold: 1–40 low, 41–100 medium, 101–200 high, over 200 very high/act now. **Always act on S≥9.** Lack of fusion 160→48, access control 210→42. Equal RPN ≠ equal danger.

### Zero to hundred (15 minutes)
1. Choose language. 2. Pick one task. 3. Write hazard concretely. 4. Choose L/S, click matrix cell. 5. Controls by hierarchy, owner+due date, add risk. 6. Fishbone 6M for causes. 7. FMEA S/O/D, RPN, actions. 8. Residual risk/new RPN. 9. Export CSV/PDF, hand over. 10. Send feedback.

### Glossary & label audit (every button/field)
HSE = Health, Safety & Environment. QC = Quality Control. Security = protection against unauthorised access/theft/sabotage. Dipl.-Ing. = German graduate engineer title. NRW = North Rhine-Westphalia. Score = L×S 1–25. ✕ = delete row, no recycle bin. Export CSV = Comma-Separated Values for Excel. Export JSON = JavaScript Object Notation for software/backup. Print/PDF = save print view as PDF. 6M = Manpower, Machine, Material, Method, Measurement, Environment. FMEA = Failure Mode and Effects Analysis. RPN = Risk Priority Number = S×O×D 1–1000. S/O/D = Severity/Occurrence/Detection 1–10, D=10 almost never detected. PPE = Personal Protective Equipment, last hierarchy level. PDCA = Plan-Do-Check-Act. ALARP = As Low As Reasonably Practicable. WPS = Welding Procedure Specification. VT/UT = Visual/Ultrasonic Testing. DOI = Digital Object Identifier, permanent publication link, e.g. 10.5281/zenodo.25642018. ORCID = Open Researcher and Contributor ID, e.g. 0009-0009-2167-8236. GitHub Issue = public feedback/task entry. Feedback checkboxes = tick features, button sends pre-filled issue. localStorage = browser-only storage, export your data.

## فارسی

### فیلدبه‌فیلد: دقیقاً چه بنویسید (جوشکاری + امنیت)
| فیلد | دقیقاً این را بنویسید | مثال جوشکاری | مثال امنیت |
|---|---|---|---|
| خطر | منبع + وضعیت + چه کسی در معرض است. فقط «آتش» کافی نیست. | جرقه کار گرم نزدیک مواد قابل اشتعال، جوشکار و محدوده در معرض‌اند | دسترسی غیرمجاز از دروازه باز در شیفت شب |
| اقدامات کنترلی | کنترل‌های مشخص بر اساس سلسله‌مراتب، نه «مراقب باشید». | مجوز کار گرم، حذف/پوشاندن مواد قابل اشتعال، نگهبانی آتش ۶۰ دقیقه، کپسول آماده | بستن/قفل‌کردن دروازه، کنترل دسترسی، بررسی روشنایی، ثبت گشت‌ها |
| مسئول | یک شخص/نقش همراه مهلت. | سرپرست جوشکاری، تا جمعه | سرشیفت امنیت، فوری |
| مهلت | تاریخی که تا آن باید انجام شود. | 2026-01-15 | امروز |
| L از ۱ تا ۵ | چقدر محتمل؟ مقیاس زیر را ببینید. | L=3 ممکن | L=4 محتمل اگر دروازه اغلب باز است |
| S از ۱ تا ۵ | بدترین پیامد باورپذیر؟ | S=4 آتش با آسیب جدی ممکن | S=3 سرقت/خسارت، آسیب ممکن |
| اثر استخوان ماهی | یک مسئله روشن، نه موضوع کلی. | عدم ذوب و اتصال در درز جوش | دسترسی غیرمجاز تکراری |
| علت‌های 6M | در هر فیلد ۱ تا ۳ علت احتمالی، با شواهد بررسی کنید. | نیروی انسانی تکنیک؛ ماشین جریان؛ مواد الکترود مرطوب؛ روش WPS؛ اندازه‌گیری نبود UT؛ محیط باد | نیروی انسانی خلأ تحویل؛ ماشین نقص قفل؛ مواد آسیب حصار؛ روش نبود گشت؛ اندازه‌گیری نقطه کور دوربین؛ محیط تاریکی |
| حالت خرابی FMEA | چگونه ممکن است خراب شود؟ علت را اینجا ننویسید. | عدم ذوب و اتصال | خرابی کنترل دسترسی |
| اثر FMEA | پیامد برای انسان/محصول/تأسیسات. | کاهش استحکام، نشت ممکن | سرقت، خرابکاری، خطر برای افراد |
| علت FMEA | چرا اتفاق می‌افتد؟ | حرارت ورودی کم، عدم رعایت WPS | قفل‌نبودن دروازه، نبود کنترل |
| S/O/D در FMEA | هر یک ۱ تا ۱۰، RPN=S×O×D. | S=8 O=4 D=5 RPN=160 | S=7 O=5 D=6 RPN=210 |
| اقدامات FMEA | چه چیزی O یا D را کم می‌کند؟ مسئول/مهلت را در ثبت ریسک اضافه کنید. | بررسی WPS، پیش‌گرمایش، VT+UT | تعمیر قفل، هشدار/دوربین، چک‌لیست گشت |

**اشتباه‌های رایج:** خیلی کلی («خطر»، «مراقب باشید»)؛ جابه‌جا کردن علت و اثر؛ امتیاز ۳ به همه؛ کم‌کردن S برای سبز شدن؛ نبود مسئول/مهلت؛ فقط تجهیزات حفاظت فردی؛ ارزیابی‌نکردن دوباره پس از اقدامات؛ تصمیم فقط بر اساس RPN (S≥9 همیشه نیازمند اقدام است).

### همه اعداد/مقیاس‌ها
- **احتمال L:** ۱ نادر (یک بار در ۱۰ سال)، ۲ بعید (یک بار در ۱ تا ۲ سال)، ۳ ممکن (چند بار در سال)، ۴ محتمل (ماهانه)، ۵ تقریباً قطعی (هفتگی/روزانه بدون کنترل).
- **شدت S:** ۱ ناچیز/بدون آسیب، ۲ کم/کمک‌های اولیه، ۳ متوسط/درمان پزشکی، ۴ زیاد/ازکارافتادگی، ۵ فاجعه‌بار/مرگ یا چند آسیب جدی.
- **امتیاز ریسک = L×S (۱ تا ۲۵):** 🟢 ۱ تا ۴ کم پایش؛ 🟡 ۵ تا ۹ متوسط اقدامات برنامه‌ریزی‌شده؛ 🟠 ۱۰ تا ۱۶ زیاد اقدام مدیریتی (جرقه کار گرم 3×4=12)؛ 🔴 ۱۷ تا ۲۵ بسیار زیاد توقف/ارجاع، اول کاهش دهید (ALARP).
- **ریسک باقی‌مانده:** پس از اقدامات دوباره امتیاز دهید، 3×4=12 ← 2×4=8. S معمولاً ثابت می‌ماند مگر فعالیت اساساً تغییر کند. باید قابل قبول و مستند باشد.
- **FMEA S/O/D از ۱ تا ۱۰:** S از ۱ هیچ تا ۱۰ خطرناک بدون هشدار؛ O از ۱ تقریباً غیرممکن تا ۱۰ تقریباً قطعی؛ D از ۱ شناسایی تقریباً قطعی تا ۱۰ تقریباً هرگز شناسایی نمی‌شود (۱۰ بد است!). **RPN=S×O×D (۱ تا ۱۰۰۰)**، راهنمای اولویت نه آستانه قانونی: ۱ تا ۴۰ کم، ۴۱ تا ۱۰۰ متوسط، ۱۰۱ تا ۲۰۰ زیاد، بالای ۲۰۰ بسیار زیاد/اقدام فوری. **S≥9 همیشه نیازمند اقدام است.** عدم ذوب و اتصال 160←48، کنترل دسترسی 210←42. RPN برابر یعنی خطر برابر نیست.

### از صفر تا صد (۱۵ دقیقه)
۱. زبان را انتخاب کنید. ۲. یک فعالیت انتخاب کنید. ۳. خطر را مشخص بنویسید. ۴. L/S را انتخاب و روی خانه ماتریس کلیک کنید. ۵. اقدامات بر اساس سلسله‌مراتب، مسئول+مهلت، ثبت ریسک. ۶. استخوان ماهی 6M برای علت‌ها. ۷. FMEA S/O/D، RPN، اقدامات. ۸. ریسک باقی‌مانده/RPN جدید. ۹. خروجی CSV/PDF و تحویل. ۱۰. بازخورد بفرستید.

### واژه‌نامه و برچسب‌ها (هر دکمه/فیلد)
HSE = بهداشت، ایمنی و محیط زیست. QC = کنترل کیفیت. Security = امنیت/حفاظت در برابر دسترسی غیرمجاز، سرقت، خرابکاری. Dipl.-Ing. = عنوان مهندس فارغ‌التحصیل آلمانی. NRW = نوردراین-وستفالن. Score = امتیاز L×S از ۱ تا ۲۵. ✕ = حذف ردیف، سطل بازیافت ندارد. Export CSV = مقادیر جداشده با ویرگول برای Excel. Export JSON = داده ساخت‌یافته برای نرم‌افزار/پشتیبان‌گیری. چاپ/PDF = ذخیره نمای چاپ به‌صورت PDF. 6M = نیروی انسانی، ماشین، مواد، روش، اندازه‌گیری، محیط. FMEA = تحلیل حالت خرابی و اثرهای آن. RPN = عدد اولویت ریسک = S×O×D از ۱ تا ۱۰۰۰. S/O/D = شدت/وقوع/شناسایی ۱ تا ۱۰، D=10 تقریباً هرگز شناسایی نمی‌شود. PPE = تجهیزات حفاظت فردی، آخرین سطح سلسله‌مراتب. PDCA = برنامه‌ریزی-اجرا-بررسی-اقدام. ALARP = تا حد معقول عملی پایین. WPS = مشخصات روش جوشکاری. VT/UT = بازرسی چشمی/آزمون فراصوتی. DOI = شناسه دیجیتال شیء، پیوند دائمی انتشار، مثلاً 10.5281/zenodo.25642018. ORCID = شناسه باز پژوهشگر و مشارکت‌کننده، مثلاً 0009-0009-2167-8236. GitHub Issue = ورودی عمومی بازخورد/وظیفه. چک‌باکس‌های بازخورد = قابلیت‌ها را علامت بزنید، دکمه Issue ازپیش‌پرشده می‌فرستد. localStorage = ذخیره فقط در مرورگر، خروجی بگیرید.


---

# Hazard Library, Form Wizard & Interactive Checklists (DE/EN/FA)

## Deutsch

### Gefährdungs-Bibliothek & Formular-Assistent (oben in der App)
1. **Arbeitsplatz/Tätigkeit wählen:** Alle, Arbeitsplatz, Security, Schweißen, Chemisch, Elektrisch, Brand, Absturz, Ergonomie oder Psychosozial.
2. **Ja/Nein-Fragen beantworten:** Haken = Ja, diese Gefährdung trifft zu. Jede Frage zeigt Gefährdung, Folge, Maßnahmen, L, S, Risikowert und FMEA-RPN.
3. **Auto-Ausfüllen klicken:** Alle Ja-Gefährdungen werden automatisch in Risikoregister + FMEA übernommen, erstes Beispiel füllt die Formularfelder. Alles bleibt editierbar — Verantwortlichen und Frist ergänzen, Werte an Ihre Situation anpassen.
4. **Bibliothek per Klick:** Einzelne Gefährdung anklicken, Formular wird gefüllt, dann prüfen/anpassen und „Risiko hinzufügen“.
5. **Export:** CSV/JSON/PDF-Buttons im Assistenten oder Register.

| Kategorie | Leitfrage | Beispiel-Gefährdung | Folge | Maßnahmen | L×S | RPN |
|---|---|---|---|---|---:|---:|
| Arbeitsplatz | Wege/Ordnung/Beleuchtung unsicher? | Stolpern, blockierte Wege | Sturz, Fluchtweg blockiert | Wege frei/markieren, Licht reparieren | 3×3=9 | 6×5×4=120 |
| Security | Unbefugter Zutritt, offene Tore, Kamera-Blindbereiche? | Zutritt durch offenes Tor | Diebstahl, Sabotage, Personengefahr | Verriegeln, Zugangskontrolle, Kamera/Alarm, Rundgang | 4×3=12 | 7×5×6=210 |
| Schweißen | Heißarbeit, Funken, Rauch? | Funkenflug, Rauch, Bindefehler | Brand, Verbrennung, Festigkeitsverlust | Freigabe, Brandwache, Absaugung, WPS, VT/UT | 3×4=12 | 8×4×5=160 |
| Chemisch | Gefahrstoffe, SDS vorhanden? | Exposition/Leckage | Verätzung, Vergiftung, Umwelt | SDS, Kennzeichnung, Auffangwanne, Belüftung, PSA | 2×4=8 | 8×3×4=96 |
| Elektrisch | Beschädigte Kabel, fehlende Abschaltung? | Elektrischer Schlag | Schwere Verletzung, Tod, Brand | LOTO, Kabel ersetzen, Elektrofachkraft | 2×5=10 | 9×3×4=108 |
| Brand | Brandlasten, Zündquellen, Fluchtwege? | Brand, Fluchtweg blockiert | Rauchvergiftung, Tod | Brandlasten senken, Fluchtwege frei, Löscher/Alarm prüfen | 3×5=15 | 9×3×3=81 |
| Absturz | Arbeit in Höhe ohne Sicherung? | Absturz Leiter/Gerüst/Dach | Schwere Verletzung, Tod | Gerüst/Bühne, Geländer, Gurt+Anschlagpunkt | 3×5=15 | 9×4×4=144 |
| Ergonomie | Schweres Heben, Zwangshaltung, Wiederholung? | Muskel-Skelett-Belastung | Rückenschmerzen, Ausfallzeit | Hebehilfe, Last senken, Arbeitsplatz einstellen, Pausen | 4×3=12 | 6×6×5=180 |
| Psychosozial | Zeitdruck, Schicht/Nacht, Konflikte, Überlastung? | Psychische Belastung | Erschöpfung, Fehler/Unfall, Krankheit | Last/Personal planen, Pausen, fairer Schichtplan, Ansprechperson | 4×3=12 | 6×6×6=216 |

### Interaktive Checklisten (unten in der App)
Checklisten: Arbeitsplatz-Begehung, Schweißen, Security-Schicht, Brand, Elektro, Chemie, PSA, Vorfall — je 4–5 Fragen auf DE/EN/FA.
1. Checkliste auswählen. 2. Jede Frage **Ja / Nein / N/A** (nicht zutreffend) beantworten. 3. **Fortschrittsbalken** zeigt beantwortet/gesamt in %, plus Ja/Nein/N/A-Zählung. 4. **„Risiken aus Nein erstellen“:** Jede Nein-Antwort wird automatisch Risiko im Register + FMEA-Zeile (editierbar, Verantwortlichen/Frist ergänzen). 5. **Export Checklist CSV** lädt Fragen/Antworten/Werte herunter; Register-CSV und Druck/PDF ebenfalls verfügbar.
Beispiel: Security-Schicht, „Tore verriegelt?“ = Nein → Risiko L=4, S=3, Wert 12 wird erstellt.

## English

### Hazard library & form wizard (top of the app)
1. **Choose workplace/activity:** All, Workplace, Security, Welding, Chemical, Electrical, Fire, Fall, Ergonomic or Psychosocial. 2. **Answer yes/no questions:** tick = Yes, this hazard applies. Each question shows hazard, consequence, controls, L, S, risk score and FMEA RPN. 3. **Click Auto-fill:** all Yes hazards are added to risk register + FMEA, first example fills the form fields. Everything stays editable — add owner/due date, adjust scores to your situation. 4. **Library click-to-fill:** click a single hazard, form is filled, check/adjust and click Add risk. 5. **Export:** CSV/JSON/PDF buttons in wizard or register.
Categories with examples: Workplace trips/blocked walkways 3×3=9; Security unauthorised access 4×3=12, RPN 210; Welding sparks/fume/lack of fusion 3×4=12, RPN 160; Chemical exposure/leak 2×4=8; Electrical shock 2×5=10; Fire/blocked escape 3×5=15; Fall from height 3×5=15; Ergonomic lifting/posture 4×3=12; Psychosocial time pressure/shift work 4×3=12. Controls for each are shown in the app library and auto-filled.

### Interactive checklists (bottom of the app)
Checklists: Workplace Inspection, Welding, Security Shift, Fire, Electrical, Chemical, PPE, Incident — 4–5 questions each in DE/EN/FA.
1. Select checklist. 2. Answer each question **Yes / No / N/A**. 3. **Progress bar** shows answered/total %, plus Yes/No/N/A counts. 4. **Create risks from No:** every No automatically becomes a register risk + FMEA row (editable, add owner/due date). 5. **Export Checklist CSV** downloads questions/answers/scores; register CSV and print/PDF also available.
Example: Security Shift, “Gates locked?” = No → risk L=4, S=3, score 12 is created.

## فارسی

### کتابخانه خطرات و دستیار فرم (بالای برنامه)
۱. **محل کار/فعالیت را انتخاب کنید:** همه، محل کار، امنیت، جوشکاری، شیمیایی، برقی، آتش، سقوط، ارگونومی یا روانی-اجتماعی. ۲. **به پرسش‌های بله/خیر پاسخ دهید:** علامت = بله، این خطر وجود دارد. هر پرسش خطر، پیامد، اقدامات، L، S، امتیاز ریسک و RPN در FMEA را نشان می‌دهد. ۳. **روی تکمیل خودکار کلیک کنید:** همه خطرات بله به ثبت ریسک + FMEA اضافه می‌شوند و مثال اول فیلدهای فرم را پر می‌کند. همه قابل ویرایش است — مسئول/مهلت اضافه و امتیازها را با وضعیت خود تنظیم کنید. ۴. **کتابخانه با کلیک:** روی یک خطر کلیک کنید، فرم پر می‌شود، بررسی/تنظیم و افزودن ریسک را بزنید. ۵. **خروجی:** دکمه‌های CSV/JSON/PDF در دستیار یا ثبت ریسک.
دسته‌ها با مثال: محل کار لغزش/مسیر مسدود 3×3=9؛ امنیت دسترسی غیرمجاز 4×3=12 و RPN 210؛ جوشکاری جرقه/دود/عدم ذوب و اتصال 3×4=12 و RPN 160؛ شیمیایی مواجهه/نشتی 2×4=8؛ برقی برق‌گرفتگی 2×5=10؛ آتش/مسیر فرار مسدود 3×5=15؛ سقوط از ارتفاع 3×5=15؛ ارگونومی بلند کردن/وضعیت بدن 4×3=12؛ روانی-اجتماعی فشار زمانی/کار شیفتی 4×3=12. اقدامات هر یک در کتابخانه برنامه نشان داده و خودکار پر می‌شود.

### چک‌لیست‌های تعاملی (پایین برنامه)
چک‌لیست‌ها: بازرسی محل کار، جوشکاری، شیفت امنیت، آتش، برقی، شیمیایی، تجهیزات حفاظت فردی، حادثه — هر یک ۴ تا ۵ پرسش به آلمانی/انگلیسی/فارسی.
۱. چک‌لیست را انتخاب کنید. ۲. به هر پرسش **بله / خیر / نامرتبط** پاسخ دهید. ۳. **نوار پیشرفت** پاسخ‌داده/کل را به درصد و شمارش بله/خیر/نامرتبط نشان می‌دهد. ۴. **ایجاد ریسک از خیر:** هر پاسخ خیر به‌طور خودکار ریسک ثبت + ردیف FMEA می‌شود (قابل ویرایش، مسئول/مهلت اضافه کنید). ۵. **Export Checklist CSV** پرسش‌ها/پاسخ‌ها/امتیازها را دانلود می‌کند؛ CSV ثبت ریسک و چاپ/PDF نیز موجود است.
مثال: شیفت امنیت، «دروازه‌ها قفل‌اند؟» = خیر ← ریسک L=4 و S=3 و امتیاز ۱۲ ایجاد می‌شود.
