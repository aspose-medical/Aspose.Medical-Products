---
title: Convert DICOM to JPG in C# .NET | Aspose.Medical
weight: 7000
description: Convert DICOM to JPG in C# with one call. Set the JPEG quality, the window and the image size, convert every frame of a multi-frame file, and write to a file or a stream without any other imaging library.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Convert DICOM to JPG in .NET C#" h2="Save a DICOM frame as a JPEG file in one call. The library renders the frame and encodes the JPEG itself, so the project needs no other imaging library." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM to JPG in One Call">}}

<p><strong>Aspose.Medical for .NET</strong> converts a DICOM image to a JPG file with one method. <code>DicomFile.SaveImage</code> renders the frame the way a viewer shows it and writes the JPEG file itself. The method is available since version 26.11, and it removes <code>System.Drawing</code>, SkiaSharp, ImageSharp and every other imaging library from the conversion.</p>

<div class="codeblock" id="code">
 <h3>Convert a DICOM file to JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>The extension of the path selects the format. <code>.jpg</code> and <code>.jpeg</code> give a baseline JPEG with a JFIF header at quality 90, which every browser and image viewer reads. An existing file at the path is overwritten.</p>

<p>Before the frame is encoded, the renderer does the work a DICOM viewer does:</p>

<ul>
<li>It decodes the pixel data of the file: uncompressed, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL or RLE.</li>
<li>It applies the Modality LUT or the rescale slope and intercept, and then the window stored in the file.</li>
<li>It handles the photometric interpretation: MONOCHROME1 and MONOCHROME2, RGB, YBR and PALETTE COLOR.</li>
<li>It draws the overlay planes of the file.</li>
</ul>

<p>All of this is managed C# code inside the one assembly of the package, so the same call works on Windows, on Linux and in a container.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Set the JPEG Quality">}}

<p>To choose the size of the file, pass a <code>JpegImageEncoder</code> with your settings. When an encoder is given, it decides the format and the extension of the path is free.</p>

<div class="codeblock" id="code">
 <h3>Save a DICOM frame as JPG with a chosen quality - C#</h3>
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
<th>Property</th>
<th>Values</th>
<th>Default</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>From 1 (smallest file) to 100 (best image)</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code> or <code>Ratio420</code>; it applies to color images</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>When <code>true</code>, an image without color is written with one component instead of three</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>Most DICOM images are grayscale. With <code>DetectGrayscale</code> the encoder writes them as one-component JPEG files, which are smaller than the same picture stored as color.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Create Thumbnails and Previews">}}

<p>A JPG is the usual format for a study list, a report or a web page, and these places rarely need the full resolution. <code>RenderOptions.Viewport</code> scales the frame to fit inside the size you give and keeps its aspect ratio.</p>

<div class="codeblock" id="code">
 <h3>Create a JPG thumbnail of a DICOM image - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>A 512 x 400 frame becomes a 256 x 200 thumbnail. The overlays are scaled together with the image.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Choose the Window for CT and MR Images">}}

<p>A CT or MR image stores more gray levels than a screen or a JPG can show, so the window decides which part of the range becomes visible. By default the renderer uses the window stored in the file. Set <code>RenderOptions.Window</code> to use your own window center and window width:</p>

<div class="codeblock" id="code">
 <h3>Convert a CT slice to JPG with a lung window - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p>The <a href="/medical/net/dicom-to-png/">DICOM to PNG page</a> shows the common CT windows, the windows stored in the file and the overlay options. The same options work for JPG.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Convert Every Frame of a Multi-Frame DICOM File">}}

<p>Ultrasound loops, angiography runs and enhanced CT and MR objects hold many frames in one file. <code>SaveImages</code> writes one JPG per frame and returns the paths of the files:</p>

<div class="codeblock" id="code">
 <h3>Convert a multi-frame DICOM file to JPG files - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>The frame number in the file name starts at 1 and is padded with zeros, so the files sort in frame order. To convert a single frame, pass its zero-based index: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Write the JPG to a Stream">}}

<p>A web application does not need a file on disk. <code>SaveImage</code> and <code>SaveImageAsync</code> also write to any stream, for example the body of an HTTP response or a blob in cloud storage. The stream stays open after the call.</p>

<div class="codeblock" id="code">
 <h3>Write a JPG preview of a DICOM file to a stream - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="What the JPG File Contains">}}

<p>The JPG is a picture of the frame for people to look at. It is not a copy of the DICOM pixel data:</p>

<ul>
<li>It has 8 bits per sample. The 12 or 16 bits that a CT, MR or X-ray image stores are reduced to the 256 levels of the chosen window.</li>
<li>JPEG compression is lossy at every quality setting.</li>
<li>The patient and study attributes of the DICOM file are not written into the JPG.</li>
<li>The JPEG encoder accepts at most 65500 pixels on each side, so a larger frame needs a viewport or another format.</li>
</ul>

<p>Use JPG for previews, reports, teaching material and web pages. When every pixel of the rendered frame must stay as it is, save a <a href="/medical/net/dicom-to-png/">PNG</a>. When the stored values themselves matter, keep the data in DICOM.</p>

<p>Without a license the library works in evaluation mode and draws a watermark on every image. A <a href="https://purchase.aspose.com/temporary-license">temporary license</a> removes it for a trial.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPG File or JPEG Inside DICOM">}}

<p>"DICOM to JPG" has two meanings, and they need different calls:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>You need</th>
<th>Result</th>
<th>Call</th>
</tr>
</thead>
<tbody>
<tr><td>A picture for a browser, a report or an e-mail</td><td>A <code>.jpg</code> file without DICOM attributes</td><td><code>SaveImage</code>, this page</td></tr>
<tr><td>A smaller DICOM file that a PACS still accepts</td><td>A <code>.dcm</code> file with JPEG compressed pixel data and all attributes</td><td><code>Transcode</code>, see <a href="/medical/net/dicom-transfer-syntax-conversion/">transfer syntax conversion</a></td></tr>
</tbody>
</table>

<p><code>SaveImage</code> writes other image formats in the same way: <code>.png</code>, <code>.bmp</code> and <code>.jxl</code> (JPEG XL) are selected by the extension of the path, like <code>.jpg</code>.</p>

<p>For the opposite direction, a JPG photo or scan stored in a DICOM file, see <a href="/medical/net/jpg-to-dicom/">JPG to DICOM</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Learning Resources" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Documentation" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Developer Guide" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="API References" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Product Support" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Free Support" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Paid Support" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blog" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Why Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Customers List" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Success Stories" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
