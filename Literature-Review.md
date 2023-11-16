## Abstract
**[ENG]** Nowadays, many image applications are used in tattoo design and making. However, among these applications, there is no application whose only target is tattooing. We aimed to carry out a study for this purpose in our project. For this purpose, we aim to add and develop features only to facilitate tattoo design and work by using image processing with creatINK.

**[TR]** Günümüzde dövme tasarımı ve yapımı aşamasında birçok görüntü uygulaması kullanılıyor. Fakat bu uygulamalar arasında sadece hedefi dövme olan bir uygulama bulunmuyor. Biz ise projemizde bu amaca yönelik bir çalışma yapmayı amaçladık. Bu amaç doğrultusunda creatINK ile görüntü işleme kullanarak sadece dövme tasarımı ve işlerin kolaylaştırılması adına özellikler eklemeyi ve geliştirmeyi hedefliyoruz.


## Introduction
For an efficient and effective creatINK application, it is important that a useful interface where you can easily design a tattoo, and that the quality, shading and layers of the designed tattoo are clear.

It is reported that it is mostly addressed to Millennials and the younger generation around the world. Applications similar to this image processing project have a worldwide annual industry market budget of $3 Billion.

For this aim, there are some features that we are going to use and we have researched some information about these features. Such as; shape analysis and manipulation, sharpening blurry image, soft shading to look natural, creating intermediate colors with color conversion algorithm, Creating basic shapes and curves with the vector graphics algorithm. We are gonna apply these algorithms onto our project, so that we will provide these features.
These researches we have made about image processing will serve us for this purpose. In addition, we will use a special kit that is only for tattoo design. This kit will be a needle kit, not a pen kit. This is how we will simulate tattoo drawings.


## Similar Works

### InkHunter
The app includes a selection of designs by different tattoo artists that you can try out virtually via the automagic of smartphone-powered augmented reality placing pixels on your flesh in real-time.
You can also upload your own sketches to the app to see whether your pen skills are sharp enough to merit leaving a permanent mark on your person. Some key features it provides to users:

A Viewer Mode: The viewer mode is where users can see what their tattoos look like when they put them on their bodies before buying them. In this mode, users can also edit their chosen design’s size, color, and other details before purchasing.

An Edit Mode: This mode enables users to edit their chosen designs to customize them according to their liking before making any purchases. They can change colors and add effects such as glow or shadow, making the designs look more attractive and realistic when viewed through an AR app.

Tattoo Design: The tattoo app should have a range of design options through which the users can create or edit tattoo designs as per their preferences. The users can choose any type of tattoo such as tribal tattoos, Celtic tattoos, Japanese tattoos, Chinese tattoos, or any other popular tattoo design that suits your personality and taste.

Ink Mode: The ink mode feature of the AR Tattoo App allows you to create custom tattoos from scratch. All you need to do is press the “New” button and then choose the size and shape of your tattoo. Once you have selected these things, you can choose what color ink you would like on your tattoo and how much detail you want on it. You also have the option to add shading or even change the angle at which you view your design. After these choices, press “Create” and wait for your creation to appear on screen!

Social Media Sharing: An interactive platform for sharing your experience with others online. This can help build brand awareness for both customers and the business itself.

### Procreate
Procreate is a powerful drawing and painting application designed for creating digital art on the iPad. Some key features it provides to users:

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


### Adobe Photoshop
Adobe Photoshop provides a wide range of features for professional editing and graphic design. Here are some key features that Photoshop offers to users:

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

## Development Environment

### Building a React Native drawing app with PencilKit
Apple’s PencilKit API is a software framework that allows developers to incorporate the features and functionality of the Apple Pencil into their own applications. PencilKit provides a range of tools and techniques for developers to enable users to draw, sketch, write, and annotate within their apps using the Apple Pencil.
With features like stroke recognition, handwriting recognition, pressure sensitivity, and tilt detection, the PencilKit API enables a more natural and intuitive experience for users when creating digital drawings, notes, or other forms of hand-written content. PencilKit allows developers to customize the appearance and behavior of the Apple Pencil within their apps, including the type of strokes recognized, the thickness and opacity of lines, and the range of available colors and brushes.
Although using PencilKit in React Native may require some additional effort, it can offer a valuable and engaging experience for users of mobile apps.

### Using React Native and Python for Mobile Geospatial Applications


