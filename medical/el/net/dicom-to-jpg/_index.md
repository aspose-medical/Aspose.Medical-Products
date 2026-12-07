---
title: Μετατροπή DICOM σε JPG σε C# .NET | Aspose.Medical
weight: 7000
description: Μετατρέψτε DICOM σε JPG σε C# με μία κλήση. Ορίστε την ποιότητα JPEG, το παράθυρο (window) και το μέγεθος εικόνας, μετατρέψτε κάθε καρέ ενός αρχείου πολλαπλών καρέ και εγγράψτε σε αρχείο ή stream χωρίς καμία άλλη βιβλιοθήκη απεικόνισης.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Μετατροπή DICOM σε JPG σε .NET C#" h2="Αποθηκεύστε ένα καρέ DICOM ως αρχείο JPEG με μία κλήση. Η βιβλιοθήκη αποδίδει (render) το καρέ και κωδικοποιεί το JPEG η ίδια, ώστε το έργο να μη χρειάζεται καμία άλλη βιβλιοθήκη απεικόνισης." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM σε JPG με μία κλήση">}}

<p>Η βιβλιοθήκη <strong>Aspose.Medical for .NET</strong> μετατρέπει μια εικόνα DICOM σε αρχείο JPG με μία μέθοδο. Η μέθοδος <code>DicomFile.SaveImage</code> αποδίδει το καρέ όπως το εμφανίζει ένα πρόγραμμα προβολής και εγγράφει η ίδια το αρχείο JPEG. Η μέθοδος είναι διαθέσιμη από την έκδοση 26.11 και καταργεί τα <code>System.Drawing</code>, SkiaSharp, ImageSharp και κάθε άλλη βιβλιοθήκη απεικόνισης από τη μετατροπή.</p>

<div class="codeblock" id="code">
 <h3>Μετατροπή αρχείου DICOM σε JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>Η επέκταση της διαδρομής επιλέγει τη μορφή. Τα <code>.jpg</code> και <code>.jpeg</code> παράγουν ένα baseline JPEG με κεφαλίδα JFIF σε ποιότητα 90, το οποίο διαβάζεται από κάθε πρόγραμμα περιήγησης και προβολής εικόνων. Τυχόν υπάρχον αρχείο στη διαδρομή αντικαθίσταται.</p>

<p>Πριν κωδικοποιηθεί το καρέ, ο μηχανισμός απόδοσης εκτελεί την εργασία που κάνει ένα πρόγραμμα προβολής DICOM:</p>

<ul>
<li>Αποκωδικοποιεί τα δεδομένα pixel του αρχείου: ασυμπίεστα, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL ή RLE.</li>
<li>Εφαρμόζει το Modality LUT ή το rescale slope και intercept, και στη συνέχεια το παράθυρο (window) που είναι αποθηκευμένο στο αρχείο.</li>
<li>Διαχειρίζεται τη φωτομετρική ερμηνεία (photometric interpretation): MONOCHROME1 και MONOCHROME2, RGB, YBR και PALETTE COLOR.</li>
<li>Σχεδιάζει τα επίπεδα επικάλυψης (overlay planes) του αρχείου.</li>
</ul>

<p>Όλα αυτά είναι διαχειριζόμενος κώδικας C# μέσα στο μοναδικό assembly του πακέτου, επομένως η ίδια κλήση λειτουργεί σε Windows, Linux και σε container.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Ορισμός ποιότητας JPEG">}}

<p>Για να επιλέξετε το μέγεθος του αρχείου, περάστε ένα <code>JpegImageEncoder</code> με τις ρυθμίσεις σας. Όταν δίνεται ένας κωδικοποιητής, αυτός καθορίζει τη μορφή και η επέκταση της διαδρομής είναι ελεύθερη.</p>

