---
title: Конвертация JPG в DICOM на C# .NET | Aspose.Medical
weight: 8000
description: Конвертируйте JPG в DICOM на C#. Сохраняйте фотографии или сканы JPEG в файл DICOM Secondary Capture без повторного сжатия и добавляйте атрибуты пациента и исследования.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Конвертация JPG в DICOM на .NET C#" h2="Поместите фотографию или скан JPG в файл DICOM Secondary Capture. Данные JPEG записываются в файл без изменений, поэтому изображение ничего не теряет, а размер файла остаётся небольшим." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="JPG в DICOM без повторного сжатия">}}

<p><strong>Aspose.Medical for .NET</strong> создаёт файл DICOM из файла JPG на C# без использования других библиотек обработки изображений. DICOM может содержать пиксельные данные со сжатием JPEG, поэтому байты файла JPG становятся пиксельными данными файла DICOM без изменений. Изображение не декодируется и не кодируется повторно: просмотрщик отображает те же пиксели, что и в JPG, а размер файла DICOM примерно на один килобайт больше, чем у JPG.</p>

<p>Файл JPG содержит только изображение. Файл DICOM также указывает, что это за изображение и как оно хранится. В примере создаётся изображение Secondary Capture — объект DICOM для снимков, полученных не со сканера: фотографий кожи или ран, снимков эндоскопии, отсканированных плёнок и документов.</p>

<div class="codeblock" id="code">
 <h3>Конвертация файла JPG в DICOM - C#</h3>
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

<p>Атрибуты, описывающие изображение, должны соответствовать файлу JPG. Задайте их для вашего изображения:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Свойство</th>
<th>Цветной JPG</th>
<th>Оттенки серого JPG</th>
</tr>
</thead>
<tbody>
<tr><td><code>Width</code>, <code>Height</code></td><td>Размер изображения в пикселях</td><td>Размер изображения в пикселях</td></tr>
<tr><td><code>SamplesPerPixel</code></td><td>3</td><td>1</td></tr>
<tr><td><code>PhotometricInterpretation</code></td><td><code>YbrFull422</code> или <code>YbrFull</code>, если JPG сохранён без цветовой субдискретизации</td><td><code>Monochrome2</code></td></tr>
<tr><td><code>PlanarConfiguration</code></td><td><code>Interleaved</code></td><td>Не задано</td></tr>
</tbody>
</table>

<p>Некоторые получатели DICOM принимают только несжатые пиксельные данные. Метод <code>dicomFile.Transcode(TransferSyntax.ExplicitVrLittleEndian)</code> возвращает несжатую копию файла, а на странице <a href="/medical/net/dicom-transfer-syntax-conversion/">преобразование синтаксиса передачи</a> показаны другие форматы.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Добавление атрибутов пациента и исследования">}}

<p>PACS регистрирует изображение по атрибутам пациента и исследования. Добавьте их в набор данных перед сохранением файла:</p>

<div class="codeblock" id="code">
 <h3>Добавление атрибутов пациента и исследования - C#</h3>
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

<p>Задайте <code>SpecificCharacterSet</code> перед текстовыми значениями. Без этого файл использует набор символов DICOM по умолчанию, и буквы за пределами ASCII сохраняются как знаки вопроса. Даты используют формат DICOM <code>yyyyMMdd</code>, а время — формат <code>HHmmss</code>.</p>

<p>Если изображение относится к уже существующему исследованию, укажите для него Study Instance UID и атрибуты пациента этого исследования. Тогда PACS отобразит изображение в том же исследовании как новую серию.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Что нужно знать о файлах JPG">}}

<ul>
<li><strong>Только Baseline JPEG.</strong> Синтаксис передачи JPEG Baseline поддерживает базовый JPEG с 8 битами на отсчёт — именно такой формат записывают камеры, телефоны и сканеры. Пример не проверяет файл, поэтому сначала сохраните прогрессивный JPEG, который часто встречается на веб-сайтах, или CMYK JPEG как базовый JPEG.</li>
<li><strong>Ориентация.</strong> Телефон или камера могут сохранить изображение повёрнутым набок и записать угол поворота в данные Exif. Просмотрщики DICOM не читают Exif, поэтому отображают такое изображение повёрнутым. Поверните изображение перед конвертацией.</li>
<li><strong>Данные Exif остаются в файле.</strong> Поток JPEG сохраняется целиком вместе с блоком Exif: датой, устройством и иногда координатами GPS. <a href="/medical/net/anonymization/">Анонимизация DICOM</a> изменяет атрибуты DICOM и не затрагивает этот блок, поэтому сначала удалите его из JPG, если файл должен быть анонимным.</li>
<li><strong>Изображение остаётся с потерями.</strong> Сохранение JPG в DICOM не восстанавливает детали, утраченные при сжатии JPEG, ни в одном синтаксисе передачи.</li>
</ul>

<p>Чтобы проверить результат, откройте файл с помощью <code>DicomFile.Open</code> и отрисуйте его, как показано на странице <a href="/medical/net/dicom-to-png/">DICOM в PNG</a>. Чтобы сохранить его в PACS, отправьте его с помощью C-STORE (<a href="/medical/net/dicom-networking/">сетевое взаимодействие DICOM</a>) или STOW-RS (<a href="/medical/net/dicomweb-client/">клиент DICOMweb</a>).</p>

<p>Без лицензии библиотека работает в ознакомительном режиме: она заменяет имя пациента, идентификатор пациента и атрибуты оборудования сообщением о лицензии, а транскодирование недоступно. <a href="https://purchase.aspose.com/temporary-license">Временная лицензия</a> снимает эти ограничения на время тестирования.</p>

<p>Для обратного преобразования — получения изображения JPG из снимка DICOM — см. <a href="/medical/net/dicom-to-jpg/">DICOM в JPG</a>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Учебные ресурсы" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Документация" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Руководство разработчика" href="https://docs.aspose.com/medical/net/developer-guide/create-dicom-file/" >}}
{{< blocks/products/pf/slr-element name="Справочник API" href="https://reference.aspose.com/medical/net/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Поддержка продукта" tabId="support" >}}
{{< blocks/products/pf/slr-element name="Бесплатная поддержка" href="https://forum.aspose.com/c/medical" >}}
{{< blocks/products/pf/slr-element name="Платная поддержка" href="https://helpdesk.aspose.com/" >}}
{{< blocks/products/pf/slr-element name="Блог" href="https://blog.aspose.com/category/medical/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< blocks/products/pf/slr-tab tabTitle="Почему Aspose.Medical for .NET?" tabId="success-stories" >}}
{{< blocks/products/pf/slr-element name="Список клиентов" href="https://company.aspose.com/customers" >}}
{{< blocks/products/pf/slr-element name="Истории успеха" href="https://company.aspose.com/customers/success-stories/" >}}
{{< /blocks/products/pf/slr-tab >}}

{{< /blocks/products/pf/support-learning-resources >}}

{{< blocks/products/pf/download-section downloadFreeTrialLink="https://downloads.aspose.com/medical/net" pricingInformationLink="https://purchase.aspose.com/pricing/medical/net" >}}

{{< /blocks/products/pf/main-wrap-class >}}
