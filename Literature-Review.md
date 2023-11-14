## Abstract
**[ENG]** Nowadays, many image applications are used in tattoo design and making. However, among these applications, there is no application whose only target is tattooing. We aimed to carry out a study for this purpose in our project. For this purpose, we aim to add and develop features only to facilitate tattoo design and work by using image processing with creatINK.

**[TR]** Günümüzde dövme tasarımı ve yapımı aşamasında birçok görüntü uygulaması kullanılıyor. Fakat bu uygulamalar arasında sadece hedefi dövme olan bir uygulama bulunmuyor. Biz ise projemizde bu amaca yönelik bir çalışma yapmayı amaçladık. Bu amaç doğrultusunda creatINK ile görüntü işleme kullanarak sadece dövme tasarımı ve işlerin kolaylaştırılması adına özellikler eklemeyi ve geliştirmeyi hedefliyoruz.


## Introduction
**[ENG]** For an efficient and effective creatINK application, it is important that a useful interface where you can easily design a tattoo, and that the quality, shading and layers of the designed tattoo are clear.

It is reported that it is mostly addressed to Millennials and the younger generation around the world. Applications similar to this image processing project have a worldwide annual industry market budget of $3 Billion.

For this aim, there are some features that we are going to use and we have researched some information about these features. Such as; shape analysis and manipulation, sharpening blurry image, soft shading to look natural, creating intermediate colors with color conversion algorithm, Creating basic shapes and curves with the vector graphics algorithm. We are gonna apply these algorithms onto our project, so that we will provide these features.
These researches we have made about image processing will serve us for this purpose.

**[TR]** Verimli ve etkili bir creatINK uygulaması için, bir dövme tasarlamayı kolayca yapabileceğiniz kullanışlı bir arayüzün yanı sıra tasarlanan dövmenin kalitesi, tonlaması ve katmanları açık olmalıdır.

Bu uygulamanın genellikle dünya genelinde genç nesillere hitap ettiği biliniyor. Bu görüntü işleme projesine benzer uygulamaların dünya çapındaki yıllık endüstri pazarı bütçesi 3 Milyar dolardır.

Bu amaçla kullanacağımız bazı özellikler var ve bu özelliklerle ilgili bazı bilgileri araştırdık. Örneğin; Şekil analizi ve manipülasyonu, bulanık görüntüyü keskinleştirme, doğal görünmesi için yumuşak gölgeleme, renk dönüştürme algoritması ile ara renkler oluşturma, Vektör grafik algoritması ile temel şekiller ve eğriler oluşturma. Bu algoritmaları projemize uygulayacağız, böylece bu özellikleri sağlayacağız. Görüntü işleme konusunda yaptığımız bu araştırmalar bu amaca hizmet edecektir.


## Building a React Native drawing app with PencilKit
**[ENG]** Apple’s PencilKit API is a software framework that allows developers to incorporate the features and functionality of the Apple Pencil into their own applications. PencilKit provides a range of tools and techniques for developers to enable users to draw, sketch, write, and annotate within their apps using the Apple Pencil.
With features like stroke recognition, handwriting recognition, pressure sensitivity, and tilt detection, the PencilKit API enables a more natural and intuitive experience for users when creating digital drawings, notes, or other forms of hand-written content. PencilKit allows developers to customize the appearance and behavior of the Apple Pencil within their apps, including the type of strokes recognized, the thickness and opacity of lines, and the range of available colors and brushes.
Although using PencilKit in React Native may require some additional effort, it can offer a valuable and engaging experience for users of mobile apps.

**[TR]** Apple'ın PencilKit API'si, geliştiricilerin Apple Pencil'ın özelliklerini ve işlevlerini kendi uygulamalarına dahil etmelerine olanak tanıyan bir yazılım çerçevesidir. PencilKit, geliştiricilere, kullanıcıların Apple Pencil'ı kullanarak uygulamalarında çizim yapmasına, eskiz yapmasına, yazmasına ve açıklama eklemesine olanak tanıyan bir dizi araç ve teknik sağlar.
Kontur tanıma, el yazısı tanıma, basınç hassasiyeti ve eğim algılama gibi özelliklerle PencilKit API, dijital çizimler, notlar veya elle yazılmış diğer içerik türlerini oluştururken kullanıcılara daha doğal ve sezgisel bir deneyim sağlar. PencilKit, geliştiricilerin, tanınan kontur türü, çizgilerin kalınlığı ve opaklığı ve mevcut renk ve fırça çeşitleri dahil olmak üzere Apple Pencil'ın görünümünü ve davranışını uygulamaları içinde özelleştirmesine olanak tanır.
React Native'de PencilKit'i kullanmak biraz daha fazla çaba gerektirse de, mobil uygulama kullanıcıları için değerli ve ilgi çekici bir deneyim sunabilir.


