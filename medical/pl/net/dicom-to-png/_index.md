---
title: Konwersja DICOM do PNG w C# .NET | Aspose.Medical
weight: 11000
description: Konwertuj DICOM do PNG w C#. Bezstratne pliki PNG wyrenderowanej klatki, w skali szarości lub kolorze, z własnym oknem CT, włączonymi lub wyłączonymi nakładkami (overlays) oraz jednym plikiem na klatkę dla obrazów wieloklatkowych.
aliases:
  - /pl/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Konwersja DICOM do PNG w .NET C#" h2="Zapisuj klatki DICOM jako bezstratne pliki PNG w jednym wywołaniu. Klatka w skali szarości staje się plikiem PNG w skali szarości, a biblioteka zapisuje plik bez żadnych innych bibliotek graficznych." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM do PNG w jednym wywołaniu">}}

<p><strong>Aspose.Medical for .NET</strong> renderuje klatkę DICOM i zapisuje ją jako plik PNG za pomocą jednej metody, <code>DicomFile.SaveImage</code>. Koder PNG jest częścią biblioteki od wersji 26.11, więc konwersja nie wymaga <code>System.Drawing</code>, SkiaSharp ani ImageSharp.</p>

<div class="codeblock" id="code">
 <h3>Konwersja pliku DICOM do PNG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>Format PNG jest bezstratny, więc plik przechowuje dokładnie te piksele, które wygenerował renderer: brak artefaktów blokowych wokół drobnych struktur, ostry tekst nakładek i czyste krawędzie do analizy obrazu. Klatka bez koloru jest zapisywana jako 8-bitowy plik PNG w skali szarości, a klatka kolorowa, na przykład kolorowe USG Dopplera lub fotografia, jako 8-bitowy plik PNG RGB.</p>

<p>Renderer dekoduje dane pikseli dowolnej składni transferu (transfer syntax) obsługiwanej przez bibliotekę, stosuje Modality LUT i okno, obsługuje interpretację fotometryczną oraz rysuje nakładki. Poniższe sekcje pokazują, jak kontrolować każdy z tych kroków.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Renderowanie okien CT do PNG">}}

<p>Okno wybiera zakres wartości, który staje się widoczny. Jeden przekrój CT daje bardzo różne obrazy przy oknie tkanek miękkich, płucnym i kostnym, a <code>RenderOptions.Window</code> ustawia okno dla każdego zapisywanego pliku:</p>

<div class="codeblock" id="code">
 <h3>Zapisanie jednego przekroju CT jako PNG z trzema oknami - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>Ustawienia okien, które oprogramowanie radiologiczne zazwyczaj oferuje dla CT:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Tkanka</th>
<th>Środek okna (Window Center)</th>
<th>Szerokość okna (Window Width)</th>
</tr>
</thead>
<tbody>
<tr><td>Tkanki miękkie</td><td>40</td><td>400</td></tr>
<tr><td>Płuca</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>Kości</td><td>400</td><td>1800</td></tr>
<tr><td>Mózg</td><td>40</td><td>80</td></tr>
<tr><td>Wątroba</td><td>60</td><td>150</td></tr>
<tr><td>Śródpiersie</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>Okno jest stosowane po Modality LUT, więc środek i szerokość są wyrażone w jednostkach atrybutu Window Center pliku. Trzeci argument <code>VoiWindow</code> wybiera funkcję standardu DICOM: <code>VoiLutFunction.Linear</code> (domyślnie), <code>LinearExact</code> lub <code>Sigmoid</code>. Okno zmienia wyłącznie obrazy w skali szarości.</p>

<p>Plik może przechowywać kilka własnych okien. <code>WindowIndex</code> wybiera jedno z nich według jego pozycji:</p>

<div class="codeblock" id="code">
 <h3>Użycie drugiego okna zapisanego w pliku DICOM - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>Renderowanie zgłasza wyjątek <code>MedicalApiException</code>, gdy plik nie przechowuje okna pod tym indeksem. Bez tych opcji renderer używa VOI LUT lub pierwszego okna z pliku. Gdy plik nie przechowuje żadnego z nich, obraz o liczbie zapisanych bitów większej niż 8 jest renderowany od najmniejszej do największej wartości klatki.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Pokazywanie lub ukrywanie nakładek DICOM">}}

<p>Płaszczyzny nakładek (overlay planes) zawierają adnotacje, pomiary i obszary zainteresowania (ROI). Renderer domyślnie rysuje je na biało. Ukryj je na potrzeby analizy obrazu lub wybierz kolor, który wyróżnia się na obrazie:</p>

<div class="codeblock" id="code">
 <h3>Konwersja DICOM do PNG z nakładkami i bez nich - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Konwersja wieloklatkowego pliku DICOM do plików PNG">}}

