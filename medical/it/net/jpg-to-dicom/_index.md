---
title: Convertire JPG in DICOM in C# .NET | Aspose.Medical
weight: 8000
description: Convertire JPG in DICOM in C#. Salva una foto o una scansione JPEG in un file DICOM Secondary Capture senza ricompressione e aggiungi gli attributi del paziente e dello studio.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Convertire JPG in DICOM in .NET C#" h2="Inserisci una foto o una scansione JPG in un file DICOM Secondary Capture. I dati JPEG vengono inseriti nel file così come sono, quindi l'immagine non perde nulla e il file rimane piccolo." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="Da JPG a DICOM senza ricompressione">}}

<p><strong>Aspose.Medical for .NET</strong> crea un file DICOM da un file JPG in C# senza alcuna altra libreria di imaging. DICOM può contenere dati pixel compressi JPEG, quindi i byte del file JPG diventano i dati pixel del file DICOM invariati. L'immagine non viene decodificata e ricodificata: un visualizzatore mostra gli stessi pixel del JPG e il file DICOM è più grande di circa un kilobyte rispetto al JPG.</p>

<p>Un file JPG contiene solo un'immagine. Un file DICOM indica anche cos'è l'immagine e come è archiviata. L'esempio crea un'immagine Secondary Capture, l'oggetto DICOM per immagini che non provengono da uno scanner: foto della pelle o di una ferita, istantanee endoscopiche, pellicole e documenti scansionati.</p>

<div class="codeblock" id="code">
 <h3>Convertire un file JPG in DICOM - C#</h3>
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

<p>Gli attributi che descrivono l'immagine devono corrispondere al file JPG. Impostali per la tua immagine:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Proprietà</th>
<th>JPG a colori</th>
<th>JPG in scala di grigi</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>Le dimensioni dell'immagine in pixel</td><td>Le dimensioni dell'immagine in pixel</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code>, oppure <code>YbrFull</code> quando il JPG è stato salvato senza sottocampionamento della crominanza</td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>Non impostato</td></tr>
</tbody>
</table>

<p>Alcuni ricevitori DICOM accettano solo dati pixel non compressi. <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> restituisce una copia non compressa del file e la pagina <a href="/medical/net/dicom-transfer-syntax-conversion/">conversione della sintassi di trasferimento</a> mostra gli altri formati.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Aggiungere gli attributi del paziente e dello studio">}}

<p>Un PACS archivia un'immagine in base agli attributi del paziente e dello studio. Aggiungili al dataset prima di salvare il file:</p>

<div class="codeblock" id="code">
 <h3>Aggiungere gli attributi del paziente e dello studio - C#</h3>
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

<p>Imposta <code>SpecificCharacterSet</code> prima dei valori di testo. Senza di esso il file utilizza il set di caratteri DICOM predefinito e le lettere al di fuori di ASCII vengono salvate come punti interrogativi. Le date utilizzano il formato DICOM <code>yyyyMMdd</code> e gli orari il formato <code>HHmmss</code>.</p>

<p>Quando l'immagine appartiene a uno studio già esistente, assegnale lo Study Instance UID e gli attributi del paziente di quello studio. Il PACS mostrerà quindi l'immagine nello stesso studio come una nuova serie.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Cosa sapere sui file JPG">}}

<ul>
<li><strong>Solo JPEG Baseline.</strong> La sintassi di trasferimento JPEG Baseline contiene JPEG baseline con 8 bit per campione, il tipo scritto da fotocamere, telefoni e scanner. L'esempio non controlla il file, quindi salva prima un JPEG progressivo, comune sui siti web, o un JPEG CMYK come JPEG baseline.</li>
<li><strong>Orientamento.</strong> Un telefono o una fotocamera può memorizzare l'immagine ruotata su un lato e registrare la rotazione nei dati Exif. I visualizzatori DICOM non leggono i dati Exif, quindi mostrano tale immagine ruotata. Ruota l'immagine prima di convertirla.</li>
<li><strong>I dati Exif rimangono nel file.</strong> Il flusso JPEG viene memorizzato per intero, con il relativo blocco Exif: la data, il dispositivo e talvolta la posizione GPS. L'<a href="/medical/net/anonymization/">anonimizzazione DICOM</a> modifica gli attributi DICOM e non tocca questo blocco, quindi rimuovilo prima dal JPG quando il file deve essere anonimo.</li>
<li><strong>L'immagine rimane lossy.</strong> La memorizzazione di un JPG in DICOM non ripristina i dettagli rimossi dalla compressione JPEG, in alcuna sintassi di trasferimento.</li>
</ul>

<p>Per verificare il risultato, apri il file con <code>DicomFile.Open</code> ed esegui il rendering come mostrato nella pagina <a href="/medical/net/dicom-to-png/">da DICOM a PNG</a>. Per archiviarlo in un PACS, invialo con C-STORE (<a href="/medical/net/dicom-networking/">rete DICOM</a>) o con STOW-RS (<a href="/medical/net/dicomweb-client/">client DICOMweb</a>).</p>

<p>Senza una licenza la libreria funziona in modalità di valutazione: sostituisce il nome del paziente, l'ID paziente e gli attributi dell'apparecchiatura con un messaggio di licenza e la transcodifica non è disponibile. Una <a href="https://purchase.aspose.com/temporary-license">licenza temporanea</a> rimuove questi limiti per una prova.</p>

<p>Per la direzione opposta, un'immagine JPG di un'immagine DICOM, vedi <a href="/medical/net/dicom-to-jpg/">da DICOM a JPG</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Risorse di apprendimento" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Documentazione" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Guida per sviluppatori" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
{{< blocks/products/pf/slr-element name="Riferimenti API" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Supporto prodotto" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Supporto gratuito" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Supporto a pagamento" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blog" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Perché Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Elenco clienti" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Storie di successo" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
