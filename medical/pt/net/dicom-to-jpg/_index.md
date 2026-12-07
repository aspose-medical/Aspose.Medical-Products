---
title: Converter DICOM para JPG em C# .NET | Aspose.Medical
weight: 7000
description: Converta DICOM para JPG em C# com uma única chamada. Defina a qualidade JPEG, a janela e o tamanho da imagem, converta todos os quadros de um arquivo multiquadro e grave em um arquivo ou stream sem nenhuma outra biblioteca de imagens.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Converter DICOM para JPG em .NET C#" h2="Salve um quadro DICOM como um arquivo JPEG em uma única chamada. A biblioteca renderiza o quadro e codifica o JPEG por conta própria, para que o projeto não precise de nenhuma outra biblioteca de imagens." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM para JPG em uma única chamada">}}

<p><strong>Aspose.Medical for .NET</strong> converte uma imagem DICOM em um arquivo JPG com um único método. <code>DicomFile.SaveImage</code> renderiza o quadro da forma como um visualizador o exibe e grava o arquivo JPEG por conta própria. O método está disponível desde a versão 26.11 e remove <code>System.Drawing</code>, SkiaSharp, ImageSharp e qualquer outra biblioteca de imagens da conversão.</p>

<div class="codeblock" id="code">
 <h3>Converter um arquivo DICOM para JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>A extensão do caminho seleciona o formato. <code>.jpg</code> e <code>.jpeg</code> geram um JPEG baseline com um cabeçalho JFIF na qualidade 90, que todo navegador e visualizador de imagens lê. Um arquivo existente no caminho é sobrescrito.</p>

<p>Antes que o quadro seja codificado, o renderizador faz o trabalho que um visualizador DICOM realiza:</p>

<ul>
<li>Ele decodifica os dados de pixel do arquivo: não compactado, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL ou RLE.</li>
<li>Ele aplica a Modality LUT ou o rescale slope e intercept e, em seguida, a janela armazenada no arquivo.</li>
<li>Ele trata a interpretação fotométrica: MONOCHROME1 e MONOCHROME2, RGB, YBR e PALETTE COLOR.</li>
<li>Ele desenha os planos de sobreposição (overlay planes) do arquivo.</li>
</ul>

<p>Tudo isso é código C# gerenciado dentro do único assembly do pacote, portanto a mesma chamada funciona no Windows, no Linux e em um contêiner.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Definir a qualidade JPEG">}}

<p>Para escolher o tamanho do arquivo, passe um <code>JpegImageEncoder</code> com suas configurações. Quando um codificador é fornecido, ele decide o formato e a extensão do caminho é livre.</p>

<div class="codeblock" id="code">
 <h3>Salvar um quadro DICOM como JPG com uma qualidade escolhida - C#</h3>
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
<th>Propriedade</th>
<th>Valores</th>
<th>Padrão</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>De 1 (menor arquivo) a 100 (melhor imagem)</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code> ou <code>Ratio420</code>; aplica-se a imagens coloridas</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>Quando <code>true</code>, uma imagem sem cor é gravada com um componente em vez de três</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>A maioria das imagens DICOM está em escala de cinza. Com <code>DetectGrayscale</code>, o codificador as grava como arquivos JPEG de um componente, que são menores do que a mesma imagem armazenada em cores.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Criar miniaturas e visualizações">}}

<p>O JPG é o formato usual para uma lista de estudos, um laudo ou uma página da web, e esses locais raramente precisam da resolução total. <code>RenderOptions.Viewport</code> dimensiona o quadro para caber dentro do tamanho fornecido e mantém sua proporção.</p>

<div class="codeblock" id="code">
 <h3>Criar uma miniatura JPG de uma imagem DICOM - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>Um quadro de 512 x 400 torna-se uma miniatura de 256 x 200. As sobreposições são dimensionadas junto com a imagem.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Escolher a janela para imagens de CT e MR">}}

<p>Uma imagem de CT ou MR armazena mais níveis de cinza do que uma tela ou um JPG pode exibir, portanto a janela decide qual parte do intervalo se torna visível. Por padrão, o renderizador usa a janela armazenada no arquivo. Defina <code>RenderOptions.Window</code> para usar seu próprio window center e window width:</p>

