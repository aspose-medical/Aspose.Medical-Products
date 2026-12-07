---
title: Chuyển đổi DICOM sang PNG trong C# .NET | Aspose.Medical
weight: 11000
description: Chuyển đổi DICOM sang PNG trong C#. Tạo tệp PNG không mất dữ liệu từ khung hình đã kết xuất, thang độ xám hoặc màu, với cửa sổ CT tùy chỉnh, bật hoặc tắt lớp phủ, và mỗi tệp cho một khung hình của ảnh đa khung.
aliases:
  - /vi/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Chuyển đổi DICOM sang PNG trong .NET C#" h2="Lưu các khung hình DICOM dưới dạng tệp PNG không mất dữ liệu chỉ với một lệnh gọi. Khung hình thang độ xám trở thành tệp PNG thang độ xám và thư viện tự ghi tệp mà không cần bất kỳ thư viện xử lý ảnh nào khác." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="Chuyển đổi DICOM sang PNG chỉ với một lệnh gọi">}}

<p><strong>Aspose.Medical for .NET</strong> kết xuất khung hình DICOM và ghi thành tệp PNG chỉ với một phương thức, <code>DicomFile.SaveImage</code>. Bộ mã hóa PNG được tích hợp sẵn trong thư viện từ phiên bản 26.11, vì vậy quá trình chuyển đổi không cần <code>System.Drawing</code>, SkiaSharp hay ImageSharp.</p>

<div class="codeblock" id="code">
 <h3>Chuyển đổi tệp DICOM sang PNG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>PNG là định dạng không mất dữ liệu, do đó tệp lưu giữ chính xác các điểm ảnh mà trình kết xuất tạo ra: không có hiện tượng nhiễu khối quanh các cấu trúc mảnh, chữ lớp phủ sắc nét và đường biên rõ ràng phục vụ phân tích ảnh. Khung hình không có màu được ghi thành PNG thang độ xám 8-bit, còn khung hình màu, ví dụ như siêu âm Doppler màu hoặc ảnh chụp, được ghi thành PNG RGB 8-bit.</p>

<p>Trình kết xuất giải mã dữ liệu điểm ảnh của mọi cú pháp truyền tải mà thư viện hỗ trợ, áp dụng Modality LUT và cửa sổ, xử lý diễn giải quang trắc và vẽ các lớp phủ. Các phần dưới đây hướng dẫn cách kiểm soát từng bước này.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Kết xuất cửa sổ CT sang PNG">}}

<p>Cửa sổ chọn phạm vi giá trị sẽ hiển thị. Một lát cắt CT cho ra các hình ảnh rất khác nhau với cửa sổ mô mềm, phổi và xương, và <code>RenderOptions.Window</code> thiết lập cửa sổ cho từng tệp bạn lưu:</p>

<div class="codeblock" id="code">
 <h3>Lưu một lát cắt CT dưới dạng PNG với ba cửa sổ - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>Các thiết lập cửa sổ mà phần mềm chẩn đoán hình ảnh thường cung cấp cho CT:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Mô</th>
<th>Tâm cửa sổ</th>
<th>Độ rộng cửa sổ</th>
</tr>
</thead>
<tbody>
<tr><td>Mô mềm</td><td>40</td><td>400</td></tr>
<tr><td>Phổi</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>Xương</td><td>400</td><td>1800</td></tr>
<tr><td>Não</td><td>40</td><td>80</td></tr>
<tr><td>Gan</td><td>60</td><td>150</td></tr>
<tr><td>Trung thất</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>Cửa sổ được áp dụng sau Modality LUT, vì vậy tâm và độ rộng tính theo đơn vị của thuộc tính Window Center trong tệp. Đối số thứ ba của <code>VoiWindow</code> chọn hàm của chuẩn DICOM: <code>VoiLutFunction.Linear</code> (mặc định), <code>LinearExact</code> hoặc <code>Sigmoid</code>. Cửa sổ chỉ thay đổi ảnh thang độ xám.</p>

<p>Một tệp có thể lưu trữ nhiều cửa sổ riêng của nó. <code>WindowIndex</code> chọn một trong số đó theo vị trí:</p>

<div class="codeblock" id="code">
 <h3>Sử dụng cửa sổ thứ hai được lưu trong tệp DICOM - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>Quá trình kết xuất sẽ ném ra <code>MedicalApiException</code> khi tệp không lưu cửa sổ nào tại chỉ mục đó. Nếu không có các tùy chọn này, trình kết xuất sẽ sử dụng VOI LUT hoặc cửa sổ đầu tiên của tệp. Khi tệp không lưu cả hai, ảnh có nhiều hơn 8 bit lưu trữ sẽ được kết xuất từ giá trị nhỏ nhất đến lớn nhất của khung hình.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Hiện hoặc ẩn lớp phủ DICOM">}}

<p>Các mặt phẳng lớp phủ chứa chú thích, phép đo và vùng quan tâm. Trình kết xuất mặc định vẽ chúng bằng màu trắng. Bạn có thể ẩn chúng để phân tích ảnh, hoặc chọn một màu nổi bật trên ảnh:</p>

<div class="codeblock" id="code">
 <h3>Chuyển đổi DICOM sang PNG có và không có lớp phủ - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Chuyển đổi tệp DICOM đa khung sang các tệp PNG">}}

