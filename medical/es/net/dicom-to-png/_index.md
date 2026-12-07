---
title: Convertir DICOM a PNG en C# .NET | Aspose.Medical
weight: 11000
description: Convierta DICOM a PNG en C#. Archivos PNG sin pérdida del fotograma renderizado, en escala de grises o color, con su propia ventana de CT, superposiciones activadas o desactivadas, y un archivo por fotograma de una imagen multifotograma.
aliases:
  - /es/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Convertir DICOM a PNG en .NET C#" h2="Guarde fotogramas DICOM como archivos PNG sin pérdida en una sola llamada. Un fotograma en escala de grises se convierte en un PNG en escala de grises, y la biblioteca escribe el archivo sin ninguna otra biblioteca de imágenes." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM a PNG en una sola llamada">}}

<p><strong>Aspose.Medical for .NET</strong> renderiza un fotograma DICOM y lo escribe como un archivo PNG con un solo método, <code>DicomFile.SaveImage</code>. El codificador PNG forma parte de la biblioteca desde la versión 26.11, por lo que la conversión no necesita <code>System.Drawing</code>, SkiaSharp ni ImageSharp.</p>

<div class="codeblock" id="code">
 <h3>Convertir un archivo DICOM a PNG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>PNG es un formato sin pérdida, por lo que el archivo conserva exactamente los píxeles que produjo el renderizador: sin artefactos de bloque alrededor de estructuras finas, texto de superposición nítido y bordes limpios para el análisis de imágenes. Un fotograma sin color se escribe como un PNG en escala de grises de 8 bits, y un fotograma en color, por ejemplo una ecografía Doppler en color o una fotografía, como un PNG RGB de 8 bits.</p>

<p>El renderizador decodifica los datos de píxeles de cualquier transfer syntax compatible con la biblioteca, aplica la Modality LUT y la ventana, gestiona la interpretación fotométrica y dibuja las superposiciones. Las secciones siguientes muestran cómo controlar cada uno de estos pasos.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Renderizar ventanas de CT a PNG">}}

<p>La ventana selecciona el rango de valores que se vuelve visible. Un corte de CT ofrece imágenes muy diferentes con una ventana de tejido blando, pulmón o hueso, y <code>RenderOptions.Window</code> establece la ventana para cada archivo que guarde:</p>

<div class="codeblock" id="code">
 <h3>Guardar un corte de CT como PNG con tres ventanas - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>Configuraciones de ventana que el software de radiología suele ofrecer para CT:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Tejido</th>
<th>Window Center</th>
<th>Window Width</th>
</tr>
</thead>
<tbody>
<tr><td>Tejido blando</td><td>40</td><td>400</td></tr>
<tr><td>Pulmón</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>Hueso</td><td>400</td><td>1800</td></tr>
<tr><td>Cerebro</td><td>40</td><td>80</td></tr>
<tr><td>Hígado</td><td>60</td><td>150</td></tr>
<tr><td>Mediastino</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>La ventana se aplica después de la Modality LUT, por lo que el centro y el ancho están en las unidades del atributo Window Center del archivo. Un tercer argumento de <code>VoiWindow</code> selecciona la función del estándar DICOM: <code>VoiLutFunction.Linear</code> (predeterminado), <code>LinearExact</code> o <code>Sigmoid</code>. La ventana solo modifica imágenes en escala de grises.</p>

<p>Un archivo puede almacenar varias ventanas propias. <code>WindowIndex</code> selecciona una de ellas por su posición:</p>

<div class="codeblock" id="code">
 <h3>Usar la segunda ventana almacenada en el archivo DICOM - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>El renderizado lanza <code>MedicalApiException</code> cuando el archivo no almacena ninguna ventana en ese índice. Sin estas opciones, el renderizador utiliza la VOI LUT o la primera ventana del archivo. Cuando el archivo no almacena ninguna de las dos, una imagen con más de 8 bits almacenados se renderiza desde el valor más pequeño hasta el más grande del fotograma.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Mostrar u ocultar superposiciones DICOM">}}

<p>Los planos de superposición contienen anotaciones, mediciones y regiones de interés. El renderizador los dibuja en blanco de forma predeterminada. Ocúltelos para el análisis de imágenes o elija un color que destaque sobre la imagen:</p>

<div class="codeblock" id="code">
 <h3>Convertir DICOM a PNG con y sin superposiciones - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Convertir un archivo DICOM multifotograma a archivos PNG">}}

