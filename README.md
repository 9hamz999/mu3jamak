# Mu3jamak (معجمك) - Arabic Morphological Analyzer & Dictionary Search

https://mu3jamak.com/


> **A High-Performance, Logic-Dense Engine for Arabic Linguistics**

Mu3jamak is an advanced Arabic morphological analyzer that deconstructs complex Arabic words into their original roots and weights. It combines deep linguistic rule-based logic with a massive lexical database to provide highly accurate results in milliseconds.

---

## 🌍 Language Options / خيارات اللغة
- [English Documentation](#english-preview)
- [التوثيق باللغة العربية](#التوثيق-بالعربية)

---

## التوثيق بالعربية

### 🏮 نظرة عامة
"معجمك" هو محرك بحث صرفي ومعجمي متطور، صُمم للتعامل مع تعقيدات اللغة العربية. يقوم المحرك بتحليل الكلمة وتجريدها من الزوائد للوصول إلى الجذر، ثم التحقق من صحة هذا الجذر في قاعدة بيانات معجمية ضخمة تضم أمهات كتب اللغة.

### ⚙️ الإحصائيات الفنية للقوة
- **الأوزان الصرفية**: 723 وزناً صرفياً دقيقاً.
- **العائلات الصرفية**: 32 عائلة (ثلاثي مجرد، مزيد، رباعي، إلخ).
- **المدخلات المعجمية**: أكثر من 207,000 مدخل معجمي.
- **المعاجم المدعومة**: 40 معجماً عربياً أصيلاً (لسان العرب، القاموس المحيط، إلخ).
- **زمن الاستجابة**: أقل من 50 مللي ثانية للبحث في جميع المعاجم.

### 🧠 منطق المعالجة (رحلة الكلمة)
تمر الكلمة عبر "محرك معجمك" بسلسلة من العمليات المعقدة:
1. **تجريد الزوائد الخارجية**: فصل الـ التعريف، ياء النسب، والضمائر المتصلة.
2. **التحليل البنيوي**: تحديد الحروف الأصلية ومواقع الشدة والحركات.
3. **مطابقة الأوزان**: فحص الكلمة مقابل 723 من قوالب الأوزان الصرفية.
4. **معالجة الإبدال**: التعرف على الحروف المبدلة (مثل الطاء المبدلة من تاء في "اتصل").
5. **فض الاشتباك (Tie-breaking)**: استخدام الذكاء اللغوي للتفريق بين الأوزان المتشابهة.
6. **التحقق المعجمي**: مطابقة الجذور المحتملة مع قاعدة بيانات SQLite لترجيح الجذر الأصح بناءً على التكرار والسياق المعجمي.

### 📊 مخطط بنية النظام
```mermaid
graph TD
    A[واجهة المستخدم - HTML/JS] --> B[خادم المسارات - Express API]
    B --> C[محرك الصرف - Morphology Engine]
    C --> D{مطابقة 723 وزناً}
    D --> E[معالجة الإبدال والعلّة]
    E --> F[سجل العمليات - Logs]
    C --> G[خدمة المعاجم - Dictionary Service]
    G --> H[(قاعدة بيانات SQLite - 207K مدخل)]
    H --> G
    G --> C
    C --> B
    B --> A
```

---

<a name="english-preview"></a>
## English Documentation

### 🚀 Overview
Mu3jamak is a state-of-the-art morphological analysis tool built to handle the structural complexities of the Arabic language. It deconstructs words to their semantic core (Root) using a hybrid approach of rigorous linguistic rules and massive lexical verification.

### 🛠 Technical Prowess
- **Morphological Weights (Awzan)**: 723 precise patterns.
- **Morphological Families**: 32 (Triliteral, Quadriliteral, Augmented, etc.).
- **Lexical Entries**: 207,010+ entries.
- **Integrated Dictionaries**: 40 classical and modern Arabic dictionaries.
- **Performance**: Sub-50ms lookup across the entire dataset.

### 🧪 The Analysis Lifecycle
Every word undergoes a rigorous multi-stage transformation:
- **Affix Stripping**: Intelligent handling of "Al-", Nisba suffixes, and attached pronouns.
- **Ibdal Detection**: Specialized logic for phonological substitutions (e.g., detecting root `w-s-l` from its inflected form `ittasala`).
- **Scoring & Heuristics**: Fine-grained scoring based on vowel patterns, shadda position, and radical validity.
- **Dictionary Tie-breaking**: When multiple roots are possible, the engine cross-references the SQLite database to rank the most probable root based on lexical frequency.

### 🏗 Architecture
```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API
    participant Engine
    participant DB
    
    User->>Frontend: Enters "اتصل"
    Frontend->>API: POST /api/analyze
    API->>Engine: Run Internal Rules
    Engine->>Engine: Handle Ibdal (T -> W)
    Engine->>DB: Verify [وصل, تضل, صلل]
    DB-->>Engine: Frequency [وصل: High, Others: 0]
    Engine-->>API: Result {Root: وصل, Weight: افْتَعَلَ}
    API-->>Frontend: JSON + Processing Logs
    Frontend-->>User: Display Analysis + Definitions
```

### 📦 Installation & Setup
1. **Clone the repo**: `git clone...`
2. **Install dependencies**: `npm install`
3. **Start the server**: `node backend/server.js`
4. **Access**: Open `index.html` in your browser.

---

### 📝 Processing Logs Feature
One of the unique features realized in this project is the **"Processing Steps" (سجل العمليات)** accordion. It provides full transparency into the engine's internal decisions, allowing linguists and developers to trace the morphological journey of any given word.

---
*Created with ❤️ for Arabic Linguistics.*

