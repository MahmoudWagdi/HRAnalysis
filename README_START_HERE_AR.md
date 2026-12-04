# PeopleIQ — Power BI Visual Rev9 — Sort Dependency Fix

Power BI فقط: PBIP + Report + SemanticModel. لا يحتاج Python أو SQL أو CSV خارجي.

1. فك الضغط بالكامل في مجلد جديد. افتح PeopleIQ_HR_Analytics.pbip ثم Home > Refresh.
2. راجع Overview من دون فلاتر: Employee records = 1,600؛ Stayed = 1,174؛ Left = 426؛ Attrition share = 26.6%. القيم الدقيقة في الكروت تستخدم مقاييس عرض نصية مشتقة من المقاييس الرقمية الأصلية، وليست أرقامًا ثابتة.
3. استخدم Ctrl+Click على Navigation وClear Filters في Desktop، والنقر العادي على الرسوم والفلاتر. اختر Sales وتحقق من 539 سجلًا.
4. تم تفعيل Data Labels لكل الرسوم الـ24، وإخفاء محاور القيم الرقمية في الرسوم المحورية. أسماء الفئات محفوظة. أنواع الرسوم: أعمدة رأسية، Line، Donut، Treemap، Stacked Column؛ لا توجد أعمدة أفقية. عرض مجموعات المراجعة بالأعداد داخل الأعمدة المكدسة بدل التطبيع إلى 100%.
5. في Predictive، Holdout وFeature Importance عامة وثابتة عمدًا. بيانات Demo افتراضية وليست للاستخدام في قرارات HR فردية.
6. افحص كل صفحة على Fit to page ثم Actual size: عدم قص القيم، أسماء الفئات، Data Labels، والتنقل. Power BI قد يخفي بعض الملصقات تلقائيًا إذا لم تتسع داخل الرسم (خصوصًا Treemap)، استخدم Tooltip للتفاصيل.
7. بعد التحقق احفظ File > Save As بصيغة .pbix.

التحقق: تمت مقارنة بصمات البيانات المضمّنة، المقاييس الرقمية الأصلية، العلاقات، جميع العناصر ومواقعها، التفاعلات والـ Navigation مع Rev7. لا يوجد تداخل هندسي. لم يتم اختبار تشغيل Desktop أو شكل الرسوم النهائي أو DAX داخله.

## إصلاح Rev9
تم نقل عمودي AgeBand Sort وTenureBand Sort من Calculated Columns في DAX إلى أعمدة Power Query M مستوردة، تعتمد على Age وYearsAtCompany. تم الاحتفاظ بإعداد Sort by Column. تم فحص تطابق الترتيب لكل الـ1600 سجل وعدم وجود دورة في تبعيات الأعمدة. جميع ملفات التقرير والـMeasures والبيانات الأصلية كما هي في Rev8.
اغلق النسخة القديمة وافتح هذه النسخة من مجلد جديد ثم Refresh. لم يتم تنفيذ Power Query أو DAX داخل Desktop هنا، لذلك يلزم التحقق على جهاز Windows.
