---
title: Konwersja JPG do DICOM w C# .NET | Aspose.Medical
weight: 8000
description: Konwertuj JPG do DICOM w C#. Zapisz zdjęcie lub skan JPEG w pliku DICOM Secondary Capture bez ponownej kompresji i dodaj atrybuty pacjenta oraz badania.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Konwersja JPG do DICOM w .NET C#" h2="Umieść zdjęcie lub skan JPG w pliku DICOM Secondary Capture. Dane JPEG są zapisywane w pliku w niezmienionej postaci, dzięki czemu obraz nic nie traci, a plik pozostaje mały." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="JPG do DICOM bez ponownej kompresji">}}

<p><strong>Aspose.Medical for .NET</strong> tworzy plik DICOM z pliku JPG w C# bez żadnych innych bibliotek graficznych. Format DICOM może przechowywać dane pikseli skompresowane w formacie JPEG, więc bajty pliku JPG stają się danymi pikseli pliku DICOM w niezmienionej postaci. Obraz nie jest dekodowany ani ponownie kodowany: przeglądarka wyświetla dokładnie te same piksele co dla pliku JPG, a plik DICOM jest o około jeden kilobajt większy od pliku JPG.</p>

<p>Plik JPG zawiera wyłącznie obraz. Plik DICOM określa również, czym jest ten obraz i w jaki sposób jest przechowywany. Przykład tworzy obraz Secondary Capture — obiekt DICOM przeznaczony dla obrazów niepochodzących ze skanera medycznego: zdjęć skóry lub rany, zrzutów z endoskopii, zeskanowanych klisz i dokumentów.</p>

<div class="codeblock" id="code">
 <h3>Konwersja pliku JPG do DICOM - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging;
using Aspose.Medical.Dicom.Tags;

byte[] jpeg = File.ReadAllBytes("wound_photo.jpg");

// JPEG Baseline transfer syntax: the pixel data is the JPEG stream itself
Dataset dataset = new(TransferSyntax.JpegProcess1);

// Secondary Capture is the DICOM object for a picture that does not come from a modality
dataset.AddOrUpdate(Tag.SOPClassUID, Uid.SecondaryCaptureImageStorage);
dataset.AddOrUpdate(Tag.SOPInstanceUID, Uid.CreateDerivedFromUuid());
dataset.AddOrUpdate(Tag.StudyInstanceUID, Uid.CreateDerivedFromUuid());
dataset.AddOrUpdate(Tag.SeriesInstanceUID, Uid.CreateDerivedFromUuid());
dataset.AddOrUpdate(Tag.Modality, "OT");
dataset.AddOrUpdate(Tag.ConversionType, "WSD");
dataset.AddOrUpdate(Tag.LossyImageCompression, "01");

// Describe the picture: a color JPG of 1920 x 1080 pixels
dataset.AddOrUpdate(Tag.BitsAllocated, (ushort)8);
PixelData pixelData = PixelData.Create(dataset);
pixelData.Width = 1920;
pixelData.Height = 1080;
pixelData.BitsStored = 8;
pixelData.HighBit = 7;
pixelData.PixelRepresentation = PixelRepresentation.Unsigned;
pixelData.SamplesPerPixel = 3;
pixelData.PhotometricInterpretation = PhotometricInterpretation.YbrFull422;
pixelData.PlanarConfiguration = PlanarConfiguration.Interleaved;

// The JPEG stream becomes the frame as it is; a frame of odd length gets one zero byte
pixelData.AddFrame(jpeg.Length % 2 == 0 ? jpeg : [.. jpeg, 0]);

DicomFile dicomFile = new(dataset);
dicomFile.Save("wound_photo.dcm");</code></pre>
</div>

<p>Atrybuty opisujące obraz muszą być zgodne z plikiem JPG. Ustaw je dla swojego obrazu:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Właściwość</th>
<th>Kolorowy JPG</th>
<th>JPG w skali szarości</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>Rozmiar obrazu w pikselach</td><td>Rozmiar obrazu w pikselach</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code> lub <code>YbrFull</code>, gdy plik JPG został zapisany bez podpróbkowania chrominancji</td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>Nieustawione</td></tr>
</tbody>
</table>

<p>Niektóre odbiorniki DICOM akceptują wyłącznie nieskompresowane dane pikseli. <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> zwraca nieskompresowaną kopię pliku, a strona <a href="/medical/net/dicom-transfer-syntax-conversion/">konwersja składni transferu</a> przedstawia pozostałe formaty.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Dodawanie atrybutów pacjenta i badania">}}

