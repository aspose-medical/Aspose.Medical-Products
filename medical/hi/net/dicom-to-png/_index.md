---
title: C# .NET में DICOM को PNG में बदलें | Aspose.Medical
weight: 11000
description: C# में DICOM को PNG में बदलें। अपनी CT विंडो, ओवरले ऑन या ऑफ, और मल्टी-फ्रेम इमेज के प्रति फ्रेम एक फ़ाइल के साथ रेंडर किए गए फ्रेम की लॉसलेस PNG फ़ाइलें, ग्रेस्केल या रंगीन।
aliases:
  - /hi/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1=".NET C# में DICOM को PNG में बदलें" h2="एक ही कॉल में DICOM फ्रेम को लॉसलेस PNG फ़ाइलों के रूप में सहेजें। एक ग्रेस्केल फ्रेम ग्रेस्केल PNG बन जाता है, और लाइब्रेरी किसी अन्य इमेजिंग लाइब्रेरी के बिना फ़ाइल लिखती है।" logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="एक कॉल में DICOM से PNG">}}

<p><strong>Aspose.Medical for .NET</strong> एक DICOM फ्रेम को रेंडर करता है और एक मेथड, <code>DicomFile.SaveImage</code> के साथ इसे PNG फ़ाइल के रूप में लिखता है। संस्करण 26.11 से PNG एनकोडर लाइब्रेरी का हिस्सा है, इसलिए रूपांतरण के लिए <code>System.Drawing</code>, SkiaSharp या ImageSharp की आवश्यकता नहीं है।</p>

<div class="codeblock" id="code">
 <h3>DICOM फ़ाइल को PNG में बदलें - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>PNG लॉसलेस है, इसलिए फ़ाइल में ठीक वही पिक्सेल होते हैं जो रेंडरर ने बनाए हैं: महीन संरचनाओं के चारों ओर कोई ब्लॉक आर्टिफैक्ट नहीं, स्पष्ट ओवरले टेक्स्ट और इमेज विश्लेषण के लिए साफ किनारे। बिना रंग वाला फ्रेम 8-बिट ग्रेस्केल PNG के रूप में लिखा जाता है, और रंगीन फ्रेम, उदाहरण के लिए कलर डॉपलर अल्ट्रासाउंड या फ़ोटोग्राफ़, 8-बिट RGB PNG के रूप में लिखा जाता है।</p>

<p>रेंडरर लाइब्रेरी द्वारा समर्थित किसी भी ट्रांसफ़र सिंटैक्स के पिक्सेल डेटा को डिकोड करता है, Modality LUT और विंडो लागू करता है, फ़ोटोमेट्रिक व्याख्या को संभालता है और ओवरले बनाता है। नीचे दिए गए अनुभाग दिखाते हैं कि इनमें से प्रत्येक चरण को कैसे नियंत्रित किया जाए।</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="CT विंडो को PNG में रेंडर करें">}}

<p>विंडो उन मानों की सीमा का चयन करती है जो दिखाई देते हैं। एक CT स्लाइस सॉफ्ट टिश्यू, फेफड़े और हड्डी की विंडो के साथ बहुत अलग तस्वीरें देता है, और <code>RenderOptions.Window</code> आपके द्वारा सहेजी जाने वाली प्रत्येक फ़ाइल के लिए विंडो सेट करता है:</p>

<div class="codeblock" id="code">
 <h3>तीन विंडो के साथ एक CT स्लाइस को PNG के रूप में सहेजें - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>विंडो सेटिंग्स जो रेडियोलॉजी सॉफ़्टवेयर आमतौर पर CT के लिए प्रदान करता है:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>ऊतक (Tissue)</th>
<th>विंडो केंद्र (Window Center)</th>
<th>विंडो चौड़ाई (Window Width)</th>
</tr>
</thead>
<tbody>
<tr><td>सॉफ्ट टिश्यू</td><td>40</td><td>400</td></tr>
<tr><td>फेफड़ा (Lung)</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>हड्डी (Bone)</td><td>400</td><td>1800</td></tr>
<tr><td>मस्तिष्क (Brain)</td><td>40</td><td>80</td></tr>
<tr><td>लिवर (Liver)</td><td>60</td><td>150</td></tr>
<tr><td>मीडियास्टिनम (Mediastinum)</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>विंडो Modality LUT के बाद लागू की जाती है, इसलिए केंद्र और चौड़ाई फ़ाइल के Window Center एट्रिब्यूट की इकाइयों में होते हैं। <code>VoiWindow</code> का तीसरा आर्ग्यूमेंट DICOM मानक के फ़ंक्शन का चयन करता है: <code>VoiLutFunction.Linear</code> (डिफ़ॉल्ट), <code>LinearExact</code> या <code>Sigmoid</code>। विंडो केवल ग्रेस्केल इमेज को बदलती है।</p>

