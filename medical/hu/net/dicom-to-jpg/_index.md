---
title: DICOM konvertálása JPG-re C# .NET-ben | Aspose.Medical
weight: 7000
description: Konvertáljon DICOM-ot JPG-re C#-ban egyetlen hívással. Állítsa be a JPEG-minőséget, az ablakot és a képméretet, konvertálja egy többképes fájl minden képkockáját, és írjon fájlba vagy adatfolyamba bármilyen más képfeldolgozó könyvtár nélkül.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="DICOM konvertálása JPG-re .NET C#-ban" h2="Mentse el a DICOM képkockát JPEG-fájlként egyetlen hívással. A könyvtár maga rendereli a képkockát és kódolja a JPEG-et, így a projektnek nincs szüksége más képfeldolgozó könyvtárra." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM-ból JPG egyetlen hívással">}}

<p>Az <strong>Aspose.Medical for .NET</strong> egyetlen metódussal konvertál egy DICOM-képet JPG-fájllá. A <code>DicomFile.SaveImage</code> úgy rendereli a képkockát, ahogyan egy megjelenítő mutatja, és maga írja meg a JPEG-fájlt. A metódus a 26.11-es verzió óta érhető el, és szükségtelenné teszi a <code>System.Drawing</code>, a SkiaSharp, az ImageSharp és minden más képfeldolgozó könyvtár használatát a konverzióhoz.</p>

<div class="codeblock" id="code">
 <h3>DICOM-fájl konvertálása JPG-re - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>Az elérési út kiterjesztése határozza meg a formátumot. A <code>.jpg</code> és a <code>.jpeg</code> alapértelmezett, 90-es minőségű, JFIF-fejléccel ellátott baseline JPEG-et eredményez, amelyet minden böngésző és képmegjelenítő olvasni tud. Az adott elérési úton lévő meglévő fájl felülíródik.</p>

<p>A képkocka kódolása előtt a renderelő elvégzi a DICOM-megjelenítő feladatait:</p>

<ul>
<li>Dekódolja a fájl pixeladatait: tömörítetlen, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL vagy RLE.</li>
<li>Alkalmazza a Modality LUT-ot vagy a rescale slope és intercept értékeket, majd a fájlban tárolt ablakot.</li>
<li>Kezeli a fotometriai értelmezést: MONOCHROME1 és MONOCHROME2, RGB, YBR és PALETTE COLOR.</li>
<li>Kirajzolja a fájl overlay rétegeit.</li>
</ul>

<p>Mindez felügyelt C# kód a csomag egyetlen szerelvényén belül, így ugyanaz a hívás működik Windows rendszeren, Linuxon és konténerben is.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="A JPEG-minőség beállítása">}}

<p>A fájl méretének megválasztásához adjon át egy <code>JpegImageEncoder</code> objektumot a beállításaival. Ha kódoló van megadva, az dönti el a formátumot, és az elérési út kiterjesztése szabadon választható.</p>

<div class="codeblock" id="code">
 <h3>DICOM képkocka mentése JPG-ként választott minőséggel - C#</h3>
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
<th>Tulajdonság</th>
<th>Értékek</th>
<th>Alapértelmezett</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>1-től (legkisebb fájl) 100-ig (legjobb kép)</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code> vagy <code>Ratio420</code>; színes képekre vonatkozik</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>Ha <code>true</code>, a szín nélküli képet három helyett egy komponenssel írja ki</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>A legtöbb DICOM-kép szürkeárnyalatos. A <code>DetectGrayscale</code> használatával a kódoló egykomponensű JPEG-fájlként írja ki őket, amelyek kisebbek, mint ugyanaz a kép színesként tárolva.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Bélyegképek és előnézetek létrehozása">}}

<p>A JPG a megszokott formátum a vizsgálati listákhoz, leletekhez vagy weboldalakhoz, és ezeken a helyeken ritkán van szükség a teljes felbontásra. A <code>RenderOptions.Viewport</code> úgy méretezi a képkockát, hogy az beleférjen a megadott méretbe, miközben megőrzi a képarányt.</p>

<div class="codeblock" id="code">
 <h3>JPG bélyegkép létrehozása DICOM-képről - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>Egy 512 x 400-as képkockából 256 x 200-as bélyegkép lesz. Az overlay-ek a képpel együtt méreteződnek.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Ablak kiválasztása CT- és MR-képekhez">}}

<p>Egy CT- vagy MR-kép több szürkeárnyalatot tárol, mint amennyit egy képernyő vagy egy JPG képes megjeleníteni, ezért az ablak dönti el, hogy a tartomány melyik része válik láthatóvá. Alapértelmezés szerint a renderelő a fájlban tárolt ablakot használja. Állítsa be a <code>RenderOptions.Window</code> tulajdonságot saját ablak-középpont és ablak-szélesség használatához:</p>

