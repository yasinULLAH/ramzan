# رمضان ٹریکر - مکمل آڈٹ رپورٹ (Ramadan Tracker - Complete Audit Report)

## 1. Module Name: Main Dashboard (رمضان ٹریکر ڈیش بورڈ)

**URL Parameter:** `index.html` (Default State)
**Screenshots:**
![Main Dashboard](dashboard_view.png)

### Feature Breakdown (Urdu):

#### **ہیڈر سیکشن (Header Section)**

- **ان پٹ فیلڈ (Input Field - Name):** `userName`
  - **کام:** صارف کا نام درج کرنے کے لیے۔ یہ ڈیٹا مقامی ڈیٹا بیس (IndexedDB) میں محفوظ ہوتا ہے۔
- **ان پٹ فیلڈ (Input Field - Parentage):** `userParentage`
  - **کام:** صارف کی ولدیت درج کرنے کے لیے۔

#### **کنٹرول بٹن (Control Buttons)**

- **بٹن (Button):** `بیک اپ (Save)` (Green)
  - **فنکشن:** `app.backupData()`
  - **کام:** صارف کے موجودہ ریکارڈ کی JSON فائل ڈاؤن لوڈ کرتا ہے۔
- **بٹن (Button):** `تصویر بنائیں (Export)` (Purple)
  - **فنکشن:** `app.exportToImage()`
  - **کام:** موجودہ ڈیش بورڈ کی ہائی ریزولیوشن تصویر (PNG) بنا کر ڈاؤن لوڈ کرتا ہے۔
- **بٹن (Button):** `بحال کریں (Restore)` (Blue)
  - **فنکشن:** `document.getElementById('fileInput').click()`
  - **کام:** فائل سلیکشن ڈائیلاگ کھولتا ہے تاکہ پرانا بیک اپ (JSON) اپ لوڈ کیا جا سکے۔
- **بٹن (Button):** `ری سیٹ (Reset)` (Red)
  - **فنکشن:** `app.resetData()`
  - **کام:** تمام ریکارڈ اور چیک باکسز کو خالی کر دیتا ہے (تصدیق کے بعد)۔

#### **ڈیلی روٹین سیکشن (Daily Routine Table)**

- **چیک باکسز (Checkboxes):** `d_{row}_{day}` (کل 390 چیک باکسز)
  - **کام:** 30 دنوں کے لیے 13 مختلف سوالات (جیسے نماز، روزہ، تلاوت) کی ٹریکنگ۔ ہر چیک باکس کا 1 نمبر ہے۔

#### **عشرہ ٹاسک سیکشن (Ashra Tasks Table)**

- **چیک باکسز (Checkboxes):** `a_{row}_{ashra}` (کل 15 چیک باکسز)
  - **کام:** تینوں عشروں کے لیے 5 مخصوص اعمال (جیسے افطار کرانا، صدقہ)۔ ہر چیک باکس کا 1 نمبر ہے۔

#### **اہم کام سیکشن (Important Tasks)**

- **چیک باکس (Checkbox):** `quran_complete`
  - **تیسٹ:** "میں نے رمضان المبارک میں ایک مرتبہ قرآن پاک مکمل کیا؟" (5 نمبر)
- **چیک باکس (Checkbox):** `masail_learned`
  - **تیسٹ:** "میں نے مسائل ، غسل ، وضو ، نماز اور دعائیں سیکھیں؟" (5 نمبر)
- **چیک باکس (Checkbox):** `zakat_paid`
  - **تیسٹ:** "میں نے زکوٰۃ اور صدقۃ الفطر ادا کیا؟" (5 نمبر)
- **چیک باکس (Checkbox):** `itikaf_done`
  - **تیسٹ:** "میں نے اعتکاف (سنت یا نفلی) کیا؟" (5 نمبر)

#### **طاق راتیں (Odd Nights)**

- **چیک باکسز (Checkboxes):** `odd_21`, `odd_23`, `odd_25`, `odd_27`, `odd_29`
  - **کام:** آخری عشرے کی طاق راتوں میں عبادت کی توثیق۔ (ہر ایک کے 5 نمبر)

#### **رمضان کا خلاصہ (Ramadan Summary)**

- **چیک باکس (Checkbox):** `full_taraweeh` (مکمل تراویح)
- **چیک باکس (Checkbox):** `full_fasts` (مکمل روزے)
- **چیک باکس (Checkbox):** `full_quran_heard` (قرآن سننا)
- **چیک باکس (Checkbox):** `self_control` (آنکھ، کان، زبان کی حفاظت)
- **چیک باکس (Checkbox):** `ummah_dua` (امت کے لیے دعا)
  - **کام:** رمضان کے اختتامی سوالات۔ (ہر ایک کے 5 نمبر)

---

## 2. Module Name: Celebration Modal (کامیابی کا پیغام)

