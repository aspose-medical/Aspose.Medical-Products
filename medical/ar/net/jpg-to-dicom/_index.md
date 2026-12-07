---
title: تحويل JPG إلى DICOM في C# .NET | Aspose.Medical
weight: 8000
description: تحويل JPG إلى DICOM في C#. قم بتخزين صورة JPEG أو مسح ضوئي في ملف DICOM Secondary Capture دون إعادة ضغط، وأضف سمات المريض والدراسة.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="تحويل JPG إلى DICOM في .NET C#" h2="ضع صورة JPG أو مسحاً ضوئياً في ملف DICOM Secondary Capture. تُحفظ بيانات JPEG في الملف كما هي، فلا تفقد الصورة شيئاً ويبقى حجم الملف صغيراً." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="تحويل JPG إلى DICOM دون إعادة ضغط">}}

<p>يقوم <strong>Aspose.Medical for .NET</strong> بإنشاء ملف DICOM من ملف JPG في C# دون أي مكتبة تصوير أخرى. يمكن لملف DICOM احتواء بيانات بكسل مضغوطة بصيغة JPEG، لذا تصبح بايتات ملف JPG هي بيانات البكسل لملف DICOM دون تغيير. لا يتم فك تشفير الصورة وإعادة تشفيرها: يعرض العارض نفس البكسلات كما في ملف JPG، ويكون حجم ملف DICOM أكبر بحوالي كيلوبايت واحد فقط من ملف JPG.</p>

<p>يحتوي ملف JPG على صورة فقط. أما ملف DICOM فيحدد أيضاً ماهية الصورة وكيفية تخزينها. يبني المثال صورة Secondary Capture، وهو كائن DICOM للصور التي لا تأتي من جهاز مسح طبي: مثل صور الجلد أو الجروح، ولقطات التنظير الداخلي، والأفلام والمستندات الممسوحة ضوئياً.</p>

<div class="codeblock" id="code">
 <h3>تحويل ملف JPG إلى DICOM - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging;
using Aspose.Medical.Dicom.Tags;

byte[] jpeg = File.ReadAllBytes("wound_photo.jpg");

// JPEG Baseline transfer syntax: the pixel data is the JPEG stream itself
Dataset dataset = new(TransferSyntax.JpegProcess1);

// Secondary Capture is the DICOM object for a picture that does not come from a modality
dataset.AddOrUpdate(Tag.SOPClassUID, Uid.SecondaryCaptureImageStorage);
dataset.AddOrUpdate(Tag.SOPInstanceUID, Uid.CreateDerivedFromUuid());
dataset.AddOrUpdate(Tag.StudyInstanceUID, Uid.CreateDerivedFromUuid());
dataset.AddOrUpdate(Tag.SeriesInstanceUID, Uid.CreateDerivedFromUuid());
dataset.AddOrUpdate(Tag.Modality, "OT");
dataset.AddOrUpdate(Tag.ConversionType, "WSD");
dataset.AddOrUpdate(Tag.LossyImageCompression, "01");

// Describe the picture: a color JPG of 1920 x 1080 pixels
dataset.AddOrUpdate(Tag.BitsAllocated, (ushort)8);
PixelData pixelData = PixelData.Create(dataset);
pixelData.Width = 1920;
pixelData.Height = 1080;
pixelData.BitsStored = 8;
pixelData.HighBit = 7;
pixelData.PixelRepresentation = PixelRepresentation.Unsigned;
pixelData.SamplesPerPixel = 3;
pixelData.PhotometricInterpretation = PhotometricInterpretation.YbrFull422;
pixelData.PlanarConfiguration = PlanarConfiguration.Interleaved;

// The JPEG stream becomes the frame as it is; a frame of odd length gets one zero byte
pixelData.AddFrame(jpeg.Length % 2 == 0 ? jpeg : [.. jpeg, 0]);

DicomFile dicomFile = new(dataset);
dicomFile.Save("wound_photo.dcm");</code></pre>
</div>

<p>يجب أن تتطابق السمات التي تصف الصورة مع ملف JPG. قم بتعيينها لصورتك:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>الخاصية</th>
<th>صورة JPG ملونة</th>
<th>صورة JPG بتدرج الرمادي</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>حجم الصورة بالبكسل</td><td>حجم الصورة بالبكسل</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code>، أو <code>YbrFull</code> عندما يتم حفظ JPG دون تقليل عينات الألوان (chroma subsampling)</td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>غير معيّن</td></tr>
</tbody>
</table>

