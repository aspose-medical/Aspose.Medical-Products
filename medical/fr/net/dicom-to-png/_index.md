---
title: Convertir DICOM en PNG en C# .NET | Aspose.Medical
weight: 11000
description: Convertir DICOM en PNG en C#. Fichiers PNG sans perte de la trame rendue, en niveaux de gris ou en couleur, avec votre propre fenêtre CT, les superpositions activées ou désactivées, et un fichier par trame d'une image multi-trame.
aliases:
  - /fr/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Convertir DICOM en PNG en .NET C#" h2="Enregistrez des trames DICOM sous forme de fichiers PNG sans perte en un seul appel. Une trame en niveaux de gris devient un PNG en niveaux de gris, et la bibliothèque écrit le fichier sans aucune autre bibliothèque d'imagerie." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM vers PNG en un seul appel">}}

<p><strong>Aspose.Medical for .NET</strong> effectue le rendu d'une trame DICOM et l'enregistre sous forme de fichier PNG avec une seule méthode, <code>DicomFile.SaveImage</code>. L'encodeur PNG fait partie de la bibliothèque depuis la version 26.11 ; la conversion ne nécessite donc ni <code>System.Drawing</code>, ni SkiaSharp, ni ImageSharp.</p>

<div class="codeblock" id="code">
 <h3>Convertir un fichier DICOM en PNG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>Le format PNG est sans perte, le fichier contient donc exactement les pixels produits par le moteur de rendu : aucun artefact de bloc autour des structures fines, texte de superposition net et contours propres pour l'analyse d'images. Une trame sans couleur est enregistrée en PNG 8 bits en niveaux de gris, et une trame couleur, par exemple une échographie Doppler couleur ou une photographie, en PNG 8 bits RVB.</p>

<p>Le moteur de rendu décode les données de pixels de toute syntaxe de transfert prise en charge par la bibliothèque, applique la Modality LUT et la fenêtre, gère l'interprétation photométrique et dessine les superpositions. Les sections ci-dessous montrent comment contrôler chacune de ces étapes.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Effectuer le rendu des fenêtres CT en PNG">}}

<p>La fenêtre sélectionne la plage de valeurs qui devient visible. Une même coupe CT donne des images très différentes avec une fenêtre tissus mous, une fenêtre poumon et une fenêtre os, et <code>RenderOptions.Window</code> définit la fenêtre pour chaque fichier que vous enregistrez :</p>

<div class="codeblock" id="code">
 <h3>Enregistrer une coupe CT en PNG avec trois fenêtres - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>Paramètres de fenêtre que les logiciels de radiologie proposent couramment pour la CT :</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Tissu</th>
<th>Centre de fenêtre</th>
<th>Largeur de fenêtre</th>
</tr>
</thead>
<tbody>
<tr><td>Tissus mous</td><td>40</td><td>400</td></tr>
<tr><td>Poumon</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>Os</td><td>400</td><td>1800</td></tr>
<tr><td>Cerveau</td><td>40</td><td>80</td></tr>
<tr><td>Foie</td><td>60</td><td>150</td></tr>
<tr><td>Médiastin</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>La fenêtre est appliquée après la Modality LUT, de sorte que le centre et la largeur sont exprimés dans les unités de l'attribut Window Center du fichier. Un troisième argument de <code>VoiWindow</code> sélectionne la fonction de la norme DICOM : <code>VoiLutFunction.Linear</code> (par défaut), <code>LinearExact</code> ou <code>Sigmoid</code>. La fenêtre modifie uniquement les images en niveaux de gris.</p>

<p>Un fichier peut stocker plusieurs de ses propres fenêtres. <code>WindowIndex</code> sélectionne l'une d'entre elles selon sa position :</p>

<div class="codeblock" id="code">
 <h3>Utiliser la deuxième fenêtre stockée dans le fichier DICOM - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>Le rendu lève une exception <code>MedicalApiException</code> lorsque le fichier ne stocke aucune fenêtre à cet index. Sans ces options, le moteur de rendu utilise la VOI LUT ou la première fenêtre du fichier. Lorsque le fichier ne stocke ni l'une ni l'autre, une image comportant plus de 8 bits stockés est rendue de la plus petite à la plus grande valeur de la trame.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Afficher ou masquer les superpositions DICOM">}}

<p>Les plans de superposition contiennent des annotations, des mesures et des régions d'intérêt. Le moteur de rendu les dessine en blanc par défaut. Masquez-les pour l'analyse d'images ou choisissez une couleur qui ressort sur l'image :</p>

