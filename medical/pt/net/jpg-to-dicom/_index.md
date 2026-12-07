---
title: Converter JPG para DICOM em C# .NET | Aspose.Medical
weight: 8000
description: Converta JPG para DICOM em C#. Armazene uma foto ou digitalização JPEG em um arquivo DICOM Secondary Capture sem recompressão e adicione os atributos do paciente e do estudo.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Converter JPG para DICOM em .NET C#" h2="Coloque uma foto ou digitalização JPG em um arquivo DICOM Secondary Capture. Os dados JPEG vão para o arquivo como estão, para que a imagem não perca nada e o arquivo permaneça pequeno." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="JPG para DICOM sem recompressão">}}

<p><strong>Aspose.Medical for .NET</strong> cria um arquivo DICOM a partir de um arquivo JPG em C# sem qualquer outra biblioteca de imagem. O DICOM pode conter dados de pixel comprimidos em JPEG, portanto os bytes do arquivo JPG tornam-se os dados de pixel do arquivo DICOM sem alterações. A imagem não é decodificada e codificada novamente: um visualizador mostra os mesmos pixels do JPG, e o arquivo DICOM fica cerca de um kilobyte maior que o JPG.</p>

<p>Um arquivo JPG contém apenas uma imagem. Um arquivo DICOM também diz o que é a imagem e como ela é armazenada. O exemplo cria uma imagem Secondary Capture, o objeto DICOM para imagens que não vêm de um scanner: fotos da pele ou de uma ferida, capturas de endoscopia, filmes e documentos digitalizados.</p>

<div class="codeblock" id="code">
 <h3>Converter um arquivo JPG para DICOM - C#</h3>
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

<p>Os atributos que descrevem a imagem devem corresponder ao arquivo JPG. Defina-os para a sua imagem:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Propriedade</th>
<th>JPG colorido</th>
<th>JPG em escala de cinza</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>O tamanho da imagem em pixels</td><td>O tamanho da imagem em pixels</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code>, ou <code>YbrFull</code> quando o JPG foi salvo sem subamostragem de croma</td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>Não definido</td></tr>
</tbody>
</table>

<p>Alguns receptores DICOM aceitam apenas dados de pixel não comprimidos. <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> retorna uma cópia não comprimida do arquivo, e a página <a href="/medical/net/dicom-transfer-syntax-conversion/">conversão de sintaxe de transferência</a> mostra os outros formatos.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Adicionar os atributos do paciente e do estudo">}}

<p>Um PACS arquiva uma imagem pelos seus atributos de paciente e estudo. Adicione-os ao conjunto de dados antes de salvar o arquivo:</p>

<div class="codeblock" id="code">
 <h3>Adicionar os atributos do paciente e do estudo - C#</h3>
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

<p>Defina <code>SpecificCharacterSet</code> antes dos valores de texto. Sem ele, o arquivo usa o conjunto de caracteres padrão do DICOM, e letras fora do padrão ASCII são salvas como pontos de interrogação. As datas usam o formato DICOM <code>yyyyMMdd</code> e os horários o formato <code>HHmmss</code>.</p>

<p>Quando a imagem pertence a um estudo que já existe, forneça o Study Instance UID e os atributos do paciente desse estudo. O PACS então mostra a imagem no mesmo estudo como uma nova série.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="O que saber sobre arquivos JPG">}}

<ul>
<li><strong>Apenas Baseline JPEG.</strong> A sintaxe de transferência JPEG Baseline armazena JPEG baseline com 8 bits por amostra, o tipo que câmeras, celulares e scanners gravam. O exemplo não verifica o arquivo, portanto salve primeiro um JPEG progressivo, comum em sites, ou um JPEG CMYK como JPEG baseline.</li>
<li><strong>Orientação.</strong> Um celular ou câmera pode armazenar a imagem girada de lado e registrar a rotação nos dados Exif. Visualizadores DICOM não leem Exif, então mostram essa imagem girada. Gire a imagem antes de convertê-la.</li>
<li><strong>Os dados Exif permanecem no arquivo.</strong> O fluxo JPEG é armazenado inteiro, com seu bloco Exif: a data, o dispositivo e, às vezes, a posição GPS. A <a href="/medical/net/anonymization/">anonimização DICOM</a> altera atributos DICOM e não toca nesse bloco, portanto remova-o do JPG primeiro quando o arquivo precisar ser anônimo.</li>
<li><strong>A imagem permanece com perdas.</strong> Armazenar um JPG em DICOM não recupera os detalhes que a compressão JPEG removeu, em nenhuma sintaxe de transferência.</li>
</ul>

<p>Para verificar o resultado, abra o arquivo com <code>DicomFile.Open</code> e renderize-o conforme mostrado na página <a href="/medical/net/dicom-to-png/">DICOM para PNG</a>. Para armazená-lo em um PACS, envie-o com C-STORE (<a href="/medical/net/dicom-networking/">rede DICOM</a>) ou com STOW-RS (<a href="/medical/net/dicomweb-client/">cliente DICOMweb</a>).</p>

<p>Sem uma licença, a biblioteca funciona em modo de avaliação: ela substitui o nome do paciente, o ID do paciente e os atributos do equipamento por uma mensagem de licença, e a transcodificação não fica disponível. Uma <a href="https://purchase.aspose.com/temporary-license">licença temporária</a> remove esses limites para um teste.</p>

<p>Para a direção oposta, uma imagem JPG de uma imagem DICOM, consulte <a href="/medical/net/dicom-to-jpg/">DICOM para JPG</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Recursos de aprendizagem" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Documentação" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Guia do desenvolvedor" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
{{< blocks/products/pf/slr-element name="Referências da API" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Suporte ao produto" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Suporte gratuito" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Suporte pago" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blog" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Por que escolher Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Lista de clientes" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Histórias de sucesso" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
