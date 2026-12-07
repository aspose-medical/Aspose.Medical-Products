---
title: Converter DICOM para PNG em C# .NET | Aspose.Medical
weight: 11000
description: Converta DICOM para PNG em C#. Arquivos PNG sem perdas do quadro renderizado, em escala de cinza ou colorido, com sua própria janela de TC, sobreposições ativadas ou desativadas e um arquivo por quadro de uma imagem multiquadro.
aliases:
  - /pt/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Converter DICOM para PNG em .NET C#" h2="Salve quadros DICOM como arquivos PNG sem perdas em uma única chamada. Um quadro em escala de cinza se torna um PNG em escala de cinza, e a biblioteca grava o arquivo sem nenhuma outra biblioteca de imagens." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM para PNG em uma única chamada">}}

<p><strong>Aspose.Medical for .NET</strong> renderiza um quadro DICOM e o grava como um arquivo PNG com um único método, <code>DicomFile.SaveImage</code>. O codificador PNG faz parte da biblioteca desde a versão 26.11, portanto a conversão não precisa de <code>System.Drawing</code>, SkiaSharp ou ImageSharp.</p>

<div class="codeblock" id="code">
 <h3>Converter um arquivo DICOM para PNG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>O PNG é sem perdas, portanto o arquivo mantém exatamente os pixels produzidos pelo renderizador: sem artefatos de bloco ao redor de estruturas finas, texto de sobreposição nítido e bordas limpas para análise de imagem. Um quadro sem cor é gravado como um PNG em escala de cinza de 8 bits, e um quadro colorido, por exemplo um ultrassom Doppler colorido ou uma fotografia, como um PNG RGB de 8 bits.</p>

<p>O renderizador decodifica os dados de pixel de qualquer transfer syntax suportada pela biblioteca, aplica a Modality LUT e a janela, trata a interpretação fotométrica e desenha as sobreposições. As seções abaixo mostram como controlar cada uma dessas etapas.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Renderizar janelas de TC para PNG">}}

<p>A janela seleciona o intervalo de valores que se torna visível. Um único corte de TC gera imagens muito diferentes com uma janela de tecidos moles, de pulmão e de osso, e <code>RenderOptions.Window</code> define a janela para cada arquivo que você salva:</p>

<div class="codeblock" id="code">
 <h3>Salvar um corte de TC como PNG com três janelas - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>Configurações de janela que softwares de radiologia comumente oferecem para TC:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Tecido</th>
<th>Window Center</th>
<th>Window Width</th>
</tr>
</thead>
<tbody>
<tr><td>Tecidos moles</td><td>40</td><td>400</td></tr>
<tr><td>Pulmão</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>Osso</td><td>400</td><td>1800</td></tr>
<tr><td>Cérebro</td><td>40</td><td>80</td></tr>
<tr><td>Fígado</td><td>60</td><td>150</td></tr>
<tr><td>Mediastino</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>A janela é aplicada após a Modality LUT, portanto o centro e a largura estão nas unidades do atributo Window Center do arquivo. Um terceiro argumento de <code>VoiWindow</code> seleciona a função do padrão DICOM: <code>VoiLutFunction.Linear</code> (o padrão), <code>LinearExact</code> ou <code>Sigmoid</code>. A janela altera apenas imagens em escala de cinza.</p>

<p>Um arquivo pode armazenar várias janelas próprias. <code>WindowIndex</code> seleciona uma delas pela sua posição:</p>

<div class="codeblock" id="code">
 <h3>Usar a segunda janela armazenada no arquivo DICOM - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>A renderização lança <code>MedicalApiException</code> quando o arquivo não armazena nenhuma janela nesse índice. Sem essas opções, o renderizador usa a VOI LUT ou a primeira janela do arquivo. Quando o arquivo não armazena nenhuma das duas, uma imagem com mais de 8 bits armazenados é renderizada do menor ao maior valor do quadro.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Mostrar ou ocultar sobreposições DICOM">}}

<p>Os planos de sobreposição contêm anotações, medições e regiões de interesse. O renderizador os desenha em branco por padrão. Oculte-os para análise de imagem ou escolha uma cor que se destaque na imagem:</p>

<div class="codeblock" id="code">
 <h3>Converter DICOM para PNG com e sem sobreposições - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Converter um arquivo DICOM multiquadro para arquivos PNG">}}

