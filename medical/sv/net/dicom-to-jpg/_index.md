---
title: Konvertera DICOM till JPG i C# .NET | Aspose.Medical
weight: 7000
description: Konvertera DICOM till JPG i C# med ett anrop. Ange JPEG-kvalitet, fönster och bildstorlek, konvertera varje bildruta i en fil med flera bildrutor och skriv till en fil eller en ström utan något annat bildbibliotek.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Konvertera DICOM till JPG i .NET C#" h2="Spara en DICOM-bildruta som en JPEG-fil med ett anrop. Biblioteket renderar bildrutan och kodar JPEG-filen självt, så projektet behöver inget annat bildbibliotek." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM till JPG med ett anrop">}}

<p><strong>Aspose.Medical for .NET</strong> konverterar en DICOM-bild till en JPG-fil med en metod. <code>DicomFile.SaveImage</code> renderar bildrutan så som en visare visar den och skriver JPEG-filen själv. Metoden är tillgänglig sedan version 26.11 och tar bort <code>System.Drawing</code>, SkiaSharp, ImageSharp och alla andra bildbibliotek från konverteringen.</p>

<div class="codeblock" id="code">
 <h3>Konvertera en DICOM-fil till JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>Sökvägens filändelse väljer format. <code>.jpg</code> och <code>.jpeg</code> ger en baseline JPEG med en JFIF-header vid kvalitet 90, vilket varje webbläsare och bildvisare kan läsa. En befintlig fil på sökvägen skrivs över.</p>

<p>Innan bildrutan kodas utför renderaren det arbete som en DICOM-visare gör:</p>

<ul>
<li>Den avkodar filens pixeldata: okomprimerad, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL eller RLE.</li>
<li>Den tillämpar Modality LUT eller rescale slope och intercept, och därefter det fönster som lagras i filen.</li>
<li>Den hanterar den fotometriska tolkningen: MONOCHROME1 och MONOCHROME2, RGB, YBR och PALETTE COLOR.</li>
<li>Den ritar filens överlagringsplan.</li>
</ul>

<p>Allt detta är hanterad C#-kod inuti paketets enda assembly, så samma anrop fungerar på Windows, på Linux och i en container.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Ange JPEG-kvalitet">}}

<p>För att välja filens storlek skickar du en <code>JpegImageEncoder</code> med dina inställningar. När en kodare anges bestämmer den formatet och sökvägens filändelse är valfri.</p>

<div class="codeblock" id="code">
 <h3>Spara en DICOM-bildruta som JPG med vald kvalitet - C#</h3>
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
<th>Egenskap</th>
<th>Värden</th>
<th>Standard</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>Från 1 (minsta fil) till 100 (bästa bild)</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code> eller <code>Ratio420</code>; gäller färgbilder</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>När <code>true</code> skrivs en bild utan färg med en komponent i stället för tre</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>De flesta DICOM-bilder är i gråskala. Med <code>DetectGrayscale</code> skriver kodaren dem som enkomponents JPEG-filer, som är mindre än samma bild lagrad i färg.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Skapa miniatyrbilder och förhandsvisningar">}}

<p>JPG är det vanliga formatet för en undersökningslista, en rapport eller en webbsida, och dessa platser behöver sällan full upplösning. <code>RenderOptions.Viewport</code> skalar bildrutan så att den passar inom den storlek du anger och behåller dess bildförhållande.</p>

<div class="codeblock" id="code">
 <h3>Skapa en JPG-miniatyrbild av en DICOM-bild - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>En bildruta på 512 x 400 blir en miniatyrbild på 256 x 200. Överlagringarna skalas tillsammans med bilden.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Välj fönster för CT- och MR-bilder">}}

<p>En CT- eller MR-bild lagrar fler grånivåer än vad en skärm eller en JPG kan visa, så fönstret avgör vilken del av intervallet som blir synlig. Som standard använder renderaren det fönster som lagras i filen. Ange <code>RenderOptions.Window</code> för att använda ditt eget window center och window width:</p>

