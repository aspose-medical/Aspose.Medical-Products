---
title: DICOM in PNG in C# .NET konvertieren | Aspose.Medical
weight: 11000
description: DICOM in PNG in C# konvertieren. Verlustfreie PNG-Dateien des gerenderten Frames, in Graustufen oder Farbe, mit eigenem CT-Fenster, ein- oder ausgeschalteten Overlays und einer Datei pro Frame eines Multi-Frame-Bildes.
aliases:
  - /de/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="DICOM in PNG in .NET C# konvertieren" h2="Speichern Sie DICOM-Frames als verlustfreie PNG-Dateien in einem einzigen Aufruf. Ein Graustufen-Frame wird zu einem Graustufen-PNG, und die Bibliothek schreibt die Datei ohne weitere Bildverarbeitungsbibliothek." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM in PNG mit einem Aufruf">}}

<p><strong>Aspose.Medical for .NET</strong> rendert einen DICOM-Frame und schreibt ihn mit einer einzigen Methode, <code>DicomFile.SaveImage</code>, als PNG-Datei. Der PNG-Encoder ist seit Version 26.11 Teil der Bibliothek, sodass für die Konvertierung weder <code>System.Drawing</code> noch SkiaSharp oder ImageSharp benötigt wird.</p>

<div class="codeblock" id="code">
 <h3>Eine DICOM-Datei in PNG konvertieren - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>PNG ist verlustfrei, sodass die Datei exakt die vom Renderer erzeugten Pixel enthält: keine Blockartefakte um feine Strukturen, scharfer Overlay-Text und saubere Kanten für die Bildanalyse. Ein Frame ohne Farbe wird als 8-Bit-Graustufen-PNG geschrieben, ein Farb-Frame – beispielsweise ein Farbdoppler-Ultraschall oder eine Fotografie – als 8-Bit-RGB-PNG.</p>

<p>Der Renderer dekodiert die Pixeldaten jeder von der Bibliothek unterstützten Transfer Syntax, wendet die Modality LUT und das Fenster an, verarbeitet die Photometric Interpretation und zeichnet die Overlays. Die folgenden Abschnitte zeigen, wie sich jeder dieser Schritte steuern lässt.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="CT-Fenster als PNG rendern">}}

<p>Das Fenster wählt den Wertebereich aus, der sichtbar wird. Eine einzelne CT-Schicht liefert mit einem Weichteil-, einem Lungen- und einem Knochenfenster sehr unterschiedliche Bilder, und <code>RenderOptions.Window</code> legt das Fenster für jede gespeicherte Datei fest:</p>

<div class="codeblock" id="code">
 <h3>Eine CT-Schicht als PNG mit drei Fenstern speichern - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>Fenstereinstellungen, die Radiologiesoftware häufig für CT anbietet:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Gewebe</th>
<th>Window Center</th>
<th>Window Width</th>
</tr>
</thead>
<tbody>
<tr><td>Weichteil</td><td>40</td><td>400</td></tr>
<tr><td>Lunge</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>Knochen</td><td>400</td><td>1800</td></tr>
<tr><td>Gehirn</td><td>40</td><td>80</td></tr>
<tr><td>Leber</td><td>60</td><td>150</td></tr>
<tr><td>Mediastinum</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>Das Fenster wird nach der Modality LUT angewendet, sodass Zentrum und Breite in den Einheiten des Attributs Window Center der Datei angegeben werden. Ein drittes Argument von <code>VoiWindow</code> wählt die Funktion des DICOM-Standards aus: <code>VoiLutFunction.Linear</code> (Standard), <code>LinearExact</code> oder <code>Sigmoid</code>. Das Fenster verändert nur Graustufenbilder.</p>

<p>Eine Datei kann mehrere eigene Fenster speichern. <code>WindowIndex</code> wählt eines davon über seine Position aus:</p>

<div class="codeblock" id="code">
 <h3>Das zweite in der DICOM-Datei gespeicherte Fenster verwenden - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>Das Rendering löst eine <code>MedicalApiException</code> aus, wenn die Datei an diesem Index kein Fenster speichert. Ohne diese Optionen verwendet der Renderer die VOI LUT oder das erste Fenster der Datei. Wenn die Datei keines von beiden speichert, wird ein Bild mit mehr als 8 gespeicherten Bits vom kleinsten bis zum größten Wert des Frames gerendert.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="DICOM-Overlays ein- oder ausblenden">}}

<p>Overlay-Ebenen enthalten Annotationen, Messungen und Regions of Interest. Der Renderer zeichnet sie standardmäßig in Weiß. Blenden Sie sie für die Bildanalyse aus oder wählen Sie eine Farbe, die sich vom Bild abhebt:</p>

<div class="codeblock" id="code">
 <h3>DICOM in PNG mit und ohne Overlays konvertieren - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Eine Multi-Frame-DICOM-Datei in PNG-Dateien konvertieren">}}

