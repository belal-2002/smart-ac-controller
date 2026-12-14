# نظام التحكم الذكي في المكيف الساخن والمروحة (Smart AC Controller)

مخطط إلكتروني كامل من 5 صفحات مصمّم على **KiCad 10.0.8** لمتحكم **YD-ESP32-S3 N16R8**، مع اجتياز فحص الأخطاء الكهربائية (`ERC: 0 errors`) وتوثيق العزل الجلفاني بين دوائر القدرة `230V AC` ودوائر التحكم `12V / 5V / 3.3V DC`.

## الملفات والروابط السريعة

* [ملف المخطط الكامل الجاهز للطباعة (PDF)](hardware/exports/smart-ac-controller-schematics.pdf)
* [تقرير فحص القواعد الكهربائية النهائي (ERC JSON)](hardware/exports/erc_report.json)
* [الدليل التقني الشامل للمشروع](docs/readme.md)
* [دليل توزيع أرجل ESP32-S3](docs/esp32_s3.md)
* [مرجع التوصيل وقواعد KiCad](docs/kicad.md)
* [المخطط الهيكلي الرئيسي (SVG)](docs/schematics/svg/smart-ac-controller.svg)

## صور الدوائر الإلكترونية (الصفحات الخمس)

### الصفحة 1 — التغذية الرئيسية (`12V -> 5V -> 3.3V`)، مفاتيح العزل، ومتحكم ESP32-S3
![Sheet 1 - Power & MCU Core](docs/schematics/svg/smart-ac-controller-Power%20%26%20MCU%20Core.svg)

### الصفحة 2 — دائرة الهيتر 2000W، الحماية الرئيسية قبل CT1، وحلقة التيار CT1
![Sheet 2 - Heater 2000W & Protection](docs/schematics/svg/smart-ac-controller-Heater%202000W%20%26%20Protection.svg)

### الصفحة 3 — ديمر المروحة، مرحل العزل، مرشح EMI، وكاشف تقاطع الصفر ZCD
![Sheet 3 - Fan Dimmer, EMI & ZCD](docs/schematics/svg/smart-ac-controller-Fan%20Dimmer%2C%20EMI%20%26%20ZCD.svg)

### الصفحة 4 — حساسات الحرارة، المحول ADS1115، وموديول PZEM-004T
![Sheet 4 - Sensors, ADC & PZEM](docs/schematics/svg/smart-ac-controller-Sensors%2C%20ADC%20%26%20PZEM.svg)

### الصفحة 5 — الملحقات، الاستقبال اللاسلكي، الإنذار (`12V` لـ J6)، والإضاءة
![Sheet 5 - Peripherals, UI & Alarms](docs/schematics/svg/smart-ac-controller-Peripherals%2C%20UI%20%26%20Alarms.svg)