---
title: Chuyển đổi JPG sang DICOM trong C# .NET | Aspose.Medical
weight: 8000
description: Chuyển đổi JPG sang DICOM trong C#. Lưu ảnh JPEG hoặc bản quét vào tệp DICOM Secondary Capture mà không cần nén lại và thêm các thuộc tính bệnh nhân và ca chụp.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Chuyển đổi JPG sang DICOM trong .NET C#" h2="Đưa ảnh JPG hoặc bản quét vào tệp DICOM Secondary Capture. Dữ liệu JPEG được đưa vào tệp nguyên trạng, do đó hình ảnh không bị mất chất lượng và kích thước tệp vẫn nhỏ." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="Chuyển đổi JPG sang DICOM không nén lại">}}

<p><strong>Aspose.Medical for .NET</strong> tạo tệp DICOM từ tệp JPG trong C# mà không cần bất kỳ thư viện hình ảnh nào khác. DICOM có thể chứa dữ liệu pixel nén JPEG, vì vậy các byte của tệp JPG trở thành dữ liệu pixel của tệp DICOM mà không thay đổi. Hình ảnh không bị giải mã và mã hóa lại: trình xem hiển thị các pixel giống như đối với tệp JPG và tệp DICOM chỉ lớn hơn tệp JPG khoảng một kilobyte.</p>

<p>Tệp JPG chỉ chứa một hình ảnh. Tệp DICOM còn cho biết hình ảnh đó là gì và được lưu trữ như thế nào. Ví dụ này tạo một hình ảnh Secondary Capture, đối tượng DICOM dành cho các hình ảnh không đến từ máy quét: ảnh chụp da hoặc vết thương, ảnh chụp nội soi, phim và tài liệu được quét.</p>

<div class="codeblock" id="code">
 <h3>Chuyển đổi tệp JPG sang DICOM - C#</h3>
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

<p>Các thuộc tính mô tả hình ảnh phải khớp với tệp JPG. Hãy thiết lập chúng cho hình ảnh của bạn:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Thuộc tính</th>
<th>JPG màu</th>
<th>JPG thang độ xám</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>Kích thước của hình ảnh tính bằng pixel</td><td>Kích thước của hình ảnh tính bằng pixel</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code>, hoặc <code>YbrFull</code> khi tệp JPG được lưu mà không có lấy mẫu con sắc độ</td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>Không thiết lập</td></tr>
</tbody>
</table>

<p>Một số thiết bị nhận DICOM chỉ chấp nhận dữ liệu pixel không nén. <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> trả về một bản sao không nén của tệp, và trang <a href="/medical/net/dicom-transfer-syntax-conversion/">chuyển đổi cú pháp truyền tải</a> hiển thị các định dạng khác.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Thêm thuộc tính bệnh nhân và ca chụp">}}

<p>Hệ thống PACS lưu trữ hình ảnh theo các thuộc tính bệnh nhân và ca chụp. Hãy thêm chúng vào tập dữ liệu trước khi lưu tệp:</p>

<div class="codeblock" id="code">
 <h3>Thêm thuộc tính bệnh nhân và ca chụp - C#</h3>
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

<p>Thiết lập <code>SpecificCharacterSet</code> trước các giá trị văn bản. Nếu không có thuộc tính này, tệp sẽ sử dụng bộ ký tự DICOM mặc định và các chữ cái ngoài bảng mã ASCII sẽ được lưu dưới dạng dấu chấm hỏi. Ngày tháng sử dụng định dạng DICOM <code>yyyyMMdd</code> và thời gian sử dụng định dạng <code>HHmmss</code>.</p>

<p>Khi hình ảnh thuộc về một ca chụp đã tồn tại, hãy gán cho nó Study Instance UID và các thuộc tính bệnh nhân của ca chụp đó. Khi đó, PACS sẽ hiển thị hình ảnh trong cùng ca chụp dưới dạng một chuỗi (series) mới.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Những điều cần biết về tệp JPG">}}

<ul>
<li><strong>Chỉ hỗ trợ Baseline JPEG.</strong> Cú pháp truyền tải JPEG Baseline chứa JPEG cơ bản với 8 bit trên mỗi mẫu, loại mà máy ảnh, điện thoại và máy quét thường ghi. Ví dụ không kiểm tra tệp, vì vậy hãy lưu tệp progressive JPEG (phổ biến trên các trang web) hoặc CMYK JPEG dưới dạng baseline JPEG trước.</li>
<li><strong>Hướng xoay ảnh.</strong> Điện thoại hoặc máy ảnh có thể lưu hình ảnh bị xoay ngang và ghi lại góc xoay trong dữ liệu Exif. Trình xem DICOM không đọc Exif, vì vậy chúng sẽ hiển thị hình ảnh đó bị xoay. Hãy xoay hình ảnh trước khi chuyển đổi.</li>
<li><strong>Dữ liệu Exif vẫn nằm trong tệp.</strong> Luồng JPEG được lưu trữ toàn bộ, bao gồm cả khối Exif: ngày tháng, thiết bị và đôi khi là vị trí GPS. <a href="/medical/net/anonymization/">Ẩn danh hóa DICOM</a> chỉ thay đổi các thuộc tính DICOM và không chạm vào khối này, vì vậy hãy xóa nó khỏi tệp JPG trước khi tệp cần được ẩn danh.</li>
<li><strong>Hình ảnh vẫn bị mất dữ liệu (lossy).</strong> Việc lưu tệp JPG vào DICOM không khôi phục lại các chi tiết đã bị mất do nén JPEG, ở bất kỳ cú pháp truyền tải nào.</li>
</ul>

<p>Để kiểm tra kết quả, hãy mở tệp bằng <code>DicomFile.Open</code> và kết xuất như hướng dẫn trên trang <a href="/medical/net/dicom-to-png/">DICOM sang PNG</a>. Để lưu trữ trong PACS, hãy gửi tệp bằng C-STORE (<a href="/medical/net/dicom-networking/">kết nối mạng DICOM</a>) hoặc bằng STOW-RS (<a href="/medical/net/dicomweb-client/">máy khách DICOMweb</a>).</p>

<p>Khi không có giấy phép, thư viện hoạt động ở chế độ đánh giá: nó thay thế tên bệnh nhân, ID bệnh nhân và các thuộc tính thiết bị bằng thông báo giấy phép, và tính năng chuyển mã sẽ không khả dụng. <a href="https://purchase.aspose.com/temporary-license">Giấy phép tạm thời</a> sẽ gỡ bỏ các giới hạn này để dùng thử.</p>

<p>Đối với chiều ngược lại, tạo ảnh JPG từ hình ảnh DICOM, hãy xem <a href="/medical/net/dicom-to-jpg/">DICOM sang JPG</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Tài nguyên học tập" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Tài liệu" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Hướng dẫn dành cho nhà phát triển" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
{{< blocks/products/pf/slr-element name="Tham chiếu API" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Hỗ trợ sản phẩm" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Hỗ trợ miễn phí" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Hỗ trợ trả phí" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blog" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Tại sao chọn Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Danh sách khách hàng" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Câu chuyện thành công" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
