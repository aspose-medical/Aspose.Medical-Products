---
title: DICOM naar JPG converteren in C# .NET | Aspose.Medical
weight: 7000
description: Converteer DICOM naar JPG in C# met één aanroep. Stel de JPEG-kwaliteit, het venster en de afbeeldingsgrootte in, converteer elk frame van een multi-frame bestand en schrijf naar een bestand of een stream zonder enige andere imaging-bibliotheek.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="DICOM naar JPG converteren in .NET C#" h2="Sla een DICOM-frame op als een JPEG-bestand in één aanroep. De bibliotheek rendert het frame en codeert de JPEG zelf, zodat het project geen andere imaging-bibliotheek nodig heeft." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM naar JPG in één aanroep">}}

<p><strong>Aspose.Medical for .NET</strong> converteert een DICOM-afbeelding naar een JPG-bestand met één methode. <code>DicomFile.SaveImage</code> rendert het frame zoals een viewer het toont en schrijft zelf het JPEG-bestand. De methode is beschikbaar sinds versie 26.11 en verwijdert <code>System.Drawing</code>, SkiaSharp, ImageSharp en elke andere imaging-bibliotheek uit de conversie.</p>

<div class="codeblock" id="code">
 <h3>Een DICOM-bestand naar JPG converteren - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>De extensie van het pad bepaalt het formaat. <code>.jpg</code> en <code>.jpeg</code> geven een baseline JPEG met een JFIF-header op kwaliteit 90, die elke browser en afbeeldingsviewer leest. Een bestaand bestand op het pad wordt overschreven.</p>

<p>Voordat het frame wordt gecodeerd, voert de renderer het werk uit dat een DICOM-viewer doet:</p>

<ul>
<li>Het decodeert de pixelgegevens van het bestand: ongecomprimeerd, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL of RLE.</li>
<li>Het past de Modality LUT of de rescale slope en intercept toe, en vervolgens het venster dat in het bestand is opgeslagen.</li>
<li>Het verwerkt de fotometrische interpretatie: MONOCHROME1 en MONOCHROME2, RGB, YBR en PALETTE COLOR.</li>
<li>Het tekent de overlay-lagen van het bestand.</li>
</ul>

<p>Dit alles is managed C#-code binnen de ene assembly van het pakket, zodat dezelfde aanroep werkt op Windows, op Linux en in een container.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="De JPEG-kwaliteit instellen">}}

<p>Om de grootte van het bestand te kiezen, geeft u een <code>JpegImageEncoder</code> met uw instellingen mee. Wanneer een encoder wordt opgegeven, bepaalt deze het formaat en is de extensie van het pad vrij.</p>

<div class="codeblock" id="code">
 <h3>Een DICOM-frame opslaan als JPG met een gekozen kwaliteit - C#</h3>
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
<th>Eigenschap</th>
<th>Waarden</th>
<th>Standaard</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>Van 1 (kleinste bestand) tot 100 (beste afbeelding)</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code> of <code>Ratio420</code>; geldt voor kleurenafbeeldingen</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>Wanneer <code>true</code>, wordt een afbeelding zonder kleur weggeschreven met één component in plaats van drie</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>De meeste DICOM-afbeeldingen zijn in grijswaarden. Met <code>DetectGrayscale</code> schrijft de encoder ze weg als JPEG-bestanden met één component, die kleiner zijn dan dezelfde afbeelding opgeslagen in kleur.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Miniaturen en voorvertoningen maken">}}

<p>Een JPG is het gebruikelijke formaat voor een studielijst, een rapport of een webpagina, en deze plaatsen hebben zelden de volledige resolutie nodig. <code>RenderOptions.Viewport</code> schaalt het frame zodat het binnen de opgegeven grootte past en behoudt de beeldverhouding.</p>

<div class="codeblock" id="code">
 <h3>Een JPG-miniatuur van een DICOM-afbeelding maken - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>Een frame van 512 x 400 wordt een miniatuur van 256 x 200. De overlays worden samen met de afbeelding geschaald.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Het venster kiezen voor CT- en MR-afbeeldingen">}}

<p>Een CT- of MR-afbeelding slaat meer grijswaarden op dan een scherm of een JPG kan weergeven, dus het venster bepaalt welk deel van het bereik zichtbaar wordt. Standaard gebruikt de renderer het venster dat in het bestand is opgeslagen. Stel <code>RenderOptions.Window</code> in om uw eigen window center en window width te gebruiken:</p>

