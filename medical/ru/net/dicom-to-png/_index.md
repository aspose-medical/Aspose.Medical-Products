---
title: Конвертация DICOM в PNG на C# .NET | Aspose.Medical
weight: 11000
description: Конвертация DICOM в PNG на C#. Файлы PNG без потерь для отрисованного кадра, в градациях серого или цветные, с вашим собственным окном КТ, с включенными или отключенными наложениями и по одному файлу на кадр многокадрового изображения.
aliases:
  - /ru/net/dicom-to-tiff/
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Конвертация DICOM в PNG на .NET C#" h2="Сохраняйте кадры DICOM как файлы PNG без потерь за один вызов. Кадр в градациях серого становится PNG в градациях серого, а библиотека записывает файл без каких-либо других библиотек обработки изображений." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM в PNG за один вызов">}}

<p><strong>Aspose.Medical for .NET</strong> отрисовывает кадр DICOM и записывает его как файл PNG с помощью одного метода — <code>DicomFile.SaveImage</code>. Кодировщик PNG является частью библиотеки начиная с версии 26.11, поэтому для конвертации не требуются <code>System.Drawing</code>, SkiaSharp или ImageSharp.</p>

<div class="codeblock" id="code">
 <h3>Конвертация файла DICOM в PNG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Render the first frame and save it as a PNG file
dicomFile.SaveImage("ct_slice.png");</code></pre>
</div>

<p>PNG не использует сжатие с потерями, поэтому файл содержит ровно те пиксели, которые создал рендерер: никаких блочных артефактов вокруг мелких структур, четкий текст наложений и чистые края для анализа изображений. Кадр без цвета записывается как 8-битный PNG в градациях серого, а цветной кадр, например цветное допплеровское УЗИ или фотография, — как 8-битный RGB PNG.</p>

<p>Рендерер декодирует пиксельные данные любого поддерживаемого библиотекой синтаксиса передачи, применяет Modality LUT и окно, обрабатывает фотометрическую интерпретацию и отрисовывает наложения. В разделах ниже показано, как управлять каждым из этих шагов.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Отрисовка окон КТ в PNG">}}

<p>Окно выбирает диапазон значений, который становится видимым. Один срез КТ дает совершенно разные изображения при мягкотканном, легочном и костном окне, а <code>RenderOptions.Window</code> задает окно для каждого сохраняемого файла:</p>

<div class="codeblock" id="code">
 <h3>Сохранение одного среза КТ в PNG с тремя окнами - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// VoiWindow(center, width), in Hounsfield units for CT
dicomFile.SaveImage("soft_tissue.png", options: new RenderOptions { Window = new VoiWindow(40, 400) });
dicomFile.SaveImage("lung.png", options: new RenderOptions { Window = new VoiWindow(-600, 1500) });
dicomFile.SaveImage("bone.png", options: new RenderOptions { Window = new VoiWindow(400, 1800) });</code></pre>
</div>

<p>Настройки окна, которые обычно предлагает радиологическое ПО для КТ:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Ткань</th>
<th>Центр окна (Window Center)</th>
<th>Ширина окна (Window Width)</th>
</tr>
</thead>
<tbody>
<tr><td>Мягкие ткани</td><td>40</td><td>400</td></tr>
<tr><td>Легкие</td><td>&minus;600</td><td>1500</td></tr>
<tr><td>Кости</td><td>400</td><td>1800</td></tr>
<tr><td>Головной мозг</td><td>40</td><td>80</td></tr>
<tr><td>Печень</td><td>60</td><td>150</td></tr>
<tr><td>Средостение</td><td>50</td><td>350</td></tr>
</tbody>
</table>

<p>Окно применяется после Modality LUT, поэтому центр и ширина задаются в единицах атрибута Window Center файла. Третий аргумент <code>VoiWindow</code> выбирает функцию стандарта DICOM: <code>VoiLutFunction.Linear</code> (по умолчанию), <code>LinearExact</code> или <code>Sigmoid</code>. Окно изменяет только изображения в градациях серого.</p>

<p>Файл может хранить несколько собственных окон. <code>WindowIndex</code> выбирает одно из них по его позиции:</p>

<div class="codeblock" id="code">
 <h3>Использование второго окна, сохраненного в файле DICOM - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_slice.dcm");

// Zero-based index of the stored Window Center and Window Width pair
RenderOptions options = new() { WindowIndex = 1 };

dicomFile.SaveImage("second_window.png", options: options);</code></pre>
</div>

<p>Рендеринг выбрасывает <code>MedicalApiException</code>, если файл не хранит окно по этому индексу. Без этих параметров рендерер использует VOI LUT или первое окно файла. Когда файл не хранит ни того, ни другого, изображение с более чем 8 сохраненными битами отрисовывается от наименьшего до наибольшего значения кадра.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Показ или скрытие наложений DICOM">}}

