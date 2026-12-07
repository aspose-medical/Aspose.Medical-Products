---
title: Konversi DICOM ke PNG di C# .NET | Aspose.Medical
weight: 11000
description: Konversi DICOM ke PNG di C#. File PNG lossless dari frame yang dirender, grayscale atau berwarna, dengan jendela CT Anda sendiri, overlay aktif atau nonaktif, dan satu file per frame dari gambar multi-frame.
aliases:
  - /id/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Konversi DICOM ke PNG di .NET C#" h2="Simpan frame DICOM sebagai file PNG lossless dalam satu panggilan. Frame grayscale menjadi PNG grayscale, dan pustaka ini menulis file tanpa pustaka pencitraan lainnya." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM ke PNG dalam Satu Panggilan">}}

<p><strong>Aspose.Medical for .NET</strong> merender frame DICOM dan menulisnya sebagai file PNG dengan satu metode, <code>DicomFile.SaveImage</code>. Encoder PNG merupakan bagian dari pustaka sejak versi 26.11, sehingga konversi tidak memerlukan <code>System.Drawing</code>, SkiaSharp, atau ImageSharp.</p>

<div class="codeblock" id="code">
 <h3>Konversi file DICOM ke PNG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>PNG bersifat lossless, sehingga file menyimpan piksel persis seperti yang dihasilkan renderer: tanpa artefak blok di sekitar struktur halus, teks overlay yang tajam, dan tepi yang bersih untuk analisis gambar. Frame tanpa warna ditulis sebagai PNG grayscale 8-bit, sedangkan frame berwarna, misalnya ultrasonografi Doppler berwarna atau foto, sebagai PNG RGB 8-bit.</p>

<p>Renderer mendekode data piksel dari transfer syntax apa pun yang didukung pustaka, menerapkan Modality LUT dan jendela, menangani photometric interpretation, serta menggambar overlay. Bagian di bawah ini menunjukkan cara mengontrol setiap langkah tersebut.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Render Jendela CT ke PNG">}}

<p>Jendela memilih rentang nilai yang menjadi terlihat. Satu irisan CT memberikan gambar yang sangat berbeda dengan jendela soft tissue, lung, dan bone, dan <code>RenderOptions.Window</code> mengatur jendela untuk setiap file yang Anda simpan:</p>

<div class="codeblock" id="code">
 <h3>Simpan satu irisan CT sebagai PNG dengan tiga jendela - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>Pengaturan jendela yang umumnya ditawarkan perangkat lunak radiologi untuk CT:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Jaringan</th>
<th>Window Center</th>
<th>Window Width</th>
</tr>
</thead>
<tbody>
<tr><td>Soft tissue</td><td>40</td><td>400</td></tr>
<tr><td>Lung</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>Bone</td><td>400</td><td>1800</td></tr>
<tr><td>Brain</td><td>40</td><td>80</td></tr>
<tr><td>Liver</td><td>60</td><td>150</td></tr>
<tr><td>Mediastinum</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>Jendela diterapkan setelah Modality LUT, sehingga center dan width berada dalam satuan atribut Window Center pada file. Argumen ketiga dari <code>VoiWindow</code> memilih fungsi standar DICOM: <code>VoiLutFunction.Linear</code> (default), <code>LinearExact</code>, atau <code>Sigmoid</code>. Jendela hanya mengubah gambar grayscale.</p>

<p>Sebuah file dapat menyimpan beberapa jendelanya sendiri. <code>WindowIndex</code> memilih salah satunya berdasarkan posisinya:</p>

<div class="codeblock" id="code">
 <h3>Gunakan jendela kedua yang tersimpan di file DICOM - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>Rendering melempar <code>MedicalApiException</code> ketika file tidak menyimpan jendela pada indeks tersebut. Tanpa opsi ini, renderer menggunakan VOI LUT atau jendela pertama dari file. Ketika file tidak menyimpan keduanya, gambar dengan lebih dari 8 stored bits dirender dari nilai terkecil hingga terbesar pada frame.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Tampilkan atau Sembunyikan Overlay DICOM">}}

<p>Bidang overlay membawa anotasi, pengukuran, dan region of interest. Renderer menggambarnya dalam warna putih secara default. Sembunyikan untuk analisis gambar, atau pilih warna yang menonjol pada gambar:</p>

<div class="codeblock" id="code">
 <h3>Konversi DICOM ke PNG dengan dan tanpa overlay - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Konversi File DICOM Multi-Frame ke File PNG">}}

