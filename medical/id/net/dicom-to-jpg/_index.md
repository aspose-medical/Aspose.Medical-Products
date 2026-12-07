---
title: Konversi DICOM ke JPG di C# .NET | Aspose.Medical
weight: 7000
description: Konversi DICOM ke JPG di C# dengan satu panggilan. Atur kualitas JPEG, window, dan ukuran gambar, konversi setiap frame dari file multi-frame, serta tulis ke file atau stream tanpa pustaka pencitraan lainnya.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Konversi DICOM ke JPG di .NET C#" h2="Simpan frame DICOM sebagai file JPEG dalam satu panggilan. Pustaka ini me-render frame dan mengenkode JPEG sendiri, sehingga proyek tidak memerlukan pustaka pencitraan lainnya." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM ke JPG dalam Satu Panggilan">}}

<p><strong>Aspose.Medical for .NET</strong> mengonversi gambar DICOM ke file JPG dengan satu metode. <code>DicomFile.SaveImage</code> me-render frame sebagaimana viewer menampilkannya dan menulis file JPEG itu sendiri. Metode ini tersedia sejak versi 26.11, dan menghilangkan ketergantungan pada <code>System.Drawing</code>, SkiaSharp, ImageSharp, dan setiap pustaka pencitraan lainnya dari proses konversi.</p>

<div class="codeblock" id="code">
 <h3>Konversi file DICOM ke JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>Ekstensi jalur menentukan formatnya. <code>.jpg</code> dan <code>.jpeg</code> menghasilkan baseline JPEG dengan header JFIF pada kualitas 90, yang dapat dibaca oleh setiap browser dan penampil gambar. File yang sudah ada pada jalur tersebut akan ditimpa.</p>

<p>Sebelum frame dienkode, renderer melakukan pekerjaan yang dilakukan oleh DICOM viewer:</p>

<ul>
<li>Mendekode data piksel dari file: uncompressed, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL, atau RLE.</li>
<li>Menerapkan Modality LUT atau rescale slope dan intercept, lalu menerapkan window yang tersimpan di dalam file.</li>
<li>Menangani interpretasi fotometrik: MONOCHROME1 dan MONOCHROME2, RGB, YBR, serta PALETTE COLOR.</li>
<li>Menggambar overlay plane dari file.</li>
</ul>

<p>Semua ini adalah kode C# terkelola di dalam satu assembly paket, sehingga panggilan yang sama berfungsi di Windows, Linux, dan di dalam container.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Atur Kualitas JPEG">}}

<p>Untuk memilih ukuran file, teruskan <code>JpegImageEncoder</code> dengan pengaturan Anda. Saat encoder diberikan, encoder tersebut menentukan formatnya dan ekstensi jalur dapat dipilih secara bebas.</p>

<div class="codeblock" id="code">
 <h3>Simpan frame DICOM sebagai JPG dengan kualitas yang dipilih - C#</h3>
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
<th>Properti</th>
<th>Nilai</th>
<th>Default</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>Dari 1 (file terkecil) hingga 100 (gambar terbaik)</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code>, atau <code>Ratio420</code>; berlaku untuk gambar berwarna</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>Jika <code>true</code>, gambar tanpa warna ditulis dengan satu komponen alih-alih tiga</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>Sebagian besar gambar DICOM berskala abu-abu (grayscale). Dengan <code>DetectGrayscale</code>, encoder menulisnya sebagai file JPEG satu komponen, yang ukurannya lebih kecil daripada gambar yang sama jika disimpan sebagai gambar berwarna.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Buat Thumbnail dan Pratinjau">}}

<p>JPG adalah format umum untuk daftar studi, laporan, atau halaman web, dan tempat-tempat ini jarang membutuhkan resolusi penuh. <code>RenderOptions.Viewport</code> menskalakan frame agar pas di dalam ukuran yang Anda berikan sambil mempertahankan rasio aspeknya.</p>

<div class="codeblock" id="code">
 <h3>Buat thumbnail JPG dari gambar DICOM - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>Frame berukuran 512 x 400 menjadi thumbnail berukuran 256 x 200. Overlay diskalakan bersama dengan gambar.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Pilih Window untuk Gambar CT dan MR">}}

<p>Gambar CT atau MR menyimpan lebih banyak tingkat keabuan daripada yang dapat ditampilkan oleh layar atau JPG, sehingga window menentukan bagian rentang mana yang menjadi terlihat. Secara default, renderer menggunakan window yang tersimpan di dalam file. Atur <code>RenderOptions.Window</code> untuk menggunakan window center dan window width Anda sendiri:</p>

