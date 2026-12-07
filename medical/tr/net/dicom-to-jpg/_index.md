---
title: C# .NET ile DICOM'u JPG'ye Dönüştürün | Aspose.Medical
weight: 7000
description: Tek bir çağrıyla C# dilinde DICOM'u JPG'ye dönüştürün. JPEG kalitesini, pencereyi ve görüntü boyutunu ayarlayın, çok kareli bir dosyanın her karesini dönüştürün ve başka bir görüntüleme kütüphanesi olmadan bir dosyaya veya akışa yazın.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1=".NET C# ile DICOM'u JPG'ye Dönüştürün" h2="Tek bir çağrıyla bir DICOM karesini JPEG dosyası olarak kaydedin. Kütüphane kareyi işler ve JPEG'i kendisi kodlar; böylece projenin başka bir görüntüleme kütüphanesine ihtiyacı kalmaz." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="Tek Çağrıda DICOM'dan JPG'ye">}}

<p><strong>Aspose.Medical for .NET</strong>, tek bir yöntemle bir DICOM görüntüsünü JPG dosyasına dönüştürür. <code>DicomFile.SaveImage</code> kareyi bir görüntüleyicinin gösterdiği şekilde işler ve JPEG dosyasını kendisi yazar. Bu yöntem 26.11 sürümünden beri mevcuttur ve dönüştürme işleminden <code>System.Drawing</code>, SkiaSharp, ImageSharp ve diğer tüm görüntüleme kütüphanelerini kaldırır.</p>

<div class="codeblock" id="code">
 <h3>Bir DICOM dosyasını JPG'ye dönüştürün - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>Yolun uzantısı formatı seçer. <code>.jpg</code> ve <code>.jpeg</code>, her tarayıcının ve görüntüleyicinin okuyabileceği 90 kalitede JFIF başlıklı temel bir JPEG oluşturur. Yoldaki mevcut bir dosya üzerine yazılır.</p>

<p>Kare kodlanmadan önce, işleyici bir DICOM görüntüleyicinin yaptığı işi yapar:</p>

<ul>
<li>Dosyanın piksel verilerini çözer: sıkıştırılmamış, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL veya RLE.</li>
<li>Modality LUT veya rescale slope ve intercept değerlerini ve ardından dosyada saklanan pencereyi uygular.</li>
<li>Fotometrik yorumlamayı işler: MONOCHROME1 ve MONOCHROME2, RGB, YBR ve PALETTE COLOR.</li>
<li>Dosyanın katman (overlay) düzlemlerini çizer.</li>
</ul>

<p>Bunların tamamı paketin tek bir derlemesi içinde yönetilen C# kodudur, bu nedenle aynı çağrı Windows, Linux ve bir kapsayıcı (container) içinde çalışır.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPEG Kalitesini Ayarlayın">}}

<p>Dosya boyutunu seçmek için ayarlarınızla birlikte bir <code>JpegImageEncoder</code> geçirin. Bir kodlayıcı verildiğinde formatı o belirler ve yolun uzantısı serbesttir.</p>

<div class="codeblock" id="code">
 <h3>Seçilen kaliteyle bir DICOM karesini JPG olarak kaydedin - C#</h3>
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
<th>Özellik</th>
<th>Değerler</th>
<th>Varsayılan</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>1 (en küçük dosya) ile 100 (en iyi görüntü) arasında</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code> veya <code>Ratio420</code>; renkli görüntülere uygulanır</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td><code>true</code> olduğunda, rengi olmayan bir görüntü üç yerine tek bileşenle yazılır</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>Çoğu DICOM görüntüsü gri tonlamalıdır. <code>DetectGrayscale</code> ile kodlayıcı bunları tek bileşenli JPEG dosyaları olarak yazar; bu da renkli olarak saklanan aynı resimden daha küçüktür.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Küçük Resimler ve Önizlemeler Oluşturun">}}

<p>JPG; bir çalışma listesi, rapor veya web sayfası için alışılmış formattır ve bu yerler nadiren tam çözünürlüğe ihtiyaç duyar. <code>RenderOptions.Viewport</code>, kareyi verdiğiniz boyutun içine sığacak şekilde ölçeklendirir ve en boy oranını korur.</p>

<div class="codeblock" id="code">
 <h3>Bir DICOM görüntüsünün JPG küçük resmini oluşturun - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>512 x 400 boyutundaki bir kare, 256 x 200 boyutunda bir küçük resme dönüşür. Katmanlar (overlays) görüntüyle birlikte ölçeklendirilir.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="CT ve MR Görüntüleri için Pencereyi Seçin">}}