<div class="codeblock" id="code">
 <h3>Αποθήκευση καρέ DICOM ως JPG με επιλεγμένη ποιότητα - C#</h3>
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
<th>Ιδιότητα</th>
<th>Τιμές</th>
<th>Προεπιλογή</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>Από 1 (μικρότερο αρχείο) έως 100 (καλύτερη εικόνα)</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code> ή <code>Ratio420</code>· εφαρμόζεται σε έγχρωμες εικόνες</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>Όταν είναι <code>true</code>, μια εικόνα χωρίς χρώμα εγγράφεται με μία συνιστώσα αντί για τρεις</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>Οι περισσότερες εικόνες DICOM είναι κλίμακας του γκρι. Με το <code>DetectGrayscale</code>, ο κωδικοποιητής τις εγγράφει ως αρχεία JPEG μίας συνιστώσας, τα οποία είναι μικρότερα από την ίδια εικόνα αποθηκευμένη ως έγχρωμη.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Δημιουργία μικρογραφιών και προεπισκοπήσεων">}}

<p>Το JPG είναι η συνήθης μορφή για μια λίστα μελετών, μια αναφορά ή μια ιστοσελίδα, και αυτά τα σημεία σπάνια χρειάζονται την πλήρη ανάλυση. Το <code>RenderOptions.Viewport</code> κλιμακώνει το καρέ ώστε να χωράει στο μέγεθος που δίνετε, διατηρώντας τον λόγο διαστάσεών του.</p>

<div class="codeblock" id="code">
 <h3>Δημιουργία μικρογραφίας JPG μιας εικόνας DICOM - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>Ένα καρέ 512 x 400 γίνεται μικρογραφία 256 x 200. Οι επικαλύψεις (overlays) κλιμακώνονται μαζί με την εικόνα.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Επιλογή παραθύρου (Window) για εικόνες CT και MR">}}

<p>Μια εικόνα CT ή MR αποθηκεύει περισσότερα επίπεδα του γκρι από όσα μπορεί να εμφανίσει μια οθόνη ή ένα JPG, επομένως το παράθυρο καθορίζει ποιο μέρος του εύρους γίνεται ορατό. Από προεπιλογή, ο μηχανισμός απόδοσης χρησιμοποιεί το παράθυρο που είναι αποθηκευμένο στο αρχείο. Ορίστε το <code>RenderOptions.Window</code> για να χρησιμοποιήσετε το δικό σας κέντρο παραθύρου (window center) και πλάτος παραθύρου (window width):</p>

<div class="codeblock" id="code">
 <h3>Μετατροπή τομής CT σε JPG με παράθυρο πνεύμονα - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p>Η <a href="/medical/net/dicom-to-png/">σελίδα DICOM σε PNG</a> παρουσιάζει τα συνήθη παράθυρα CT, τα παράθυρα που είναι αποθηκευμένα στο αρχείο και τις επιλογές επικάλυψης. Οι ίδιες επιλογές ισχύουν και για το JPG.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Μετατροπή κάθε καρέ ενός αρχείου DICOM πολλαπλών καρέ">}}

<p>Οι βρόχοι υπερήχων, οι ακολουθίες αγγειογραφίας και τα ενισχυμένα αντικείμενα CT και MR περιέχουν πολλά καρέ σε ένα αρχείο. Η μέθοδος <code>SaveImages</code> εγγράφει ένα JPG ανά καρέ και επιστρέφει τις διαδρομές των αρχείων:</p>

<div class="codeblock" id="code">
 <h3>Μετατροπή αρχείου DICOM πολλαπλών καρέ σε αρχεία JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>Ο αριθμός καρέ στο όνομα αρχείου ξεκινά από 1 και συμπληρώνεται με μηδενικά, ώστε τα αρχεία να ταξινομούνται με τη σειρά των καρέ. Για να μετατρέψετε ένα μεμονωμένο καρέ, περάστε τον δείκτη του με βάση το μηδέν: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Εγγραφή του JPG σε Stream">}}

<p>Μια διαδικτυακή εφαρμογή δεν χρειάζεται αρχείο στον δίσκο. Οι μέθοδοι <code>SaveImage</code> και <code>SaveImageAsync</code> εγγράφουν επίσης σε οποιοδήποτε stream, για παράδειγμα στο σώμα μιας απόκρισης HTTP ή σε ένα blob σε αποθήκευση cloud. Το stream παραμένει ανοιχτό μετά την κλήση.</p>