<div class="codeblock" id="code">
 <h3>Converter uma fatia de CT para JPG com janela pulmonar - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p>A <a href="/medical/net/dicom-to-png/">página DICOM para PNG</a> mostra as janelas comuns de CT, as janelas armazenadas no arquivo e as opções de sobreposição. As mesmas opções funcionam para JPG.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Converter todos os quadros de um arquivo DICOM multiquadro">}}

<p>Loops de ultrassom, sequências de angiografia e objetos aprimorados de CT e MR contêm muitos quadros em um único arquivo. <code>SaveImages</code> grava um JPG por quadro e retorna os caminhos dos arquivos:</p>

<div class="codeblock" id="code">
 <h3>Converter um arquivo DICOM multiquadro para arquivos JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>O número do quadro no nome do arquivo começa em 1 e é preenchido com zeros, para que os arquivos sejam ordenados na ordem dos quadros. Para converter um único quadro, passe seu índice baseado em zero: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Gravar o JPG em um Stream">}}

<p>Uma aplicação web não precisa de um arquivo em disco. <code>SaveImage</code> e <code>SaveImageAsync</code> também gravam em qualquer stream, por exemplo, o corpo de uma resposta HTTP ou um blob no armazenamento em nuvem. O stream permanece aberto após a chamada.</p>

<div class="codeblock" id="code">
 <h3>Gravar uma visualização JPG de um arquivo DICOM em um stream - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="O que o arquivo JPG contém">}}

<p>O JPG é uma imagem do quadro para visualização humana. Não é uma cópia dos dados de pixel DICOM:</p>

<ul>
<li>Ele possui 8 bits por amostra. Os 12 ou 16 bits que uma imagem de CT, MR ou raio-X armazena são reduzidos para os 256 níveis da janela escolhida.</li>
<li>A compactação JPEG tem perdas (lossy) em qualquer configuração de qualidade.</li>
<li>Os atributos de paciente e estudo do arquivo DICOM não são gravados no JPG.</li>
<li>O codificador JPEG aceita no máximo 65500 pixels em cada lado, portanto um quadro maior precisa de um viewport ou de outro formato.</li>
</ul>

<p>Use JPG para visualizações, laudos, material didático e páginas da web. Quando cada pixel do quadro renderizado precisar permanecer como está, salve um <a href="/medical/net/dicom-to-png/">PNG</a>. Quando os valores armazenados em si forem importantes, mantenha os dados em DICOM.</p>

<p>Sem uma licença, a biblioteca funciona em modo de avaliação e desenha uma marca d'água em cada imagem. Uma <a href="https://purchase.aspose.com/temporary-license">licença temporária</a> a remove para um período de teste.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Arquivo JPG ou JPEG dentro do DICOM">}}

<p>"DICOM para JPG" tem dois significados e eles exigem chamadas diferentes:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Você precisa de</th>
<th>Resultado</th>
<th>Chamada</th>
</tr>
</thead>
<tbody>
<tr><td>Uma imagem para um navegador, um laudo ou um e-mail</td><td>Um arquivo <code>.jpg</code> sem atributos DICOM</td><td><code>SaveImage</code>, esta página</td></tr>
<tr><td>Um arquivo DICOM menor que um PACS ainda aceite</td><td>Um arquivo <code>.dcm</code> com dados de pixel compactados em JPEG e todos os atributos</td><td><code>Transcode</code>, consulte <a href="/medical/net/dicom-transfer-syntax-conversion/">conversão de sintaxe de transferência</a></td></tr>
</tbody>
</table>

<p><code>SaveImage</code> grava outros formatos de imagem da mesma maneira: <code>.png</code>, <code>.bmp</code> e <code>.jxl</code> (JPEG XL) são selecionados pela extensão do caminho, assim como <code>.jpg</code>.</p>

<p>Para a direção oposta, uma foto ou digitalização JPG armazenada em um arquivo DICOM, consulte <a href="/medical/net/jpg-to-dicom/">JPG para DICOM</a>.</p>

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
