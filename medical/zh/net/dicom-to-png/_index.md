---
title: 在 C# .NET 中将 DICOM 转换为 PNG | Aspose.Medical
weight: 11000
description: 在 C# 中将 DICOM 转换为 PNG。生成渲染帧的无损 PNG 文件（灰度或彩色），支持自定义 CT 窗宽窗位、开启或关闭叠加层，以及为多帧图像的每一帧生成单独文件。
aliases:
  - /zh/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="在 .NET C# 中将 DICOM 转换为 PNG" h2="只需一次调用即可将 DICOM 帧保存为无损 PNG 文件。灰度帧将保存为灰度 PNG，且库无需任何其他图像处理库即可直接写入文件。" logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="一次调用将 DICOM 转换为 PNG">}}

<p><strong>Aspose.Medical for .NET</strong> 使用单个方法 <code>DicomFile.SaveImage</code> 即可渲染 DICOM 帧并将其写入 PNG 文件。自 26.11 版本起，PNG 编码器已内置于库中，因此转换过程无需依赖 <code>System.Drawing</code>、SkiaSharp 或 ImageSharp。</p>

<div class="codeblock" id="code">
 <h3>将 DICOM 文件转换为 PNG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>PNG 是无损格式，因此文件会精确保存渲染器生成的像素：精细结构周围没有块状伪影，叠加文本清晰锐利，边缘干净利落，非常适合图像分析。无色彩信息的帧将写入为 8 位灰度 PNG，而彩色帧（例如彩色多普勒超声或照片）将写入为 8 位 RGB PNG。</p>

<p>渲染器会解码库支持的任何传输语法的像素数据，应用 Modality LUT 和窗宽窗位，处理光度学解释（photometric interpretation），并绘制叠加层（overlays）。下文将介绍如何控制这些步骤。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="将 CT 窗宽窗位渲染为 PNG">}}

<p>窗宽窗位（window）用于选择可见的像素值范围。同一张 CT 切片在软组织窗、肺窗和骨窗下会呈现截然不同的图像，<code>RenderOptions.Window</code> 可为保存的每个文件设置窗宽窗位：</p>

<div class="codeblock" id="code">
 <h3>使用三种窗宽窗位将单个 CT 切片保存为 PNG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>放射科软件通常为 CT 提供的窗宽窗位设置如下：</p>

<table class="table table-bordered">
<thead>
<tr>
<th>组织</th>
<th>窗位（Window Center）</th>
<th>窗宽（Window Width）</th>
</tr>
</thead>
<tbody>
<tr><td>软组织</td><td>40</td><td>400</td></tr>
<tr><td>肺</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>骨</td><td>400</td><td>1800</td></tr>
<tr><td>脑</td><td>40</td><td>80</td></tr>
<tr><td>肝</td><td>60</td><td>150</td></tr>
<tr><td>纵隔</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>窗宽窗位在 Modality LUT 之后应用，因此窗位和窗宽的单位与文件中的 Window Center 属性一致。<code>VoiWindow</code> 的第三个参数用于选择 DICOM 标准的函数：<code>VoiLutFunction.Linear</code>（默认）、<code>LinearExact</code> 或 <code>Sigmoid</code>。窗宽窗位仅对灰度图像有效。</p>

<p>一个文件自身可以存储多个窗宽窗位。<code>WindowIndex</code> 可按位置选择其中之一：</p>

<div class="codeblock" id="code">
 <h3>使用 DICOM 文件中存储的第二个窗宽窗位 - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>如果文件在该索引处未存储窗宽窗位，渲染会抛出 <code>MedicalApiException</code>。如果不指定这些选项，渲染器会使用文件中的 VOI LUT 或第一个窗宽窗位。如果文件两者均未存储，则存储位数超过 8 位的图像将按帧的最小值到最大值范围进行渲染。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="显示或隐藏 DICOM 叠加层">}}

<p>叠加层平面（Overlay planes）承载了标注、测量值和感兴趣区域（ROI）。渲染器默认将其绘制为白色。您可以将其隐藏以便进行图像分析，或选择在图像上更醒目的颜色：</p>

