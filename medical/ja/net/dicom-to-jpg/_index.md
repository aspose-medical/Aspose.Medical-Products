---
title: C# .NET で DICOM を JPG に変換 | Aspose.Medical
weight: 7000
description: C# で 1 回の呼び出しで DICOM を JPG に変換します。JPEG 品質、ウィンドウ、画像サイズを設定し、マルチフレーム ファイルのすべてのフレームを変換し、他の画像ライブラリなしでファイルまたはストリームに書き込みます。
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1=".NET C# で DICOM を JPG に変換" h2="1 回の呼び出しで DICOM フレームを JPEG ファイルとして保存します。ライブラリ自体がフレームをレンダリングして JPEG をエンコードするため、プロジェクトに他の画像ライブラリは必要ありません。" logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="1 回の呼び出しで DICOM から JPG へ">}}

<p><strong>Aspose.Medical for .NET</strong> は、1 つのメソッドで DICOM 画像を JPG ファイルに変換します。<code>DicomFile.SaveImage</code> は、ビューアーが表示するのと同じようにフレームをレンダリングし、JPEG ファイル自体を書き込みます。このメソッドはバージョン 26.11 から利用可能で、変換から <code>System.Drawing</code>、SkiaSharp、ImageSharp、およびその他のすべての画像ライブラリを排除します。</p>

<div class="codeblock" id="code">
 <h3>DICOM ファイルを JPG に変換 - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>パスの拡張子によって形式が選択されます。<code>.jpg</code> と <code>.jpeg</code> は、品質 90 の JFIF ヘッダーを持つベースライン JPEG を生成し、すべてのブラウザーと画像ビューアーで読み取ることができます。パスに既存のファイルがある場合は上書きされます。</p>

<p>フレームがエンコードされる前に、レンダラーは DICOM ビューアーが行う処理を実行します:</p>

<ul>
<li>ファイルのピクセル データをデコードします: 非圧縮、JPEG、JPEG-LS、JPEG 2000、HTJ2K、JPEG XL、または RLE。</li>
<li>Modality LUT または rescale slope と intercept を適用し、次にファイルに保存されているウィンドウを適用します。</li>
<li>測光解釈 (photometric interpretation) を処理します: MONOCHROME1 および MONOCHROME2、RGB、YBR、PALETTE COLOR。</li>
<li>ファイルのオーバーレイ プレーンを描画します。</li>
</ul>

<p>これらはすべてパッケージの 1 つのアセンブリ内のマネージド C# コードであるため、同じ呼び出しが Windows、Linux、およびコンテナーで動作します。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPEG 品質を設定する">}}

<p>ファイル サイズを選択するには、設定を指定した <code>JpegImageEncoder</code> を渡します。エンコーダーが指定された場合、それが形式を決定し、パスの拡張子は自由になります。</p>

<div class="codeblock" id="code">
 <h3>選択した品質で DICOM フレームを JPG として保存 - C#</h3>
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
<th>プロパティ</th>
<th>値</th>
<th>既定値</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>1 (最小ファイル) から 100 (最高画質) まで</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>、<code>Ratio422</code>、または <code>Ratio420</code>; カラー画像に適用されます</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td><code>true</code> の場合、色のない画像は 3 コンポーネントではなく 1 コンポーネントで書き込まれます</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>ほとんどの DICOM 画像はグレースケールです。<code>DetectGrayscale</code> を使用すると、エンコーダーはそれらを 1 コンポーネントの JPEG ファイルとして書き込みます。これはカラーとして保存された同じ画像よりも小さくなります。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="サムネイルとプレビューを作成する">}}

<p>JPG は検査リスト、レポート、または Web ページの一般的な形式であり、これらの場所ではフル解像度が必要になることはほとんどありません。<code>RenderOptions.Viewport</code> は、指定したサイズ内に収まるようにフレームをスケーリングし、アスペクト比を維持します。</p>

<div class="codeblock" id="code">
 <h3>DICOM 画像の JPG サムネイルを作成 - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>512 x 400 のフレームは 256 x 200 のサムネイルになります。オーバーレイは画像と一緒にスケーリングされます。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="CT および MR 画像のウィンドウを選択する">}}

<p>CT または MR 画像は画面や JPG が表示できるよりも多くのグレー レベルを保存するため、ウィンドウによって範囲のどの部分が表示されるかが決まります。既定では、レンダラーはファイルに保存されているウィンドウを使用します。独自のウィンドウ センターとウィンドウ幅を使用するには、<code>RenderOptions.Window</code> を設定します:</p>