<div class="codeblock" id="code">
 <h3>Konvertera ett CT-snitt till JPG med ett lungfönster - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p>Sidan <a href="/medical/net/dicom-to-png/">DICOM till PNG</a> visar de vanliga CT-fönstren, de fönster som lagras i filen och överlagringsalternativen. Samma alternativ fungerar för JPG.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Konvertera varje bildruta i en DICOM-fil med flera bildrutor">}}

<p>Ultraljudsloopar, angiografisekvenser samt utökade CT- och MR-objekt innehåller många bildrutor i en fil. <code>SaveImages</code> skriver en JPG per bildruta och returnerar filernas sökvägar:</p>

<div class="codeblock" id="code">
 <h3>Konvertera en DICOM-fil med flera bildrutor till JPG-filer - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>Bildrutans nummer i filnamnet börjar på 1 och fylls ut med nollor, så filerna sorteras i bildruteordning. För att konvertera en enskild bildruta skickar du dess nollbaserade index: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Skriv JPG till en ström">}}

<p>En webbapplikation behöver ingen fil på disk. <code>SaveImage</code> och <code>SaveImageAsync</code> skriver även till valfri ström, till exempel kroppen i ett HTTP-svar eller en blob i molnlagring. Strömmen förblir öppen efter anropet.</p>

<div class="codeblock" id="code">
 <h3>Skriv en JPG-förhandsvisning av en DICOM-fil till en ström - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Vad JPG-filen innehåller">}}

<p>JPG-filen är en bild av bildrutan som människor kan titta på. Den är inte en kopia av DICOM-pixeldata:</p>

<ul>
<li>Den har 8 bitar per sampel. De 12 eller 16 bitar som en CT-, MR- eller röntgenbild lagrar reduceras till de 256 nivåerna i det valda fönstret.</li>
<li>JPEG-komprimering är förstörande vid varje kvalitetsinställning.</li>
<li>Patient- och undersökningsattributen i DICOM-filen skrivs inte in i JPG-filen.</li>
<li>JPEG-kodaren accepterar högst 65500 pixlar på varje sida, så en större bildruta behöver en viewport eller ett annat format.</li>
</ul>

<p>Använd JPG för förhandsvisningar, rapporter, undervisningsmaterial och webbsidor. När varje pixel i den renderade bildrutan måste förbli som den är, spara som <a href="/medical/net/dicom-to-png/">PNG</a>. När själva de lagrade värdena är viktiga, behåll data i DICOM.</p>

<p>Utan licens fungerar biblioteket i utvärderingsläge och ritar en vattenstämpel på varje bild. En <a href="https://purchase.aspose.com/temporary-license">tillfällig licens</a> tar bort den under en testperiod.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPG-fil eller JPEG inuti DICOM">}}

<p>"DICOM till JPG" har två betydelser, och de kräver olika anrop:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Du behöver</th>
<th>Resultat</th>
<th>Anrop</th>
</tr>
</thead>
<tbody>
<tr><td>En bild för en webbläsare, en rapport eller ett e-postmeddelande</td><td>En <code>.jpg</code>-fil utan DICOM-attribut</td><td><code>SaveImage</code>, denna sida</td></tr>
<tr><td>En mindre DICOM-fil som ett PACS fortfarande accepterar</td><td>En <code>.dcm</code>-fil med JPEG-komprimerad pixeldata och alla attribut</td><td><code>Transcode</code>, se <a href="/medical/net/dicom-transfer-syntax-conversion/">konvertering av överföringssyntax</a></td></tr>
</tbody>
</table>

<p><code>SaveImage</code> skriver andra bildformat på samma sätt: <code>.png</code>, <code>.bmp</code> och <code>.jxl</code> (JPEG XL) väljs av sökvägens filändelse, precis som <code>.jpg</code>.</p>

<p>För omvänd riktning, ett JPG-foto eller en skanning lagrad i en DICOM-fil, se <a href="/medical/net/jpg-to-dicom/">JPG till DICOM</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Utbildningsresurser" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Dokumentation" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Utvecklarguide" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="API-referenser" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Produktsupport" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Gratis support" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Betald support" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blogg" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Varför Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Kundlista" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Framgångshistorier" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