<p><code>SaveImages</code> zapisuje jeden plik PNG na klatkę. Wersja asynchroniczna przyjmuje token anulowania, co jest potrzebne w przypadku długich serii lub usług:</p>

<div class="codeblock" id="code">
 <h3>Zapisanie każdej klatki pliku DICOM jako PNG - C#</h3>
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

<p>Pliki są zapisywane po jednej klatce na raz. Aby przekonwertować pojedynczą klatkę, wywołaj <code>SaveImage</code> z jej indeksem liczonym od zera: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Poziom kompresji PNG i typ koloru">}}

<p>Przekaż <code>PngImageEncoder</code>, aby zmienić sposób zapisu pliku PNG. Piksele są takie same na każdym poziomie kompresji; różnią się tylko rozmiar pliku i czas zapisu.</p>

<div class="codeblock" id="code">
 <h3>Zapisanie klatki DICOM jako PNG z ustawieniami kodera - C#</h3>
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

<p>Pozostaw <code>DetectGrayscale</code> na domyślnej wartości <code>true</code>, aby uzyskać jednokanałowe pliki PNG dla klatek w skali szarości. Ustaw tę właściwość na <code>false</code>, gdy kolejny krok potoku przetwarzania oczekuje danych wejściowych RGB dla każdego pliku.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Renderuj raz, zapisuj w kilku formatach">}}

<p><code>SaveImage</code> renderuje klatkę przy każdym wywołaniu. Gdy jedna klatka jest potrzebna w kilku formatach, wyrenderuj ją raz za pomocą <code>RenderImage</code> i zapisz obraz tyle razy, ile potrzebujesz:</p>

<div class="codeblock" id="code">
 <h3>Zapisanie jednej wyrenderowanej klatki jako PNG, JPG i JPEG XL - C#</h3>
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

<p>To samo wywołanie zapisuje pliki <code>.bmp</code>. Wyrenderowany obraz zapewnia również bezpośredni dostęp do swoich pikseli poprzez <code>CopyPixelsTo</code> i <code>AccessPixelRows</code>, w przypadkach gdy własny kod na nich operuje.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Co zawiera plik PNG">}}

<p>Plik PNG jest bezstratną kopią wyrenderowanej klatki, czyli obrazu wyświetlanego przez przeglądarkę z wybranym oknem. Ma 8 bitów na próbkę. Obraz CT, MR lub RTG przechowuje 12 lub 16 bitów, a wartości spoza okna nie znajdują się w pliku PNG. Plik nie zawiera również atrybutów pacjenta ani badania, ani przezroczystości.</p>

<p>Z tego powodu format PNG nadaje się do raportów, publikacji, materiałów dydaktycznych, stron internetowych oraz jako dane wejściowe do analizy obrazu działającej na obrazach 8-bitowych. Gdy potrzebne są same zapisane wartości, na przykład do pomiarów w jednostkach Hounsfielda, należy zachować dane w formacie DICOM. <a href="/medical/net/dicom-transfer-syntax-conversion/">Strona konwersji składni transferu</a> pokazuje, jak zmniejszyć plik DICOM bez utraty ani jednego bita.</p>

<p>Bez licencji biblioteka działa w trybie ewaluacyjnym i nanosi znak wodny na każdy obraz. <a href="https://purchase.aspose.com/temporary-license">Licencja tymczasowa</a> usuwa go na czas testów.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG czy JPG dla obrazów DICOM">}}

<table class="table table-bordered">
<thead>
<tr>
<th>Pytanie</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>Czy wyrenderowana klatka jest zachowywana piksel po pikselu?</td><td>Tak, PNG jest bezstratny</td><td>Nie, JPEG jest stratny przy każdej jakości</td></tr>
<tr><td>Jak duży jest plik?</td><td>Większy</td><td>Mniejszy, a jakość wybierasz samodzielnie</td></tr>
<tr><td>Czy klatka w skali szarości jest zapisywana w jednym kanale?</td><td>Tak</td><td>Tak</td></tr>
<tr><td>Gdzie się sprawdza?</td><td>Raporty, publikacje, analiza obrazu, nakładki z drobnym tekstem</td><td>Miniatury, podglądy, strony internetowe</td></tr>
</tbody>
</table>

<p>Oba formaty pochodzą z tego samego renderera, więc opcje okna, nakładek i widoku na tej stronie działają dla obu. <a href="/medical/net/dicom-to-jpg/">Strona DICOM do JPG</a> omawia ustawienia jakości JPEG, miniatury i zapisywanie do strumienia.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Zasoby edukacyjne" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Dokumentacja" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Przewodnik dewelopera" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="Dokumentacja API" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Wsparcie produktu" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Bezpłatne wsparcie" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Płatne wsparcie" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blog" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Dlaczego Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Lista klientów" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Historie sukcesu" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