<p>एक फ़ाइल अपनी कई विंडो संग्रहीत कर सकती है। <code>WindowIndex</code> उनमें से एक को उसकी स्थिति के अनुसार चुनता है:</p>

<div class="codeblock" id="code">
 <h3>DICOM फ़ाइल में संग्रहीत दूसरी विंडो का उपयोग करें - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>जब फ़ाइल उस इंडेक्स पर कोई विंडो संग्रहीत नहीं करती है, तो रेंडरिंग <code>MedicalApiException</code> थ्रो करती है। इन विकल्पों के बिना रेंडरर VOI LUT या फ़ाइल की पहली विंडो का उपयोग करता है। जब फ़ाइल दोनों में से कोई भी संग्रहीत नहीं करती है, तो 8 से अधिक संग्रहीत बिट्स वाली इमेज को फ्रेम के सबसे छोटे से सबसे बड़े मान तक रेंडर किया जाता है।</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="DICOM ओवरले दिखाएं या छिपाएं">}}

<p>ओवरले प्लेन एनोटेशन, माप और रुचि के क्षेत्रों (regions of interest) को ले जाते हैं। रेंडरर उन्हें डिफ़ॉल्ट रूप से सफ़ेद रंग में बनाता है। इमेज विश्लेषण के लिए उन्हें छिपाएं, या ऐसा रंग चुनें जो इमेज पर अलग दिखे:</p>

<div class="codeblock" id="code">
 <h3>ओवरले के साथ और उसके बिना DICOM को PNG में बदलें - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="मल्टी-फ्रेम DICOM फ़ाइल को PNG फ़ाइलों में बदलें">}}

<p><code>SaveImages</code> प्रति फ्रेम एक PNG लिखता है। एसिंक्रोनस संस्करण एक कैंसिलेशन टोकन लेता है, जिसकी आवश्यकता एक लंबी सीरीज़ या सर्विस को होती है:</p>

<div class="codeblock" id="code">
 <h3>DICOM फ़ाइल के प्रत्येक फ्रेम को PNG के रूप में सहेजें - C#</h3>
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

<p>फ़ाइलें एक बार में एक फ्रेम करके लिखी जाती हैं। एकल फ्रेम को बदलने के लिए, इसके शून्य-आधारित इंडेक्स के साथ <code>SaveImage</code> को कॉल करें: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>।</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG संपीड़न स्तर और रंग प्रकार">}}

<p>PNG कैसे लिखा जाता है इसे बदलने के लिए एक <code>PngImageEncoder</code> पास करें। प्रत्येक संपीड़न स्तर पर पिक्सेल समान होते हैं; केवल फ़ाइल का आकार और समय भिन्न होते हैं।</p>

<div class="codeblock" id="code">
 <h3>एनकोडर सेटिंग्स के साथ DICOM फ्रेम को PNG के रूप में सहेजें - C#</h3>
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

<p>ग्रेस्केल फ्रेम के लिए वन-चैनल PNG फ़ाइलें प्राप्त करने हेतु <code>DetectGrayscale</code> को इसके डिफ़ॉल्ट <code>true</code> पर रहने दें। जब आपकी पाइपलाइन का अगला चरण प्रत्येक फ़ाइल के लिए RGB इनपुट की अपेक्षा करता है, तो इसे <code>false</code> पर सेट करें।</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="एक बार रेंडर करें, कई प्रारूपों में सहेजें">}}

<p><code>SaveImage</code> प्रत्येक कॉल पर फ्रेम को रेंडर करता है। जब एक फ्रेम की आवश्यकता कई प्रारूपों में हो, तो इसे <code>RenderImage</code> के साथ एक बार रेंडर करें और जितनी बार चाहें इमेज को सहेजें:</p>

