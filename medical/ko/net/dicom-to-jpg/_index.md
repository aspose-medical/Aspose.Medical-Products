---
title: C# .NET에서 DICOM을 JPG로 변환 | Aspose.Medical
weight: 7000
description: 단 한 번의 호출로 C#에서 DICOM을 JPG로 변환합니다. 다른 이미징 라이브러리 없이 JPEG 품질, 윈도우 및 이미지 크기를 설정하고, 멀티프레임 파일의 모든 프레임을 변환하며, 파일이나 스트림에 쓸 수 있습니다.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1=".NET C#에서 DICOM을 JPG로 변환" h2="한 번의 호출로 DICOM 프레임을 JPEG 파일로 저장합니다. 라이브러리가 직접 프레임을 렌더링하고 JPEG를 인코딩하므로 프로젝트에 다른 이미징 라이브러리가 필요하지 않습니다." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="단 한 번의 호출로 DICOM을 JPG로 변환">}}

<p><strong>Aspose.Medical for .NET</strong>은 단 하나의 메서드로 DICOM 이미지를 JPG 파일로 변환합니다. <code>DicomFile.SaveImage</code>는 뷰어에 표시되는 방식 그대로 프레임을 렌더링하고 JPEG 파일을 직접 작성합니다. 이 메서드는 버전 26.11부터 사용할 수 있으며, 변환 과정에서 <code>System.Drawing</code>, SkiaSharp, ImageSharp 및 기타 모든 이미징 라이브러리를 제거합니다.</p>

<div class="codeblock" id="code">
 <h3>DICOM 파일을 JPG로 변환 - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>경로의 확장자에 따라 형식이 선택됩니다. <code>.jpg</code>와 <code>.jpeg</code>는 모든 브라우저와 이미지 뷰어에서 읽을 수 있는 품질 90의 JFIF 헤더가 포함된 베이스라인 JPEG를 생성합니다. 해당 경로에 기존 파일이 있으면 덮어씁니다.</p>

<p>프레임이 인코딩되기 전에 렌더러는 DICOM 뷰어가 수행하는 작업을 처리합니다:</p>

<ul>
<li>비압축, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL 또는 RLE 등 파일의 픽셀 데이터를 디코딩합니다.</li>
<li>Modality LUT 또는 rescale slope 및 intercept를 적용한 다음, 파일에 저장된 윈도우를 적용합니다.</li>
<li>MONOCHROME1 및 MONOCHROME2, RGB, YBR, PALETTE COLOR와 같은 photometric interpretation을 처리합니다.</li>
<li>파일의 오버레이 플레인을 그립니다.</li>
</ul>

<p>이 모든 작업은 패키지의 단일 어셈블리 내부에 있는 관리되는 C# 코드로 구현되어 있으므로 Windows, Linux 및 컨테이너에서 동일한 호출이 작동합니다.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPEG 품질 설정">}}

<p>파일 크기를 선택하려면 설정과 함께 <code>JpegImageEncoder</code>를 전달하세요. 인코더가 지정되면 인코더가 형식을 결정하므로 경로의 확장자는 자유롭게 지정할 수 있습니다.</p>

<div class="codeblock" id="code">
 <h3>선택한 품질로 DICOM 프레임을 JPG로 저장 - C#</h3>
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
<th>속성</th>
<th>값</th>
<th>기본값</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>1(가장 작은 파일)부터 100(최고 화질)까지</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code> 또는 <code>Ratio420</code>; 컬러 이미지에 적용됨</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td><code>true</code>인 경우, 색상이 없는 이미지는 3개 대신 1개의 컴포넌트로 작성됨</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>대부분의 DICOM 이미지는 그레이스케일입니다. <code>DetectGrayscale</code>을 사용하면 인코더가 이를 단일 컴포넌트 JPEG 파일로 작성하므로 컬러로 저장된 동일한 사진보다 파일 크기가 더 작아집니다.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="썸네일 및 미리보기 생성">}}

<p>JPG는 검사 목록, 리포트 또는 웹 페이지에 주로 사용되는 형식이며, 이러한 곳에서는 전체 해상도가 거의 필요하지 않습니다. <code>RenderOptions.Viewport</code>는 종횡비를 유지하면서 지정한 크기 안에 맞도록 프레임의 크기를 조정합니다.</p>

<div class="codeblock" id="code">
 <h3>DICOM 이미지의 JPG 썸네일 생성 - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>512 x 400 프레임은 256 x 200 썸네일이 됩니다. 오버레이도 이미지와 함께 크기가 조정됩니다.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="CT 및 MR 이미지의 윈도우 선택">}}

<p>CT 또는 MR 이미지는 화면이나 JPG가 표시할 수 있는 것보다 더 많은 회색조(gray level)를 저장하므로, 윈도우가 전체 범위 중 어느 부분을 표시할지 결정합니다. 기본적으로 렌더러는 파일에 저장된 윈도우를 사용합니다. 사용자 지정 window center와 window width를 사용하려면 <code>RenderOptions.Window</code>를 설정하세요:</p>