**URL Parameter:** N/A (Triggered via JS Logic: Score >= 428)
**Screenshots:**
![Celebration Modal](modal_view.png)

### Feature Breakdown (Urdu):

#### **موڈل ڈسپلے (Modal Display)**

- **کنٹینر:** `celebrationModal`
  - **کام:** جب صارف کا اسکور 90% (428 نمبر) سے زیادہ ہو جائے تو یہ اسکرین ظاہر ہوتی ہے۔
- **ٹیکسٹ:** "ماشاءاللہ! !You have achieved >90% Score"
- **ہدایت:** "Please perform 2 Rakat Salat-ul-Shukr" (شکرانے کے نوافل ادا کریں)۔

#### **ایکشن بٹن (Action Buttons)**

- **بٹن (Button):** `Close (x)` (Top Right)
  - **کام:** موڈل کو بند کرتا ہے۔
- **بٹن (Button):** `سبحان اللہ & جزاک اللہ` (Green Action Button)
  - **فنکشن:** موڈل کو بند کرتا ہے۔
  - **بصری اثر:** اسکرین پر "Confetti" (رنگ برنگی بارش) کا اینیمیشن چلتا ہے۔

---

**تصدیق:** یہ رپورٹ `index.html` فائل کے مکمل کوڈ تجزیے اور لائیو براؤزر کرالنگ (Browsing functionality) کی بنیاد پر تیار کی گئی ہے۔ تمام فیچرز اور بٹن فعال پائے گئے۔


---

## 🤲 Dua for Acceptance | دعائے قبولیت و التجا

> **وَإِذْ يَرْفَعُ إِبْرَاهِيمُ الْقَوَاعِدَ مِنَ الْبَيْتِ وَإِسْمَاعِيلُ رَبَّنَا تَقَبَّلْ مِنَّا ۖ إِنَّكَ أَنتَ السَّمِيعُ الْعَلِيمُ**
>
> *"Wa idh yarfa'u Ibrāhīmu al-qawā'ida mina al-bayti wa Ismā'īl, Rabbanā taqabbal minnā innaka anta as-Samī'u al-'Alīm."*
>
> **English Translation:** "And [mention] when Ibrāhīm was raising the foundations of the House and Ismā'īl, [saying], 'Our Lord, accept [this] from us. Indeed, You are the Hearing, the Knowing.'" — **Surah Al-Baqarah 2:127**
>
> **اردو ترجمہ:** "اور (وہ وقت بھی یاد کرو) جب ابراہیم (علیہ السلام) اور اسماعیل (علیہ السلام) بیت اللہ کی بنیادیں اٹھا رہے تھے (اور دعا مانگ رہے تھے کہ) **اے ہمارے رب! ہم سے (یہ خدمت) قبول فرما لے، بے شک تو ہی خوب سننے والا، خوب جاننے والا ہے۔**" — **سورۃ البقرۃ ۲:۱۲۷**

**عاجزانہ التجا و دعا (Urdu):**

یا اللہ! یا ارحم الراحمین! یا اکرم الاکرمین! اے ہمارے خالق و مالک، اے بے سہاروں کے سہارے اور اے ٹوٹے دلوں کے ملجا و ماویٰ!

ہم نہایت عاجزی، انکساری، شرمندگی اور شکستہ دلی کے ساتھ تیرے درِ اقدس پر ہاتھ پھیلائے کھڑے ہیں۔ ہماری کوئی اوقات نہیں، ہماری کوئی حیثیت نہیں، نہ ہمارا علم تیرے لائق ہے اور نہ ہماری یہ ٹوٹی پھوٹی محنت تیری عظمت کے شایانِ شان ہے — اگر تیرا فضل و کرم شاملِ حال نہ ہو تو ہم کچھ بھی نہیں۔ یا اللہ! جیسے تو نے سیدنا ابراہیم اور سیدنا اسماعیل علیہما السلام کی اس دعا کو شرفِ قبولیت بخشا تھا، آج اسی سنتِ ابراہیمی کے صدقے، اپنے پیارے حبیب حضرت محمد مصطفیٰ ﷺ کے طفیل، اپنی بے پایاں رحمت سے ہماری اس ناچیز سی کوشش، اس پروجیکٹ اور اس ادنیٰ سی خدمت کو اپنی بارگاہِ عالیہ میں شرفِ قبولیت عطا فرما۔

یا اللہ! اس کام کو ہم سے **قبولِ عامہ، قبولِ تامہ اور قبولِ دائمہ** عطا فرما۔ اسے ہر قسم کے ریا، دکھاوے، عُجب، تکبر، فخر اور نفسانی آمیزش سے پاک رکھ، اور اسے صرف اور صرف اپنی خالص رضا کے لیے خالص بنا دے۔ یا اللہ! ہم سے اس کام کے دوران جو بھی کوتاہیاں، غلطیاں، لغزشیں اور کمی رہ گئی ہوں، تو اپنے عفو و درگزر سے انہیں معاف فرما اور اپنی قدرتِ کاملہ سے انہیں خیر اور نفع سے بدل دے۔

