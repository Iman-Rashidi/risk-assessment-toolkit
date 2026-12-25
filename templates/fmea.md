# FMEA — Failure Mode and Effects Analysis

By Iman Rashidi, Dipl.-Ing. — HSE Security QC Project Management, Essen, NRW.

**DE:** Die FMEA bewertet jede mögliche Fehlerart mit Schwere (S), Auftretenswahrscheinlichkeit (O) und Entdeckungswahrscheinlichkeit (D), jeweils 1–10. **RPN (Risikoprioritätszahl) = S × O × D.** Höhere RPN = höhere Priorität. Achtung: Hohe Schwere (S ≥ 9) erfordert Maßnahmen unabhängig von der RPN. Nach Maßnahmen erneut bewerten.

**EN:** FMEA scores each potential failure mode for Severity (S), Occurrence (O) and Detection (D), each 1–10. **RPN (Risk Priority Number) = S × O × D.** Higher RPN = higher priority. Note: high severity (S ≥ 9) requires action regardless of RPN. Re-score after actions.

**FA:** در FMEA هر حالت خرابی احتمالی با شدت (S)، احتمال وقوع (O) و احتمال شناسایی (D) از ۱ تا ۱۰ ارزیابی می‌شود. **عدد اولویت ریسک RPN = S × O × D.** RPN بالاتر یعنی اولویت بالاتر. توجه: شدت بالا (S ≥ 9) صرف‌نظر از RPN نیازمند اقدام است. پس از اقدامات دوباره ارزیابی کنید.

## Scoring guide / Bewertung / راهنمای امتیازدهی

| Score | S — Severity / Schwere / شدت | O — Occurrence / Auftreten / وقوع | D — Detection / Entdeckung / شناسایی |
|---|---|---|---|
| 1 | None / keine / هیچ | Almost impossible | Almost certain detection |
| 2–3 | Minor | Remote / low | High chance |
| 4–6 | Moderate | Moderate | Moderate chance |
| 7–8 | High / serious | High | Low chance |
| 9 | Very high, regulatory/safety | Very high | Very low chance |
| 10 | Hazardous, without warning | Almost inevitable | Almost impossible detection |

## FMEA table with welding example / mit Schweißbeispiel / با مثال جوشکاری

| # | Item / Process step | Failure mode / Fehlerart / حالت خرابی | Effect / Auswirkung / اثر | Cause / Ursache / علت | Current controls | S | O | D | RPN | Recommended actions / Maßnahmen / اقدامات | Owner | Due | New S | New O | New D | New RPN |
|---|---|---|---|---|---|---:|---:|---:|---:|---|---|---|---:|---:|---:|---:|
| 1 | Weld seam / Schweißnaht / درز جوش | Lack of fusion / Bindefehler / عدم ذوب و اتصال | Reduced strength, leak or structural failure | Low heat input, wrong travel speed/angle, WPS not followed | WPS, welder qualification, visual inspection | 8 | 4 | 5 | **160** | Verify WPS parameters, preheat control, parameter logging, VT + UT sampling, welder coaching |  |  | 8 | 2 | 3 | **48** |
| 2 | Weld seam | Porosity / Poren / تخلخل | Reduced fatigue strength, repair/rework | Damp electrodes, contamination, shielding-gas loss | Dry storage, cleaning, gas check | 6 | 5 | 4 | **120** | Electrode drying/rebake log, surface cleaning checklist, wind screens, gas-flow check |  |  | 6 | 2 | 3 | **36** |
| 3 | Weld seam | Cracking / Rissbildung / ترک | Serious integrity loss | Hydrogen, fast cooling, wrong filler/preheat | Preheat, low-hydrogen consumables | 9 | 3 | 5 | **135** | Preheat/interpass temperature records, filler verification, delayed NDT where required |  |  | 9 | 2 | 3 | **54** |
| 4 | Documentation | Missing weld records / fehlende Schweißdokumentation / مستندات ناقص جوش | No traceability, audit finding, re-inspection | Paper forms lost, unclear responsibility | Weld log template | 5 | 6 | 4 | **120** | Digital weld map/log, daily QC sign-off, document checklist at handover |  |  | 5 | 2 | 2 | **20** |
| 5 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

## How to use / Anwendung / روش استفاده

1. **DE:** Prozessschritte listen, Fehlerarten brainstormen (Fishbone 6M hilft), Auswirkung und Ursachen beschreiben, S/O/D bewerten, RPN berechnen, Maßnahmen mit Verantwortlichem/Frist festlegen, danach neu bewerten.
2. **EN:** List process steps, brainstorm failure modes (Fishbone 6M helps), describe effect and causes, score S/O/D, calculate RPN, assign actions with owner/due date, then re-score.
3. **FA:** مراحل فرایند را فهرست کنید، حالت‌های خرابی را با کمک نمودار 6M شناسایی کنید، اثر و علت‌ها را بنویسید، S/O/D را امتیاز دهید، RPN را محاسبه کنید، اقدام‌ها را با مسئول و مهلت تعیین کنید و سپس دوباره ارزیابی کنید.

Author: [Website](https://iman-rashidi.github.io/) · [ORCID](https://orcid.org/0009-0009-2167-8236) · [LinkedIn](https://www.linkedin.com/in/dipl-ing-iman-rashidi/) · Related DOI: [Welding Quality Documentation](https://doi.org/10.5281/zenodo.25642087)