<div class="codeblock" id="code">
 <h3>肺野条件で CT スライスを JPG に変換 - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p><a href="/medical/net/dicom-to-png/">DICOM to PNG ページ</a>では、一般的な CT ウィンドウ、ファイルに保存されているウィンドウ、およびオーバーレイ オプションについて説明しています。同じオプションが JPG でも機能します。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="マルチフレーム DICOM ファイルのすべてのフレームを変換する">}}

<p>超音波ループ、血管造影ラン、および拡張 CT・MR オブジェクトは、1 つのファイルに多くのフレームを保持します。<code>SaveImages</code> はフレームごとに 1 つの JPG を書き込み、ファイルのパスを返します:</p>

<div class="codeblock" id="code">
 <h3>マルチフレーム DICOM ファイルを JPG ファイルに変換 - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>ファイル名のフレーム番号は 1 から始まり、ゼロでパディングされるため、ファイルはフレーム順に並びます。単一のフレームを変換するには、0 始まりのインデックスを渡します: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPG をストリームに書き込む">}}

<p>Web アプリケーションではディスク上のファイルは必要ありません。<code>SaveImage</code> と <code>SaveImageAsync</code> は、HTTP レスポンスのボディやクラウド ストレージの BLOB など、任意のストリームにも書き込みます。呼び出し後もストリームは開いたままになります。</p>

<div class="codeblock" id="code">
 <h3>DICOM ファイルの JPG プレビューをストリームに書き込む - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="JPG ファイルに含まれるもの">}}

<p>JPG は人が見るためのフレームの画像です。DICOM ピクセル データのコピーではありません:</p>

<ul>
<li>サンプルあたり 8 ビットです。CT、MR、または X 線画像が保存する 12 ビットまたは 16 ビットは、選択したウィンドウの 256 レベルに削減されます。</li>
<li>JPEG 圧縮はすべての品質設定で非可逆です。</li>
<li>DICOM ファイルの患者属性および検査属性は JPG には書き込まれません。</li>
<li>JPEG エンコーダーは各辺最大 65500 ピクセルまで受け付けるため、より大きなフレームにはビューポートまたは別の形式が必要です。</li>
</ul>

<p>プレビュー、レポート、教材、および Web ページには JPG を使用してください。レンダリングされたフレームのすべてのピクセルをそのまま維持する必要がある場合は、<a href="/medical/net/dicom-to-png/">PNG</a> を保存してください。保存された値自体が重要な場合は、データを DICOM のまま保持してください。</p>

<p>ライセンスがない場合、ライブラリは評価モードで動作し、すべての画像に透かしを描画します。<a href="https://purchase.aspose.com/temporary-license">一時ライセンス</a>を使用すると、試用期間中は透かしが削除されます。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="JPG ファイルと DICOM 内の JPEG">}}

<p>「DICOM から JPG へ」には 2 つの意味があり、異なる呼び出しが必要です:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>必要なもの</th>
<th>結果</th>
<th>呼び出し</th>
</tr>
</thead>
<tbody>
<tr><td>ブラウザー、レポート、または電子メール用の画像</td><td>DICOM 属性のない <code>.jpg</code> ファイル</td><td><code>SaveImage</code> (このページ)</td></tr>
<tr><td>PACS が引き続き受け入れるより小さな DICOM ファイル</td><td>JPEG 圧縮されたピクセル データとすべての属性を含む <code>.dcm</code> ファイル</td><td><code>Transcode</code> (<a href="/medical/net/dicom-transfer-syntax-conversion/">転送構文変換</a>を参照)</td></tr>
</tbody>
</table>

<p><code>SaveImage</code> は他の画像形式も同じ方法で書き込みます: <code>.png</code>、<code>.bmp</code>、および <code>.jxl</code> (JPEG XL) は、<code>.jpg</code> と同様にパスの拡張子によって選択されます。</p>

<p>逆の方向、つまり DICOM ファイルに保存された JPG 写真またはスキャンについては、<a href="/medical/net/jpg-to-dicom/">JPG to DICOM</a> を参照してください。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="学習リソース" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="ドキュメント" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="開発者ガイド" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="API リファレンス" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="製品サポート" tabId="support" >}}
{{< blocks/products/pf/slr-element name="無料サポート" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="有料サポート" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="ブログ" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Aspose.Medical for .NET を選ぶ理由" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="顧客リスト" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="導入事例" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
