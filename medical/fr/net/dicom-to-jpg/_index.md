---
title: Convertir DICOM en JPG en C# .NET | Aspose.Medical
weight: 7000
description: Convertissez un fichier DICOM en JPG en C# en un seul appel. Définissez la qualité JPEG, le fenêtrage et la taille de l'image, convertissez chaque trame d'un fichier multi-trames et écrivez dans un fichier ou un flux sans aucune autre bibliothèque d'imagerie.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Convertir DICOM en JPG en .NET C#" h2="Enregistrez une trame DICOM en fichier JPEG en un seul appel. La bibliothèque effectue le rendu de la trame et encode elle-même le JPEG, le projet n'a donc besoin d'aucune autre bibliothèque d'imagerie." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM vers JPG en un seul appel">}}

<p><strong>Aspose.Medical for .NET</strong> convertit une image DICOM en fichier JPG avec une seule méthode. <code>DicomFile.SaveImage</code> effectue le rendu de la trame tel qu'une visionneuse l'affiche et écrit elle-même le fichier JPEG. Cette méthode est disponible depuis la version 26.11 et supprime <code>System.Drawing</code>, SkiaSharp, ImageSharp et toute autre bibliothèque d'imagerie de la conversion.</p>

<div class="codeblock" id="code">
 <h3>Convertir un fichier DICOM en JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>L'extension du chemin détermine le format. <code>.jpg</code> et <code>.jpeg</code> produisent un JPEG baseline avec un en-tête JFIF à une qualité de 90, lisible par tous les navigateurs et visionneuses d'images. Un fichier existant à cet emplacement est écrasé.</p>

<p>Avant l'encodage de la trame, le moteur de rendu effectue le travail d'une visionneuse DICOM :</p>

<ul>
<li>Il décode les données de pixels du fichier : non compressées, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL ou RLE.</li>
<li>Il applique la Modality LUT ou les valeurs rescale slope et intercept, puis le fenêtrage enregistré dans le fichier.</li>
<li>Il gère l'interprétation photométrique : MONOCHROME1 et MONOCHROME2, RGB, YBR et PALETTE COLOR.</li>
<li>Il dessine les plans de superposition (overlay planes) du fichier.</li>
</ul>

<p>Tout cela est du code C# managé au sein de l'unique assembly du package ; le même appel fonctionne donc sous Windows, sous Linux et dans un conteneur.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Définir la qualité JPEG">}}

<p>Pour choisir la taille du fichier, passez un <code>JpegImageEncoder</code> avec vos paramètres. Lorsqu'un encodeur est fourni, il décide du format et l'extension du chemin est libre.</p>

<div class="codeblock" id="code">
 <h3>Enregistrer une trame DICOM en JPG avec une qualité choisie - C#</h3>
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
<th>Propriété</th>
<th>Valeurs</th>
<th>Par défaut</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>De 1 (fichier le plus petit) à 100 (meilleure image)</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code> ou <code>Ratio420</code> ; s'applique aux images en couleur</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>Lorsque <code>true</code>, une image sans couleur est écrite avec une composante au lieu de trois</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>La plupart des images DICOM sont en niveaux de gris. Avec <code>DetectGrayscale</code>, l'encodeur les écrit sous forme de fichiers JPEG à une seule composante, qui sont plus petits que la même image enregistrée en couleur.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Créer des vignettes et des aperçus">}}

<p>Le format JPG est le format habituel pour une liste d'études, un rapport ou une page web, et ces contextes nécessitent rarement la pleine résolution. <code>RenderOptions.Viewport</code> met la trame à l'échelle pour qu'elle tienne dans les dimensions indiquées tout en conservant son ratio d'aspect.</p>

<div class="codeblock" id="code">
 <h3>Créer une vignette JPG d'une image DICOM - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>Une trame de 512 x 400 devient une vignette de 256 x 200. Les superpositions (overlays) sont mises à l'échelle en même temps que l'image.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Choisir le fenêtrage pour les images CT et MR">}}

<p>Une image CT ou MR stocke plus de niveaux de gris qu'un écran ou un fichier JPG ne peut en afficher ; le fenêtrage détermine donc quelle partie de la plage devient visible. Par défaut, le moteur de rendu utilise le fenêtrage enregistré dans le fichier. Définissez <code>RenderOptions.Window</code> pour utiliser votre propre centre et largeur de fenêtre :</p>

