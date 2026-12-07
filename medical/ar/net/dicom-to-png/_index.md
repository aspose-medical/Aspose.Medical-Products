---
title: تحويل DICOM إلى PNG في C# .NET | Aspose.Medical
weight: 11000
description: تحويل DICOM إلى PNG في C#. ملفات PNG غير فاقدة للبيانات للإطار المُصيَّر، بتدرج الرمادي أو بالألوان، مع نافذة CT الخاصة بك، وتفعيل أو إيقاف التراكبات، وملف واحد لكل إطار في الصور متعددة الإطارات.
aliases:
  - /ar/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="تحويل DICOM إلى PNG في .NET C#" h2="احفظ إطارات DICOM كملفات PNG غير فاقدة للبيانات باستدعاء واحد. يتحول الإطار ذو التدرج الرمادي إلى ملف PNG بتدرج الرمادي، وتكتب المكتبة الملف دون الحاجة إلى أي مكتبة تصوير أخرى." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="تحويل DICOM إلى PNG باستدعاء واحد">}}

<p>تقوم مكتبة <strong>Aspose.Medical for .NET</strong> بتصيير إطار DICOM وكتابته كملف PNG باستخدام أسلوب واحد، <code>DicomFile.SaveImage</code>. يُعد مُرمِّز PNG جزءًا من المكتبة منذ الإصدار 26.11، لذا لا يتطلب التحويل وجود <code>System.Drawing</code> أو SkiaSharp أو ImageSharp.</p>

<div class="codeblock" id="code">
 <h3>تحويل ملف DICOM إلى PNG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>صيغة PNG غير فاقدة للبيانات، لذا يحتفظ الملف بالضبط بوحدات البكسل التي أنتجها المُصيِّر: دون تشوهات الكتل حول البنى الدقيقة، ومع نص تراكب حاد وحواف نظيفة لتحليل الصور. يُكتب الإطار الخالي من الألوان كملف PNG بتدرج الرمادي بعمق 8 بت، بينما يُكتب الإطار الملون، مثل التصوير بالموجات فوق الصوتية دوبلر الملون أو الصورة الفوتوغرافية، كملف PNG بصيغة RGB بعمق 8 بت.</p>

<p>يفك المُصيِّر ترميز بيانات البكسل لأي صيغة نقل (transfer syntax) تدعمها المكتبة، ويطبق Modality LUT والنافذة، ويعالج التفسير الفوتومتري ويرسم التراكبات. توضح الأقسام أدناه كيفية التحكم في كل خطوة من هذه الخطوات.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="تصيير نوافذ CT إلى PNG">}}

<p>تحدد النافذة نطاق القيم التي تصبح مرئية. تعطي شريحة CT واحدة صورًا مختلفة تمامًا باستخدام نافذة الأنسجة الرخوة، ونافذة الرئة، ونافذة العظام، ويقوم <code>RenderOptions.Window</code> بتعيين النافذة لكل ملف تحفظه:</p>

<div class="codeblock" id="code">
 <h3>حفظ شريحة CT واحدة بصيغة PNG بثلاث نوافذ - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>إعدادات النوافذ التي توفرها برامج الأشعة عادةً لفحوصات CT:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>النسيج</th>
<th>مركز النافذة</th>
<th>عرض النافذة</th>
</tr>
</thead>
<tbody>
<tr><td>الأنسجة الرخوة</td><td>40</td><td>400</td></tr>
<tr><td>الرئة</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>العظام</td><td>400</td><td>1800</td></tr>
<tr><td>الدماغ</td><td>40</td><td>80</td></tr>
<tr><td>الكبد</td><td>60</td><td>150</td></tr>
<tr><td>المنصف</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>تُطبَّق النافذة بعد Modality LUT، لذا فإن المركز والعرض يكونان بوحدات سمة Window Center الخاصة بالملف. يحدد الوسيط الثالث لـ <code>VoiWindow</code> دالة معيار DICOM: <code>VoiLutFunction.Linear</code> (الافتراضي)، أو <code>LinearExact</code> أو <code>Sigmoid</code>. تغيّر النافذة الصور ذات التدرج الرمادي فقط.</p>

<p>يمكن للملف تخزين عدة نوافذ خاصة به. يختار <code>WindowIndex</code> إحداها حسب موضعها:</p>

