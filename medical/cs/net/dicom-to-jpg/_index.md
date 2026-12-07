---
title: Převod DICOM do JPG v C# .NET | Aspose.Medical
weight: 7000
description: Převeďte DICOM do JPG v C# jedním voláním. Nastavte kvalitu JPEG, okno a velikost obrázku, převeďte každý snímek vícesnímkového souboru a zapište do souboru nebo streamu bez jakékoli jiné grafické knihovny.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Převod DICOM do JPG v .NET C#" h2="Uložte snímek DICOM jako soubor JPEG jedním voláním. Knihovna sama vykreslí snímek a zakóduje JPEG, takže projekt nepotřebuje žádnou další grafickou knihovnu." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM do JPG jedním voláním">}}

<p><strong>Aspose.Medical for .NET</strong> převádí obrázek DICOM do souboru JPG jedinou metodou. <code>DicomFile.SaveImage</code> vykreslí snímek tak, jak jej zobrazuje prohlížeč, a sám zapíše soubor JPEG. Metoda je dostupná od verze 26.11 a odstraňuje z převodu <code>System.Drawing</code>, SkiaSharp, ImageSharp i všechny ostatní grafické knihovny.</p>

<div class="codeblock" id="code">
 <h3>Převod souboru DICOM do JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>Přípona cesty určuje formát. <code>.jpg</code> a <code>.jpeg</code> vytvoří základní JPEG s hlavičkou JFIF v kvalitě 90, který přečte každý prohlížeč a zobrazovač obrázků. Existující soubor na dané cestě bude přepsán.</p>

<p>Před zakódováním snímku provede renderer práci, kterou dělá prohlížeč DICOM:</p>

<ul>
<li>Dekóduje obrazová data souboru: nekomprimovaná, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL nebo RLE.</li>
<li>Aplikuje Modality LUT nebo rescale slope a intercept a poté okno uložené v souboru.</li>
<li>Zpracuje fotometrickou interpretaci: MONOCHROME1 a MONOCHROME2, RGB, YBR a PALETTE COLOR.</li>
<li>Vykreslí překryvné vrstvy (overlay planes) souboru.</li>
</ul>

<p>To vše je spravovaný kód C# uvnitř jediného sestavení balíčku, takže stejné volání funguje ve Windows, v Linuxu i v kontejneru.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Nastavení kvality JPEG">}}

<p>Chcete-li zvolit velikost souboru, předejte <code>JpegImageEncoder</code> s vaším nastavením. Když je zadán kodér, určuje formát on a přípona cesty je libovolná.</p>

<div class="codeblock" id="code">
 <h3>Uložení snímku DICOM jako JPG se zvolenou kvalitou - C#</h3>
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
<th>Vlastnost</th>
<th>Hodnoty</th>
<th>Výchozí</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>Od 1 (nejmenší soubor) do 100 (nejlepší obraz)</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code> nebo <code>Ratio420</code>; platí pro barevné obrázky</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>Když je <code>true</code>, obrázek bez barev se zapíše s jednou složkou místo tří</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>Většina obrázků DICOM je ve stupních šedi. S <code>DetectGrayscale</code> je kodér zapisuje jako jednosložkové soubory JPEG, které jsou menší než stejný obrázek uložený jako barevný.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Vytváření miniatur a náhledů">}}

<p>JPG je obvyklý formát pro seznam studií, zprávu nebo webovou stránku a tato místa zřídka potřebují plné rozlišení. <code>RenderOptions.Viewport</code> změní měřítko snímku tak, aby se vešel do zadané velikosti, a zachová poměr stran.</p>

<div class="codeblock" id="code">
 <h3>Vytvoření JPG miniatury obrázku DICOM - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>Snímek 512 x 400 se stane miniaturou 256 x 200. Překryvné vrstvy se škálují společně s obrázkem.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Volba okna pro obrázky CT a MR">}}

<p>Obrázek CT nebo MR ukládá více úrovní šedi, než dokáže zobrazit obrazovka nebo JPG, takže okno rozhoduje o tom, která část rozsahu bude viditelná. Ve výchozím nastavení renderer používá okno uložené v souboru. Nastavte <code>RenderOptions.Window</code> pro použití vlastního středu okna a šířky okna:</p>

