---
title: C# .NET में DICOM को JPG में बदलें | Aspose.Medical
weight: 7000
description: एक ही कॉल से C# में DICOM को JPG में बदलें। JPEG गुणवत्ता, विंडो और छवि का आकार सेट करें, मल्टी-फ्रेम फ़ाइल के प्रत्येक फ्रेम को बदलें, और किसी अन्य इमेजिंग लाइब्रेरी के बिना फ़ाइल या स्ट्रीम में लिखें।
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1=".NET C# में DICOM को JPG में बदलें" h2="एक ही कॉल में DICOM फ्रेम को JPEG फ़ाइल के रूप में सहेजें। लाइब्रेरी स्वयं फ्रेम को रेंडर करती है और JPEG को एन्कोड करती है, इसलिए प्रोजेक्ट को किसी अन्य इमेजिंग लाइब्रेरी की आवश्यकता नहीं होती है।" logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="एक ही कॉल में DICOM से JPG">}}

<p><strong>Aspose.Medical for .NET</strong> एक ही मेथड से DICOM छवि को JPG फ़ाइल में बदलता है। <code>DicomFile.SaveImage</code> फ्रेम को ठीक वैसे ही रेंडर करता है जैसे कोई व्यूअर इसे दिखाता है और स्वयं JPEG फ़ाइल लिखता है। यह मेथड संस्करण 26.11 से उपलब्ध है, और यह रूपांतरण से <code>System.Drawing</code>, SkiaSharp, ImageSharp और अन्य सभी इमेजिंग लाइब्रेरी को हटा देता है।</p>

<div class="codeblock" id="code">
 <h3>DICOM फ़ाइल को JPG में बदलें - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>पाथ का एक्सटेंशन फ़ॉर्मेट चुनता है। <code>.jpg</code> और <code>.jpeg</code> गुणवत्ता 90 पर JFIF हेडर के साथ एक बेसलाइन JPEG देते हैं, जिसे हर ब्राउज़र और इमेज व्यूअर पढ़ता है। पाथ पर मौजूद फ़ाइल को ओवरराइट कर दिया जाता है।</p>

<p>फ्रेम के एन्कोड होने से पहले, रेंडरर वह काम करता है जो एक DICOM व्यूअर करता है:</p>

<ul>
<li>यह फ़ाइल के पिक्सेल डेटा को डिकोड करता है: अनकंप्रेस्ड, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL या RLE।</li>
<li>यह Modality LUT या रीस्केल स्लोप और इंटरसेप्ट लागू करता है, और फिर फ़ाइल में संग्रहीत विंडो को लागू करता है।</li>
<li>यह फोटोमेट्रिक इंटरप्रिटेशन को संभालता है: MONOCHROME1 और MONOCHROME2, RGB, YBR और PALETTE COLOR।</li>
<li>यह फ़ाइल के ओवरले प्लेन को ड्रा करता है।</li>
</ul>

<p>यह सब पैकेज की एक ही असेंबली के अंदर मैनेज्ड C# कोड है, इसलिए एक ही कॉल Windows, Linux और कंटेनर में काम करती है।</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPEG गुणवत्ता सेट करें">}}

<p>फ़ाइल का आकार चुनने के लिए, अपनी सेटिंग्स के साथ एक <code>JpegImageEncoder</code> पास करें। जब कोई एन्कोडर दिया जाता है, तो वह फ़ॉर्मेट तय करता है और पाथ का एक्सटेंशन स्वतंत्र होता है।</p>

