---
title: Μετατροπή DICOM σε PNG σε C# .NET | Aspose.Medical
weight: 11000
description: Μετατροπή DICOM σε PNG σε C#. Μη απωλεστικά αρχεία PNG του αποδοθέντος καρέ, σε κλίμακα του γκρι ή έγχρωμα, με το δικό σας παράθυρο CT, με ενεργά ή ανενεργά overlays και ένα αρχείο ανά καρέ για εικόνες πολλαπλών καρέ.
aliases:
  - /el/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Μετατροπή DICOM σε PNG σε .NET C#" h2="Αποθηκεύστε καρέ DICOM ως μη απωλεστικά αρχεία PNG με μία κλήση. Ένα καρέ σε κλίμακα του γκρι γίνεται PNG σε κλίμακα του γκρι και η βιβλιοθήκη εγγράφει το αρχείο χωρίς καμία άλλη βιβλιοθήκη επεξεργασίας εικόνας." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM σε PNG με μία κλήση">}}

<p>Η βιβλιοθήκη <strong>Aspose.Medical for .NET</strong> αποδίδει ένα καρέ DICOM και το εγγράφει ως αρχείο PNG με μία μέθοδο, την <code>DicomFile.SaveImage</code>. Ο κωδικοποιητής PNG αποτελεί μέρος της βιβλιοθήκης από την έκδοση 26.11, επομένως η μετατροπή δεν απαιτεί <code>System.Drawing</code>, SkiaSharp ή ImageSharp.</p>

<div class="codeblock" id="code">
 <h3>Μετατροπή αρχείου DICOM σε PNG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>Το PNG είναι μη απωλεστικό, επομένως το αρχείο διατηρεί ακριβώς τα εικονοστοιχεία που παρήγαγε ο μηχανισμός απόδοσης: χωρίς τεχνουργήματα συμπίεσης γύρω από λεπτές δομές, με ευκρινές κείμενο overlay και καθαρά περιγράμματα για ανάλυση εικόνας. Ένα καρέ χωρίς χρώμα εγγράφεται ως PNG 8-bit σε κλίμακα του γκρι, ενώ ένα έγχρωμο καρέ, για παράδειγμα ένα έγχρωμο υπερηχογράφημα Doppler ή μια φωτογραφία, ως PNG 8-bit RGB.</p>

<p>Ο μηχανισμός απόδοσης αποκωδικοποιεί τα δεδομένα εικονοστοιχείων οποιασδήποτε transfer syntax υποστηρίζει η βιβλιοθήκη, εφαρμόζει το Modality LUT και το παράθυρο, διαχειρίζεται τη photometric interpretation και σχεδιάζει τα overlays. Οι παρακάτω ενότητες δείχνουν πώς να ελέγχετε καθένα από αυτά τα βήματα.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Απόδοση παραθύρων CT σε PNG">}}

<p>Το παράθυρο επιλέγει το εύρος τιμών που γίνεται ορατό. Μία τομή CT δίνει πολύ διαφορετικές εικόνες με παράθυρο μαλακών μορίων, πνεύμονα και οστών, και η ιδιότητα <code>RenderOptions.Window</code> ορίζει το παράθυρο για κάθε αρχείο που αποθηκεύετε:</p>

<div class="codeblock" id="code">
 <h3>Αποθήκευση μίας τομής CT ως PNG με τρία παράθυρα - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>Ρυθμίσεις παραθύρου που προσφέρει συνήθως το λογισμικό ακτινολογίας για CT:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Ιστός</th>
<th>Κέντρο παραθύρου</th>
<th>Εύρος παραθύρου</th>
</tr>
</thead>
<tbody>
<tr><td>Μαλακά μόρια</td><td>40</td><td>400</td></tr>
<tr><td>Πνεύμονας</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>Οστά</td><td>400</td><td>1800</td></tr>
<tr><td>Εγκέφαλος</td><td>40</td><td>80</td></tr>
<tr><td>Ήπαρ</td><td>60</td><td>150</td></tr>
<tr><td>Μεσοθωράκιο</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>Το παράθυρο εφαρμόζεται μετά το Modality LUT, επομένως το κέντρο και το εύρος εκφράζονται στις μονάδες του χαρακτηριστικού Window Center του αρχείου. Ένα τρίτο όρισμα της <code>VoiWindow</code> επιλέγει τη συνάρτηση του προτύπου DICOM: <code>VoiLutFunction.Linear</code> (η προεπιλογή), <code>LinearExact</code> ή <code>Sigmoid</code>. Το παράθυρο μεταβάλλει μόνο εικόνες σε κλίμακα του γκρι.</p>

