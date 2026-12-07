---
title: JPG in DICOM konvertieren in C# .NET | Aspose.Medical
weight: 8000
description: Konvertieren Sie JPG in DICOM in C#. Speichern Sie ein JPEG-Foto oder einen Scan ohne Neukompression in einer DICOM Secondary Capture-Datei und fügen Sie die Patienten- und Studienattribute hinzu.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="JPG in DICOM konvertieren in .NET C#" h2="Fügen Sie ein JPG-Foto oder einen Scan in eine DICOM Secondary Capture-Datei ein. Die JPEG-Daten werden unverändert in die Datei übernommen, sodass das Bild nichts an Qualität verliert und die Datei klein bleibt." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="JPG zu DICOM ohne Neukompression">}}

<p><strong>Aspose.Medical for .NET</strong> erstellt eine DICOM-Datei aus einer JPG-Datei in C# ohne weitere Bildverarbeitungsbibliothek. DICOM kann JPEG-komprimierte Pixeldaten aufnehmen, sodass die Bytes der JPG-Datei unverändert zu den Pixeldaten der DICOM-Datei werden. Das Bild wird nicht erneut dekodiert und kodiert: Ein Viewer zeigt dieselben Pixel wie beim JPG an, und die DICOM-Datei ist nur etwa ein Kilobyte größer als die JPG-Datei.</p>

<p>Eine JPG-Datei enthält nur ein Bild. Eine DICOM-Datei gibt zusätzlich an, um was für ein Bild es sich handelt und wie es gespeichert ist. Das Beispiel erstellt ein Secondary Capture-Bild, das DICOM-Objekt für Bilder, die nicht von einem Scanner stammen: Fotos von Haut oder Wunden, Endoskopie-Schnappschüsse sowie gescannte Filme und Dokumente.</p>

<div class="codeblock" id="code">
 <h3>JPG-Datei in DICOM konvertieren - C#</h3>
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

<p>Die Attribute, die das Bild beschreiben, müssen zur JPG-Datei passen. Legen Sie sie für Ihr Bild fest:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Eigenschaft</th>
<th>Farb-JPG</th>
<th>Graustufen-JPG</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>Die Bildgröße in Pixeln</td><td>Die Bildgröße in Pixeln</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code> oder <code>YbrFull</code>, wenn das JPG ohne Chroma-Subsampling gespeichert wurde</td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>Nicht gesetzt</td></tr>
</tbody>
</table>

<p>Einige DICOM-Empfänger akzeptieren nur unkomprimierte Pixeldaten. <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> gibt eine unkomprimierte Kopie der Datei zurück, und die Seite <a href="/medical/net/dicom-transfer-syntax-conversion/">Transfer-Syntax-Konvertierung</a> zeigt die weiteren Formate.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Patienten- und Studienattribute hinzufügen">}}

<p>Ein PACS archiviert ein Bild anhand seiner Patienten- und Studienattribute. Fügen Sie diese dem Dataset hinzu, bevor Sie die Datei speichern:</p>

<div class="codeblock" id="code">
 <h3>Patienten- und Studienattribute hinzufügen - C#</h3>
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

<p>Setzen Sie <code>SpecificCharacterSet</code> vor den Textwerten. Ohne dieses Attribut verwendet die Datei den Standard-DICOM-Zeichensatz, und Zeichen außerhalb von ASCII werden als Fragezeichen gespeichert. Daten verwenden das DICOM-Format <code>yyyyMMdd</code> und Uhrzeiten das Format <code>HHmmss</code>.</p>

<p>Wenn das Bild zu einer bereits vorhandenen Studie gehört, geben Sie ihm die Study Instance UID und die Patientenattribute dieser Studie. Das PACS zeigt das Bild dann in derselben Studie als neue Serie an.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Was Sie über JPG-Dateien wissen sollten">}}

<ul>
<li><strong>Nur Baseline-JPEG.</strong> Die JPEG Baseline-Transfer-Syntax unterstützt Baseline-JPEG mit 8 Bit pro Sample, wie es Kameras, Smartphones und Scanner schreiben. Das Beispiel prüft die Datei nicht; speichern Sie daher ein progressives JPEG, wie es auf Websites üblich ist, oder ein CMYK-JPEG zuerst als Baseline-JPEG.</li>
<li><strong>Ausrichtung.</strong> Ein Smartphone oder eine Kamera kann das Bild gedreht speichern und die Drehung in den Exif-Daten vermerken. DICOM-Viewer lesen keine Exif-Daten und zeigen ein solches Bild daher gedreht an. Drehen Sie das Bild vor der Konvertierung.</li>
<li><strong>Exif-Daten bleiben in der Datei.</strong> Der JPEG-Stream wird vollständig mit seinem Exif-Block gespeichert: Datum, Gerät und manchmal die GPS-Position. Die <a href="/medical/net/anonymization/">DICOM-Anonymisierung</a> ändert DICOM-Attribute und lässt diesen Block unberührt; entfernen Sie ihn daher zuerst aus der JPG-Datei, wenn die Datei anonym sein muss.</li>
<li><strong>Das Bild bleibt verlustbehaftet.</strong> Das Speichern eines JPG in DICOM stellt in keiner Transfer-Syntax Details wieder her, die durch die JPEG-Kompression entfernt wurden.</li>
</ul>

<p>Um das Ergebnis zu prüfen, öffnen Sie die Datei mit <code>DicomFile.Open</code> und rendern Sie sie wie auf der Seite <a href="/medical/net/dicom-to-png/">DICOM zu PNG</a> gezeigt. Um sie in einem PACS zu speichern, senden Sie sie mit C-STORE (<a href="/medical/net/dicom-networking/">DICOM-Netzwerk</a>) oder mit STOW-RS (<a href="/medical/net/dicomweb-client/">DICOMweb-Client</a>).</p>

<p>Ohne Lizenz arbeitet die Bibliothek im Evaluierungsmodus: Sie ersetzt den Patientennamen, die Patienten-ID und die Geräteattribute durch einen Lizenzhinweis, und Transcoding ist nicht verfügbar. Eine <a href="https://purchase.aspose.com/temporary-license">temporäre Lizenz</a> hebt diese Einschränkungen für einen Test auf.</p>

<p>Für die umgekehrte Richtung, ein JPG-Bild aus einem DICOM-Bild, siehe <a href="/medical/net/dicom-to-jpg/">DICOM zu JPG</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Lernressourcen" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Dokumentation" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Entwicklerhandbuch" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
{{< blocks/products/pf/slr-element name="API-Referenzen" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Produktsupport" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Kostenloser Support" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Kostenpflichtiger Support" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blog" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Warum Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Kundenliste" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Erfolgsgeschichten" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