## Algorithms That We Are Going to Use
**[TR]**

**Bresenham's Line Algorithm:** İki nokta arasındaki doğru çiziminde kullanılır. Matematiksel hesaplamalarla, doğrunun her bir piksel konumunu belirlemek için etkili bir algoritmadır.

**Bézier Curve Algorithm:** Doğrusal olmayan, düz çizgileri taklit etmek için kullanılan bir eğri çizim algoritmasıdır. Kullanıcılara daha organik ve serbest formda çizimler yapma olanağı sağlar.

**Polygon Filling Algorithms:** İçini doldurmak için kullanılan algoritmalar, kullanıcıların çizdikleri çokgenleri renklendirmelerine olanak tanır. Scanline doldurma ve diğer benzer algoritmalar bu kategoride bulunabilir.

**Path Simplification Algorithms:** Kullanıcının çizimini daha az karmaşık hale getirmek için kullanılabilir. Özellikle kullanıcı çizimleri çok fazla nokta içeriyorsa, bu algoritmalar daha az sayıda temsil edici nokta ile benzer bir çizim oluşturabilir.

**Boolean Operations for Shapes:** Şekiller arasında birleşme, kesişim veya fark gibi boolean işlemleri gerçekleştiren algoritmalar, kullanıcılara farklı şekiller oluşturabilme özgürlüğü sunar.

**Geometric Transformation Algorithms:** Ölçekleme, döndürme, kaydırma gibi geometrik dönüşümleri uygulayan algoritmalar, kullanıcının tasarımını istediği şekilde yerleştirmelerine olanak tanır.

**Soft Shading Algorithms:** Soft shading, bir nesnenin yüzeyine ışık ve gölge efektlerini eklemek için kullanılan bir grafik teknik veya algoritma türüdür. Soft shading, genellikle daha doğal ve gerçekçi bir görünüm elde etmek amacıyla kullanılır. Bu teknik, nesnenin yüzeyindeki renk geçişlerini yumuşatmak için kullanılan bir dizi matematiksel ve algoritmik hesaplamalar içerir.

**Color Transformation Algorithms:** Bu algoritmalar, bir renk uzayındaki renkleri başka bir renk uzayındaki renklere dönüştüren matematiksel işlemlerdir. Bu dönüşümler genellikle renk uzayları arasında geçiş yapmayı sağlar ve renklerin farklı temsil biçimlerine çevrilmesine olanak tanır. Renk dönüşümleri genellikle görüntü işleme, grafik programlama, renk analizi ve diğer benzer alanlarda kullanılır.

**Şekli ve Yazıyı Tanımlamadaki Bazı Yöntemler:**

**Histogram tabanlı:** Bu teknik, eğriliği veya yoğunluğu gibi bazı özellik değerlerinin histogramı ile şekli temsil eder.

**Dönüşüm tabanlı:** Bu teknik, Fourier veya wavelet dönüşümü gibi bir dönüşüm uygulanarak elde edilen katsayı kümesi ile şekli temsil eder.

**Graf tabanlı:** Bu teknik, düğümleri şeklin noktalarına ve kenarları noktalar arasındaki ilişkilere karşılık gelen bir grafikle şekli temsil eder.

**2D görüntü tabanlı:** Bu teknik, şeklin 2D görüntülerinden çıkarılan momentler veya Fourier tanımlayıcıları gibi bir özellik kümesi ile şekli temsil eder.

**Özellik tabanlı:** Bu teknik, şeklin eğriliği veya simetrisi gibi geometrisinin bir yönünü yakalayan bir özellik kümesi ile şekli temsil eder.

**Geometri tabanlı:** Bu teknik, sınırını yaklaşık olarak temsil eden çizgiler veya daireler gibi geometrik temellerin bir kümesi ile şekli temsil eder.

