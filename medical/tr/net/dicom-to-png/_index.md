---
title: C# .NET'te DICOM'u PNG'ye Dönüştürme | Aspose.Medical
weight: 11000
description: C#'ta DICOM'u PNG'ye dönüştürün. Kendi CT pencerenizle, açık veya kapalı katmanlarla (overlays) ve çok kareli bir görüntünün her karesi için bir dosya olacak şekilde işlenen karenin gri tonlamalı veya renkli kayıpsız PNG dosyalarını oluşturun.
aliases:
  - /tr/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1=".NET C#'ta DICOM'u PNG'ye Dönüştürme" h2="DICOM karelerini tek bir çağrıyla kayıpsız PNG dosyaları olarak kaydedin. Gri tonlamalı bir kare gri tonlamalı PNG olur ve kütüphane başka hiçbir görüntüleme kütüphanesi olmadan dosyayı yazar." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="Tek Çağrıda DICOM'dan PNG'ye">}}

<p><strong>Aspose.Medical for .NET</strong>, bir DICOM karesini işler ve tek bir yöntem olan <code>DicomFile.SaveImage</code> ile PNG dosyası olarak yazar. PNG kodlayıcı 26.11 sürümünden beri kütüphanenin bir parçasıdır; bu nedenle dönüştürme işlemi için <code>System.Drawing</code>, SkiaSharp veya ImageSharp gerekmez.</p>

<div class="codeblock" id="code">
 <h3>Bir DICOM dosyasını PNG'ye dönüştürme - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>PNG kayıpsızdır; bu nedenle dosya tam olarak işleyicinin ürettiği pikselleri içerir: ince yapıların etrafında blok bozulmaları olmaz, katman metinleri keskin kalır ve görüntü analizi için temiz kenarlar elde edilir. Renksiz bir kare 8 bit gri tonlamalı PNG olarak, renkli bir kare (örneğin renkli Doppler ultrason veya bir fotoğraf) ise 8 bit RGB PNG olarak yazılır.</p>

<p>İşleyici, kütüphanenin desteklediği herhangi bir transfer syntax'ın piksel verilerini çözer, Modality LUT ve pencereyi uygular, fotometrik yorumlamayı (photometric interpretation) işler ve katmanları çizer. Aşağıdaki bölümlerde bu adımların her birinin nasıl kontrol edileceği gösterilmektedir.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="CT Pencerelerini PNG Olarak İşleme">}}

<p>Pencere, görünür hale gelecek değer aralığını seçer. Tek bir CT kesiti; yumuşak doku, akciğer ve kemik penceresiyle çok farklı görüntüler verir ve <code>RenderOptions.Window</code> kaydettiğiniz her dosya için pencereyi ayarlar:</p>

<div class="codeblock" id="code">
 <h3>Bir CT kesitini üç pencereyle PNG olarak kaydetme - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>Radyoloji yazılımlarının CT için yaygın olarak sunduğu pencere ayarları:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Doku</th>
<th>Window Center</th>
<th>Window Width</th>
</tr>
</thead>
<tbody>
<tr><td>Yumuşak doku</td><td>40</td><td>400</td></tr>
<tr><td>Akciğer</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>Kemik</td><td>400</td><td>1800</td></tr>
<tr><td>Beyin</td><td>40</td><td>80</td></tr>
<tr><td>Karaciğer</td><td>60</td><td>150</td></tr>
<tr><td>Mediyasten</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>Pencere, Modality LUT'tan sonra uygulanır; bu nedenle merkez ve genişlik, dosyanın Window Center özniteliğinin birimlerindedir. <code>VoiWindow</code>'un üçüncü bir argümanı DICOM standardının işlevini seçer: <code>VoiLutFunction.Linear</code> (varsayılan), <code>LinearExact</code> veya <code>Sigmoid</code>. Pencere yalnızca gri tonlamalı görüntüleri değiştirir.</p>

<p>Bir dosya kendi içinde birden fazla pencere saklayabilir. <code>WindowIndex</code> bunlardan birini konumuna göre seçer:</p>

<div class="codeblock" id="code">
 <h3>DICOM dosyasında saklanan ikinci pencereyi kullanma - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>Dosya o dizinde hiçbir pencere saklamıyorsa işleme sırasında <code>MedicalApiException</code> fırlatılır. Bu seçenekler olmadan işleyici, VOI LUT'u veya dosyanın ilk penceresini kullanır. Dosya ikisini de saklamıyorsa, 8'den fazla saklanan bite sahip bir görüntü, karenin en küçük değerinden en büyük değerine kadar işlenir.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="DICOM Katmanlarını (Overlays) Gösterme veya Gizleme">}}

<p>Katman düzlemleri (overlay planes) açıklamaları, ölçümleri ve ilgi alanlarını (ROI) taşır. İşleyici bunları varsayılan olarak beyaz renkte çizer. Görüntü analizi için bunları gizleyin veya görüntü üzerinde öne çıkan bir renk seçin:</p>

<div class="codeblock" id="code">
 <h3>Katmanlı ve katmansız olarak DICOM'u PNG'ye dönüştürme - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Çok Kareli Bir DICOM Dosyasını PNG Dosyalarına Dönüştürme">}}

