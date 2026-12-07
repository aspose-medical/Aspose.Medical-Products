---
title: DICOM in JPG konvertieren in C# .NET | Aspose.Medical
weight: 7000
description: Konvertieren Sie DICOM in C# mit einem Aufruf in JPG. Legen Sie die JPEG-Qualität, das Fenster und die Bildgröße fest, konvertieren Sie jeden Frame einer Multi-Frame-Datei und schreiben Sie in eine Datei oder einen Stream ohne weitere Bildverarbeitungsbibliothek.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="DICOM in JPG konvertieren in .NET C#" h2="Speichern Sie einen DICOM-Frame mit einem Aufruf als JPEG-Datei. Die Bibliothek rendert den Frame und kodiert das JPEG selbst, sodass das Projekt keine weitere Bildverarbeitungsbibliothek benötigt." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM in JPG mit einem Aufruf">}}

<p><strong>Aspose.Medical for .NET</strong> konvertiert ein DICOM-Bild mit einer einzigen Methode in eine JPG-Datei. <code>DicomFile.SaveImage</code> rendert den Frame so, wie ein Viewer ihn anzeigt, und schreibt die JPEG-Datei selbst. Die Methode ist ab Version 26.11 verfügbar und macht <code>System.Drawing</code>, SkiaSharp, ImageSharp und jede andere Bildverarbeitungsbibliothek für die Konvertierung überflüssig.</p>

<div class="codeblock" id="code">
 <h3>DICOM-Datei in JPG konvertieren - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>Die Dateiendung des Pfads bestimmt das Format. <code>.jpg</code> und <code>.jpeg</code> erzeugen ein Baseline-JPEG mit einem JFIF-Header bei Qualität 90, das jeder Browser und Bildbetrachter liest. Eine vorhandene Datei unter dem Pfad wird überschrieben.</p>

<p>Bevor der Frame kodiert wird, führt der Renderer dieselben Schritte wie ein DICOM-Viewer aus:</p>

<ul>
<li>Er dekodiert die Pixeldaten der Datei: unkomprimiert, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL oder RLE.</li>
<li>Er wendet die Modality LUT oder Rescale Slope und Intercept sowie anschließend das in der Datei gespeicherte Fenster an.</li>
<li>Er verarbeitet die Photometric Interpretation: MONOCHROME1 und MONOCHROME2, RGB, YBR und PALETTE COLOR.</li>
<li>Er zeichnet die Overlay Planes der Datei.</li>
</ul>

<p>All dies ist verwalteter C#-Code innerhalb der einen Assembly des Pakets, sodass derselbe Aufruf unter Windows, unter Linux und in einem Container funktioniert.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPEG-Qualität festlegen">}}

<p>Um die Dateigröße zu bestimmen, übergeben Sie einen <code>JpegImageEncoder</code> mit Ihren Einstellungen. Wenn ein Encoder übergeben wird, bestimmt dieser das Format und die Dateiendung des Pfads ist frei wählbar.</p>

<div class="codeblock" id="code">
 <h3>DICOM-Frame mit gewählter Qualität als JPG speichern - C#</h3>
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
<th>Eigenschaft</th>
<th>Werte</th>
<th>Standard</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>Von 1 (kleinste Datei) bis 100 (bestes Bild)</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code> oder <code>Ratio420</code>; gilt für Farbbilder</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>Bei <code>true</code> wird ein Bild ohne Farbe mit einer Komponente statt drei geschrieben</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>Die meisten DICOM-Bilder sind Graustufenbilder. Mit <code>DetectGrayscale</code> schreibt der Encoder sie als Einkomponenten-JPEG-Dateien, die kleiner sind als dasselbe Bild in Farbe.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Vorschaubilder und Miniaturansichten erstellen">}}

<p>JPG ist das übliche Format für eine Studienliste, einen Befund oder eine Webseite, und dort wird selten die volle Auflösung benötigt. <code>RenderOptions.Viewport</code> skaliert den Frame so, dass er in die angegebene Größe passt, und behält das Seitenverhältnis bei.</p>

<div class="codeblock" id="code">
 <h3>JPG-Miniaturansicht eines DICOM-Bildes erstellen - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>Ein Frame mit 512 x 400 Pixeln wird zu einer Miniaturansicht mit 256 x 200 Pixeln. Die Overlays werden zusammen mit dem Bild skaliert.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Fenster für CT- und MR-Bilder wählen">}}

<p>Ein CT- oder MR-Bild speichert mehr Graustufen, als ein Bildschirm oder ein JPG darstellen kann, daher bestimmt das Fenster, welcher Teil des Wertebereichs sichtbar wird. Standardmäßig verwendet der Renderer das in der Datei gespeicherte Fenster. Setzen Sie <code>RenderOptions.Window</code>, um Ihr eigenes Window Center und Ihre eigene Window Width zu verwenden:</p>

