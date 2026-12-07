---
title: Převod DICOM do PNG v C# .NET | Aspose.Medical
weight: 11000
description: Převod DICOM do PNG v C#. Bezztrátové soubory PNG vykresleného snímku, ve stupních šedi nebo barevné, s vlastním CT oknem, zapnutými či vypnutými překryvy a jedním souborem na snímek vícesnímkového obrazu.
aliases:
  - /cs/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Převod DICOM do PNG v .NET C#" h2="Ukládejte snímky DICOM jako bezztrátové soubory PNG jedním voláním. Snímek ve stupních šedi se stane PNG ve stupních šedi a knihovna soubor zapíše bez jakékoli jiné obrazové knihovny." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM do PNG jedním voláním">}}

<p><strong>Aspose.Medical for .NET</strong> vykreslí snímek DICOM a zapíše jej jako soubor PNG jedinou metodou, <code>DicomFile.SaveImage</code>. Kodér PNG je součástí knihovny od verze 26.11, takže převod nepotřebuje <code>System.Drawing</code>, SkiaSharp ani ImageSharp.</p>

<div class="codeblock" id="code">
 <h3>Převod souboru DICOM do PNG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>PNG je bezztrátový formát, takže soubor obsahuje přesně ty pixely, které vykreslovač vytvořil: žádné blokové artefakty kolem jemných struktur, ostrý text překryvů a čisté hrany pro analýzu obrazu. Snímek bez barvy je zapsán jako 8bitové PNG ve stupních šedi a barevný snímek, například barevný dopplerovský ultrazvuk nebo fotografie, jako 8bitové RGB PNG.</p>

<p>Vykreslovač dekóduje obrazová data jakékoli transfer syntax, kterou knihovna podporuje, aplikuje Modality LUT a okno, zpracuje fotometrickou interpretaci a vykreslí překryvy. Níže uvedené části ukazují, jak jednotlivé kroky ovládat.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Vykreslení CT oken do PNG">}}

<p>Okno vybírá rozsah hodnot, který se stane viditelným. Jeden CT řez poskytuje velmi odlišné obrazy s oknem pro měkké tkáně, plíce a kosti a <code>RenderOptions.Window</code> nastavuje okno pro každý ukládaný soubor:</p>

<div class="codeblock" id="code">
 <h3>Uložení jednoho CT řezu jako PNG se třemi okny - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>Nastavení oken, která radiologický software pro CT běžně nabízí:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Tkáň</th>
<th>Window Center</th>
<th>Window Width</th>
</tr>
</thead>
<tbody>
<tr><td>Měkké tkáně</td><td>40</td><td>400</td></tr>
<tr><td>Plíce</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>Kosti</td><td>400</td><td>1800</td></tr>
<tr><td>Mozek</td><td>40</td><td>80</td></tr>
<tr><td>Játra</td><td>60</td><td>150</td></tr>
<tr><td>Mediastinum</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>Okno se aplikuje po Modality LUT, takže střed a šířka jsou v jednotkách atributu Window Center daného souboru. Třetí argument <code>VoiWindow</code> vybírá funkci standardu DICOM: <code>VoiLutFunction.Linear</code> (výchozí), <code>LinearExact</code> nebo <code>Sigmoid</code>. Okno mění pouze obrazy ve stupních šedi.</p>

<p>Soubor může ukládat několik vlastních oken. <code>WindowIndex</code> vybere jedno z nich podle jeho pozice:</p>

<div class="codeblock" id="code">
 <h3>Použití druhého okna uloženého v souboru DICOM - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>Vykreslení vyvolá výjimku <code>MedicalApiException</code>, pokud soubor na daném indexu žádné okno neukládá. Bez těchto možností vykreslovač použije VOI LUT nebo první okno souboru. Pokud soubor neukládá ani jedno, obraz s více než 8 uloženými bity se vykreslí od nejmenší po největší hodnotu snímku.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Zobrazení nebo skrytí překryvů DICOM">}}

<p>Překryvné roviny nesou anotace, měření a oblasti zájmu. Vykreslovač je ve výchozím nastavení kreslí bíle. Skryjte je pro analýzu obrazu nebo zvolte barvu, která na obraze vynikne:</p>

<div class="codeblock" id="code">
 <h3>Převod DICOM do PNG s překryvy a bez nich - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Převod vícesnímkového souboru DICOM na soubory PNG">}}

