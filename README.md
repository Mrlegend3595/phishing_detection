# تشخیص URLهای فیشینگ با استفاده از یادگیری ماشین

![Python](https://img.shields.io/badge/Python-3.11-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Latest-orange)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Latest-lightblue)
![License](https://img.shields.io/badge/License-MIT-green)

## 📋 درباره پروژه

این پروژه به تشخیص خودکار URLهای **فیشینگ** با استفاده از روش‌های مختلف **یادگیری ماشین** می‌پردازد. مدل فقط ویژگی‌های رشتهٔ URL را بررسی می‌کند و لینک را باز نمی‌کند.

هدف از این پروژه:

- آموزش و آزمایش 8 مدل مختلف برای تشخیص فیشینگ
- مقایسه عملکرد مدل‌ها براساس معیارهای مختلف
- انتخاب بهترین مدل برای کاربرد عملی
- ارائه گزارش کامل و جامع از نتایج

---

## 📊 مشخصات داده‌ها

### منابع داده‌ها

داده‌ها از [PhishDataset](https://github.com/ESDAUNG/PhishDataset)، منتشرشده همراه مقالهٔ [Segmentation-based Phishing URL Detection](https://doi.org/10.1145/3486622.3493983)، تهیه شده‌اند. برچسب `0` یعنی URL سالم و برچسب `1` یعنی URL فیشینگ.

| فایل                    | ترکیب نمونه‌ها                        | کاربرد                                                                          |
| --------------------------- | -------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `data_imbal - 55000.xlsx` | ۵۰٬۰۰۰ سالم و ۵٬۰۰۰ فیشینگ   | آموزش و آزمون اصلی؛ تقسیم طبقه‌بندی‌شدهٔ ۸۰/۲۰ |
| `data_bal - 20000.xlsx`   | ۱۰٬۰۰۰ سالم و ۱۰٬۰۰۰ فیشینگ | ارزیابی تکمیلی؛ در آموزش استفاده نشده است          |

مجموعهٔ آزمون اصلی شامل **۱۱٬۰۰۰ URL** (۱۰٬۰۰۰ سالم و ۱٬۰۰۰ فیشینگ) است. تا زمانی که هم‌پوشانی URLهای مجموعهٔ متوازن با داده‌های آموزشی بررسی نشده باشد، این ارزیابی را نباید آزمون مستقل تعمیم‌پذیری دانست.

**آماده‌سازی داده:** هر دو فایل Excel را از مخزن اصلی دانلود کنید و با نام اصلی در پوشهٔ `data/`، کنار `main.ipynb`، قرار دهید. برای جلوگیری از کامیت فایل‌های داده، الگوی `/data/*.xlsx` را در `.gitignore` بگذارید. فایل‌های دیتاست در این مخزن بازنشر نمی‌شوند.

### ویژگی‌های استخراج‌شده (۱۳ مورد)

```
1. url_length              - طول URL
2. hostname_length         - طول نام میزبان
3. path_length            - طول مسیر URL
4. count_dots             - تعداد نقاط
5. count_hyphens          - تعداد خط‌های فاصل
6. count_at               - تعداد علامت @
7. count_question         - تعداد علامت ?
8. count_equal            - تعداد علامت =
9. count_slash            - تعداد علامت /
10. count_digits          - تعداد رقم
11. is_https              - استفاده از HTTPS (Bool)
12. has_ip                - وجود آدرس IP (Bool)
13. suspicious_words_count - تعداد واژه‌های مشکوکِ متمایز از فهرست ازپیش‌تعریف‌شده
```

---

## 🔬 مدل‌های مورد آزمایش

### 1️⃣ مدل‌های سنتی

- **Logistic Regression**: رگرسیون لجستیک
- **Decision Tree**: درخت تصمیم
- **SVC (RBF)**: ماشین بردار پشتیبان - هسته RBF
- **SVC (Poly)**: ماشین بردار پشتیبان - هسته چندجمله‌ای
- **SVC (Sigmoid)**: ماشین بردار پشتیبان - هسته سیگموئید

### 2️⃣ شبکه‌های عصبی

- **NN 1**: یک لایهٔ پنهان Sigmoid + بهینه‌ساز Adam
- **NN 2**: سه لایهٔ پنهان Sigmoid + بهینه‌ساز RMSprop
- **NN 3**: سه لایهٔ پنهان ReLU و خروجی Sigmoid + بهینه‌ساز Adam ⭐ **بالاترین F1 و ROC-AUC در جدول**

---

## 📈 نتایج و مقایسه

### مقایسه کلی مدل‌ها

نتایج روی مجموعهٔ آزمون نامتوازن گزارش شده‌اند. آستانهٔ شبکه‌های عصبی در این جدول `0.50` است. Precision، Recall و F1 مربوط به کلاس فیشینگ‌اند.

| مدل                      | Accuracy         | Precision        | Recall           | F1-Score         | ROC-AUC          |
| --------------------------- | ---------------- | ---------------- | ---------------- | ---------------- | ---------------- |
| Logistic Regression         | 0.9141           | 0.5183           | 0.7790           | 0.6225           | 0.9092           |
| Decision Tree               | 0.9428           | 0.6646           | 0.7490           | 0.7043           | 0.8552           |
| SVC (RBF)                   | 0.9249           | 0.5538           | 0.8950           | 0.6843           | 0.9535           |
| SVC (Poly)                  | 0.9319           | 0.5906           | 0.8180           | 0.6860           | 0.9384           |
| SVC (Sigmoid)               | 0.7068           | 0.1936           | 0.7030           | 0.3036           | 0.7515           |
| NN 1 (1-layer)              | 0.9583           | 0.8592           | 0.6470           | 0.7382           | 0.9560           |
| NN 2 (3-layer)              | 0.9590           | 0.8685           | 0.6470           | 0.7415           | 0.9569           |
| **NN 3 (3-layer)** ⭐ | **0.9635** | **0.8300** | **0.7520** | **0.7891** | **0.9641** |

### نتایج نهایی NN 3 وزن‌دار (با آستانهٔ 0.85)

این نسخه جداگانه با وزن‌دهی کلاس‌ها آموزش داده شده است. نوت‌بوک چند آستانه را روی دادهٔ اعتبارسنجی مقایسه می‌کند و گزارش نهایی را با آستانهٔ ثابت `0.85` ارائه می‌دهد.

```
              Precision    Recall   F1-Score   Support
Legitimate        0.9809    0.9754    0.9781     10000
Phishing          0.7670    0.8100    0.7879      1000
Accuracy                              0.9604     11000
Macro Avg         0.8740    0.8927    0.8830     11000
Weighted Avg      0.9615    0.9604    0.9608     11000
```

---

## 🚀 نصب و راه‌اندازی

### پیش‌نیازها

- Python 3.11
- pip

### نصب وابستگی‌ها

```bash
python -m pip install -r requirements.txt
```

### فایل requirements.txt

```txt
pandas==2.0.0
numpy==1.24.0
scikit-learn==1.3.0
tensorflow==2.13.0
keras==2.13.1
matplotlib==3.7.0
seaborn==0.12.0
jupyter==1.0.0
openpyxl
joblib
```

---

## 💻 نحوه استفاده

### 1. اجرای Notebook

```bash
# باز کردن Jupyter Notebook
jupyter notebook main.ipynb
```

### 2. پیش‌بینی روی URL جدید

پس از اجرای سلول‌های آموزش، مدل و اسکیلر در `best_model_nn3.h5` و `scaler.joblib` ذخیره می‌شوند. برای آزمایش، در همان نوت‌بوک و پس از اجرای سلول تعریف `extract_features`، URLهای دلخواه را وارد کنید:

```python
import joblib
import pandas as pd
from tensorflow.keras.models import load_model

sample_urls = ["https://example.com/"]
X_new = pd.DataFrame([extract_features(url) for url in sample_urls])

scaler = joblib.load("scaler.joblib")
model = load_model("best_model_nn3.h5")
scores = model.predict(scaler.transform(X_new), verbose=0).ravel()

for url, score in zip(sample_urls, scores):
    label = "فیشینگ ⚠️" if score >= 0.85 else "سالم ✓"
    print(f"{label} (امتیاز مدل: {score:.2%}) → {url}")
```

---

## 📁 ساختار پروژه

```
phishing-detection/
│
├── main.ipynb                 # Notebook اصلی با کد کامل
├── README.md                  # این فایل
├── requirements.txt           # وابستگی‌های پروژه
│
├── data/                      # فایل‌ها جداگانه دانلود می‌شوند
│   ├── data_bal - 20000.xlsx
│   └── data_imbal - 55000.xlsx
│
│
├── image/                     # نمودارها و عکس‌ها
│   └── readme/
│       ├── 1797275701656.png
│       ├── 1797275713505.png
│       ├── 1797275729533.png
│       └── 1797275754813.png
│
└── reports/                   # گزارش‌ها
    └── final_report.pdf
```

---

## 🔍 معیارهای ارزیابی

### 1. **Accuracy (دقت)**

نسبت پیش‌بینی‌های صحیح به کل پیش‌بینی‌ها

```
Accuracy = (TP + TN) / (TP + TN + FP + FN)
```

### 2. **Precision (دقت مثبت)**

نسبت پیش‌بینی‌های مثبت صحیح

```
Precision = TP / (TP + FP)
```

### 3. **Recall (بازخوانی)**

توانایی یافتن کلاس مثبت

```
Recall = TP / (TP + FN)
```

### 4. **F1-Score**

میانگین هماهنگ Precision و Recall

```
F1 = 2 * (Precision * Recall) / (Precision + Recall)
```

### 5. **ROC-AUC**

منحنی مشخصه عملیات و مساحت زیر آن

---

## 🎯 نتایج کلیدی

✅ **موارد موفق:**

- نسخهٔ وزن‌دار NN 3 روی مجموعهٔ آزمون نامتوازن، Accuracy برابر با ۹۶٫۰۴٪ داشت.
- Recall کلاس مثبت (فیشینگ) برابر با ۸۱٪ بود.
- از URLهای واقعاً سالم، ۹۷٫۵۴٪ درست به‌عنوان سالم شناسایی شدند.

⚠️ **نکات برای بهبود:**

- Precision برای کلاس فیشینگ می‌تواند بهتر شود
- نیاز به تست بیشتر روی داده‌های واقعی
- می‌توان از Ensemble Methods استفاده کرد

---

## 📊 نمودارهای اصلی

### ماتریس همبستگی فیچرها

![1797283943136](image/readme/1797283943136.png)

### مقایسه منحنی‌های ROC

![1797283959665](image/readme/1797283959665.png)

### ماتریس سردرگمی (NN 3)

![1797283971307](image/readme/1797283971307.png)

### منحنی Precision-Recall

![1797283983967](image/readme/1797283983967.png)

---

## 🏆 بهترین مدل

### مدل انتخاب شده: **Neural Network 3 با وزن‌دهی کلاس‌ها**

**ویژگی‌های مدل:**

- سه لایهٔ پنهان ReLU با ۶۴، ۳۲ و ۱۶ واحد و یک لایهٔ خروجی Sigmoid
- بهینه‌ساز: Adam با نرخ یادگیری `0.001`
- وزن کلاس‌ها: محاسبه‌شده با `compute_class_weight` در حالت `balanced`
- آستانهٔ نهایی: `0.85`

**تعریف معماری:**

```python
from tensorflow.keras import Sequential
from tensorflow.keras.layers import Dense
from tensorflow.keras.optimizers import Adam

model = Sequential([
    Dense(64, activation='relu', input_shape=(13,)),
    Dense(32, activation='relu'),
    Dense(16, activation='relu'),
    Dense(1, activation='sigmoid')
])

model.compile(
    optimizer=Adam(learning_rate=0.001),
    loss='binary_crossentropy',
    metrics=['accuracy']
)
```

---

## 📚 منابع و مراجع

1. **مخزن داده‌ها**: [PhishDataset on GitHub](https://github.com/ESDAUNG/PhishDataset)
2. **Scikit-learn Documentation**: https://scikit-learn.org/
3. **TensorFlow/Keras Documentation**: https://tensorflow.org/
4. **مقالهٔ همراه دیتاست**: [Segmentation-based Phishing URL Detection](https://doi.org/10.1145/3486622.3493983)

---

## 👨‍💻 نویسنده و مشارکت‌کنندگان

- **نویسنده اصلی**: محمدرضا داوری
- **تاریخ ایجاد**: 23 آذر 1405

### مشارکت در پروژه

اگر می‌خواهید در این پروژه مشارکت کنید:

1. این مخزن را Fork کنید
2. یک Branch جدید بسازید (`git checkout -b feature/بهبود`)
3. تغییرات خود را Commit کنید (`git commit -m 'توضیح تغییرات'`)
4. Push کنید (`git push origin feature/بهبود`)
5. یک Pull Request بسازید

---

## 📄 لایسنس

کد پروژه تحت مجوز **MIT** منتشر شده است. برای جزئیات، [LICENSE](LICENSE) را ببینید. این مجوز شامل دیتاست شخص ثالث نمی‌شود.

---

## ⚠️ سلب مسئولیت

این پروژه برای اهداف آموزشی و پژوهشی توسعه داده شده است. خروجی مدل نباید تنها مبنای تصمیم امنیتی باشد.

---

## 📧 تماس و پشتیبانی

- **ایمیل**: mdavari1471@gmail.com
- **GitHub Issues**: برای گزارش مشکلات
- **Discussions**: برای بحث و سؤالات

---

## 🔄 نسخه‌های مختلف

| نسخه                             | تاریخ     | توضیحات                 |
| ------------------------------------ | -------------- | ------------------------------ |
| v1.0                                 | 23 آذر 1405 | نسخه اولیه - 8 مدل |
| v1.1 (در راه)                   | -              | Ensemble Methods               |
| v2.0 (برنامه‌ریزی شده) | -              | Deep Learning بهتر + API   |

---

**آخرین بروزرسانی**: 23 آذر 1405
