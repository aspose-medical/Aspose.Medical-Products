---
title: Μετατροπή JPG σε DICOM σε C# .NET | Aspose.Medical
weight: 8000
description: Μετατροπή JPG σε DICOM σε C#. Αποθηκεύστε μια φωτογραφία ή σάρωση JPEG σε ένα αρχείο DICOM Secondary Capture χωρίς επανασυμπίεση και προσθέστε τα χαρακτηριστικά ασθενούς και μελέτης.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Μετατροπή JPG σε DICOM σε .NET C#" h2="Τοποθετήστε μια φωτογραφία ή σάρωση JPG σε ένα αρχείο DICOM Secondary Capture. Τα δεδομένα JPEG αποθηκεύονται στο αρχείο ως έχουν, ώστε η εικόνα να μην χάνει ποιότητα και το αρχείο να παραμένει μικρό." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="JPG σε DICOM χωρίς επανασυμπίεση">}}

<p>Το <strong>Aspose.Medical for .NET</strong> δημιουργεί ένα αρχείο DICOM από ένα αρχείο JPG σε C# χωρίς καμία άλλη βιβλιοθήκη απεικόνισης. Το DICOM μπορεί να περιέχει συμπιεσμένα δεδομένα εικονοστοιχείων JPEG, επομένως τα bytes του αρχείου JPG γίνονται τα δεδομένα εικονοστοιχείων του αρχείου DICOM αμετάβλητα. Η εικόνα δεν αποκωδικοποιείται και δεν κωδικοποιείται ξανά: ένα πρόγραμμα προβολής εμφανίζει τα ίδια εικονοστοιχεία με το JPG και το αρχείο DICOM είναι περίπου ένα kilobyte μεγαλύτερο από το JPG.</p>

<p>Ένα αρχείο JPG περιέχει μόνο μια εικόνα. Ένα αρχείο DICOM δηλώνει επίσης τι είναι η εικόνα και πώς αποθηκεύεται. Το παράδειγμα δημιουργεί μια εικόνα Secondary Capture, το αντικείμενο DICOM για εικόνες που δεν προέρχονται από σαρωτή: φωτογραφίες δέρματος ή τραύματος, στιγμιότυπα ενδοσκόπησης, σαρωμένα φιλμ και έγγραφα.</p>

<div class="codeblock" id="code">
 <h3>Μετατροπή αρχείου JPG σε DICOM - C#</h3>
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

<p>Τα χαρακτηριστικά που περιγράφουν την εικόνα πρέπει να ταιριάζουν με το αρχείο JPG. Ορίστε τα για την εικόνα σας:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Ιδιότητα</th>
<th>Έγχρωμο JPG</th>
<th>JPG κλίμακας του γκρι</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>Το μέγεθος της εικόνας σε εικονοστοιχεία</td><td>Το μέγεθος της εικόνας σε εικονοστοιχεία</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code>, ή <code>YbrFull</code> όταν το JPG αποθηκεύτηκε χωρίς υποδειγματοληψία χρώματος</td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>Δεν έχει οριστεί</td></tr>
</tbody>
</table>

<p>Ορισμένοι δέκτες DICOM δέχονται μόνο ασυμπίεστα δεδομένα εικονοστοιχείων. Η μέθοδος <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> επιστρέφει ένα ασυμπίεστο αντίγραφο του αρχείου και η σελίδα <a href="/medical/net/dicom-transfer-syntax-conversion/">μετατροπής transfer syntax</a> παρουσιάζει τις άλλες μορφές.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Προσθήκη των χαρακτηριστικών ασθενούς και μελέτης">}}

<p>Ένα PACS αρχειοθετεί μια εικόνα βάσει των χαρακτηριστικών ασθενούς και μελέτης. Προσθέστε τα στο σύνολο δεδομένων (dataset) πριν αποθηκεύσετε το αρχείο:</p>

<div class="codeblock" id="code">
 <h3>Προσθήκη των χαρακτηριστικών ασθενούς και μελέτης - C#</h3>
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

<p>Ορίστε το <code>SpecificCharacterSet</code> πριν από τις τιμές κειμένου. Χωρίς αυτό, το αρχείο χρησιμοποιεί το προεπιλεγμένο σύνολο χαρακτήρων DICOM και οι χαρακτήρες εκτός ASCII αποθηκεύονται ως ερωτηματικά. Οι ημερομηνίες χρησιμοποιούν τη μορφή DICOM <code>yyyyMMdd</code> και οι ώρες τη μορφή <code>HHmmss</code>.</p>

