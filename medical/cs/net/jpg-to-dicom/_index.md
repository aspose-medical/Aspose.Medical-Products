---
title: Převod JPG do DICOM v C# .NET | Aspose.Medical
weight: 8000
description: Převod JPG do DICOM v C#. Uložte fotografii nebo sken ve formátu JPEG do souboru DICOM Secondary Capture bez rekomprese a přidejte atributy pacienta a studie.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Převod JPG do DICOM v .NET C#" h2="Vložte fotografii nebo sken JPG do souboru DICOM Secondary Capture. Data JPEG se do souboru uloží tak, jak jsou, takže snímek neztratí na kvalitě a soubor zůstane malý." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="JPG do DICOM bez rekomprese">}}

<p><strong>Aspose.Medical for .NET</strong> vytvoří soubor DICOM ze souboru JPG v C# bez jakékoli další zobrazovací knihovny. DICOM může obsahovat obrazová data komprimovaná pomocí JPEG, takže bajty souboru JPG se stanou obrazovými daty souboru DICOM beze změny. Snímek se znovu nedekóduje ani nekóduje: prohlížeč zobrazí stejné pixely jako u JPG a soubor DICOM je přibližně o jeden kilobajt větší než JPG.</p>

<p>Soubor JPG obsahuje pouze obrázek. Soubor DICOM také uvádí, co je na snímku a jak je uložen. Příklad vytváří obraz Secondary Capture, tedy objekt DICOM pro snímky, které nepocházejí ze skeneru: fotografie kůže nebo rány, snímky z endoskopie, naskenované filmy a dokumenty.</p>

<div class="codeblock" id="code">
 <h3>Převod souboru JPG do DICOM - C#</h3>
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

<p>Atributy popisující snímek musí odpovídat souboru JPG. Nastavte je pro svůj snímek:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Vlastnost</th>
<th>Barevný JPG</th>
<th>Odstíny šedi JPG</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>Velikost snímku v pixelech</td><td>Velikost snímku v pixelech</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code> nebo <code>YbrFull</code>, pokud byl JPG uložen bez podvzorkování chrominance</td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>Nenastaveno</td></tr>
</tbody>
</table>

<p>Někteří příjemci DICOM akceptují pouze nekomprimovaná obrazová data. <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> vrátí nekomprimovanou kopii souboru a stránka <a href="/medical/net/dicom-transfer-syntax-conversion/">převod přenosové syntaxe</a> ukazuje ostatní formáty.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Přidání atributů pacienta a studie">}}

<p>Systém PACS ukládá snímek podle atributů pacienta a studie. Přidejte je do datové sady před uložením souboru:</p>

<div class="codeblock" id="code">
 <h3>Přidání atributů pacienta a studie - C#</h3>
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

<p>Před textovými hodnotami nastavte <code>SpecificCharacterSet</code>. Bez něj soubor použije výchozí znakovou sadu DICOM a znaky mimo ASCII se uloží jako otazníky. Data používají formát DICOM <code>yyyyMMdd</code> a časy formát <code>HHmmss</code>.</p>

<p>Pokud snímek patří do studie, která již existuje, zadejte mu Study Instance UID a atributy pacienta dané studie. PACS pak snímek zobrazí ve stejné studii jako novou sérii.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Co je dobré vědět o souborech JPG">}}

<ul>
<li><strong>Pouze Baseline JPEG.</strong> Přenosová syntaxe JPEG Baseline podporuje základní JPEG s 8 bity na vzorek, tedy typ, který zapisují fotoaparáty, telefony a skenery. Příklad soubor nekontroluje, takže progresivní JPEG, který je běžný na webových stránkách, nebo CMYK JPEG nejprve uložte jako baseline JPEG.</li>
<li><strong>Orientace.</strong> Telefon nebo fotoaparát může snímek uložit otočený na bok a otočení zaznamenat v datech Exif. Prohlížeče DICOM Exif nečtou, takže takový snímek zobrazí otočený. Před převodem snímek otočte.</li>
<li><strong>Data Exif zůstávají v souboru.</strong> Datový proud JPEG se uloží celý, včetně bloku Exif: data, zařízení a někdy i polohy GPS. <a href="/medical/net/anonymization/">Anonymizace DICOM</a> mění atributy DICOM a tohoto bloku se nedotkne, takže pokud musí být soubor anonymní, nejprve jej z JPG odstraňte.</li>
<li><strong>Snímek zůstává ztrátový.</strong> Uložení JPG do DICOM neobnoví detaily, které komprese JPEG odstranila, v žádné přenosové syntaxi.</li>
</ul>

<p>Pro kontrolu výsledku otevřete soubor pomocí <code>DicomFile.Open</code> a vykreslete jej podle postupu na stránce <a href="/medical/net/dicom-to-png/">DICOM do PNG</a>. Pro uložení do PACS jej odešlete pomocí C-STORE (<a href="/medical/net/dicom-networking/">síťová komunikace DICOM</a>) nebo pomocí STOW-RS (<a href="/medical/net/dicomweb-client/">klient DICOMweb</a>).</p>

<p>Bez licence pracuje knihovna ve zkušebním režimu: nahradí jméno pacienta, ID pacienta a atributy zařízení licenční zprávou a transkódování není k dispozici. <a href="https://purchase.aspose.com/temporary-license">Dočasná licence</a> tato omezení pro vyzkoušení odstraní.</p>

<p>Pro opačný směr, tedy snímek JPG z obrazu DICOM, viz <a href="/medical/net/dicom-to-jpg/">DICOM do JPG</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Výukové zdroje" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Dokumentace" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Příručka pro vývojáře" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
{{< blocks/products/pf/slr-element name="Reference API" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Podpora produktu" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Bezplatná podpora" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Placená podpora" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blog" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Proč Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Seznam zákazníků" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Příběhy úspěchu" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
