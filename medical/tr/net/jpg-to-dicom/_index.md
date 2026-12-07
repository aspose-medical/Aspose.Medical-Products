---
title: C# .NET ile JPG'den DICOM'a Dönüştürme | Aspose.Medical
weight: 8000
description: C# ile JPG'den DICOM'a dönüştürün. Bir JPEG fotoğrafı veya taramayı yeniden sıkıştırma olmadan bir DICOM Secondary Capture dosyasında saklayın ve hasta ile çalışma özniteliklerini ekleyin.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1=".NET C# ile JPG'den DICOM'a Dönüştürme" h2="Bir JPG fotoğrafını veya taramasını bir DICOM Secondary Capture dosyasına yerleştirin. JPEG verileri dosyaya olduğu gibi aktarılır, böylece görüntü hiçbir şey kaybetmez ve dosya küçük kalır." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="Yeniden Sıkıştırma Olmadan JPG'den DICOM'a">}}

<p><strong>Aspose.Medical for .NET</strong>, başka bir görüntüleme kütüphanesi olmadan C# ile bir JPG dosyasından DICOM dosyası oluşturur. DICOM, JPEG ile sıkıştırılmış piksel verilerini barındırabilir; bu nedenle JPG dosyasının baytları değişmeden DICOM dosyasının piksel verileri haline gelir. Görüntü yeniden çözümlenmez ve kodlanmaz: bir görüntüleyici JPG ile aynı pikselleri gösterir ve DICOM dosyası JPG'den yaklaşık bir kilobayt daha büyük olur.</p>

<p>Bir JPG dosyası yalnızca bir görüntü barındırır. Bir DICOM dosyası ise görüntünün ne olduğunu ve nasıl saklandığını da belirtir. Örnek, bir tarayıcıdan gelmeyen görüntüler için kullanılan DICOM nesnesi olan bir Secondary Capture görüntüsü oluşturur: cilt veya yara fotoğrafları, endoskopi anlık görüntüleri, taranmış filmler ve belgeler.</p>

<div class="codeblock" id="code">
 <h3>JPG dosyasını DICOM'a dönüştürme - C#</h3>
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

<p>Görüntüyü tanımlayan öznitelikler JPG dosyasıyla eşleşmelidir. Bunları görüntünüz için ayarlayın:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Özellik</th>
<th>Renkli JPG</th>
<th>Gri Tonlamalı JPG</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>Görüntünün piksel cinsinden boyutu</td><td>Görüntünün piksel cinsinden boyutu</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code> veya JPG chroma subsampling olmadan kaydedildiyse <code>YbrFull</code></td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>Ayarlanmadı</td></tr>
</tbody>
</table>

<p>Bazı DICOM alıcıları yalnızca sıkıştırılmamış piksel verilerini kabul eder. <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> dosyanın sıkıştırılmamış bir kopyasını döndürür ve <a href="/medical/net/dicom-transfer-syntax-conversion/">aktarım sözdizimi dönüştürme</a> sayfası diğer formatları gösterir.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Hasta ve Çalışma Özniteliklerini Ekleme">}}

<p>Bir PACS, bir görüntüyü hasta ve çalışma özniteliklerine göre dosyalar. Dosyayı kaydetmeden önce bunları veri kümesine ekleyin:</p>

<div class="codeblock" id="code">
 <h3>Hasta ve çalışma özniteliklerini ekleme - C#</h3>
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

<p>Metin değerlerinden önce <code>SpecificCharacterSet</code> özniteliğini ayarlayın. Bu olmadan dosya varsayılan DICOM karakter kümesini kullanır ve ASCII dışındaki harfler soru işareti olarak kaydedilir. Tarihler <code>yyyyMMdd</code> DICOM biçimini, saatler ise <code>HHmmss</code> biçimini kullanır.</p>

<p>Görüntü zaten var olan bir çalışmaya aitse, ona o çalışmanın Study Instance UID değerini ve hasta özniteliklerini verin. PACS daha sonra görüntüyü aynı çalışmada yeni bir seri olarak gösterir.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPG Dosyaları Hakkında Bilinmesi Gerekenler">}}

<ul>
<li><strong>Yalnızca Baseline JPEG.</strong> JPEG Baseline aktarım sözdizimi, kameraların, telefonların ve tarayıcıların yazdığı türden, örnek başına 8 bit içeren baseline JPEG'i barındırır. Örnek dosyayı kontrol etmez; bu nedenle web sitelerinde yaygın olan progressive JPEG veya CMYK JPEG dosyalarını önce baseline JPEG olarak kaydedin.</li>
<li><strong>Yönlendirme.</strong> Bir telefon veya kamera görüntüyü yan çevrilmiş olarak saklayabilir ve döndürmeyi Exif verilerine kaydedebilir. DICOM görüntüleyicileri Exif okumaz, bu nedenle böyle bir görüntüyü dönmüş olarak gösterir. Dönüştürmeden önce görüntüyü döndürün.</li>
<li><strong>Exif verileri dosyada kalır.</strong> JPEG akışı, Exif bloğuyla birlikte eksiksiz olarak saklanır: tarih, cihaz ve bazen GPS konumu. <a href="/medical/net/anonymization/">DICOM anonimleştirme</a> DICOM özniteliklerini değiştirir ve bu bloğa dokunmaz; bu nedenle dosyanın anonim olması gerektiğinde önce bunu JPG'den kaldırın.</li>
<li><strong>Görüntü kayıplı kalır.</strong> Bir JPG'yi DICOM'da saklamak, JPEG sıkıştırmasının kaldırdığı ayrıntıları hiçbir aktarım sözdiziminde geri getirmez.</li>
</ul>

<p>Sonucu kontrol etmek için dosyayı <code>DicomFile.Open</code> ile açın ve <a href="/medical/net/dicom-to-png/">DICOM'dan PNG'ye</a> sayfasında gösterildiği gibi işleyin. Bir PACS'ta saklamak için C-STORE (<a href="/medical/net/dicom-networking/">DICOM ağ iletişimi</a>) veya STOW-RS (<a href="/medical/net/dicomweb-client/">DICOMweb istemcisi</a>) ile gönderin.</p>

<p>Lisans olmadan kütüphane değerlendirme modunda çalışır: hasta adını, hasta kimliğini ve ekipman özniteliklerini bir lisans mesajıyla değiştirir ve kod dönüştürme kullanılamaz. Bir <a href="https://purchase.aspose.com/temporary-license">geçici lisans</a> deneme süresi için bu sınırları kaldırır.</p>

<p>Ters yön için, yani bir DICOM görüntüsünün JPG resmi için <a href="/medical/net/dicom-to-jpg/">DICOM'dan JPG'ye</a> sayfasına bakın.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Öğrenme Kaynakları" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Dokümantasyon" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Geliştirici Kılavuzu" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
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
