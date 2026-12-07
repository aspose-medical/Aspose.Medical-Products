---
title: DICOM naar PNG converteren in C# .NET | Aspose.Medical
weight: 11000
description: Converteer DICOM naar PNG in C#. Verliesvrije PNG-bestanden van het gerenderde frame, in grijswaarden of kleur, met uw eigen CT-venster, overlays aan of uit, en één bestand per frame van een multi-frame afbeelding.
aliases:
  - /nl/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="DICOM naar PNG converteren in .NET C#" h2="Sla DICOM-frames op als verliesvrije PNG-bestanden in één aanroep. Een grijswaardenframe wordt een grijswaarden-PNG en de bibliotheek schrijft het bestand zonder enige andere imaging-bibliotheek." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM naar PNG in één aanroep">}}

<p><strong>Aspose.Medical for .NET</strong> rendert een DICOM-frame en schrijft het als een PNG-bestand met één methode, <code>DicomFile.SaveImage</code>. De PNG-encoder maakt sinds versie 26.11 deel uit van de bibliotheek, waardoor de conversie geen <code>System.Drawing</code>, SkiaSharp of ImageSharp nodig heeft.</p>

<div class="codeblock" id="code">
 <h3>Een DICOM-bestand naar PNG converteren - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>PNG is verliesvrij, dus het bestand bevat exact de pixels die de renderer heeft geproduceerd: geen blokartefacten rond fijne structuren, scherpe overlay-tekst en strakke randen voor beeldanalyse. Een frame zonder kleur wordt weggeschreven als een 8-bits grijswaarden-PNG, en een kleurenframe, bijvoorbeeld een kleuren-Doppler-echografie of een foto, als een 8-bits RGB-PNG.</p>

<p>De renderer decodeert de pixelgegevens van elke transfer syntax die de bibliotheek ondersteunt, past de Modality LUT en het venster toe, verwerkt de photometric interpretation en tekent de overlays. De onderstaande secties laten zien hoe u elk van deze stappen kunt aansturen.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="CT-vensters naar PNG renderen">}}

<p>Het venster selecteert het bereik van waarden dat zichtbaar wordt. Eén CT-snede levert heel verschillende beelden op met een wekedelen-, long- of botvenster, en <code>RenderOptions.Window</code> stelt het venster in voor elk bestand dat u opslaat:</p>

<div class="codeblock" id="code">
 <h3>Eén CT-snede opslaan als PNG met drie vensters - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>Vensterinstellingen die radiologiesoftware doorgaans biedt voor CT:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Weefsel</th>
<th>Window Center</th>
<th>Window Width</th>
</tr>
</thead>
<tbody>
<tr><td>Weke delen</td><td>40</td><td>400</td></tr>
<tr><td>Long</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>Bot</td><td>400</td><td>1800</td></tr>
<tr><td>Hersenen</td><td>40</td><td>80</td></tr>
<tr><td>Lever</td><td>60</td><td>150</td></tr>
<tr><td>Mediastinum</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>Het venster wordt toegepast na de Modality LUT, dus het midden en de breedte zijn in de eenheden van het attribuut Window Center van het bestand. Een derde argument van <code>VoiWindow</code> selecteert de functie uit de DICOM-standaard: <code>VoiLutFunction.Linear</code> (de standaardwaarde), <code>LinearExact</code> of <code>Sigmoid</code>. Het venster wijzigt alleen grijswaardenafbeeldingen.</p>

<p>Een bestand kan meerdere eigen vensters opslaan. <code>WindowIndex</code> selecteert er een op basis van zijn positie:</p>

<div class="codeblock" id="code">
 <h3>Het tweede venster gebruiken dat in het DICOM-bestand is opgeslagen - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>Het renderen gooit een <code>MedicalApiException</code> wanneer het bestand geen venster op die index opslaat. Zonder deze opties gebruikt de renderer de VOI LUT of het eerste venster van het bestand. Wanneer het bestand geen van beide opslaat, wordt een afbeelding met meer dan 8 opgeslagen bits gerenderd van de kleinste tot de grootste waarde van het frame.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="DICOM-overlays tonen of verbergen">}}

<p>Overlay-lagen bevatten annotaties, metingen en interessegebieden. De renderer tekent ze standaard in het wit. Verberg ze voor beeldanalyse of kies een kleur die opvalt op de afbeelding:</p>

<div class="codeblock" id="code">
 <h3>DICOM naar PNG converteren met en zonder overlays - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Een multi-frame DICOM-bestand naar PNG-bestanden converteren">}}