<div class="codeblock" id="code">
 <h3>Konversi irisan CT ke JPG dengan lung window - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p>Halaman <a href="/medical/net/dicom-to-png/">DICOM ke PNG</a> menampilkan window CT umum, window yang tersimpan di dalam file, dan opsi overlay. Opsi yang sama juga berlaku untuk JPG.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Konversi Setiap Frame dari File DICOM Multi-Frame">}}

<p>Loop ultrasound, angiografi, serta objek CT dan MR yang disempurnakan menyimpan banyak frame dalam satu file. <code>SaveImages</code> menulis satu JPG per frame dan mengembalikan jalur file-file tersebut:</p>

<div class="codeblock" id="code">
 <h3>Konversi file DICOM multi-frame ke file JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>Nomor frame dalam nama file dimulai dari 1 dan diisi dengan angka nol di depan, sehingga file diurutkan sesuai urutan frame. Untuk mengonversi satu frame, teruskan indeks berbasis nolnya: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Tulis JPG ke Stream">}}

<p>Aplikasi web tidak memerlukan file di disk. <code>SaveImage</code> dan <code>SaveImageAsync</code> juga menulis ke stream mana pun, misalnya isi respons HTTP atau blob di penyimpanan cloud. Stream tetap terbuka setelah panggilan.</p>

<div class="codeblock" id="code">
 <h3>Tulis pratinjau JPG dari file DICOM ke stream - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Apa yang Terkandung dalam File JPG">}}

<p>JPG adalah gambar dari frame untuk dilihat oleh pengguna. Ini bukan salinan data piksel DICOM:</p>

<ul>
<li>Memiliki 8 bit per sampel. 12 atau 16 bit yang disimpan oleh gambar CT, MR, atau sinar-X dikurangi menjadi 256 tingkat dari window yang dipilih.</li>
<li>Kompresi JPEG bersifat lossy pada setiap pengaturan kualitas.</li>
<li>Atribut pasien dan studi dari file DICOM tidak ditulis ke dalam JPG.</li>
<li>Encoder JPEG menerima maksimal 65500 piksel di setiap sisi, sehingga frame yang lebih besar memerlukan viewport atau format lain.</li>
</ul>

<p>Gunakan JPG untuk pratinjau, laporan, materi pengajaran, dan halaman web. Jika setiap piksel dari frame yang di-render harus tetap apa adanya, simpan sebagai <a href="/medical/net/dicom-to-png/">PNG</a>. Jika nilai yang tersimpan itu sendiri penting, simpan data dalam format DICOM.</p>

<p>Tanpa lisensi, pustaka bekerja dalam mode evaluasi dan menggambar watermark pada setiap gambar. <a href="https://purchase.aspose.com/temporary-license">Lisensi sementara</a> menghilangkannya untuk masa uji coba.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="File JPG atau JPEG di Dalam DICOM">}}

<p>"DICOM ke JPG" memiliki dua arti, dan keduanya memerlukan panggilan yang berbeda:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Anda membutuhkan</th>
<th>Hasil</th>
<th>Panggilan</th>
</tr>
</thead>
<tbody>
<tr><td>Gambar untuk browser, laporan, atau email</td><td>File <code>.jpg</code> tanpa atribut DICOM</td><td><code>SaveImage</code>, halaman ini</td></tr>
<tr><td>File DICOM yang lebih kecil yang masih diterima oleh PACS</td><td>File <code>.dcm</code> dengan data piksel terkompresi JPEG dan semua atribut</td><td><code>Transcode</code>, lihat <a href="/medical/net/dicom-transfer-syntax-conversion/">konversi transfer syntax</a></td></tr>
</tbody>
</table>

<p><code>SaveImage</code> menulis format gambar lain dengan cara yang sama: <code>.png</code>, <code>.bmp</code>, dan <code>.jxl</code> (JPEG XL) dipilih berdasarkan ekstensi jalur, seperti <code>.jpg</code>.</p>

<p>Untuk arah sebaliknya, foto atau pindaian JPG yang disimpan dalam file DICOM, lihat <a href="/medical/net/jpg-to-dicom/">JPG ke DICOM</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Sumber Belajar" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Dokumentasi" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Panduan Pengembang" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="Referensi API" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Dukungan Produk" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Dukungan Gratis" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Dukungan Berbayar" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blog" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Mengapa Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Daftar Pelanggan" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Kisah Sukses" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