<p><code>SaveImages</code> zapíše jeden soubor PNG na snímek. Asynchronní verze přijímá cancellation token, což dlouhá série nebo služba vyžaduje:</p>

<div class="codeblock" id="code">
 <h3>Uložení každého snímku souboru DICOM jako PNG - C#</h3>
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

<p>Soubory se zapisují po jednom snímku. Chcete-li převést jeden snímek, zavolejte <code>SaveImage</code> s jeho indexem počítaným od nuly: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Úroveň komprese PNG a typ barvy">}}

<p>Předejte <code>PngImageEncoder</code> pro změnu způsobu zápisu PNG. Pixely jsou při každé úrovni komprese stejné; liší se pouze velikost souboru a čas.</p>

<div class="codeblock" id="code">
 <h3>Uložení snímku DICOM jako PNG s nastavením kodéru - C#</h3>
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

<p>Ponechte <code>DetectGrayscale</code> na výchozí hodnotě <code>true</code>, abyste získali jednokanálové soubory PNG pro snímky ve stupních šedi. Nastavte jej na <code>false</code>, pokud další krok vašeho pipeline očekává vstup RGB pro každý soubor.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Jednou vykreslit, uložit v několika formátech">}}

<p><code>SaveImage</code> vykreslí snímek při každém volání. Když je jeden snímek potřeba v několika formátech, vykreslete jej jednou pomocí <code>RenderImage</code> a uložte obraz tolikrát, kolikrát potřebujete:</p>

<div class="codeblock" id="code">
 <h3>Uložení jednoho vykresleného snímku jako PNG, JPG a JPEG XL - C#</h3>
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

<p>Stejné volání zapisuje soubory <code>.bmp</code>. Vykreslený obraz také poskytuje přímý přístup ke svým pixelům prostřednictvím <code>CopyPixelsTo</code> a <code>AccessPixelRows</code> pro případy, kdy s nimi pracuje váš vlastní kód.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Co soubor PNG obsahuje">}}

<p>PNG je bezztrátová kopie vykresleného snímku, což je obraz, který prohlížeč zobrazuje se zvoleným oknem. Má 8 bitů na vzorek. Obraz CT, MR nebo rentgenu ukládá 12 nebo 16 bitů a hodnoty mimo okno v PNG nejsou. Soubor také neobsahuje žádné atributy pacienta ani studie a žádnou průhlednost.</p>

<p>Z tohoto důvodu se PNG hodí pro zprávy, publikace, výukové soubory, webové stránky a vstup pro analýzu obrazu pracující s 8bitovými obrázky. Pokud jsou potřeba samotné uložené hodnoty, například pro měření v Hounsfieldových jednotkách, ponechte data ve formátu DICOM. Stránka <a href="/medical/net/dicom-transfer-syntax-conversion/">převod transfer syntax</a> ukazuje, jak zmenšit soubor DICOM bez ztráty jediného bitu.</p>

<p>Bez licence pracuje knihovna ve zkušebním režimu a na každý obraz vykreslí vodoznak. <a href="https://purchase.aspose.com/temporary-license">Dočasná licence</a> jej pro vyzkoušení odstraní.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG nebo JPG pro obrazy DICOM">}}

<table class="table table-bordered">
<thead>
<tr>
<th>Otázka</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>Zůstává vykreslený snímek zachován pixel po pixelu?</td><td>Ano, PNG je bezztrátové</td><td>Ne, JPEG je ztrátové při každé kvalitě</td></tr>
<tr><td>Jak velký je soubor?</td><td>Větší</td><td>Menší a kvalitu si zvolíte</td></tr>
<tr><td>Je snímek ve stupních šedi uložen s jedním kanálem?</td><td>Ano</td><td>Ano</td></tr>
<tr><td>Kde se hodí?</td><td>Zprávy, publikace, analýza obrazu, překryvy s jemným textem</td><td>Náhledy, předběžné náhledy, webové stránky</td></tr>
</tbody>
</table>

<p>Oba formáty pocházejí ze stejného vykreslovače, takže možnosti okna, překryvu a výřezu na této stránce fungují pro oba. Stránka <a href="/medical/net/dicom-to-jpg/">DICOM do JPG</a> pokrývá nastavení kvality JPEG, náhledy a zápis do streamu.</p>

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