<p>Ένα αρχείο μπορεί να αποθηκεύει πολλά δικά του παράθυρα. Η ιδιότητα <code>WindowIndex</code> επιλέγει ένα από αυτά βάσει της θέσης του:</p>

<div class="codeblock" id="code">
 <h3>Χρήση του δεύτερου παραθύρου που είναι αποθηκευμένο στο αρχείο DICOM - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>Η απόδοση εγείρει <code>MedicalApiException</code> όταν το αρχείο δεν αποθηκεύει παράθυρο σε αυτόν τον δείκτη. Χωρίς αυτές τις επιλογές, ο μηχανισμός απόδοσης χρησιμοποιεί το VOI LUT ή το πρώτο παράθυρο του αρχείου. Όταν το αρχείο δεν αποθηκεύει κανένα από τα δύο, μια εικόνα με περισσότερα από 8 αποθηκευμένα bit αποδίδεται από τη μικρότερη έως τη μεγαλύτερη τιμή του καρέ.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Εμφάνιση ή απόκρυψη DICOM Overlays">}}

<p>Τα επίπεδα overlay περιέχουν επισημειώσεις, μετρήσεις και περιοχές ενδιαφέροντος. Ο μηχανισμός απόδοσης τα σχεδιάζει σε λευκό χρώμα από προεπιλογή. Αποκρύψτε τα για ανάλυση εικόνας ή επιλέξτε ένα χρώμα που ξεχωρίζει στην εικόνα:</p>

<div class="codeblock" id="code">
 <h3>Μετατροπή DICOM σε PNG με και χωρίς overlays - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Μετατροπή αρχείου DICOM πολλαπλών καρέ σε αρχεία PNG">}}

<p>Η <code>SaveImages</code> εγγράφει ένα PNG ανά καρέ. Η ασύγχρονη έκδοση δέχεται ένα cancellation token, το οποίο χρειάζεται μια μεγάλη σειρά εικόνων ή μια υπηρεσία:</p>

<div class="codeblock" id="code">
 <h3>Αποθήκευση κάθε καρέ ενός αρχείου DICOM ως PNG - C#</h3>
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

<p>Τα αρχεία εγγράφονται ένα καρέ τη φορά. Για να μετατρέψετε ένα μεμονωμένο καρέ, καλέστε την <code>SaveImage</code> με τον δείκτη του με βάση το μηδέν: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Επίπεδο συμπίεσης PNG και τύπος χρώματος">}}

<p>Περάστε ένα <code>PngImageEncoder</code> για να αλλάξετε τον τρόπο εγγραφής του PNG. Τα εικονοστοιχεία είναι ίδια σε κάθε επίπεδο συμπίεσης· μόνο το μέγεθος του αρχείου και ο χρόνος διαφέρουν.</p>

<div class="codeblock" id="code">
 <h3>Αποθήκευση καρέ DICOM ως PNG με ρυθμίσεις κωδικοποιητή - C#</h3>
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

<p>Αφήστε την <code>DetectGrayscale</code> στην προεπιλεγμένη τιμή <code>true</code> για να λαμβάνετε αρχεία PNG ενός καναλιού για καρέ σε κλίμακα του γκρι. Ορίστε την σε <code>false</code> όταν το επόμενο βήμα της ροής εργασίας σας αναμένει είσοδο RGB για κάθε αρχείο.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Απόδοση μία φορά, αποθήκευση σε πολλές μορφές">}}

<p>Η <code>SaveImage</code> αποδίδει το καρέ σε κάθε κλήση. Όταν ένα καρέ χρειάζεται σε πολλές μορφές, αποδώστε το μία φορά με την <code>RenderImage</code> και αποθηκεύστε την εικόνα όσες φορές χρειάζεστε:</p>

<div class="codeblock" id="code">
 <h3>Αποθήκευση ενός αποδοθέντος καρέ ως PNG, JPG και JPEG XL - C#</h3>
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