**Uzantı tabanlı:** Bu teknik, şekli daha yüksek boyutlu uzaylara genişleterek, örneğin bir 3D model kullanarak bir 2D şekli temsil eder.

**Hacim tabanlı:** Bu teknik, şekli hacmi veya iç mekanın başka bir ölçüsü ile temsil eder.



**[ENG]**

**Bresenham's Line Algorithm:** It is used in drawing a line between two points. It is an effective algorithm to determine each pixel position of the line through mathematical calculations.

**Bézier Curve Algorithm:** Nonlinear is a curve drawing algorithm used to mimic straight lines. It allows users to make more organic and free-form drawings.

**Polygon Filling Algorithms:** The algorithms used for filling allow users to color the polygons they draw. Scanline filling and other similar algorithms can be found in this category.

**Path Simplification Algorithms:** It can be used to make the user's drawing less complicated. Especially if user drawings contain many points, these algorithms can create a similar drawing with a smaller number of representative points.

**Boolean Operations for Shapes:** Algorithms that perform boolean operations such as union, intersection or difference between shapes offer users the freedom to create different shapes.

**Geometric Transformation Algorithms:** Algorithms that apply geometric transformations such as scaling, rotation, shifting, etc. allow the user to place their design in any way they want.

**Soft Shading Algorithms:** Soft shading is a type of graphics technique or algorithm used to add light and shadow effects to the surface of an object. Soft shading is generally used to achieve a more natural and realistic appearance. This technique involves a series of mathematical and algorithmic calculations used to smooth color transitions on the object's surface.

**Color Transformation Algorithms:** These algorithms are mathematical operations that transform colors in one color space into colors in another color space. These transformations often enable switching between color spaces and allow colors to be translated into different forms of representation. Color transformations are often used in image processing, graphics programming, color analysis and other similar fields.


**Some examples of techniques for shape description:**

**Histogram-based:** This technique represents the shape by a histogram of some feature values, such as curvature or intensity.

**Transform-based:** This technique represents the shape by a set of coefficients obtained by applying a transform, such as Fourier or wavelet transform.

**Graph-based:** This technique represents the shape by a graph whose nodes correspond to points on the shape and whose edges correspond to relationships between points.

**2D image-based:** This technique represents the shape by a set of features extracted from 2D images of the shape, such as moments or Fourier descriptors.

**Feature-based:** This technique represents the shape by a set of features that capture some aspect of its geometry, such as its curvature or symmetry.

**Geometry-based:** This technique represents the shape by a set of geometric primitives, such as lines or circles, that approximate its boundary.

**Extension-based:** This technique represents the shape by extending it into higher-dimensional spaces, such as using a 3D model to represent a 2D shape.

**Volume-based:** This technique represents the shape by its volume or some other measure of its interior space.

***

**[TR]** Bu algoritmalar, kullanıcıların dövme tasarımları oluştururken temel görsel öğeleri ve operasyonları gerçekleştirmelerine yardımcı olur. Kullanıcı dostu bir arayüz ve bu algoritmaların etkili bir şekilde entegre edilmesi, uygulamanızın kullanıcılar için daha kullanışlı ve çekici olmasına katkı sağlar.

**[ENG]** These algorithms help users implement basic visual elements and operations when creating tattoo designs. A user-friendly interface and effective integration of these algorithms contribute to making your application more useful and attractive to users.

## Overview of how image sharpening works:

**[ENG]**

**Load the image:** Read the image using OpenCV’s imread function and store it in a variable.

**Convert the image to grayscale (optional):** If desired, convert the image to grayscale using OpenCV’s cvtColor function. This step is useful if you want to apply sharpening to the grayscale version of the image.

**Create a sharpening filter/kernel:** Define a kernel, which is a small matrix of values, that highlights edges and fine details. Common sharpening kernels include Laplacian, Unsharp Masking, or High Pass filters.

**Apply the sharpening filter:** Use OpenCV’s filter2D function to apply the sharpening kernel to the image. The filter2D function convolves the kernel with each pixel of the image, enhancing the edges and details.

**Adjust the sharpening strength:** You can control the strength of the sharpening effect by adjusting the values in the kernel. Higher values increase the emphasis on edges, while lower values yield a milder sharpening effect.

**Display the original and sharpened images:** Use OpenCV’s imshow function to display the original and sharpened images side by side. You can also save the sharpened image to a file using the imwrite function.


