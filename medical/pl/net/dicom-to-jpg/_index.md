---
title: Konwersja DICOM do JPG w C# .NET | Aspose.Medical
weight: 7000
description: Konwertuj DICOM do JPG w C# jednym wywołaniem. Ustaw jakość JPEG, okno i rozmiar obrazu, konwertuj każdą klatkę pliku wieloklatkowego oraz zapisuj do pliku lub strumienia bez żadnej innej biblioteki graficznej.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Konwersja DICOM do JPG w .NET C#" h2="Zapisz klatkę DICOM jako plik JPEG jednym wywołaniem. Biblioteka sama renderuje klatkę i koduje obraz JPEG, dzięki czemu projekt nie wymaga żadnej innej biblioteki graficznej." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM do JPG jednym wywołaniem">}}

<p><strong>Aspose.Medical for .NET</strong> konwertuje obraz DICOM na plik JPG za pomocą jednej metody. <code>DicomFile.SaveImage</code> renderuje klatkę w taki sposób, w jaki wyświetla ją przeglądarka DICOM, i samodzielnie zapisuje plik JPEG. Metoda jest dostępna od wersji 26.11 i eliminuje z procesu konwersji <code>System.Drawing</code>, SkiaSharp, ImageSharp oraz wszelkie inne biblioteki graficzne.</p>

<div class="codeblock" id="code">
 <h3>Konwersja pliku DICOM do JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>Rozszerzenie ścieżki wybiera format. <code>.jpg</code> oraz <code>.jpeg</code> dają podstawowy format JPEG z nagłówkiem JFIF o jakości 90, który odczytuje każda przeglądarka internetowa i przeglądarka obrazów. Istniejący plik pod podaną ścieżką zostanie nadpisany.</p>

<p>Przed zakodowaniem klatki renderer wykonuje pracę, którą wykonuje przeglądarka DICOM:</p>

<ul>
<li>Dekoduje dane pikselowe pliku: nieskompresowane, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL lub RLE.</li>
<li>Stosuje Modality LUT lub rescale slope i intercept, a następnie okno zapisane w pliku.</li>
<li>Obsługuje interpretację fotometryczną: MONOCHROME1 i MONOCHROME2, RGB, YBR oraz PALETTE COLOR.</li>
<li>Rysuje warstwy nakładek (overlay planes) pliku.</li>
</ul>

<p>Całość to zarządzany kod C# wewnątrz jednego zestawu pakietu, dzięki czemu to samo wywołanie działa w systemie Windows, Linux oraz w kontenerze.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Ustawienie jakości JPEG">}}

<p>Aby wybrać rozmiar pliku, przekaż <code>JpegImageEncoder</code> ze swoimi ustawieniami. Gdy koder zostanie podany, to on decyduje o formacie, a rozszerzenie ścieżki jest dowolne.</p>

<div class="codeblock" id="code">
 <h3>Zapisywanie klatki DICOM jako JPG z wybraną jakością - C#</h3>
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
<th>Właściwość</th>
<th>Wartości</th>
<th>Domyślnie</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>Od 1 (najmniejszy plik) do 100 (najlepszy obraz)</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code> lub <code>Ratio420</code>; dotyczy obrazów kolorowych</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>Gdy <code>true</code>, obraz bez koloru jest zapisywany z jednym komponentem zamiast trzech</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>Większość obrazów DICOM jest w skali szarości. Dzięki <code>DetectGrayscale</code> koder zapisuje je jako jednoskładnikowe pliki JPEG, które są mniejsze niż ten sam obraz zapisany jako kolorowy.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Tworzenie miniatur i podglądów">}}

<p>JPG to typowy format dla listy badań, raportu lub strony internetowej, a te miejsca rzadko wymagają pełnej rozdzielczości. <code>RenderOptions.Viewport</code> skaluje klatkę, aby zmieściła się w podanym rozmiarze, i zachowuje jej proporcje.</p>

<div class="codeblock" id="code">
 <h3>Tworzenie miniatury JPG obrazu DICOM - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>Klatka 512 x 400 staje się miniaturą 256 x 200. Nakładki są skalowane razem z obrazem.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Wybór okna dla obrazów CT i MR">}}

<p>Obraz CT lub MR przechowuje więcej poziomów szarości, niż może wyświetlić ekran lub plik JPG, więc okno decyduje o tym, która część zakresu staje się widoczna. Domyślnie renderer używa okna zapisanego w pliku. Ustaw <code>RenderOptions.Window</code>, aby użyć własnego środka okna (window center) i szerokości okna (window width):</p>

