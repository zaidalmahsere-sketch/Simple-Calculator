# دليل تشغيل مشروع الآلة الحاسبة (Simple Calculator) على Python IDLE

## متطلبات التشغيل
- تثبيت **Python 3** (الذي يأتي معه **IDLE** افتراضياً).
- وضع الملفات التالية في نفس المجلد:
  - `simple_calculator.py`
  - `calc_history.json` (اختياري، يتم إنشاؤه أو تحديثه تلقائياً عند الحفظ أو الخروج)
  - `README.md`
  - `Calculator_Report.md` / `Calculator_Report.docx`

## خطوات تشغيل الكود على IDLE
1. افتح برنامج **IDLE** (من قائمة ابدأ في Windows ابحث عن `IDLE`، أو من التطبيقات في macOS).
2. افتح الملف:
   - اضغط **File → Open...** ثم اختر `simple_calculator.py`.
3. تأكد من مسار العمل:
   - يجب أن يكون `calc_history.json` في نفس مجلد `simple_calculator.py` حتى يتم التحميل والحفظ في المكان نفسه.
4. شغّل البرنامج:
   - اضغط **Run → Run Module** أو اضغط **F5**.
   - ستفتح نافذة **Python Shell** وتظهر القائمة التفاعلية:
     - `1` للحساب (`+`, `-`, `*`, `/`)
     - `2` لعرض السجل
     - `3` للبحث حسب المعامل
     - `4` لحفظ السجل
     - `5` للخروج وحفظ السجل

## تشغيل اختبارات `unittest` من داخل IDLE
بما أن `simple_calculator.py` يقرأ `--test` من `sys.argv`، يمكنك تشغيل الاختبارات مباشرة من نافذة **Python Shell** بعد فتح الملف:

```python
import sys, unittest
import simple_calculator
sys.argv = ["simple_calculator.py", "--test"]
unittest.main(module=simple_calculator, exit=False)
```

أو شغّلها من موجه الأوامر (CMD / PowerShell / Terminal) في نفس المجلد:
```bash
python simple_calculator.py --test
```

## ملاحظات سريعة
- إذا ظهرت رسالة `No module named 'dataclasses'` فهذا يعني أن نسخة Python قديمة جداً؛ استخدم Python 3.7 أو أحدث.
- في حال إدخال نص غير رقمي أو القسمة على صفر، سيعرض البرنامج رسالة خطأ واضحة دون إغلاق القائمة.
