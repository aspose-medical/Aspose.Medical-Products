---
title: แปลง DICOM เป็น PNG ใน C# .NET | Aspose.Medical
weight: 11000
description: แปลง DICOM เป็น PNG ใน C# ไฟล์ PNG แบบไม่สูญเสียข้อมูลของเฟรมที่เรนเดอร์ ทั้งแบบระดับสีเทาหรือสี พร้อมกำหนด CT window เอง เปิดหรือปิด overlay และสร้างหนึ่งไฟล์ต่อหนึ่งเฟรมสำหรับภาพหลายเฟรม
aliases:
  - /th/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="แปลง DICOM เป็น PNG ใน .NET C#" h2="บันทึกเฟรม DICOM เป็นไฟล์ PNG แบบไม่สูญเสียข้อมูลได้ในการเรียกใช้ครั้งเดียว เฟรมระดับสีเทาจะกลายเป็น PNG ระดับสีเทา และไลบรารีจะเขียนไฟล์โดยไม่ต้องใช้ไลบรารีจัดการภาพอื่นใด" logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="แปลง DICOM เป็น PNG ในการเรียกใช้ครั้งเดียว">}}

<p><strong>Aspose.Medical for .NET</strong> เรนเดอร์เฟรม DICOM และเขียนเป็นไฟล์ PNG ด้วยเมธอดเดียวคือ <code>DicomFile.SaveImage</code> ตัวเข้ารหัส PNG เป็นส่วนหนึ่งของไลบรารีตั้งแต่เวอร์ชัน 26.11 ดังนั้นการแปลงจึงไม่จำเป็นต้องใช้ <code>System.Drawing</code>, SkiaSharp หรือ ImageSharp</p>

<div class="codeblock" id="code">
 <h3>แปลงไฟล์ DICOM เป็น PNG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>PNG เป็นรูปแบบที่ไม่สูญเสียข้อมูล ดังนั้นไฟล์จึงเก็บพิกเซลที่ตัวเรนเดอร์สร้างขึ้นไว้อย่างครบถ้วน: ไม่มีบล็อกอาร์ติแฟกต์รอบโครงสร้างขนาดเล็ก ข้อความ overlay คมชัด และขอบภาพสะอาดตาสำหรับการวิเคราะห์ภาพ เฟรมที่ไม่มีสีจะถูกเขียนเป็น PNG ระดับสีเทา 8 บิต และเฟรมสี เช่น อัลตราซาวนด์ดอปเปลอร์สีหรือภาพถ่าย จะถูกเขียนเป็น PNG แบบ RGB 8 บิต</p>

<p>ตัวเรนเดอร์จะถอดรหัสข้อมูลพิกเซลของ transfer syntax ใดๆ ที่ไลบรารีรองรับ ใช้ Modality LUT และ window จัดการการตีความทางโฟโตเมตริก และวาด overlay ส่วนต่างๆ ด้านล่างแสดงวิธีควบคุมแต่ละขั้นตอนเหล่านี้</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="เรนเดอร์ CT Windows เป็น PNG">}}

<p>Window จะเลือกช่วงของค่าที่จะมองเห็นได้ ภาพตัดขวาง CT หนึ่งภาพให้ผลลัพธ์ที่แตกต่างกันมากเมื่อใช้ window สำหรับเนื้อเยื่ออ่อน ปอด และกระดูก โดย <code>RenderOptions.Window</code> จะกำหนด window สำหรับแต่ละไฟล์ที่คุณบันทึก:</p>

<div class="codeblock" id="code">
 <h3>บันทึกภาพตัดขวาง CT หนึ่งภาพเป็น PNG ด้วยสาม window - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>การตั้งค่า window ที่ซอฟต์แวร์รังสีวิทยามักมีให้สำหรับ CT:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>เนื้อเยื่อ</th>
<th>Window Center</th>
<th>Window Width</th>
</tr>
</thead>
<tbody>
<tr><td>เนื้อเยื่ออ่อน</td><td>40</td><td>400</td></tr>
<tr><td>ปอด</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>กระดูก</td><td>400</td><td>1800</td></tr>
<tr><td>สมอง</td><td>40</td><td>80</td></tr>
<tr><td>ตับ</td><td>60</td><td>150</td></tr>
<tr><td>เมดิแอสตินัม</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>Window จะถูกนำไปใช้หลังจาก Modality LUT ดังนั้นค่า center และ width จึงอยู่ในหน่วยของแอตทริบิวต์ Window Center ของไฟล์ อาร์กิวเมนต์ที่สามของ <code>VoiWindow</code> จะเลือกฟังก์ชันตามมาตรฐาน DICOM: <code>VoiLutFunction.Linear</code> (ค่าเริ่มต้น), <code>LinearExact</code> หรือ <code>Sigmoid</code> โดย window จะเปลี่ยนเฉพาะภาพระดับสีเทาเท่านั้น</p>

