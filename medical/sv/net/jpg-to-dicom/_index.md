---
title: Konvertera JPG till DICOM i C# .NET | Aspose.Medical
weight: 8000
description: Konvertera JPG till DICOM i C#. Lagra ett JPEG-foto eller en skanning i en DICOM Secondary Capture-fil utan omkomprimering och lägg till patient- och studieattribut.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Konvertera JPG till DICOM i .NET C#" h2="Lägg ett JPG-foto eller en skanning i en DICOM Secondary Capture-fil. JPEG-data läggs in i filen som den är, så bilden förlorar ingenting och filen förblir liten." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="JPG till DICOM utan omkomprimering">}}

<p><strong>Aspose.Medical for .NET</strong> skapar en DICOM-fil från en JPG-fil i C# utan något annat bildbibliotek. DICOM kan lagra JPEG-komprimerad pixeldata, så byten i JPG-filen blir pixeldata i DICOM-filen utan förändring. Bilden avkodas och kodas inte om: en visare visar samma pixlar som för JPG-filen, och DICOM-filen blir ungefär en kilobyte större än JPG-filen.</p>

<p>En JPG-fil innehåller bara en bild. En DICOM-fil anger också vad bilden föreställer och hur den är lagrad. Exemplet skapar en Secondary Capture-bild, det DICOM-objekt som används för bilder som inte kommer från en skanner: foton av hud eller sår, endoskopibilder, skannade filmer och dokument.</p>

<div class="codeblock" id="code">
 <h3>Konvertera en JPG-fil till DICOM - C#</h3>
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

<p>Attributen som beskriver bilden måste stämma överens med JPG-filen. Ange dem för din bild:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Egenskap</th>
<th>Färg-JPG</th>
<th>Gråskale-JPG</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>Bildens storlek i pixlar</td><td>Bildens storlek i pixlar</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code>, eller <code>YbrFull</code> när JPG-filen sparades utan chroma subsampling</td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>Ej angiven</td></tr>
</tbody>
</table>

<p>Vissa DICOM-mottagare accepterar endast okomprimerad pixeldata. <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> returnerar en okomprimerad kopia av filen, och sidan för <a href="/medical/net/dicom-transfer-syntax-conversion/">konvertering av transfer syntax</a> visar de andra formaten.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Lägg till patient- och studieattribut">}}

<p>Ett PACS arkiverar en bild efter dess patient- och studieattribut. Lägg till dem i datasetet innan du sparar filen:</p>

<div class="codeblock" id="code">
 <h3>Lägg till patient- och studieattribut - C#</h3>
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

<p>Ange <code>SpecificCharacterSet</code> före textvärdena. Utan det använder filen standardteckenuppsättningen för DICOM, och bokstäver utanför ASCII sparas som frågetecken. Datum använder DICOM-formatet <code>yyyyMMdd</code> och tider formatet <code>HHmmss</code>.</p>

<p>När bilden tillhör en studie som redan finns, ge den samma Study Instance UID och patientattribut som den studien. PACS-systemet visar då bilden i samma studie som en ny serie.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Bra att veta om JPG-filer">}}

<ul>
<li><strong>Endast Baseline JPEG.</strong> Transfer-syntaxen JPEG Baseline lagrar baseline JPEG med 8 bitar per sample, den typ som kameror, telefoner och skannrar skapar. Exemplet kontrollerar inte filen, så spara en progressiv JPEG, som är vanlig på webbplatser, eller en CMYK JPEG som baseline JPEG först.</li>
<li><strong>Orientering.</strong> En telefon eller kamera kan lagra bilden vriden på sidan och spara rotationen i Exif-data. DICOM-visare läser inte Exif, så de visar en sådan bild vriden. Rotera bilden innan du konverterar den.</li>
<li><strong>Exif-data stannar kvar i filen.</strong> JPEG-strömmen lagras i sin helhet med sitt Exif-block: datum, enhet och ibland GPS-position. <a href="/medical/net/anonymization/">DICOM-anonymisering</a> ändrar DICOM-attribut och rör inte detta block, så ta bort det från JPG-filen först om filen måste vara anonym.</li>
<li><strong>Bilden förblir förstörande komprimerad.</strong> Att lagra en JPG i DICOM återskapar inte detaljer som JPEG-komprimeringen tagit bort, oavsett transfer syntax.</li>
</ul>

<p>För att kontrollera resultatet, öppna filen med <code>DicomFile.Open</code> och rendera den enligt beskrivningen på sidan <a href="/medical/net/dicom-to-png/">DICOM till PNG</a>. För att lagra den i ett PACS, skicka den med C-STORE (<a href="/medical/net/dicom-networking/">DICOM-nätverk</a>) eller med STOW-RS (<a href="/medical/net/dicomweb-client/">DICOMweb-klient</a>).</p>

<p>Utan licens fungerar biblioteket i utvärderingsläge: det ersätter patientnamn, patient-ID och utrustningsattribut med ett licensmeddelande, och omkodning är inte tillgänglig. En <a href="https://purchase.aspose.com/temporary-license">tillfällig licens</a> tar bort dessa begränsningar under en testperiod.</p>

<p>För omvänd riktning, en JPG-bild från en DICOM-bild, se <a href="/medical/net/dicom-to-jpg/">DICOM till JPG</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Utbildningsresurser" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Dokumentation" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Utvecklarguide" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
{{< blocks/products/pf/slr-element name="API-referenser" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Produktsupport" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Kostnadsfri support" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Betald support" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blogg" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Varför Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Kundlista" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Framgångshistorier" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