<p><code>SaveImages</code> ghi một tệp PNG cho mỗi khung hình. Phiên bản bất đồng bộ nhận một mã thông báo hủy (cancellation token), điều mà một chuỗi ảnh dài hoặc một dịch vụ cần đến:</p>

<div class="codeblock" id="code">
 <h3>Lưu mọi khung hình của tệp DICOM dưới dạng PNG - C#</h3>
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

<p>Các tệp được ghi từng khung hình một. Để chuyển đổi một khung hình duy nhất, hãy gọi <code>SaveImage</code> với chỉ mục bắt đầu từ 0: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Mức độ nén PNG và loại màu">}}

<p>Truyền một <code>PngImageEncoder</code> để thay đổi cách ghi tệp PNG. Các điểm ảnh giống nhau ở mọi mức độ nén; chỉ có kích thước tệp và thời gian xử lý là khác nhau.</p>

<div class="codeblock" id="code">
 <h3>Lưu khung hình DICOM dưới dạng PNG với các thiết lập bộ mã hóa - C#</h3>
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

<p>Giữ <code>DetectGrayscale</code> ở giá trị mặc định <code>true</code> để nhận các tệp PNG một kênh cho khung hình thang độ xám. Đặt thành <code>false</code> khi bước tiếp theo trong quy trình của bạn yêu cầu đầu vào RGB cho mọi tệp.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Kết xuất một lần, lưu ở nhiều định dạng">}}

<p><code>SaveImage</code> kết xuất khung hình ở mỗi lần gọi. Khi cần một khung hình ở nhiều định dạng, hãy kết xuất một lần bằng <code>RenderImage</code> và lưu ảnh bao nhiêu lần tùy thích:</p>

<div class="codeblock" id="code">
 <h3>Lưu một khung hình đã kết xuất dưới dạng PNG, JPG và JPEG XL - C#</h3>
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

<p>Cùng lệnh gọi đó cũng ghi được các tệp <code>.bmp</code>. Ảnh đã kết xuất cũng cho phép truy cập trực tiếp vào các điểm ảnh thông qua <code>CopyPixelsTo</code> và <code>AccessPixelRows</code>, dành cho các trường hợp mã của bạn tự xử lý trên chúng.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Nội dung bên trong tệp PNG">}}

<p>Tệp PNG là bản sao không mất dữ liệu của khung hình đã kết xuất, tức là hình ảnh mà trình xem hiển thị với cửa sổ đã chọn. Tệp có 8 bit trên mỗi mẫu. Ảnh CT, MR hoặc X-quang lưu trữ 12 hoặc 16 bit, và các giá trị nằm ngoài cửa sổ sẽ không có trong PNG. Tệp cũng không chứa thuộc tính bệnh nhân hay nghiên cứu và không có độ trong suốt.</p>

<p>Vì lý do này, PNG phù hợp cho báo cáo, ấn phẩm, tài liệu giảng dạy, trang web và đầu vào cho các công cụ phân tích ảnh hoạt động trên ảnh 8-bit. Khi cần chính các giá trị được lưu trữ, ví dụ để đo theo đơn vị Hounsfield, hãy giữ dữ liệu ở định dạng DICOM. Trang <a href="/medical/net/dicom-transfer-syntax-conversion/">chuyển đổi cú pháp truyền tải</a> hướng dẫn cách làm nhỏ tệp DICOM mà không mất một bit nào.</p>

<p>Khi không có giấy phép, thư viện hoạt động ở chế độ đánh giá và vẽ hình mờ lên mọi hình ảnh. Một <a href="https://purchase.aspose.com/temporary-license">giấy phép tạm thời</a> sẽ loại bỏ hình mờ này để dùng thử.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG hay JPG cho ảnh DICOM">}}

<table class="table table-bordered">
<thead>
<tr>
<th>Câu hỏi</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>Khung hình đã kết xuất có được giữ nguyên từng điểm ảnh không?</td><td>Có, PNG không mất dữ liệu</td><td>Không, JPEG mất dữ liệu ở mọi mức chất lượng</td></tr>
<tr><td>Kích thước tệp lớn cỡ nào?</td><td>Lớn hơn</td><td>Nhỏ hơn, và bạn có thể chọn chất lượng</td></tr>
<tr><td>Khung hình thang độ xám có được lưu với một kênh không?</td><td>Có</td><td>Có</td></tr>
<tr><td>Định dạng này phù hợp ở đâu?</td><td>Báo cáo, ấn phẩm, phân tích ảnh, lớp phủ có chữ mảnh</td><td>Ảnh thu nhỏ, bản xem trước, trang web</td></tr>
</tbody>
</table>

<p>Cả hai định dạng đều xuất phát từ cùng một trình kết xuất, vì vậy các tùy chọn cửa sổ, lớp phủ và khung nhìn trên trang này đều hoạt động cho cả hai. Trang <a href="/medical/net/dicom-to-jpg/">DICOM sang JPG</a> trình bày về các thiết lập chất lượng JPEG, ảnh thu nhỏ và ghi vào luồng.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Tài nguyên học tập" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Tài liệu" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Hướng dẫn nhà phát triển" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="Tài liệu tham khảo API" href="https://reference.aspose.com/medical/net/" >}}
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
