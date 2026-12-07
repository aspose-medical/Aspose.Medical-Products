---
title: C# .NET에서 JPG를 DICOM으로 변환 | Aspose.Medical
weight: 8000
description: C#에서 JPG를 DICOM으로 변환합니다. 재압축 없이 JPEG 사진이나 스캔 이미지를 DICOM Secondary Capture 파일에 저장하고 환자 및 검사(Study) 속성을 추가합니다.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1=".NET C#에서 JPG를 DICOM으로 변환" h2="JPG 사진이나 스캔 이미지를 DICOM Secondary Capture 파일에 담습니다. JPEG 데이터가 그대로 파일에 저장되므로 화질 손실이 없고 파일 크기도 작게 유지됩니다." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="재압축 없는 JPG에서 DICOM 변환">}}

<p><strong>Aspose.Medical for .NET</strong>은 다른 이미지 처리 라이브러리 없이도 C#에서 JPG 파일로부터 DICOM 파일을 생성합니다. DICOM은 JPEG 압축 픽셀 데이터를 저장할 수 있으므로 JPG 파일의 바이트가 변경 없이 그대로 DICOM 파일의 픽셀 데이터가 됩니다. 이미지를 다시 디코딩하고 인코딩하지 않으므로 뷰어에서 JPG와 동일한 픽셀이 표시되며, DICOM 파일 크기는 JPG보다 약 1킬로바이트 정도만 커집니다.</p>

<p>JPG 파일은 이미지만 담고 있습니다. 반면 DICOM 파일은 해당 이미지가 무엇이며 어떻게 저장되는지에 대한 정보도 함께 포함합니다. 이 예제에서는 스캐너에서 생성되지 않은 이미지(피부나 상처 사진, 내시경 스냅샷, 스캔된 필름 및 문서 등)를 위한 DICOM 객체인 Secondary Capture 이미지를 생성합니다.</p>

<div class="codeblock" id="code">
 <h3>JPG 파일을 DICOM으로 변환 - C#</h3>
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

<p>이미지를 설명하는 속성은 JPG 파일과 일치해야 합니다. 이미지에 맞게 속성을 설정하세요:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>속성</th>
<th>컬러 JPG</th>
<th>그레이스케일 JPG</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>픽셀 단위의 이미지 크기</td><td>픽셀 단위의 이미지 크기</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code> 또는 크로마 서브샘플링 없이 저장된 JPG의 경우 <code>YbrFull</code></td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>설정 안 함</td></tr>
</tbody>
</table>

<p>일부 DICOM 수신기는 비압축 픽셀 데이터만 허용합니다. <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code>은 파일의 비압축 복사본을 반환하며, <a href="/medical/net/dicom-transfer-syntax-conversion/">전송 구문(Transfer Syntax) 변환</a> 페이지에서 다른 형식들을 확인할 수 있습니다.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="환자 및 검사(Study) 속성 추가">}}

<p>PACS는 환자 및 검사 속성을 기준으로 이미지를 분류합니다. 파일을 저장하기 전에 데이터셋에 이러한 속성을 추가하세요:</p>

<div class="codeblock" id="code">
 <h3>환자 및 검사 속성 추가 - C#</h3>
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

<p>텍스트 값보다 먼저 <code>SpecificCharacterSet</code>을 설정하세요. 이를 설정하지 않으면 파일은 기본 DICOM 문자 집합을 사용하며, ASCII 이외의 문자는 물음표로 저장됩니다. 날짜는 DICOM 형식인 <code>yyyyMMdd</code>를, 시간은 <code>HHmmss</code> 형식을 사용합니다.</p>

<p>이미지가 이미 존재하는 검사에 속하는 경우 해당 검사의 Study Instance UID와 환자 속성을 지정하세요. 그러면 PACS가 동일한 검사 내의 새 시리즈(Series)로 이미지를 표시합니다.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPG 파일에 대해 알아야 할 사항">}}

<ul>
<li><strong>Baseline JPEG만 지원됩니다.</strong> JPEG Baseline 전송 구문은 카메라, 스마트폰, 스캐너가 생성하는 샘플당 8비트인 Baseline JPEG를 저장합니다. 이 예제는 파일을 검사하지 않으므로, 웹사이트에서 흔히 사용되는 Progressive JPEG나 CMYK JPEG는 먼저 Baseline JPEG로 저장하세요.</li>
<li><strong>방향(Orientation).</strong> 스마트폰이나 카메라는 이미지를 옆으로 회전된 상태로 저장하고 회전 정보를 Exif 데이터에 기록할 수 있습니다. DICOM 뷰어는 Exif를 읽지 않으므로 이러한 이미지를 회전된 상태로 표시합니다. 변환하기 전에 이미지를 회전시키세요.</li>
<li><strong>Exif 데이터가 파일에 유지됩니다.</strong> JPEG 스트림은 날짜, 기기 정보, 때로는 GPS 위치 정보가 포함된 Exif 블록과 함께 전체가 저장됩니다. <a href="/medical/net/anonymization/">DICOM 익명화</a>는 DICOM 속성만 변경하고 이 블록은 건드리지 않으므로, 파일을 익명화해야 하는 경우 먼저 JPG에서 Exif 데이터를 제거하세요.</li>
<li><strong>이미지는 손실 압축 상태를 유지합니다.</strong> 어떤 전송 구문을 사용하더라도 JPG를 DICOM에 저장한다고 해서 JPEG 압축 과정에서 손실된 디테일이 복원되지는 않습니다.</li>
</ul>

<p>결과를 확인하려면 <code>DicomFile.Open</code>으로 파일을 열고 <a href="/medical/net/dicom-to-png/">DICOM을 PNG로 변환</a> 페이지에 표시된 대로 렌더링하세요. PACS에 저장하려면 C-STORE(<a href="/medical/net/dicom-networking/">DICOM 네트워킹</a>) 또는 STOW-RS(<a href="/medical/net/dicomweb-client/">DICOMweb 클라이언트</a>)를 사용하여 전송하세요.</p>

<p>라이선스가 없으면 라이브러리는 평가판 모드로 작동합니다. 이 모드에서는 환자 이름, 환자 ID 및 장비 속성을 라이선스 메시지로 대체하며 트랜스코딩을 사용할 수 없습니다. <a href="https://purchase.aspose.com/temporary-license">임시 라이선스</a>를 사용하면 평가 기간 동안 이러한 제한이 해제됩니다.</p>

<p>반대 방향인 DICOM 이미지를 JPG 사진으로 변환하는 방법은 <a href="/medical/net/dicom-to-jpg/">DICOM을 JPG로 변환</a>을 참조하세요.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="학습 리소스" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="문서" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="개발자 가이드" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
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