<div class="codeblock" id="code">
 <h3>Convertir une coupe CT en JPG avec un fenêtrage pulmonaire - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p>La <a href="/medical/net/dicom-to-png/">page DICOM vers PNG</a> présente les fenêtrages CT courants, les fenêtrages enregistrés dans le fichier et les options de superposition. Les mêmes options fonctionnent pour JPG.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Convertir chaque trame d'un fichier DICOM multi-trames">}}

<p>Les boucles échographiques, les séquences d'angiographie et les objets CT et MR améliorés contiennent de nombreuses trames dans un seul fichier. <code>SaveImages</code> écrit un fichier JPG par trame et renvoie les chemins des fichiers :</p>

<div class="codeblock" id="code">
 <h3>Convertir un fichier DICOM multi-trames en fichiers JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>Le numéro de trame dans le nom du fichier commence à 1 et est complété par des zéros, afin que les fichiers soient triés dans l'ordre des trames. Pour convertir une seule trame, passez son index basé sur zéro : <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Écrire le JPG dans un flux">}}

<p>Une application web n'a pas besoin d'un fichier sur le disque. <code>SaveImage</code> et <code>SaveImageAsync</code> écrivent également dans n'importe quel flux, par exemple le corps d'une réponse HTTP ou un blob dans le stockage cloud. Le flux reste ouvert après l'appel.</p>

<div class="codeblock" id="code">
 <h3>Écrire un aperçu JPG d'un fichier DICOM dans un flux - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Contenu du fichier JPG">}}

<p>Le JPG est une image de la trame destinée à être visualisée. Ce n'est pas une copie des données de pixels DICOM :</p>

<ul>
<li>Il comporte 8 bits par échantillon. Les 12 ou 16 bits qu'une image CT, MR ou radiographique stocke sont réduits aux 256 niveaux du fenêtrage choisi.</li>
<li>La compression JPEG est avec perte à chaque niveau de qualité.</li>
<li>Les attributs du patient et de l'étude du fichier DICOM ne sont pas écrits dans le JPG.</li>
<li>L'encodeur JPEG accepte au maximum 65500 pixels de chaque côté ; une trame plus grande nécessite donc un viewport ou un autre format.</li>
</ul>

<p>Utilisez JPG pour les aperçus, les rapports, le matériel pédagogique et les pages web. Lorsque chaque pixel de la trame rendue doit rester intact, enregistrez un <a href="/medical/net/dicom-to-png/">PNG</a>. Lorsque les valeurs stockées elles-mêmes importent, conservez les données au format DICOM.</p>

<p>Sans licence, la bibliothèque fonctionne en mode évaluation et appose un filigrane sur chaque image. Une <a href="https://purchase.aspose.com/temporary-license">licence temporaire</a> le supprime pour un essai.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Fichier JPG ou JPEG dans DICOM">}}

<p>« DICOM vers JPG » a deux significations, qui nécessitent des appels différents :</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Votre besoin</th>
<th>Résultat</th>
<th>Appel</th>
</tr>
</thead>
<tbody>
<tr><td>Une image pour un navigateur, un rapport ou un e-mail</td><td>Un fichier <code>.jpg</code> sans attributs DICOM</td><td><code>SaveImage</code>, cette page</td></tr>
<tr><td>Un fichier DICOM plus petit qu'un PACS accepte toujours</td><td>Un fichier <code>.dcm</code> avec des données de pixels compressées en JPEG et tous les attributs</td><td><code>Transcode</code>, voir la <a href="/medical/net/dicom-transfer-syntax-conversion/">conversion de syntaxe de transfert</a></td></tr>
</tbody>
</table>

<p><code>SaveImage</code> écrit d'autres formats d'image de la même manière : <code>.png</code>, <code>.bmp</code> et <code>.jxl</code> (JPEG XL) sont sélectionnés par l'extension du chemin, comme <code>.jpg</code>.</p>

<p>Pour le sens inverse, une photo ou une numérisation JPG stockée dans un fichier DICOM, voir <a href="/medical/net/jpg-to-dicom/">JPG vers DICOM</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Ressources d'apprentissage" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Documentation" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Guide du développeur" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="Références API" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Support produit" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Support gratuit" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Support payant" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Blog" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Pourquoi Aspose.Medical for .NET ?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Liste des clients" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Témoignages de réussite" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
