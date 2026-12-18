# 📡 مختبر ميزانية رابط المسيّرات | Drone Link Budget Lab

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open-22d3ee?style=for-the-badge)](https://murtaza-omr.github.io/drone-link-budget-lab/)
[![Stars](https://img.shields.io/github/stars/Murtaza-omr/drone-link-budget-lab?style=for-the-badge&color=yellow)](https://github.com/Murtaza-omr/drone-link-budget-lab)

**المبرمج مرتضى · Programmer Mortada**

## بالعربي
حاسبة هندسية حقيقية لمدى رابط التحكم أو الفيديو للمسيّرات من أرقام جهازك الفعلية: قدرة الإرسال وكسب الهوائيات وخسائر الكابلات والاستقطاب وحساسية المستقبِل وهامش الخبو. تحسب فقد الفضاء الحر FSPL وEIRP وقدرة الاستقبال والهامش والمدى الأقصى، مع هندسة مسار كاملة: منطقة فريسنل الأولى عند العائق وانتفاخ الأرض (k=4/3) وخلوص 60% المطلوب وحكم Go/No-Go صريح. لوحة تحكم بارزة بـ8 مؤشرات حية، رسم هامش مقابل مسافة، شلال ميزانية، جدول أثر الترقية (+6dB تضاعف المدى)، حفظ سيناريوهات ومقارنتها وتصدير CSV/JSON — كلها محلياً في المتصفح، ثنائية اللغة عربي RTL / إنجليزي، مع مساعد صابونة AI.

> صدق النموذج: حساب فضاء حر + خسائر تدخلها أنت. التداخل والانعكاسات وأنماط الهوائي الحقيقية قد تقلل المدى الفعلي؛ المدى الأقصى حدّ نظري لا وعد ميداني. التزم بحدود القدرة والتردد القانونية وبقواعد الطيران في بلدك.

### طريقة الاستخدام
1. افتح [رابط المعاينة](https://murtaza-omr.github.io/drone-link-budget-lab/).
2. اختر إعداداً جاهزاً (ELRS 2.4/868، فيديو 5.8، تيليمتري 900، Wi-Fi) كنقطة بداية، أو أدخل أرقام جهازك من ورقة البيانات.
3. أدخل المسافة المخططة وارتفاع هوائي الأرض والمسيّرة وأعلى عائق وموقعه.
4. اقرأ لوحة التحكم: الهامش بعد الخبو وخلوص فريسنل يقرران الحكم.
5. جرّب منزلق المسافة وجدول الترقية، احفظ سيناريوهات وقارنها وصدّرها.

## English
A real engineering calculator for drone control/video link range from your actual hardware numbers: TX power, antenna gains, cable/polarization losses, receiver sensitivity and fade margin. It computes free-space path loss (FSPL), EIRP, received power, margin and max range, with full path geometry: first Fresnel zone at the obstacle, Earth bulge (k=4/3), required 60% clearance and an explicit Go/No-Go verdict. Prominent dashboard with 8 live indicators, margin-vs-distance chart, budget waterfall, upgrade-impact table (+6 dB doubles range), saved scenario comparison and CSV/JSON export — all locally in the browser, bilingual Arabic RTL / English, with the Sabouna AI assistant.

> Honest model: free-space math plus losses you enter. Interference, reflections and real antenna patterns can cut actual range; max range is a theoretical ceiling, not a field promise. Obey your country's power/frequency limits and flight rules.

### How to use
1. Open the [live preview](https://murtaza-omr.github.io/drone-link-budget-lab/).
2. Pick a preset (ELRS 2.4/868, 5.8 video, 900 telemetry, Wi-Fi) as a starting point, or enter your datasheet numbers.
3. Enter planned distance, ground-antenna and drone heights, and the tallest obstacle and its position.
4. Read the dashboard: margin after fade and Fresnel clearance decide the verdict.
5. Try the distance slider and upgrade table; save, compare and export scenarios.

## بحث | Search
drone link budget calculator, FPV range calculator, Fresnel zone, FSPL, EIRP, fade margin, ELRS range, drone telemetry, Arabic RTL, حاسبة مدى المسيّرة، ميزانية الرابط، منطقة فريسنل، هندسة طائرات مسيّرة، صابونة AI، المبرمج مرتضى، Programmer Mortada

**الاعتماد | Credit:** المبرمج مرتضى / Programmer Mortada
