---
title: Konversi JPG ke DICOM di C# .NET | Aspose.Medical
weight: 8000
description: Konversi JPG ke DICOM di C#. Simpan foto atau hasil pemindaian JPEG dalam file DICOM Secondary Capture tanpa kompresi ulang dan tambahkan atribut pasien serta studi.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Konversi JPG ke DICOM di .NET C#" h2="Masukkan foto atau hasil pemindaian JPG ke dalam file DICOM Secondary Capture. Data JPEG disimpan ke dalam file apa adanya, sehingga gambar tidak kehilangan kualitas dan ukuran file tetap kecil." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="JPG ke DICOM Tanpa Kompresi Ulang">}}

<p><strong>Aspose.Medical for .NET</strong> membuat file DICOM dari file JPG di C# tanpa pustaka pencitraan lainnya. DICOM dapat menyimpan data piksel terkompresi JPEG, sehingga byte dari file JPG menjadi data piksel file DICOM tanpa perubahan. Gambar tidak didekodekan dan dienkodekan ulang: penampil menampilkan piksel yang sama seperti pada JPG, dan ukuran file DICOM hanya sekitar satu kilobyte lebih besar dari JPG.</p>

<p>File JPG hanya menyimpan gambar. File DICOM juga menjelaskan apa gambar tersebut dan bagaimana cara menyimpannya. Contoh ini membangun gambar Secondary Capture, yaitu objek DICOM untuk gambar yang tidak berasal dari pemindai: foto kulit atau luka, cuplikan endoskopi, film, dan dokumen yang dipindai.</p>

<div class="codeblock" id="code">
 <h3>Konversi file JPG ke DICOM - C#</h3>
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

<p>Atribut yang mendeskripsikan gambar harus sesuai dengan file JPG. Atur atribut tersebut untuk gambar Anda:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Properti</th>
<th>JPG Berwarna</th>
<th>JPG Skala Abu-abu</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>Ukuran gambar dalam piksel</td><td>Ukuran gambar dalam piksel</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code>, atau <code>YbrFull</code> jika JPG disimpan tanpa subsampling kroma</td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>Tidak diatur</td></tr>
</tbody>
</table>

<p>Beberapa penerima DICOM hanya menerima data piksel yang tidak terkompresi. <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> mengembalikan salinan file yang tidak terkompresi, dan halaman <a href="/medical/net/dicom-transfer-syntax-conversion/">konversi sintaks transfer</a> menampilkan format lainnya.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Tambahkan Atribut Pasien dan Studi">}}

<p>PACS mengarsipkan gambar berdasarkan atribut pasien dan studinya. Tambahkan atribut tersebut ke dataset sebelum Anda menyimpan file:</p>

<div class="codeblock" id="code">
 <h3>Tambahkan atribut pasien dan studi - C#</h3>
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

<p>Atur <code>SpecificCharacterSet</code> sebelum nilai teks. Tanpanya, file menggunakan set karakter DICOM default, dan huruf di luar ASCII disimpan sebagai tanda tanya. Tanggal menggunakan format DICOM <code>yyyyMMdd</code> dan waktu menggunakan format <code>HHmmss</code>.</p>

<p>Jika gambar tersebut merupakan bagian dari studi yang sudah ada, berikan Study Instance UID dan atribut pasien dari studi tersebut. PACS kemudian akan menampilkan gambar dalam studi yang sama sebagai seri baru.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Hal yang Perlu Diketahui Tentang File JPG">}}

<ul>
<li><strong>Hanya JPEG Baseline.</strong> Sintaks transfer JPEG Baseline menyimpan JPEG baseline dengan 8 bit per sampel, jenis yang ditulis oleh kamera, ponsel, dan pemindai. Contoh ini tidak memeriksa file, jadi simpan JPEG progresif, yang umum di situs web, atau JPEG CMYK sebagai JPEG baseline terlebih dahulu.</li>
<li><strong>Orientasi.</strong> Ponsel atau kamera dapat menyimpan gambar dalam posisi miring dan mencatat rotasinya dalam data Exif. Penampil DICOM tidak membaca Exif, sehingga gambar tersebut akan ditampilkan miring. Putar gambar sebelum Anda mengonversinya.</li>
<li><strong>Data Exif tetap berada di dalam file.</strong> Aliran JPEG disimpan secara utuh, beserta blok Exif-nya: tanggal, perangkat, dan terkadang posisi GPS. <a href="/medical/net/anonymization/">Anonimisasi DICOM</a> mengubah atribut DICOM dan tidak menyentuh blok ini, jadi hapus dari JPG terlebih dahulu jika file harus anonim.</li>
<li><strong>Gambar tetap bersifat lossy.</strong> Menyimpan JPG dalam DICOM tidak mengembalikan detail yang dihapus oleh kompresi JPEG, dalam sintaks transfer apa pun.</li>
</ul>

<p>Untuk memeriksa hasilnya, buka file dengan <code>DicomFile.Open</code> dan render seperti yang ditunjukkan pada halaman <a href="/medical/net/dicom-to-png/">DICOM ke PNG</a>. Untuk menyimpannya di PACS, kirimkan dengan C-STORE (<a href="/medical/net/dicom-networking/">jaringan DICOM</a>) atau dengan STOW-RS (<a href="/medical/net/dicomweb-client/">klien DICOMweb</a>).</p>

<p>Tanpa lisensi, pustaka bekerja dalam mode evaluasi: pustaka mengganti nama pasien, ID pasien, dan atribut peralatan dengan pesan lisensi, dan transcoding tidak tersedia. <a href="https://purchase.aspose.com/temporary-license">Lisensi sementara</a> menghapus batasan ini untuk uji coba.</p>

<p>Untuk arah sebaliknya, yaitu gambar JPG dari gambar DICOM, lihat <a href="/medical/net/dicom-to-jpg/">DICOM ke JPG</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Sumber Pembelajaran" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Dokumentasi" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Panduan Pengembang" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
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