<div class="codeblock" id="code">
 <h3>lung window를 사용하여 CT 슬라이스를 JPG로 변환 - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p><a href="/medical/net/dicom-to-png/">DICOM to PNG 페이지</a>에서 일반적인 CT 윈도우, 파일에 저장된 윈도우 및 오버레이 옵션을 확인할 수 있습니다. JPG에도 동일한 옵션이 적용됩니다.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="멀티프레임 DICOM 파일의 모든 프레임 변환">}}

<p>초음파 루프, 혈관조영술(angiography) 영상 및 향상된(enhanced) CT/MR 객체는 하나의 파일에 여러 프레임을 저장합니다. <code>SaveImages</code>는 프레임당 하나의 JPG를 작성하고 파일 경로를 반환합니다:</p>

<div class="codeblock" id="code">
 <h3>멀티프레임 DICOM 파일을 JPG 파일로 변환 - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>파일 이름의 프레임 번호는 1부터 시작하며 0으로 패딩되므로 파일이 프레임 순서대로 정렬됩니다. 단일 프레임을 변환하려면 0부터 시작하는 인덱스를 전달하세요: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="스트림에 JPG 쓰기">}}

<p>웹 애플리케이션에서는 디스크에 파일이 필요하지 않습니다. <code>SaveImage</code> 및 <code>SaveImageAsync</code>는 HTTP 응답 본문이나 클라우드 스토리지의 blob 등 모든 스트림에도 쓸 수 있습니다. 호출 후에도 스트림은 열린 상태로 유지됩니다.</p>

<div class="codeblock" id="code">
 <h3>DICOM 파일의 JPG 미리보기를 스트림에 쓰기 - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="JPG 파일에 포함되는 내용">}}

<p>JPG는 사람이 볼 수 있도록 프레임을 그림으로 만든 것이며, DICOM 픽셀 데이터의 복사본이 아닙니다:</p>

<ul>
<li>샘플당 8비트를 가집니다. CT, MR 또는 X-ray 이미지가 저장하는 12비트 또는 16비트는 선택한 윈도우의 256단계로 축소됩니다.</li>
<li>JPEG 압축은 모든 품질 설정에서 손실 압축입니다.</li>
<li>DICOM 파일의 환자 및 검사 속성은 JPG에 기록되지 않습니다.</li>
<li>JPEG 인코더는 각 변당 최대 65500픽셀까지 허용하므로, 더 큰 프레임에는 뷰포트 또는 다른 형식이 필요합니다.</li>
</ul>

<p>미리보기, 리포트, 교육 자료 및 웹 페이지에는 JPG를 사용하세요. 렌더링된 프레임의 모든 픽셀을 그대로 유지해야 하는 경우에는 <a href="/medical/net/dicom-to-png/">PNG</a>로 저장하세요. 저장된 값 자체의 보존이 중요하다면 데이터를 DICOM으로 유지하세요.</p>

<p>라이선스가 없으면 라이브러리는 평가 모드로 작동하며 모든 이미지에 워터마크를 그립니다. <a href="https://purchase.aspose.com/temporary-license">임시 라이선스</a>를 사용하면 평가판 기간 동안 워터마크를 제거할 수 있습니다.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPG 파일과 DICOM 내부의 JPEG">}}

<p>"DICOM to JPG"는 두 가지 의미를 가지며, 각각 다른 호출이 필요합니다:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>필요한 작업</th>
<th>결과</th>
<th>호출</th>
</tr>
</thead>
<tbody>
<tr><td>브라우저, 리포트 또는 이메일용 사진</td><td>DICOM 속성이 없는 <code>.jpg</code> 파일</td><td><code>SaveImage</code>, 이 페이지</td></tr>
<tr><td>PACS에서 여전히 허용되는 더 작은 크기의 DICOM 파일</td><td>JPEG 압축 픽셀 데이터와 모든 속성이 포함된 <code>.dcm</code> 파일</td><td><code>Transcode</code>, <a href="/medical/net/dicom-transfer-syntax-conversion/">transfer syntax 변환</a> 참조</td></tr>
</tbody>
</table>

<p><code>SaveImage</code>는 다른 이미지 형식도 동일한 방식으로 작성합니다. <code>.jpg</code>와 마찬가지로 경로의 확장자에 따라 <code>.png</code>, <code>.bmp</code> 및 <code>.jxl</code> (JPEG XL)이 선택됩니다.</p>

<p>반대 방향인 JPG 사진이나 스캔 이미지를 DICOM 파일에 저장하는 방법은 <a href="/medical/net/jpg-to-dicom/">JPG to DICOM</a>을 참조하세요.</p>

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