<p>System PACS kataloguje obraz na podstawie atrybutów pacjenta i badania. Dodaj je do zestawu danych przed zapisaniem pliku:</p>

<div class="codeblock" id="code">
 <h3>Dodawanie atrybutów pacjenta i badania - C#</h3>
 <pre><code class="cs">// UTF-8, so that names in any alphabet are stored correctly
dataset.AddOrUpdate(Tag.SpecificCharacterSet, "ISO_IR 192");

dataset.AddOrUpdate(Tag.PatientName, "Doe^Jane");
dataset.AddOrUpdate(Tag.PatientID, "PID-1001");
dataset.AddOrUpdate(Tag.PatientBirthDate, "19800517");
dataset.AddOrUpdate(Tag.PatientSex, "F");
dataset.AddOrUpdate(Tag.StudyDate, "20261207");
dataset.AddOrUpdate(Tag.StudyTime, "101500");
dataset.AddOrUpdate(Tag.StudyDescription, "Wound documentation");</code></pre>
</div>

<p>Ustaw <code>SpecificCharacterSet</code> przed wartościami tekstowymi. Bez tego plik używa domyślnego zestawu znaków DICOM, a znaki spoza ASCII są zapisywane jako znaki zapytania. Daty używają formatu DICOM <code>yyyyMMdd</code>, a godziny formatu <code>HHmmss</code>.</p>

<p>Gdy obraz należy do już istniejącego badania, nadaj mu Study Instance UID oraz atrybuty pacjenta z tego badania. System PACS wyświetli wtedy obraz w tym samym badaniu jako nową serię.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Co warto wiedzieć o plikach JPG">}}

<ul>
<li><strong>Tylko Baseline JPEG.</strong> Składnia transferu JPEG Baseline przechowuje bazowy format JPEG z 8 bitami na próbkę — taki, jaki zapisują aparaty, telefony i skanery. Przykład nie sprawdza pliku, więc progresywny JPEG (częsty na stronach internetowych) lub CMYK JPEG należy najpierw zapisać jako baseline JPEG.</li>
<li><strong>Orientacja.</strong> Telefon lub aparat może zapisać obraz obrócony na bok i zapisać informację o obrocie w danych Exif. Przeglądarki DICOM nie odczytują Exif, więc wyświetlają taki obraz obrócony. Obróć obraz przed konwersją.</li>
<li><strong>Dane Exif pozostają w pliku.</strong> Strumień JPEG jest przechowywany w całości wraz z blokiem Exif: datą, urządzeniem, a czasem także pozycją GPS. <a href="/medical/net/anonymization/">Anonimizacja DICOM</a> zmienia atrybuty DICOM i nie narusza tego bloku, więc usuń go najpierw z pliku JPG, jeśli plik musi być anonimowy.</li>
<li><strong>Obraz pozostaje stratny.</strong> Zapisanie pliku JPG w formacie DICOM nie przywraca szczegółów usuniętych przez kompresję JPEG w żadnej składni transferu.</li>
</ul>

<p>Aby sprawdzić wynik, otwórz plik za pomocą <code>DicomFile.Open</code> i wyrenderuj go zgodnie z opisem na stronie <a href="/medical/net/dicom-to-png/">DICOM do PNG</a>. Aby zapisać go w systemie PACS, wyślij go za pomocą C-STORE (<a href="/medical/net/dicom-networking/">komunikacja sieciowa DICOM</a>) lub STOW-RS (<a href="/medical/net/dicomweb-client/">klient DICOMweb</a>).</p>

<p>Bez licencji biblioteka działa w trybie ewaluacyjnym: zastępuje imię i nazwisko pacjenta, identyfikator pacjenta oraz atrybuty sprzętu komunikatem licencyjnym, a transkodowanie jest niedostępne. <a href="https://purchase.aspose.com/temporary-license">Licencja tymczasowa</a> znosi te ograniczenia na czas testów.</p>

<p>Aby uzyskać kierunek odwrotny, czyli obraz JPG ze zdjęcia DICOM, zobacz <a href="/medical/net/dicom-to-jpg/">DICOM do JPG</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Zasoby edukacyjne" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Dokumentacja" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Przewodnik dewelopera" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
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
