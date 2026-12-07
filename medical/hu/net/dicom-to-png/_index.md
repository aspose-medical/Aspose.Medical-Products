---
title: DICOM konvertálása PNG formátumba C# .NET-ben | Aspose.Medical
weight: 11000
description: DICOM konvertálása PNG-be C#-ban. Veszteségmentes PNG-fájlok a renderelt képkockából, szürkeárnyalatos vagy színes formátumban, saját CT-ablakkal, be- vagy kikapcsolt overlay-ekkel, és többképkockás kép esetén képkockánként egy fájllal.
aliases:
  - /hu/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="DICOM konvertálása PNG formátumba .NET C#-ban" h2="DICOM-képkockák mentése veszteségmentes PNG-fájlként egyetlen hívással. A szürkeárnyalatos képkockából szürkeárnyalatos PNG lesz, és a könyvtár más képkezelő könyvtár nélkül írja meg a fájlt." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM PNG-be egyetlen hívással">}}

<p>Az <strong>Aspose.Medical for .NET</strong> rendereli a DICOM-képkockát, és egyetlen metódussal, a <code>DicomFile.SaveImage</code> segítségével PNG-fájlként menti. A PNG-kódoló a 26.11-es verzió óta a könyvtár része, így a konverzióhoz nincs szükség a <code>System.Drawing</code>, a SkiaSharp vagy az ImageSharp használatára.</p>

<div class="codeblock" id="code">
 <h3>DICOM-fájl konvertálása PNG-be - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>A PNG veszteségmentes, így a fájl pontosan azokat a képpontokat tartalmazza, amelyeket a renderelő előállított: nincsenek blokkos műtermékek a finom struktúrák körül, éles az overlay szöveg, és tiszták az élek a képelemzéshez. A szín nélküli képkocka 8 bites szürkeárnyalatos PNG-ként, a színes képkocka – például egy színes Doppler-ultrahang vagy egy fénykép – pedig 8 bites RGB PNG-ként íródik ki.</p>

<p>A renderelő dekódolja a könyvtár által támogatott bármely transfer syntax képpontadatait, alkalmazza a Modality LUT-ot és az ablakot, kezeli a fotometriai értelmezést, és kirajzolja az overlay-eket. Az alábbi szakaszok bemutatják, hogyan vezérelheti ezeket a lépéseket.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="CT-ablakok renderelése PNG-be">}}

<p>Az ablak határozza meg a láthatóvá váló értéktartományt. Egyetlen CT-szelet nagyon eltérő képet ad lágyrész-, tüdő- és csontablakkal, a <code>RenderOptions.Window</code> pedig beállítja az ablakot minden mentett fájlhoz:</p>

<div class="codeblock" id="code">
 <h3>Egy CT-szelet mentése PNG-ként három ablakkal - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>A radiológiai szoftverek által CT-hez gyakran kínált ablakbeállítások:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Szövet</th>
<th>Ablakközép</th>
<th>Ablakszélesség</th>
</tr>
</thead>
<tbody>
<tr><td>Lágyrész</td><td>40</td><td>400</td></tr>
<tr><td>Tüdő</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>Csont</td><td>400</td><td>1800</td></tr>
<tr><td>Agy</td><td>40</td><td>80</td></tr>
<tr><td>Máj</td><td>60</td><td>150</td></tr>
<tr><td>Mediastinum</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>Az ablak alkalmazása a Modality LUT után történik, így a közép és a szélesség a fájl Window Center attribútumának mértékegységében értendő. A <code>VoiWindow</code> harmadik argumentuma a DICOM-szabvány függvényét választja ki: <code>VoiLutFunction.Linear</code> (alapértelmezett), <code>LinearExact</code> vagy <code>Sigmoid</code>. Az ablak csak a szürkeárnyalatos képeket módosítja.</p>

<p>Egy fájl több saját ablakot is tárolhat. A <code>WindowIndex</code> a pozíciója alapján választ ki egyet ezek közül:</p>

<div class="codeblock" id="code">
 <h3>A DICOM-fájlban tárolt második ablak használata - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>A renderelés <code>MedicalApiException</code> kivételt dob, ha a fájl nem tárol ablakot az adott indexen. Ezen beállítások nélkül a renderelő a VOI LUT-ot vagy a fájl első ablakát használja. Ha a fájl egyikkel sem rendelkezik, a 8-nál több tárolt bitet tartalmazó kép a képkocka legkisebb értékétől a legnagyobb értékéig kerül renderelésre.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="DICOM overlay-ek megjelenítése vagy elrejtése">}}

<p>Az overlay rétegek annotációkat, méréseket és érdeklődési területeket (ROI) hordoznak. A renderelő alapértelmezés szerint fehér színnel rajzolja ki őket. Képelemzéshez elrejtheti őket, vagy választhat egy, a képen jól kiemelkedő színt:</p>

<div class="codeblock" id="code">
 <h3>DICOM konvertálása PNG-be overlay-ekkel és azok nélkül - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Többképkockás DICOM-fájl konvertálása PNG-fájlokká">}}