**[TR]**
İşte görüntü netleştirmenin nasıl çalıştığına dair genel bir bakış

**Görüntüyü yükle:** Opencv'nin imread işlevini kullanarak görüntüyü okuyun ve bir değişkende saklayın.

**Görüntüyü gri tonlamaya dönüştürme (isteğe bağlı):** İstenirse, opencv'nin cvtColor işlevini kullanarak görüntüyü gri tonlamaya dönüştürün. Görüntünün gri tonlamalı sürümüne keskinleştirme uygulamak istiyorsanız bu adım kullanışlıdır.

**Keskinleştirme filtresi / çekirdeği oluşturma:** Kenarları ve ince ayrıntıları vurgulayan küçük bir değerler matrisi olan bir çekirdek tanımlayın. Yaygın bileme çekirdekleri arasında Laplacian, Keskin Olmayan Maskeleme veya Yüksek Geçiren filtreler bulunur.

**Keskinleştirme filtresini uygulama:** Keskinleştirme çekirdeğini görüntüye uygulamak için opencv'nin filter2D işlevini kullanın. filter2D işlevi, görüntünün her pikseliyle çekirdeği bükerek kenarları ve ayrıntıları geliştirir.

**Keskinleştirme gücünü ayarlama:** Çekirdekteki değerleri ayarlayarak keskinleştirme etkisinin gücünü kontrol edebilirsiniz. Daha yüksek değerler kenarlara yapılan vurguyu artırırken, daha düşük değerler daha hafif bir keskinleştirme etkisi sağlar.

**Orijinal ve bilenmiş görüntüleri görüntüleme:** Orijinal ve bilenmiş görüntüleri yan yana görüntülemek için opencv'nin imshow işlevini kullanın. Keskinleştirilmiş görüntüyü imwrite işlevini kullanarak bir dosyaya da kaydedebilirsiniz.


## Computational Methods for Shape Manipulation
**[TR]** Şekil analizi, biyoloji, bilgisayar destekli tasarım, askeri alan, bilgisayar görüşü, eğlence gibi birçok modern bilgi işlem sistemlerinin uygulamasında önemlidir. Bu uygulamalar, temel problem tipleri açısından şu şekilde karakterize edilebilir:

**Eşleme:** İki şekil modeli arasındaki benzerliği hesaplamak ve farklarını belirlemek,

**Kayıt:** eşlemeden daha güçlü olup, iki modeli optimal olarak hizalamak ve benzerliklerini farklılıklarını görselleştirmek,

**Geri alım:** bir şekil sorgusuna en iyi uyan modelleri bulabilmek için bir şekil veritabanında,

**Tanıma:** geri almaktan daha güçlü olup, bir şekil sorgusuna uygun şekilleri bulabilmek ve aynı zamanda bu şekillerin sorguyla uyuşup uyuşmadığını belirleyebilmek (örneğin, bir şüpheliler veritabanında el izi tanıma için),

**Doğrulama:** belirli bir tolerans içinde iki şeklin eşleşip eşleşmediğini belirleyebilmek (hata tespiti veya CAD parça doğrulama için),

**Kümeleme:** 3D model veritabanında, modeller arasındaki benzerlikler ve farklılıkları göz önüne alarak bu veritabanını bölebilmek,

**Sınıflandırma:** belirli bir şekil sınıf belirtimi ve belirli bir şekil verildiğinde, bu şeklin hangi sınıfa ait olduğunu belirleyebilmek,

**Özellik tespiti:** bir şekil üzerinde ilgi çeken geometrik özellikleri tespit edebilmek,

**Segmentasyon:** bir şekli birkaç belirgin parçaya ayırabilmek,

**Sentez:** belirli bir sınıf şekillerin otomatik olarak sentezleyebilmek,

**Anlamsal etiketleme:** belirli bir şekil modeli hakkında anlamsal anlam çıkarabilmek (amaç, fonksiyon veya anlamsal veya duygusal açıklama bulmak için).