<div class="codeblock" id="code">
 <h3>在包含或不包含叠加层的情况下将 DICOM 转换为 PNG - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="将多帧 DICOM 文件转换为多个 PNG 文件">}}

<p><code>SaveImages</code> 会为每一帧写入一个 PNG 文件。异步版本支持传入取消令牌（cancellation token），这对于长序列或后台服务非常有用：</p>

<div class="codeblock" id="code">
 <h3>将 DICOM 文件的每一帧保存为 PNG - C#</h3>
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

<p>文件按帧逐个写入。要转换单个帧，请调用 <code>SaveImage</code> 并传入从零开始的帧索引：<code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG 压缩级别与颜色类型">}}

<p>传入 <code>PngImageEncoder</code> 可更改 PNG 的写入方式。在任何压缩级别下，像素内容都完全相同，变化的仅是文件大小和耗时。</p>

<div class="codeblock" id="code">
 <h3>使用编码器设置将 DICOM 帧保存为 PNG - C#</h3>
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

<p>将 <code>DetectGrayscale</code> 保留为默认值 <code>true</code>，可为灰度帧生成单通道 PNG 文件。如果流水线的下一步要求所有文件均为 RGB 输入，请将其设置为 <code>false</code>。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="一次渲染，保存为多种格式">}}

<p><code>SaveImage</code> 每次调用都会重新渲染帧。当需要将同一帧保存为多种格式时，可使用 <code>RenderImage</code> 渲染一次，然后按需多次保存图像：</p>

<div class="codeblock" id="code">
 <h3>将单个渲染帧保存为 PNG、JPG 和 JPEG XL - C#</h3>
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

<p>同样的调用也可用于写入 <code>.bmp</code> 文件。渲染后的图像还可通过 <code>CopyPixelsTo</code> 和 <code>AccessPixelRows</code> 直接访问其像素，方便您使用自定义代码进行处理。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG 文件包含哪些内容">}}

<p>PNG 是渲染帧的无损副本，即查看器在所选窗宽窗位下显示的图像。它采用每样本 8 位（8 bits per sample）。CT、MR 或 X 射线图像通常存储 12 位或 16 位数据，窗宽窗位之外的数值不会包含在 PNG 中。该文件也不包含患者或检查属性，且不包含透明通道。</p>

<p>因此，PNG 非常适合报告、出版物、教学资料、网页以及基于 8 位图像的图像分析输入。如果需要使用原始存储值本身（例如以 Hounsfield 单位进行测量），请将数据保留在 DICOM 格式中。<a href="/medical/net/dicom-transfer-syntax-conversion/">传输语法转换页面</a>介绍了如何在不丢失任何比特的情况下减小 DICOM 文件体积。</p>

<p>在没有许可证的情况下，库将以评估模式运行，并在每张图像上绘制水印。使用<a href="https://purchase.aspose.com/temporary-license">临时许可证</a>即可在试用期间移除水印。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="DICOM 图像选择 PNG 还是 JPG">}}

<table class="table table-bordered">
<thead>
<tr>
<th>问题</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>是否逐像素保留渲染帧？</td><td>是，PNG 是无损格式</td><td>否，JPEG 在任何质量设置下均为有损格式</td></tr>
<tr><td>文件有多大？</td><td>较大</td><td>较小，且可自定义压缩质量</td></tr>
<tr><td>灰度帧是否以单通道存储？</td><td>是</td><td>是</td></tr>
<tr><td>适用场景有哪些？</td><td>报告、出版物、图像分析、含精细文字的叠加层</td><td>缩略图、预览、网页</td></tr>
</tbody>
</table>

<p>两种格式均来自同一渲染器，因此本页介绍的窗宽窗位、叠加层和视口（viewport）选项对两者均适用。<a href="/medical/net/dicom-to-jpg/">DICOM 转 JPG 页面</a>介绍了 JPEG 质量设置、缩略图以及写入流（stream）的方法。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="学习资源" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="文档" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="开发人员指南" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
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
