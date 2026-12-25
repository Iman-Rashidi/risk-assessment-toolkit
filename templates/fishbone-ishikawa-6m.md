# Fishbone / Ishikawa Diagram (6M) — Original Template

By Iman Rashidi, Dipl.-Ing. — HSE Security QC Project Management, Essen, NRW. Original text and diagram created for this toolkit; no copied image.

**DE:** Das Fishbone-/Ishikawa-Diagramm ordnet mögliche Ursachen eines Problems in sechs Kategorien (6M): Mensch, Maschine, Material, Methode, Messung und Milieu/Umgebung. Schreiben Sie die Wirkung rechts in den „Kopf“, sammeln Sie Ursachen je Kategorie und markieren Sie die wahrscheinlichsten Ursachen für die weitere Prüfung (z. B. 5× Warum, FMEA).

**EN:** The Fishbone/Ishikawa diagram organises possible causes of a problem into six categories (6M): Manpower, Machine, Material, Method, Measurement and Mother Nature/Environment. Put the effect in the “head” on the right, brainstorm causes per category, then mark the most likely causes for follow-up (e.g. 5 Whys, FMEA).

**FA:** نمودار استخوان ماهی/ایشیکاوا علت‌های احتمالی یک مسئله را در شش دسته (6M) دسته‌بندی می‌کند: نیروی انسانی، ماشین، مواد، روش، اندازه‌گیری و محیط. اثر/مسئله را در «سر» نمودار در سمت راست بنویسید، علت‌ها را برای هر دسته جمع‌آوری کنید و محتمل‌ترین علت‌ها را برای بررسی بعدی (مانند ۵ چرا یا FMEA) مشخص کنید.

## Original diagram (Mermaid, renders on GitHub)

```mermaid
flowchart LR
    Man["1 Manpower / Mensch / نیروی انسانی<br/>training, fatigue, communication"] --> Effect
    Machine["2 Machine / Maschine / ماشین<br/>settings, maintenance, calibration"] --> Effect
    Material["3 Material / Material / مواد<br/>grade, moisture, contamination"] --> Effect
    Method["4 Method / Methode / روش<br/>procedure, sequence, permits"] --> Effect
    Measurement["5 Measurement / Messung / اندازه‌گیری<br/>instruments, criteria, records"] --> Effect
    Environment["6 Environment / Milieu / محیط<br/>weather, lighting, housekeeping"] --> Effect
    Effect["EFFECT / WIRKUNG / اثر<br/>Problem statement here"]
```

## Text version (copy & complete)

```text
Manpower ------\
Machine --------\
Material -------->  EFFECT / PROBLEM: ______________________
Method --------/
Measurement --/
Environment -/
```

## 6M cause prompts / Leitfragen / پرسش‌های راهنما

| Category | DE | EN | FA |
|---|---|---|---|
| Manpower | Qualifikation, Ermüdung, Sprache, Aufsicht? | Competence, fatigue, language, supervision? | صلاحیت، خستگی، زبان، نظارت؟ |
| Machine | Einstellung, Wartung, Kalibrierung, Defekt? | Settings, maintenance, calibration, defect? | تنظیمات، نگهداری، کالیبراسیون، نقص؟ |
| Material | Werkstoff, Feuchtigkeit, Verunreinigung, Lagerung? | Grade, moisture, contamination, storage? | جنس، رطوبت، آلودگی، نگهداری؟ |
| Method | Verfahren/WPS, Reihenfolge, Freigabe, Zeitdruck? | Procedure/WPS, sequence, permit, time pressure? | روش/WPS، توالی، مجوز، فشار زمانی؟ |
| Measurement | Messmittel, Akzeptanzkriterium, Dokumentation? | Instruments, acceptance criteria, records? | ابزار اندازه‌گیری، معیار پذیرش، مستندات؟ |
| Environment | Wetter, Licht, Lärm, Ordnung, Zugang? | Weather, lighting, noise, housekeeping, access? | آب‌وهوا، نور، صدا، نظم، دسترسی؟ |

## Welding example / Schweißbeispiel / مثال جوشکاری

**Effect:** Lack of fusion / Bindefehler / عدم ذوب و اتصال. Possible causes: welder technique and fatigue (Manpower); unstable arc/current setting (Machine); damp electrodes or wrong filler (Material); WPS parameters or travel speed not followed (Method); no visual/UT acceptance check recorded (Measurement); wind, cold or poor lighting (Environment). Verify with records and tests before assigning root cause.

## Blank table

| Category (6M) | Possible causes | Evidence | Likely? (Y/N) | Next check / action | Owner | Due |
|---|---|---|---|---|---|---|
| Manpower |  |  |  |  |  |  |
| Machine |  |  |  |  |  |  |
| Material |  |  |  |  |  |  |
| Method |  |  |  |  |  |  |
| Measurement |  |  |  |  |  |  |
| Environment |  |  |  |  |  |  |

Author: [Website](https://iman-rashidi.github.io/) · [ORCID](https://orcid.org/0009-0009-2167-8236) · [LinkedIn](https://www.linkedin.com/in/dipl-ing-iman-rashidi/) · Related DOI: [Welding Quality Documentation](https://doi.org/10.5281/zenodo.25642087)