Bu kategorizasyon, bilgisayar sistemlerinde şekilleri manipüle etmek için gereken mekanizmaların açık bir genel bakışını sağlar. Her bir uygulamada, şekil nasıl tanımlanacak, görevi gerçekleştirmek için hangi türde özelliklere ihtiyaç duyulacak belirlenmelidir. Örneğin, bir veritabanından şekilleri geri almak için kullanılan tanımlamalar, sorgunun hesaplama süresini azaltmak amacıyla hafif olma eğilimindedir; aynı zamanda, bir veritabanındaki şekilleri tanıma veya iki şekili eşleştirme için kullanılan tanımlama teknikleri, şeklin daha ayrıntılı bir tanımını sağlamaya eğilimlidir; bu da sistem tarafından kullanıcıya sağlanması gereken hassasiyet ve doğruluk seviyesi ile bağlantılıdır. Bu, tanımlama teknikleri arasında teknik performansa (hızlı mı yoksa yavaş mı) ve ayırt edici güce (yüksek mi yoksa düşük mü) dayalı bir rekabete yol açacaktır. Tanımlayıcıların içsel temel tanımı gibi diğer özellikler, hangisinin hangi işleve karşılık geldiğini belirlemek için bir karşılaştırma öğesi olacaktır.


**[ENG]** Shape analysis is important to many modern applications of computing systems, in several fields such as biology, computer-aided design, the military domain, computer vision, entertainment, etc. These applications can be characterized by the following basic problem types:

**Matching:** to be able to compute the similarity between two shape models and characterize their differences,

**Registration:** stronger than matching, this means to be able to align two models optimally and visualize their similarities and differences,

**Retrieval:** in a database of shapes, to be able to find the models that best match a given shape query

**Recognition:** stronger than retrieval, this means to be able to find shapes that match a shape query, and also to be able to determine if these shapes 
don’t match the query (for instance for hand print recognition in a database of suspects),

**Verification:** to be able to determine if two shapes match within a given tolerance (for defect detection, or CAD part verification),

**Clustering:** given a database of 3D models, to be able to provide a partition of this database considering the similarities and dissimilarities between the models,

**Classification:** given a set of shape class specification and a given shape, to be able to know to which class this shape belong,

**Feature detection:** to be able to detect geometric features of interest on a shape,

**Segmentation:** to be able to split a shape into several salient parts,

**Synthesis:** to be able to automatically synthetize new examples of a given class of shapes,

**Semantic labeling:** to be able to infer semantic meaning regarding a given shape model (either for finding its purpose, function, or its semantic or emotional description).

This categorization provides a clear overview of the mechanisms that are required in order to manipulate shapes within computational systems. In each of these applications, one will have to determine how shape will be described, what features are required in order to achieve the task. For instance, the descriptions used to retrieve shapes within a database will tend to be light, in order to reduce the computation time of the request; they will also provide a broad definition of the shapes, tending to let some tolerance in the definition of the similarity between the shapes. On the other hand, description techniques used to recognize shapes within a database, or to match two shapes, will tend to provide a more detailed description of the shape; this is linked to the level of precision and accuracy that the system will have to provide to the user. This will lead to a competition between description techniques based on their technical performance, such as its efficiency (is it fast or slow) and its discriminative power (is it high or low). Other features of descriptors such as their inner fundamental definition will be an element of comparison for determining which one corresponds to which function.


## Procreate
**[ENG]** Procreate is a powerful drawing and painting application designed for creating digital art on the iPad. Some key features it provides to users:

**Natural Drawing Experience:** Procreate is tailored to provide a natural drawing experience on a touchscreen, giving artists the feeling of using real pens and brushes.

**Extensive Brush Library:** The app offers a wide variety of brushes, including watercolor, oil paint, pencil, and more, allowing artists to explore different styles.

**High-Resolution and Layer Support:** Procreate allows users to work in high resolution, enabling detailed artwork. The support for layers provides flexibility in the creative process.

**Fast Performance:** The application is optimized for high performance, allowing artists to work seamlessly even with large files.

**Various Tools and Effects:** Procreate provides a range of tools and effects, such as adding text, rotating, distorting, and using selection tools. Features like perspective tools enhance the dynamism of the artwork.

**Time-lapse Recording:** Procreate can record the creation process of your artwork, and you can share the time-lapse recording with others.

**Diverse Color Options:** The app supports various color profiles, including RGB, CMYK, and HEX. It offers a broad color palette and editing capabilities.

**Advanced Editing and Undo/Redo:** Users can quickly undo or redo actions, allowing for easy correction of mistakes or changes in the creative process.

**Sharing and Integration:** Procreate allows users to export their creations in various formats. Additionally, direct sharing to popular social media platforms is supported.