<div class="codeblock" id="code">
 <h3>एक रेंडर किए गए फ्रेम को PNG, JPG और JPEG XL के रूप में सहेजें - C#</h3>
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

<p>यही कॉल <code>.bmp</code> फ़ाइलें भी लिखता है। रेंडर की गई इमेज उन स्थितियों के लिए <code>CopyPixelsTo</code> और <code>AccessPixelRows</code> के माध्यम से अपने पिक्सेल तक सीधी पहुंच भी देती है, जहां आपका अपना कोड उन पर काम करता है।</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG फ़ाइल में क्या होता है">}}

<p>PNG रेंडर किए गए फ्रेम की एक लॉसलेस कॉपी है, जो वह इमेज है जिसे व्यूअर चुनी गई विंडो के साथ दिखाता है। इसमें प्रति सैंपल 8 बिट्स होते हैं। एक CT, MR या X-ray इमेज 12 या 16 बिट्स संग्रहीत करती है, और विंडो के बाहर के मान PNG में नहीं होते हैं। फ़ाइल में कोई रोगी या अध्ययन एट्रिब्यूट और कोई पारदर्शिता भी नहीं होती है।</p>

<p>इस कारण से PNG रिपोर्ट, प्रकाशन, शिक्षण फ़ाइलों, वेब पेजों और 8-बिट तस्वीरों पर काम करने वाले इमेज विश्लेषण के इनपुट के लिए उपयुक्त है। जब संग्रहीत मानों की स्वयं आवश्यकता हो, उदाहरण के लिए Hounsfield इकाइयों में माप के लिए, तो डेटा को DICOM में रखें। <a href="/medical/net/dicom-transfer-syntax-conversion/">ट्रांसफ़र सिंटैक्स रूपांतरण पृष्ठ</a> दिखाता है कि एक भी बिट खोए बिना DICOM फ़ाइल को छोटा कैसे बनाया जाए।</p>

<p>लाइसेंस के बिना लाइब्रेरी मूल्यांकन मोड में काम करती है और प्रत्येक इमेज पर वॉटरमार्क बनाती है। एक <a href="https://purchase.aspose.com/temporary-license">अस्थायी लाइसेंस</a> परीक्षण के लिए इसे हटा देता है।</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="DICOM इमेज के लिए PNG या JPG">}}

<table class="table table-bordered">
<thead>
<tr>
<th>प्रश्न</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>क्या रेंडर किया गया फ्रेम पिक्सेल दर पिक्सेल सुरक्षित रहता है?</td><td>हां, PNG लॉसलेस है</td><td>नहीं, JPEG प्रत्येक गुणवत्ता पर लॉसी है</td></tr>
<tr><td>फ़ाइल कितनी बड़ी होती है?</td><td>बड़ी</td><td>छोटी, और आप गुणवत्ता चुनते हैं</td></tr>
<tr><td>क्या ग्रेस्केल फ्रेम एक चैनल के साथ संग्रहीत होता है?</td><td>हां</td><td>हां</td></tr>
<tr><td>यह कहां उपयुक्त है?</td><td>रिपोर्ट, प्रकाशन, इमेज विश्लेषण, महीन टेक्स्ट वाले ओवरले</td><td>थंबनेल, प्रीव्यू, वेब पेज</td></tr>
</tbody>
</table>

<p>दोनों प्रारूप एक ही रेंडरर से आते हैं, इसलिए इस पृष्ठ पर विंडो, ओवरले और व्यूपोर्ट विकल्प दोनों के लिए काम करते हैं। <a href="/medical/net/dicom-to-jpg/">DICOM से JPG पृष्ठ</a> JPEG गुणवत्ता सेटिंग्स, थंबनेल और स्ट्रीम में लिखने को कवर करता है।</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="सीखने के संसाधन" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="दस्तावेज़ीकरण" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="डेवलपर गाइड" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="API संदर्भ" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="उत्पाद सहायता" tabId="support" >}}
{{< blocks/products/pf/slr-element name="मुफ़्त सहायता" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="सशुल्क सहायता" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="ब्लॉग" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Aspose.Medical for .NET क्यों?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="ग्राहक सूची" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="सफलता की कहानियाँ" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