<p><code>SaveImages</code> schreibt ein PNG pro Frame. Die asynchrone Version akzeptiert ein Cancellation-Token, das eine lange Serie oder ein Dienst benötigt:</p>

<div class="codeblock" id="code">
 <h3>Jeden Frame einer DICOM-Datei als PNG speichern - C#</h3>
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

<p>Die Dateien werden Frame für Frame geschrieben. Um einen einzelnen Frame zu konvertieren, rufen Sie <code>SaveImage</code> mit seinem nullbasierten Index auf: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG-Komprimierungsstufe und Farbtyp">}}

<p>Übergeben Sie einen <code>PngImageEncoder</code>, um festzulegen, wie das PNG geschrieben wird. Die Pixel sind bei jeder Komprimierungsstufe identisch; nur Dateigröße und Verarbeitungszeit unterscheiden sich.</p>

<div class="codeblock" id="code">
 <h3>Einen DICOM-Frame als PNG mit Encoder-Einstellungen speichern - C#</h3>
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

<p>Belassen Sie <code>DetectGrayscale</code> auf dem Standardwert <code>true</code>, um einkanalige PNG-Dateien für Graustufen-Frames zu erhalten. Setzen Sie den Wert auf <code>false</code>, wenn der nächste Schritt Ihrer Pipeline für jede Datei eine RGB-Eingabe erwartet.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Einmal rendern, in mehreren Formaten speichern">}}

<p><code>SaveImage</code> rendert den Frame bei jedem Aufruf neu. Wenn ein Frame in mehreren Formaten benötigt wird, rendern Sie ihn einmal mit <code>RenderImage</code> und speichern Sie das Bild so oft wie nötig:</p>

<div class="codeblock" id="code">
 <h3>Einen gerenderten Frame als PNG, JPG und JPEG XL speichern - C#</h3>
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

<p>Derselbe Aufruf schreibt auch <code>.bmp</code>-Dateien. Das gerenderte Bild bietet zudem über <code>CopyPixelsTo</code> und <code>AccessPixelRows</code> direkten Zugriff auf seine Pixel für Fälle, in denen Ihr eigener Code direkt darauf arbeitet.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Was die PNG-Datei enthält">}}

<p>Das PNG ist eine verlustfreie Kopie des gerenderten Frames, also jenes Bildes, das ein Viewer mit dem gewählten Fenster anzeigt. Es hat 8 Bit pro Sample. Ein CT-, MR- oder Röntgenbild speichert 12 oder 16 Bit, und die Werte außerhalb des Fensters sind im PNG nicht enthalten. Die Datei enthält außerdem keine Patienten- oder Studienattribute und keine Transparenz.</p>

<p>Aus diesem Grund eignet sich ein PNG für Befunde, Publikationen, Lehrmaterialien, Webseiten und als Eingabe für Bildanalysen, die auf 8-Bit-Bildern arbeiten. Wenn die gespeicherten Werte selbst benötigt werden, beispielsweise für Messungen in Hounsfield-Einheiten, belassen Sie die Daten in DICOM. Die <a href="/medical/net/dicom-transfer-syntax-conversion/">Seite zur Transfer-Syntax-Konvertierung</a> zeigt, wie Sie eine DICOM-Datei verkleinern können, ohne ein einziges Bit zu verlieren.</p>

<p>Ohne Lizenz arbeitet die Bibliothek im Evaluierungsmodus und zeichnet ein Wasserzeichen auf jedes Bild. Eine <a href="https://purchase.aspose.com/temporary-license">temporäre Lizenz</a> entfernt dieses für einen Testzeitraum.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG oder JPG für DICOM-Bilder">}}

<table class="table table-bordered">
<thead>
<tr>
<th>Frage</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>Wird der gerenderte Frame Pixel für Pixel beibehalten?</td><td>Ja, PNG ist verlustfrei</td><td>Nein, JPEG ist bei jeder Qualitätsstufe verlustbehaftet</td></tr>
<tr><td>Wie groß ist die Datei?</td><td>Größer</td><td>Kleiner, und Sie wählen die Qualität</td></tr>
<tr><td>Wird ein Graustufen-Frame mit einem Kanal gespeichert?</td><td>Ja</td><td>Ja</td></tr>
<tr><td>Wofür eignet es sich?</td><td>Befunde, Publikationen, Bildanalyse, Overlays mit feinem Text</td><td>Miniaturansichten, Vorschauen, Webseiten</td></tr>
</tbody>
</table>

<p>Beide Formate stammen aus demselben Renderer, sodass die Fenster-, Overlay- und Viewport-Optionen auf dieser Seite für beide funktionieren. Die <a href="/medical/net/dicom-to-jpg/">Seite DICOM in JPG</a> behandelt die JPEG-Qualitätseinstellungen, Miniaturansichten und das Schreiben in einen Stream.</p>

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