Procreate caters to a wide range of users, from professional artists to beginners, and it is regularly updated with new features.


**[TR]** Procreate, iPad üzerinde dijital sanat oluşturmak için tasarlanmış güçlü bir çizim ve boyama uygulamasıdır. Procreate'in kullanıcılara sağladığı bazı önemli özellikler:

**Doğal Çizim Deneyimi:** Procreate, dokunmatik ekran üzerinde gerçek kalem ve fırça hissiyatını sağlamak için özel olarak tasarlanmıştır. Bu, sanatçılara doğal bir çizim deneyimi sunar.

**Geniş Fırça Kütüphanesi:** Procreate, birçok farklı fırça türünü içeren geniş bir fırça kütüphanesi sunar. Bu fırçalar, suluboya, yağlı boya, kalem, kurşun kalem ve daha birçok çeşidi içerir.

**Yüksek Çözünürlük ve Katman Desteği:** Uygulama, yüksek çözünürlükte çalışma imkanı sunar, bu da sanatçılara detaylı eserler oluşturma özgürlüğü tanır. Ayrıca, katman desteği ile çalışma, daha fazla esneklik sağlar.

**Hızlı Performans:** Procreate, güçlü bir performansa sahiptir ve sanatçılara büyük dosyalar üzerinde bile sorunsuz bir şekilde çalışma olanağı tanır.

**Çeşitli Araçlar ve Efektler:** Uygulama, kullanıcılara metin eklemek, döndürmek, deforme etmek, seçim araçları kullanmak gibi çeşitli araçlar ve efektler sunar. Ayrıca, perspektif araçları gibi özelliklerle de eserlerinizi daha dinamik hale getirebilirsiniz.

**Time-lapse Kaydı:** Procreate, eserinizin oluşturulma sürecini kaydedebilir ve bu kaydı daha sonra paylaşmanıza olanak tanır.

**Gelişmiş Renk Seçenekleri:** Procreate, RGB, CMYK ve HEX gibi renk profilleriyle çalışabilir. Renk paleti seçenekleri geniştir ve renk düzenleme yetenekleri mevcuttur.

**İleri Düzenleme ve Geri Alma:** Hızlı geri alma (undo) ve ileri alma (redo) özellikleri sayesinde, kullanıcılar hızlıca bir adım geri gidip değişiklikleri geri alabilirler.

**Paylaşım ve İntegrasyon:** Procreate ile oluşturduğunuz eserleri çeşitli formatlarda dışa aktarabilirsiniz. Ayrıca, popüler sosyal medya platformlarına doğrudan paylaşım da yapabilirsiniz.

Procreate, profesyonel sanatçılardan amatörlere kadar geniş bir kullanıcı kitlesine hitap eden bir uygulamadır ve sürekli olarak güncellenerek yeni özellikler eklenmektedir.

## InkHunter
**[ENG]** The app includes a selection of designs by different tattoo artists that you can try out virtually via the automagic of smartphone-powered augmented reality placing pixels on your flesh in real-time.
You can also upload your own sketches to the app to see whether your pen skills are sharp enough to merit leaving a permanent mark on your person. Some key features it provides to users:

A Viewer Mode: The viewer mode is where users can see what their tattoos look like when they put them on their bodies before buying them. In this mode, users can also edit their chosen design’s size, color, and other details before purchasing.

An Edit Mode: This mode enables users to edit their chosen designs to customize them according to their liking before making any purchases. They can change colors and add effects such as glow or shadow, making the designs look more attractive and realistic when viewed through an AR app.

Tattoo Design: The tattoo app should have a range of design options through which the users can create or edit tattoo designs as per their preferences. The users can choose any type of tattoo such as tribal tattoos, Celtic tattoos, Japanese tattoos, Chinese tattoos, or any other popular tattoo design that suits your personality and taste.

Ink Mode: The ink mode feature of the AR Tattoo App allows you to create custom tattoos from scratch. All you need to do is press the “New” button and then choose the size and shape of your tattoo. Once you have selected these things, you can choose what color ink you would like on your tattoo and how much detail you want on it. You also have the option to add shading or even change the angle at which you view your design. After these choices, press “Create” and wait for your creation to appear on screen!

Social Media Sharing: An interactive platform for sharing your experience with others online. This can help build brand awareness for both customers and the business itself.



