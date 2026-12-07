---
title: JPG naar DICOM converteren in C# .NET | Aspose.Medical
weight: 8000
description: JPG naar DICOM converteren in C#. Sla een JPEG-foto of -scan op in een DICOM Secondary Capture-bestand zonder hercompressie en voeg de patiënt- en studieattributen toe.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="JPG naar DICOM converteren in .NET C#" h2="Plaats een JPG-foto of -scan in een DICOM Secondary Capture-bestand. De JPEG-gegevens worden ongewijzigd in het bestand opgeslagen, zodat de afbeelding niets verliest en het bestand klein blijft." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="JPG naar DICOM zonder hercompressie">}}

<p><strong>Aspose.Medical for .NET</strong> maakt een DICOM-bestand van een JPG-bestand in C# zonder enige andere imaging-bibliotheek. DICOM kan JPEG-gecomprimeerde pixelgegevens bevatten, waardoor de bytes van het JPG-bestand ongewijzigd de pixelgegevens van het DICOM-bestand worden. De afbeelding wordt niet opnieuw gedecodeerd en gecodeerd: een viewer toont dezelfde pixels als bij de JPG, en het DICOM-bestand is ongeveer één kilobyte groter dan de JPG.</p>

<p>Een JPG-bestand bevat alleen een afbeelding. Een DICOM-bestand geeft ook aan wat de afbeelding is en hoe deze is opgeslagen. Het voorbeeld bouwt een Secondary Capture-afbeelding, het DICOM-object voor afbeeldingen die niet van een scanner afkomstig zijn: foto's van de huid of een wond, endoscopie-opnamen, gescande films en documenten.</p>

<div class="codeblock" id="code">
 <h3>Een JPG-bestand naar DICOM converteren - C#</h3>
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

<p>De attributen die de afbeelding beschrijven moeten overeenkomen met het JPG-bestand. Stel ze in voor uw afbeelding:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Eigenschap</th>
<th>Kleuren-JPG</th>
<th>Grijstinten-JPG</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>De grootte van de afbeelding in pixels</td><td>De grootte van de afbeelding in pixels</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code>, of <code>YbrFull</code> wanneer de JPG is opgeslagen zonder chroma-subsampling</td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>Niet ingesteld</td></tr>
</tbody>
</table>

<p>Sommige DICOM-ontvangers accepteren alleen ongecomprimeerde pixelgegevens. <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> retourneert een ongecomprimeerde kopie van het bestand, en de pagina <a href="/medical/net/dicom-transfer-syntax-conversion/">transfer syntax-conversie</a> toont de andere formaten.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="De patiënt- en studieattributen toevoegen">}}

<p>Een PACS archiveert een afbeelding op basis van de patiënt- en studieattributen. Voeg ze toe aan de dataset voordat u het bestand opslaat:</p>

<div class="codeblock" id="code">
 <h3>De patiënt- en studieattributen toevoegen - C#</h3>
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

<p>Stel <code>SpecificCharacterSet</code> in vóór de tekstwaarden. Zonder dit gebruikt het bestand de standaard DICOM-tekenset en worden tekens buiten ASCII opgeslagen als vraagtekens. Datums gebruiken de DICOM-notatie <code>yyyyMMdd</code> en tijden de notatie <code>HHmmss</code>.</p>

<p>Wanneer de afbeelding bij een reeds bestaande studie hoort, geef deze dan de Study Instance UID en de patiëntattributen van die studie. Het PACS toont de afbeelding dan in dezelfde studie als een nieuwe serie.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Wat u moet weten over JPG-bestanden">}}

<ul>
<li><strong>Alleen Baseline JPEG.</strong> De JPEG Baseline transfer syntax bevat baseline JPEG met 8 bits per sample, het type dat camera's, telefoons en scanners schrijven. Het voorbeeld controleert het bestand niet, dus sla een progressive JPEG (gebruikelijk op websites) of een CMYK JPEG eerst op als baseline JPEG.</li>
<li><strong>Oriëntatie.</strong> Een telefoon of camera kan de afbeelding gekanteld opslaan en de rotatie vastleggen in de Exif-gegevens. DICOM-viewers lezen geen Exif, dus zij tonen een dergelijke afbeelding gekanteld. Roteer de afbeelding voordat u deze converteert.</li>
<li><strong>Exif-gegevens blijven in het bestand.</strong> De JPEG-stream wordt volledig opgeslagen, inclusief het Exif-blok: de datum, het apparaat en soms de GPS-positie. <a href="/medical/net/anonymization/">DICOM-anonimisering</a> wijzigt DICOM-attributen en raakt dit blok niet aan, dus verwijder het eerst uit de JPG wanneer het bestand anoniem moet zijn.</li>
<li><strong>De afbeelding blijft lossy.</strong> Het opslaan van een JPG in DICOM herstelt geen details die door JPEG-compressie zijn verwijderd, in geen enkele transfer syntax.</li>
</ul>

<p>Om het resultaat te controleren, opent u het bestand met <code>DicomFile.Open</code> en rendert u het zoals getoond op de pagina <a href="/medical/net/dicom-to-png/">DICOM naar PNG</a>. Om het op te slaan in een PACS, verzendt u het met C-STORE (<a href="/medical/net/dicom-networking/">DICOM-netwerken</a>) of met STOW-RS (<a href="/medical/net/dicomweb-client/">DICOMweb-client</a>).</p>

<p>Zonder licentie werkt de bibliotheek in evaluatiemodus: de patiëntnaam, het patiënt-ID en de apparatuurattributen worden vervangen door een licentiemelding en transcodering is niet beschikbaar. Een <a href="https://purchase.aspose.com/temporary-license">tijdelijke licentie</a> heft deze beperkingen op voor een proefperiode.</p>

<p>Voor de omgekeerde richting, een JPG-afbeelding van een DICOM-beeld, zie <a href="/medical/net/dicom-to-jpg/">DICOM naar JPG</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Leermiddelen" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Documentatie" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Ontwikkelaarsgids" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
{{< blocks/products/pf/slr-element name="API-referenties" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Productondersteuning" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Gratis ondersteuning" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Betaalde ondersteuning" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blog" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Waarom Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Klantenlijst" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Succesverhalen" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
