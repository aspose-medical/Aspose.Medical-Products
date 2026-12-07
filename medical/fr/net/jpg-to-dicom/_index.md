---
title: Convertir JPG en DICOM en C# .NET | Aspose.Medical
weight: 8000
description: Convertissez des fichiers JPG en DICOM en C#. Stockez une photo ou une numérisation JPEG dans un fichier DICOM Secondary Capture sans recompression et ajoutez les attributs du patient et de l'étude.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Convertir JPG en DICOM en .NET C#" h2="Placez une photo ou une numérisation JPG dans un fichier DICOM Secondary Capture. Les données JPEG sont intégrées telles quelles dans le fichier, de sorte que l'image ne perd rien et que le fichier reste léger." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="JPG vers DICOM sans recompression">}}

<p><strong>Aspose.Medical for .NET</strong> crée un fichier DICOM à partir d'un fichier JPG en C# sans aucune autre bibliothèque d'imagerie. DICOM peut contenir des données de pixels compressées en JPEG, de sorte que les octets du fichier JPG deviennent les données de pixels du fichier DICOM sans modification. L'image n'est ni décodée ni réencodée : un visualiseur affiche les mêmes pixels que pour le JPG, et le fichier DICOM est environ un kilo-octet plus grand que le JPG.</p>

<p>Un fichier JPG ne contient qu'une image. Un fichier DICOM indique également ce qu'est l'image et comment elle est stockée. L'exemple crée une image Secondary Capture, l'objet DICOM destiné aux images qui ne proviennent pas d'un scanner : photos de la peau ou d'une plaie, captures d'endoscopie, films et documents numérisés.</p>

<div class="codeblock" id="code">
 <h3>Convertir un fichier JPG en DICOM - C#</h3>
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

<p>Les attributs qui décrivent l'image doivent correspondre au fichier JPG. Définissez-les pour votre image :</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Propriété</th>
<th>JPG couleur</th>
<th>JPG en niveaux de gris</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>La taille de l'image en pixels</td><td>La taille de l'image en pixels</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code>, ou <code>YbrFull</code> lorsque le JPG a été enregistré sans sous-échantillonnage de la chrominance</td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>Non défini</td></tr>
</tbody>
</table>

<p>Certains récepteurs DICOM n'acceptent que les données de pixels non compressées. <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> renvoie une copie non compressée du fichier, et la page <a href="/medical/net/dicom-transfer-syntax-conversion/">conversion de syntaxe de transfert</a> présente les autres formats.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Ajouter les attributs du patient et de l'étude">}}

<p>Un PACS classe une image selon ses attributs de patient et d'étude. Ajoutez-les au jeu de données avant d'enregistrer le fichier :</p>

<div class="codeblock" id="code">
 <h3>Ajouter les attributs du patient et de l'étude - C#</h3>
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

<p>Définissez <code>SpecificCharacterSet</code> avant les valeurs textuelles. Sans cela, le fichier utilise le jeu de caractères DICOM par défaut, et les lettres hors ASCII sont enregistrées sous forme de points d'interrogation. Les dates utilisent le format DICOM <code>yyyyMMdd</code> et les heures le format <code>HHmmss</code>.</p>

<p>Lorsque l'image appartient à une étude qui existe déjà, attribuez-lui le Study Instance UID et les attributs du patient de cette étude. Le PACS affiche alors l'image dans la même étude en tant que nouvelle série.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Ce qu'il faut savoir sur les fichiers JPG">}}

<ul>
<li><strong>JPEG Baseline uniquement.</strong> La syntaxe de transfert JPEG Baseline prend en charge le JPEG baseline à 8 bits par échantillon, le format généré par les appareils photo, les téléphones et les scanners. L'exemple ne vérifie pas le fichier ; enregistrez donc d'abord un JPEG progressif (courant sur les sites web) ou un JPEG CMYK au format JPEG baseline.</li>
<li><strong>Orientation.</strong> Un téléphone ou un appareil photo peut enregistrer l'image pivotée sur le côté et consigner la rotation dans les données Exif. Les visualiseurs DICOM ne lisent pas les données Exif et affichent donc cette image pivotée. Faites pivoter l'image avant de la convertir.</li>
<li><strong>Les données Exif restent dans le fichier.</strong> Le flux JPEG est stocké dans son intégralité, avec son bloc Exif : la date, l'appareil et parfois la position GPS. L'<a href="/medical/net/anonymization/">anonymisation DICOM</a> modifie les attributs DICOM sans toucher à ce bloc ; supprimez-le donc d'abord du JPG lorsque le fichier doit être anonyme.</li>
<li><strong>L'image reste avec perte.</strong> Le stockage d'un JPG dans DICOM ne restaure pas les détails supprimés par la compression JPEG, quelle que soit la syntaxe de transfert.</li>
</ul>

<p>Pour vérifier le résultat, ouvrez le fichier avec <code>DicomFile.Open</code> et effectuez le rendu comme indiqué sur la page <a href="/medical/net/dicom-to-png/">DICOM vers PNG</a>. Pour le stocker dans un PACS, envoyez-le avec C-STORE (<a href="/medical/net/dicom-networking/">réseau DICOM</a>) ou avec STOW-RS (<a href="/medical/net/dicomweb-client/">client DICOMweb</a>).</p>

<p>Sans licence, la bibliothèque fonctionne en mode évaluation : elle remplace le nom du patient, l'identifiant du patient et les attributs de l'équipement par un message de licence, et le transcodage n'est pas disponible. Une <a href="https://purchase.aspose.com/temporary-license">licence temporaire</a> supprime ces limitations le temps d'un essai.</p>

<p>Pour le sens inverse, c'est-à-dire obtenir une image JPG à partir d'une image DICOM, consultez <a href="/medical/net/dicom-to-jpg/">DICOM vers JPG</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Ressources d'apprentissage" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Documentation" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Guide du développeur" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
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