<div class="codeblock" id="code">
 <h3>चुनी हुई गुणवत्ता के साथ DICOM फ्रेम को JPG के रूप में सहेजें - C#</h3>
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
<th>प्रॉपर्टी</th>
<th>मान</th>
<th>डिफ़ॉल्ट</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>1 (सबसे छोटी फ़ाइल) से 100 (सर्वश्रेष्ठ छवि) तक</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code> या <code>Ratio420</code>; यह रंगीन छवियों पर लागू होता है</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>जब <code>true</code> हो, तो बिना रंग वाली छवि को तीन के बजाय एक कॉम्पोनेंट के साथ लिखा जाता है</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>अधिकांश DICOM छवियां ग्रेस्केल होती हैं। <code>DetectGrayscale</code> के साथ एन्कोडर उन्हें एक-कॉम्पोनेंट JPEG फ़ाइलों के रूप में लिखता है, जो रंगीन रूप में संग्रहीत उसी तस्वीर से छोटी होती हैं।</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="थंबनेल और पूर्वावलोकन बनाएं">}}

<p>अध्ययन सूची, रिपोर्ट या वेब पेज के लिए JPG सामान्य फ़ॉर्मेट है, और इन स्थानों को शायद ही कभी पूर्ण रिज़ॉल्यूशन की आवश्यकता होती है। <code>RenderOptions.Viewport</code> फ्रेम को आपके द्वारा दिए गए आकार के अंदर फिट करने के लिए स्केल करता है और इसके आस्पेक्ट रेशियो को बनाए रखता है।</p>

<div class="codeblock" id="code">
 <h3>DICOM छवि का JPG थंबनेल बनाएं - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>512 x 400 का फ्रेम 256 x 200 का थंबनेल बन जाता है। ओवरले को छवि के साथ ही स्केल किया जाता है।</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="CT और MR छवियों के लिए विंडो चुनें">}}

<p>एक CT या MR छवि स्क्रीन या JPG द्वारा दिखाए जा सकने वाले ग्रे स्तरों से अधिक स्तर संग्रहीत करती है, इसलिए विंडो तय करती है कि रेंज का कौन सा हिस्सा दिखाई देगा। डिफ़ॉल्ट रूप से रेंडरर फ़ाइल में संग्रहीत विंडो का उपयोग करता है। अपनी स्वयं की विंडो सेंटर और विंडो चौड़ाई का उपयोग करने के लिए <code>RenderOptions.Window</code> सेट करें:</p>

<div class="codeblock" id="code">
 <h3>लंग विंडो के साथ CT स्लाइस को JPG में बदलें - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p><a href="/medical/net/dicom-to-png/">DICOM से PNG पेज</a> सामान्य CT विंडो, फ़ाइल में संग्रहीत विंडो और ओवरले विकल्पों को दिखाता है। वही विकल्प JPG के लिए भी काम करते हैं।</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="मल्टी-फ्रेम DICOM फ़ाइल के प्रत्येक फ्रेम को बदलें">}}

<p>अल्ट्रासाउंड लूप, एंजियोग्राफी रन और एन्हांस्ड CT और MR ऑब्जेक्ट एक ही फ़ाइल में कई फ्रेम रखते हैं। <code>SaveImages</code> प्रति फ्रेम एक JPG लिखता है और फ़ाइलों के पाथ लौटाता है:</p>

<div class="codeblock" id="code">
 <h3>मल्टी-फ्रेम DICOM फ़ाइल को JPG फ़ाइलों में बदलें - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>फ़ाइल नाम में फ्रेम संख्या 1 से शुरू होती है और शून्य के साथ पैड की जाती है, ताकि फ़ाइलें फ्रेम क्रम में सॉर्ट हों। किसी एक फ्रेम को बदलने के लिए, उसका ज़ीरो-आधारित इंडेक्स पास करें: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>।</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPG को स्ट्रीम में लिखें">}}

<p>वेब एप्लिकेशन को डिस्क पर फ़ाइल की आवश्यकता नहीं होती है। <code>SaveImage</code> और <code>SaveImageAsync</code> किसी भी स्ट्रीम में भी लिखते हैं, उदाहरण के लिए HTTP रिस्पॉन्स की बॉडी या क्लाउड स्टोरेज में ब्लॉब। कॉल के बाद स्ट्रीम खुली रहती है।</p>

<div class="codeblock" id="code">
 <h3>DICOM फ़ाइल का JPG पूर्वावलोकन स्ट्रीम में लिखें - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="JPG फ़ाइल में क्या होता है">}}