<div class="codeblock" id="code">
 <h3>استخدام النافذة الثانية المخزنة في ملف DICOM - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>يرمي التصيير استثناء <code>MedicalApiException</code> عندما لا يخزن الملف أي نافذة في ذلك الفهرس. بدون هذه الخيارات، يستخدم المُصيِّر VOI LUT أو النافذة الأولى في الملف. وعندما لا يخزن الملف أيًا منهما، يتم تصيير الصورة التي تحتوي على أكثر من 8 بت مخزنة من أصغر قيمة إلى أكبر قيمة في الإطار.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="إظهار أو إخفاء تراكبات DICOM">}}

<p>تحمل مستويات التراكب التعليقات التوضيحية والقياسات ومناطق الاهتمام. يرسمها المُصيِّر باللون الأبيض افتراضيًا. يمكنك إخفاؤها لتحليل الصور، أو اختيار لون يبرز بوضوح على الصورة:</p>

<div class="codeblock" id="code">
 <h3>تحويل DICOM إلى PNG مع التراكبات وبدونها - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Pixels;

DicomFile dicomFile = DicomFile.Open("xray_with_overlays.dcm");

// A clean image without overlays
dicomFile.SaveImage("clean.png", options: new RenderOptions { ShowOverlays = false });

// Overlays in yellow: red 255, green 255, blue 0
dicomFile.SaveImage("annotated.png", options: new RenderOptions { OverlayColor = new Bgra32(255, 255, 0) });</code></pre>
</div>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="تحويل ملف DICOM متعدد الإطارات إلى ملفات PNG">}}

<p>يكتب <code>SaveImages</code> ملف PNG واحدًا لكل إطار. يأخذ الإصدار غير المتزامن رمز إلغاء (cancellation token)، وهو ما تحتاجه السلاسل الطويلة أو الخدمات:</p>

<div class="codeblock" id="code">
 <h3>حفظ كل إطار من ملف DICOM بصيغة PNG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

static async Task ExportFramesAsync(string dicomPath, string folder, CancellationToken cancellationToken)
{
    DicomFile dicomFile = await DicomFile.OpenAsync(dicomPath, cancellationToken: cancellationToken);

    Directory.CreateDirectory(folder);

    // 120 frames give frame-001.png to frame-120.png
    IReadOnlyList&lt;string&gt; files = await dicomFile.SaveImagesAsync(Path.Combine(folder, "frame.png"), cancellationToken: cancellationToken);

    Console.WriteLine($"{files.Count} PNG files written to {folder}");
}</code></pre>
</div>

<p>تُكتب الملفات إطارًا تلو الآخر. لتحويل إطار واحد، استدعِ <code>SaveImage</code> مع فهرسه الصفري: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="مستوى ضغط PNG ونوع اللون">}}

<p>مرّر <code>PngImageEncoder</code> لتغيير طريقة كتابة ملف PNG. تظل وحدات البكسل كما هي في كل مستوى ضغط؛ يختلف حجم الملف والوقت المستغرق فقط.</p>

<div class="codeblock" id="code">
 <h3>حفظ إطار DICOM بصيغة PNG مع إعدادات المُرمِّز - C#</h3>
 <pre><code class="cs">using System.IO.Compression;
using Aspose.Medical.Dicom;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mammogram.dcm");

PngImageEncoder encoder = new()
{
    // Optimal is the default; Fastest and NoCompression trade size for speed
    CompressionLevel = CompressionLevel.SmallestSize,

    // Always write RGB, also for a grayscale frame
    DetectGrayscale = false
};

dicomFile.SaveImage("mammogram.png", encoder: encoder);</code></pre>
</div>

<p>اترك <code>DetectGrayscale</code> على قيمته الافتراضية <code>true</code> للحصول على ملفات PNG أحادية القناة للإطارات ذات التدرج الرمادي. اضبطه على <code>false</code> عندما تتوقع الخطوة التالية في مسار المعالجة إدخال RGB لكل ملف.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="التصيير مرة واحدة، والحفظ بعدة صيغ">}}

<p>يقوم <code>SaveImage</code> بتصيير الإطار عند كل استدعاء. عندما تكون هناك حاجة إلى إطار واحد بعدة صيغ، صيّره مرة واحدة باستخدام <code>RenderImage</code> واحفظ الصورة بالعدد الذي تحتاجه:</p>