**[TR]** Uygulama, pikselleri teninize gerçek zamanlı olarak yerleştiren akıllı telefonla çalışan artırılmış gerçekliğin otomatik büyüsü aracılığıyla sanal olarak deneyebileceğiniz, farklı dövme sanatçılarının tasarımlarından oluşan bir seçki içerir.

Ayrıca kalem becerilerinizin, kişinizde kalıcı bir iz bırakmayı hak edecek kadar keskin olup olmadığını görmek için kendi çizimlerinizi de uygulamaya yükleyebilirsiniz. Kullanıcılara sağladığı bazı önemli özellikler:

Görüntüleyici Modu: Görüntüleyici modu, kullanıcıların dövmeleri satın almadan önce vücutlarına koyduklarında nasıl göründüğünü görebilecekleri yerdir. Bu modda kullanıcılar, satın almadan önce seçtikleri tasarımın boyutunu, rengini ve diğer ayrıntılarını da düzenleyebilirler.

Düzenleme Modu: Bu mod, kullanıcıların herhangi bir satın alma işlemi yapmadan önce seçtikleri tasarımları kendi beğenilerine göre özelleştirmelerini sağlar. Renkleri değiştirebilir ve parlaklık veya gölge gibi efektler ekleyerek tasarımların AR uygulamasıyla görüntülendiğinde daha çekici ve gerçekçi görünmesini sağlayabilirler.

Dövme Tasarımı: Dövme uygulaması, kullanıcıların tercihlerine göre dövme tasarımları oluşturabileceği veya düzenleyebileceği bir dizi tasarım seçeneğine sahip olmalıdır. Kullanıcılar kabile dövmeleri, Kelt dövmeleri, Japon dövmeleri, Çin dövmeleri veya kişiliğinize ve zevkinize uygun diğer popüler dövme tasarımları gibi herhangi bir dövme türünü seçebilirler.

Mürekkep Modu: AR Tattoo Uygulamasının mürekkep modu özelliği, sıfırdan özel dövmeler oluşturmanıza olanak tanır. Tek yapmanız gereken “Yeni” butonuna basmak ve ardından dövmenizin boyutunu ve şeklini seçmek. Bunları seçtikten sonra dövmenizde hangi renk mürekkebin olmasını ve ne kadar detay olmasını istediğinizi seçebilirsiniz. Ayrıca gölge ekleme ve hatta tasarımınızı görüntülediğiniz açıyı değiştirme seçeneğiniz de vardır. Bu seçimlerden sonra “Oluştur”a basın ve oluşturduğunuz eserin ekranda görünmesini bekleyin!

Sosyal Medya Paylaşımı: Deneyiminizi çevrimiçi olarak başkalarıyla paylaşmak için etkileşimli bir platform. Bu, hem müşteriler hem de işletmenin kendisi için marka bilinirliği oluşturmaya yardımcı olabilir.


## Adobe Photoshop
**[ENG]** Adobe Photoshop provides a wide range of features for professional editing and graphic design. Here are some key features that Photoshop offers to users:

Layers: Layers allow users to edit and adjust different elements separately, making designs more flexible and editable.

Filters and Effects: Photoshop enables the application of various filters and effects to images, allowing users to change the appearance, perform color corrections, and add special effects.

Tools and Options: Photoshop offers a variety of tools and options, including text editing, drawing tools, paintbrushes, textures, gradients, and editing tools.

Color Editing and Matching: Users can edit colors in images using features such as hue, saturation, and brightness adjustments. Photoshop also provides tools for color balancing and color correction.

Masking and Cutting: Photoshop provides tools for creating complex selections through masking. It also includes cutting tools for cropping and copying elements in images.

Retouching and Healing Tools: Retouching tools in Photoshop allow users to fix blemishes, imperfections, or unwanted objects in photos. Content-aware features assist in seamless corrections.

3D Support: Photoshop includes tools for 3D modeling and editing, catering to graphic designers and artists working with 3D content.

File Format Support: Photoshop supports various common file formats, allowing users to edit different types of media.

Community and Educational Resources: Through Adobe Creative Cloud, Photoshop users can connect with other designers and content creators. Adobe also provides educational resources and online communities for learning.

Automation and Scripting: Photoshop allows users to automate tasks and create customizable scripts to streamline workflows.

These features have made Photoshop a popular tool among a diverse user base for professional editing, graphic design, and various creative projects.