یا اللہ! اس کاوش کو قیامت تک آنے والی پوری امتِ مسلمہ کے لیے علمِ نافع، ہدایت، خیر اور برکت کا ذریعہ بنا دے۔ اسے ہمارے لیے، ہمارے والدین کے لیے، ہمارے اساتذہ، مشائخ، اہلِ خانہ، احباب اور ہر اس شخص کے لیے جس نے اس کام میں ذرہ برابر بھی حصہ لیا یا اس سے فائدہ اٹھایا، **صدقۂ جاریہ، ذخیرۂ آخرت، نجات کا سبب اور تیری رضا و جنت الفردوس میں بلندیِ درجات کا ذریعہ** بنا دے۔ یا اللہ! اس کی وجہ سے ہمیں کبھی مایوسی، تکلیف یا رسوائی نہ دکھا، بلکہ اس کے نور کو دنیا کے کونے کونے تک پہنچا دے اور مرنے کے بعد بھی ہماری قبروں میں اس کی ٹھنڈک اور روشنی پہنچاتا رہ۔

یا اللہ! ہمارے دلوں کو توڑ دے مگر اپنی یاد اور محبت سے جوڑ دے، ہمارے ہاتھوں سے صرف وہی کام لے جو تجھے پسند ہو، اور ہمارا خاتمہ ایمان، عافیت اور تیری مکمل رضا پر فرما۔ یا اللہ! تو ہی سننے والا ہے، تو ہی جاننے والا ہے، تیرے سوا ہمارا کوئی نہیں — پس تو اسے قبول فرما لے، قبول فرما لے، قبول فرما لے!

**آمِین، ثم آمِین، یا رب العالمین، برحمتک یا ارحم الراحمین۔**

**Heartfelt Arabic Supplication:**

*اللَّهُمَّ إِنَّا نَسْأَلُكَ بِذِلَّتِنَا وَعَجْزِنَا وَافْتِقَارِنَا إِلَيْكَ، وَبِاسْمِكَ الْأَعْظَمِ وَرَحْمَتِكَ الَّتِي وَسِعَتْ كُلَّ شَيْءٍ، أَنْ تَتَقَبَّلَ مِنَّا هَذَا الْعَمَلَ الْيَسِيرَ قَبُولًا عَامًّا تَامًّا دَائِمًا خَالِصًا لِوَجْهِكَ الْكَرِيمِ. اللَّهُمَّ اجْعَلْهُ عِلْمًا نَافِعًا، وَصَدَقَةً جَارِيَةً، وَذُخْرًا لَنَا وَلِوَالِدَيْنَا وَلِمَشَايِخِنَا وَلِلْمُسْلِمِينَ أَجْمَعِينَ يَوْمَ لَا يَنْفَعُ مَالٌ وَلَا بَنُونَ إِلَّا مَنْ أَتَى اللَّهَ بِقَلْبٍ سَلِيمٍ. اللَّهُمَّ طَهِّرْ نِيَّاتِنَا مِنَ الرِّيَاءِ وَالْعُجْبِ وَالسُّمْعَةِ، وَاغْفِرْ تَقْصِيرَنَا وَزَلَّاتِنَا، وَانْفَعْ بِهِ عِبَادَكَ إِلَى يَوْمِ الدِّينِ، إِنَّكَ أَنْتَ السَّمِيعُ الْعَلِيمُ. آمِينَ يَا رَبَّ الْعَالَمِينَ.*

**Humble English Dua:**

*O Allah, Most Merciful of all who show mercy, we stand before You in utter humility, helplessness, and need — fully aware that our knowledge is small, our effort is imperfect, and we have nothing worthy of Your Majesty except Your boundless grace. Just as You accepted the supplication of Prophet Ibrahim and Prophet Ismail (peace be upon them), we beg You, for the sake of Your beloved Messenger ﷺ and Your infinite mercy, to accept this humble work from us with **complete, universal, and everlasting acceptance (Qabool-e-Aama, Taama, and Daima)**.*

*Purify our intentions from every trace of showing off, pride, or self-admiration, and make it purely for Your noble Countenance. Forgive every shortcoming, mistake, and oversight in it. Make it beneficial knowledge, a source of guidance for the Ummah until the Day of Judgment, and an enduring charity (Sadaqah Jariyah), a treasure for the Hereafter, and a means of forgiveness and elevation for us, our parents, our teachers, our elders, our families, and everyone who contributed to or benefited from it. Indeed, You alone are the All-Hearing, the All-Knowing. **Ameen, thumma Ameen, Ya Rabbal Alameen.***