<p><code>SaveImages</code> her kare için bir PNG yazar. Asenkron sürüm, uzun bir serinin veya bir servisin ihtiyaç duyduğu bir iptal belirteci (cancellation token) alır:</p>

<div class="codeblock" id="code">
 <h3>Bir DICOM dosyasının her karesini PNG olarak kaydetme - C#</h3>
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

<p>Dosyalar her seferinde bir kare olacak şekilde yazılır. Tek bir kareyi dönüştürmek için sıfır tabanlı diziniyle <code>SaveImage</code> yöntemini çağırın: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG Sıkıştırma Düzeyi ve Renk Türü">}}

<p>PNG'nin nasıl yazılacağını değiştirmek için bir <code>PngImageEncoder</code> geçirin. Pikseller her sıkıştırma düzeyinde aynıdır; yalnızca dosya boyutu ve süre değişir.</p>

<div class="codeblock" id="code">
 <h3>Kodlayıcı ayarlarıyla bir DICOM karesini PNG olarak kaydetme - C#</h3>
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

<p>Gri tonlamalı kareler için tek kanallı PNG dosyaları elde etmek üzere <code>DetectGrayscale</code> değerini varsayılan <code>true</code> ayarında bırakın. İşlem hattınızın bir sonraki adımı her dosya için RGB girişi bekliyorsa bunu <code>false</code> olarak ayarlayın.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Bir Kez İşleyin, Birden Fazla Formatta Kaydedin">}}

<p><code>SaveImage</code> her çağrıda kareyi işler. Tek bir kareye birden fazla formatta ihtiyaç duyulduğunda, kareyi <code>RenderImage</code> ile bir kez işleyin ve görüntüyü istediğiniz sıklıkta kaydedin:</p>

<div class="codeblock" id="code">
 <h3>İşlenen bir kareyi PNG, JPG ve JPEG XL olarak kaydetme - C#</h3>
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

<p>Aynı çağrı <code>.bmp</code> dosyalarını da yazar. İşlenen görüntü ayrıca, kendi kodunuzun pikseller üzerinde çalışması gereken durumlar için <code>CopyPixelsTo</code> ve <code>AccessPixelRows</code> aracılığıyla piksellerine doğrudan erişim sağlar.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG Dosyası Neler İçerir?">}}

<p>PNG, bir görüntüleyicinin seçilen pencereyle gösterdiği görüntü olan işlenmiş karenin kayıpsız bir kopyasıdır. Örnek başına 8 bite sahiptir. Bir CT, MR veya röntgen görüntüsü 12 veya 16 bit saklar ve pencere dışındaki değerler PNG'de yer almaz. Dosyada ayrıca hasta veya çalışma (study) öznitelikleri ve şeffaflık da bulunmaz.</p>

<p>Bu nedenle PNG; raporlar, yayınlar, eğitim dosyaları, web sayfaları ve 8 bitlik resimler üzerinde çalışan görüntü analizlerinin girdisi için uygundur. Örneğin Hounsfield birimlerindeki ölçümler için saklanan değerlerin kendisi gerektiğinde verileri DICOM'da tutun. <a href="/medical/net/dicom-transfer-syntax-conversion/">Transfer syntax dönüştürme sayfası</a>, tek bir bit bile kaybetmeden bir DICOM dosyasının nasıl küçültüleceğini gösterir.</p>

<p>Lisans olmadan kütüphane değerlendirme modunda çalışır ve her görüntünün üzerine filigran çizer. Bir <a href="https://purchase.aspose.com/temporary-license">geçici lisans</a>, deneme süresince bunu kaldırır.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="DICOM Görüntüleri İçin PNG mi JPG mi?">}}

<table class="table table-bordered">
<thead>
<tr>
<th>Soru</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>İşlenen kare piksel piksel korunuyor mu?</td><td>Evet, PNG kayıpsızdır</td><td>Hayır, JPEG her kalitede kayıplıdır</td></tr>
<tr><td>Dosya boyutu ne kadar?</td><td>Daha büyük</td><td>Daha küçük ve kaliteyi siz seçersiniz</td></tr>
<tr><td>Gri tonlamalı bir kare tek kanalla mı saklanır?</td><td>Evet</td><td>Evet</td></tr>
<tr><td>Nerede kullanıma uygundur?</td><td>Raporlar, yayınlar, görüntü analizi, ince metinli katmanlar</td><td>Küçük resimler (thumbnails), önizlemeler, web sayfaları</td></tr>
</tbody>
</table>

<p>Her iki format da aynı işleyiciden gelir; bu nedenle bu sayfadaki pencere, katman ve görünüm penceresi (viewport) seçenekleri her ikisi için de çalışır. <a href="/medical/net/dicom-to-jpg/">DICOM'dan JPG'ye sayfası</a> JPEG kalite ayarlarını, küçük resimleri ve bir akışa (stream) yazmayı kapsar.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Öğrenme Kaynakları" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Dokümantasyon" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Geliştirici Kılavuzu" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="API Referansları" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Ürün Desteği" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Ücretsiz Destek" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Ücretli Destek" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blog" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Neden Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Müşteri Listesi" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Başarı Hikayeleri" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