<p>تقبل بعض مستقبلات DICOM بيانات البكسل غير المضغوطة فقط. تُرجع الدالة <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> نسخة غير مضغوطة من الملف، وتعرض صفحة <a href="/medical/net/dicom-transfer-syntax-conversion/">تحويل صيغة النقل (transfer syntax conversion)</a> التنسيقات الأخرى.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="إضافة سمات المريض والدراسة">}}

<p>يقوم نظام PACS بأرشفة الصورة حسب سمات المريض والدراسة. أضفها إلى مجموعة البيانات (dataset) قبل حفظ الملف:</p>

<div class="codeblock" id="code">
 <h3>إضافة سمات المريض والدراسة - C#</h3>
 <pre><code class="cs">// UTF-8, so that names in any alphabet are stored correctly
dataset.AddOrUpdate(Tag.SpecificCharacterSet, "ISO_IR 192");

dataset.AddOrUpdate(Tag.PatientName, "Doe^Jane");
dataset.AddOrUpdate(Tag.PatientID, "PID-1001");
dataset.AddOrUpdate(Tag.PatientBirthDate, "19800517");
dataset.AddOrUpdate(Tag.PatientSex, "F");
dataset.AddOrUpdate(Tag.StudyDate, "20261207");
dataset.AddOrUpdate(Tag.StudyTime, "101500");
dataset.AddOrUpdate(Tag.StudyDescription, "Wound documentation");</code></pre>
</div>

<p>قم بتعيين <code>SpecificCharacterSet</code> قبل القيم النصية. بدونه يستخدم الملف مجموعة أحرف DICOM الافتراضية، وتُحفظ الأحرف خارج نطاق ASCII كعلامات استفهام. تستخدم التواريخ تنسيق DICOM <code>yyyyMMdd</code> والأوقات تنسيق <code>HHmmss</code>.</p>

<p>عندما تنتمي الصورة إلى دراسة موجودة بالفعل، امنحها Study Instance UID وسمات المريض الخاصة بتلك الدراسة. سيعرض نظام PACS الصورة حينها في نفس الدراسة كسلسلة جديدة.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="ما يجب معرفته حول ملفات JPG">}}

<ul>
<li><strong>ملفات Baseline JPEG فقط.</strong> تدعم صيغة النقل JPEG Baseline ملفات baseline JPEG بـ 8 بت لكل عينة، وهو النوع الذي تكتبه الكاميرات والهواتف والماسحات الضوئية. لا يتحقق المثال من الملف، لذا احفظ ملفات progressive JPEG، الشائعة في مواقع الويب، أو ملفات CMYK JPEG بصيغة baseline JPEG أولاً.</li>
<li><strong>الاتجاه (Orientation).</strong> يمكن للهاتف أو الكاميرا تخزين الصورة مائلة على جانبها وتسجيل الدوران في بيانات Exif. لا تقرأ عارضات DICOM بيانات Exif، لذا تعرض مثل هذه الصورة مائلة. قم بتدوير الصورة قبل تحويلها.</li>
<li><strong>تبقى بيانات Exif في الملف.</strong> يتم تخزين دفق JPEG بالكامل، مع كتلة Exif الخاصة به: التاريخ، والجهاز، وأحياناً موقع GPS. يقوم <a href="/medical/net/anonymization/">إخفاء هوية DICOM</a> بتغيير سمات DICOM ولا يمس هذه الكتلة، لذا أزلها من ملف JPG أولاً عندما يجب أن يكون الملف مجهول الهوية.</li>
<li><strong>تبقى الصورة فاقدة للبيانات (lossy).</strong> لا يؤدي تخزين JPG في DICOM إلى استعادة التفاصيل التي أزالها ضغط JPEG، في أي صيغة نقل.</li>
</ul>

<p>للتحقق من النتيجة، افتح الملف باستخدام <code>DicomFile.Open</code> واعرضه كما هو موضح في صفحة <a href="/medical/net/dicom-to-png/">DICOM إلى PNG</a>. لتخزينه في PACS، أرسله باستخدام C-STORE (<a href="/medical/net/dicom-networking/">شبكات DICOM</a>) أو باستخدام STOW-RS (<a href="/medical/net/dicomweb-client/">عميل DICOMweb</a>).</p>

<p>بدون ترخيص، تعمل المكتبة في وضع التقييم: حيث تستبدل اسم المريض ومعرف المريض وسمات الجهاز برسالة ترخيص، ولا يتوفر التحويل البرمجي (transcoding). يزيل <a href="https://purchase.aspose.com/temporary-license">الترخيص المؤقت</a> هذه القيود للتجربة.</p>

<p>للاتجاه المعاكس، أي الحصول على صورة JPG من صورة DICOM، راجع <a href="/medical/net/dicom-to-jpg/">DICOM إلى JPG</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="مصادر التعلم" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="الوثائق" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="دليل المطور" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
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