<p>Η ίδια κλήση εγγράφει αρχεία <code>.bmp</code>. Η αποδοθείσα εικόνα παρέχει επίσης άμεση πρόσβαση στα εικονοστοιχεία της μέσω των <code>CopyPixelsTo</code> και <code>AccessPixelRows</code>, για τις περιπτώσεις όπου ο δικός σας κώδικας επεξεργάζεται αυτά τα δεδομένα.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Τι περιέχει το αρχείο PNG">}}

<p>Το PNG είναι ένα μη απωλεστικό αντίγραφο του αποδοθέντος καρέ, δηλαδή της εικόνας που εμφανίζει ένα πρόγραμμα προβολής με το επιλεγμένο παράθυρο. Διαθέτει 8 bit ανά δείγμα. Μια εικόνα CT, MR ή ακτινογραφίας αποθηκεύει 12 ή 16 bit και οι τιμές εκτός του παραθύρου δεν περιλαμβάνονται στο PNG. Το αρχείο δεν περιέχει επίσης χαρακτηριστικά ασθενούς ή μελέτης και δεν έχει διαφάνεια.</p>

<p>Για αυτόν τον λόγο, ένα PNG είναι κατάλληλο για αναφορές, δημοσιεύσεις, εκπαιδευτικά αρχεία, ιστοσελίδες και ως είσοδος για ανάλυση εικόνας που λειτουργεί σε εικόνες 8-bit. Όταν απαιτούνται οι ίδιες οι αποθηκευμένες τιμές, για παράδειγμα για μετρήσεις σε μονάδες Hounsfield, διατηρήστε τα δεδομένα σε DICOM. Η <a href="/medical/net/dicom-transfer-syntax-conversion/">σελίδα μετατροπής transfer syntax</a> δείχνει πώς να μειώσετε το μέγεθος ενός αρχείου DICOM χωρίς απώλεια ούτε ενός bit.</p>

<p>Χωρίς άδεια χρήσης, η βιβλιοθήκη λειτουργεί σε λειτουργία αξιολόγησης και σχεδιάζει ένα υδατογράφημα σε κάθε εικόνα. Μια <a href="https://purchase.aspose.com/temporary-license">προσωρινή άδεια χρήσης</a> το αφαιρεί για δοκιμαστική χρήση.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG ή JPG για εικόνες DICOM">}}

<table class="table table-bordered">
<thead>
<tr>
<th>Ερώτηση</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>Διατηρείται το αποδοθέν καρέ εικονοστοιχείο προς εικονοστοιχείο;</td><td>Ναι, το PNG είναι μη απωλεστικό</td><td>Όχι, το JPEG είναι απωλεστικό σε κάθε ποιότητα</td></tr>
<tr><td>Πόσο μεγάλο είναι το αρχείο;</td><td>Μεγαλύτερο</td><td>Μικρότερο και επιλέγετε την ποιότητα</td></tr>
<tr><td>Αποθηκεύεται ένα καρέ σε κλίμακα του γκρι με ένα κανάλι;</td><td>Ναι</td><td>Ναι</td></tr>
<tr><td>Πού ταιριάζει;</td><td>Αναφορές, δημοσιεύσεις, ανάλυση εικόνας, overlays με λεπτό κείμενο</td><td>Μικρογραφίες, προεπισκοπήσεις, ιστοσελίδες</td></tr>
</tbody>
</table>

<p>Και οι δύο μορφές προέρχονται από τον ίδιο μηχανισμό απόδοσης, επομένως οι επιλογές παραθύρου, overlay και viewport σε αυτή τη σελίδα λειτουργούν και για τις δύο. Η <a href="/medical/net/dicom-to-jpg/">σελίδα DICOM σε JPG</a> καλύπτει τις ρυθμίσεις ποιότητας JPEG, τις μικρογραφίες και την εγγραφή σε stream.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Πόροι εκμάθησης" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Τεκμηρίωση" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Οδηγός προγραμματιστή" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
{{< blocks/products/pf/slr-element name="Αναφορές API" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Υποστήριξη προϊόντος" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Δωρεάν υποστήριξη" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Επί πληρωμή υποστήριξη" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Ιστολόγιο" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Γιατί Aspose.Medical for .NET;" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Λίστα πελατών" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Ιστορίες επιτυχίας" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
