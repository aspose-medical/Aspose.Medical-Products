---
title: Конвертация DICOM в JPG на C# .NET | Aspose.Medical
weight: 7000
description: Конвертируйте DICOM в JPG на C# одним вызовом. Задавайте качество JPEG, окно и размер изображения, конвертируйте каждый кадр многокадрового файла и записывайте в файл или поток без каких-либо других библиотек для работы с изображениями.
---

{{< blocks/products/pf/main-wrap-class >}}

{{< blocks/products/pf/upper-banner h1="Конвертация DICOM в JPG на .NET C#" h2="Сохраняйте кадр DICOM в файл JPEG одним вызовом. Библиотека самостоятельно выполняет рендеринг кадра и кодирование JPEG, поэтому проекту не требуются другие библиотеки для работы с изображениями." logoImageSrc="/medical/images/aspose_medical-brand.svg" pfName="Aspose.Medical" subTitlepfName="for .NET" downloadUrl="https://downloads.aspose.com/medical/net" >}}

{{< blocks/products/pf/main-container pfName="Aspose.Medical" subTitlepfName="for .NET" >}}

{{< blocks/products/pf/feature-page-section h2="DICOM в JPG одним вызовом">}}

<p><strong>Aspose.Medical for .NET</strong> конвертирует изображение DICOM в файл JPG одним методом. <code>DicomFile.SaveImage</code> выполняет рендеринг кадра так, как его отображает просмотрщик, и самостоятельно записывает файл JPEG. Метод доступен начиная с версии 26.11 и избавляет процесс конвертации от необходимости использовать <code>System.Drawing</code>, SkiaSharp, ImageSharp и любые другие библиотеки для работы с изображениями.</p>

<div class="codeblock" id="code">
 <h3>Конвертация файла DICOM в JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("chest_xray.dcm");

// Render the first frame and save it as a JPEG file
dicomFile.SaveImage("chest_xray.jpg");</code></pre>
</div>

<p>Расширение пути определяет формат. <code>.jpg</code> и <code>.jpeg</code> создают базовый JPEG с заголовком JFIF и качеством 90, который поддерживается любым браузером и просмотрщиком изображений. Существующий файл по указанному пути перезаписывается.</p>

<p>Перед кодированием кадра рендерер выполняет ту же работу, что и DICOM-просмотрщик:</p>

<ul>
<li>Декодирует пиксельные данные файла: несжатые, JPEG, JPEG-LS, JPEG 2000, HTJ2K, JPEG XL или RLE.</li>
<li>Применяет Modality LUT или параметры rescale slope и intercept, а затем окно (window), сохраненное в файле.</li>
<li>Обрабатывает фотометрическую интерпретацию: MONOCHROME1 и MONOCHROME2, RGB, YBR и PALETTE COLOR.</li>
<li>Отрисовывает плоскости наложения (overlay planes) файла.</li>
</ul>

<p>Все это реализовано в виде управляемого кода C# внутри одной сборки пакета, поэтому один и тот же вызов работает в Windows, Linux и в контейнере.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Настройка качества JPEG">}}

<p>Чтобы выбрать размер файла, передайте <code>JpegImageEncoder</code> с нужными настройками. Если передан кодировщик, он определяет формат, а расширение пути может быть любым.</p>

<div class="codeblock" id="code">
 <h3>Сохранение кадра DICOM в JPG с выбранным качеством - C#</h3>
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
<th>Свойство</th>
<th>Значения</th>
<th>По умолчанию</th>
</tr>
</thead>
<tbody>
<tr><td><code>Quality</code></td><td>От 1 (наименьший файл) до 100 (наилучшее изображение)</td><td>90</td></tr>
<tr><td><code>ChromaSubsampling</code></td><td><code>Ratio444</code>, <code>Ratio422</code> или <code>Ratio420</code>; применяется к цветным изображениям</td><td><code>Ratio444</code></td></tr>
<tr><td><code>DetectGrayscale</code></td><td>При значении <code>true</code> изображение без цвета записывается с одним компонентом вместо трех</td><td><code>true</code></td></tr>
</tbody>
</table>

<p>Большинство изображений DICOM являются полутоновыми (grayscale). С параметром <code>DetectGrayscale</code> кодировщик записывает их как однокомпонентные файлы JPEG, которые меньше по размеру, чем аналогичные изображения, сохраненные как цветные.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Создание миниатюр и предпросмотров">}}

<p>JPG — это стандартный формат для списка исследований, отчета или веб-страницы, и в этих случаях редко требуется полное разрешение. <code>RenderOptions.Viewport</code> масштабирует кадр так, чтобы он вписался в заданный размер с сохранением пропорций.</p>

<div class="codeblock" id="code">
 <h3>Создание JPG-миниатюры изображения DICOM - C#</h3>
 <pre><code class="cs">using System.Drawing;
using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;
using Aspose.Medical.Imaging.Codecs;

DicomFile dicomFile = DicomFile.Open("mr_knee.dcm");

// The frame is scaled to fit inside 256 x 256 pixels
RenderOptions options = new() { Viewport = new Size(256, 256) };

dicomFile.SaveImage("mr_knee_thumbnail.jpg", options: options, encoder: new JpegImageEncoder { Quality = 75 });</code></pre>
</div>

<p>Кадр размером 512 x 400 становится миниатюрой 256 x 200. Наложения (overlays) масштабируются вместе с изображением.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Выбор окна для изображений CT и MR">}}

