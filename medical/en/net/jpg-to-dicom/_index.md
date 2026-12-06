---
title: Convert JPG to DICOM in C# .NET | Aspose.Medical
weight: 8000
description: Convert JPG to DICOM in C#. Store a JPEG photo or scan in a DICOM Secondary Capture file without recompression and add the patient and study attributes.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Convert JPG to DICOM in .NET C#" h2="Put a JPG photo or scan into a DICOM Secondary Capture file. The JPEG data goes into the file as it is, so the picture loses nothing and the file stays small." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="JPG to DICOM Without Recompression">}}

<p><strong>Aspose.Medical for .NET</strong> creates a DICOM file from a JPG file in C# without any other imaging library. DICOM can hold JPEG compressed pixel data, so the bytes of the JPG file become the pixel data of the DICOM file unchanged. The picture is not decoded and encoded again: a viewer shows the same pixels as for the JPG, and the DICOM file is about one kilobyte larger than the JPG.</p>

<p>A JPG file holds only a picture. A DICOM file also says what the picture is and how it is stored. The example builds a Secondary Capture image, the DICOM object for pictures that do not come from a scanner: photos of the skin or a wound, endoscopy snapshots, scanned films and documents.</p>

<div class="codeblock" id="code">
 <h3>Convert a JPG file to DICOM - C#</h3>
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

<p>The attributes that describe the picture must match the JPG file. Set them for your picture:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Property</th>
<th>Color JPG</th>
<th>Grayscale JPG</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>The size of the picture in pixels</td><td>The size of the picture in pixels</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code>, or <code>YbrFull</code> when the JPG was saved without chroma subsampling</td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>Not set</td></tr>
</tbody>
</table>

<p>Some DICOM receivers accept only uncompressed pixel data. <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> returns an uncompressed copy of the file, and the <a href="/medical/net/dicom-transfer-syntax-conversion/">transfer syntax conversion</a> page shows the other formats.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Add the Patient and Study Attributes">}}

<p>A PACS files an image by its patient and study attributes. Add them to the dataset before you save the file:</p>

<div class="codeblock" id="code">
 <h3>Add the patient and study attributes - C#</h3>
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

<p>Set <code>SpecificCharacterSet</code> before the text values. Without it the file uses the default DICOM character set, and letters outside ASCII are saved as question marks. Dates use the DICOM form <code>yyyyMMdd</code> and times the form <code>HHmmss</code>.</p>

<p>When the picture belongs to a study that already exists, give it the Study Instance UID and the patient attributes of that study. The PACS then shows the picture in the same study as a new series.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="What to Know About JPG Files">}}

<ul>
<li><strong>Baseline JPEG only.</strong> The JPEG Baseline transfer syntax holds baseline JPEG with 8 bits per sample, the kind cameras, phones and scanners write. The example does not check the file, so save a progressive JPEG, which is common on web sites, or a CMYK JPEG as a baseline JPEG first.</li>
<li><strong>Orientation.</strong> A phone or a camera can store the picture turned on its side and record the rotation in the Exif data. DICOM viewers do not read Exif, so they show such a picture turned. Rotate the picture before you convert it.</li>
<li><strong>Exif data stays in the file.</strong> The JPEG stream is stored whole, with its Exif block: the date, the device and sometimes the GPS position. <a href="/medical/net/anonymization/">DICOM anonymization</a> changes DICOM attributes and does not touch this block, so remove it from the JPG first when the file must be anonymous.</li>
<li><strong>The picture stays lossy.</strong> Storing a JPG in DICOM does not bring back the detail that JPEG compression removed, in any transfer syntax.</li>
</ul>

<p>To check the result, open the file with <code>DicomFile.Open</code> and render it as shown on the <a href="/medical/net/dicom-to-png/">DICOM to PNG</a> page. To store it in a PACS, send it with C-STORE (<a href="/medical/net/dicom-networking/">DICOM networking</a>) or with STOW-RS (<a href="/medical/net/dicomweb-client/">DICOMweb client</a>).</p>

<p>Without a license the library works in evaluation mode: it replaces the patient name, the patient ID and the equipment attributes with a license message, and transcoding is not available. A <a href="https://purchase.aspose.com/temporary-license">temporary license</a> removes these limits for a trial.</p>

<p>For the opposite direction, a JPG picture of a DICOM image, see <a href="/medical/net/dicom-to-jpg/">DICOM to JPG</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Learning Resources" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Documentation" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Developer Guide" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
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