<p><code>SaveImages</code> grava um PNG por quadro. A versão assíncrona recebe um token de cancelamento, necessário para uma série longa ou um serviço:</p>

<div class="codeblock" id="code">
 <h3>Salvar cada quadro de um arquivo DICOM como PNG - C#</h3>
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

<p>Os arquivos são gravados um quadro por vez. Para converter um único quadro, chame <code>SaveImage</code> com seu índice baseado em zero: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Nível de compressão PNG e tipo de cor">}}

<p>Passe um <code>PngImageEncoder</code> para alterar como o PNG é gravado. Os pixels são os mesmos em todos os níveis de compressão; apenas o tamanho do arquivo e o tempo diferem.</p>

<div class="codeblock" id="code">
 <h3>Salvar um quadro DICOM como PNG com configurações do codificador - C#</h3>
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

<p>Deixe <code>DetectGrayscale</code> no padrão <code>true</code> para obter arquivos PNG de um canal para quadros em escala de cinza. Defina como <code>false</code> quando a próxima etapa do seu pipeline esperar entrada RGB para todos os arquivos.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Renderizar uma vez, salvar em vários formatos">}}

<p><code>SaveImage</code> renderiza o quadro a cada chamada. Quando um quadro é necessário em vários formatos, renderize-o uma vez com <code>RenderImage</code> e salve a imagem quantas vezes precisar:</p>

<div class="codeblock" id="code">
 <h3>Salvar um quadro renderizado como PNG, JPG e JPEG XL - C#</h3>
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

<p>A mesma chamada grava arquivos <code>.bmp</code>. A imagem renderizada também dá acesso direto aos seus pixels por meio de <code>CopyPixelsTo</code> e <code>AccessPixelRows</code>, para os casos em que seu próprio código trabalha neles.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="O que o arquivo PNG contém">}}

<p>O PNG é uma cópia sem perdas do quadro renderizado, que é a imagem que um visualizador mostra com a janela escolhida. Ele tem 8 bits por amostra. Uma imagem de TC, RM ou raio-X armazena 12 ou 16 bits, e os valores fora da janela não estão no PNG. O arquivo também não possui atributos de paciente ou estudo e não possui transparência.</p>

<p>Por esse motivo, um PNG é adequado para laudos, publicações, arquivos de ensino, páginas web e entrada de análise de imagem que trabalha com imagens de 8 bits. Quando os valores armazenados em si são necessários, por exemplo para medições em unidades Hounsfield, mantenha os dados em DICOM. A <a href="/medical/net/dicom-transfer-syntax-conversion/">página de conversão de transfer syntax</a> mostra como tornar um arquivo DICOM menor sem perder um único bit.</p>

<p>Sem uma licença, a biblioteca funciona em modo de avaliação e desenha uma marca d'água em cada imagem. Uma <a href="https://purchase.aspose.com/temporary-license">licença temporária</a> a remove para um teste.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG ou JPG para imagens DICOM">}}

<table class="table table-bordered">
<thead>
<tr>
<th>Pergunta</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>O quadro renderizado é mantido pixel por pixel?</td><td>Sim, PNG é sem perdas</td><td>Não, JPEG tem perdas em qualquer qualidade</td></tr>
<tr><td>Qual é o tamanho do arquivo?</td><td>Maior</td><td>Menor, e você escolhe a qualidade</td></tr>
<tr><td>Um quadro em escala de cinza é armazenado com um canal?</td><td>Sim</td><td>Sim</td></tr>
<tr><td>Onde ele se encaixa?</td><td>Laudos, publicações, análise de imagem, sobreposições com texto fino</td><td>Miniaturas, pré-visualizações, páginas web</td></tr>
</tbody>
</table>

<p>Ambos os formatos vêm do mesmo renderizador, portanto as opções de janela, sobreposição e viewport nesta página funcionam para ambos. A <a href="/medical/net/dicom-to-jpg/">página de DICOM para JPG</a> aborda as configurações de qualidade JPEG, miniaturas e gravação em um stream.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Recursos de aprendizagem" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Documentação" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Guia do desenvolvedor" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="Referências da API" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Suporte ao produto" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Suporte gratuito" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Suporte pago" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blog" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Por que Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Lista de clientes" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Histórias de sucesso" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
