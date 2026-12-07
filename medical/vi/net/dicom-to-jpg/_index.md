---
title: Chuyển đổi DICOM sang JPG trong C# .NET | Aspose.Medical
weight: 7000
description: Chuyển đổi DICOM sang JPG trong C# chỉ với một lệnh gọi. Thiết lập chất lượng JPEG, cửa sổ hiển thị và kích thước ảnh, chuyển đổi mọi khung hình của tệp đa khung hình và ghi ra tệp hoặc luồng dữ liệu mà không cần bất kỳ thư viện xử lý ảnh nào khác.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Chuyển đổi DICOM sang JPG trong .NET C#" h2="Lưu khung hình DICOM dưới dạng tệp JPEG chỉ với một lệnh gọi. Thư viện tự kết xuất khung hình và mã hóa JPEG, vì vậy dự án không cần thêm thư viện xử lý ảnh nào khác." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="Chuyển đổi DICOM sang JPG trong một lệnh gọi">}}

<p><strong>Aspose.Medical for .NET</strong> chuyển đổi ảnh DICOM sang tệp JPG chỉ với một phương thức. <code>DicomFile.SaveImage</code> kết xuất khung hình theo cách trình xem hiển thị và tự ghi tệp JPEG. Phương thức này có sẵn từ phiên bản 26.11, giúp loại bỏ <code>System.Drawing</code>, SkiaSharp, ImageSharp và mọi thư viện xử lý ảnh khác khỏi quá trình chuyển đổi.</p>

<div class="codeblock" id="code">
 <h3>Chuyển đổi tệp DICOM sang JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>Phần mở rộng của đường dẫn sẽ chọn định dạng. <code>.jpg</code> và <code>.jpeg</code> tạo ra JPEG cơ bản với phần đầu JFIF ở chất lượng 90, tương thích với mọi trình duyệt và trình xem ảnh. Tệp hiện có tại đường dẫn sẽ bị ghi đè.</p>

<p>Trước khi khung hình được mã hóa, trình kết xuất thực hiện các công việc như một trình xem DICOM:</p>

<ul>
<li>Giải mã dữ liệu pixel của tệp: không nén, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL hoặc RLE.</li>
<li>Áp dụng Modality LUT hoặc hệ số dốc và hệ số chặn tái tỷ lệ (rescale slope and intercept), sau đó áp dụng cửa sổ được lưu trong tệp.</li>
<li>Xử lý diễn giải trắc quang: MONOCHROME1 và MONOCHROME2, RGB, YBR và PALETTE COLOR.</li>
<li>Vẽ các lớp phủ (overlay planes) của tệp.</li>
</ul>

<p>Tất cả đều là mã C# được quản lý nằm trong một assembly duy nhất của gói, vì vậy cùng một lệnh gọi hoạt động trên Windows, Linux và trong container.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Thiết lập chất lượng JPEG">}}

<p>Để chọn kích thước tệp, hãy truyền một <code>JpegImageEncoder</code> cùng các thiết lập của bạn. Khi bộ mã hóa được chỉ định, nó sẽ quyết định định dạng và phần mở rộng của đường dẫn có thể tùy ý.</p>

<div class="codeblock" id="code">
 <h3>Lưu khung hình DICOM dưới dạng JPG với chất lượng tùy chọn - C#</h3>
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
<th>Thuộc tính</th>
<th>Giá trị</th>
<th>Mặc định</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>Từ 1 (tệp nhỏ nhất) đến 100 (ảnh đẹp nhất)</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code> hoặc <code>Ratio420</code>; áp dụng cho ảnh màu</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>Khi là <code>true</code>, ảnh không có màu sẽ được ghi với một thành phần thay vì ba</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>Hầu hết ảnh DICOM là ảnh thang độ xám. Với <code>DetectGrayscale</code>, bộ mã hóa ghi chúng thành tệp JPEG một thành phần, nhỏ hơn so với cùng bức ảnh được lưu dưới dạng ảnh màu.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Tạo ảnh thu nhỏ và bản xem trước">}}

<p>JPG là định dạng phổ biến cho danh sách ca chụp, báo cáo hoặc trang web, và những nơi này hiếm khi cần độ phân giải đầy đủ. <code>RenderOptions.Viewport</code> thu phóng khung hình vừa với kích thước bạn cung cấp và giữ nguyên tỷ lệ khung hình.</p>

<div class="codeblock" id="code">
 <h3>Tạo ảnh thu nhỏ JPG của ảnh DICOM - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>Khung hình 512 x 400 sẽ trở thành ảnh thu nhỏ 256 x 200. Các lớp phủ được thu phóng cùng với ảnh.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Chọn cửa sổ cho ảnh CT và MR">}}

<p>Ảnh CT hoặc MR lưu trữ nhiều mức xám hơn mức mà màn hình hoặc tệp JPG có thể hiển thị, vì vậy cửa sổ sẽ quyết định phần nào của dải giá trị được hiển thị. Theo mặc định, trình kết xuất sử dụng cửa sổ được lưu trong tệp. Thiết lập <code>RenderOptions.Window</code> để sử dụng tâm cửa sổ (window center) và độ rộng cửa sổ (window width) của riêng bạn:</p>