<div class="codeblock" id="code">
 <h3>Konwersja przekroju CT do JPG z oknem płucnym - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p>Strona <a href="/medical/net/dicom-to-png/">DICOM do PNG</a> przedstawia popularne okna CT, okna zapisane w pliku oraz opcje nakładek. Te same opcje działają dla formatu JPG.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Konwersja każdej klatki wieloklatkowego pliku DICOM">}}

<p>Pętle ultrasonograficzne, serie angiograficzne oraz rozszerzone obiekty CT i MR przechowują wiele klatek w jednym pliku. <code>SaveImages</code> zapisuje jeden plik JPG na klatkę i zwraca ścieżki do plików:</p>

<div class="codeblock" id="code">
 <h3>Konwersja wieloklatkowego pliku DICOM do plików JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>Numer klatki w nazwie pliku zaczyna się od 1 i jest dopełniany zerami, dzięki czemu pliki sortują się w kolejności klatek. Aby przekonwertować pojedynczą klatkę, przekaż jej indeks liczony od zera: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Zapisywanie JPG do strumienia">}}

<p>Aplikacja internetowa nie potrzebuje pliku na dysku. <code>SaveImage</code> i <code>SaveImageAsync</code> zapisują również do dowolnego strumienia, na przykład do treści odpowiedzi HTTP lub obiektu blob w chmurze. Strumień pozostaje otwarty po wywołaniu.</p>

<div class="codeblock" id="code">
 <h3>Zapisywanie podglądu JPG pliku DICOM do strumienia - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Co zawiera plik JPG">}}

<p>Plik JPG to obraz klatki przeznaczony do oglądania przez ludzi. Nie jest to kopia danych pikselowych DICOM:</p>

<ul>
<li>Ma 8 bitów na próbkę. 12 lub 16 bitów przechowywanych przez obraz CT, MR lub RTG jest redukowanych do 256 poziomów wybranego okna.</li>
<li>Kompresja JPEG jest stratna przy każdym ustawieniu jakości.</li>
<li>Atrybuty pacjenta i badania z pliku DICOM nie są zapisywane w pliku JPG.</li>
<li>Koder JPEG akceptuje maksymalnie 65500 pikseli na każdym boku, więc większa klatka wymaga użycia viewportu lub innego formatu.</li>
</ul>

<p>Używaj JPG do podglądów, raportów, materiałów dydaktycznych i stron internetowych. Gdy każdy piksel wyrenderowanej klatki musi pozostać niezmieniony, zapisz <a href="/medical/net/dicom-to-png/">PNG</a>. Gdy liczą się same zapisane wartości, zachowaj dane w formacie DICOM.</p>

<p>Bez licencji biblioteka działa w trybie ewaluacyjnym i nanosi znak wodny na każdy obraz. <a href="https://purchase.aspose.com/temporary-license">Licencja tymczasowa</a> usuwa go na czas testów.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Plik JPG czy JPEG wewnątrz DICOM">}}

<p>„DICOM do JPG” ma dwa znaczenia i wymaga różnych wywołań:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Potrzebujesz</th>
<th>Wynik</th>
<th>Wywołanie</th>
</tr>
</thead>
<tbody>
<tr><td>Obrazu do przeglądarki, raportu lub e-maila</td><td>Plik <code>.jpg</code> bez atrybutów DICOM</td><td><code>SaveImage</code>, ta strona</td></tr>
<tr><td>Mniejszego pliku DICOM, który PACS nadal akceptuje</td><td>Plik <code>.dcm</code> z danymi pikselowymi skompresowanymi w JPEG i wszystkimi atrybutami</td><td><code>Transcode</code>, zobacz <a href="/medical/net/dicom-transfer-syntax-conversion/">konwersja składni transferu</a></td></tr>
</tbody>
</table>

<p><code>SaveImage</code> zapisuje inne formaty obrazów w ten sam sposób: <code>.png</code>, <code>.bmp</code> i <code>.jxl</code> (JPEG XL) są wybierane na podstawie rozszerzenia ścieżki, tak jak <code>.jpg</code>.</p>

<p>Dla przeciwnego kierunku, czyli zdjęcia lub skanu JPG zapisanego w pliku DICOM, zobacz <a href="/medical/net/jpg-to-dicom/">JPG do DICOM</a>.</p>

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
