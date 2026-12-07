---
title: C# .NET में JPG को DICOM में बदलें | Aspose.Medical
weight: 8000
description: C# में JPG को DICOM में बदलें। बिना रीकम्प्रेशन के JPEG फ़ोटो या स्कैन को DICOM Secondary Capture फ़ाइल में स्टोर करें और रोगी तथा अध्ययन (study) के एट्रिब्यूट्स जोड़ें।
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1=".NET C# में JPG को DICOM में बदलें" h2="JPG फ़ोटो या स्कैन को DICOM Secondary Capture फ़ाइल में डालें। JPEG डेटा फ़ाइल में जस का तस जाता है, इसलिए चित्र की गुणवत्ता में कोई कमी नहीं आती और फ़ाइल का आकार छोटा रहता है।" logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="बिना रीकम्प्रेशन के JPG से DICOM">}}

<p><strong>Aspose.Medical for .NET</strong> बिना किसी अन्य इमेजिंग लाइब्रेरी के C# में JPG फ़ाइल से DICOM फ़ाइल बनाता है। DICOM में JPEG कम्प्रेस्ड पिक्सेल डेटा रखा जा सकता है, इसलिए JPG फ़ाइल के बाइट्स बिना किसी बदलाव के DICOM फ़ाइल का पिक्सेल डेटा बन जाते हैं। चित्र को दोबारा डिकोड और एनकोड नहीं किया जाता है: व्यूअर JPG के समान ही पिक्सेल दिखाता है, और DICOM फ़ाइल JPG की तुलना में लगभग एक किलोबाइट बड़ी होती है।</p>

<p>एक JPG फ़ाइल में केवल एक चित्र होता है। एक DICOM फ़ाइल यह भी बताती है कि चित्र क्या है और इसे कैसे स्टोर किया गया है। यह उदाहरण एक Secondary Capture इमेज बनाता है, जो उन चित्रों के लिए DICOM ऑब्जेक्ट है जो स्कैनर से नहीं आते हैं: त्वचा या घाव की फ़ोटो, एंडोस्कोपी स्नैपशॉट, स्कैन की गई फ़िल्में और दस्तावेज़।</p>

<div class="codeblock" id="code">
 <h3>JPG फ़ाइल को DICOM में बदलें - C#</h3>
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

<p>चित्र का वर्णन करने वाले एट्रिब्यूट्स JPG फ़ाइल से मेल खाने चाहिए। उन्हें अपने चित्र के अनुसार सेट करें:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>प्रॉपर्टी</th>
<th>कलर JPG</th>
<th>ग्रेस्केल JPG</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>पिक्सेल में चित्र का आकार</td><td>पिक्सेल में चित्र का आकार</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code>, या <code>YbrFull</code> जब JPG को क्रोमा सबसैंपलिंग के बिना सेव किया गया हो</td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>सेट नहीं है</td></tr>
</tbody>
</table>

<p>कुछ DICOM रिसीवर केवल अनकम्प्रेस्ड पिक्सेल डेटा स्वीकार करते हैं। <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> फ़ाइल की एक अनकम्प्रेस्ड कॉपी लौटाता है, और <a href="/medical/net/dicom-transfer-syntax-conversion/">ट्रांसफ़र सिंटैक्स रूपांतरण</a> पेज अन्य फ़ॉर्मैट दिखाता है।</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="रोगी और अध्ययन के एट्रिब्यूट्स जोड़ें">}}

<p>PACS किसी इमेज को उसके रोगी और अध्ययन (study) एट्रिब्यूट्स के आधार पर फ़ाइल करता है। फ़ाइल को सेव करने से पहले उन्हें डेटासेट में जोड़ें:</p>

<div class="codeblock" id="code">
 <h3>रोगी और अध्ययन के एट्रिब्यूट्स जोड़ें - C#</h3>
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

