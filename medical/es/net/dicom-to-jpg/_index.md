---
title: Convertir DICOM a JPG en C# .NET | Aspose.Medical
weight: 7000
description: Convierta DICOM a JPG en C# con una sola llamada. Configure la calidad JPEG, la ventana y el tamaño de la imagen, convierta cada fotograma de un archivo multifotograma y escriba en un archivo o un flujo sin ninguna otra biblioteca de imágenes.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Convertir DICOM a JPG en .NET C#" h2="Guarde un fotograma DICOM como archivo JPEG en una sola llamada. La biblioteca renderiza el fotograma y codifica el JPEG por sí misma, por lo que el proyecto no necesita ninguna otra biblioteca de imágenes." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM a JPG en una sola llamada">}}

<p><strong>Aspose.Medical for .NET</strong> convierte una imagen DICOM a un archivo JPG con un solo método. <code>DicomFile.SaveImage</code> renderiza el fotograma tal como lo muestra un visor y escribe el archivo JPEG por sí mismo. El método está disponible desde la versión 26.11 y elimina <code>System.Drawing</code>, SkiaSharp, ImageSharp y cualquier otra biblioteca de imágenes de la conversión.</p>

<div class="codeblock" id="code">
 <h3>Convertir un archivo DICOM a JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>La extensión de la ruta selecciona el formato. <code>.jpg</code> y <code>.jpeg</code> generan un JPEG base con encabezado JFIF a calidad 90, que cualquier navegador y visor de imágenes puede leer. Si ya existe un archivo en la ruta, se sobrescribe.</p>

<p>Antes de codificar el fotograma, el renderizador realiza el trabajo que hace un visor DICOM:</p>

<ul>
<li>Decodifica los datos de píxeles del archivo: sin comprimir, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL o RLE.</li>
<li>Aplica la Modality LUT o la pendiente e intersección de reescalado, y luego la ventana almacenada en el archivo.</li>
<li>Gestiona la interpretación fotométrica: MONOCHROME1 y MONOCHROME2, RGB, YBR y PALETTE COLOR.</li>
<li>Dibuja los planos de superposición del archivo.</li>
</ul>

<p>Todo esto es código C# administrado dentro del único ensamblado del paquete, por lo que la misma llamada funciona en Windows, en Linux y en un contenedor.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Configurar la calidad JPEG">}}

<p>Para elegir el tamaño del archivo, pase un <code>JpegImageEncoder</code> con su configuración. Cuando se proporciona un codificador, este decide el formato y la extensión de la ruta es libre.</p>

<div class="codeblock" id="code">
 <h3>Guardar un fotograma DICOM como JPG con una calidad elegida - C#</h3>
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
<th>Propiedad</th>
<th>Valores</th>
<th>Valor predeterminado</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>De 1 (archivo más pequeño) a 100 (mejor imagen)</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code> o <code>Ratio420</code>; se aplica a imágenes en color</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>Cuando es <code>true</code>, una imagen sin color se escribe con un componente en lugar de tres</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>La mayoría de las imágenes DICOM están en escala de grises. Con <code>DetectGrayscale</code>, el codificador las escribe como archivos JPEG de un componente, que son más pequeños que la misma imagen almacenada en color.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Crear miniaturas y vistas previas">}}

<p>Un JPG es el formato habitual para una lista de estudios, un informe o una página web, y estos lugares rara vez necesitan la resolución completa. <code>RenderOptions.Viewport</code> escala el fotograma para que quepa dentro del tamaño que indique y mantiene su relación de aspecto.</p>

<div class="codeblock" id="code">
 <h3>Crear una miniatura JPG de una imagen DICOM - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>Un fotograma de 512 x 400 se convierte en una miniatura de 256 x 200. Las superposiciones se escalan junto con la imagen.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Elegir la ventana para imágenes CT y MR">}}

<p>Una imagen CT o MR almacena más niveles de gris de los que una pantalla o un JPG pueden mostrar, por lo que la ventana decide qué parte del rango se vuelve visible. De forma predeterminada, el renderizador utiliza la ventana almacenada en el archivo. Configure <code>RenderOptions.Window</code> para usar su propio centro de ventana y ancho de ventana:</p>