<p><code>SaveImages</code> menulis satu PNG per frame. Versi asinkronnya menerima cancellation token, yang dibutuhkan oleh seri panjang atau layanan:</p>

<div class="codeblock" id="code">
 <h3>Simpan setiap frame dari file DICOM sebagai PNG - C#</h3>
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

<p>File ditulis satu frame pada satu waktu. Untuk mengonversi satu frame, panggil <code>SaveImage</code> dengan indeks berbasis nol: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Tingkat Kompresi PNG dan Tipe Warna">}}

<p>Teruskan <code>PngImageEncoder</code> untuk mengubah cara PNG ditulis. Pikselnya sama pada setiap tingkat kompresi; hanya ukuran file dan waktunya yang berbeda.</p>

<div class="codeblock" id="code">
 <h3>Simpan frame DICOM sebagai PNG dengan pengaturan encoder - C#</h3>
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

<p>Biarkan <code>DetectGrayscale</code> pada nilai default <code>true</code> untuk mendapatkan file PNG satu kanal bagi frame grayscale. Atur ke <code>false</code> ketika langkah berikutnya di pipeline Anda mengharapkan input RGB untuk setiap file.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Render Sekali, Simpan dalam Beberapa Format">}}

<p><code>SaveImage</code> merender frame pada setiap panggilan. Ketika satu frame dibutuhkan dalam beberapa format, render sekali dengan <code>RenderImage</code> dan simpan gambar sesering yang Anda perlukan:</p>

<div class="codeblock" id="code">
 <h3>Simpan satu frame yang dirender sebagai PNG, JPG, dan JPEG XL - C#</h3>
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

<p>Panggilan yang sama menulis file <code>.bmp</code>. Gambar yang dirender juga memberikan akses langsung ke pikselnya melalui <code>CopyPixelsTo</code> dan <code>AccessPixelRows</code>, untuk kasus ketika kode Anda sendiri memprosesnya.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Apa yang Terkandung dalam File PNG">}}

<p>PNG adalah salinan lossless dari frame yang dirender, yaitu gambar yang ditampilkan viewer dengan jendela yang dipilih. Gambar ini memiliki 8 bit per sampel. Gambar CT, MR, atau X-ray menyimpan 12 atau 16 bit, dan nilai di luar jendela tidak ada di dalam PNG. File ini juga tidak memiliki atribut pasien atau studi serta tidak memiliki transparansi.</p>

<p>Oleh karena itu, PNG cocok untuk laporan, publikasi, materi pengajaran, halaman web, dan input analisis gambar yang bekerja pada gambar 8-bit. Ketika nilai yang tersimpan itu sendiri dibutuhkan, misalnya untuk pengukuran dalam satuan Hounsfield, simpan data dalam DICOM. <a href="/medical/net/dicom-transfer-syntax-conversion/">Halaman konversi transfer syntax</a> menunjukkan cara memperkecil ukuran file DICOM tanpa kehilangan satu bit pun.</p>

<p>Tanpa lisensi, pustaka bekerja dalam mode evaluasi dan menggambar watermark pada setiap gambar. <a href="https://purchase.aspose.com/temporary-license">Lisensi sementara</a> menghapusnya untuk uji coba.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG atau JPG untuk Gambar DICOM">}}

<table class="table table-bordered">
<thead>
<tr>
<th>Pertanyaan</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>Apakah frame yang dirender dipertahankan piksel demi piksel?</td><td>Ya, PNG bersifat lossless</td><td>Tidak, JPEG bersifat lossy pada setiap kualitas</td></tr>
<tr><td>Seberapa besar ukuran filenya?</td><td>Lebih besar</td><td>Lebih kecil, dan Anda memilih kualitasnya</td></tr>
<tr><td>Apakah frame grayscale disimpan dengan satu kanal?</td><td>Ya</td><td>Ya</td></tr>
<tr><td>Di mana format ini cocok digunakan?</td><td>Laporan, publikasi, analisis gambar, overlay dengan teks halus</td><td>Thumbnail, pratinjau, halaman web</td></tr>
</tbody>
</table>

<p>Kedua format berasal dari renderer yang sama, sehingga opsi jendela, overlay, dan viewport di halaman ini berfungsi untuk keduanya. <a href="/medical/net/dicom-to-jpg/">Halaman DICOM ke JPG</a> membahas pengaturan kualitas JPEG, thumbnail, dan penulisan ke stream.</p>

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
