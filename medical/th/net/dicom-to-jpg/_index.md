---
title: แปลง DICOM เป็น JPG ใน C# .NET | Aspose.Medical
weight: 7000
description: แปลง DICOM เป็น JPG ใน C# ด้วยการเรียกใช้เพียงครั้งเดียว กำหนดคุณภาพ JPEG, window และขนาดภาพ แปลงทุกเฟรมของไฟล์แบบหลายเฟรม และเขียนลงไฟล์หรือสตรีมโดยไม่ต้องใช้ไลบรารีจัดการภาพอื่น
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="แปลง DICOM เป็น JPG ใน .NET C#" h2="บันทึกเฟรม DICOM เป็นไฟล์ JPEG ด้วยการเรียกใช้เพียงครั้งเดียว ไลบรารีจะเรนเดอร์เฟรมและเข้ารหัส JPEG ด้วยตัวเอง ดังนั้นโปรเจกต์จึงไม่จำเป็นต้องใช้ไลบรารีจัดการภาพอื่น" logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="แปลง DICOM เป็น JPG ในการเรียกใช้ครั้งเดียว">}}

<p><strong>Aspose.Medical for .NET</strong> แปลงภาพ DICOM เป็นไฟล์ JPG ด้วยเมธอดเดียว <code>DicomFile.SaveImage</code> จะเรนเดอร์เฟรมในลักษณะเดียวกับที่โปรแกรมดูภาพแสดง และเขียนไฟล์ JPEG ด้วยตัวเอง เมธอดนี้พร้อมใช้งานตั้งแต่เวอร์ชัน 26.11 และช่วยลดความจำเป็นในการใช้ <code>System.Drawing</code>, SkiaSharp, ImageSharp และไลบรารีจัดการภาพอื่น ๆ ทั้งหมดในการแปลง</p>

<div class="codeblock" id="code">
 <h3>แปลงไฟล์ DICOM เป็น JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>นามสกุลของพาธจะเป็นตัวเลือกรูปแบบไฟล์ <code>.jpg</code> และ <code>.jpeg</code> จะสร้างไฟล์ baseline JPEG พร้อมส่วนหัว JFIF ที่คุณภาพ 90 ซึ่งเบราว์เซอร์และโปรแกรมดูภาพทุกตัวสามารถอ่านได้ ไฟล์ที่มีอยู่เดิมในพาธนั้นจะถูกเขียนทับ</p>

<p>ก่อนที่จะเข้ารหัสเฟรม ตัวเรนเดอร์จะทำงานเช่นเดียวกับที่โปรแกรมดูภาพ DICOM ทำ:</p>

<ul>
<li>ถอดรหัสข้อมูลพิกเซลของไฟล์: แบบไม่บีบอัด, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL หรือ RLE</li>
<li>ใช้ Modality LUT หรือ rescale slope และ intercept จากนั้นจึงใช้ window ที่จัดเก็บไว้ในไฟล์</li>
<li>จัดการการตีความโฟโตเมตริก (photometric interpretation): MONOCHROME1 และ MONOCHROME2, RGB, YBR และ PALETTE COLOR</li>
<li>วาดเลเยอร์โอเวอร์เลย์ (overlay planes) ของไฟล์</li>
</ul>

<p>ทั้งหมดนี้เป็นโค้ด C# แบบ managed ภายใน assembly เดียวของแพ็กเกจ ดังนั้นการเรียกใช้เดียวกันจึงทำงานได้บน Windows, Linux และในคอนเทนเนอร์</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="กำหนดคุณภาพ JPEG">}}

<p>หากต้องการกำหนดขนาดของไฟล์ ให้ส่ง <code>JpegImageEncoder</code> พร้อมการตั้งค่าของคุณ เมื่อระบุตัวเข้ารหัสแล้ว ตัวเข้ารหัสจะเป็นตัวกำหนดรูปแบบไฟล์ และสามารถตั้งนามสกุลของพาธได้อย่างอิสระ</p>

