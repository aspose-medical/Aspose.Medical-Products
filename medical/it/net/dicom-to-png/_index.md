---
title: Convertire DICOM in PNG in C# .NET | Aspose.Medical
weight: 11000
description: Converti DICOM in PNG in C#. File PNG lossless del frame renderizzato, in scala di grigi o a colori, con la tua finestra CT, overlay attivi o disattivi e un file per frame di un'immagine multi-frame.
aliases:
  - /it/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Convertire DICOM in PNG in .NET C#" h2="Salva i frame DICOM come file PNG lossless in una sola chiamata. Un frame in scala di grigi diventa un PNG in scala di grigi e la libreria scrive il file senza alcuna altra libreria di imaging." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM in PNG in una sola chiamata">}}

<p><strong>Aspose.Medical for .NET</strong> renderizza un frame DICOM e lo scrive come file PNG con un solo metodo, <code>DicomFile.SaveImage</code>. L'encoder PNG fa parte della libreria dalla versione 26.11, quindi la conversione non richiede <code>System.Drawing</code>, SkiaSharp o ImageSharp.</p>

<div class="codeblock" id="code">
 <h3>Convertire un file DICOM in PNG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>PNG è lossless, quindi il file contiene esattamente i pixel prodotti dal renderer: nessun artefatto a blocchi attorno alle strutture fini, testo dell'overlay nitido e bordi puliti per l'analisi delle immagini. Un frame senza colore viene scritto come PNG in scala di grigi a 8 bit, mentre un frame a colori, ad esempio un'ecografia color Doppler o una fotografia, come PNG RGB a 8 bit.</p>

<p>Il renderer decodifica i dati pixel di qualsiasi transfer syntax supportata dalla libreria, applica la Modality LUT e la finestra, gestisce l'interpretazione fotometrica e disegna gli overlay. Le sezioni seguenti mostrano come controllare ciascuno di questi passaggi.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Renderizzare finestre CT in PNG">}}

<p>La finestra seleziona l'intervallo di valori che diventa visibile. Una stessa sezione CT produce immagini molto diverse con una finestra per tessuti molli, una per polmone e una per osso, e <code>RenderOptions.Window</code> imposta la finestra per ogni file salvato:</p>

<div class="codeblock" id="code">
 <h3>Salvare una sezione CT come PNG con tre finestre - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>Impostazioni della finestra che i software di radiologia offrono comunemente per la CT:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Tessuto</th>
<th>Window Center</th>
<th>Window Width</th>
</tr>
</thead>
<tbody>
<tr><td>Tessuti molli</td><td>40</td><td>400</td></tr>
<tr><td>Polmone</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>Osso</td><td>400</td><td>1800</td></tr>
<tr><td>Encefalo</td><td>40</td><td>80</td></tr>
<tr><td>Fegato</td><td>60</td><td>150</td></tr>
<tr><td>Mediastino</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>La finestra viene applicata dopo la Modality LUT, quindi il centro e l'ampiezza sono espressi nelle unità dell'attributo Window Center del file. Un terzo argomento di <code>VoiWindow</code> seleziona la funzione dello standard DICOM: <code>VoiLutFunction.Linear</code> (impostazione predefinita), <code>LinearExact</code> o <code>Sigmoid</code>. La finestra modifica solo le immagini in scala di grigi.</p>

<p>Un file può memorizzare più finestre proprie. <code>WindowIndex</code> ne seleziona una in base alla sua posizione:</p>

<div class="codeblock" id="code">
 <h3>Usare la seconda finestra memorizzata nel file DICOM - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>Il rendering genera <code>MedicalApiException</code> quando il file non memorizza alcuna finestra a quell'indice. Senza queste opzioni, il renderer utilizza la VOI LUT o la prima finestra del file. Quando il file non memorizza nessuna delle due, un'immagine con più di 8 bit memorizzati viene renderizzata dal valore minimo al valore massimo del frame.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Mostrare o nascondere gli overlay DICOM">}}

<p>I piani di overlay contengono annotazioni, misurazioni e regioni di interesse. Il renderer li disegna in bianco per impostazione predefinita. Nascondili per l'analisi delle immagini oppure scegli un colore che risalti sull'immagine:</p>

