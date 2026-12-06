---
title: Convert DICOM to PNG in C# .NET | Aspose.Medical
weight: 11000
description: Convert DICOM to PNG in C#. Lossless PNG files of the rendered frame, grayscale or color, with your own CT window, overlays on or off, and one file per frame of a multi-frame image.
aliases:
  - /net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Convert DICOM to PNG in .NET C#" h2="Save DICOM frames as lossless PNG files in one call. A grayscale frame becomes a grayscale PNG, and the library writes the file without any other imaging library." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM to PNG in One Call">}}

<p><strong>Aspose.Medical for .NET</strong> renders a DICOM frame and writes it as a PNG file with one method, <code>DicomFile.SaveImage</code>. The PNG encoder is part of the library since version 26.11, so the conversion needs no <code>System.Drawing</code>, SkiaSharp or ImageSharp.</p>

<div class="codeblock" id="code">
 <h3>Convert a DICOM file to PNG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>PNG is lossless, so the file holds exactly the pixels the renderer produced: no block artifacts around fine structures, sharp overlay text and clean edges for image analysis. A frame without color is written as an 8-bit grayscale PNG, and a color frame, for example a color Doppler ultrasound or a photograph, as an 8-bit RGB PNG.</p>

<p>The renderer decodes the pixel data of any transfer syntax the library supports, applies the Modality LUT and the window, handles the photometric interpretation and draws the overlays. The sections below show how to control each of these steps.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Render CT Windows to PNG">}}

<p>The window selects the range of values that becomes visible. One CT slice gives very different pictures with a soft tissue, a lung and a bone window, and <code>RenderOptions.Window</code> sets the window for each file you save:</p>

<div class="codeblock" id="code">
 <h3>Save one CT slice as PNG with three windows - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>Window settings that radiology software commonly offers for CT:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Tissue</th>
<th>Window Center</th>
<th>Window Width</th>
</tr>
</thead>
<tbody>
<tr><td>Soft tissue</td><td>40</td><td>400</td></tr>
<tr><td>Lung</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>Bone</td><td>400</td><td>1800</td></tr>
<tr><td>Brain</td><td>40</td><td>80</td></tr>
<tr><td>Liver</td><td>60</td><td>150</td></tr>
<tr><td>Mediastinum</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>The window is applied after the Modality LUT, so the center and the width are in the units of the Window Center attribute of the file. A third argument of <code>VoiWindow</code> selects the function of the DICOM standard: <code>VoiLutFunction.Linear</code> (the default), <code>LinearExact</code> or <code>Sigmoid</code>. The window changes grayscale images only.</p>

<p>A file can store several windows of its own. <code>WindowIndex</code> selects one of them by its position:</p>

<div class="codeblock" id="code">
 <h3>Use the second window stored in the DICOM file - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>Rendering throws <code>MedicalApiException</code> when the file stores no window at that index. Without these options the renderer uses the VOI LUT or the first window of the file. When the file stores neither, an image with more than 8 stored bits is rendered from the smallest to the largest value of the frame.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Show or Hide DICOM Overlays">}}

<p>Overlay planes carry annotations, measurements and regions of interest. The renderer draws them in white by default. Hide them for image analysis, or choose a color that stands out on the image:</p>

<div class="codeblock" id="code">
 <h3>Convert DICOM to PNG with and without overlays - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Convert a Multi-Frame DICOM File to PNG Files">}}

<p><code>SaveImages</code> writes one PNG per frame. The asynchronous version takes a cancellation token, which a long series or a service needs:</p>

<div class="codeblock" id="code">
 <h3>Save every frame of a DICOM file as PNG - C#</h3>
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

<p>The files are written one frame at a time. To convert a single frame, call <code>SaveImage</code> with its zero-based index: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG Compression Level and Color Type">}}

<p>Pass a <code>PngImageEncoder</code> to change how the PNG is written. The pixels are the same at every compression level; only the file size and the time differ.</p>

<div class="codeblock" id="code">
 <h3>Save a DICOM frame as PNG with encoder settings - C#</h3>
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

<p>Leave <code>DetectGrayscale</code> at its default <code>true</code> to get one-channel PNG files for grayscale frames. Set it to <code>false</code> when the next step of your pipeline expects RGB input for every file.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Render Once, Save in Several Formats">}}

<p><code>SaveImage</code> renders the frame on every call. When one frame is needed in several formats, render it once with <code>RenderImage</code> and save the image as often as you need:</p>

<div class="codeblock" id="code">
 <h3>Save one rendered frame as PNG, JPG and JPEG XL - C#</h3>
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

<p>The same call writes <code>.bmp</code> files. The rendered image also gives direct access to its pixels through <code>CopyPixelsTo</code> and <code>AccessPixelRows</code>, for the cases where your own code works on them.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="What the PNG File Contains">}}

<p>The PNG is a lossless copy of the rendered frame, which is the image a viewer shows with the chosen window. It has 8 bits per sample. A CT, MR or X-ray image stores 12 or 16 bits, and the values outside the window are not in the PNG. The file also has no patient or study attributes and no transparency.</p>

<p>For this reason a PNG suits reports, publications, teaching files, web pages and the input of image analysis that works on 8-bit pictures. When the stored values themselves are needed, for example for measurements in Hounsfield units, keep the data in DICOM. The <a href="/medical/net/dicom-transfer-syntax-conversion/">transfer syntax conversion page</a> shows how to make a DICOM file smaller without losing a bit.</p>

<p>Without a license the library works in evaluation mode and draws a watermark on every image. A <a href="https://purchase.aspose.com/temporary-license">temporary license</a> removes it for a trial.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG or JPG for DICOM Images">}}

<table class="table table-bordered">
<thead>
<tr>
<th>Question</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>Is the rendered frame kept pixel for pixel?</td><td>Yes, PNG is lossless</td><td>No, JPEG is lossy at every quality</td></tr>
<tr><td>How large is the file?</td><td>Larger</td><td>Smaller, and you choose the quality</td></tr>
<tr><td>Is a grayscale frame stored with one channel?</td><td>Yes</td><td>Yes</td></tr>
<tr><td>Where does it fit?</td><td>Reports, publications, image analysis, overlays with fine text</td><td>Thumbnails, previews, web pages</td></tr>
</tbody>
</table>

<p>Both formats come from the same renderer, so the window, the overlay and the viewport options on this page work for both. The <a href="/medical/net/dicom-to-jpg/">DICOM to JPG page</a> covers the JPEG quality settings, thumbnails and writing to a stream.</p>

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