<div class="codeblock" id="code">
 <h3>Εγγραφή προεπισκόπησης JPG ενός αρχείου DICOM σε stream - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Τι περιέχει το αρχείο JPG">}}

<p>Το JPG είναι μια εικόνα του καρέ για προβολή από ανθρώπους. Δεν αποτελεί αντίγραφο των δεδομένων pixel του DICOM:</p>

<ul>
<li>Διαθέτει 8 bit ανά δείγμα. Τα 12 ή 16 bit που αποθηκεύει μια εικόνα CT, MR ή ακτινογραφίας μειώνονται στα 256 επίπεδα του επιλεγμένου παραθύρου.</li>
<li>Η συμπίεση JPEG είναι απωλεστική σε κάθε ρύθμιση ποιότητας.</li>
<li>Τα χαρακτηριστικά ασθενούς και μελέτης του αρχείου DICOM δεν εγγράφονται στο JPG.</li>
<li>Ο κωδικοποιητής JPEG δέχεται το πολύ 65500 pixel σε κάθε πλευρά, επομένως ένα μεγαλύτερο καρέ χρειάζεται viewport ή άλλη μορφή.</li>
</ul>

<p>Χρησιμοποιήστε JPG για προεπισκοπήσεις, αναφορές, εκπαιδευτικό υλικό και ιστοσελίδες. Όταν κάθε pixel του αποδοθέντος καρέ πρέπει να παραμείνει ως έχει, αποθηκεύστε ένα <a href="/medical/net/dicom-to-png/">PNG</a>. Όταν έχουν σημασία οι ίδιες οι αποθηκευμένες τιμές, διατηρήστε τα δεδομένα σε DICOM.</p>

<p>Χωρίς άδεια χρήσης, η βιβλιοθήκη λειτουργεί σε λειτουργία αξιολόγησης και σχεδιάζει ένα υδατογράφημα σε κάθε εικόνα. Μια <a href="https://purchase.aspose.com/temporary-license">προσωρινή άδεια χρήσης</a> το αφαιρεί για δοκιμαστική χρήση.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Αρχείο JPG ή JPEG εντός DICOM">}}

<p>Η φράση «DICOM σε JPG» έχει δύο σημασίες και απαιτούν διαφορετικές κλήσεις:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Χρειάζεστε</th>
<th>Αποτέλεσμα</th>
<th>Κλήση</th>
</tr>
</thead>
<tbody>
<tr><td>Μια εικόνα για πρόγραμμα περιήγησης, αναφορά ή e-mail</td><td>Ένα αρχείο <code>.jpg</code> χωρίς χαρακτηριστικά DICOM</td><td><code>SaveImage</code>, αυτή η σελίδα</td></tr>
<tr><td>Ένα μικρότερο αρχείο DICOM που εξακολουθεί να δέχεται ένα PACS</td><td>Ένα αρχείο <code>.dcm</code> με δεδομένα pixel συμπιεσμένα με JPEG και όλα τα χαρακτηριστικά</td><td><code>Transcode</code>, δείτε τη <a href="/medical/net/dicom-transfer-syntax-conversion/">μετατροπή συντακτικού μεταφοράς (transfer syntax conversion)</a></td></tr>
</tbody>
</table>

<p>Η μέθοδος <code>SaveImage</code> εγγράφει και άλλες μορφές εικόνας με τον ίδιο τρόπο: τα <code>.png</code>, <code>.bmp</code> και <code>.jxl</code> (JPEG XL) επιλέγονται από την επέκταση της διαδρομής, όπως το <code>.jpg</code>.</p>

<p>Για την αντίθετη κατεύθυνση, μια φωτογραφία ή σάρωση JPG αποθηκευμένη σε αρχείο DICOM, δείτε το <a href="/medical/net/jpg-to-dicom/">JPG σε DICOM</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Εκπαιδευτικοί πόροι" tabId="resources" >}}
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