<p>A <code>SaveImages</code> képkockánként egy PNG-fájlt ír ki. Az aszinkron változat egy cancellation tokent fogad, amelyre egy hosszú sorozatnál vagy egy szolgáltatásnál szükség van:</p>

<div class="codeblock" id="code">
 <h3>Egy DICOM-fájl minden képkockájának mentése PNG-ként - C#</h3>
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

<p>A fájlok képkockánként íródnak ki. Egyetlen képkocka konvertálásához hívja meg a <code>SaveImage</code> metódust annak nulla alapú indexével: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG tömörítési szint és színtípus">}}

<p>Adjon át egy <code>PngImageEncoder</code> példányt a PNG kiírási módjának módosításához. A képpontok minden tömörítési szinten azonosak; csak a fájlméret és az időtartam különbözik.</p>

<div class="codeblock" id="code">
 <h3>DICOM-képkocka mentése PNG-ként kódolóbeállításokkal - C#</h3>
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

<p>Hagyja a <code>DetectGrayscale</code> értékét az alapértelmezett <code>true</code> beállításon, hogy egycsatornás PNG-fájlokat kapjon a szürkeárnyalatos képkockákhoz. Állítsa <code>false</code> értékre, ha a feldolgozási lánc következő lépése minden fájlhoz RGB-bemenetet vár.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Egyszeri renderelés, mentés több formátumban">}}

<p>A <code>SaveImage</code> minden híváskor rendereli a képkockát. Ha egy képkockára több formátumban is szükség van, renderelje le egyszer a <code>RenderImage</code> segítségével, majd mentse el a képet annyiszor, ahányszor szükséges:</p>

<div class="codeblock" id="code">
 <h3>Egy renderelt képkocka mentése PNG, JPG és JPEG XL formátumban - C#</h3>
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

<p>Ugyanez a hívás <code>.bmp</code> fájlokat is kiír. A renderelt kép közvetlen hozzáférést is biztosít a képpontjaihoz a <code>CopyPixelsTo</code> és az <code>AccessPixelRows</code> metódusokon keresztül arra az esetre, ha a saját kódja dolgozik velük.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Mit tartalmaz a PNG-fájl">}}

<p>A PNG a renderelt képkocka veszteségmentes másolata, vagyis az a kép, amelyet egy megjelenítő a kiválasztott ablakkal mutat. Mintánként 8 bitet tartalmaz. Egy CT-, MR- vagy röntgenkép 12 vagy 16 bitet tárol, és az ablakon kívüli értékek nem szerepelnek a PNG-ben. A fájl nem tartalmaz beteg- vagy vizsgálati attribútumokat, és átlátszóságot sem.</p>

<p>Emiatt a PNG kiválóan alkalmas leletekhez, publikációkhoz, oktatási anyagokhoz, weboldalakhoz, valamint 8 bites képeken dolgozó képelemzések bemeneteként. Ha magukra a tárolt értékekre van szükség – például Hounsfield-egységben végzett mérésekhez –, tartsa az adatokat DICOM formátumban. A <a href="/medical/net/dicom-transfer-syntax-conversion/">transfer syntax konverziós oldal</a> bemutatja, hogyan tehető kisebbé egy DICOM-fájl egyetlen bit elvesztése nélkül.</p>

<p>Licenc nélkül a könyvtár kiértékelő módban működik, és minden képre vízjelet rajzol. Egy <a href="https://purchase.aspose.com/temporary-license">ideiglenes licenc</a> eltávolítja ezt a próbaidőszak alatt.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG vagy JPG a DICOM-képekhez">}}

<table class="table table-bordered">
<thead>
<tr>
<th>Kérdés</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>Képpontról képpontra megmarad a renderelt képkocka?</td><td>Igen, a PNG veszteségmentes</td><td>Nem, a JPEG minden minőségi szinten veszteséges</td></tr>
<tr><td>Mekkora a fájlméret?</td><td>Nagyobb</td><td>Kisebb, és a minőség választható</td></tr>
<tr><td>A szürkeárnyalatos képkocka egy csatornán tárolódik?</td><td>Igen</td><td>Igen</td></tr>
<tr><td>Mire alkalmas?</td><td>Leletek, publikációk, képelemzés, finom szövegű overlay-ek</td><td>Bélyegképek, előnézetek, weboldalak</td></tr>
</tbody>
</table>

<p>Mindkét formátum ugyanabból a renderelőből származik, így az ezen az oldalon található ablak-, overlay- és nézetablak-beállítások mindkettőnél működnek. A <a href="/medical/net/dicom-to-jpg/">DICOM konvertálása JPG-be oldal</a> bemutatja a JPEG minőségi beállításait, a bélyegképeket és a streambe történő írást.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Tanulási erőforrások" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Dokumentáció" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Fejlesztői útmutató" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="API-referenciák" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Terméktámogatás" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Ingyenes támogatás" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Fizetett támogatás" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blog" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Miért az Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Ügyfelek listája" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Sikertörténetek" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
