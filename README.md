# LAB 64 — Bridge Engineering & Load Rating Lab
# مختبر هندسة الجسور وتقييم الحمولة

**المطور مرتضى / Developer Mortada · Developer: MURTAZA**
MURTAZA ENGINEERING & TECHNOLOGY LABS

Preview / المعاينة: https://murtaza-omr.github.io/lab-bridge-engineering-load-rating/
Repository / المستودع: https://github.com/Murtaza-omr/lab-bridge-engineering-load-rating

## English

Interactive educational university lab, computed entirely in your browser (single `index.html`, no external libraries):

1. **Influence lines & moving loads** — exact reaction/moment/shear influence lines on a simply supported span; editable axle train scanned in 0.05 m steps both directions; equivalent uniform-load comparison.
2. **Girder bending & shear** — rectangular / T / composite steel–concrete transformed section; σ=My/I, τ=VQ/(It), elastic deflections.
3. **Deck slab** — one-way strip with labelled simplified coefficients, simplified punching shear, Whitney-block reinforcement, simplified crack-control spacing.
4. **Prestressed concrete (simplified, labelled)** — transfer/service fibre stresses, itemised simplified losses (elastic shortening, creep, shrinkage, relaxation), camber estimate.
5. **Bearings & thermal expansion** — ΔL=αLΔT, simplified elastomeric shear strain, joint gap sizing.
6. **Simplified educational load rating** — LRFR-style RF=(C−γDC·DC−γDW·DW)/(γL·LL(1+IM)), inventory/operating-style comparison. **Not an official rating.**
7. **Fatigue (simplified, labelled)** — N=A/Sr^m detail-category curve, Miner damage from your truck spectrum, life estimate.
8. **Scour screening (simplified, labelled)** — HEC-18 CSU-style pier scour equation as screening only, simplified contraction scour, foundation margin.
9. **Strict CSV import** — `load_kN,deflection_mm` (+ optional `strain_micro`), malformed rows rejected with line numbers, no silent coercion, regression with R² and residual statistics. Sample is labelled synthetic.

Live dashboard with 14 KPIs, real computed charts (influence line + moment envelope, stress distribution, S–N curve), event log, CSV/JSON export, full Arabic RTL / English LTR toggle, and the Sabouna AI assistant (red ball, eyes follow your pointer, local answers from live data; general questions go to the Sabouna service — no API key ever).

**Educational only:** not bridge design, not an official load rating, not inspection, not a safety assessment. Simplified models are labelled in-page and in `docs/MODEL_NOTES.md`.

### How to use
1. Open the preview link; start at the live dashboard (14 KPIs).
2. Change span/axles in section 1; watch the influence line and envelope update.
3. Try girder section types in section 2 and compare stress/deflection.
4. Work through slab, prestress, bearings, load rating, fatigue and scour — each simplified model states its limits.
5. Paste readings in section 9 or load the labelled synthetic sample; export CSV/JSON from the dashboard.
6. Ask Sabouna AI (red ball) about any KPI or section.

## العربية

مختبر جامعي تعليمي تفاعلي يُحسب بالكامل في متصفحك (ملف `index.html` واحد، بلا مكتبات خارجية):

١. **خطوط التأثير والأحمال المتحركة** — خطوط تأثير دقيقة لرد الفعل والعزم والقص على بحر بسيط الإسناد؛ قطار محاور قابل للتحرير يُمسح بخطوة ٠٫٠٥ م بالاتجاهين؛ مقارنة بحمل موزع مكافئ.
٢. **انحناء وقص العارضة** — مقطع مستطيل / T / مركّب فولاذ–خرسانة محوّل؛ σ=My/I وτ=VQ/(It) وانحرافات مرنة.
٣. **بلاطة السطح** — شريط أحادي الاتجاه بمعاملات مبسّطة موسومة، قص ثقب مبسّط، حديد بكتلة ويتني، تباعد ضبط شقوق مبسّط.
٤. **الخرسانة مسبقة الإجهاد (مبسّط موسوم)** — إجهادات ألياف عند النقل والخدمة، خسائر مفصّلة مبسّطة (قصر مرن، زحف، انكماش، استرخاء)، تقدير تحدّب.
٥. **المساند والتمدد الحراري** — ΔL=αLΔT، انفعال قص مطاطي مبسّط، تحجيم فجوة مفصل.
٦. **تقييم حمولة تعليمي مبسّط** — بأسلوب LRFR: ‏RF=(C−γDC·DC−γDW·DW)/(γL·LL(1+IM)) مع مقارنة جرد/تشغيل. **ليس تقييماً رسمياً.**
٧. **الكلال (مبسّط موسوم)** — منحنى N=A/Sr^m، ضرر ماينر من طيف شاحناتك، تقدير عمر.
٨. **فرز النحر (مبسّط موسوم)** — معادلة ركيزة بأسلوب HEC-18 CSU للفرز فقط، نحر انقباض مبسّط، هامش أساس.
٩. **استيراد CSV صارم** — ‏`load_kN,deflection_mm` (واختيارياً `strain_micro`)، رفض الصفوف المشوهة بأرقام أسطرها، بلا تحويل صامت، انحدار مع R² وإحصاء بواقٍ. العيّنة اصطناعية موسومة.

لوحة تحكم حية بـ١٤ مؤشراً، رسوم محسوبة حقيقية (خط تأثير + مغلف عزم، توزيع إجهاد، منحنى S–N)، سجل أحداث، تصدير CSV/JSON، مبدّل عربي RTL / إنجليزي LTR كامل، ومساعدة صابونة AI (كرة حمراء، عيون تتبع المؤشر، إجابات محلية من البيانات الحية؛ الأسئلة العامة عبر خدمة صابونة — بلا مفتاح API أبداً).

**تعليمي فقط:** ليس تصميم جسر، ولا تقييم حمولة رسمياً، ولا فحصاً، ولا تقييم سلامة. النماذج المبسّطة موسومة داخل الصفحة وفي `docs/MODEL_NOTES.md`.

### طريقة الاستخدام
١. افتح رابط المعاينة وابدأ بلوحة التحكم الحية (١٤ مؤشراً).
٢. عدّل البحر والمحاور في القسم ١ وشاهد خط التأثير والمغلف يتحدثان.
٣. جرّب أنواع مقاطع العارضة في القسم ٢ وقارن الإجهاد والانحراف.
٤. مرّ على البلاطة والخرسانة المسبقة والمساند وتقييم الحمولة والكلال والنحر — كل نموذج مبسّط يذكر حدوده.
٥. الصق قياساتك في القسم ٩ أو حمّل العيّنة الاصطناعية الموسومة، وصدّر CSV/JSON من اللوحة.
٦. اسأل صابونة AI (الكرة الحمراء) عن أي مؤشر أو قسم.

## Contact / التواصل
Instagram [@hd34](https://instagram.com/hd34) · [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المطور مرتضى / Developer Mortada · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS · LAB 64
