---
title: 在 C# .NET 中将 JPG 转换为 DICOM | Aspose.Medical
weight: 8000
description: 在 C# 中将 JPG 转换为 DICOM。无需重新压缩即可将 JPEG 照片或扫描件存储到 DICOM Secondary Capture 文件中，并添加患者和检查属性。
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="在 .NET C# 中将 JPG 转换为 DICOM" h2="将 JPG 照片或扫描件放入 DICOM Secondary Capture 文件中。JPEG 数据按原样写入文件，因此图像不会有任何损失，且文件体积保持小巧。" logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="无损重压缩将 JPG 转换为 DICOM">}}

<p><strong>Aspose.Medical for .NET</strong> 无需任何其他图像处理库，即可在 C# 中从 JPG 文件创建 DICOM 文件。DICOM 可以容纳 JPEG 压缩的像素数据，因此 JPG 文件的字节会原封不动地成为 DICOM 文件的像素数据。图像不会被再次解码和编码：查看器显示的像素与 JPG 相同，而 DICOM 文件仅比 JPG 大约 1 KB。</p>

<p>JPG 文件仅包含图像。而 DICOM 文件还会说明图像是什么以及它是如何存储的。本示例构建了一个 Secondary Capture 图像，即用于非扫描仪生成图像的 DICOM 对象：例如皮肤或伤口照片、内窥镜快照、扫描的胶片和文档。</p>

<div class="codeblock" id="code">
 <h3>将 JPG 文件转换为 DICOM - C#</h3>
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

<p>描述图像的属性必须与 JPG 文件匹配。请为您的图像设置这些属性：</p>

<table class="table table-bordered">
<thead>
<tr>
<th>属性</th>
<th>彩色 JPG</th>
<th>灰度 JPG</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>图像的像素尺寸</td><td>图像的像素尺寸</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code>，或者当 JPG 保存时未进行色度子采样时为 <code>YbrFull</code></td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>未设置</td></tr>
</tbody>
</table>

<p>某些 DICOM 接收端仅接受未压缩的像素数据。<code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> 会返回文件的未压缩副本，<a href="/medical/net/dicom-transfer-syntax-conversion/">传输语法转换</a>页面展示了其他格式。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="添加患者和检查属性">}}

<p>PACS 根据患者和检查属性对图像进行归档。请在保存文件之前将它们添加到数据集中：</p>

<div class="codeblock" id="code">
 <h3>添加患者和检查属性 - C#</h3>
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

<p>请在文本值之前设置 <code>SpecificCharacterSet</code>。如果不设置，文件将使用默认的 DICOM 字符集，ASCII 之外的字符将被保存为问号。日期使用 DICOM 格式 <code>yyyyMMdd</code>，时间使用格式 <code>HHmmss</code>。</p>

<p>当图像属于已存在的检查时，请为其提供该检查的 Study Instance UID 和患者属性。这样 PACS 就会将该图像作为新序列显示在同一次检查中。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="关于 JPG 文件的注意事项">}}

<ul>
<li><strong>仅限 Baseline JPEG。</strong>JPEG Baseline 传输语法支持每样本 8 位的基线 JPEG，即相机、手机和扫描仪写入的类型。本示例不会检查文件格式，因此请先将网站上常见的渐进式 JPEG 或 CMYK JPEG 保存为基线 JPEG。</li>
<li><strong>方向。</strong>手机或相机可能会将图像侧向存储，并在 Exif 数据中记录旋转信息。DICOM 查看器不读取 Exif，因此会侧向显示此类图像。请在转换前旋转图像。</li>
<li><strong>Exif 数据保留在文件中。</strong>JPEG 流会连同其 Exif 块（包括日期、设备以及有时包含的 GPS 位置）一起完整存储。<a href="/medical/net/anonymization/">DICOM 匿名化</a>仅更改 DICOM 属性，不会触及此数据块，因此当文件必须匿名时，请先从 JPG 中移除 Exif 数据。</li>
<li><strong>图像仍为有损格式。</strong>无论采用何种传输语法，将 JPG 存储到 DICOM 中都无法恢复 JPEG 压缩所丢失的细节。</li>
</ul>

<p>要检查结果，请使用 <code>DicomFile.Open</code> 打开文件，并按照 <a href="/medical/net/dicom-to-png/">DICOM 转 PNG</a> 页面所示进行渲染。要将其存储到 PACS 中，请使用 C-STORE（<a href="/medical/net/dicom-networking/">DICOM 网络传输</a>）或 STOW-RS（<a href="/medical/net/dicomweb-client/">DICOMweb 客户端</a>）发送。</p>

<p>在没有许可证的情况下，该库将以评估模式运行：它会将患者姓名、患者 ID 和设备属性替换为许可证消息，且转码功能不可用。<a href="https://purchase.aspose.com/temporary-license">临时许可证</a>可解除这些限制以供试用。</p>

<p>如需反向操作，即将 DICOM 图像转换为 JPG 图片，请参阅 <a href="/medical/net/dicom-to-jpg/">DICOM 转 JPG</a>。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="学习资源" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="文档" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="开发指南" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
{{< blocks/products/pf/slr-element name="API 参考" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="产品支持" tabId="support" >}}
{{< blocks/products/pf/slr-element name="免费支持" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="付费支持" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="博客" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="为什么选择 Aspose.Medical for .NET？" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="客户列表" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="成功案例" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