React Native is a popular framework for developing mobile applications, while Python is a versatile programming language often used for geospatial data analysis and processing. Combining the two can provide a powerful solution for building mobile geospatial applications.
Here's how you can utilize React Native and Python for mobile geospatial applications:
* Setting up the React Native environment: Start by setting up your development environment for React Native. Install Node.js, the React Native CLI, and other dependencies as outlined in the official React Native documentation.
* Creating a React Native project: Use the React Native CLI to create a new project. This will generate the basic file structure and configuration files required for your mobile app.
* Designing the user interface: Use React Native's components and JSX syntax to design the user interface for your geospatial application. You can leverage various UI libraries and components available in the React Native ecosystem to speed up development.
* Integrating a map component: For geospatial applications, you'll need to integrate a map component. React Native provides libraries like react-native-maps and react-native-mapbox-gl that allow you to display maps in your app. These libraries support various map providers, such as Google Maps or Mapbox.
* Communicating with Python: To leverage Python's geospatial capabilities, you can set up a communication bridge between your React Native app and a Python backend. One approach is to create a RESTful API using a Python web framework like Flask or Django. Expose endpoints that accept geospatial data from the mobile app and return the desired results.
* Sending geospatial data to the Python backend: From your React Native app, use HTTP requests to send geospatial data (e.g., coordinates, addresses) to the Python backend. You can utilize libraries like axios or fetch to make these requests.
* Geospatial data processing with Python: In your Python backend, use geospatial libraries such as GeoPandas, Shapely, or PySAL to perform various geospatial operations on the received data. This can include tasks like geocoding, spatial queries, distance calculations, or generating spatial visualizations.
* Returning results to the React Native app: Once the Python backend has processed the geospatial data, return the results as a response to the HTTP request made by the React Native app. The response can be in JSON format or any other format that suits your application's needs.
* Displaying results in the React Native app: Receive the response from the Python backend in your React Native app and update the user interface accordingly. You can render the processed geospatial data on the map component or display it in other UI components.
* Testing and refining: Test your mobile geospatial application thoroughly, ensuring that the communication between React Native and Python works as expected. Iterate on the design, functionality, and performance to refine your app.
* Offline capabilities: Geospatial applications often require offline capabilities, especially when working with maps. React Native provides options for caching map tiles, enabling offline map viewing. You can also leverage Python libraries like GeoPandas to pre-process geospatial data and store it locally on the mobile device for offline access.
* Geolocation: React Native provides built-in support for accessing the device's geolocation data. You can use the Geolocation API to retrieve the user's current location and integrate it with your geospatial application. This data can be sent to the Python backend for further processing or used directly in the app to display the user's location on the map.
* Geocoding and reverse geocoding: Geocoding is the process of converting an address or place name into geographic coordinates, while reverse geocoding involves converting coordinates into meaningful addresses. Python libraries like Geopy or GeoPy provide geocoding and reverse geocoding functionality that can be used in conjunction with React Native to add address search or location-based services to your app.
* Spatial data visualization: Python offers powerful libraries for visualizing geospatial data, such as Matplotlib, Plotly, or Folium. You can process geospatial data on the Python backend and generate visualizations that can be sent back to the React Native app for display. This allows you to present complex spatial data in a user-friendly manner.
Conclusion:
Combining React Native and Python for mobile geospatial applications provides a powerful solution for developing feature-rich, cross-platform apps. React Native offers a seamless user interface development experience, while Python's geospatial libraries provide robust data processing and analysis capabilities. The integration of these technologies enables the creation of mobile geospatial applications with functionalities such as map integration, geolocation, geocoding, offline capabilities, spatial data visualization, and more.

### Algorithms That We Can Posibilly Use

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

These algorithms help users implement basic visual elements and operations when creating tattoo designs. A user-friendly interface and effective integration of these algorithms contribute to making your application more useful and attractive to users.

### Overview of how image sharpening works:

**Load the image:** Read the image using OpenCV’s imread function and store it in a variable.

**Convert the image to grayscale (optional):** If desired, convert the image to grayscale using OpenCV’s cvtColor function. This step is useful if you want to apply sharpening to the grayscale version of the image.

**Create a sharpening filter/kernel:** Define a kernel, which is a small matrix of values, that highlights edges and fine details. Common sharpening kernels include Laplacian, Unsharp Masking, or High Pass filters.

**Apply the sharpening filter:** Use OpenCV’s filter2D function to apply the sharpening kernel to the image. The filter2D function convolves the kernel with each pixel of the image, enhancing the edges and details.

**Adjust the sharpening strength:** You can control the strength of the sharpening effect by adjusting the values in the kernel. Higher values increase the emphasis on edges, while lower values yield a milder sharpening effect.

**Display the original and sharpened images:** Use OpenCV’s imshow function to display the original and sharpened images side by side. You can also save the sharpened image to a file using the imwrite function.


### Computational Methods for Shape Manipulation
Shape analysis is important to many modern applications of computing systems, in several fields such as biology, computer-aided design, the military domain, computer vision, entertainment, etc. These applications can be characterized by the following basic problem types:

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

***

## REFERENCES
[1.] https://blog.logrocket.com/build-react-native-drawing-app-pencilkit/ \
[2.] https://www.dovmemalzemesi.com/blog/icerik/10-dakikada-dovme-igneleri-hakkinda-her-sey \
[3.] https://www.researchgate.net/publication/281923358_Computational_Methods_for_Shape_Manipulation_in_generation_a_literature_review \
[4.] https://techcrunch.com/2016/04/06/inkhunter-is-an-ar-app-for-trying-tattoos-before-you-ink-indelibly/ \
[5.] https://medium.com/brush-brushes-for-procreate/mastering-textures-in-procreate-a-beginners-guide-to-enhancing-your-digital-art-f9f81cea43a5 \
[6.] https://tr.wikipedia.org/wiki/Anasayfa \
[7.] https://www.analyticsvidhya.com/blog/2021/08/sharpening-an-image-using-opencv-library-in-python/ \
[8.] https://www.tutorialspoint.com/computer_graphics/polygon_filling_algorithm.htm \
[9.] https://www.arcjournals.org/pdfs/ijirec/v6-i2/2.pdf \
[10.] http://www.ibrahimcayiroglu.com/Dokumanlar/GoruntuIsleme/Goruntu_Isleme_Ders_Notlari-2.Hafta.pdf