**[TR]** Adobe Photoshop, profesyonel düzenleme ve grafik tasarımı için kullanılan güçlü bir yazılım paketidir. Photoshop, birçok özellik sunarak kullanıcılara geniş bir yaratıcılık ve düzenleme aracı yelpazesi sunar. İşte Adobe Photoshop'un sağladığı bazı temel özellikler:

Katmanlar (Layers): Katmanlar, farklı öğeleri ayrı ayrı düzenleme ve ayarlama olanağı tanıyan temel bir özelliktir. Bu, tasarımları daha esnek ve düzenlenebilir hale getirir.

Filtreler ve Efektler: Photoshop, resimlere çeşitli filtreler ve efektler uygulama olanağı sağlar. Bu özellik sayesinde fotoğrafların görünümünü değiştirme, renk düzenleme ve özel efektler ekleyebilme imkanı elde edersiniz.

Araçlar ve Seçenekler: Photoshop, metin düzenleme, çizim araçları, boya fırçaları, dokular, lehçeler, düzenleme araçları ve daha birçok araç ve seçenek sunar.

Renk Düzenleme ve Renk Uyumlaması: Renk tonu, doygunluk ve parlaklık gibi özelliklerle resimlerin renklerini düzenleme olanağı sağlar. Ayrıca renk dengeleme ve renk düzenleme araçları ile resimlerin renklerini ayarlama imkanı sunar.

Maskeleme ve Kesim (Masking and Cutting): Photoshop, karmaşık seçimler oluşturmak için maskeleme araçları sağlar. Ayrıca, resimler üzerinde kesim ve kopyalama işlemleri için kesim araçları sunar.

Retuş ve Onarım Araçları: Fotoğraflarda lekeleri, kusurları veya istenmeyen nesneleri düzeltmek için retuş araçları ve içerik farklılaştırma özellikleri sunar.

3D Desteği: Photoshop, 3D modelleme ve düzenleme için araçlar içerir. Bu özellik, grafik tasarımcıların ve sanatçıların 3D içerikleri işlemelerine olanak tanır.

Dosya Biçimleri Desteği: Photoshop, birçok yaygın dosya biçimini destekler ve bu sayede farklı medya türlerini düzenleyebilme imkanı sağlar.

Topluluk ve Eğitim Kaynakları: Adobe Creative Cloud aracılığıyla, Photoshop kullanıcıları, diğer tasarımcılar ve içerik oluşturucularla iletişim kurabilirler. Ayrıca, Adobe'nin kendi kaynakları ve çevrimiçi topluluklar aracılığıyla eğitim kaynaklarına erişim sağlanır.

Otomatik İşlemler ve Scripting: Photoshop, iş akışlarınızı hızlandırmak için otomatik işlemler ve özelleştirilebilir komut dosyaları oluşturma yeteneği sunar.

Bu özellikler, Photoshop'u geniş bir kullanıcı kitlesi arasında popüler bir araç haline getirmiştir ve profesyonel düzenleme, grafik tasarımı ve diğer yaratıcı projeler için yaygın olarak kullanılmaktadır.

***

## REFERENCES
* https://blog.logrocket.com/build-react-native-drawing-app-pencilkit/
* https://www.dovmemalzemesi.com/blog/icerik/10-dakikada-dovme-igneleri-hakkinda-her-sey
* https://www.researchgate.net/publication/281923358_Computational_Methods_for_Shape_Manipulation_in_generation_a_literature_review
* https://techcrunch.com/2016/04/06/inkhunter-is-an-ar-app-for-trying-tattoos-before-you-ink-indelibly/
* https://medium.com/brush-brushes-for-procreate/mastering-textures-in-procreate-a-beginners-guide-to-enhancing-your-digital-art-f9f81cea43a5
* https://tr.wikipedia.org/wiki/Anasayfa
* https://www.analyticsvidhya.com/blog/2021/08/sharpening-an-image-using-opencv-library-in-python/
* https://www.tutorialspoint.com/computer_graphics/polygon_filling_algorithm.htm
* https://www.arcjournals.org/pdfs/ijirec/v6-i2/2.pdf
* http://www.ibrahimcayiroglu.com/Dokumanlar/GoruntuIsleme/Goruntu_Isleme_Ders_Notlari-2.Hafta.pdf