<div class="codeblock" id="code">
 <h3>Convertir un corte CT a JPG con una ventana pulmonar - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p>La <a href="/medical/net/dicom-to-png/">página de DICOM a PNG</a> muestra las ventanas CT comunes, las ventanas almacenadas en el archivo y las opciones de superposición. Las mismas opciones funcionan para JPG.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Convertir cada fotograma de un archivo DICOM multifotograma">}}

<p>Los bucles de ultrasonido, las series de angiografía y los objetos CT y MR mejorados contienen muchos fotogramas en un solo archivo. <code>SaveImages</code> escribe un JPG por fotograma y devuelve las rutas de los archivos:</p>

<div class="codeblock" id="code">
 <h3>Convertir un archivo DICOM multifotograma a archivos JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>El número de fotograma en el nombre del archivo comienza en 1 y se rellena con ceros, por lo que los archivos se ordenan por orden de fotograma. Para convertir un solo fotograma, pase su índice basado en cero: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Escribir el JPG en un flujo">}}

<p>Una aplicación web no necesita un archivo en disco. <code>SaveImage</code> y <code>SaveImageAsync</code> también escriben en cualquier flujo, por ejemplo el cuerpo de una respuesta HTTP o un blob en almacenamiento en la nube. El flujo permanece abierto después de la llamada.</p>

<div class="codeblock" id="code">
 <h3>Escribir una vista previa JPG de un archivo DICOM en un flujo - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Qué contiene el archivo JPG">}}

<p>El JPG es una imagen del fotograma para que las personas la vean. No es una copia de los datos de píxeles DICOM:</p>

<ul>
<li>Tiene 8 bits por muestra. Los 12 o 16 bits que almacena una imagen CT, MR o de rayos X se reducen a los 256 niveles de la ventana elegida.</li>
<li>La compresión JPEG es con pérdida en cualquier configuración de calidad.</li>
<li>Los atributos del paciente y del estudio del archivo DICOM no se escriben en el JPG.</li>
<li>El codificador JPEG acepta como máximo 65500 píxeles por cada lado, por lo que un fotograma más grande necesita un viewport u otro formato.</li>
</ul>

<p>Use JPG para vistas previas, informes, material didáctico y páginas web. Cuando cada píxel del fotograma renderizado deba permanecer tal como está, guarde un <a href="/medical/net/dicom-to-png/">PNG</a>. Cuando los valores almacenados en sí mismos importen, mantenga los datos en DICOM.</p>

<p>Sin una licencia, la biblioteca funciona en modo de evaluación y dibuja una marca de agua en cada imagen. Una <a href="https://purchase.aspose.com/temporary-license">licencia temporal</a> la elimina para una prueba.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Archivo JPG o JPEG dentro de DICOM">}}

<p>"DICOM a JPG" tiene dos significados y requieren llamadas diferentes:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Necesita</th>
<th>Resultado</th>
<th>Llamada</th>
</tr>
</thead>
<tbody>
<tr><td>Una imagen para un navegador, un informe o un correo electrónico</td><td>Un archivo <code>.jpg</code> sin atributos DICOM</td><td><code>SaveImage</code>, esta página</td></tr>
<tr><td>Un archivo DICOM más pequeño que un PACS siga aceptando</td><td>Un archivo <code>.dcm</code> con datos de píxeles comprimidos en JPEG y todos los atributos</td><td><code>Transcode</code>, consulte <a href="/medical/net/dicom-transfer-syntax-conversion/">conversión de sintaxis de transferencia</a></td></tr>
</tbody>
</table>

<p><code>SaveImage</code> escribe otros formatos de imagen de la misma manera: <code>.png</code>, <code>.bmp</code> y <code>.jxl</code> (JPEG XL) se seleccionan mediante la extensión de la ruta, al igual que <code>.jpg</code>.</p>

<p>Para la dirección opuesta, una foto o escaneo JPG almacenado en un archivo DICOM, consulte <a href="/medical/net/jpg-to-dicom/">JPG a DICOM</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Recursos de aprendizaje" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Documentación" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Guía del desarrollador" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="Referencias de la API" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Soporte del producto" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Soporte gratuito" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Soporte de pago" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blog" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="¿Por qué Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Lista de clientes" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Casos de éxito" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