<p>Плоскости наложений содержат аннотации, измерения и области интереса. По умолчанию рендерер рисует их белым цветом. Скройте их для анализа изображений или выберите цвет, который выделяется на изображении:</p>

<div class="codeblock" id="code">
 <h3>Конвертация DICOM в PNG с наложениями и без них - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Конвертация многокадрового файла DICOM в файлы PNG">}}

<p><code>SaveImages</code> записывает по одному PNG на кадр. Асинхронная версия принимает токен отмены, который необходим для длинной серии или сервиса:</p>

<div class="codeblock" id="code">
 <h3>Сохранение каждого кадра файла DICOM в PNG - C#</h3>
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

<p>Файлы записываются по одному кадру за раз. Чтобы конвертировать один кадр, вызовите <code>SaveImage</code> с его индексом, отсчитываемым от нуля: <code>dicomFile.SaveImage("frame_10.png", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Уровень сжатия PNG и тип цвета">}}

<p>Передайте <code>PngImageEncoder</code>, чтобы изменить способ записи PNG. Пиксели одинаковы при любом уровне сжатия; отличаются только размер файла и время.</p>

<div class="codeblock" id="code">
 <h3>Сохранение кадра DICOM в PNG с настройками кодировщика - C#</h3>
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

<p>Оставьте <code>DetectGrayscale</code> со значением по умолчанию <code>true</code>, чтобы получать одноканальные файлы PNG для кадров в градациях серого. Установите значение <code>false</code>, если следующий шаг вашего конвейера ожидает ввод RGB для каждого файла.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Отрисовка один раз, сохранение в нескольких форматах">}}

<p><code>SaveImage</code> отрисовывает кадр при каждом вызове. Когда один кадр нужен в нескольких форматах, отрисуйте его один раз с помощью <code>RenderImage</code> и сохраняйте изображение столько раз, сколько нужно:</p>

<div class="codeblock" id="code">
 <h3>Сохранение одного отрисованного кадра в PNG, JPG и JPEG XL - C#</h3>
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

<p>Тот же вызов записывает файлы <code>.bmp</code>. Отрисованное изображение также предоставляет прямой доступ к своим пикселям через <code>CopyPixelsTo</code> и <code>AccessPixelRows</code> для случаев, когда с ними работает ваш собственный код.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Что содержит файл PNG">}}

<p>PNG — это копия без потерь отрисованного кадра, то есть изображения, которое просмотрщик показывает с выбранным окном. Он имеет 8 бит на сэмпл. Изображение КТ, МРТ или рентгена хранит 12 или 16 бит, и значения за пределами окна не попадают в PNG. Файл также не содержит атрибутов пациента или исследования и не имеет прозрачности.</p>

<p>По этой причине PNG подходит для отчетов, публикаций, учебных материалов, веб-страниц и входных данных для анализа изображений, который работает с 8-битными картинками. Когда нужны сами сохраненные значения, например для измерений в единицах Хаунсфилда, храните данные в DICOM. На <a href="/medical/net/dicom-transfer-syntax-conversion/">странице конвертации синтаксиса передачи</a> показано, как уменьшить файл DICOM без потери ни одного бита.</p>

<p>Без лицензии библиотека работает в пробном режиме и рисует водяной знак на каждом изображении. <a href="https://purchase.aspose.com/temporary-license">Временная лицензия</a> убирает его на время тестирования.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="PNG или JPG для изображений DICOM">}}

<table class="table table-bordered">
<thead>
<tr>
<th>Вопрос</th>
<th>PNG</th>
<th>JPG</th>
</tr>
</thead>
<tbody>
<tr><td>Сохраняется ли отрисованный кадр пиксель в пиксель?</td><td>Да, PNG без потерь</td><td>Нет, JPEG с потерями при любом качестве</td></tr>
<tr><td>Насколько велик файл?</td><td>Больше</td><td>Меньше, и вы выбираете качество</td></tr>
<tr><td>Хранится ли кадр в градациях серого с одним каналом?</td><td>Да</td><td>Да</td></tr>
<tr><td>Где это подходит?</td><td>Отчеты, публикации, анализ изображений, наложения с мелким текстом</td><td>Миниатюры, предпросмотры, веб-страницы</td></tr>
</tbody>
</table>

<p>Оба формата создаются одним и тем же рендерером, поэтому параметры окна, наложения и области просмотра на этой странице работают для обоих. На <a href="/medical/net/dicom-to-jpg/">странице DICOM в JPG</a> рассматриваются настройки качества JPEG, миниатюры и запись в поток.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< blocks/products/pf/support-learning-resources >}}
{{< blocks/products/pf/slr-tab tabTitle="Обучающие ресурсы" tabId="resources" >}}
{{< blocks/products/pf/slr-element name="Документация" href="https://docs.aspose.com/medical/net/" >}}
{{< blocks/products/pf/slr-element name="Руководство разработчика" href="https://docs.aspose.com/medical/net/developer-guide/converting-dicom-to-images/" >}}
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