<div class="codeblock" id="code">
 <h3>CT-Schicht mit Lungenfenster in JPG konvertieren - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p>Die <a href="/medical/net/dicom-to-png/">Seite DICOM in PNG</a> zeigt die gängigen CT-Fenster, die in der Datei gespeicherten Fenster und die Overlay-Optionen. Dieselben Optionen funktionieren auch für JPG.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Jeden Frame einer Multi-Frame-DICOM-Datei konvertieren">}}

<p>Ultraschall-Loops, Angiographie-Serien sowie Enhanced-CT- und -MR-Objekte enthalten viele Frames in einer Datei. <code>SaveImages</code> schreibt ein JPG pro Frame und gibt die Pfade der Dateien zurück:</p>

<div class="codeblock" id="code">
 <h3>Multi-Frame-DICOM-Datei in JPG-Dateien konvertieren - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>Die Framenummer im Dateinamen beginnt bei 1 und wird mit Nullen aufgefüllt, sodass die Dateien in Frame-Reihenfolge sortiert werden. Um einen einzelnen Frame zu konvertieren, übergeben Sie dessen nullbasierten Index: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPG in einen Stream schreiben">}}

<p>Eine Webanwendung benötigt keine Datei auf der Festplatte. <code>SaveImage</code> und <code>SaveImageAsync</code> schreiben auch in jeden beliebigen Stream, zum Beispiel in den Body einer HTTP-Antwort oder in ein Blob im Cloud-Speicher. Der Stream bleibt nach dem Aufruf geöffnet.</p>

<div class="codeblock" id="code">
 <h3>JPG-Vorschau einer DICOM-Datei in einen Stream schreiben - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Was die JPG-Datei enthält">}}

<p>Das JPG ist ein Bild des Frames zum Betrachten für Menschen. Es ist keine Kopie der DICOM-Pixeldaten:</p>

<ul>
<li>Es hat 8 Bit pro Sample. Die 12 oder 16 Bit, die ein CT-, MR- oder Röntgenbild speichert, werden auf die 256 Stufen des gewählten Fensters reduziert.</li>
<li>Die JPEG-Komprimierung ist bei jeder Qualitätseinstellung verlustbehaftet.</li>
<li>Die Patienten- und Studienattribute der DICOM-Datei werden nicht in das JPG geschrieben.</li>
<li>Der JPEG-Encoder akzeptiert höchstens 65500 Pixel pro Seite, daher benötigt ein größerer Frame einen Viewport oder ein anderes Format.</li>
</ul>

<p>Verwenden Sie JPG für Vorschauen, Befunde, Lehrmaterial und Webseiten. Wenn jedes Pixel des gerenderten Frames unverändert bleiben muss, speichern Sie ein <a href="/medical/net/dicom-to-png/">PNG</a>. Wenn die gespeicherten Werte selbst relevant sind, belassen Sie die Daten in DICOM.</p>

<p>Ohne Lizenz arbeitet die Bibliothek im Evaluierungsmodus und zeichnet ein Wasserzeichen auf jedes Bild. Eine <a href="https://purchase.aspose.com/temporary-license">temporäre Lizenz</a> entfernt es für einen Test.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPG-Datei oder JPEG innerhalb von DICOM">}}

<p>"DICOM in JPG" hat zwei Bedeutungen, die unterschiedliche Aufrufe erfordern:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Sie benötigen</th>
<th>Ergebnis</th>
<th>Aufruf</th>
</tr>
</thead>
<tbody>
<tr><td>Ein Bild für einen Browser, einen Befund oder eine E-Mail</td><td>Eine <code>.jpg</code>-Datei ohne DICOM-Attribute</td><td><code>SaveImage</code>, diese Seite</td></tr>
<tr><td>Eine kleinere DICOM-Datei, die ein PACS weiterhin akzeptiert</td><td>Eine <code>.dcm</code>-Datei mit JPEG-komprimierten Pixeldaten und allen Attributen</td><td><code>Transcode</code>, siehe <a href="/medical/net/dicom-transfer-syntax-conversion/">Konvertierung der Transfer Syntax</a></td></tr>
</tbody>
</table>

<p><code>SaveImage</code> schreibt andere Bildformate auf dieselbe Weise: <code>.png</code>, <code>.bmp</code> und <code>.jxl</code> (JPEG XL) werden wie <code>.jpg</code> über die Dateiendung des Pfads ausgewählt.</p>

<p>Für die umgekehrte Richtung, ein JPG-Foto oder ein Scan in einer DICOM-Datei gespeichert, siehe <a href="/medical/net/jpg-to-dicom/">JPG in DICOM</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Lernressourcen" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Dokumentation" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Entwicklerhandbuch" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="API-Referenzen" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Produktsupport" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Kostenloser Support" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Kostenpflichtiger Support" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blog" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Warum Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Kundenliste" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Erfolgsgeschichten" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
