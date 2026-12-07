---
title: 在 C# .NET 中将 DICOM 转换为 JPG | Aspose.Medical
weight: 7000
description: 在 C# 中通过单次调用将 DICOM 转换为 JPG。支持设置 JPEG 质量、窗宽窗位和图像尺寸，转换多帧文件的每一帧，并直接写入文件或流，无需任何其他图像处理库。
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="在 .NET C# 中将 DICOM 转换为 JPG" h2="通过单次调用将 DICOM 帧保存为 JPEG 文件。该库自身负责渲染帧并编码 JPEG，因此项目无需引入任何其他图像处理库。" logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="单次调用实现 DICOM 转 JPG">}}

<p><strong>Aspose.Medical for .NET</strong> 只需一个方法即可将 DICOM 图像转换为 JPG 文件。<code>DicomFile.SaveImage</code> 会按照查看器的显示效果渲染帧并自行写入 JPEG 文件。该方法自 26.11 版本起提供，在转换过程中不再依赖 <code>System.Drawing</code>、SkiaSharp、ImageSharp 及其他任何图像处理库。</p>

<div class="codeblock" id="code">
 <h3>将 DICOM 文件转换为 JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>路径的扩展名决定了输出格式。<code>.jpg</code> 和 <code>.jpeg</code> 会生成带有 JFIF 标头的基准 JPEG（质量为 90），所有浏览器和图像查看器均可读取。若路径下已存在同名文件，则会被覆盖。</p>

<p>在编码帧之前，渲染器会执行与 DICOM 查看器相同的处理步骤：</p>

<ul>
<li>解码文件中的像素数据：未压缩、JPEG、JPEG-LS、JPEG 2000、HTJ2K、JPEG XL 或 RLE。</li>
<li>应用 Modality LUT 或 rescale slope 与 intercept，然后应用文件中存储的窗宽窗位。</li>
<li>处理光度解释（photometric interpretation）：MONOCHROME1 和 MONOCHROME2、RGB、YBR 以及 PALETTE COLOR。</li>
<li>绘制文件中的叠加层（overlay planes）。</li>
</ul>

<p>所有这些均作为托管 C# 代码包含在程序包的单个程序集中，因此相同的调用在 Windows、Linux 和容器中均可正常运行。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="设置 JPEG 质量">}}

<p>要控制文件大小，可传入带有自定义设置的 <code>JpegImageEncoder</code>。当指定编码器时，由编码器决定输出格式，路径扩展名可自由指定。</p>

<div class="codeblock" id="code">
 <h3>以指定质量将 DICOM 帧保存为 JPG - C#</h3>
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
<th>属性</th>
<th>取值</th>
<th>默认值</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>从 1（文件最小）到 100（图像质量最佳）</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>、<code>Ratio422</code> 或 <code>Ratio420</code>；适用于彩色图像</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>当设置为 <code>true</code> 时，无色彩的图像将以单分量而非三分量写入</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>大多数 DICOM 图像为灰度图像。启用 <code>DetectGrayscale</code> 后，编码器会将其写入为单分量 JPEG 文件，体积比按彩色存储的同一图像更小。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="创建缩略图和预览图">}}

<p>JPG 是检查列表、报告或网页中常用的格式，这些场景通常不需要完整分辨率。<code>RenderOptions.Viewport</code> 会将帧缩放到您指定的尺寸范围内，同时保持其宽高比。</p>

<div class="codeblock" id="code">
 <h3>创建 DICOM 图像的 JPG 缩略图 - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>512 x 400 的帧会变为 256 x 200 的缩略图。叠加层会随图像一起缩放。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="为 CT 和 MR 图像选择窗宽窗位">}}

<p>CT 或 MR 图像存储的灰度级数超过了屏幕或 JPG 所能显示的范围，因此需要通过窗宽窗位决定可见的灰度区间。默认情况下，渲染器使用文件中存储的窗宽窗位。设置 <code>RenderOptions.Window</code> 可使用自定义的窗位（window center）和窗宽（window width）：</p>

<div class="codeblock" id="code">
 <h3>使用肺窗将 CT 切片转换为 JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p><a href="/medical/net/dicom-to-png/">DICOM 转 PNG 页面</a>介绍了常用的 CT 窗、文件中存储的窗以及叠加层选项。相同的选项也适用于 JPG。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="转换多帧 DICOM 文件的每一帧">}}

<p>超声动态图像、血管造影序列以及增强型 CT 和 MR 对象会在单个文件中包含多个帧。<code>SaveImages</code> 会为每一帧写入一个 JPG 文件，并返回文件路径列表：</p>

<div class="codeblock" id="code">
 <h3>将多帧 DICOM 文件转换为 JPG 文件 - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>文件名中的帧号从 1 开始并补零，因此文件会按帧顺序排列。要转换单个帧，请传入其从零开始的索引：<code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="将 JPG 写入流">}}

<p>Web 应用程序无需在磁盘上保存文件。<code>SaveImage</code> 和 <code>SaveImageAsync</code> 也可以写入任意流，例如 HTTP 响应体或云存储中的 Blob。调用完成后，流会保持打开状态。</p>

<div class="codeblock" id="code">
 <h3>将 DICOM 文件的 JPG 预览图写入流 - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="JPG 文件包含的内容">}}

<p>JPG 是供人查看的帧图像，而非 DICOM 像素数据的副本：</p>

<ul>
<li>每样本为 8 位。CT、MR 或 X 射线图像中存储的 12 位或 16 位数据会被缩减为所选窗宽窗位下的 256 个灰度级。</li>
<li>无论设置何种质量参数，JPEG 压缩都是有损的。</li>
<li>DICOM 文件中的患者和检查属性不会写入 JPG 中。</li>
<li>JPEG 编码器每边最多支持 65500 像素，因此更大的帧需要设置 viewport 或使用其他格式。</li>
</ul>

<p>JPG 适用于预览、报告、教学材料和网页。如果需要完整保留渲染帧的每一个像素，请保存为 <a href="/medical/net/dicom-to-png/">PNG</a>。如果原始存储值本身很重要，请将数据保留在 DICOM 格式中。</p>

<p>在没有许可证的情况下，该库将以评估模式运行，并在每张图像上绘制水印。申请<a href="https://purchase.aspose.com/temporary-license">临时许可证</a>即可在试用期间去除水印。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPG 文件与 DICOM 内部的 JPEG">}}

<p>“DICOM 转 JPG”有两种含义，它们需要不同的调用：</p>

<table class="table table-bordered">
<thead>
<tr>
<th>您的需求</th>
<th>结果</th>
<th>调用</th>
</tr>
</thead>
<tbody>
<tr><td>用于浏览器、报告或电子邮件的图片</td><td>不含 DICOM 属性的 <code>.jpg</code> 文件</td><td><code>SaveImage</code>，本页介绍</td></tr>
<tr><td>PACS 仍可接收的更小 DICOM 文件</td><td>包含 JPEG 压缩像素数据及全部属性的 <code>.dcm</code> 文件</td><td><code>Transcode</code>，参见<a href="/medical/net/dicom-transfer-syntax-conversion/">传输语法转换</a></td></tr>
</tbody>
</table>

<p><code>SaveImage</code> 以相同方式写入其他图像格式：<code>.png</code>、<code>.bmp</code> 和 <code>.jxl</code> (JPEG XL) 与 <code>.jpg</code> 一样，均由路径扩展名决定。</p>

<p>如需反向操作，即将 JPG 照片或扫描件存储到 DICOM 文件中，请参阅 <a href="/medical/net/jpg-to-dicom/">JPG 转 DICOM</a>。</p>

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