<div class="codeblock" id="code">
 <h3>Chuyển đổi lát cắt CT sang JPG với cửa sổ phổi - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p>Trang <a href="/medical/net/dicom-to-png/">DICOM sang PNG</a> trình bày các cửa sổ CT phổ biến, cửa sổ được lưu trong tệp và các tùy chọn lớp phủ. Các tùy chọn tương tự cũng hoạt động cho JPG.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Chuyển đổi mọi khung hình của tệp DICOM đa khung hình">}}

<p>Chuỗi ảnh siêu âm, loạt ảnh chụp mạch và các đối tượng CT, MR nâng cao chứa nhiều khung hình trong một tệp. <code>SaveImages</code> ghi một tệp JPG cho mỗi khung hình và trả về đường dẫn của các tệp:</p>

<div class="codeblock" id="code">
 <h3>Chuyển đổi tệp DICOM đa khung hình sang các tệp JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>Số thứ tự khung hình trong tên tệp bắt đầu từ 1 và được đệm thêm số 0 để các tệp sắp xếp theo đúng thứ tự khung hình. Để chuyển đổi một khung hình đơn lẻ, hãy truyền chỉ số bắt đầu từ 0 của nó: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Ghi JPG ra luồng dữ liệu">}}

<p>Một ứng dụng web không cần tệp trên ổ đĩa. <code>SaveImage</code> và <code>SaveImageAsync</code> cũng ghi ra bất kỳ luồng dữ liệu (stream) nào, ví dụ như phần thân của phản hồi HTTP hoặc một blob trên lưu trữ đám mây. Luồng dữ liệu vẫn mở sau lệnh gọi.</p>

<div class="codeblock" id="code">
 <h3>Ghi bản xem trước JPG của tệp DICOM ra luồng dữ liệu - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Nội dung bên trong tệp JPG">}}

<p>JPG là hình ảnh của khung hình để người dùng xem. Nó không phải là bản sao của dữ liệu pixel DICOM:</p>

<ul>
<li>Ảnh có 8 bit mỗi mẫu. 12 hoặc 16 bit mà ảnh CT, MR hoặc X-quang lưu trữ được rút gọn xuống còn 256 mức của cửa sổ đã chọn.</li>
<li>Nén JPEG là nén mất dữ liệu ở mọi mức chất lượng.</li>
<li>Các thuộc tính bệnh nhân và ca chụp của tệp DICOM không được ghi vào tệp JPG.</li>
<li>Bộ mã hóa JPEG chấp nhận tối đa 65500 pixel mỗi cạnh, vì vậy khung hình lớn hơn cần sử dụng viewport hoặc một định dạng khác.</li>
</ul>

<p>Sử dụng JPG cho bản xem trước, báo cáo, tài liệu giảng dạy và trang web. Khi mọi pixel của khung hình kết xuất phải giữ nguyên vẹn, hãy lưu dưới dạng <a href="/medical/net/dicom-to-png/">PNG</a>. Khi bản thân các giá trị được lưu trữ là quan trọng, hãy giữ dữ liệu ở định dạng DICOM.</p>

<p>Khi không có giấy phép, thư viện hoạt động ở chế độ đánh giá và vẽ hình mờ lên mọi ảnh. Một <a href="https://purchase.aspose.com/temporary-license">giấy phép tạm thời</a> sẽ gỡ bỏ hình mờ này để dùng thử.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Tệp JPG hay JPEG bên trong DICOM">}}

<p>"DICOM sang JPG" có hai ý nghĩa và chúng cần các lệnh gọi khác nhau:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Bạn cần</th>
<th>Kết quả</th>
<th>Lệnh gọi</th>
</tr>
</thead>
<tbody>
<tr><td>Một bức ảnh cho trình duyệt, báo cáo hoặc email</td><td>Một tệp <code>.jpg</code> không có thuộc tính DICOM</td><td><code>SaveImage</code>, trang này</td></tr>
<tr><td>Một tệp DICOM nhỏ hơn mà hệ thống PACS vẫn chấp nhận</td><td>Một tệp <code>.dcm</code> với dữ liệu pixel nén JPEG và đầy đủ thuộc tính</td><td><code>Transcode</code>, xem <a href="/medical/net/dicom-transfer-syntax-conversion/">chuyển đổi cú pháp truyền tải</a></td></tr>
</tbody>
</table>

<p><code>SaveImage</code> ghi các định dạng ảnh khác theo cách tương tự: <code>.png</code>, <code>.bmp</code> và <code>.jxl</code> (JPEG XL) được chọn thông qua phần mở rộng của đường dẫn, giống như <code>.jpg</code>.</p>

<p>Đối với chiều ngược lại, ảnh chụp hoặc bản quét JPG được lưu vào tệp DICOM, hãy xem <a href="/medical/net/jpg-to-dicom/">JPG sang DICOM</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Tài nguyên học tập" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Tài liệu" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Hướng dẫn nhà phát triển" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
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
