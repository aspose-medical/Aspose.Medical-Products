---
title: C# .NET で JPG を DICOM に変換 | Aspose.Medical
weight: 8000
description: C# で JPG を DICOM に変換します。JPEG 写真やスキャン画像を再圧縮せずに DICOM Secondary Capture ファイルに格納し、患者属性および検査属性を追加します。
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1=".NET C# で JPG を DICOM に変換" h2="JPG 写真やスキャン画像を DICOM Secondary Capture ファイルに格納します。JPEG データはそのままファイルに書き込まれるため、画質が劣化せず、ファイルサイズも小さく保たれます。" logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="再圧縮なしの JPG から DICOM への変換">}}

<p><strong>Aspose.Medical for .NET</strong> は、他の画像処理ライブラリを使用せずに C# で JPG ファイルから DICOM ファイルを作成します。DICOM は JPEG 圧縮されたピクセルデータを保持できるため、JPG ファイルのバイトデータがそのまま DICOM ファイルのピクセルデータになります。画像はデコードおよび再エンコードされないため、ビューアーでは JPG と同じピクセルが表示され、DICOM ファイルのサイズは JPG より約 1 KB 大きくなるだけです。</p>

<p>JPG ファイルには画像のみが含まれます。DICOM ファイルには、その画像が何であるか、およびどのように保存されているかという情報も含まれます。この例では、皮膚や創傷の写真、内視鏡のスナップショット、スキャンされたフィルムや文書など、スキャナーから直接取得されたものではない画像向けの DICOM オブジェクトである Secondary Capture 画像を構築します。</p>

<div class="codeblock" id="code">
 <h3>JPG ファイルを DICOM に変換 - C#</h3>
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

<p>画像を説明する属性は JPG ファイルと一致している必要があります。画像に合わせて次のように設定してください:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>プロパティ</th>
<th>カラー JPG</th>
<th>グレースケール JPG</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>画像のピクセル単位のサイズ</td><td>画像のピクセル単位のサイズ</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code>、またはクロマサブサンプリングなしで保存された JPG の場合は <code>YbrFull</code></td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>未設定</td></tr>
</tbody>
</table>

<p>一部の DICOM 受信機は非圧縮のピクセルデータのみを受け付けます。<code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> はファイルの非圧縮コピーを返します。その他の形式については、<a href="/medical/net/dicom-transfer-syntax-conversion/">転送構文の変換</a>ページを参照してください。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="患者属性と検査属性の追加">}}

<p>PACS は患者属性と検査属性によって画像を管理します。ファイルを保存する前に、これらをデータセットに追加してください:</p>

<div class="codeblock" id="code">
 <h3>患者属性と検査属性を追加 - C#</h3>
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

<p>テキスト値の前には <code>SpecificCharacterSet</code> を設定してください。設定しない場合、ファイルはデフォルトの DICOM 文字セットを使用し、ASCII 以外の文字は疑問符（?）として保存されます。日付は DICOM 形式の <code>yyyyMMdd</code>、時刻は <code>HHmmss</code> を使用します。</p>

<p>画像が既存の検査に属している場合は、その検査の Study Instance UID と患者属性を指定してください。これにより、PACS はその画像を同じ検査内の新しいシリーズとして表示します。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPG ファイルに関する注意点">}}

<ul>
<li><strong>Baseline JPEG のみ対応。</strong> JPEG Baseline 転送構文は、カメラ、スマートフォン、スキャナーが書き出すサンプルあたり 8 ビットのベースライン JPEG を保持します。この例ではファイルのチェックを行わないため、Web サイトで一般的なプログレッシブ JPEG や CMYK JPEG は、あらかじめベースライン JPEG として保存してください。</li>
<li><strong>画像の向き。</strong> スマートフォンやカメラは画像を横向きに保存し、回転情報を Exif データに記録することがあります。DICOM ビューアーは Exif を読み取らないため、そのような画像は回転した状態で表示されます。変換前に画像を回転させておいてください。</li>
<li><strong>Exif データはファイル内に残ります。</strong> JPEG ストリームは、日付、デバイス、場合によっては GPS 位置情報を含む Exif ブロックごとそのまま保存されます。<a href="/medical/net/anonymization/">DICOM 匿名化</a>は DICOM 属性を変更するだけでこのブロックには触れないため、ファイルを匿名化する必要がある場合は、あらかじめ JPG から削除してください。</li>
<li><strong>非可逆圧縮のままとなります。</strong> どの転送構文を使用しても、JPG を DICOM に格納することで JPEG 圧縮によって失われたディテールが復元されることはありません。</li>
</ul>

<p>結果を確認するには、<code>DicomFile.Open</code> でファイルを開き、<a href="/medical/net/dicom-to-png/">DICOM から PNG</a> ページの手順に従ってレンダリングしてください。PACS に保存するには、C-STORE（<a href="/medical/net/dicom-networking/">DICOM ネットワーキング</a>）または STOW-RS（<a href="/medical/net/dicomweb-client/">DICOMweb クライアント</a>）で送信します。</p>

<p>ライセンスがない場合、ライブラリは評価モードで動作します。患者名、患者 ID、および機器属性がライセンスメッセージに置き換えられ、トランスコードは利用できません。<a href="https://purchase.aspose.com/temporary-license">一時ライセンス</a>を取得すると、試用期間中これらの制限が解除されます。</p>

<p>逆方向（DICOM 画像から JPG 画像への変換）については、<a href="/medical/net/dicom-to-jpg/">DICOM から JPG</a> を参照してください。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="学習リソース" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="ドキュメント" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="開発者ガイド" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
{{< blocks/products/pf/slr-element name="API リファレンス" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="製品サポート" tabId="support" >}}
{{< blocks/products/pf/slr-element name="無料サポート" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="有償サポート" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="ブログ" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Aspose.Medical for .NET を選ぶ理由" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="導入企業一覧" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="導入事例" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
