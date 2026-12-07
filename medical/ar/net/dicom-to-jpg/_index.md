---
title: تحويل DICOM إلى JPG في C# .NET | Aspose.Medical
weight: 7000
description: قم بتحويل DICOM إلى JPG في C# باستدعاء واحد. اضبط جودة JPEG والنافذة وحجم الصورة، وحوّل كل إطار من ملف متعدد الإطارات، واكتب إلى ملف أو دفق دون أي مكتبة تصوير أخرى.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="تحويل DICOM إلى JPG في .NET C#" h2="احفظ إطار DICOM كملف JPEG باستدعاء واحد. تقوم المكتبة بعرض الإطار وترميز JPEG بنفسها، لذلك لا يحتاج المشروع إلى أي مكتبة تصوير أخرى." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="تحويل DICOM إلى JPG باستدعاء واحد">}}

<p>تقوم مكتبة <strong>Aspose.Medical for .NET</strong> بتحويل صورة DICOM إلى ملف JPG باستخدام أسلوب واحد. يعرض <code>DicomFile.SaveImage</code> الإطار بالطريقة التي يعرضه بها العارض ويكتب ملف JPEG بنفسه. يتوفر هذا الأسلوب منذ الإصدار 26.11، وهو يزيل <code>System.Drawing</code> وSkiaSharp وImageSharp وكل مكتبة تصوير أخرى من عملية التحويل.</p>

<div class="codeblock" id="code">
 <h3>تحويل ملف DICOM إلى JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>يحدد امتداد المسار التنسيق. يعطي <code>.jpg</code> و<code>.jpeg</code> ملف JPEG أساسيًا مع ترويسة JFIF بجودة 90، وهو ما يقرؤه كل متصفح وعارض صور. يتم استبدال أي ملف موجود في المسار.</p>

<p>قبل ترميز الإطار، يقوم العارض بالعمل الذي يقوم به عارض DICOM:</p>

<ul>
<li>يفك تشفير بيانات البكسل للملف: غير مضغوط، أو JPEG، أو JPEG-LS، أو JPEG 2000، أو HTJ2K، أو JPEG XL، أو RLE.</li>
<li>يطبق Modality LUT أو ميل إعادة القياس والجزء المقطوع (rescale slope and intercept)، ثم النافذة المخزنة في الملف.</li>
<li>يعالج التفسير الفوتومتري (photometric interpretation): MONOCHROME1 وMONOCHROME2 وRGB وYBR وPALETTE COLOR.</li>
<li>يرسم طبقات التراكب (overlay planes) للملف.</li>
</ul>

<p>كل هذا عبارة عن كود C# مُدار داخل تجميعة واحدة من الحزمة، لذا يعمل نفس الاستدعاء على Windows وLinux وفي الحاويات.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="ضبط جودة JPEG">}}

<p>لاختيار حجم الملف، مرر <code>JpegImageEncoder</code> مع إعداداتك. عند تحديد مُرمِّز، فإنه يقرر التنسيق ويكون امتداد المسار حرًا.</p>

<div class="codeblock" id="code">
 <h3>حفظ إطار DICOM كملف JPG بجودة مختارة - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("ultrasound.dcm");

JpegImageEncoder encoder = new()
{
    Quality = 80,
    ChromaSubsampling = JpegChromaSubsampling.Ratio420
};

dicomFile.SaveImage("ultrasound.jpg", encoder: encoder);</code></pre>
</div>

<table class="table table-bordered">
<thead>
<tr>
<th>الخاصية</th>
<th>القيم</th>
<th>الافتراضي</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>من 1 (أصغر ملف) إلى 100 (أفضل صورة)</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code> أو <code>Ratio422</code> أو <code>Ratio420</code>؛ ينطبق على الصور الملونة</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>عندما تكون <code>true</code>، تُكتب الصورة الخالية من الألوان بمكون واحد بدلاً من ثلاثة</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>معظم صور DICOM هي صور بتدرج الرمادي. باستخدام <code>DetectGrayscale</code>، يكتبها المُرمِّز كملفات JPEG أحادية المكون، وهي أصغر حجمًا من نفس الصورة المخزنة كصورة ملونة.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="إنشاء الصور المصغرة والمعاينات">}}

<p>يُعد JPG التنسيق المعتاد لقائمة الدراسات أو التقرير أو صفحة الويب، ونادرًا ما تحتاج هذه الأماكن إلى الدقة الكاملة. يقوم <code>RenderOptions.Viewport</code> بتحجيم الإطار ليتناسب داخل الحجم الذي تحدده مع الحفاظ على نسبة العرض إلى الارتفاع.</p>

<div class="codeblock" id="code">
 <h3>إنشاء صورة مصغرة JPG لصورة DICOM - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>يصبح الإطار بحجم 512 × 400 صورة مصغرة بحجم 256 × 200. يتم تحجيم التراكبات مع الصورة.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="اختيار النافذة لصور CT وMR">}}

<p>تخزن صورة CT أو MR مستويات رمادية أكثر مما يمكن للشاشة أو ملف JPG عرضه، لذا تحدد النافذة الجزء الذي يصبح مرئيًا من النطاق. افتراضيًا، يستخدم العارض النافذة المخزنة في الملف. اضبط <code>RenderOptions.Window</code> لاستخدام مركز النافذة وعرض النافذة الخاصين بك:</p>

