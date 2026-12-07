---
title: แปลง JPG เป็น DICOM ใน C# .NET | Aspose.Medical
weight: 8000
description: แปลง JPG เป็น DICOM ใน C# จัดเก็บภาพถ่ายหรือภาพสแกน JPEG ลงในไฟล์ DICOM Secondary Capture โดยไม่ต้องบีบอัดซ้ำ และเพิ่มแอตทริบิวต์ของผู้ป่วยและการศึกษา
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="แปลง JPG เป็น DICOM ใน .NET C#" h2="นำภาพถ่ายหรือภาพสแกน JPG ใส่ลงในไฟล์ DICOM Secondary Capture ข้อมูล JPEG จะถูกบันทึกลงในไฟล์ตามเดิม ทำให้ภาพไม่สูญเสียรายละเอียดและไฟล์ยังคงมีขนาดเล็ก" logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="แปลง JPG เป็น DICOM โดยไม่ต้องบีบอัดซ้ำ">}}

<p><strong>Aspose.Medical for .NET</strong> สร้างไฟล์ DICOM จากไฟล์ JPG ใน C# โดยไม่ต้องใช้ไลบรารีประมวลผลภาพอื่นใด DICOM สามารถเก็บข้อมูลพิกเซลที่บีบอัดแบบ JPEG ได้ ดังนั้นไบต์ของไฟล์ JPG จึงกลายเป็นข้อมูลพิกเซลของไฟล์ DICOM โดยไม่มีการเปลี่ยนแปลง ภาพจะไม่ถูกถอดรหัสและเข้ารหัสซ้ำ: โปรแกรมแสดงผลจะแสดงพิกเซลเดียวกันกับไฟล์ JPG และไฟล์ DICOM จะมีขนาดใหญ่กว่าไฟล์ JPG ประมาณหนึ่งกิโลไบต์</p>

<p>ไฟล์ JPG เก็บเพียงรูปภาพเท่านั้น แต่ไฟล์ DICOM ยังระบุด้วยว่าภาพนั้นคืออะไรและจัดเก็บอย่างไร ตัวอย่างนี้สร้างภาพ Secondary Capture ซึ่งเป็นออบเจ็กต์ DICOM สำหรับภาพที่ไม่ได้มาจากเครื่องสแกน เช่น ภาพถ่ายผิวหนังหรือบาดแผล ภาพถ่ายจากการส่องกล้อง ฟิล์มสแกน และเอกสารสแกน</p>

<div class="codeblock" id="code">
 <h3>แปลงไฟล์ JPG เป็น DICOM - C#</h3>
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

<p>แอตทริบิวต์ที่อธิบายภาพต้องตรงกับไฟล์ JPG กำหนดค่าเหล่านี้สำหรับภาพของคุณ:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>คุณสมบัติ</th>
<th>JPG สี</th>
<th>JPG ระดับสีเทา (Grayscale)</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>ขนาดของภาพเป็นพิกเซล</td><td>ขนาดของภาพเป็นพิกเซล</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code> หรือ <code>YbrFull</code> เมื่อบันทึก JPG โดยไม่มีการลดทอนความละเอียดสี (chroma subsampling)</td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>ไม่ได้กำหนด</td></tr>
</tbody>
</table>

<p>ตัวรับ DICOM บางระบบรับเฉพาะข้อมูลพิกเซลที่ไม่ได้บีบอัด <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> จะส่งคืนสำเนาไฟล์ที่ไม่ได้บีบอัด และหน้า<a href="/medical/net/dicom-transfer-syntax-conversion/">การแปลง transfer syntax</a> จะแสดงรูปแบบอื่นๆ</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="เพิ่มแอตทริบิวต์ของผู้ป่วยและการศึกษา">}}

<p>ระบบ PACS จัดเก็บภาพตามแอตทริบิวต์ของผู้ป่วยและการศึกษา เพิ่มแอตทริบิวต์เหล่านี้ลงในชุดข้อมูลก่อนที่คุณจะบันทึกไฟล์:</p>

<div class="codeblock" id="code">
 <h3>เพิ่มแอตทริบิวต์ของผู้ป่วยและการศึกษา - C#</h3>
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