<div class="codeblock" id="code">
 <h3>Een CT-snede converteren naar JPG met een longvenster - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p>De <a href="/medical/net/dicom-to-png/">DICOM naar PNG-pagina</a> toont de gebruikelijke CT-vensters, de vensters die in het bestand zijn opgeslagen en de overlay-opties. Dezelfde opties werken voor JPG.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Elk frame van een multi-frame DICOM-bestand converteren">}}

<p>Echografie-loops, angiografie-runs en enhanced CT- en MR-objecten bevatten veel frames in één bestand. <code>SaveImages</code> schrijft één JPG per frame en retourneert de paden van de bestanden:</p>

<div class="codeblock" id="code">
 <h3>Een multi-frame DICOM-bestand converteren naar JPG-bestanden - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>Het framenummer in de bestandsnaam begint bij 1 en wordt aangevuld met nullen, zodat de bestanden in framevolgorde worden gesorteerd. Om een enkel frame te converteren, geeft u de zero-based index mee: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="De JPG naar een stream schrijven">}}

<p>Een webapplicatie heeft geen bestand op schijf nodig. <code>SaveImage</code> en <code>SaveImageAsync</code> schrijven ook naar elke stream, bijvoorbeeld de body van een HTTP-response of een blob in cloudopslag. De stream blijft geopend na de aanroep.</p>

<div class="codeblock" id="code">
 <h3>Een JPG-voorvertoning van een DICOM-bestand naar een stream schrijven - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Wat het JPG-bestand bevat">}}

<p>De JPG is een afbeelding van het frame om naar te kijken. Het is geen kopie van de DICOM-pixelgegevens:</p>

<ul>
<li>Het heeft 8 bits per sample. De 12 of 16 bits die een CT-, MR- of röntgenafbeelding opslaat, worden teruggebracht tot de 256 niveaus van het gekozen venster.</li>
<li>JPEG-compressie is lossy bij elke kwaliteitsinstelling.</li>
<li>De patiënt- en studieattributen van het DICOM-bestand worden niet in de JPG geschreven.</li>
<li>De JPEG-encoder accepteert maximaal 65500 pixels aan elke zijde, dus een groter frame heeft een viewport of een ander formaat nodig.</li>
</ul>

<p>Gebruik JPG voor voorvertoningen, rapporten, lesmateriaal en webpagina's. Wanneer elke pixel van het gerenderde frame ongewijzigd moet blijven, slaat u een <a href="/medical/net/dicom-to-png/">PNG</a> op. Wanneer de opgeslagen waarden zelf van belang zijn, bewaart u de gegevens in DICOM.</p>

<p>Zonder licentie werkt de bibliotheek in evaluatiemodus en tekent een watermerk op elke afbeelding. Een <a href="https://purchase.aspose.com/temporary-license">tijdelijke licentie</a> verwijdert dit voor een proefperiode.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPG-bestand of JPEG binnen DICOM">}}

<p>"DICOM naar JPG" heeft twee betekenissen en ze vereisen verschillende aanroepen:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>U heeft nodig</th>
<th>Resultaat</th>
<th>Aanroep</th>
</tr>
</thead>
<tbody>
<tr><td>Een afbeelding voor een browser, een rapport of een e-mail</td><td>Een <code>.jpg</code>-bestand zonder DICOM-attributen</td><td><code>SaveImage</code>, deze pagina</td></tr>
<tr><td>Een kleiner DICOM-bestand dat een PACS nog steeds accepteert</td><td>Een <code>.dcm</code>-bestand met JPEG-gecomprimeerde pixelgegevens en alle attributen</td><td><code>Transcode</code>, zie <a href="/medical/net/dicom-transfer-syntax-conversion/">transfer syntax-conversie</a></td></tr>
</tbody>
</table>

<p><code>SaveImage</code> schrijft andere afbeeldingsformaten op dezelfde manier: <code>.png</code>, <code>.bmp</code> en <code>.jxl</code> (JPEG XL) worden geselecteerd door de extensie van het pad, net als <code>.jpg</code>.</p>

<p>Voor de omgekeerde richting, een JPG-foto of -scan opgeslagen in een DICOM-bestand, zie <a href="/medical/net/jpg-to-dicom/">JPG naar DICOM</a>.</p>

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