<div class="codeblock" id="code">
 <h3>บันทึกเฟรม DICOM เป็น JPG ด้วยคุณภาพที่เลือก - C#</h3>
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
<th>คุณสมบัติ</th>
<th>ค่า</th>
<th>ค่าเริ่มต้น</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>ตั้งแต่ 1 (ไฟล์เล็กที่สุด) ถึง 100 (ภาพดีที่สุด)</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code> หรือ <code>Ratio420</code>; ใช้กับภาพสี</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>เมื่อเป็น <code>true</code> ภาพที่ไม่มีสีจะถูกเขียนด้วยองค์ประกอบเดียวแทนที่จะเป็นสามองค์ประกอบ</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>ภาพ DICOM ส่วนใหญ่เป็นภาพระดับสีเทา (grayscale) ด้วย <code>DetectGrayscale</code> ตัวเข้ารหัสจะเขียนภาพเหล่านั้นเป็นไฟล์ JPEG แบบองค์ประกอบเดียว ซึ่งมีขนาดเล็กกว่าภาพเดียวกันที่จัดเก็บเป็นภาพสี</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="สร้างภาพขนาดย่อและภาพตัวอย่าง">}}

<p>JPG เป็นรูปแบบมาตรฐานสำหรับรายการศึกษา (study list), รายงาน หรือหน้าเว็บ ซึ่งสถานที่เหล่านี้แทบไม่ต้องการความละเอียดเต็มรูปแบบ <code>RenderOptions.Viewport</code> จะปรับขนาดเฟรมให้พอดีกับขนาดที่คุณระบุและรักษาอัตราส่วนภาพไว้</p>

<div class="codeblock" id="code">
 <h3>สร้างภาพขนาดย่อ JPG ของภาพ DICOM - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>เฟรมขนาด 512 x 400 จะกลายเป็นภาพขนาดย่อขนาด 256 x 200 โดยโอเวอร์เลย์จะถูกปรับขนาดไปพร้อมกับภาพด้วย</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="เลือก Window สำหรับภาพ CT และ MR">}}

<p>ภาพ CT หรือ MR จัดเก็บระดับสีเทาไว้มากกว่าที่หน้าจอหรือไฟล์ JPG จะสามารถแสดงได้ ดังนั้น window จึงเป็นตัวกำหนดว่าช่วงใดของระดับสีเทาจะมองเห็นได้ โดยค่าเริ่มต้น ตัวเรนเดอร์จะใช้ window ที่จัดเก็บไว้ในไฟล์ ตั้งค่า <code>RenderOptions.Window</code> เพื่อใช้ window center และ window width ของคุณเอง:</p>

<div class="codeblock" id="code">
 <h3>แปลงสไลซ์ CT เป็น JPG ด้วย lung window - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p>หน้า <a href="/medical/net/dicom-to-png/">DICOM to PNG</a> แสดง CT window ทั่วไป, window ที่จัดเก็บไว้ในไฟล์ และตัวเลือกโอเวอร์เลย์ ตัวเลือกเดียวกันนี้ใช้ได้กับ JPG</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="แปลงทุกเฟรมของไฟล์ DICOM แบบหลายเฟรม">}}

<p>ลูปอัลตราซาวนด์, ชุดภาพหลอดเลือด (angiography runs) และออบเจกต์ CT และ MR แบบปรับปรุงจะเก็บหลายเฟรมไว้ในไฟล์เดียว <code>SaveImages</code> จะเขียนไฟล์ JPG หนึ่งไฟล์ต่อหนึ่งเฟรมและส่งคืนพาธของไฟล์เหล่านั้น:</p>

<div class="codeblock" id="code">
 <h3>แปลงไฟล์ DICOM แบบหลายเฟรมเป็นไฟล์ JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>หมายเลขเฟรมในชื่อไฟล์จะเริ่มต้นที่ 1 และเติมศูนย์นำหน้าเพื่อให้ไฟล์เรียงลำดับตามลำดับเฟรม หากต้องการแปลงเพียงเฟรมเดียว ให้ส่งดัชนีที่เริ่มต้นจากศูนย์: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code></p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="เขียน JPG ลงในสตรีม">}}

<p>เว็บแอปพลิเคชันไม่จำเป็นต้องมีไฟล์บนดิสก์ <code>SaveImage</code> และ <code>SaveImageAsync</code> ยังสามารถเขียนลงในสตรีมใดก็ได้ เช่น เนื้อหาของการตอบกลับ HTTP หรือ blob ในที่เก็บข้อมูลบนคลาวด์ สตรีมจะยังคงเปิดอยู่หลังจากการเรียกใช้</p>

<div class="codeblock" id="code">
 <h3>เขียนภาพตัวอย่าง JPG ของไฟล์ DICOM ลงในสตรีม - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="สิ่งที่ไฟล์ JPG บรรจุอยู่">}}