<p>Όταν η εικόνα ανήκει σε μια μελέτη που υπάρχει ήδη, δώστε της το Study Instance UID και τα χαρακτηριστικά ασθενούς της συγκεκριμένης μελέτης. Στη συνέχεια, το PACS εμφανίζει την εικόνα στην ίδια μελέτη ως νέα σειρά.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Τι πρέπει να γνωρίζετε για τα αρχεία JPG">}}

<ul>
<li><strong>Μόνο Baseline JPEG.</strong> Η σύνταξη μεταφοράς JPEG Baseline υποστηρίζει baseline JPEG με 8 bits ανά δείγμα, τον τύπο που εγγράφουν οι κάμερες, τα τηλέφωνα και οι σαρωτές. Το παράδειγμα δεν ελέγχει το αρχείο, επομένως αποθηκεύστε πρώτα ένα progressive JPEG, το οποίο είναι σύνηθες σε ιστότοπους, ή ένα CMYK JPEG ως baseline JPEG.</li>
<li><strong>Προσανατολισμός.</strong> Ένα τηλέφωνο ή μια κάμερα μπορεί να αποθηκεύσει την εικόνα περιστραμμένη στο πλάι και να καταγράψει την περιστροφή στα δεδομένα Exif. Τα προγράμματα προβολής DICOM δεν διαβάζουν Exif, επομένως εμφανίζουν μια τέτοια εικόνα περιστραμμένη. Περιστρέψτε την εικόνα πριν τη μετατρέψετε.</li>
<li><strong>Τα δεδομένα Exif παραμένουν στο αρχείο.</strong> Η ροή JPEG αποθηκεύεται ολόκληρη, μαζί με το μπλοκ Exif: την ημερομηνία, τη συσκευή και μερικές φορές τη θέση GPS. Η <a href="/medical/net/anonymization/">ανωνυμοποίηση DICOM</a> αλλάζει τα χαρακτηριστικά DICOM και δεν αγγίζει αυτό το μπλοκ, επομένως αφαιρέστε το πρώτα από το JPG όταν το αρχείο πρέπει να είναι ανώνυμο.</li>
<li><strong>Η εικόνα παραμένει απωλεστική.</strong> Η αποθήκευση ενός JPG σε DICOM δεν επαναφέρει τη λεπτομέρεια που αφαίρεσε η συμπίεση JPEG, σε καμία transfer syntax.</li>
</ul>

<p>Για να ελέγξετε το αποτέλεσμα, ανοίξτε το αρχείο με το <code>DicomFile.Open</code> και αποδώστε το όπως φαίνεται στη σελίδα <a href="/medical/net/dicom-to-png/">DICOM σε PNG</a>. Για να το αποθηκεύσετε σε ένα PACS, στείλτε το με C-STORE (<a href="/medical/net/dicom-networking/">δικτύωση DICOM</a>) ή με STOW-RS (<a href="/medical/net/dicomweb-client/">πελάτης DICOMweb</a>).</p>

<p>Χωρίς άδεια χρήσης, η βιβλιοθήκη λειτουργεί σε λειτουργία αξιολόγησης: αντικαθιστά το όνομα ασθενούς, το αναγνωριστικό ασθενούς (patient ID) και τα χαρακτηριστικά εξοπλισμού με ένα μήνυμα άδειας χρήσης, και η μετακωδικοποίηση (transcoding) δεν είναι διαθέσιμη. Μια <a href="https://purchase.aspose.com/temporary-license">προσωρινή άδεια χρήσης</a> καταργεί αυτούς τους περιορισμούς για δοκιμή.</p>

<p>Για την αντίστροφη κατεύθυνση, μια εικόνα JPG από μια εικόνα DICOM, ανατρέξτε στο <a href="/medical/net/dicom-to-jpg/">DICOM σε JPG</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Εκπαιδευτικοί πόροι" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Τεκμηρίωση" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Οδηγός προγραμματιστή" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
{{< blocks/products/pf/slr-element name="Αναφορές API" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Υποστήριξη προϊόντος" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Δωρεάν υποστήριξη" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Υποστήριξη επί πληρωμή" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Ιστολόγιο" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Γιατί Aspose.Medical for .NET;" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Λίστα πελατών" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Ιστορίες επιτυχίας" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