<div class="codeblock" id="code">
 <h3>حفظ إطار مُصيَّر واحد بصيغة PNG وJPG وJPEG XL - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Imaging;
using Aspose.Medical.Imaging.Codecs;
using Aspose.Medical.Imaging.Pixels;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame once
using PixelImage&lt;Bgra32&gt; image = dicomFile.RenderImage(0);

// Lossless PNG; the format is taken from the extension
image.Save("chest_xray.png");

// A small JPG preview of the same pixels
image.Save("chest_xray_preview.jpg", new JpegImageEncoder { Quality = 70 });

// Lossless JPEG XL
image.Save("chest_xray.jxl", new JpegXlImageEncoder { Lossless = true });</code></pre>
</div>

<p>يكتب الاستدعاء نفسه ملفات <code>.bmp</code>. كما تتيح الصورة المُصيَّرة وصولًا مباشرًا إلى وحدات البكسل الخاصة بها عبر <code>CopyPixelsTo</code> و<code>AccessPixelRows</code>، للحالات التي يعمل فيها الكود الخاص بك عليها.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="ما يحتويه ملف PNG">}}

<p>ملف PNG هو نسخة غير فاقدة للبيانات من الإطار المُصيَّر، وهو الصورة التي يعرضها العارض بالنافذة المختارة. يحتوي على 8 بت لكل عينة. تخزن صورة CT أو MR أو الأشعة السينية 12 أو 16 بت، ولا تكون القيم الواقعة خارج النافذة موجودة في ملف PNG. كما لا يحتوي الملف على سمات المريض أو الدراسة ولا على شفافية.</p>

<p>لهذا السبب يناسب ملف PNG التقارير والمنشورات وملفات التدريس وصفحات الويب ومدخلات تحليل الصور التي تعمل على صور بعمق 8 بت. وعند الحاجة إلى القيم المخزنة نفسها، مثل القياسات بوحدات Hounsfield، احتفظ بالبيانات في صيغة DICOM. توضح <a href="/medical/net/dicom-transfer-syntax-conversion/">صفحة تحويل صيغة النقل</a> كيفية تصغير حجم ملف DICOM دون فقدان أي بت.</p>

<p>بدون ترخيص، تعمل المكتبة في وضع التقييم وترسم علامة مائية على كل صورة. يزيل <a href="https://purchase.aspose.com/temporary-license">الترخيص المؤقت</a> هذه العلامة لغرض التجربة.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG أم JPG لصور DICOM">}}

<table class="table table-bordered">
<thead>
<tr>
<th>السؤال</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>هل يُحفظ الإطار المُصيَّر بكسلًا ببكسل؟</td><td>نعم، صيغة PNG غير فاقدة للبيانات</td><td>لا، صيغة JPEG فاقدة للبيانات في كل مستويات الجودة</td></tr>
<tr><td>ما حجم الملف؟</td><td>أكبر</td><td>أصغر، ويمكنك اختيار الجودة</td></tr>
<tr><td>هل يُخزن الإطار ذو التدرج الرمادي بقناة واحدة؟</td><td>نعم</td><td>نعم</td></tr>
<tr><td>أين يناسب استخدامه؟</td><td>التقارير، المنشورات، تحليل الصور، التراكبات ذات النصوص الدقيقة</td><td>الصور المصغرة، المعاينات، صفحات الويب</td></tr>
</tbody>
</table>

<p>تأتي كلتا الصيغتين من المُصيِّر نفسه، لذا تعمل خيارات النافذة والتراكب ومنفذ العرض في هذه الصفحة لكليهما. تغطي <a href="/medical/net/dicom-to-jpg/">صفحة تحويل DICOM إلى JPG</a> إعدادات جودة JPEG والصور المصغرة والكتابة إلى دفق (stream).</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="موارد التعلم" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="التوثيق" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="دليل المطور" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="مراجع API" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="دعم المنتج" tabId="support" >}}
{{< blocks/products/pf/slr-element name="الدعم المجاني" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="الدعم المدفوع" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="المدونة" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="لماذا Aspose.Medical for .NET؟" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="قائمة العملاء" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="قصص النجاح" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