<p>กำหนด <code>SpecificCharacterSet</code> ก่อนค่าข้อความ หากไม่กำหนด ไฟล์จะใช้ชุดอักขระเริ่มต้นของ DICOM และตัวอักษรที่อยู่นอก ASCII จะถูกบันทึกเป็นเครื่องหมายคำถาม วันที่ใช้รูปแบบ DICOM <code>yyyyMMdd</code> และเวลาใช้รูปแบบ <code>HHmmss</code></p>

<p>เมื่อภาพเป็นของการศึกษาที่มีอยู่แล้ว ให้ระบุ Study Instance UID และแอตทริบิวต์ของผู้ป่วยของการศึกษานั้น จากนั้น PACS จะแสดงภาพในการศึกษาเดียวกันเป็นซีรีส์ใหม่</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="สิ่งที่ควรรู้เกี่ยวกับไฟล์ JPG">}}

<ul>
<li><strong>รองรับเฉพาะ Baseline JPEG</strong> transfer syntax แบบ JPEG Baseline เก็บข้อมูล baseline JPEG ที่มีความละเอียด 8 บิตต่อตัวอย่าง ซึ่งเป็นรูปแบบที่กล้อง โทรศัพท์ และเครื่องสแกนบันทึก ตัวอย่างนี้ไม่ได้ตรวจสอบไฟล์ ดังนั้นควรบันทึก progressive JPEG ที่พบได้ทั่วไปบนเว็บไซต์ หรือ CMYK JPEG ให้เป็น baseline JPEG ก่อน</li>
<li><strong>การวางแนวของภาพ</strong> โทรศัพท์หรือกล้องอาจบันทึกภาพในลักษณะตะแคงและบันทึกการหมุนไว้ในข้อมูล Exif โปรแกรมดู DICOM ไม่อ่าน Exif จึงอาจแสดงภาพดังกล่าวในลักษณะตะแคง โปรดหมุนภาพให้ถูกต้องก่อนทำการแปลง</li>
<li><strong>ข้อมูล Exif ยังคงอยู่ในไฟล์</strong> สตรีม JPEG จะถูกจัดเก็บไว้ทั้งหมดพร้อมกับบล็อก Exif: วันที่ อุปกรณ์ และบางครั้งอาจมีตำแหน่ง GPS <a href="/medical/net/anonymization/">การทำให้เป็นนิรนามของ DICOM</a> จะแก้ไขเฉพาะแอตทริบิวต์ของ DICOM และไม่แตะต้องบล็อกนี้ ดังนั้นควรลบข้อมูลนี้ออกจาก JPG ก่อนเมื่อต้องทำให้ไฟล์เป็นนิรนาม</li>
<li><strong>ภาพยังคงมีการสูญเสียข้อมูล (lossy)</strong> การจัดเก็บ JPG ใน DICOM ไม่สามารถกู้คืนรายละเอียดที่การบีบอัด JPEG ลบออกไปได้ ไม่ว่าจะใช้ transfer syntax ใดก็ตาม</li>
</ul>

<p>หากต้องการตรวจสอบผลลัพธ์ ให้เปิดไฟล์ด้วย <code>DicomFile.Open</code> และเรนเดอร์ตามที่แสดงในหน้า <a href="/medical/net/dicom-to-png/">DICOM to PNG</a> หากต้องการจัดเก็บใน PACS ให้ส่งด้วย C-STORE (<a href="/medical/net/dicom-networking/">DICOM networking</a>) หรือด้วย STOW-RS (<a href="/medical/net/dicomweb-client/">DICOMweb client</a>)</p>

<p>หากไม่มีใบอนุญาต ไลบรารีจะทำงานในโหมดประเมินผล: โดยจะแทนที่ชื่อผู้ป่วย รหัสผู้ป่วย และแอตทริบิวต์ของอุปกรณ์ด้วยข้อความใบอนุญาต และจะไม่สามารถใช้งานการแปลงรหัส (transcoding) ได้ <a href="https://purchase.aspose.com/temporary-license">ใบอนุญาตชั่วคราว</a> จะช่วยปลดล็อกข้อจำกัดเหล่านี้สำหรับการทดลองใช้งาน</p>

<p>สำหรับทิศทางตรงกันข้าม คือการสร้างภาพ JPG จากภาพ DICOM โปรดดูที่ <a href="/medical/net/dicom-to-jpg/">DICOM to JPG</a></p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="แหล่งข้อมูลการเรียนรู้" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="เอกสารประกอบ" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="คู่มือนักพัฒนา" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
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