<div class="codeblock" id="code">
 <h3>CT-szelet konvertálása JPG-re tüdőablakkal - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p>A <a href="/medical/net/dicom-to-png/">DICOM to PNG oldal</a> bemutatja a gyakori CT-ablakokat, a fájlban tárolt ablakokat és az overlay-beállításokat. Ugyanezek a beállítások működnek JPG esetén is.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Többképes DICOM-fájl minden képkockájának konvertálása">}}

<p>Az ultrahang-hurkok, angiográfiás sorozatok, valamint a továbbfejlesztett CT- és MR-objektumok több képkockát tárolnak egy fájlban. A <code>SaveImages</code> képkockánként egy JPG-t ír ki, és visszaadja a fájlok elérési útjait:</p>

<div class="codeblock" id="code">
 <h3>Többképes DICOM-fájl konvertálása JPG-fájlokká - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>A fájlnévben szereplő képkockaszám 1-től indul és nullákkal van kiegészítve, így a fájlok képkockák szerinti sorrendben rendeződnek. Egyetlen képkocka konvertálásához adja át a nullaalapú indexét: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="A JPG írása adatfolyamba">}}

<p>Egy webalkalmazásnak nincs szüksége lemezen lévő fájlra. A <code>SaveImage</code> és a <code>SaveImageAsync</code> bármilyen adatfolyamba is képes írni, például egy HTTP-válasz törzsébe vagy egy felhőtárhely blob-jába. Az adatfolyam a hívás után nyitva marad.</p>

<div class="codeblock" id="code">
 <h3>DICOM-fájl JPG-előnézetének írása adatfolyamba - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Mit tartalmaz a JPG-fájl">}}

<p>A JPG a képkockáról készült kép, amelyet emberek néznek meg. Nem másolata a DICOM pixeladatoknak:</p>

<ul>
<li>Mintánként 8 bitet tartalmaz. A CT-, MR- vagy röntgenkép által tárolt 12 vagy 16 bit a választott ablak 256 szintjére csökken.</li>
<li>A JPEG-tömörítés minden minőségi beállításnál veszteséges.</li>
<li>A DICOM-fájl beteg- és vizsgálati attribútumai nem kerülnek bele a JPG-be.</li>
<li>A JPEG-kódoló oldalanként legfeljebb 65500 képpontot fogad el, így egy nagyobb képkockához viewport vagy másik formátum szükséges.</li>
</ul>

<p>Használjon JPG-t előnézetekhez, leletekhez, oktatási anyagokhoz és weboldalakhoz. Ha a renderelt képkocka minden képpontjának pontosan meg kell maradnia, mentsen <a href="/medical/net/dicom-to-png/">PNG</a>-t. Ha maguk a tárolt értékek számítanak, tartsa meg az adatokat DICOM-ban.</p>

<p>Licenc nélkül a könyvtár kiértékelő módban működik, és minden képre vízjelet rajzol. Egy <a href="https://purchase.aspose.com/temporary-license">ideiglenes licenc</a> eltávolítja ezt a próbaidőszak alatt.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPG-fájl vagy JPEG a DICOM-on belül">}}

<p>A "DICOM to JPG" két dolgot jelenthet, és ezekhez különböző hívások szükségesek:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Amire szüksége van</th>
<th>Eredmény</th>
<th>Hívás</th>
</tr>
</thead>
<tbody>
<tr><td>Egy kép böngészőhöz, lelethez vagy e-mailhez</td><td>Egy <code>.jpg</code> fájl DICOM-attribútumok nélkül</td><td><code>SaveImage</code>, ez az oldal</td></tr>
<tr><td>Egy kisebb DICOM-fájl, amelyet a PACS még elfogad</td><td>Egy <code>.dcm</code> fájl JPEG-tömörített pixeladatokkal és az összes attribútummal</td><td><code>Transcode</code>, lásd: <a href="/medical/net/dicom-transfer-syntax-conversion/">transfer syntax conversion</a></td></tr>
</tbody>
</table>

<p>A <code>SaveImage</code> más képformátumokat is ugyanilyen módon ír ki: a <code>.png</code>, a <code>.bmp</code> és a <code>.jxl</code> (JPEG XL) az elérési út kiterjesztésével választható ki, akárcsak a <code>.jpg</code>.</p>

<p>Az ellenkező irányhoz, azaz egy JPG-fotó vagy szkennelés DICOM-fájlban való tárolásához lásd: <a href="/medical/net/jpg-to-dicom/">JPG to DICOM</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Tanulási források" tabId="resources" >}}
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
