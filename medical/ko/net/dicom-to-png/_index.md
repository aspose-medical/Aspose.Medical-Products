---
title: C# .NET에서 DICOM을 PNG로 변환 | Aspose.Medical
weight: 11000
description: C#에서 DICOM을 PNG로 변환합니다. 사용자 지정 CT 윈도우, 오버레이 켜기/끄기, 멀티프레임 이미지의 프레임별 개별 파일 저장을 통해 렌더링된 프레임의 그레이스케일 또는 컬러 무손실 PNG 파일을 생성합니다.
aliases:
  - /ko/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1=".NET C#에서 DICOM을 PNG로 변환" h2="단 한 번의 호출로 DICOM 프레임을 무손실 PNG 파일로 저장합니다. 그레이스케일 프레임은 그레이스케일 PNG로 변환되며, 다른 이미징 라이브러리 없이도 라이브러리 자체에서 파일을 기록합니다." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="단 한 번의 호출로 DICOM을 PNG로 변환">}}

<p><strong>Aspose.Medical for .NET</strong>은 <code>DicomFile.SaveImage</code> 메서드 하나로 DICOM 프레임을 렌더링하고 PNG 파일로 저장합니다. PNG 인코더는 버전 26.11부터 라이브러리에 내장되어 있으므로 변환에 <code>System.Drawing</code>, SkiaSharp 또는 ImageSharp가 필요하지 않습니다.</p>

<div class="codeblock" id="code">
 <h3>DICOM 파일을 PNG로 변환 - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>PNG는 무손실 포맷이므로 렌더러가 생성한 픽셀을 그대로 보존합니다. 미세 구조 주변의 블록 아티팩트 없이 선명한 오버레이 텍스트와 깔끔한 경계선을 유지하여 이미지 분석에 적합합니다. 컬러가 없는 프레임은 8비트 그레이스케일 PNG로, 컬러 도플러 초음파나 사진과 같은 컬러 프레임은 8비트 RGB PNG로 저장됩니다.</p>

<p>렌더러는 라이브러리가 지원하는 모든 transfer syntax의 픽셀 데이터를 디코딩하고, Modality LUT와 윈도우를 적용하며, photometric interpretation을 처리하고 오버레이를 그립니다. 아래 섹션에서는 각 단계를 제어하는 방법을 설명합니다.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="CT 윈도우를 PNG로 렌더링">}}

<p>윈도우는 표시할 값의 범위를 선택합니다. 하나의 CT 슬라이스도 연조직(soft tissue), 폐(lung), 뼈(bone) 윈도우에 따라 전혀 다른 영상을 보여주며, <code>RenderOptions.Window</code>를 사용하여 저장할 각 파일의 윈도우를 설정할 수 있습니다:</p>

<div class="codeblock" id="code">
 <h3>세 가지 윈도우로 하나의 CT 슬라이스를 PNG로 저장 - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>영상의학 소프트웨어에서 CT용으로 일반적으로 제공하는 윈도우 설정:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>조직</th>
<th>Window Center</th>
<th>Window Width</th>
</tr>
</thead>
<tbody>
<tr><td>연조직(Soft tissue)</td><td>40</td><td>400</td></tr>
<tr><td>폐(Lung)</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>뼈(Bone)</td><td>400</td><td>1800</td></tr>
<tr><td>뇌(Brain)</td><td>40</td><td>80</td></tr>
<tr><td>간(Liver)</td><td>60</td><td>150</td></tr>
<tr><td>종격동(Mediastinum)</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>윈도우는 Modality LUT 이후에 적용되므로 center와 width는 파일의 Window Center 속성 단위를 따릅니다. <code>VoiWindow</code>의 세 번째 인수는 DICOM 표준의 함수를 선택합니다: <code>VoiLutFunction.Linear</code>(기본값), <code>LinearExact</code> 또는 <code>Sigmoid</code>. 윈도우는 그레이스케일 이미지에만 적용됩니다.</p>

<p>파일에는 자체적으로 여러 윈도우가 저장되어 있을 수 있습니다. <code>WindowIndex</code>는 위치 인덱스를 통해 그중 하나를 선택합니다:</p>

<div class="codeblock" id="code">
 <h3>DICOM 파일에 저장된 두 번째 윈도우 사용 - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>파일의 해당 인덱스에 저장된 윈도우가 없으면 렌더링 시 <code>MedicalApiException</code>이 발생합니다. 이러한 옵션이 없으면 렌더러는 VOI LUT 또는 파일의 첫 번째 윈도우를 사용합니다. 파일에 둘 다 저장되어 있지 않고 저장된 비트가 8비트를 초과하는 이미지는 프레임의 최솟값부터 최댓값까지 범위로 렌더링됩니다.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="DICOM 오버레이 표시 또는 숨기기">}}

<p>오버레이 평면(Overlay plane)에는 주석, 측정값 및 관심 영역(ROI)이 포함됩니다. 렌더러는 기본적으로 이를 흰색으로 그립니다. 이미지 분석을 위해 오버레이를 숨기거나 이미지에서 돋보이는 색상을 선택할 수 있습니다:</p>

<div class="codeblock" id="code">
 <h3>오버레이 포함 및 제외하여 DICOM을 PNG로 변환 - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="멀티프레임 DICOM 파일을 PNG 파일들로 변환">}}

