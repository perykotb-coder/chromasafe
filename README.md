# ChromaSafe · لون الأمان

**A thermal-exposure indicator reader for medicines and chilled food.**
**قارئ مؤشر حراري للأدوية والأغذية المبردة.**

---

## English

Medicine can lose potency in summer heat with nothing visible to show for it. ChromaSafe pairs a **battery-free chemical indicator** with a phone app:

1. A hibiscus-anthocyanin strip is stuck on the package. Heat above the storage limit shifts its colour **red → purple → blue**, irreversibly.
2. The user types the **medicine name** and photographs the strip.
3. The app corrects the lighting, measures the colour ratios, converts them to an **exposure duration**, and compares that against the **heat sensitivity of the active ingredient**.
4. It returns a verdict and numbered next steps, in writing and in speech.

The same exposure rejects an insulin pen and merely cautions a blister of tablets — that difference is the point of the project.

### Measured colour model

Derived from three laboratory photographs (hibiscus dye, beeswax + coconut oil, water bath):

| Sample | Red | Purple | Blue |
|---|---|---|---|
| No exposure | 100% | 0% | 0% |
| 15–30 minutes | 68% | **32%** | 0% |
| 60 minutes or more | 68% | 2% | **30%** |

### Features

- Automatic detection of the strip inside the photograph
- Illumination correction from the brightest 2% of pixels (white reference)
- Drug database with Arabic/English, brand/generic fuzzy name matching
- Four sensitivity classes with their own tolerance limits
- Refuses to issue a verdict below 70% read confidence
- On-device k-NN classifier trainable from the user's own samples
- Reading log that brackets when the exposure occurred
- Bilingual interface (Arabic / English) with spoken guidance
- Runs entirely in the browser; no server, no data leaves the device

### Running it

Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`. The three lab photographs in `samples/` let you demo the app without a fresh strip.

### Status

Prototype for a school science project. **Sensitivity limits are provisional pending pharmacist review.** The app is guidance only and does not replace a pharmacist or doctor.

---

## العربية

قد يفقد الدواء فعاليته في حرارة الصيف دون أن يظهر عليه شيء. يجمع «لون الأمان» بين **مؤشر كيميائي بلا بطارية** وتطبيق على الهاتف:

1. شريط من صبغة الكركديه يُلصق على العبوة. الحرارة فوق حدّ الحفظ تحوّل لونه **من الأحمر إلى البنفسجي ثم الأزرق**، تحوّلًا لا رجعة فيه.
2. يكتب المستخدم **اسم الدواء** ويصوّر الشريط.
3. يصحّح التطبيق الإضاءة، ويقيس النسب اللونية، ويحوّلها إلى **مدة تعرّض**، ثم يقارنها بـ**حساسية المادة الفعّالة للحرارة**.
4. يصدر الحكم مع خطوات مرقّمة، مقروءة ومسموعة.

التعرّض نفسه يرفض قلم إنسولين ويكتفي بتحذير لشريط أقراص — وهذا الفرق هو جوهر المشروع.

### نموذج الألوان المقاس

مستخرج من ثلاث صور معملية (صبغة الكركديه، شمع العسل وزيت جوز الهند، حمام مائي):

| العيّنة | أحمر | بنفسجي | أزرق |
|---|---|---|---|
| بلا تعرّض | ١٠٠٪ | ٠٪ | ٠٪ |
| ١٥–٣٠ دقيقة | ٦٨٪ | **٣٢٪** | ٠٪ |
| ٦٠ دقيقة فأكثر | ٦٨٪ | ٢٪ | **٣٠٪** |

### الحالة

نموذج أولي لمشروع علمي مدرسي. **حدود الحساسية تقديرية حتى يراجعها صيدلي.** القراءة إرشادية ولا تُغني عن الصيدلي أو الطبيب.

---

**Future Vision Private Schools — International Division**
**مدارس رؤية المستقبل الأهلية — القسم الدولي**
أ. بيريهان عبدالعظيم — منسقة القسم الدولي ومسؤولة الابتكار
