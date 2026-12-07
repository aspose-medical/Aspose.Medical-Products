---
title: Convertire DICOM in JPG in C# .NET | Aspose.Medical
weight: 7000
description: Converti DICOM in JPG in C# con una sola chiamata. Imposta la qualità JPEG, la finestra e le dimensioni dell'immagine, converti ogni frame di un file multi-frame e scrivi su un file o uno stream senza alcuna altra libreria di imaging.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Convertire DICOM in JPG in .NET C#" h2="Salva un frame DICOM come file JPEG con una sola chiamata. La libreria esegue il rendering del frame e codifica il JPEG autonomamente, quindi il progetto non necessita di altre librerie di imaging." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM in JPG con una sola chiamata">}}

<p><strong>Aspose.Medical for .NET</strong> converte un'immagine DICOM in un file JPG con un solo metodo. <code>DicomFile.SaveImage</code> esegue il rendering del frame così come lo mostra un visualizzatore e scrive autonomamente il file JPEG. Il metodo è disponibile dalla versione 26.11 ed elimina <code>System.Drawing</code>, SkiaSharp, ImageSharp e qualsiasi altra libreria di imaging dalla conversione.</p>

<div class="codeblock" id="code">
 <h3>Convertire un file DICOM in JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>L'estensione del percorso seleziona il formato. <code>.jpg</code> e <code>.jpeg</code> generano un JPEG baseline con intestazione JFIF a qualità 90, leggibile da qualsiasi browser e visualizzatore di immagini. Un file esistente al percorso specificato viene sovrascritto.</p>

<p>Prima che il frame venga codificato, il renderer esegue le operazioni di un visualizzatore DICOM:</p>

<ul>
<li>Decodifica i pixel data del file: non compressi, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL o RLE.</li>
<li>Applica la Modality LUT oppure rescale slope e intercept, e quindi la finestra memorizzata nel file.</li>
<li>Gestisce l'interpretazione fotometrica: MONOCHROME1 e MONOCHROME2, RGB, YBR e PALETTE COLOR.</li>
<li>Disegna gli overlay plane del file.</li>
</ul>

<p>Tutto questo è codice C# gestito all'interno dell'unico assembly del pacchetto, quindi la stessa chiamata funziona su Windows, su Linux e in un container.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Impostare la qualità JPEG">}}

<p>Per scegliere la dimensione del file, passa un <code>JpegImageEncoder</code> con le tue impostazioni. Quando viene fornito un encoder, è questo a decidere il formato e l'estensione del percorso è libera.</p>

<div class="codeblock" id="code">
 <h3>Salvare un frame DICOM come JPG con una qualità scelta - C#</h3>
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
<th>Proprietà</th>
<th>Valori</th>
<th>Predefinito</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>Da 1 (file più piccolo) a 100 (immagine migliore)</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code> o <code>Ratio420</code>; si applica alle immagini a colori</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>Quando è <code>true</code>, un'immagine senza colore viene scritta con un componente invece di tre</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>La maggior parte delle immagini DICOM è in scala di grigi. Con <code>DetectGrayscale</code> l'encoder le scrive come file JPEG a un componente, che risultano più piccoli rispetto alla stessa immagine salvata a colori.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Creare miniature e anteprime">}}

<p>Il JPG è il formato abituale per un elenco di studi, un referto o una pagina web, e questi contesti raramente richiedono la risoluzione completa. <code>RenderOptions.Viewport</code> ridimensiona il frame per adattarlo alle dimensioni indicate mantenendo le proporzioni.</p>

<div class="codeblock" id="code">
 <h3>Creare una miniatura JPG di un'immagine DICOM - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>Un frame 512 x 400 diventa una miniatura 256 x 200. Gli overlay vengono ridimensionati insieme all'immagine.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Scegliere la finestra per immagini TC e RM">}}

<p>Un'immagine TC o RM memorizza più livelli di grigio di quanti uno schermo o un JPG possano mostrare, quindi la finestra decide quale parte dell'intervallo diventa visibile. Per impostazione predefinita il renderer utilizza la finestra memorizzata nel file. Imposta <code>RenderOptions.Window</code> per utilizzare i tuoi valori di window center e window width:</p>