<p>ไฟล์หนึ่งไฟล์สามารถเก็บ window ของตัวเองได้หลายค่า <code>WindowIndex</code> จะเลือกหนึ่งในนั้นตามตำแหน่ง:</p>

<div class="codeblock" id="code">
 <h3>ใช้ window ที่สองที่เก็บไว้ในไฟล์ DICOM - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>การเรนเดอร์จะโยน <code>MedicalApiException</code> เมื่อไฟล์ไม่ได้เก็บ window ไว้ที่ดัชนีนั้น หากไม่มีตัวเลือกเหล่านี้ ตัวเรนเดอร์จะใช้ VOI LUT หรือ window แรกของไฟล์ เมื่อไฟล์ไม่ได้เก็บทั้งสองอย่าง ภาพที่มีจำนวนบิตที่จัดเก็บมากกว่า 8 บิตจะถูกเรนเดอร์จากค่าที่น้อยที่สุดไปยังค่าที่มากที่สุดของเฟรม</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="แสดงหรือซ่อน DICOM Overlays">}}

<p>เลเยอร์ overlay ใช้เก็บคำอธิบายประกอบ การวัด และบริเวณที่สนใจ ตัวเรนเดอร์จะวาดเป็นสีขาวโดยค่าเริ่มต้น ซ่อนไว้สำหรับการวิเคราะห์ภาพ หรือเลือกสีที่โดดเด่นบนภาพ:</p>

<div class="codeblock" id="code">
 <h3>แปลง DICOM เป็น PNG แบบมีและไม่มี overlay - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="แปลงไฟล์ DICOM แบบหลายเฟรมเป็นไฟล์ PNG">}}

<p><code>SaveImages</code> จะเขียน PNG หนึ่งไฟล์ต่อหนึ่งเฟรม เวอร์ชันอะซิงโครนัสรับ cancellation token ซึ่งจำเป็นสำหรับซีรีส์ขนาดยาวหรือบริการ:</p>

<div class="codeblock" id="code">
 <h3>บันทึกทุกเฟรมของไฟล์ DICOM เป็น PNG - C#</h3>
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

<p>ไฟล์จะถูกเขียนทีละเฟรม หากต้องการแปลงเฟรมเดียว ให้เรียกใช้ <code>SaveImage</code> พร้อมดัชนีที่เริ่มจากศูนย์: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code></p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="ระดับการบีบอัด PNG และประเภทสี">}}

<p>ส่ง <code>PngImageEncoder</code> เพื่อเปลี่ยนวิธีการเขียน PNG พิกเซลจะเหมือนกันในทุกระดับการบีบอัด มีเพียงขนาดไฟล์และเวลาที่ใช้เท่านั้นที่แตกต่างกัน</p>

<div class="codeblock" id="code">
 <h3>บันทึกเฟรม DICOM เป็น PNG พร้อมการตั้งค่าตัวเข้ารหัส - C#</h3>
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

<p>ปล่อยให้ <code>DetectGrayscale</code> เป็นค่าเริ่มต้น <code>true</code> เพื่อรับไฟล์ PNG แบบช่องสัญญาณเดียวสำหรับเฟรมระดับสีเทา ตั้งค่าเป็น <code>false</code> เมื่อขั้นตอนถัดไปของไปป์ไลน์ของคุณต้องการอินพุตแบบ RGB สำหรับทุกไฟล์</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="เรนเดอร์ครั้งเดียว บันทึกได้หลายรูปแบบ">}}

<p><code>SaveImage</code> จะเรนเดอร์เฟรมทุกครั้งที่เรียกใช้ เมื่อต้องการเฟรมเดียวในหลายรูปแบบ ให้เรนเดอร์ครั้งเดียวด้วย <code>RenderImage</code> แล้วบันทึกภาพได้บ่อยเท่าที่ต้องการ:</p>

<div class="codeblock" id="code">
 <h3>บันทึกเฟรมที่เรนเดอร์แล้วหนึ่งเฟรมเป็น PNG, JPG และ JPEG XL - C#</h3>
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