<p><code>SaveImages</code> escribe un PNG por fotograma. La versión asíncrona acepta un token de cancelación, necesario para una serie larga o un servicio:</p>

<div class="codeblock" id="code">
 <h3>Guardar cada fotograma de un archivo DICOM como PNG - C#</h3>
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

<p>Los archivos se escriben de un fotograma a la vez. Para convertir un solo fotograma, llame a <code>SaveImage</code> con su índice de base cero: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Nivel de compresión PNG y tipo de color">}}

<p>Pase un <code>PngImageEncoder</code> para cambiar cómo se escribe el PNG. Los píxeles son los mismos en cada nivel de compresión; solo varían el tamaño del archivo y el tiempo.</p>

<div class="codeblock" id="code">
 <h3>Guardar un fotograma DICOM como PNG con configuración del codificador - C#</h3>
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

<p>Deje <code>DetectGrayscale</code> en su valor predeterminado <code>true</code> para obtener archivos PNG de un canal para fotogramas en escala de grises. Establézcalo en <code>false</code> cuando el siguiente paso de su flujo de trabajo espere una entrada RGB para cada archivo.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Renderizar una vez, guardar en varios formatos">}}

<p><code>SaveImage</code> renderiza el fotograma en cada llamada. Cuando necesite un fotograma en varios formatos, renderícelo una vez con <code>RenderImage</code> y guarde la imagen tantas veces como necesite:</p>

<div class="codeblock" id="code">
 <h3>Guardar un fotograma renderizado como PNG, JPG y JPEG XL - C#</h3>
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

<p>La misma llamada escribe archivos <code>.bmp</code>. La imagen renderizada también proporciona acceso directo a sus píxeles mediante <code>CopyPixelsTo</code> y <code>AccessPixelRows</code>, para los casos en los que su propio código trabaje sobre ellos.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Qué contiene el archivo PNG">}}

<p>El PNG es una copia sin pérdida del fotograma renderizado, que es la imagen que un visor muestra con la ventana elegida. Tiene 8 bits por muestra. Una imagen de CT, MR o rayos X almacena 12 o 16 bits, y los valores fuera de la ventana no están en el PNG. El archivo tampoco contiene atributos del paciente o del estudio ni transparencia.</p>

<p>Por este motivo, un PNG es adecuado para informes, publicaciones, archivos docentes, páginas web y como entrada para análisis de imágenes que trabajen con imágenes de 8 bits. Cuando se necesiten los propios valores almacenados, por ejemplo para mediciones en unidades Hounsfield, mantenga los datos en DICOM. La <a href="/medical/net/dicom-transfer-syntax-conversion/">página de conversión de transfer syntax</a> muestra cómo reducir el tamaño de un archivo DICOM sin perder un solo bit.</p>

<p>Sin licencia, la biblioteca funciona en modo de evaluación y dibuja una marca de agua en cada imagen. Una <a href="https://purchase.aspose.com/temporary-license">licencia temporal</a> la elimina para una prueba.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG o JPG para imágenes DICOM">}}

<table class="table table-bordered">
<thead>
<tr>
<th>Pregunta</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>¿Se conserva el fotograma renderizado píxel a píxel?</td><td>Sí, PNG es sin pérdida</td><td>No, JPEG es con pérdida en cualquier calidad</td></tr>
<tr><td>¿Qué tamaño tiene el archivo?</td><td>Más grande</td><td>Más pequeño, y usted elige la calidad</td></tr>
<tr><td>¿Se almacena un fotograma en escala de grises con un canal?</td><td>Sí</td><td>Sí</td></tr>
<tr><td>¿Dónde encaja mejor?</td><td>Informes, publicaciones, análisis de imágenes, superposiciones con texto fino</td><td>Miniaturas, vistas previas, páginas web</td></tr>
</tbody>
</table>

<p>Ambos formatos proceden del mismo renderizador, por lo que las opciones de ventana, superposición y área de visualización de esta página funcionan para ambos. La <a href="/medical/net/dicom-to-jpg/">página de DICOM a JPG</a> cubre la configuración de calidad JPEG, las miniaturas y la escritura en un flujo.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Recursos de aprendizaje" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Documentación" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Guía del desarrollador" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="Referencias de API" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Soporte de productos" tabId="support" >}}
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
