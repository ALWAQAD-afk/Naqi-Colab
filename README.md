| الإصدار | فتح في Google Colab | الوصف |
| :--- | :---: | :--- |
| **الإصدار 1 (المستقر — `main`)** | [![Open In Colab (v1)](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ALWAQAD-afk/Naqi-Colab/blob/main/NaqiHalalVideoFilter_Colab.ipynb) | النسخة الأساسية المستقرة |
| **الإصدار 2 (المحسّن — `v2`)** | [![Open In Colab (v2)](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ALWAQAD-afk/Naqi-Colab/blob/v2/NaqiHalalVideoFilter_Colab.ipynb) | أسرع (ROI Blur + `h264_nvenc` + FP16) مع أشرطة تقدم `tqdm` ومعاينة مدمجة |
| **الإصدار 3 (فائق السرعة — `v3`)** | [![Open In Colab (v3)](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ALWAQAD-afk/Naqi-Colab/blob/v3/NaqiHalalVideoFilter_Colab.ipynb) | أقصى سرعة: اختيار دقة التنزيل + بوابة `YAMNet` + `Batched FP16 htdemucs` + تمويه `Downscale-Blur` و `cv2.copyTo` بخيوط متوازية |

# نقي (Naqi-Colab) — تشغيل فلتر «نقي» سحابيًا على Google Colab

هذا المشروع يوفر دفتر **Google Colab** مستقلًا لتشغيل خط أنابيب فلتر الفيديو [NaqiHalalVideoFilter](https://github.com/haithamassoli/NaqiHalalVideoFilter) بالكامل على بطاقة **T4 GPU** مجانية دون الحاجة إلى خادم خارجي أو تطبيق أندرويد.

## المزايا
- **فصل الصوت وإزالة الموسيقى:** باستخدام `htdemucs` (مع خيار الإبقاء على المؤثرات الصوتية أو تخطي فصل الصوت).
- **التحليل البصري:**
  - **وضع الوجه فقط (`face`):** تتبع الوجوه (`det_10g.onnx`) وتصنيف الجنس (`genderage.onnx`) مباشرة.
  - **وضع الجسم (`body` / `precise_body`):** كشف وتجزئة الأجسام (`yolo11n-seg.onnx`) وبوابة المحتوى غير اللائق (`nsfw_mnv2_140_int8.onnx`).
  - **وضع الإطار الكامل (`full_frame`):** حجب الشاشة بالكامل.
- **المعالجة النهائية (Rendering):** تطبيق التمويه (Blur) أو التغطية اللونية الصلبة ودمج الصوت النظيف عبر `ffmpeg` مع خيار التنزيل المباشر أو الحفظ في Google Drive.

---

# Naqi-Colab — Cloud Runner for Naqi Halal Video Filter

A standalone **Google Colab** notebook to run the [NaqiHalalVideoFilter](https://github.com/haithamassoli/NaqiHalalVideoFilter) pipeline on a free **T4 GPU** without an external server or Android app.

- **Audio separation:** `htdemucs` (vocals only, vocals + SFX, or original audio).
- **Visual analysis:** Face-only mode (`det_10g.onnx` + `genderage.onnx`), Body / Precise Body mode (`yolo11n-seg.onnx` + `nsfw_mnv2_140_int8.onnx`), or Full-Frame mode.
- **Rendering:** Gaussian blur or solid color overlay muxed with clean audio via `ffmpeg`.

## الترخيص / License
هذا المشروع مرخص بموجب رخصة **GPL-3.0** — راجع ملف [LICENSE](LICENSE) لمزيد من التفاصيل.
This project is licensed under the **GPL-3.0** License — see [LICENSE](LICENSE) for details.