<p>การเรียกใช้เดียวกันนี้ยังเขียนไฟล์ <code>.bmp</code> ได้ด้วย ภาพที่เรนเดอร์ยังช่วยให้เข้าถึงพิกเซลได้โดยตรงผ่าน <code>CopyPixelsTo</code> และ <code>AccessPixelRows</code> สำหรับกรณีที่โค้ดของคุณทำงานกับพิกเซลเหล่านั้น</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="สิ่งที่ไฟล์ PNG ประกอบด้วย">}}

<p>PNG เป็นสำเนาแบบไม่สูญเสียข้อมูลของเฟรมที่เรนเดอร์ ซึ่งเป็นภาพที่โปรแกรมดูแสดงด้วย window ที่เลือก มีความละเอียด 8 บิตต่อตัวอย่าง ภาพ CT, MR หรือ X-ray เก็บข้อมูล 12 หรือ 16 บิต และค่าที่อยู่นอก window จะไม่อยู่ใน PNG ไฟล์นี้ยังไม่มีแอตทริบิวต์ของผู้ป่วยหรือการตรวจ และไม่มีความโปร่งใส</p>

<p>ด้วยเหตุนี้ PNG จึงเหมาะสำหรับรายงาน สิ่งพิมพ์ ไฟล์การสอน หน้าเว็บ และอินพุตของการวิเคราะห์ภาพที่ทำงานกับภาพ 8 บิต เมื่อต้องการค่าที่จัดเก็บไว้จริง เช่น สำหรับการวัดในหน่วย Hounsfield units ให้เก็บข้อมูลไว้ในรูปแบบ DICOM <a href="/medical/net/dicom-transfer-syntax-conversion/">หน้าการแปลง transfer syntax</a> แสดงวิธีทำให้ไฟล์ DICOM มีขนาดเล็กลงโดยไม่สูญเสียข้อมูลแม้แต่บิตเดียว</p>

<p>หากไม่มีไลเซนส์ ไลบรารีจะทำงานในโหมดประเมินผลและวาดลายน้ำลงบนทุกภาพ <a href="https://purchase.aspose.com/temporary-license">ไลเซนส์ชั่วคราว</a> จะช่วยลบลายน้ำออกเพื่อการทดลองใช้</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG หรือ JPG สำหรับภาพ DICOM">}}

<table class="table table-bordered">
<thead>
<tr>
<th>คำถาม</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>เฟรมที่เรนเดอร์ถูกเก็บไว้แบบพิกเซลต่อพิกเซลหรือไม่?</td><td>ใช่ PNG ไม่สูญเสียข้อมูล</td><td>ไม่ JPEG สูญเสียข้อมูลในทุกระดับคุณภาพ</td></tr>
<tr><td>ไฟล์มีขนาดใหญ่แค่ไหน?</td><td>ใหญ่กว่า</td><td>เล็กกว่า และคุณเลือกคุณภาพได้</td></tr>
<tr><td>เฟรมระดับสีเทาถูกจัดเก็บด้วยช่องสัญญาณเดียวหรือไม่?</td><td>ใช่</td><td>ใช่</td></tr>
<tr><td>เหมาะกับงานแบบไหน?</td><td>รายงาน สิ่งพิมพ์ การวิเคราะห์ภาพ overlay ที่มีข้อความขนาดเล็ก</td><td>ภาพขนาดย่อ ภาพตัวอย่าง หน้าเว็บ</td></tr>
</tbody>
</table>

<p>ทั้งสองรูปแบบมาจากตัวเรนเดอร์เดียวกัน ดังนั้นตัวเลือก window, overlay และ viewport ในหน้านี้จึงใช้ได้กับทั้งคู่ <a href="/medical/net/dicom-to-jpg/">หน้า DICOM เป็น JPG</a> ครอบคลุมการตั้งค่าคุณภาพ JPEG ภาพขนาดย่อ และการเขียนไปยังสตรีม</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="แหล่งเรียนรู้" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="เอกสารประกอบ" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="คู่มือนักพัฒนา" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="เอกสารอ้างอิง API" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="การสนับสนุนผลิตภัณฑ์" tabId="support" >}}
{{< blocks/products/pf/slr-element name="การสนับสนุนฟรี" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="การสนับสนุนแบบมีค่าใช้จ่าย" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="บล็อก" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="ทำไมต้อง Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="รายชื่อลูกค้า" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="เรื่องราวความสำเร็จ" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
