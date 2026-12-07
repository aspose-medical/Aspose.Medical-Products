---
title: Konvertera DICOM till PNG i C# .NET | Aspose.Medical
weight: 11000
description: Konvertera DICOM till PNG i C#. Förlustfria PNG-filer av den renderade bildrutan, i gråskala eller färg, med ditt eget CT-fönster, överlägg på eller av, och en fil per bildruta för en bild med flera bildrutor.
aliases:
  - /sv/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Konvertera DICOM till PNG i .NET C#" h2="Spara DICOM-bildrutor som förlustfria PNG-filer i ett enda anrop. En gråskalebildruta blir en gråskale-PNG, och biblioteket skriver filen utan något annat bildbibliotek." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM till PNG i ett anrop">}}

<p><strong>Aspose.Medical for .NET</strong> renderar en DICOM-bildruta och skriver den som en PNG-fil med en enda metod, <code>DicomFile.SaveImage</code>. PNG-kodaren ingår i biblioteket sedan version 26.11, så konverteringen kräver varken <code>System.Drawing</code>, SkiaSharp eller ImageSharp.</p>

<div class="codeblock" id="code">
 <h3>Konvertera en DICOM-fil till PNG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>PNG är förlustfritt, så filen innehåller exakt de pixlar som renderaren producerade: inga blockartefakter runt fina strukturer, skarp överläggstext och rena kanter för bildanalys. En bildruta utan färg skrivs som en 8-bitars gråskale-PNG, och en färgbildruta, till exempel ett färgdopplerultraljud eller ett fotografi, som en 8-bitars RGB-PNG.</p>

<p>Renderaren avkodar pixeldata för alla överföringssyntaxer som biblioteket stöder, tillämpar Modality LUT och fönstret, hanterar den fotometriska tolkningen och ritar överläggen. Avsnitten nedan visar hur du styr vart och ett av dessa steg.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Rendera CT-fönster till PNG">}}

<p>Fönstret väljer det värdeintervall som blir synligt. Ett och samma CT-snitt ger mycket olika bilder med ett mjukdels-, ett lung- och ett benfönster, och <code>RenderOptions.Window</code> ställer in fönstret för varje fil du sparar:</p>

<div class="codeblock" id="code">
 <h3>Spara ett CT-snitt som PNG med tre fönster - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>Fönsterinställningar som radiologiprogramvara vanligtvis erbjuder för CT:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Vävnad</th>
<th>Window Center</th>
<th>Window Width</th>
</tr>
</thead>
<tbody>
<tr><td>Mjukdelar</td><td>40</td><td>400</td></tr>
<tr><td>Lunga</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>Ben</td><td>400</td><td>1800</td></tr>
<tr><td>Hjärna</td><td>40</td><td>80</td></tr>
<tr><td>Lever</td><td>60</td><td>150</td></tr>
<tr><td>Mediastinum</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>Fönstret tillämpas efter Modality LUT, så mittpunkt och bredd anges i samma enheter som filens Window Center-attribut. Ett tredje argument till <code>VoiWindow</code> väljer funktionen i DICOM-standarden: <code>VoiLutFunction.Linear</code> (standard), <code>LinearExact</code> eller <code>Sigmoid</code>. Fönstret ändrar endast gråskalebilder.</p>

<p>En fil kan lagra flera egna fönster. <code>WindowIndex</code> väljer ett av dem utifrån dess position:</p>

<div class="codeblock" id="code">
 <h3>Använd det andra fönstret som lagras i DICOM-filen - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>Renderingen kastar <code>MedicalApiException</code> om filen inte lagrar något fönster vid det indexet. Utan dessa alternativ använder renderaren VOI LUT eller det första fönstret i filen. När filen inte lagrar någotdera renderas en bild med fler än 8 lagrade bitar från bildrutans lägsta till högsta värde.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Visa eller dölj DICOM-överlägg">}}

<p>Överläggsplan bär anteckningar, mätningar och intresseområden. Renderaren ritar dem i vitt som standard. Dölj dem för bildanalys, eller välj en färg som syns tydligt på bilden:</p>

<div class="codeblock" id="code">
 <h3>Konvertera DICOM till PNG med och utan överlägg - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Konvertera en DICOM-fil med flera bildrutor till PNG-filer">}}

