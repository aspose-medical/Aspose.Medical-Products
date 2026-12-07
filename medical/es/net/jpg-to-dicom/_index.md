---
title: Convertir JPG a DICOM en C# .NET | Aspose.Medical
weight: 8000
description: Convierta JPG a DICOM en C#. Almacene una foto o escaneo JPEG en un archivo DICOM Secondary Capture sin recompresión y agregue los atributos del paciente y del estudio.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Convertir JPG a DICOM en .NET C#" h2="Coloque una foto o escaneo JPG en un archivo DICOM Secondary Capture. Los datos JPEG se guardan en el archivo tal como están, por lo que la imagen no pierde calidad y el archivo mantiene un tamaño reducido." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="JPG a DICOM sin recompresión">}}

<p><strong>Aspose.Medical for .NET</strong> crea un archivo DICOM a partir de un archivo JPG en C# sin necesidad de ninguna otra biblioteca de imágenes. DICOM puede contener datos de píxeles comprimidos en JPEG, por lo que los bytes del archivo JPG se convierten en los datos de píxeles del archivo DICOM sin modificaciones. La imagen no se decodifica ni se vuelve a codificar: un visor muestra los mismos píxeles que el JPG, y el archivo DICOM es aproximadamente un kilobyte más grande que el JPG.</p>

<p>Un archivo JPG solo contiene una imagen. Un archivo DICOM también indica qué es la imagen y cómo se almacena. El ejemplo genera una imagen Secondary Capture, el objeto DICOM para imágenes que no provienen de un escáner: fotografías de la piel o de una herida, capturas de endoscopia, películas y documentos escaneados.</p>

<div class="codeblock" id="code">
 <h3>Convertir un archivo JPG a DICOM - C#</h3>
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

<p>Los atributos que describen la imagen deben coincidir con el archivo JPG. Configúrelos para su imagen:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Propiedad</th>
<th>JPG a color</th>
<th>JPG en escala de grises</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>El tamaño de la imagen en píxeles</td><td>El tamaño de la imagen en píxeles</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code>, o <code>YbrFull</code> cuando el JPG se guardó sin submuestreo de crominancia</td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>No establecido</td></tr>
</tbody>
</table>

<p>Algunos receptores DICOM solo aceptan datos de píxeles sin comprimir. <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> devuelve una copia sin comprimir del archivo, y la página de <a href="/medical/net/dicom-transfer-syntax-conversion/">conversión de sintaxis de transferencia</a> muestra los demás formatos.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Agregar los atributos del paciente y del estudio">}}

<p>Un PACS archiva una imagen según los atributos del paciente y del estudio. Agréguelos al conjunto de datos antes de guardar el archivo:</p>

<div class="codeblock" id="code">
 <h3>Agregar los atributos del paciente y del estudio - C#</h3>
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

<p>Establezca <code>SpecificCharacterSet</code> antes de los valores de texto. Sin él, el archivo utiliza el conjunto de caracteres DICOM predeterminado y las letras fuera de ASCII se guardan como signos de interrogación. Las fechas usan el formato DICOM <code>yyyyMMdd</code> y las horas el formato <code>HHmmss</code>.</p>

<p>Cuando la imagen pertenece a un estudio que ya existe, asígnele el Study Instance UID y los atributos del paciente de ese estudio. El PACS mostrará entonces la imagen en el mismo estudio como una nueva serie.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Qué debe saber sobre los archivos JPG">}}

<ul>
<li><strong>Solo JPEG Baseline.</strong> La sintaxis de transferencia JPEG Baseline admite JPEG baseline con 8 bits por muestra, el tipo que generan las cámaras, teléfonos y escáneres. El ejemplo no valida el archivo, por lo que debe guardar primero cualquier JPEG progresivo (común en sitios web) o JPEG CMYK como JPEG baseline.</li>
<li><strong>Orientación.</strong> Un teléfono o una cámara puede almacenar la imagen girada y registrar la rotación en los datos Exif. Los visores DICOM no leen Exif, por lo que mostrarán dicha imagen girada. Rote la imagen antes de convertirla.</li>
<li><strong>Los datos Exif permanecen en el archivo.</strong> El flujo JPEG se almacena completo, con su bloque Exif: la fecha, el dispositivo y, en ocasiones, la posición GPS. La <a href="/medical/net/anonymization/">anonimización DICOM</a> modifica los atributos DICOM y no altera este bloque, por lo que debe eliminarlo del JPG previamente cuando el archivo deba ser anónimo.</li>
<li><strong>La imagen sigue teniendo pérdida.</strong> Almacenar un JPG en DICOM no recupera el detalle que la compresión JPEG eliminó, en ninguna sintaxis de transferencia.</li>
</ul>

<p>Para comprobar el resultado, abra el archivo con <code>DicomFile.Open</code> y renderícelo como se muestra en la página <a href="/medical/net/dicom-to-png/">DICOM a PNG</a>. Para almacenarlo en un PACS, envíelo con C-STORE (<a href="/medical/net/dicom-networking/">redes DICOM</a>) o con STOW-RS (<a href="/medical/net/dicomweb-client/">cliente DICOMweb</a>).</p>

<p>Sin una licencia, la biblioteca funciona en modo de evaluación: reemplaza el nombre del paciente, el ID del paciente y los atributos del equipo con un mensaje de licencia, y la transcodificación no está disponible. Una <a href="https://purchase.aspose.com/temporary-license">licencia temporal</a> elimina estas limitaciones para realizar pruebas.</p>

<p>Para la dirección opuesta, obtener una imagen JPG a partir de una imagen DICOM, consulte <a href="/medical/net/dicom-to-jpg/">DICOM a JPG</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Recursos de aprendizaje" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Documentación" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Guía del desarrollador" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
{{< blocks/products/pf/slr-element name="Referencias de API" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Soporte de producto" tabId="support" >}}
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