<p>टेक्स्ट मानों से पहले <code>SpecificCharacterSet</code> सेट करें। इसके बिना फ़ाइल डिफ़ॉल्ट DICOM कैरेक्टर सेट का उपयोग करती है, और ASCII के बाहर के अक्षर प्रश्न चिह्न के रूप में सेव हो जाते हैं। तिथियाँ DICOM फ़ॉर्म <code>yyyyMMdd</code> और समय <code>HHmmss</code> फ़ॉर्म का उपयोग करते हैं।</p>

<p>जब चित्र किसी ऐसे अध्ययन से संबंधित हो जो पहले से मौजूद है, तो उसे उस अध्ययन का Study Instance UID और रोगी के एट्रिब्यूट्स दें। तब PACS उस चित्र को उसी अध्ययन में एक नई सीरीज़ के रूप में दिखाता है।</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPG फ़ाइलों के बारे में जानने योग्य बातें">}}

<ul>
<li><strong>केवल Baseline JPEG।</strong> JPEG Baseline ट्रांसफ़र सिंटैक्स प्रति सैंपल 8 बिट्स के साथ बेसलाइन JPEG को रखता है, जिसे कैमरे, फ़ोन और स्कैनर लिखते हैं। यह उदाहरण फ़ाइल की जाँच नहीं करता है, इसलिए प्रोग्रेसिव JPEG (जो वेबसाइटों पर आम है) या CMYK JPEG को पहले बेसलाइन JPEG के रूप में सेव करें।</li>
<li><strong>ओरिएंटेशन।</strong> फ़ोन या कैमरा चित्र को करवट (sideways) में स्टोर कर सकता है और रोटेशन को Exif डेटा में रिकॉर्ड कर सकता है। DICOM व्यूअर Exif नहीं पढ़ते हैं, इसलिए वे ऐसे चित्र को मुड़ा हुआ दिखाते हैं। इसे कन्वर्ट करने से पहले चित्र को रोटेट करें।</li>
<li><strong>Exif डेटा फ़ाइल में बना रहता है।</strong> JPEG स्ट्रीम को उसके Exif ब्लॉक के साथ पूरा स्टोर किया जाता है: दिनांक, डिवाइस और कभी-कभी GPS स्थिति। <a href="/medical/net/anonymization/">DICOM एनोनिमाइज़ेशन</a> DICOM एट्रिब्यूट्स को बदलता है और इस ब्लॉक को नहीं छूता है, इसलिए जब फ़ाइल को गुमनाम (anonymous) रखना हो तो इसे पहले JPG से हटा दें।</li>
<li><strong>चित्र लॉसी (lossy) बना रहता है।</strong> JPG को DICOM में स्टोर करने से किसी भी ट्रांसफ़र सिंटैक्स में वह विवरण वापस नहीं आता है जिसे JPEG कम्प्रेशन ने हटा दिया था।</li>
</ul>

<p>परिणाम की जाँच करने के लिए, फ़ाइल को <code>DicomFile.Open</code> से खोलें और इसे <a href="/medical/net/dicom-to-png/">DICOM से PNG</a> पेज पर दिखाए अनुसार रेंडर करें। इसे PACS में स्टोर करने के लिए, इसे C-STORE (<a href="/medical/net/dicom-networking/">DICOM नेटवर्किंग</a>) या STOW-RS (<a href="/medical/net/dicomweb-client/">DICOMweb क्लाइंट</a>) के साथ भेजें।</p>

<p>लाइसेंस के बिना लाइब्रेरी मूल्यांकन (evaluation) मोड में काम करती है: यह रोगी का नाम, रोगी की ID और उपकरण एट्रिब्यूट्स को लाइसेंस संदेश से बदल देती है, और ट्रांसकोडिंग उपलब्ध नहीं होती है। एक <a href="https://purchase.aspose.com/temporary-license">अस्थायी लाइसेंस</a> ट्रायल के लिए इन सीमाओं को हटा देता है।</p>

<p>विपरीत दिशा के लिए, अर्थात DICOM इमेज से JPG चित्र बनाने के लिए, <a href="/medical/net/dicom-to-jpg/">DICOM से JPG</a> देखें।</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="लर्निंग रिसोर्सेज" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="दस्तावेज़ीकरण" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="डेवलपर गाइड" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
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