<div class="codeblock" id="code">
 <h3>تحويل شريحة CT إلى JPG بنافذة رئوية - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p>تعرض <a href="/medical/net/dicom-to-png/">صفحة DICOM إلى PNG</a> نوافذ CT الشائعة، والنوافذ المخزنة في الملف، وخيارات التراكب. تعمل نفس الخيارات مع JPG.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="تحويل كل إطار من ملف DICOM متعدد الإطارات">}}

<p>تحتوي حلقات الموجات فوق الصوتية، وتشغيلات تصوير الأوعية، وكائنات CT وMR المحسّنة على العديد من الإطارات في ملف واحد. يكتب <code>SaveImages</code> ملف JPG واحدًا لكل إطار ويعيد مسارات الملفات:</p>

<div class="codeblock" id="code">
 <h3>تحويل ملف DICOM متعدد الإطارات إلى ملفات JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>يبدأ رقم الإطار في اسم الملف من 1 ويُملأ بأصفار، بحيث يتم فرز الملفات بترتيب الإطارات. لتحويل إطار واحد، مرر فهرسه الصفري: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="كتابة JPG إلى دفق (Stream)">}}

<p>لا يحتاج تطبيق الويب إلى ملف على القرص. يكتب <code>SaveImage</code> و<code>SaveImageAsync</code> أيضًا إلى أي دفق، على سبيل المثال نص استجابة HTTP أو كائن ثنائي كبير الحجم (blob) في التخزين السحابي. يبقى الدفق مفتوحًا بعد الاستدعاء.</p>

<div class="codeblock" id="code">
 <h3>كتابة معاينة JPG لملف DICOM إلى دفق - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

static async Task WritePreviewAsync(string dicomPath, Stream output, CancellationToken cancellationToken)
{
    DicomFile dicomFile = await DicomFile.OpenAsync(dicomPath, cancellationToken: cancellationToken);

    RenderOptions options = new() { Viewport = new Size(512, 512) };

    await dicomFile.SaveImageAsync(output, new JpegImageEncoder(), options: options, cancellationToken: cancellationToken);
}</code></pre>
</div>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="ما يحتويه ملف JPG">}}

<p>ملف JPG هو صورة للإطار ليشاهدها الأشخاص. إنه ليس نسخة من بيانات بكسل DICOM:</p>

<ul>
<li>يحتوي على 8 بتات لكل عينة. يتم تقليل 12 أو 16 بتًا التي تخزنها صورة CT أو MR أو الأشعة السينية إلى 256 مستوى للنافذة المختارة.</li>
<li>ضغط JPEG هو ضغط بفقدان البيانات (lossy) في كل إعداد جودة.</li>
<li>لا يتم كتابة سمات المريض والدراسة الخاصة بملف DICOM في ملف JPG.</li>
<li>يقبل مُرمِّز JPEG حدًا أقصى قدره 65500 بكسل في كل جانب، لذا يحتاج الإطار الأكبر إلى منفذ عرض (viewport) أو تنسيق آخر.</li>
</ul>

<p>استخدم JPG للمعاينات والتقارير والمواد التعليمية وصفحات الويب. عندما يجب أن يبقى كل بكسل من الإطار المعروض كما هو، احفظه كـ <a href="/medical/net/dicom-to-png/">PNG</a>. عندما تكون القيم المخزنة نفسها مهمة، احتفظ بالبيانات في DICOM.</p>

<p>بدون ترخيص، تعمل المكتبة في وضع التقييم وترسم علامة مائية على كل صورة. يزيلها <a href="https://purchase.aspose.com/temporary-license">الترخيص المؤقت</a> لفترة تجريبية.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="ملف JPG أو JPEG داخل DICOM">}}

<p>لعبارة "DICOM to JPG" معنيان، وهما يتطلبان استدعاءين مختلفين:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>تحتاج إلى</th>
<th>النتيجة</th>
<th>الاستدعاء</th>
</tr>
</thead>
<tbody>
<tr><td>صورة لمتصفح أو تقرير أو بريد إلكتروني</td><td>ملف <code>.jpg</code> بدون سمات DICOM</td><td><code>SaveImage</code>، هذه الصفحة</td></tr>
<tr><td>ملف DICOM أصغر لا يزال نظام PACS يقبله</td><td>ملف <code>.dcm</code> ببيانات بكسل مضغوطة بـ JPEG وجميع السمات</td><td><code>Transcode</code>، راجع <a href="/medical/net/dicom-transfer-syntax-conversion/">تحويل صيغة النقل (transfer syntax conversion)</a></td></tr>
</tbody>
</table>

<p>يكتب <code>SaveImage</code> تنسيقات الصور الأخرى بنفس الطريقة: يتم تحديد <code>.png</code> و<code>.bmp</code> و<code>.jxl</code> (JPEG XL) بواسطة امتداد المسار، مثل <code>.jpg</code>.</p>

<p>للاتجاه المعاكس، أي صورة JPG أو مسح ضوئي مخزن في ملف DICOM، راجع <a href="/medical/net/jpg-to-dicom/">JPG إلى DICOM</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="مصادر التعلم" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="الوثائق" href="https://docs.aspose.com/medical/net/" >}}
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
