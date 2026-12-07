---
title: JPG konvertálása DICOM formátumba C# .NET-ben | Aspose.Medical
weight: 8000
description: JPG konvertálása DICOM formátumba C#-ban. Tároljon JPEG fotót vagy szkennelt képet DICOM Secondary Capture fájlban újratömörítés nélkül, és adja hozzá a páciens- és vizsgálati attribútumokat.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="JPG konvertálása DICOM formátumba .NET C#-ban" h2="Helyezzen el egy JPG fotót vagy szkennelt képet egy DICOM Secondary Capture fájlban. A JPEG adatok változatlan formában kerülnek a fájlba, így a kép semmit sem veszít a minőségéből, és a fájl mérete is kicsi marad." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="JPG konvertálása DICOM-ba újratömörítés nélkül">}}

<p>Az <strong>Aspose.Medical for .NET</strong> további képfeldolgozó könyvtárak nélkül hoz létre DICOM fájlt egy JPG fájlból C#-ban. A DICOM képes JPEG-tömörített képpontadatok tárolására, így a JPG fájl bájtjai változatlanul válnak a DICOM fájl képpontadataivá. A kép nem kerül újra dekódolásra és kódolásra: a megjelenítő ugyanazokat a képpontokat mutatja, mint a JPG esetében, a DICOM fájl pedig mindössze körülbelül egy kilobájttal nagyobb a JPG fájlnál.</p>

<p>Egy JPG fájl csak magát a képet tárolja. Egy DICOM fájl azt is meghatározza, hogy mi a kép, és hogyan van tárolva. A példa egy Secondary Capture képet hoz létre, amely az olyan képekhez használt DICOM objektum, amelyek nem szkennerből származnak: bőr- vagy sebfotók, endoszkópos pillanatképek, szkennelt filmek és dokumentumok.</p>

<div class="codeblock" id="code">
 <h3>JPG fájl konvertálása DICOM formátumba - C#</h3>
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

<p>A képet leíró attribútumoknak meg kell egyezniük a JPG fájllal. Állítsa be őket a képének megfelelően:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Tulajdonság</th>
<th>Színes JPG</th>
<th>Szürkeárnyalatos JPG</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>A kép mérete képpontban</td><td>A kép mérete képpontban</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code>, vagy <code>YbrFull</code>, ha a JPG szín-almintavételezés (chroma subsampling) nélkül lett mentve</td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>Nincs beállítva</td></tr>
</tbody>
</table>

<p>Egyes DICOM-fogadók csak tömörítetlen képpontadatokat fogadnak el. A <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> visszaadja a fájl tömörítetlen másolatát, a <a href="/medical/net/dicom-transfer-syntax-conversion/">transfer syntax konverzió</a> oldal pedig bemutatja a többi formátumot.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="A páciens- és vizsgálati attribútumok hozzáadása">}}

<p>A PACS a képet a páciens- és vizsgálati attribútumai alapján iktatja. A fájl mentése előtt adja hozzá ezeket az adathalmazhoz:</p>

<div class="codeblock" id="code">
 <h3>A páciens- és vizsgálati attribútumok hozzáadása - C#</h3>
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

<p>Állítsa be a <code>SpecificCharacterSet</code> attribútumot a szöveges értékek előtt. Enélkül a fájl az alapértelmezett DICOM karakterkészletet használja, és az ASCII-n kívüli karakterek kérdőjelként lesznek elmentve. A dátumok a DICOM <code>yyyyMMdd</code>, az időpontok pedig a <code>HHmmss</code> formátumot használják.</p>

<p>Ha a kép egy már létező vizsgálathoz tartozik, adja meg neki annak a vizsgálatnak a Study Instance UID azonosítóját és páciens-attribútumait. A PACS ekkor ugyanabban a vizsgálatban új sorozatként jeleníti meg a képet.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Amit a JPG fájlokról tudni érdemes">}}

<ul>
<li><strong>Csak Baseline JPEG.</strong> A JPEG Baseline transfer syntax a mintánként 8 bites baseline JPEG formátumot támogatja, amelyet a fényképezőgépek, telefonok és szkennerek írnak. A példa nem ellenőrzi a fájlt, ezért a weboldalakon gyakori progresszív JPEG vagy a CMYK JPEG fájlokat először mentse el baseline JPEG formátumban.</li>
<li><strong>Tájolás.</strong> A telefonok vagy fényképezőgépek elforgatva tárolhatják a képet, és az elforgatást az Exif adatokban rögzíthetik. A DICOM-megjelenítők nem olvassák az Exif adatokat, ezért az ilyen képet elforgatva jelenítik meg. Konvertálás előtt forgassa el a képet.</li>
<li><strong>Az Exif adatok a fájlban maradnak.</strong> A JPEG adatfolyam teljes egészében, az Exif blokkjával együtt kerül tárolásra: a dátummal, az eszközzel és esetenként a GPS-pozícióval. A <a href="/medical/net/anonymization/">DICOM anonimizálás</a> a DICOM attribútumokat módosítja, és nem érinti ezt a blokkot, ezért ha a fájlnak anonimnak kell lennie, először távolítsa el azt a JPG-ből.</li>
<li><strong>A kép veszteséges marad.</strong> A JPG tárolása DICOM-ban semmilyen transfer syntax esetén nem állítja vissza a JPEG-tömörítés során elveszett részleteket.</li>
</ul>

<p>Az eredmény ellenőrzéséhez nyissa meg a fájlt a <code>DicomFile.Open</code> segítségével, és jelenítse meg a <a href="/medical/net/dicom-to-png/">DICOM konvertálása PNG-be</a> oldalon leírtak szerint. A PACS rendszerben való tároláshoz küldje el C-STORE (<a href="/medical/net/dicom-networking/">DICOM hálózatkezelés</a>) vagy STOW-RS (<a href="/medical/net/dicomweb-client/">DICOMweb kliens</a>) segítségével.</p>

<p>Licenc nélkül a könyvtár kiértékelő módban működik: a páciens nevét, a páciens azonosítóját és a berendezés attribútumait egy licencüzenettel helyettesíti, és az átkódolás (transcoding) nem érhető el. Egy <a href="https://purchase.aspose.com/temporary-license">ideiglenes licenc</a> feloldja ezeket a korlátozásokat a próbaidőszak alatt.</p>

<p>Az ellenkező irányhoz, azaz egy DICOM képből történő JPG készítéséhez lásd a <a href="/medical/net/dicom-to-jpg/">DICOM konvertálása JPG-be</a> oldalt.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Tanulási erőforrások" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Dokumentáció" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Fejlesztői útmutató" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
{{< blocks/products/pf/slr-element name="API referenciák" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Terméktámogatás" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Ingyenes támogatás" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Fizetős támogatás" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blog" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Miért az Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Ügyfelek listája" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Sikertörténetek" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