<p>Bir CT veya MR görüntüsü, bir ekranın veya JPG'nin gösterebileceğinden daha fazla gri seviyesi depolar; bu nedenle aralığın hangi kısmının görünür olacağına pencere karar verir. Varsayılan olarak işleyici dosyada saklanan pencereyi kullanır. Kendi pencere merkezinizi (window center) ve pencere genişliğinizi (window width) kullanmak için <code>RenderOptions.Window</code> değerini ayarlayın:</p>

<div class="codeblock" id="code">
 <h3>Akciğer penceresiyle bir CT kesitini JPG'ye dönüştürün - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p><a href="/medical/net/dicom-to-png/">DICOM'dan PNG'ye sayfası</a> yaygın CT pencerelerini, dosyada saklanan pencereleri ve katman seçeneklerini gösterir. Aynı seçenekler JPG için de geçerlidir.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Çok Kareli Bir DICOM Dosyasının Her Karesini Dönüştürün">}}

<p>Ultrason döngüleri, anjiyografi serileri ve gelişmiş CT ve MR nesneleri tek bir dosyada birçok kare barındırır. <code>SaveImages</code> kare başına bir JPG yazar ve dosyaların yollarını döndürür:</p>

<div class="codeblock" id="code">
 <h3>Çok kareli bir DICOM dosyasını JPG dosyalarına dönüştürün - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>Dosya adındaki kare numarası 1'den başlar ve sıfırlarla doldurulur, böylece dosyalar kare sırasına göre sıralanır. Tek bir kareyi dönüştürmek için sıfır tabanlı dizinini geçirin: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPG'yi Bir Akışa Yazın">}}

<p>Bir web uygulamasının diskte bir dosyaya ihtiyacı yoktur. <code>SaveImage</code> ve <code>SaveImageAsync</code> ayrıca herhangi bir akışa da yazabilir; örneğin bir HTTP yanıtının gövdesine veya bulut depolamadaki bir blob'a. Çağrıdan sonra akış açık kalır.</p>

<div class="codeblock" id="code">
 <h3>Bir DICOM dosyasının JPG önizlemesini bir akışa yazın - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="JPG Dosyası Neler İçerir">}}

<p>JPG, insanların bakması için karenin bir resmidir. DICOM piksel verilerinin bir kopyası değildir:</p>

<ul>
<li>Örnek başına 8 bite sahiptir. Bir CT, MR veya röntgen görüntüsünün depoladığı 12 veya 16 bit, seçilen pencerenin 256 seviyesine indirgenir.</li>
<li>JPEG sıkıştırması her kalite ayarında kayıplıdır.</li>
<li>DICOM dosyasının hasta ve çalışma öznitelikleri JPG'ye yazılmaz.</li>
<li>JPEG kodlayıcı her kenarda en fazla 65500 piksel kabul eder, bu nedenle daha büyük bir kare için bir görünüm alanı (viewport) veya başka bir format gerekir.</li>
</ul>

<p>Önizlemeler, raporlar, eğitim materyalleri ve web sayfaları için JPG kullanın. İşlenen karenin her pikselinin olduğu gibi kalması gerektiğinde <a href="/medical/net/dicom-to-png/">PNG</a> kaydedin. Saklanan değerlerin kendisi önemli olduğunda verileri DICOM formatında tutun.</p>

<p>Lisans olmadan kütüphane değerlendirme modunda çalışır ve her görüntünün üzerine bir filigran çizer. <a href="https://purchase.aspose.com/temporary-license">Geçici lisans</a>, deneme amacıyla bunu kaldırır.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPG Dosyası veya DICOM İçinde JPEG">}}

<p>"DICOM'dan JPG'ye" iki anlama gelir ve bunlar farklı çağrılar gerektirir:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>İhtiyacınız olan</th>
<th>Sonuç</th>
<th>Çağrı</th>
</tr>
</thead>
<tbody>
<tr><td>Bir tarayıcı, rapor veya e-posta için resim</td><td>DICOM öznitelikleri olmadan bir <code>.jpg</code> dosyası</td><td><code>SaveImage</code>, bu sayfa</td></tr>
<tr><td>Bir PACS sisteminin hala kabul ettiği daha küçük bir DICOM dosyası</td><td>JPEG sıkıştırılmış piksel verileri ve tüm özniteliklerle bir <code>.dcm</code> dosyası</td><td><code>Transcode</code>, bkz. <a href="/medical/net/dicom-transfer-syntax-conversion/">aktarım sözdizimi dönüştürme</a></td></tr>
</tbody>
</table>

<p><code>SaveImage</code> diğer görüntü formatlarını da aynı şekilde yazar: <code>.png</code>, <code>.bmp</code> ve <code>.jxl</code> (JPEG XL), tıpkı <code>.jpg</code> gibi yolun uzantısına göre seçilir.</p>

<p>Ters yön için, yani bir DICOM dosyasında saklanan bir JPG fotoğrafı veya taraması için bkz. <a href="/medical/net/jpg-to-dicom/">JPG'den DICOM'a</a>.</p>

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