<div class="codeblock" id="code">
 <h3>Convertire DICOM in PNG con e senza overlay - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Convertire un file DICOM multi-frame in file PNG">}}

<p><code>SaveImages</code> scrive un PNG per frame. La versione asincrona accetta un token di annullamento, necessario per una serie lunga o per un servizio:</p>

<div class="codeblock" id="code">
 <h3>Salvare ogni frame di un file DICOM come PNG - C#</h3>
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

<p>I file vengono scritti un frame alla volta. Per convertire un singolo frame, chiama <code>SaveImage</code> con il relativo indice a base zero: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Livello di compressione PNG e tipo di colore">}}

<p>Passa un <code>PngImageEncoder</code> per modificare il modo in cui viene scritto il PNG. I pixel sono identici a qualsiasi livello di compressione; cambiano solo la dimensione del file e il tempo di esecuzione.</p>

<div class="codeblock" id="code">
 <h3>Salvare un frame DICOM come PNG con le impostazioni dell'encoder - C#</h3>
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

<p>Lascia <code>DetectGrayscale</code> sul valore predefinito <code>true</code> per ottenere file PNG a un canale per i frame in scala di grigi. Impostalo su <code>false</code> quando il passaggio successivo della pipeline richiede un input RGB per ogni file.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Renderizzare una volta, salvare in più formati">}}

<p><code>SaveImage</code> renderizza il frame a ogni chiamata. Quando lo stesso frame è necessario in più formati, renderizzalo una volta sola con <code>RenderImage</code> e salva l'immagine tutte le volte che serve:</p>

<div class="codeblock" id="code">
 <h3>Salvare un frame renderizzato come PNG, JPG e JPEG XL - C#</h3>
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

<p>La stessa chiamata scrive anche file <code>.bmp</code>. L'immagine renderizzata offre inoltre accesso diretto ai propri pixel tramite <code>CopyPixelsTo</code> e <code>AccessPixelRows</code>, per i casi in cui il tuo codice elabora direttamente i pixel.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Cosa contiene il file PNG">}}

<p>Il PNG è una copia lossless del frame renderizzato, ovvero l'immagine mostrata da un visualizzatore con la finestra scelta. Ha 8 bit per campione. Un'immagine CT, MR o radiografica memorizza 12 o 16 bit e i valori esterni alla finestra non sono presenti nel PNG. Il file inoltre non contiene attributi del paziente o dello studio né trasparenza.</p>

<p>Per questo motivo un PNG è adatto a referti, pubblicazioni, file didattici, pagine web e come input per l'analisi delle immagini su immagini a 8 bit. Quando sono necessari i valori memorizzati stessi, ad esempio per misurazioni in unità Hounsfield, mantieni i dati in DICOM. La <a href="/medical/net/dicom-transfer-syntax-conversion/">pagina sulla conversione della transfer syntax</a> mostra come ridurre le dimensioni di un file DICOM senza perdere nemmeno un bit.</p>

<p>Senza licenza la libreria funziona in modalità di valutazione e applica una filigrana su ogni immagine. Una <a href="https://purchase.aspose.com/temporary-license">licenza temporanea</a> la rimuove per una prova.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG o JPG per le immagini DICOM">}}

<table class="table table-bordered">
<thead>
<tr>
<th>Domanda</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>Il frame renderizzato viene mantenuto pixel per pixel?</td><td>Sì, PNG è lossless</td><td>No, JPEG è lossy a qualsiasi qualità</td></tr>
<tr><td>Quanto è grande il file?</td><td>Più grande</td><td>Più piccolo, e puoi scegliere la qualità</td></tr>
<tr><td>Un frame in scala di grigi viene memorizzato con un canale?</td><td>Sì</td><td>Sì</td></tr>
<tr><td>Dove è più adatto?</td><td>Referti, pubblicazioni, analisi delle immagini, overlay con testo fine</td><td>Miniature, anteprime, pagine web</td></tr>
</tbody>
</table>

<p>Entrambi i formati provengono dallo stesso renderer, quindi le opzioni di finestra, overlay e viewport di questa pagina funzionano per entrambi. La <a href="/medical/net/dicom-to-jpg/">pagina DICOM in JPG</a> tratta le impostazioni di qualità JPEG, le miniature e la scrittura su uno stream.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Risorse di apprendimento" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Documentazione" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Guida per sviluppatori" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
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