<p><code>SaveImages</code> skriver en PNG per bildruta. Den asynkrona versionen tar en cancellation token, vilket behövs för en lång serie eller en tjänst:</p>

<div class="codeblock" id="code">
 <h3>Spara varje bildruta i en DICOM-fil som PNG - C#</h3>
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

<p>Filerna skrivs en bildruta i taget. För att konvertera en enskild bildruta anropar du <code>SaveImage</code> med dess nollbaserade index: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG-komprimeringsnivå och färgtyp">}}

<p>Skicka med en <code>PngImageEncoder</code> för att ändra hur PNG-filen skrivs. Pixlarna är desamma vid varje komprimeringsnivå; endast filstorleken och tiden skiljer sig åt.</p>

<div class="codeblock" id="code">
 <h3>Spara en DICOM-bildruta som PNG med kodarinställningar - C#</h3>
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

<p>Lämna <code>DetectGrayscale</code> på standardvärdet <code>true</code> för att få enkanaliga PNG-filer för gråskalebildrutor. Ställ in det på <code>false</code> när nästa steg i din pipeline förväntar sig RGB-indata för varje fil.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Rendera en gång, spara i flera format">}}

<p><code>SaveImage</code> renderar bildrutan vid varje anrop. När en bildruta behövs i flera format renderar du den en gång med <code>RenderImage</code> och sparar bilden så många gånger du behöver:</p>

<div class="codeblock" id="code">
 <h3>Spara en renderad bildruta som PNG, JPG och JPEG XL - C#</h3>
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

<p>Samma anrop skriver <code>.bmp</code>-filer. Den renderade bilden ger också direkt åtkomst till sina pixlar via <code>CopyPixelsTo</code> och <code>AccessPixelRows</code>, för de fall där din egen kod arbetar med dem.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Vad PNG-filen innehåller">}}

<p>PNG-filen är en förlustfri kopia av den renderade bildrutan, det vill säga den bild som en visare visar med det valda fönstret. Den har 8 bitar per sampel. En CT-, MR- eller röntgenbild lagrar 12 eller 16 bitar, och värdena utanför fönstret finns inte med i PNG-filen. Filen saknar också patient- eller studieattribut och har ingen transparens.</p>

<p>Av den anledningen passar PNG för rapporter, publikationer, utbildningsmaterial, webbsidor och som indata för bildanalys som arbetar med 8-bitarsbilder. När de lagrade värdena i sig behövs, till exempel för mätningar i Hounsfield-enheter, bör du behålla data i DICOM. På <a href="/medical/net/dicom-transfer-syntax-conversion/">sidan för konvertering av överföringssyntax</a> visas hur du gör en DICOM-fil mindre utan att förlora en enda bit.</p>

<p>Utan licens körs biblioteket i utvärderingsläge och ritar en vattenstämpel på varje bild. En <a href="https://purchase.aspose.com/temporary-license">tillfällig licens</a> tar bort den under en testperiod.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG eller JPG för DICOM-bilder">}}

<table class="table table-bordered">
<thead>
<tr>
<th>Fråga</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>Behålls den renderade bildrutan pixel för pixel?</td><td>Ja, PNG är förlustfritt</td><td>Nej, JPEG är förlustgivande vid varje kvalitetsnivå</td></tr>
<tr><td>Hur stor är filen?</td><td>Större</td><td>Mindre, och du väljer kvaliteten</td></tr>
<tr><td>Lagras en gråskalebildruta med en kanal?</td><td>Ja</td><td>Ja</td></tr>
<tr><td>Var passar det bäst?</td><td>Rapporter, publikationer, bildanalys, överlägg med fin text</td><td>Miniatyrer, förhandsvisningar, webbsidor</td></tr>
</tbody>
</table>

<p>Båda formaten kommer från samma renderare, så alternativen för fönster, överlägg och visningsområde på den här sidan fungerar för båda. <a href="/medical/net/dicom-to-jpg/">Sidan för DICOM till JPG</a> täcker JPEG-kvalitetsinställningar, miniatyrer och skrivning till en ström.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Utbildningsresurser" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Dokumentation" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Utvecklarguide" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="API-referenser" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Produktsupport" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Kostnadsfri support" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Betald support" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blogg" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Varför Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Kundlista" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Kundberättelser" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