<div class="codeblock" id="code">
 <h3>Convertir DICOM en PNG avec et sans superpositions - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Convertir un fichier DICOM multi-trame en fichiers PNG">}}

<p><code>SaveImages</code> écrit un PNG par trame. La version asynchrone accepte un jeton d'annulation, ce dont une longue série ou un service a besoin :</p>

<div class="codeblock" id="code">
 <h3>Enregistrer chaque trame d'un fichier DICOM en PNG - C#</h3>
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

<p>Les fichiers sont écrits une trame à la fois. Pour convertir une seule trame, appelez <code>SaveImage</code> avec son index de base zéro : <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Niveau de compression PNG et type de couleur">}}

<p>Passez un <code>PngImageEncoder</code> pour modifier la manière dont le PNG est écrit. Les pixels sont identiques à chaque niveau de compression ; seuls la taille du fichier et le temps changent.</p>

<div class="codeblock" id="code">
 <h3>Enregistrer une trame DICOM en PNG avec les paramètres de l'encodeur - C#</h3>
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

<p>Laissez <code>DetectGrayscale</code> à sa valeur par défaut <code>true</code> pour obtenir des fichiers PNG à un seul canal pour les trames en niveaux de gris. Définissez-le sur <code>false</code> lorsque l'étape suivante de votre pipeline attend une entrée RVB pour chaque fichier.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Effectuer le rendu une fois, enregistrer dans plusieurs formats">}}

<p><code>SaveImage</code> effectue le rendu de la trame à chaque appel. Lorsqu'une trame est nécessaire dans plusieurs formats, effectuez son rendu une seule fois avec <code>RenderImage</code> et enregistrez l'image autant de fois que nécessaire :</p>

<div class="codeblock" id="code">
 <h3>Enregistrer une trame rendue en PNG, JPG et JPEG XL - C#</h3>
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

<p>Le même appel écrit des fichiers <code>.bmp</code>. L'image rendue donne également un accès direct à ses pixels via <code>CopyPixelsTo</code> et <code>AccessPixelRows</code>, pour les cas où votre propre code travaille dessus.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Contenu du fichier PNG">}}

<p>Le PNG est une copie sans perte de la trame rendue, c'est-à-dire l'image qu'une visionneuse affiche avec la fenêtre choisie. Il comporte 8 bits par échantillon. Une image CT, IRM ou radiographique stocke 12 ou 16 bits, et les valeurs en dehors de la fenêtre ne figurent pas dans le PNG. Le fichier ne contient également aucun attribut de patient ou d'étude et aucune transparence.</p>

<p>Pour cette raison, un PNG convient aux rapports, publications, dossiers pédagogiques, pages web et à l'entrée d'analyses d'images fonctionnant sur des images 8 bits. Lorsque les valeurs stockées elles-mêmes sont nécessaires, par exemple pour des mesures en unités Hounsfield, conservez les données au format DICOM. La <a href="/medical/net/dicom-transfer-syntax-conversion/">page sur la conversion de syntaxe de transfert</a> montre comment réduire la taille d'un fichier DICOM sans perdre un seul bit.</p>

<p>Sans licence, la bibliothèque fonctionne en mode d'évaluation et appose un filigrane sur chaque image. Une <a href="https://purchase.aspose.com/temporary-license">licence temporaire</a> le supprime pour un essai.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG ou JPG pour les images DICOM">}}

<table class="table table-bordered">
<thead>
<tr>
<th>Question</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>La trame rendue est-elle conservée pixel pour pixel ?</td><td>Oui, le PNG est sans perte</td><td>Non, le JPEG est avec perte à toute qualité</td></tr>
<tr><td>Quelle est la taille du fichier ?</td><td>Plus grande</td><td>Plus petite, et vous choisissez la qualité</td></tr>
<tr><td>Une trame en niveaux de gris est-elle stockée avec un seul canal ?</td><td>Oui</td><td>Oui</td></tr>
<tr><td>À quoi cela convient-il ?</td><td>Rapports, publications, analyse d'images, superpositions avec texte fin</td><td>Vignettes, aperçus, pages web</td></tr>
</tbody>
</table>

<p>Les deux formats proviennent du même moteur de rendu, les options de fenêtre, de superposition et de fenêtre d'affichage de cette page fonctionnent donc pour les deux. La <a href="/medical/net/dicom-to-jpg/">page DICOM vers JPG</a> couvre les paramètres de qualité JPEG, les vignettes et l'écriture dans un flux.</p>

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