<p>JPG लोगों के देखने के लिए फ्रेम की एक तस्वीर है। यह DICOM पिक्सेल डेटा की प्रतिलिपि नहीं है:</p>

<ul>
<li>इसमें प्रति सैंपल 8 बिट्स होते हैं। CT, MR या X-ray छवि द्वारा संग्रहीत 12 या 16 बिट्स को चुनी हुई विंडो के 256 स्तरों तक कम कर दिया जाता है।</li>
<li>हर गुणवत्ता सेटिंग पर JPEG कम्प्रेशन लॉसी होता है।</li>
<li>DICOM फ़ाइल के रोगी और अध्ययन एट्रिब्यूट्स JPG में नहीं लिखे जाते हैं।</li>
<li>JPEG एन्कोडर प्रत्येक तरफ अधिकतम 65500 पिक्सेल स्वीकार करता है, इसलिए बड़े फ्रेम के लिए व्यूपोर्ट या किसी अन्य फ़ॉर्मेट की आवश्यकता होती है।</li>
</ul>

<p>पूर्वावलोकन, रिपोर्ट, शिक्षण सामग्री और वेब पेजों के लिए JPG का उपयोग करें। जब रेंडर किए गए फ्रेम का प्रत्येक पिक्सेल वैसा ही रहना चाहिए, तो <a href="/medical/net/dicom-to-png/">PNG</a> सहेजें। जब संग्रहीत मान स्वयं मायने रखते हों, तो डेटा को DICOM में रखें।</p>

<p>लाइसेंस के बिना लाइब्रेरी मूल्यांकन मोड में काम करती है और हर छवि पर एक वॉटरमार्क बनाती है। एक <a href="https://purchase.aspose.com/temporary-license">अस्थायी लाइसेंस</a> परीक्षण के लिए इसे हटा देता है।</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPG फ़ाइल या DICOM के अंदर JPEG">}}

<p>"DICOM से JPG" के दो अर्थ हैं, और उनके लिए अलग-अलग कॉल की आवश्यकता होती है:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>आपको चाहिए</th>
<th>परिणाम</th>
<th>कॉल</th>
</tr>
</thead>
<tbody>
<tr><td>ब्राउज़र, रिपोर्ट या ई-मेल के लिए एक तस्वीर</td><td>DICOM एट्रिब्यूट्स के बिना एक <code>.jpg</code> फ़ाइल</td><td><code>SaveImage</code>, यह पेज</td></tr>
<tr><td>एक छोटी DICOM फ़ाइल जिसे PACS अभी भी स्वीकार करता है</td><td>JPEG कंप्रेस्ड पिक्सेल डेटा और सभी एट्रिब्यूट्स के साथ एक <code>.dcm</code> फ़ाइल</td><td><code>Transcode</code>, देखें <a href="/medical/net/dicom-transfer-syntax-conversion/">ट्रांसफर सिंटैक्स रूपांतरण</a></td></tr>
</tbody>
</table>

<p><code>SaveImage</code> अन्य छवि फ़ॉर्मेट को भी उसी तरह लिखता है: <code>.png</code>, <code>.bmp</code> और <code>.jxl</code> (JPEG XL) को <code>.jpg</code> की तरह पाथ के एक्सटेंशन द्वारा चुना जाता है।</p>

<p>विपरीत दिशा के लिए, यानी DICOM फ़ाइल में संग्रहीत JPG फ़ोटो या स्कैन के लिए, देखें <a href="/medical/net/jpg-to-dicom/">JPG से DICOM</a>।</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="सीखने के संसाधन" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="दस्तावेज़ीकरण" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="डेवलपर गाइड" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="API संदर्भ" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="उत्पाद सहायता" tabId="support" >}}
{{< blocks/products/pf/slr-element name="निःशुल्क सहायता" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="सशुल्क सहायता" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="ब्लॉग" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Aspose.Medical for .NET क्यों?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="ग्राहकों की सूची" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="सफलता की कहानियाँ" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
