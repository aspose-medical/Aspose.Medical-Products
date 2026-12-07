---
title: C# .NET で DICOM を PNG に変換 | Aspose.Medical
weight: 11000
description: C# で DICOM を PNG に変換します。独自の CT ウィンドウ、オーバーレイのオン/オフ、マルチフレーム画像のフレームごとのファイル出力に対応し、レンダリングされたフレームのロスレス PNG ファイルをグレースケールまたはカラーで生成します。
aliases:
  - /ja/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1=".NET C# で DICOM を PNG に変換" h2="1 回の呼び出しで DICOM フレームをロスレス PNG ファイルとして保存します。グレースケールフレームはグレースケール PNG になり、他の画像処理ライブラリを使用せずにファイルが書き出されます。" logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="1 回の呼び出しで DICOM を PNG に変換">}}

<p><strong>Aspose.Medical for .NET</strong> は、<code>DicomFile.SaveImage</code> メソッド 1 つで DICOM フレームをレンダリングし、PNG ファイルとして書き出します。PNG エンコーダーはバージョン 26.11 以降ライブラリに組み込まれているため、変換に <code>System.Drawing</code>、SkiaSharp、ImageSharp は不要です。</p>

<div class="codeblock" id="code">
 <h3>DICOM ファイルを PNG に変換 - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>PNG はロスレス形式であるため、レンダラーが生成したピクセルをそのまま保持します。微細な構造の周囲にブロックノイズが発生せず、オーバーレイのテキストも鮮明で、画像解析に適したクリアなエッジが得られます。カラー情報のないフレームは 8 ビットグレースケール PNG として、カラードップラー超音波や写真などのカラーフレームは 8 ビット RGB PNG として書き出されます。</p>

<p>レンダラーはライブラリがサポートする任意の転送構文のピクセルデータをデコードし、Modality LUT とウィンドウを適用し、光度解釈（Photometric Interpretation）を処理してオーバーレイを描画します。以下のセクションでは、これらの各ステップを制御する方法を説明します。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="CT ウィンドウを PNG にレンダリング">}}

<p>ウィンドウは可視化する値の範囲を選択します。1 つの CT スライスでも、軟部組織、肺野、骨のウィンドウによってまったく異なる画像になります。<code>RenderOptions.Window</code> を使用すると、保存するファイルごとにウィンドウを設定できます：</p>

<div class="codeblock" id="code">
 <h3>1 つの CT スライスを 3 つのウィンドウで PNG として保存 - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>放射線科ソフトウェアで CT に一般的に使用されるウィンドウ設定：</p>

<table class="table table-bordered">
<thead>
<tr>
<th>組織</th>
<th>Window Center</th>
<th>Window Width</th>
</tr>
</thead>
<tbody>
<tr><td>軟部組織</td><td>40</td><td>400</td></tr>
<tr><td>肺野</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>骨</td><td>400</td><td>1800</td></tr>
<tr><td>脳</td><td>40</td><td>80</td></tr>
<tr><td>肝臓</td><td>60</td><td>150</td></tr>
<tr><td>縦隔</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>ウィンドウは Modality LUT の後に適用されるため、センターと幅はファイルの Window Center 属性の単位になります。<code>VoiWindow</code> の 3 番目の引数では、DICOM 標準の関数である <code>VoiLutFunction.Linear</code>（デフォルト）、<code>LinearExact</code>、または <code>Sigmoid</code> を選択します。ウィンドウはグレースケール画像のみを変更します。</p>

<p>ファイル自体に複数のウィンドウが保存されている場合があります。<code>WindowIndex</code> を使用すると、位置を指定してそのうちの 1 つを選択できます：</p>

<div class="codeblock" id="code">
 <h3>DICOM ファイルに保存された 2 番目のウィンドウを使用 - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>指定したインデックスにウィンドウが保存されていない場合、レンダリングは <code>MedicalApiException</code> をスローします。これらのオプションを指定しない場合、レンダラーは VOI LUT またはファイルの最初のウィンドウを使用します。どちらも保存されていない場合、格納ビット数が 8 を超える画像はフレームの最小値から最大値まででレンダリングされます。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="DICOM オーバーレイの表示と非表示">}}

<p>オーバーレイプレーンには注釈、計測値、関心領域（ROI）が含まれます。レンダラーはデフォルトでこれらを白で描画します。画像解析のために非表示にしたり、画像上で目立つ色を選択したりできます：</p>