<div class="codeblock" id="code">
 <h3>Převod řezu CT do JPG s plicním oknem - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p>Stránka <a href="/medical/net/dicom-to-png/">DICOM do PNG</a> ukazuje běžná okna CT, okna uložená v souboru a možnosti překryvných vrstev. Stejné možnosti fungují i pro JPG.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Převod každého snímku vícesnímkového souboru DICOM">}}

<p>Ultrazvukové smyčky, angiografické sekvence a rozšířené objekty CT a MR obsahují mnoho snímků v jednom souboru. <code>SaveImages</code> zapíše jeden JPG na snímek a vrátí cesty k souborům:</p>

<div class="codeblock" id="code">
 <h3>Převod vícesnímkového souboru DICOM do souborů JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>Číslo snímku v názvu souboru začíná od 1 a je doplněno nulami, takže se soubory řadí v pořadí snímků. Chcete-li převést jeden snímek, předejte jeho index počítaný od nuly: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Zápis JPG do streamu">}}

<p>Webová aplikace nepotřebuje soubor na disku. <code>SaveImage</code> a <code>SaveImageAsync</code> také zapisují do libovolného streamu, například do těla odpovědi HTTP nebo do objektu blob v cloudovém úložišti. Stream zůstává po volání otevřený.</p>

<div class="codeblock" id="code">
 <h3>Zápis náhledu JPG souboru DICOM do streamu - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Co obsahuje soubor JPG">}}

<p>JPG je obrázek snímku určený k prohlížení lidmi. Není to kopie obrazových dat DICOM:</p>

<ul>
<li>Má 8 bitů na vzorek. 12 nebo 16 bitů, které ukládá obrázek CT, MR nebo rentgenu, je redukováno na 256 úrovní zvoleného okna.</li>
<li>Komprese JPEG je ztrátová při každém nastavení kvality.</li>
<li>Atributy pacienta a studie ze souboru DICOM se do JPG nezapisují.</li>
<li>Kodér JPEG přijímá maximálně 65500 pixelů na každé straně, takže větší snímek vyžaduje viewport nebo jiný formát.</li>
</ul>

<p>Použijte JPG pro náhledy, zprávy, výukové materiály a webové stránky. Pokud musí každý pixel vykresleného snímku zůstat tak, jak je, uložte <a href="/medical/net/dicom-to-png/">PNG</a>. Pokud záleží na samotných uložených hodnotách, ponechte data v DICOM.</p>

<p>Bez licence pracuje knihovna ve zkušebním režimu a na každý obrázek vykresluje vodoznak. <a href="https://purchase.aspose.com/temporary-license">Dočasná licence</a> jej pro vyzkoušení odstraní.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Soubor JPG nebo JPEG uvnitř DICOM">}}

<p>„DICOM do JPG“ má dva významy a vyžadují různá volání:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Potřebujete</th>
<th>Výsledek</th>
<th>Volání</th>
</tr>
</thead>
<tbody>
<tr><td>Obrázek pro prohlížeč, zprávu nebo e-mail</td><td>Soubor <code>.jpg</code> bez atributů DICOM</td><td><code>SaveImage</code>, tato stránka</td></tr>
<tr><td>Menší soubor DICOM, který PACS stále přijme</td><td>Soubor <code>.dcm</code> s obrazovými daty komprimovanými JPEG a všemi atributy</td><td><code>Transcode</code>, viz <a href="/medical/net/dicom-transfer-syntax-conversion/">převod přenosové syntaxe</a></td></tr>
</tbody>
</table>

<p><code>SaveImage</code> zapisuje i další obrazové formáty stejným způsobem: <code>.png</code>, <code>.bmp</code> a <code>.jxl</code> (JPEG XL) se vybírají příponou cesty, stejně jako <code>.jpg</code>.</p>

<p>Pro opačný směr, tedy fotografii nebo sken JPG uložený v souboru DICOM, viz <a href="/medical/net/jpg-to-dicom/">JPG do DICOM</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Výukové zdroje" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Dokumentace" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Příručka pro vývojáře" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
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
