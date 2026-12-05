# HELIOS 2.0 — هيليوس
## Orbital Engineering Lab 02 | مختبر الهندسة المدارية

محاكاة فضائية تفاعلية ثلاثية الأبعاد في نسختين مستقلتين في دورة الإصدار. نسخة Android 2.0 مجمدة على نسخة الويب المثبتة، ويستمر تطوير الويب دون إعادة بناء Android تلقائيًا.

| المنصة | الرابط |
|---|---|
| موقع الويب | [HELIOS Live](https://scientifica007.github.io/3D/) — يتطلب نجاح Pages |
| Android APK | [أحدث إصدار](https://github.com/scientifica007/3D/releases/latest) — يتطلب نجاح بناء APK |
| التشغيل المحلي | [index.html](index.html) |
| التحقق والبناء | [GitHub Actions](https://github.com/scientifica007/3D/actions) |

## النسخة الثانية

- 4200 نجمة، كوكب إجرائي، بنية مدارية مفصلة، ست وحدات ومحاكاة الطاقة.
- معالجة رسومية بعدية تشمل تأثير توهج الشاشة (Bloom) وتظليل الحواف، وتحسين المواد والإضاءة الاتجاهية. لا تُحاكى ظلال الأجسام على بعضها أو انعكاسات الأشعة.
- أربع درجات للجودة: تلقائية متكيفة مع الأداء، اقتصادية، عالية، سينمائية (Ultra حتى 8.3 مليون بكسل إذا سمحت الشاشة والجهاز). لا توجد حدود مفروضة بناء على حاسوب المالك.
- كاميرات مدارية وعلوية وجانبية ومنظور الكوكب، جولة آلية، تفكيك الوحدات وإعادة تركيبها.
- قيادة مركبة صيانة في ثلاثة محاور، قصور حركي وتثبيت السرعة، مسافة وسرعة حية، التحام يدوي أو مساعد. نموذج حركي مبسط وليس محاكاة ميكانيكا مدارية حقيقية.
- واجهة عربية، لمس متعدد، لوحة مفاتيح، وتجربة ملء الشاشة.

## التشغيل والنشر

### الويب
يمكن فتح index.html محليًا بلا خادم ولا شبكة. يتضمن المستودع .nojekyll للنشر المباشر من الفرع main/root. إذا استمر فشل Pages، غيّر Settings → Pages → Source إلى **GitHub Actions** ثم شغّل **Deploy HELIOS website** من Actions. لا تستخدم مصدرين متزامنين. نشر الموقع غير مشروط بنتيجة اختبار المتصفح.

### Android
نسخة HTML المضمّنة في Android محفوظة مستقلّة في android/app/src/main/assets/index.html. تعديل index.html الرئيسي لا يطلق بناء APK ولا يغير محتوى نسخة Android. مشروع Gradle داخل android/، تطبيق Android مستقل بحزمة io.github.scientifica007.helios، API 23+، WebView مسرّع عتاديًا، ومحتوى المحاكاة مضمّن في APK. لا يحتاج إذن الإنترنت ولا يعتمد على رابط الموقع. يتطلب دعم WebGL وتحديث Android System WebView بما يتوافق مع الجهاز.

بناء محلي عند توفر JDK 17 وGradle 8.9 وAndroid SDK 35:

```bash
gradle -p android :app:assembleDebug
```

يقوم workflow **Build Android APK** بالبناء، والتحقق من التوقيع ومطابقة صفحة HTML المضمّنة، ونشر ملف HELIOS-android.apk وSHA-256 في Releases. البناء تجريبي موقّع بمفتاح debug الخاص ببيئة البناء؛ ليس إصدار متجر رسميًا. قد تتطلب النسخ اللاحقة إزالة الإصدار السابق إذا اختلف مفتاح التوقيع.

## التحكم

اسحب المشهد للدوران، استخدم إصبعين أو عجلة الفأرة أو +/− للتقريب، اختر وحدة للفحص، وR للعودة. في وضع القيادة اضغط باستمرار على أزرار المحاور لتحريك المركبة؛ زر تثبيت يوقف سرعتها، ومساعدة الالتحام تقودها نحو الهدف تلقائيًا. الالتحام يتطلب مسافة أقل من 0.30 وسرعة أقل من 0.55 بوحدات النموذج.

## النموذج الرياضي

```
generation = 36 + 124 × max(0, cos((solarAngle − 18)°)) × illumination / 100
load = 30 + 0.95 × demand
net = generation − load
battery change = net × elapsed simulation seconds / 120
```

## حالة التحقق

- نجح اختبار منطقي للنسخة الثانية باستخدام واجهة WebGL محاكية: تشغيل المشهد، فحص الوحدات، العجز والفائض، التفكيك، الدفع اليدوي، التثبيت، الالتحام المساعد، تبديل الجودة والكاميرا، وإعادة التهيئة. لا يثبت هذا الاختبار جودة الرسم الفعلي.
- اختبار Chromium الفعلي: تابع Actions. ثُبت Ubuntu 24.04 لتوافق Playwright 1.51.1.
- بناء APK وتفعيل الموقع واختبارهما فعليًا: لا يعدّان مؤكدين إلا بعد نجاح خطوط البناء والنشر والتحقق من الروابط.
- محاكاة تعليمية خيالية، ليست أداة هندسة فضائية معتمدة.

## الملفات

- index.html: التطبيق المشترك، المحرك الرسومي، ونموذج المحاكاة.
- android/: مشروع Android ونسخة HELIOS 2.0 المجمدة.
- tests/browser.mjs: اختبار Chromium.
- .github/workflows/browser.yml: اختبار الويب.
- .github/workflows/android.yml: بناء APK ونشره.
- .github/workflows/pages.yml: نشر الموقع عبر GitHub Actions.

27/11/2026

## HELIOS Web 2.3 — واجهة ألعاب تفاعلية

- مساحة الرسم تملأ نافذة المتصفح في الهاتف والحاسوب، بلا تمرير للصفحة الرئيسية.
- القائمة السياقية تنظم الأوامر ضمن المشهد والقيادة والأنظمة والوحدات والمهام والإعدادات. يمكن إغلاقها وإعادة فتحها دون فقد حالة المحاكاة.
- لوحة قيادة قابلة للإخفاء والاستدعاء دون إنهاء المهمة، ووضع مشهد نقي مع زر صغير لاستعادة الواجهة.
- السحب الحر في المشهد في كل الاتجاهات والتقريب بإصبعين؛ تمرير محتوى القوائم مستقل عن الكاميرا.
- اختيار وحدة مباشرة يفتح بياناتها، وملء الشاشة الأصلي متاح ضمن قائمة المشهد عند دعم المتصفح.
- Android 2.0 يبقى الإصدار الميداني الثابت؛ لا يتأثر بهذه التغييرات.
- اختبارات المتصفح محدثة للتحقق من مساحة الرسم الكاملة والوضعين الأفقي والعمودي وإظهار القوائم وإخفائها. نجاح التشغيل الجديد ينتظر نتيجة Actions والتجربة الميدانية.

## HELIOS Web 3.0 — Interior exploration

الدخول من قائمة المشهد ← دخول المحطة، أو الاقتراب من المنفذ الجديد عند الطرف +Z في التحليق الحر. غرفة العزل، الحلقة السكنية والمختبر تشترك في الإحداثيات والهندسة مع الغلاف الخارجي، وليست مشهدًا منفصلًا. استخدم أزرار الحركة أو WASD والسحب للنظر، وF أو زر تفاعل عند الاقتراب من باب أو جهاز. لإخلاء غرفة العزل أغلق الباب الداخلي أولًا؛ يفتح المنفذ الخارجي ثم تنتقل الكاميرا إلى الخارج. يمكن العودة سريعًا إلى غرفة العزل من قائمة المشهد، أو العودة إلى المدار. ثلاث معاينات داخلية مستقلة: الطاقة (قراءة النموذج)، دعم الحياة (تبديل حالة افتراضية)، المختبر (تشغيل جهاز فحص افتراضي). لا تشمل هذه النسخة التجول داخل المفاعل أو ميناء الالتحام العمودي أو محاكاة الضغط أو انعدام الجاذبية أو الظلال الفيزيائية. المشي الداخلي مقيد بالأرضية وتمنعه الجدران والأبواب المغلقة والتجهيزات المحددة. التحليق الخارجي لا يزال بلا تصادم شامل. نسخة Android 2.0 لم تتغير.

## HELIOS Web 3.1 — Session log

القائمة ← سجل التجربة ← تصدير JSON. التسجيل المحلي نشط افتراضيًا منذ فتح الصفحة، ويمكن إيقافه واستئنافه أو بدء سجل جديد بعد التأكيد. لا تخزين دائم ولا إرسال تلقائي. يتضمن المخطط `helios.session.v1` إصدار التطبيق، الأحداث، عينات الكاميرا والمحاكاة (تقريبًا كل ثانية)، الغرف، التفاعلات، محاولات الحركة الممنوعة، مؤشرات FPS والملاحظات الاختيارية. يحتفظ السجل بحد أقصى 4000 حدث و7200 عينة ويحصي العناصر المستبعدة. القياسات تقريبية ولا تسمح بإعادة تشغيل التجربة حرفيًا. لا يتضمن السجل الموقع الجغرافي أو معرّف الجهاز أو عناوين IP. يُفقد السجل عند إعادة تحميل الصفحة ما لم يُصدّر. يمكن إرسال JSON يدويًا للمطور لتحليل تجربة المستخدم. Android 2.0 ثابت.

## HELIOS Web 3.1.1 — التحقق الميداني

- إصلاح حساب المسافات من مصدر الحركة الفعلية بعد التصادم، مع استبعاد الانتقالات المباشرة.
- Browser smoke test #58 ناجح وفق صورة GitHub Actions المقدمة من المستخدم (3m44s، الالتزام `8e4fa93`).
- [FT-001 — تجربة 27/11/2026](docs/field-tests/2026-11-27-session-001/report.md): تقرير تحليلي وسجل JSON الأصلي المطابق (115 حدثًا و681 عينة، الفحوص الداخلية 3/3 والالتحام الناجح).
- أرشيف التجارب الميدانية: `docs/field-tests/`، منفصل عن المحرك والاختبارات الآلية. نتائج جلسة واحدة لا تعمم على جميع الأجهزة. لا رفع تلقائي لسجلات المستخدمين.

## HELIOS Web 3.2.0 — التحقق الميداني

- Browser smoke test #67 ناجح بحسب صورة المستخدم (4m17s، الالتزام `1365d59`)، مع بقاء أسباب الفشل السابق غير محسومة.
- [FT-002 — تقييم 3.2](docs/field-tests/2026-11-27-session-002/report.md): 229 حدثًا، 722 عينة محاكاة، المهام 7/7، الالتحام اليدوي.
- [FT-003 — الطوارئ والاستعادة](docs/field-tests/2026-11-27-session-003/report.md): 198 حدثًا، 575 عينة محاكاة، تحقق ميداني من تعطيل المختبر واستعادته. حدثا التحام بفاصل 188 ms قيد التحقيق.
- [المقارنة بين التجارب الثلاث وأولويات 3.3](docs/field-tests/comparison-FT-001-003.md). ملفات JSON الأصلية محفوظة في مجلدات التجارب. لا تعميم للأداء عبر الجودة المختلفة، ولا نتائج مفترضة لـ FT-004.

## HELIOS Web 3.3.0 — Rendering optimization

- الالتحام حالة مثبتة، والانفصال بأمر صريح مع رقم محاولة مستقل. يعالج مسارًا محتملًا لتكرار الحدث في FT-003.
- مسارات الرسم: optimized (استبعاد محافظ وتجميع عند توفر ANGLE، دون تخفيض متعمد للتفاصيل)، reference (مرجع داخلي غير مجمع)، balanced (LOD اختياري). ذاكرة مؤقتة لتحويلات المجسمات ومواقع متغيرات المظللات. قياسات JSON إضافية لأوامر الرسم والمثلثات وزمن CPU، لا زمن GPU.
- [بروتوكول FT-004](docs/field-tests/FT-004-protocol.md) للمقارنة بنفس الدقة والجودة والمنظر وحالة القائمة. لا نتائج ميدانية مفترضة؛ التحققات المباشرة 391/391، ونتيجة Chromium الشاملة غير مؤكدة عند هذا التوثيق.
- Android 2.0 دون تغيير.

## HELIOS Web 3.3.0 — متابعة التحقق الميداني
- [Browser smoke test #79](https://github.com/scientifica007/3D/actions/runs/46065642907) ناجح بعد تثبيت اختبار التصادم؛ [Pages #75](https://github.com/scientifica007/3D/actions/runs/46065641759) ناجح للالتزام نفسه. 403/403 تحققات مباشرة بحسب نقل العمل السابق؛ لم يُعد عدّها مستقلًا في هذا التوثيق.
- [FT-004 — تقييم الأداء والالتحام](docs/field-tests/2026-11-28-session-004/report.md): 687 نافذة أداء، خفض أوامر الرسم 559→74 على الهاتف، تحسن FPS وصفي في الدقة المشتركة، نجاح التحامين مستقلين. لا إثبات للتكافؤ البصري الكامل.
- [تحقيق نافذة المختبر](docs/investigations/LAB-window-shader-investigation.md): فحص أولي لمظلل الأرض وفرضيات الكلفة الرسومية، دون تعديل الشيفرة. [المقارنة التراكمية](docs/field-tests/comparison-FT-001-003.md).
- Android 2.0 مجمد. لا إصدار ويب جديد ولا بناء APK في هذا التوثيق.

## HELIOS Web 3.4.0 — Shader Optimization
- البناء 13. مظلل الأرض المرجعي محفوظ، ومحسّن مستقل يتجاوز حسابات البديل الإجرائي عند توفر الخرائط المناسبة. اختيار مستقل في الإعدادات؛ عودة للمرجعي إذا تعذر بناء المحسّن. لا تخفيض للدقة أو الهندسة. JSON يضيف حالة الخرائط والمظلل وتوقيت التحميل/رفع CPU وعدّ رسم الأرض. [FT-005](docs/field-tests/FT-005-protocol.md). اختبار المقارنة البصرية أضيف؛ نتيجة Chromium والميدان غير مؤكدة عند الالتزام. Android 2.0 دون تغيير.

## HELIOS Web 3.5.0 — Lunar observatory (build 14)
- القمر مجسم كروي داخل المشهد، بخريطة سطحية حقيقية من NASA Scientific Visualization Studio (LRO/LROC وLOLA)، بدقة 2048×1024. المصدر: [CGI Moon Kit](https://svs.gsfc.nasa.gov/4720/) (`lroc_color_2k.jpg`). Credits: NASA Scientific Visualization Studio; Ernie Wright; Noah Petro (NASA/GSFC).
- [النسخة الوسيطة للخريطة](https://github.com/sudoaanish/COSMOS/blob/main/assets/textures/moon-lroc-2k.jpg)، SHA-1 لملف Git: `ed05d2cbce6b1258bc06d0f74ed8bb05851a6a55`. يذكر توثيق المصدر الوسيط أنها نسخة غير معدلة؛ لم تتحقق المطابقة الثنائية مع خادم NASA مباشرة. تم تضمين JPEG في `assets/moon-lroc.js` بصيغة Base64 للتشغيل المحلي دون اتصال. الخريطة مهيأة للعرض وليست منتج قياس علمي.
- الإعدادات ← منظور الكاميرا ← القمر. إضاءة اتجاهية من الشمس، عرض رمادي صريح إذا تعذر تحميل الصورة، حالة تحميل مستقلة وبيان في JSON. نصف القطر النسبي تقريبي والمسافات والموقع تمثيلية؛ لا محاكاة مدار أو تضاريس ارتفاع أو خسوف حقيقي.
- اختبار Chromium أضيف للتحقق من تحميل الخريطة والمنظور والتقاط `moon.png`؛ نتيجة التنفيذ غير مؤكدة عند الالتزام. Android 2.0 دون تغيير.

## HELIOS Web 3.6.0 — Infinite starfield and Earth–Moon scale (build 15)
- إصلاح تقرير التحليق الميداني بتاريخ 04/12/2026: كانت النجوم 4200 نقطة على كرة نصف قطرها 76 وحدة، وحد التحليق 180 وحدة. الآن تُخزّن اتجاهات وحدية ثابتة ببذرة ثابتة، وتُسقط بمصفوفة دوران الكاميرا وإسقاطها فقط، دون ترجمة أو اعتماد على مستوى القص البعيد للمجسمات. الرسم قبل الأجسام مع تعطيل اختبار وكتابة العمق ثم استعادتهما. النجوم موزعة إجرائيًا، لا تمثل فهرس نجوم حقيقيًا؛ توهج الشمس والخلفية السديمية التجميلية لم يتغيرا.
- سجل أولي للأجرام: `CELESTIAL_BODIES`. نصف قطر الأرض 26 U، نسبة القمر 1737.4/6371 ≈ 0.2727، متوسط المسافة الفيزيائية 384400/6371 ≈ 60.34 نصف قطر أرضي، مضغوط صراحة إلى 20% في المشهد (≈ 313.75 U، بدل ≈ 57.4 U سابقًا). لا مقياس موحد للمحطة والشمس، ولا مدار ديناميكي أو محاكاة تصادم مع الأجرام. اتجاه القمر تمثيلي. مرجع تقريبي: NASA Moon Facts (https://science.nasa.gov/moon/facts/).
- منظور «الأرض والقمر معًا» بالإضافة إلى منظور كل منهما. حد التحليق الخارجي 1800 U بدل 180، حد التكبير المداري البعيد 1200 U بدل 160، مدى القص الخارجي 3500 U، سرعة التحليق الخارجية القصوى 384 U/s بدل 48. حدود الحركة الداخلية والمركبة ومهام المحطة غير معدلة. هذا نطاق ممتد لا فضاء غير محدود.
- JSON يسجل نموذج القياس. اختبارات المتصفح تقارن مصفوفة النجوم الفعلية أثناء الترجمة والدوران، وتفحص التحليق قرب القمر خارج الحد السابق، والخرائط ونسب القياس. النتائج غير مؤكدة عند الالتزام. Android 2.0 مجمد دون تغيير.

## HELIOS Web 3.7.0 — Desktop keyboard flight (build 16)
- Physical key mapping based on KeyboardEvent.code (QWERTY positions; AZERTY ZQSD; Arabic layout supported by physical position). V enters/exits free flight; WASD movement, E/Q altitude, Space rises when canvas is focused, arrows look (single tap or continuous hold after 180 ms), +/− change base speed, Shift temporarily boosts up to 4× (maximum 384 U/s outside), C temporarily gives quarter speed and overrides boost. Interior boost disabled; interior movement/collision bounds retained. X toggles clean view with keyboard flight, H toggles flight controls, M menu (physical QWERTY M position), R returns to station, F interacts with interior or nearby exterior hatch. Browser Ctrl/Alt/Meta combinations not captured; release, menu, focus on editable controls, blur and document visibility clear input. Touch controls remain available. Desktop overlay and menu document the keys.
- JSON records base and effective flight speed and base-speed changes, not typed characters. Existing schema remains v1. New tests cover continuous look at several frame cadences, modifiers and keyboard translation, layout-independent release, clean view, menu input cancellation. Prior 3.6 Pages passed; its browser run was cancelled, not a PASS. Full 3.7 Chromium verification pending at commit. Android 2.0 unchanged.

## HELIOS Web 3.8.0 — Advanced desktop flight (build 17)
- J/K roll around the viewing axis; U returns roll to zero. The star projection and world projection use the same rolled basis; movement outside uses local camera axes, including vertical translation. Pitch remains bounded to ±1.55 rad (Euler camera, not full quaternion aerobatics). Inside: upright camera, horizontal walking and existing collision rules.
- L or the desktop L button requests Pointer Lock explicitly, with mouse sensitivity in Settings. Esc releases lock; menu, exit, blur and visibility loss release it and clear input. Drag and touch remain supported. Pointer Lock availability depends on browser and user permissions.
- G toggles direct (default) and inertial exterior flight, B brakes immediately. Inertial mode adds acceleration in world coordinates and coasts without input; no gravity/orbits. Acceleration is twice the selected effective speed per second, capped at max(current speed, selected speed) while thrusting, so releasing boost does not instantly cancel momentum. C changes thrust setting, not existing velocity; brake before fine maneuvering. Menu, hidden tab, control hiding, mode switches, and range boundary stop momentum. Interior always direct. JSON includes roll, flight mode and velocity command/state (not measured physical velocity).
- Settings allow physical key remapping for movement/look/roll, swapping conflicting assignments, restoring defaults and saving locally where supported. Other shortcuts fixed; default help labels not dynamic. Gamepad/joystick deferred. Tests cover roll, leveling, inertia, braking, remapping; actual pointer lock and browser-specific input require field verification. Android unchanged. Prior 3.7 Chromium and Pages passed.

## HELIOS Web 3.8.1 — Vertical controls, contextual Space and Sun bearing (build 18)
- Fixed vertical arrow signs in free flight (initial tap and continuous hold) and ordinary orbit camera; pan gestures unchanged. Up now increases the vertical component of the forward view; down decreases it. Physical remapping remains supported.
- Space in free flight activates the visible, enabled contextual interior action or exterior hatch button once per press, including when another non-editable element is focused. Repeated keydown ignored; no simultaneous ascent on the same press. When no action is available, Space rises outside only; inside it does nothing. E remains dedicated ascent. Existing F shortcut, native menu controls and touch actions retained.
- Gold offscreen Sun arrow uses current perspective and camera roll, including behind-camera handling. Visible outside (including clean view), hidden during interior/pilot/menu or when Sun center is within the view frustum. Optional Settings toggle. For exact opposition no unique turn direction exists; the indicator chooses up. Based on illustrative SUN_POS, not a physical ephemeris or occlusion calculation.
- Tests: vertical direction at multiple cadences and actual camera projection; Space opening without repeat/movement, exterior hatch reentry, Sun bearing mathematics and live visibility. Previous 3.8.0 browser and Pages passed; new full browser run pending at commit. Android unchanged.

## HELIOS 4.0.0-alpha.1 — Astronomical foundation (build 19)
AU-001/002/003: physical mean radius and distance constants from NASA Sun Fact Sheet (https://nssdc.gsfc.nasa.gov/planetary/factsheet/sunfact.html), NASA Moon by the Numbers (https://science.nasa.gov/moon/by-the-numbers/), and conventional AU 149597870.7 km. Shared scale 6371/26 km/U for celestial bodies only; mean Earth–Moon center separation restored to 384400 km (scale factor 1), Sun radius 695700 km, Earth–Sun separation 1 AU. Directions remain fixed illustrative values; no date-specific ephemeris. Solar material remains procedural. Station is still the legacy educational local model, not a physically scaled station.
AU-005 first pass: remove tiny nearby Sun from local object list. Compute actual observer-to-Sun vector in JS double precision and scale position and radius together to a center distance of 5 in a separate camera-relative render pass. This preserves the angular radius and parallax without huge Float32 matrices; sky halo is scaled to the angular disk, and the Sun is drawn after stars and before local geometry, with a depth clear before local geometry (valid because the entire reachable local world is much nearer than the Sun). Sun guide uses identical projection. Solar preset looks at the Sun from a nearby observer rather than teleporting to it. Earth/Moon remain local world meshes. Free range 6000 U, orbit zoom max 5000 U, exterior far clip 12000 U. No interplanetary travel yet; no surface collision or dynamic orbits. AU-004 general floating origin and AU-005 full multi-body depth composition remain open; AU-006 onward deferred. This is an alpha foundation, not a completed 4.0 release.
Regression tests: physical radii and separations, exact solar angular projection, actual submitted model matrix, lunar viewpoint and far free flight; existing station controls unchanged. 3.8.1 browser and deployment passed. New full browser run pending. Android frozen.

## HELIOS 4.0.0-alpha.2 — Metre reference & split render domains (build 20)
AU-004: station-centred double-precision metre coordinates (1 local unit nominally 1 m; fictional station); Earth centre at mean radius plus 400 km from station, Moon at 384400 km from Earth, Sun at 1 AU. Fixed illustrative directions, no ephemeris. Existing local geometry, interior and docking unchanged. Local render origin snaps to 1024 m grid; model translations and view are rebased consistently. Earth/Moon use common scaled camera-relative frame and shared depth, preserving parallax and radius ratios. Sun pass remains separate behind both. Station domain submitted only within 100 km (nominal span tens of metres; beyond this cutoff subpixel/near-subpixel at ordinary display sizes); no station/planet cross-domain intersection in local region. This is not general arbitrary-scale depth composition. Planet meshes are not surface terrain. Camera direct/inertial flight uses metre units, world radius 1.5e9 m, orbit limit 8e8 m. Camera presets use actual radii and immediate focus; reset restores station. Swept exterior sphere collision (mean spherical bounds +100 m) prevents tunnelling for ordinary free flight, not a terrain model; orbit/pan and teleports do not simulate orbital motion. Explicit speed presets 6, 384, 8000, 300000, 3000000 m/s; high speeds are educational time-saving, not propulsion claims. Base speed and momentum behavior otherwise retained. HUD m/km, JSON reference metadata; old logs retain original units. Tests include origin rebasing, projected radii, collision and live lunar diagnostics. Alpha 1 browser and Pages PASS. Full Alpha 2 browser verification pending. Android frozen.

## HELIOS 4.0.0-alpha.3 — Astronomical navigation (build 21)
AU-007 initial delivery: choose Station, Earth, Moon or Sun in Settings. Free exterior flight shows a cyan direction marker (including off-screen and behind-camera guidance), selected target, distance to surface/centre, remaining distance to arrival envelope, measured radial closing speed and instantaneous ETA. Station envelope is 30 m from centre; Earth/Moon envelope is 10 km above nominal spherical surface. Sun remains observation-only outside the flight range. P or the navigation panel button aligns the view without teleporting or changing existing momentum; Euler pitch remains bounded. Marker remains in clean view; panel hidden. The default target is none. Optional approach assistant (off by default) limits manual movement speed and, in inertial mode, existing velocity to min(requested,max(0.5,remaining/5)) m/s near the chosen reachable target. It does not steer, plan routes, guarantee safe approach, or stop at the arrival envelope. It limits all thrust directions near the target; disable to leave freely. Wheel/touch displacement is not governed by this assistant. ETA uses actual frame displacement from free-step movement only; no obstacle routing or gravity. Existing Sun guide retained except when Sun is selected in exterior free flight. Session JSON includes navigation state and metadata. Pure and browser tests added; Alpha 2 browser and Pages PASS, Alpha 3 full browser verification pending. Android frozen.

### Alpha 3 verification correction — build 22
Browser run 47506538465 failed at checkFree: `Inertial flight continues after release`; deployment succeeded. All pure navigation and inertial-integrator checks passed. The previous browser test used fixed wall-clock waits without confirming actual thrust/velocity, so the precise failure cause is not proven by its log. Build 22 adds read-only frame sequence, timestep and flight diagnostics to the existing canvas snapshot, counts actual frames instead of repeated uEye uploads, and waits for measured thrust before releasing the key. It still requires >0.15 m coasting displacement, unchanged velocity vector, zero velocity after B and stable position for three frames; failures emit full snapshots. Integrated production freeStep checks at four cadences with assistant on/off added; distant approach test waits for measured movement. No physics, rendering, navigation behavior or Android changes; full Chromium validation pending.

### Alpha 3 verification correction — build 23
The latest accessible GitHub push record for build 22 (run 47507213809) shows failure at the earlier direct-flight assertion `Held movement changes camera position`, despite successful deployment and all integrated pure checks. A newer successful attempt reported by the project owner could not be verified from the available push, dispatch or PR run records. This correction applies state-driven waits to the remaining fixed-duration free-flight movement/rotation cases (including touch, remapping, clean view and lunar flight). Inputs are released in finally blocks; original displacement and rotation thresholds are preserved, and movement failures emit the actual frame snapshot and focus. No simulation behavior change. Alpha 4 remains gated on independently confirmed full browser success. Android unchanged.