<p>Изображение CT или MR хранит больше градаций серого, чем может отобразить экран или формат JPG, поэтому окно (window) определяет, какая часть диапазона станет видимой. По умолчанию рендерер использует окно, сохраненное в файле. Задайте <code>RenderOptions.Window</code>, чтобы использовать собственные значения центра окна (window center) и ширины окна (window width):</p>

<div class="codeblock" id="code">
 <h3>Конвертация среза CT в JPG с легочным окном - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;
using Aspose.Medical.Dicom.Imaging.Options;

DicomFile dicomFile = DicomFile.Open("ct_chest.dcm");

// Lung window: center -600, width 1500, in Hounsfield units
RenderOptions lung = new() { Window = new VoiWindow(-600, 1500) };

dicomFile.SaveImage("ct_chest_lung.jpg", options: lung);</code></pre>
</div>

<p>На странице <a href="/medical/net/dicom-to-png/">DICOM в PNG</a> показаны стандартные окна CT, окна, сохраненные в файле, и параметры наложений. Те же параметры работают и для JPG.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Конвертация каждого кадра многокадрового файла DICOM">}}

<p>Ультразвуковые петли, ангиографические серии и расширенные объекты CT и MR содержат множество кадров в одном файле. <code>SaveImages</code> записывает по одному файлу JPG на кадр и возвращает пути к файлам:</p>

<div class="codeblock" id="code">
 <h3>Конвертация многокадрового файла DICOM в файлы JPG - C#</h3>
 <pre><code class="cs">using Aspose.Medical.Dicom;

DicomFile dicomFile = DicomFile.Open("ultrasound_loop.dcm");

Directory.CreateDirectory("frames");

// 96 frames give frames/loop-01.jpg to frames/loop-96.jpg
IReadOnlyList&lt;string&gt; files = dicomFile.SaveImages("frames/loop.jpg");

Console.WriteLine($"{files.Count} of {dicomFile.NumberOfFrames} frames saved");</code></pre>
</div>

<p>Номер кадра в имени файла начинается с 1 и дополняется нулями, чтобы файлы сортировались в порядке следования кадров. Для конвертации одного кадра передайте его индекс, начинающийся с нуля: <code>dicomFile.SaveImage("frame_10.jpg", frameIndex: 9)</code>.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Запись JPG в поток">}}

<p>Веб-приложению не требуется файл на диске. <code>SaveImage</code> и <code>SaveImageAsync</code> также записывают данные в любой поток, например в тело HTTP-ответа или в blob в облачном хранилище. После вызова поток остается открытым.</p>

<div class="codeblock" id="code">
 <h3>Запись JPG-предпросмотра файла DICOM в поток - C#</h3>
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

{{< blocks/products/pf/feature-page-section h2="Что содержит файл JPG">}}

<p>JPG — это изображение кадра для просмотра человеком. Оно не является копией пиксельных данных DICOM:</p>

<ul>
<li>Оно имеет 8 бит на выборку. 12 или 16 бит, которые хранит изображение CT, MR или рентген, приводятся к 256 уровням выбранного окна.</li>
<li>Сжатие JPEG происходит с потерями при любом значении качества.</li>
<li>Атрибуты пациента и исследования из файла DICOM не записываются в JPG.</li>
<li>Кодировщик JPEG принимает не более 65500 пикселей по каждой стороне, поэтому для более крупного кадра требуется viewport или другой формат.</li>
</ul>

<p>Используйте JPG для предпросмотров, отчетов, учебных материалов и веб-страниц. Когда каждый пиксель отрендеренного кадра должен остаться неизменным, сохраняйте в <a href="/medical/net/dicom-to-png/">PNG</a>. Когда важны сами сохраненные значения, оставляйте данные в DICOM.</p>

<p>Без лицензии библиотека работает в оценочном режиме и наносит водяной знак на каждое изображение. <a href="https://purchase.aspose.com/temporary-license">Временная лицензия</a> убирает его на период тестирования.</p>

{{< /blocks/products/pf/feature-page-section >}}

{{< blocks/products/pf/feature-page-section h2="Файл JPG или JPEG внутри DICOM">}}

<p>«DICOM в JPG» имеет два значения, и для них требуются разные вызовы:</p>

<table class="table table-bordered">
<thead>
<tr>
<th>Вам нужно</th>
<th>Результат</th>
<th>Вызов</th>
</tr>
</thead>
<tbody>
<tr><td>Изображение для браузера, отчета или электронной почты</td><td>Файл <code>.jpg</code> без атрибутов DICOM</td><td><code>SaveImage</code>, эта страница</td></tr>
<tr><td>Файл DICOM меньшего размера, который по-прежнему принимает PACS</td><td>Файл <code>.dcm</code> с пиксельными данными, сжатыми в JPEG, и всеми атрибутами</td><td><code>Transcode</code>, см. <a href="/medical/net/dicom-transfer-syntax-conversion/">преобразование синтаксиса передачи</a></td></tr>
</tbody>
</table>

<p><code>SaveImage</code> записывает другие форматы изображений таким же образом: <code>.png</code>, <code>.bmp</code> и <code>.jxl</code> (JPEG XL) выбираются по расширению пути, как и <code>.jpg</code>.</p>

<p>Для обратного направления — сохранения фотографии или скана JPG в файл DICOM — см. <a href="/medical/net/jpg-to-dicom/">JPG в DICOM</a>.</p>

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