<div class="codeblock" id="code">
 <h3>オーバーレイあり／なしで DICOM を PNG に変換 - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="マルチフレーム DICOM ファイルを PNG ファイルに変換">}}

<p><code>SaveImages</code> はフレームごとに 1 つの PNG を書き出します。非同期バージョンではキャンセルトークンを受け取るため、長いシリーズやサービス処理に適しています：</p>

<div class="codeblock" id="code">
 <h3>DICOM ファイルのすべてのフレームを PNG として保存 - C#</h3>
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

<p>ファイルは 1 フレームずつ書き出されます。単一のフレームを変換するには、0 始まりのインデックスを指定して <code>SaveImage</code> を呼び出します：<code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG 圧縮レベルとカラータイプ">}}

<p><code>PngImageEncoder</code> を渡して PNG の書き出し方法を変更します。どの圧縮レベルでもピクセルは同じであり、ファイルサイズと処理時間のみが異なります。</p>

<div class="codeblock" id="code">
 <h3>エンコーダー設定を指定して DICOM フレームを PNG として保存 - C#</h3>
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

<p>グレースケールフレームに対して 1 チャンネルの PNG ファイルを取得するには、<code>DetectGrayscale</code> をデフォルトの <code>true</code> のままにします。パイプラインの次のステップですべてのファイルに RGB 入力が必要な場合は <code>false</code> に設定してください。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="1 回のレンダリングで複数の形式に保存">}}

<p><code>SaveImage</code> は呼び出しのたびにフレームをレンダリングします。1 つのフレームを複数の形式で保存する必要がある場合は、<code>RenderImage</code> で 1 回だけレンダリングし、必要な回数だけ画像を保存します：</p>

<div class="codeblock" id="code">
 <h3>1 つのレンダリング済みフレームを PNG、JPG、JPEG XL として保存 - C#</h3>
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

<p>同じ呼び出しで <code>.bmp</code> ファイルも書き出せます。また、レンダリングされた画像は <code>CopyPixelsTo</code> および <code>AccessPixelRows</code> を通じてピクセルに直接アクセスできるため、独自のコードで処理する場合にも便利です。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG ファイルに含まれる情報">}}

<p>PNG はレンダリングされたフレーム（選択したウィンドウでビューアに表示される画像）のロスレスコピーです。サンプルあたり 8 ビットで構成されます。CT、MR、X 線画像は 12 ビットまたは 16 ビットを保持しているため、ウィンドウ外の値は PNG には含まれません。また、ファイルには患者属性や検査属性、透過情報は含まれません。</p>

<p>このため、PNG はレポート、論文、教育用ファイル、Web ページ、および 8 ビット画像を扱う画像解析の入力に適しています。Hounsfield 単位での計測など、保存された値そのものが必要な場合は、データを DICOM のまま保持してください。<a href="/medical/net/dicom-transfer-syntax-conversion/">転送構文変換ページ</a>では、1 ビットも失わずに DICOM ファイルを小さくする方法を紹介しています。</p>

<p>ライセンスがない場合、ライブラリは評価モードで動作し、すべての画像に透かしが描画されます。<a href="https://purchase.aspose.com/temporary-license">一時ライセンス</a>を取得すると、試用期間中の透かしを解除できます。</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="DICOM 画像における PNG と JPG の比較">}}

<table class="table table-bordered">
<thead>
<tr>
<th>質問</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>レンダリングされたフレームはピクセル単位で保持されますか？</td><td>はい、PNG はロスレスです</td><td>いいえ、JPEG はどの品質でも非可逆です</td></tr>
<tr><td>ファイルサイズはどのくらいですか？</td><td>大きめ</td><td>小さめ（品質を選択可能）</td></tr>
<tr><td>グレースケールフレームは 1 チャンネルで保存されますか？</td><td>はい</td><td>はい</td></tr>
<tr><td>どのような用途に適していますか？</td><td>レポート、論文、画像解析、細かい文字を含むオーバーレイ</td><td>サムネイル、プレビュー、Web ページ</td></tr>
</tbody>
</table>

<p>どちらの形式も同じレンダラーから出力されるため、このページで紹介したウィンドウ、オーバーレイ、ビューポートのオプションは両方で機能します。JPEG の品質設定、サムネイル、ストリームへの書き出しについては、<a href="/medical/net/dicom-to-jpg/">DICOM から JPG への変換ページ</a>をご覧ください。</p>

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
{{< blocks/products/pf/slr-element name="有償サポート" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="ブログ" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Aspose.Medical for .NET が選ばれる理由" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="導入企業一覧" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="導入事例" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