<p><code>SaveImages</code>는 프레임당 하나의 PNG를 저장합니다. 비동기 버전은 긴 시리즈나 서비스에 필요한 cancellation token을 받습니다:</p>

<div class="codeblock" id="code">
 <h3>DICOM 파일의 모든 프레임을 PNG로 저장 - C#</h3>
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

<p>파일은 한 번에 한 프레임씩 기록됩니다. 단일 프레임을 변환하려면 0부터 시작하는 인덱스와 함께 <code>SaveImage</code>를 호출하세요: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG 압축 수준 및 색상 유형">}}

<p>PNG 저장 방식을 변경하려면 <code>PngImageEncoder</code>를 전달하세요. 모든 압축 수준에서 픽셀 데이터는 동일하며, 파일 크기와 소요 시간만 달라집니다.</p>

<div class="codeblock" id="code">
 <h3>인코더 설정으로 DICOM 프레임을 PNG로 저장 - C#</h3>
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

<p>그레이스케일 프레임에 대해 1채널 PNG 파일을 얻으려면 <code>DetectGrayscale</code>을 기본값인 <code>true</code>로 유지하세요. 파이프라인의 다음 단계에서 모든 파일에 대해 RGB 입력을 예상하는 경우 <code>false</code>로 설정하세요.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="한 번 렌더링하여 여러 포맷으로 저장">}}

<p><code>SaveImage</code>는 호출할 때마다 프레임을 렌더링합니다. 하나의 프레임을 여러 포맷으로 저장해야 하는 경우 <code>RenderImage</code>로 한 번만 렌더링한 다음 필요한 만큼 이미지를 저장하세요:</p>

<div class="codeblock" id="code">
 <h3>렌더링된 프레임 하나를 PNG, JPG 및 JPEG XL로 저장 - C#</h3>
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

<p>동일한 호출로 <code>.bmp</code> 파일도 저장할 수 있습니다. 또한 렌더링된 이미지는 사용자 코드에서 직접 픽셀을 처리해야 하는 경우를 위해 <code>CopyPixelsTo</code> 및 <code>AccessPixelRows</code>를 통한 직접 픽셀 접근을 제공합니다.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG 파일에 포함되는 내용">}}

<p>PNG는 선택한 윈도우로 뷰어가 표시하는 이미지인 렌더링된 프레임의 무손실 복사본입니다. 샘플당 8비트를 가집니다. CT, MR 또는 X-ray 이미지는 12비트 또는 16비트를 저장하며, 윈도우 범위 밖의 값은 PNG에 포함되지 않습니다. 또한 파일에는 환자나 검사(study) 속성이 없으며 투명도도 포함되지 않습니다.</p>

<p>이러한 이유로 PNG는 보고서, 출판물, 교육용 파일, 웹 페이지 및 8비트 영상에서 작동하는 이미지 분석 입력에 적합합니다. Hounsfield 단위 측정 등과 같이 저장된 값 자체가 필요한 경우에는 데이터를 DICOM 형식으로 유지하세요. <a href="/medical/net/dicom-transfer-syntax-conversion/">transfer syntax 변환 페이지</a>에서 단 하나의 비트도 손실 없이 DICOM 파일 크기를 줄이는 방법을 확인할 수 있습니다.</p>

<p>라이선스가 없으면 라이브러리는 평가 모드로 작동하며 모든 이미지에 워터마크를 표시합니다. <a href="https://purchase.aspose.com/temporary-license">임시 라이선스</a>를 사용하면 평가 기간 동안 워터마크를 제거할 수 있습니다.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="DICOM 이미지용 PNG vs JPG">}}

<table class="table table-bordered">
<thead>
<tr>
<th>질문</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>렌더링된 프레임이 픽셀 단위로 그대로 유지됩니까?</td><td>예, PNG는 무손실입니다</td><td>아니요, JPEG은 모든 화질 설정에서 손실 압축입니다</td></tr>
<tr><td>파일 크기는 어떻습니까?</td><td>더 큽니다</td><td>더 작으며 화질을 선택할 수 있습니다</td></tr>
<tr><td>그레이스케일 프레임이 1채널로 저장됩니까?</td><td>예</td><td>예</td></tr>
<tr><td>어디에 적합합니까?</td><td>보고서, 출판물, 이미지 분석, 미세한 텍스트가 포함된 오버레이</td><td>썸네일, 미리보기, 웹 페이지</td></tr>
</tbody>
</table>

<p>두 포맷 모두 동일한 렌더러에서 생성되므로 이 페이지의 윈도우, 오버레이 및 뷰포트 옵션이 두 포맷 모두에 적용됩니다. <a href="/medical/net/dicom-to-jpg/">DICOM to JPG 페이지</a>에서는 JPEG 화질 설정, 썸네일 및 스트림 쓰기를 다룹니다.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="학습 리소스" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="문서" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="개발자 가이드" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="API 참조" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="제품 지원" tabId="support" >}}
{{< blocks/products/pf/slr-element name="무료 지원" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="유료 지원" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="블로그" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="왜 Aspose.Medical for .NET인가요?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="고객 목록" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="성공 사례" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