<p><code>SaveImages</code> schrijft één PNG per frame. De asynchrone versie accepteert een cancellation token, wat een lange serie of een service nodig heeft:</p>

<div class="codeblock" id="code">
 <h3>Elk frame van een DICOM-bestand opslaan als PNG - C#</h3>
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

<p>De bestanden worden één frame per keer weggeschreven. Om één enkel frame te converteren, roept u <code>SaveImage</code> aan met de op nul gebaseerde index: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG-compressieniveau en kleurtype">}}

<p>Geef een <code>PngImageEncoder</code> door om te wijzigen hoe de PNG wordt weggeschreven. De pixels zijn bij elk compressieniveau gelijk; alleen de bestandsgrootte en de verwerkingstijd verschillen.</p>

<div class="codeblock" id="code">
 <h3>Een DICOM-frame opslaan als PNG met encoder-instellingen - C#</h3>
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

<p>Laat <code>DetectGrayscale</code> op de standaardwaarde <code>true</code> staan om PNG-bestanden met één kanaal te krijgen voor grijswaardenframes. Stel dit in op <code>false</code> wanneer de volgende stap in uw pijplijn RGB-invoer verwacht voor elk bestand.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Eén keer renderen, opslaan in meerdere formaten">}}

<p><code>SaveImage</code> rendert het frame bij elke aanroep. Wanneer één frame in meerdere formaten nodig is, rendert u het eenmaal met <code>RenderImage</code> en slaat u de afbeelding zo vaak op als u wilt:</p>

<div class="codeblock" id="code">
 <h3>Eén gerenderd frame opslaan als PNG, JPG en JPEG XL - C#</h3>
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

<p>Dezelfde aanroep schrijft ook <code>.bmp</code>-bestanden. De gerenderde afbeelding biedt bovendien directe toegang tot de pixels via <code>CopyPixelsTo</code> en <code>AccessPixelRows</code>, voor gevallen waarin uw eigen code ermee werkt.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Wat het PNG-bestand bevat">}}

<p>De PNG is een verliesvrije kopie van het gerenderde frame, wat het beeld is dat een viewer toont met het gekozen venster. Het heeft 8 bits per sample. Een CT-, MR- of röntgenafbeelding slaat 12 of 16 bits op, en de waarden buiten het venster bevinden zich niet in de PNG. Het bestand bevat ook geen patiënt- of studieattributen en geen transparantie.</p>

<p>Om deze reden is een PNG geschikt voor rapporten, publicaties, lesmateriaal, webpagina's en als invoer voor beeldanalyse die op 8-bits afbeeldingen werkt. Wanneer de opgeslagen waarden zelf nodig zijn, bijvoorbeeld voor metingen in Hounsfield-eenheden, bewaart u de gegevens in DICOM. De <a href="/medical/net/dicom-transfer-syntax-conversion/">pagina over transfer syntax-conversie</a> laat zien hoe u een DICOM-bestand kleiner maakt zonder ook maar één bit te verliezen.</p>

<p>Zonder licentie werkt de bibliotheek in evaluatiemodus en tekent deze een watermerk op elke afbeelding. Een <a href="https://purchase.aspose.com/temporary-license">tijdelijke licentie</a> verwijdert dit voor een proefperiode.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG of JPG voor DICOM-afbeeldingen">}}

<table class="table table-bordered">
<thead>
<tr>
<th>Vraag</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>Blijft het gerenderde frame pixel voor pixel behouden?</td><td>Ja, PNG is verliesvrij</td><td>Nee, JPEG is bij elke kwaliteit verliesgevend</td></tr>
<tr><td>Hoe groot is het bestand?</td><td>Groter</td><td>Kleiner, en u kiest zelf de kwaliteit</td></tr>
<tr><td>Wordt een grijswaardenframe opgeslagen met één kanaal?</td><td>Ja</td><td>Ja</td></tr>
<tr><td>Waarvoor is het geschikt?</td><td>Rapporten, publicaties, beeldanalyse, overlays met fijne tekst</td><td>Miniaturen, voorvertoningen, webpagina's</td></tr>
</tbody>
</table>

<p>Beide formaten komen uit dezelfde renderer, dus de opties voor venster, overlay en viewport op deze pagina werken voor beide. De <a href="/medical/net/dicom-to-jpg/">DICOM naar JPG-pagina</a> behandelt de JPEG-kwaliteitsinstellingen, miniaturen en het schrijven naar een stream.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Leermiddelen" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Documentatie" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Ontwikkelaarsgids" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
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