<div class="codeblock" id="code">
 <h3>Convertire una slice TC in JPG con una finestra polmonare - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p>La <a href="/medical/net/dicom-to-png/">pagina DICOM in PNG</a> mostra le finestre TC comuni, le finestre memorizzate nel file e le opzioni di overlay. Le stesse opzioni funzionano per JPG.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Convertire ogni frame di un file DICOM multi-frame">}}

<p>Cicli ecografici, sequenze angiografiche e oggetti TC e RM avanzati contengono molti frame in un unico file. <code>SaveImages</code> scrive un JPG per ogni frame e restituisce i percorsi dei file:</p>

<div class="codeblock" id="code">
 <h3>Convertire un file DICOM multi-frame in file JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>Il numero del frame nel nome del file inizia da 1 ed è completato con zeri iniziali, in modo che i file siano ordinati per numero di frame. Per convertire un singolo frame, passa il suo indice a base zero: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Scrivere il JPG su uno stream">}}

<p>Un'applicazione web non ha bisogno di un file su disco. <code>SaveImage</code> e <code>SaveImageAsync</code> scrivono anche su qualsiasi stream, ad esempio il corpo di una risposta HTTP o un blob in cloud storage. Lo stream rimane aperto dopo la chiamata.</p>

<div class="codeblock" id="code">
 <h3>Scrivere un'anteprima JPG di un file DICOM su uno stream - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Cosa contiene il file JPG">}}

<p>Il JPG è un'immagine del frame destinata alla visualizzazione. Non è una copia dei pixel data DICOM:</p>

<ul>
<li>Ha 8 bit per campione. I 12 o 16 bit memorizzati da un'immagine TC, RM o radiografica vengono ridotti ai 256 livelli della finestra scelta.</li>
<li>La compressione JPEG è lossy a qualsiasi livello di qualità.</li>
<li>Gli attributi del paziente e dello studio del file DICOM non vengono scritti nel JPG.</li>
<li>L'encoder JPEG accetta al massimo 65500 pixel per lato, quindi un frame più grande richiede una viewport o un altro formato.</li>
</ul>

<p>Usa JPG per anteprime, referti, materiale didattico e pagine web. Quando ogni pixel del frame renderizzato deve rimanere invariato, salva un <a href="/medical/net/dicom-to-png/">PNG</a>. Quando contano i valori memorizzati stessi, mantieni i dati in DICOM.</p>

<p>Senza licenza la libreria funziona in modalità di valutazione e applica una filigrana su ogni immagine. Una <a href="https://purchase.aspose.com/temporary-license">licenza temporanea</a> la rimuove per una prova.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="File JPG o JPEG all'interno di DICOM">}}

<p>"DICOM in JPG" ha due significati e richiede chiamate diverse:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Esigenza</th>
<th>Risultato</th>
<th>Chiamata</th>
</tr>
</thead>
<tbody>
<tr><td>Un'immagine per un browser, un referto o un'e-mail</td><td>Un file <code>.jpg</code> senza attributi DICOM</td><td><code>SaveImage</code>, questa pagina</td></tr>
<tr><td>Un file DICOM più piccolo che un PACS accetta comunque</td><td>Un file <code>.dcm</code> con pixel data compressi in JPEG e tutti gli attributi</td><td><code>Transcode</code>, vedi <a href="/medical/net/dicom-transfer-syntax-conversion/">conversione della transfer syntax</a></td></tr>
</tbody>
</table>

<p><code>SaveImage</code> scrive allo stesso modo altri formati immagine: <code>.png</code>, <code>.bmp</code> e <code>.jxl</code> (JPEG XL) vengono selezionati dall'estensione del percorso, come <code>.jpg</code>.</p>

<p>Per la direzione opposta, una foto o scansione JPG memorizzata in un file DICOM, vedi <a href="/medical/net/jpg-to-dicom/">JPG in DICOM</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Risorse di apprendimento" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Documentazione" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Guida per gli sviluppatori" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="Riferimenti API" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Supporto prodotto" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Supporto gratuito" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Supporto a pagamento" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blog" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Perché Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Elenco clienti" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Casi di successo" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