<p>JPG เป็นรูปภาพของเฟรมสำหรับให้คนดู ไม่ใช่สำเนาของข้อมูลพิกเซล DICOM:</p>

<ul>
<li>มีความละเอียด 8 บิตต่อตัวอย่าง ข้อมูล 12 หรือ 16 บิตที่ภาพ CT, MR หรือ X-ray จัดเก็บไว้จะถูกลดทอนลงเหลือ 256 ระดับของ window ที่เลือก</li>
<li>การบีบอัด JPEG เป็นแบบสูญเสียข้อมูล (lossy) ในทุกการตั้งค่าคุณภาพ</li>
<li>แอตทริบิวต์ของผู้ป่วยและการศึกษา (patient and study attributes) ของไฟล์ DICOM จะไม่ถูกเขียนลงใน JPG</li>
<li>ตัวเข้ารหัส JPEG รองรับขนาดสูงสุด 65500 พิกเซลในแต่ละด้าน ดังนั้นเฟรมที่ใหญ่กว่านี้จึงต้องใช้ viewport หรือรูปแบบไฟล์อื่น</li>
</ul>

<p>ใช้ JPG สำหรับภาพตัวอย่าง, รายงาน, สื่อการสอน และหน้าเว็บ เมื่อต้องรักษาทุกพิกเซลของเฟรมที่เรนเดอร์ไว้ตามเดิม ให้บันทึกเป็น <a href="/medical/net/dicom-to-png/">PNG</a> เมื่อค่าที่จัดเก็บไว้เองมีความสำคัญ ให้เก็บข้อมูลไว้ในรูปแบบ DICOM</p>

<p>หากไม่มีไลเซนส์ ไลบรารีจะทำงานในโหมดประเมินผลและวาดลายน้ำลงบนทุกภาพ <a href="https://purchase.aspose.com/temporary-license">ไลเซนส์ชั่วคราว</a> จะช่วยลบลายน้ำออกสำหรับการทดลองใช้งาน</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="ไฟล์ JPG หรือ JPEG ภายใน DICOM">}}

<p>"DICOM to JPG" มีสองความหมาย และต้องใช้การเรียกใช้ที่แตกต่างกัน:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>สิ่งที่คุณต้องการ</th>
<th>ผลลัพธ์</th>
<th>การเรียกใช้</th>
</tr>
</thead>
<tbody>
<tr><td>รูปภาพสำหรับเบราว์เซอร์, รายงาน หรืออีเมล</td><td>ไฟล์ <code>.jpg</code> ที่ไม่มีแอตทริบิวต์ DICOM</td><td><code>SaveImage</code>, หน้านี้</td></tr>
<tr><td>ไฟล์ DICOM ขนาดเล็กกว่าที่ PACS ยังคงยอมรับ</td><td>ไฟล์ <code>.dcm</code> ที่มีข้อมูลพิกเซลแบบบีบอัด JPEG และแอตทริบิวต์ทั้งหมด</td><td><code>Transcode</code>, ดู <a href="/medical/net/dicom-transfer-syntax-conversion/">การแปลง transfer syntax</a></td></tr>
</tbody>
</table>

<p><code>SaveImage</code> เขียนรูปแบบภาพอื่น ๆ ในลักษณะเดียวกัน: <code>.png</code>, <code>.bmp</code> และ <code>.jxl</code> (JPEG XL) จะถูกเลือกตามนามสกุลของพาธ เช่นเดียวกับ <code>.jpg</code></p>

<p>สำหรับทิศทางตรงกันข้าม คือภาพถ่ายหรือภาพสแกน JPG ที่จัดเก็บไว้ในไฟล์ DICOM โปรดดูที่ <a href="/medical/net/jpg-to-dicom/">JPG to DICOM</a></p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="แหล่งข้อมูลการเรียนรู้" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="เอกสารประกอบ" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="คู่มือนักพัฒนา" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="เอกสารอ้างอิง API" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="การสนับสนุนผลิตภัณฑ์" tabId="support" >}}
{{< blocks/products/pf/slr-element name="การสนับสนุนฟรี" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="การสนับสนุนแบบชำระเงิน" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="บล็อก" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="ทำไมต้อง Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="รายชื่อลูกค้า" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="เรื่องราวความสำเร็จ" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
