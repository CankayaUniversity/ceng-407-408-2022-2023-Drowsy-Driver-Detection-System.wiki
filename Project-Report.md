#  **Abstract**
The Drowsy Driver Detection System is a project aimed at preventing fatal traffic accidents. One
of the primary causes of road accidents is driver fatigue. Because of long-distance travel, stress, or
sleep deprivation, they get tired or fatigued and may fall asleep. By inventing a drowsinessdetecting system, we want to avoid and reduce such incidents. There are several projects and
hundreds of papers based on the Drowsy Driver Detection System. Because sleepiness and
weariness are two of the most common causes of accidents. Finding answers to these issues both
lessens the pain load on countries' health systems and has the potential to reduce the number of
deaths in accidents drastically. In the report we just stated, several methods and solutions devised
for these have been published. These algorithms primarily aim to extract some aspects from facial
expressions such as yawning, eye, mouth, and head movements. The research concludes with a
thorough bibliography that includes brief explanations of each publication. Our major aim is to try
to avoid accidents using the ways we will employ and will be utilized by us, as well as to reduce
the number of deaths using new algorithms in our system.


**Key words:**
Object Detection, Machine Learning, Artificial Neural Network

# Özet
Drowsy Driver Detection Sistemi, ölümlü trafik kazalarını önlemeyi amaçlayan bir projedir. Trafik
kazalarının en önemli nedenlerinden biri sürücü yorgunluğudur. Uzun mesafeli seyahat, stres veya
uykusuzluk nedeniyle sürücüler yorgunluk veya bitkin düşşme sonucunda uykuya dalabilirler. Bir
uyuşukluk tespit sistemi icat ederek, bu tür olaylardan kaçınmak ve azaltmak istiyoruz. Uykulu
Sürücü Tespit Sistemi'ne dayalı birkaç proje ve yüzlerce makale var. Çünkü uykululuk ve
yorgunluk kazaların en yaygın nedenlerinden ikisidir. Bu sorunlara cevap bulmak, hem ülkelerin
sağlık sistemleri üzerindeki ağrı yükünü azaltır hem de kazalardaki ölüm sayısını önemli ölçüde
azaltma potansiyeline sahiptir. Bu raporda bunlar için geliştirilen çeşitli yöntemler ve çözümler
yayınlandı. Bu algoritmalar öncelikle esneme, göz, ağız ve baş hareketleri gibi srücünün jest ve
mimiklerini baz alarak çıkarım yapmayı amaçlar. Araştırma, her yayının kısa açıklamalarını içeren
kapsamlı bir bibliyografya ile sona ermektedir. Tespit ettiğimiz ve hedeflediğimiz yolları
kullanarak kazaların önüne geçmek ve sistemimizde yeni algoritmalar kullanarak ölüm sayılarını
azaltmak temel amacımızdır.

**Anahtar Kelimeler:**
Nesne Tespiti, Makine Öğrenmesi, Yapay Sinir Ağları

# **1. Introduction**
This paper contains a detailed description of our system. To that end, we will present a project
Literature Review and explain the project's Software Requirement Specification Software Design
Description. We will also present our Work Plan, which will outline how we built our project.

## **1.1. Problem Statement**
It is a project that has the potential to give some improvement to automobile accidents, which are
a worldwide problem that cannot be ignored. In this project, we will strive to solve several
challenges and achieve a better outcome than previous projects in the literature. With its alert
system, our system, which can offer categorization in various scenarios, will attempt to keep the
driver away from situations that may harm the driver's life. Our project, which also focuses on
other aspects, is anticipated to bring answers to technical issues such as data set challenges. When
combined with machine learning, this project can operate more independently than existing
detecting systems

## **1.2. Solution Statement**
To overcome this difficulty, we intended to apply algorithms that would identify solutions to
problems found in the literature. We will aim to expand it further, mostly through CNN.
Furthermore, it will be attempted to more properly categorize the photos acquired using approaches
such as Inception v3. All these tools and strategies will be covered in the SRS and SDD
publications mentioned in this article. We will obtain real-time footage of the driver's face, mouth,
and other features by employing the camera. Face, mouth, and eyes are recognized utilizing dlib
libraries, algorithms, and other artificial intelligence principles. As a result, our system will be able
to incorporate detection, classification, and alerting systems.

## **1.3. Motivation**
This project includes many engineering concepts such as Object detection, Machine learning, and
many more. Thanks to this project, we improve ourselves regarding these concepts. The most
important motivation behind this project idea is helping people by improving the previous system
in terms of face detection and alert system.

# **2.LITERATURE SEARCH**

# **Abstract**
The Drowsy Driver Detection System is a project that aims to avoid deadly traffic accidents. Driver
sleepiness is one of the leading causes of traffic accidents. They get weary or exhausted and may
fall asleep because of long-distance travel, stress, or sleep deprivation. We want to avoid and
decrease such accidents by developing a sleepy detecting system. There are many projects
developed on the Drowsy Driver Detection System and dozens of articles. Because drowsiness and
fatigue are some of the main problems that cause accidents. Finding solutions to these both reduces
the pain burden on the health systems of countries and can significantly reduce the number of
deaths in accidents. Different algorithms and solutions developed for these have been published in
the articles I just mentioned. These algorithms mainly focus on extracting certain features from
facial expressions such as yawning, eye, mouth opening, and head movements. The study closes
with a comprehensive bibliography that includes brief descriptions of each publication. Our main
goal is to focus on trying to prevent accidents via the methods we will use and to be used by us
and focus on reducing the number of deaths with new algorithms of our system.

## 2.1.Introduction
The Drowsy Driver Detection System is a program that controls and processes the drivers'
states and movements, and facial expressions and draws the road accordingly. What we mean by
drawing a road is that it includes different reactions according to the driver's situation. The system
itself must decide this and keep the driver awake. On the other hand, it is thought to be a system
that can give warnings to stop the driver from driving and to get enough sleep. In general, it is a
project that every driver candidate will need and even should have.
According to the World Health Organization (WHO), millions of people die or become
disabled in traffic every year in the world. According to statistics, the main cause of these accidents
is driver fatigue and carelessness. According to the report of the American Automobile
Association, 7% of all accidents and 21% of fatal accidents are due to driver fatigue. According to
another study conducted in the USA, 2% of the accidents that occurred in 2009 were caused by
users being sleep-deprived. Also, according to a 2017 Organization for Traffic Safety survey,
42.4% of drivers drove without at least one or more days of sleep, fewer than six hours of sleep,
and severe for 87.9% of drivers. [1]
Sleeping during a trip is not something that happens suddenly. Specifies a process. During
this process, some statuses indicate different situations such as yawning, the head falling forward,
and the eyes being closed to closing. These need to be determined beforehand. Our work will also
focus here. Our main goal is to examine the eye and mouth states with different formulas and
algorithms and to detect the sleep state early. If this is achieved, many unfortunate situations are
likely to be avoided.
In Section 2, we offered an overview of our research on the Drowsy Driver Detection
approach and the problems that we can run into. In Section 3, we discussed our overall impressions
of the literature, with a focus on the basic algorithms and different methods that we discovered.
The following section also includes a condensed list of "Top Articles" that offer a detailed
overview of the papers we evaluated, and we thought that they are very appropriate for our
research. In Section 5, we organized our collection of papers further into the challenge areas that
each article tries to solve. We conclude with an annotated bibliography that captures the most
recent relevant research in the field of Computer engineering.

## 2.2. Drowsy Driver Detection
Using machine learning/deep learning algorithms, there are numerous studies on drowsy
driving detection systems. The two types of monitoring systems that make up the real-time
detection systems are those that are driver- and vehicle-oriented. Using information gathered by
the car's sensors, such as the location of the vehicle in the lane, steering wheel motions, pedal
pressure, and other factors, the car-oriented device analyzes the driver's habits to determine
whether the driver is sleepy or not. The driver-oriented system uses facial traits to detect sleepiness.
The human face is animated and capable of displaying a variety of emotions. Being one of the
most noticeable features of the human face, human eyes are crucial for object recognition and
facial expression studies. It is helpful to be able to identify eyes when identifying facial features.
Recognizing eyes is helpful when identifying features of a face. The data used in the articles is not
the same for every article. For example, in the paper in [7], the authors used facial expressions to
develop the model. In the article in [9], eye ratio and facial expressions are used as input. In the
article in [16], since the relationship between steering and the level of sleepiness is tried to be
examined, steering data is used as input. In the article in [8], the authors tried to find and predict
the distraction level and drowsiness level using smart glasses. As we mentioned above, although
human eyes, faces, and similarities are of critical importance, different data are used to develop
models.
We are considering using computer vision algorithms used for face recognition. In addition,
using artificial neural networks (CNN), we will ensure that the project includes deep learning
algorithms and learn the status of the driver from the data itself. We will check the accuracy of this
learning with different metrics and try to maximize it. In addition, we will make it permanent
through an android or web application by using the models derived because of this. Thus, the
system will become usable for a long time. Although I said only CNN above, different methods
are used in different articles that we will see in the future. To give a short example of these, RNN
and RF algorithms are used in the article [11]. The articles in [9] and [10] used CNN, the method
we are talking. In the article in [13], unlike the others, ANN combined with DFT was used. The
articles in [18] used artificial neural networks (ANN), support vector machines (SVM), and
adaptive boosting to improve accuracy of model. As a final example, the article in [7] can be given.
QDNN (Quantum Dot Neural Network) algorithm was used to achieve the desired results. In short,
different algorithms can be used according to the purpose of the article. Figure 1 can be shown in
below where you can examine the results of the articles.
![Ekran Alıntısı1](https://user-images.githubusercontent.com/64971014/210825717-8698e93d-ac1b-4ab1-9d2a-b4b0a0f0f207.PNG)

### 2.2.1. Challenges of Drowsy Driver Detection System
Some problems may occur during the implementation phase of this project. We need to
anticipate them. Some of the problems that may occur in the project are:
• Errors that may occur when using the pre-defined dataset
• Difficulty finding training data
• Errors that may occur while performing Face Recognition
If these problems occur, they will be tried to be overcome with different engineering methods and
the project will be successful.
#### 2.2.1.1. Finding Appropriate Dataset and Pre-defined Dataset Problems
This problem has been mentioned in most articles used in the literature. Every dataset
published so far has issues or deficiencies, albeit different from each other. For instance, no videos
were taken in the dark in one, or a data set was not created for individuals using glasses in the other. Due to these problems, when the system encounters such data, the accuracy value will
decrease, and its reliability will decrease. To avoid such issues, both the datasets in the literature
are used, and a dataset created by us is intended to be used in our project. Thus, we will bring a
new dataset to the literature and try to increase the evaluation values of the project.
#### 2.2.1.2. Face Recognition Problem
While using the obtained datasets, the videos will be framed by different libraries used for
computer vision such as OpenCV. It is aimed to make face detection on the obtained frames.
However, the fact that the person in the photo has glasses or the photos are taken in dark
environments can easily prevent detection. To prevent these, different algorithms or different
formulas that can be found in the literature that can detect eye and mouth deficits can be used.
These formulas will be applied to the system by using the facial landmarks to be obtained and
calculations will be made.
### 2.2.2. Field of This Project and Algorithms that are used
The fields of this project are mainly Software and its engineering and Artificial Intelligence.
According to the methods to be used in its content, computer vision, Deep Neural Networks (CNN,
LSTM, etc.) can be added. This list of fields can be further developed with different algorithms to
be added or added. In addition, this project will be developed in python language and basic python
libraries such as Scikit-learn, Keras, Tensorflow, PyTorch, and YOLO will be used. Some of the
methods and libraries mentioned here need to be explained and detailed. In another part, we will
examine different methods and libraries.
#### 2.2.2.1. CNN
For picture identification, CNN, or the Convolutional Neural Network object detection
technique, is utilized. In this approach, we choose distinct areas from various portions of a picture
and attempt to categorize the presence of an item in that region. The CNN algorithm, on the other
hand, can only select a restricted number of areas. 
#### 2.2.2.2. YOLO
The YOLO (You Only Look Once) algorithm is quite different from prior approaches. It has
been taught to do bounding box prediction and classification simultaneously. As a result, the
The YOLO algorithm is quicker than the CNN method. However, YOLO has similarities with earlier algorithms. It also has certain disadvantages. Because each grid may only have two bounding boxes, YOLO may fail if items are too close together. Furthermore, because to spatial constraints,
it has difficulty identifying tiny objects

#### 2.2.2.3. Sckit-learn, Keras, and Tensorflow
Scikit-learn is a popular Python tool for data research and machine learning. It supports a
wide range of operations and offers a variety of algorithms. Scikit-learn also includes
documentation for its classes, methods, and functions, as well as the algorithms that are employed.
TensorFlow is a deep learning math library that is open source. TensorFlow, which is part
of the machine learning cluster, also supports classical machine learning methods and was created
largely for internal Google usage by the Google Brain team. TensorFlow is defined as a deep
learning (Deep learning) library with open-source code. With a single API (Application
Programming Interface), TensorFlow's flexible structure allows calculations on all systems.
Keras is a deep learning package that works atop the previously stated TensorFlow. It is a
Python package that does not define nearly any deep learning model. It is a high-level neural
network API that can be used with not just TensorFlow but also Theano and CNTK.

#### 2.2.2.4. RNN- LSTM
The results of people's experiences and activities provide some opportunities for learning. To
move on, these inferences are stored in memory and reused as necessary. In neural networks, fresh
outputs are produced and stored in memory while some inputs are used repeatedly as needed.
Traditional neural networks lack a system for remembering previously learned information.
Recurrent neural networks (RNNs) are intended to analyze input in time and in sequence and to
transfer information in various steps. A neural network can analyze data that is presented as a time
series and has a relationship between the individual time steps.
A typical step inside the RNN is differentiated by the LSTM. This difference is that new
parameters are created and stored via a variety of mathematical processes, as opposed to a
conventional basic neural network construction. So, when necessary, it is possible to obtain the
input or output data from the preceding steps. By transmitting the data from the previous layer to
the necessary ports and performing mathematical operations, it simultaneously stores an output
value and delivers it as an input to the next layer.
##2.3. Main Findings
While scanning articles, most of the articles prepared on the drowsy driver detection system
focused on 3 basic features. There are 3 basic measurement techniques used to develop the Drowsy
driver detection system. These are Image measure, biological measure, and vehicle measure. First,
let's examine the image measure techniques, which we will also use.
### 2.3.1. Image Measure on Drowsy Driver Detection
It is aimed to conclude by focusing on the facial and eye features through photography. They
try to examine the driver's drowsiness with different algorithms (like CNN-LSTM). In addition,
factors such as blinking and yawning are also used, apart from the state of the plain and face and
the state of the eyes.
### 2.3.2. Biological Measure on Drowsy Driver Detection
Psychological-Biological scales can be obtained by methods such as EEG, and the other
is physical scales that focus on facial, mouth, and body movements. Some models give very good
results in both. These sibyls are one of the methods used to further strengthen the system for drowsy
driver detection systems. Examples of these signals are factors such as brain activity, heart rate,
breathing rate, and body temperature. It can produce more accurate results than those used in the
Image method. Examples of these methods are EEG, ECG, and PPG. In short, to be clear, EEG
examines and categorizes brain signals. ECG examines the electrical activity on the skin. PPG, on
the other hand, focuses on factors such as cam pressure and oxygen content. Again, algorithms
such as LSTM can be used with these data.
### 2.3.3. Vehicle-Based Measure on Drowsy Driver Detection
These measurements focus on the analysis and study of driving patterns. That is, situations
such as tire movements are examined. But it is not very preferred to be used alone. It is generally
used in conjunction with other measurement methods. Examples of these measurements are the
steering wheel and the lateral distance.
As we can understand from the articles in the literature, the main problem in this project is
the diversity of the datasets. Some datasets only contain images in bright environments, while others have recordings in dark environments. Some of them also have different labels such as using and not using glasses. Therefore, the datasets used also significantly affect the results of the article.
In short, data set selection is of great importance. Generally, NTHU Drowsy Driver Detection
(NTHU-DDD) Dataset has been used in the literature. For example, this dataset is used in the
article in [5]. Also, in the article in [1], YawdDD and NTHU are used together, because those
datasets are large content datasets. In [15], and [16] articles, different datasets are used for different
purposes. After a general explanation, we move on to the part where we will examine in detail
some of the articles that we consider very important and selected from the general literature review.
Figure 1 can be shown below which you can examine.
![Ekran Alıntısı2](https://user-images.githubusercontent.com/64971014/210826605-69c37f0e-d8ca-4c8d-b55d-a5019359d3f8.PNG)
## 2.4. Top Papers
Although each article has valuable information, we selected some of the "top papers" from
our literature review. Our aim is to collect the existing data in a general framework. In each article,
different problems were encountered, and different solutions were sought. Examination of these
guides us in our own project. Therefore, it is important to re-examine each article step by step. But
in order not to waste time describing the whole literature, we will examine a few in detail to provide
general information.
Our first article was written by Wanghua Dengi and Ruoxue Wu [2], and the DriCare system,
which can detect fatigue status states such as yawning and blinking from video recordings, is
proposed. In addition, unlike the algorithms used in other literature, a new face-tracking algorithm
has been developed to improve accuracy. This model has 68 basis points. They argue that by using
these points, the driver's status can be easily determined. They say that an accuracy of 92% is
obtained from the model developed using features obtained from the mouth and eye. The model
basically detects eye closure, blinking, and yawning. In addition, the Multiple Convolutional
Neural Networks (CNN)-KCF (MC-KCF) algorithm was used to obtain better results in low-light situations. Multitask convolutional neural networks (MTCNN) are used to detect some situations
that the KCF algorithm cannot detect. Another method used is CNN. They used CNN to detect the
state of the eyes. In short, human face tracking is done with the help of MC-KCF from the data
obtained from the video stream. Then, feature extraction is performed, including mouth and eyes.
The last stage, there is the evaluation part.
In the article [3], they tried to make a real-time application using CNN. Accuracy has been
tried to be increased and the algorithm has been tried to be accelerated as much as possible. Also,
a Fully Designed Neural Network (FD-NN), Transfer Learning in VGG16 and VGG19 with extra
designed layers (TL-VGG) were used to make eye status classification. Considering the scarcity
of the dataset on eye closure detection in the literature, a different dataset (mixture dataset of ZJU)
is presented in the article. It has been used as 3 categories drowsiness detectors as Vehicle-based,
Signal-based and Facial feature-based. In the decision-making phase, unlike other articles, they
adjusted the system according to the actual psychological values. For example, for a healthy
person, blinking is between 100-400 ms. If this number increases to 1 second, it is perceived by
the system as a symptom of fatigue. In addition, if the person is detected blindfolded in 12
consecutive photographs in the data set, the warning system works. Finally, a very high value for
accuracy, such as 99%, is achieved.
In another article [4], the methods found in the literature are divided into 3 categories:
Behavioral, Vehicular, and Physiological parameters-based techniques. Apart from these, the most
used supervised learning algorithms in the literature were tried to detect drowsiness. PERCLOS
was used for eye-based drowsiness detection. In the article, SVM is used for mouth and yawning
classification. The main purpose of using SVM is to reduce the cost. For different situations such
as poor lighting, the driver wearing classes, and the Driver with a mustache, experiments were
made according to each category mentioned above. The most appropriate category for each
situation was found, providing a basis for further research. Although mainly focused on SVM,
CNN and HMM are also used. The differences between them are revealed, so HMM shows a less
error rate, but both CNN and HMM are slow in training and expensive as compared to the SVM
classifiers. The main purpose of this article is to get results by trying different algorithms and
categories for different situations. These results were considered by the authors to form a basis for
further research.
In the article [5], deep architecture called deep drowsiness detection is proposed. This structure includes 3 deep networks to obtain environmental variations and learn local facial
movements and head gestures. The results of these 3 networks are combined with softmax. An
accuracy of around 73.06% was achieved. The networks used are AlexNet, VGG-FaceNet, and
FlowImageNet. It was used to collect features related to AlexNet's drowsiness. VGG-FaceNet has
been used to obtain facial features for different situations such as ethnicities, and hairstyles.
FlowImageNet was used to find out whether facial and head movements from sequential images
were related to drowsiness. Every three networks are independently fine-tuned for multi-class
drowsiness classification. In addition, 2 different ensemble strategies were used. One of them is
independently averaged architecture (IAA), and the other is feature-fused architecture (FFA). The
The NTH Drowsy Driver Detection dataset is used in the article.
In another article [1], studies were carried out on 2 different datasets. These are the YawdDD
and NthuDDD datasets. Unlike other articles, it is recommended by the authors to use Multitasking Convolutional Neural Network (ConNN*) to find drowsiness in this article. As a feature
of this algorithm, both eye and mouth information can be categorized at the same time. This feature
provides the model with both great speed and storage space. Calculations of the duration and
percentage of closed eyes (PERCLOS) as well as the frequency and duration of mouth and yawning
sneezes are used to assess driver fatigue (FOM). As a result of this study, a very high value of
98.81% was obtained. The proposed system can simulate how the interaction between the mouth,
eyes, and face.
This article [11] explains the technology developed to detect drowsy behavior based on the
result that a drowsy driver exhibits more drowsy behavior. Since it is difficult to measure
physiological signals in the developed behavior detection technology, it is preferred to use driving
information. Driving information was obtained from experiments using simulators. The input
parameters used consist of lateral acceleration, longitudinal acceleration, and steering angles. These
parameters were investigated in different time periods. ANN and RF were used as algorithms. It
turned out that the RF algorithm is better at examining data sets than the ANN algorithm. The
studies conducted in the article provided a high accuracy of 84.8% and it was concluded that it can
be used in real vehicles.
In the article [17], These characteristics are included in the new sleepy driving prevention
system that is proposed in the current development. The suggested system, known as a
wakefulness-keeping support system (WKSS), is made up of an active gaming system (AGS),
which corresponds to the second and third characteristics, and a drowsiness detection system (DDS), which corresponds to the first feature. These characteristics are included in the new sleepy
driving prevention system that is proposed in the current development. The suggested system,
known as a wakefulness-keeping support system (WKSS), is made up of an active gaming system
(AGS), which corresponds to the second and third characteristics, and a drowsiness detection
system (DDS), which corresponds to the first feature.
According to the research [12], 23.5% of traffic accidents were caused by the driver being
sleepy. This article focuses on two models to find a solution to this problem. Two models are
proposed in this research. The first model can determine whether a driver is sleepy. The first model
is successful in detecting whether the driver is drowsy, while the second Model is designed to
detect if the driver yawns, blinks, or speaks. A total of 12 different situations were detected and
defined by the second model. Indicators showing that the driver is sleepy are defined using
multitask learning. The accuracy of the model was 92.40%. The second model is a multi-class
the model that can recognize the driver's condition, such as whether they are chatting, blinking or
yawning. Driver drowsiness signs are discovered through multitasking learning.
In the last article [6], a different parameter was used compared to other articles. Gold standard
brain bio-physiological signal and facial expression data were used to detect early drowsiness.
Data were obtained from a group of 10 people. ANN was used to process them and reveal a model.
Different features such as EAR, MAR, and FL are used. (ie, eye aspect ratio (EAR), mouth aspect
ratio (MAR), face length (FL)) It has been suggested that the model created with ANN together
with these features gives the best results.
These articles are part of our overall literature review. You can find many more detailed articles in
the References section.
## 2.5. Conclusion
Drowsy Driver Detection System has recently become the most important vehicle part used
by vehicle companies. Because the number of people who lost their lives in traffic is also
increasing. Therefore, R&D resources transferred to these systems are increasing day by day and
research is increasing. Therefore, every effort and time given to this project is very valuable to us.
As we can see from our literature review, ANN and its derivative algorithms are generally used in
this field. Because they both give very good results and are less expensive than other algorithms. In addition, facial expressions are mainly used for drowsiness detection, although there are
approaches in more than one category. We will focus on this in our project. Another issue is the
dataset problem. Although there is more than one dataset in the market, we have found the most
suitable one thanks to this research. With different evaluation results, the best dataset became
easily selectable. Finally, this literature review we have done has been written to form a general
idea and to form a basis for the project to be done.
## 2.6. References
[1] B. K. Savaş and Y. Becerikli, "Real Time Driver Fatigue Detection System Based on
Multi-Task ConNN," in IEEE Access, vol. 8, pp. 12491-12498, 2020
[2] Deng, W., & Wu, R. (2019). Real-time driver-drowsiness detection system using facial
features. Ieee Access, 7, 118727-118738.
[3] Hashemi, M., Mirrashid, A., & Beheshti Shirazi, A. (2020). Driver safety development:
Real-time driver drowsiness detection system based on convolutional neural
network. SN Computer Science, 1(5), 1-10.
[4] Ramzan, M., Khan, H. U., Awan, S. M., Ismail, A., Ilyas, M., & Mahmood, A. (2019).
A survey on state-of-the-art drowsiness detection techniques. IEEE Access, 7, 61904-
61919.
[5] Park, S., Pan, F., Kang, S., & Yoo, C. D. (2016, November). Driver drowsiness
detection system based on feature representation learning using various deep networks.
In Asian Conference on Computer Vision (pp. 154-164). Springer, Cham
[6] Inkeaw, Xu, L., Li, S., Bian, K., Zhao, T., & Yan, W. (2014, February). Sober-Drive:
A smartphone-assisted drowsy driving detection system. In 2014 International
conference on computing, networking, and communications (ICNC) (pp. 398-402).
IEEE.
[7] A. Mustafa Hilal, A., Elkamchouchi, D. H., Alotaibi, S. S., Maray, M., Othman, M.,
Abdelmageed, A. A., ... & Eldesouki, M. I. (2022). Manta Ray Foraging Optimization
with Transfer Learning Driven Facial Emotion Recognition. Sustainability, 14(21),
14308.
[8] -J. Chang, L. -B. Chen and Y. -Z. Chiou, "Design and Implementation of a DrowsinessFatigue-Detection System Based on Wearable Smart Glasses to Increase Road Safety,"
in IEEE Transactions on Consumer Electronics, vol. 64, no. 4, pp. 461-469, Nov. 2018,
doi: 10.1109/TCE.2018.2872162.
[9] R. Jabbar, M. Shinoy, M. Kharbeche, K. Al-Khalifa, M. Krichen and K. Barkaoui,
"Driver Drowsiness Detection Model Using Convolutional Neural Networks
Techniques for Android Application," 2020 IEEE International Conference on
Informatics, IoT, and Enabling Technologies (ICIoT), 2020, pp. 237-242, doi:
10.1109/ICIoT48696.2020.9089484.
[10]BenJi, Y., Wang, S., Zhao, Y., Wei, J., & Lu, Y. (2019). Fatigue state detection based
on multi-index fusion and state recognition network. IEEE Access, 7, 64136-64147.
[11]Wang, M. S., Jeong, N. T., Kim, K. S., Choi, S. B., Yang, S. M., You, S. H., ... & Suh,
M. W. (2016). Drowsy behavior detection based on driving information. International
journal of automotive technology, 17(1), 165-173.
[12]Seetharaman, R., Sridhar, S., & Mootha, S. (2020, October). Detection and State Analysis of Drowsiness using Multitask Learning with Neural Networks. In 2020
Fourth International Conference on Intelligent Computing in Data Sciences (ICDS) (pp.
1-8). IEEE.
[13]Inkeaw, P., Srikummoon, P., Chaijaruwanich, J., Traisathit, P., Awiphan, S., Inchai, J.,
... & Theerakittikul, T. (2022). Automatic driver drowsiness detection using artificial
neural network based on visual facial descriptors: pilot study. Nature and science of
sleep, 14, 1641-1649.
[14]Sahayadhas, A., Sundaraj, K., & Murugappan, M. (2012). Detecting driver drowsiness
based on sensors: a review. Sensors, 12(12), 16937-16953.
[15]Dwivedi, K., Biswaranjan, K., & Sethi, A. (2014, February). Drowsy driver detection
using representation learning. In 2014 IEEE international advance computing
conference (IACC) (pp. 995-999). IEEE.
[16]Eskandarian, A., & Mortazavi, A. (2007, June). Evaluation of a smart algorithm for
commercial vehicle driver drowsiness detection. In 2007 IEEE intelligent vehicles
symposium (pp. 553-559). IEEE.
[17]Ibe, T., Fujiwara, K., Hiraoka, T., Abe, E., & Yamakawa, T. (2020). Development of
Game-Like System Using Active Behavior Input for Wakefulness-Keeping Support in
Driving. IEEE Transactions on Intelligent Vehicles, 6(2), 323-332.
[18]Coetzer, R. C., & Hancke, G. P. (2011, June). Eye detection for a real-time vehicle
driver fatigue monitoring system. In 2011 IEEE Intelligent Vehicles Symposium (IV)
(pp. 66-71). IEEE.
# 3.SOFTWARE REQUIREMENT SPECIFICATION
## 3.1. Introduction
Driver drowsiness detection means that technology to helps avoid accidents caused by the
drowsiness of the driver. According to data from the US National Highway Traffic Safety
Administration (NHTSA), approximately 100,000 accidents (1.5% of all accidents) and
approximately 1500 deaths per year (4% of all fatal accidents) occur each year due to tired and
sleepless driving. A method that can be a solution to these problems, developing applications is a
fundamental goal around the world. Object detection is the basic method we have that can detect
this problem. We must develop it and turn it into an application. Different research around the
world has been made and continues to be done about drowsy driver detection. In our project, we
can develop a method that can result in the problems presented in the project. We can even put
forward a project that can be integrated into real life by taking it further concerning other projects.
In addition, we are proud to be able to apply artificial intelligence and machine learning to such a
problem occurring worldwide. The core focus of our app is drivers. Operations such as detection,
estimation, and inspection proceed entirely through the driver. Car companies are also the people
who need to integrate this app with cars.
###3.1.1. Purpose of This Document
In this project, our goal is to develop a system that detects the drowsiness of drivers from
momentary videos of them. The main purpose of this project designs a warning system for drivers
to decrease the accidents that occur from drowsiness. This project is not a solution for drowsiness,
it is just a warning and precautionary system. To prevent adverse events that may occur during car
driving, the images of the driver will be watched instantly and thanks to our application, the
behavior of the driver will be examined. In any sleep state, our alert system will work, as a result,
we will try to eliminate the problem without panicking the driver. While doing the project, we
design to provide diverse software requirements such as Artificial Intelligence, Deep Learning,
and Machine Learning. This SRS document contains the project requirements and Software
Requirements Specification for drowsiness detection.
### 3.1.2. Scope of the Project
Our project is aimed to make an application that will determine the state of sleep by examining
the state and movement of the user. This determination will not be based solely on the application
of computer vision. Of course, there will be instant eye, mouth, and face detection, but it is
aimed to use machine learning while eyes detection. In mouth detection, using facial points
obtained through different libraries such as dlib, the number of yawning will be counted instantly,
and a warning will be given to the user after passing a certain threshold. Just keeping the user's
eyes closed for a long time will not be the only option for detecting the user's condition. There are
several different projects in this area. We aim to make an integrated system with the car and not
focus only on eye conditions. In addition, it is aimed to improve the detection of drowsiness
according to different environmental conditions. Our system will mainly include:
• Face (Object) Detection for detecting drowsiness
• Deployed trained model for classification
• Warning System
### 3.1.3. Product Overview
The Drowsy Driver Detection System is a project that aims to avoid deadly traffic accidents.
Driver sleepiness is one of the leading causes of traffic accidents. They get weary or exhausted and may fall asleep because of long-distance travel, stress, or sleep deprivation. We want to avoid and
decrease such accidents by developing a sleepy detecting system. Therefore, we will achieve this
goal and launch it, thanks to the application we have developed. In this section, the IDE, algorithm,
and similar things to be used in the project will be briefly mentioned. In addition, general terms to
be used in the project will be briefly mentioned, and important issues such as User Characteristics,
Overview of Functional Requirements will be mentioned.

### 3.1.3.1. Product Perspective
Our project includes different computer science concepts: detection algorithms (Yawning
detection method, Eyeblink monitoring method), machine algorithms, and computer vision. We
will use many programming languages for these strategies, including Python and C#. Furthermore,
different algorithms (YOLO, CNN, and so on), libraries (Flask, Scikit-learn, Keras, and
Tensorflow), and IDEs (Jupyter Notebook, Spyder, Kagle) are utilized in the development process.
Different algorithms and different IDEs can be used for different situations. Because, as we saw in
the literature review, there are multiple algorithms used. No matter how much CNN we said we
would use, we believe that using pre-trained models such as Inception and VGG thanks to transfer
learning can give us better results in developing our application. We will not only do detection but
also turn our project into a web application on a web platform. We will make an application that
users will want to use, both in terms of usability and appearance.
#### 3.1.3.2. Glossary (Definitions, Acronyms, and Abbreviations)
![Ekran Alıntısı3](https://user-images.githubusercontent.com/64971014/210827454-894f8225-650f-4947-a575-61d076bf8d0e.PNG)
![Ekran Alıntısı4](https://user-images.githubusercontent.com/64971014/210827478-751ee74e-9feb-438c-8e8c-69db1a384264.PNG)

#### 3.1.3.3. Overview of Functional Requirements
![Ekran Alıntısı5](https://user-images.githubusercontent.com/64971014/210827602-b3a368e4-af0c-4332-a09a-4ef83fa3c11c.PNG)

####  3.1.3.4. Product Functions
This section will explain the basic functions that will be used in the project. These functions
will be explained in more detail later in the srs document.
*  Detection of Face, Eye, and Mouth: In this part, the face frames of the driver will be
obtained thanks to libraries such as OpenCV, dlib. Thanks to these frames, the system will
perform the other requirements by applying classification. It is one of the most important
parts of the project.
* Capture Real-time Video: Thanks to the camera system, the driver's video, which will
contain all her facial expressions, will be automatically uploaded to the system, and the
processes will continue through these photos.
*  Alert System: According to the result of the classification system, if drowsiness is detected
in the driver, the driver will be warned with a non-irritating signal so that the user can focus
on the road and regain herself.
* Classification of Driver’s Status: The pre-trained model will be applied on the available
frames. As a result of this application, it will be discovered whether the user is drowsy, and
after these actions, a warning will be sent to the alert system so that he can act.
#### 3.1.3.5. User Classes and Characteristics
##### 3.1.3.5.1.Driver
The driver is the person responsible for driving the car. The image will be taken by the camera
system. The driver is the person whose image will be processed by the other system and drowsiness
detection will be made. The tasks of the driver are given below:
*  Driving a car
* Starting the application
#####  3.1.3.5.2.System
It is the characteristic system that will do the main operations of the application. All face
detection operations, warning operations, and making the camera shoot video are part of the trained
model. It constitutes the main and significant part of the project. Tasks of the system are given
below:
* Face recognition system
* Implementation of the trained model
* Making Classification (Drowsiness detection)
* Making a video of the driver
* Obtaining frames from video
* Detection of the mouth and eye areas
* Activation of the warning system in case of detected drowsiness
* Ensuring system recovery in any system error

#### 3.1.3.6. Constraints
This system starts to take a video of the driver after startup. The frames obtained from this
video; it tries to predict the driver's condition with the help of pre-trained models. According to
this prediction result, the system may give an alert. That is, the system decides for itself whether
there is a suspicious situation or not. In addition, thanks to the mouth opening obtained while performing face detection, it can reach the yawning number and give a warning after a certain
number. Therefore, it must always work correctly. There are some cases where this system requires
limitations.
* An attempt has been made to find a solution to the drowsiness problem. However, it is
difficult to find a solution for each different situation. Likely, the project will not work
well in certain environmental conditions.
•
* In the eye recognition process, which plays an important role in the perception of the
drowsiness state, it becomes difficult for the system to function properly when different
eye positions occur. For this, mouth detection is also used, but the same problem applies
here.
* Keeping the user's head down causes the system to misunderstand the status of the
drowsiness.
* There is no dual-user availability.
* If the system cannot identify the status of drowsiness in seconds, the system should give
an alert about the identification.
* The model we will develop for this project strongly depends on ambient light.
* Face, eye detection etc. are strongly dependence on distance of camera from driver face

##### 3.1.3.7. Dependency and Assumptions
We will assume that this system is used under some the following assumptions and
dependencies.
* The device is connected to an integrated camera system in the car.
* For now, it is assumed that the driver is driving in the dark.

##  3.2. Requirement Specification

### 3.2.1. Detailed Description of Functional Requirements

#### 3.2.1.1. Use Case Diagram

![Ekran Alıntısı6](https://user-images.githubusercontent.com/64971014/210828413-806524f4-119c-4f24-a9e4-8b059b996bed.PNG)

#### 3.2.1.2. Use Cases

##### 3.2.1.2.1.Driver Use Cases

![Ekran Alıntısı7](https://user-images.githubusercontent.com/64971014/210828692-c7c00f3c-a042-475e-a632-b6c3107690ad.PNG)
![Ekran Alıntısı8](https://user-images.githubusercontent.com/64971014/210828709-3722a86a-6731-4ace-8bb3-bada905b28e3.PNG)

##### 3.2.1.2.2. System Use Cases
![Ekran Alıntısı9](https://user-images.githubusercontent.com/64971014/210829270-f9a830ca-eb67-474f-9dc3-04c91d6fd935.PNG)
![Ekran Alıntısı10](https://user-images.githubusercontent.com/64971014/210829275-863115a5-f8c8-485a-99cf-0d6b5fafe137.PNG)
![Ekran Alıntısı11](https://user-images.githubusercontent.com/64971014/210829280-2d64403e-ab2f-4e7c-b7dc-203bed9c6596.PNG)
![Ekran Alıntısı12](https://user-images.githubusercontent.com/64971014/210829284-98a1d549-cda5-4af5-ae36-135a9c673aed.PNG)
![Ekran Alıntısı13](https://user-images.githubusercontent.com/64971014/210829327-35b60b41-e99a-4d43-b435-97ea89e678fc.PNG)
![Ekran Alıntısı14](https://user-images.githubusercontent.com/64971014/210829329-92f750ef-bc5e-4f7c-96b8-820a9ab7fa45.PNG)
![Ekran Alıntısı15](https://user-images.githubusercontent.com/64971014/210829336-5ee2791d-428e-46d1-9f39-16c0b7aa1ceb.PNG)
![Ekran Alıntısı16](https://user-images.githubusercontent.com/64971014/210829338-7136e57d-fea5-4001-855b-95874d6f78ea.PNG)

### 3.2.2. Non-Functional Requirements

#### 3.2.2.1. Performance Requirements

![Ekran Alıntısı17](https://user-images.githubusercontent.com/64971014/210829534-1d4cc2fb-3cf0-4e39-b429-dcd500108c71.PNG)

#### 3.2.2.2. Safety Requirements

![Ekran Alıntısı18](https://user-images.githubusercontent.com/64971014/210829666-ae8930e3-a78b-49e5-ac32-de359eb37392.PNG)

#### 3.2.2.3. Security Requirements

![Ekran Alıntısı19](https://user-images.githubusercontent.com/64971014/210829772-2a869b93-f4ba-4bb1-b821-75f1e6c8a1ca.PNG)

#### 3.2.2.4. Software Quality Attributes

![Ekran Alıntısı20](https://user-images.githubusercontent.com/64971014/210829893-e1e8691e-7729-4a22-98e8-0339de479ae5.PNG)

## 3.3. References
* IEEE Computer Society. (2009). IEEE Standard for Information Technology—Systems
Design— Software Design Descriptions. IEEE. New York: IEEE. IEEE Std 1016
* Sommerville, I. (2016). Software engineering. Boston: Pearson Education Limited
# 4.SOFTWARE DESIGN DESCRIPTION
# 4.1. Introduction
This Software Design Description Report provides understandable information on what kind
of system software should include in our project. This document includes the design of the system
in the project we will develop, and a general description of the methods used. In this project, we
will use software techniques while developing the system. For this software part, we will take help
from python language. In general, our system includes a camera system, detection system,
classification system, and alert system. We will take help from the OpenCV library and the Dlib
library for the Camera and Detection system. OpenCV will be used for both object detection and
face detection. The dlib library will act as an auxiliary library for face detection. For the
The classification system, it is possible to use the CNN-Inception v3 algorithm included in the
TensorFlow library. It can be replaced with a better algorithm in future development stages. For
the alert system, help will be taken from the libraries in python. The Flask framework will be used
for a web application. It is considered to use this framework as it will be easier to integrate with
Python. These techniques will be explained in detail in later sections.
### 4.1.1. Purpose of This Document
This document outlines what needs to be done and how the system can be built. As a result,
the paper includes all the interfaces, diagrams, and interactions that we used during the development of the project.
### 4.1.2. Scope of the Project
Our project scope is to create an application that analyzes the user's behavior and status to
identify their current level of sleep. The use of computer vision will not be the only factor
considered in making this decision. Naturally, instantaneous face, mouth, and eye detection will
also be possible, but the goal is to apply machine learning for eye detection. The number of
yawning will be immediately counted in mouth detection utilizing face points gathered from
various libraries, such as dlib, and a warning will be given to the user after exceeding a specified
threshold. The user's status cannot be determined by keeping their eyes closed for an extended
period. In this area, numerous initiatives are underway. Instead of just focusing on eye issues, we
want to create a system that works with the car. Additionally, it aims to enhance sleepiness
detection considering various environmental factors. Our system will mostly consist of:
* Face Detection for checking drowsiness
* Eye, Mouth Detection for checking yawning and drowsiness
* Classification with Machine Learning Model
* Alert System for avoiding drowsiness
### 4.1.3. Glossary (Definitions, Acronyms, and Abbreviations)
![Ekran Alıntısı21](https://user-images.githubusercontent.com/64971014/210830349-298f8bb0-b052-4ccd-91d3-7250cdd437a6.PNG)
![Ekran Alıntısı22](https://user-images.githubusercontent.com/64971014/210830429-b7014a89-97af-4e03-bc4c-027972d02378.PNG)
### 4.1.4. Overview of This Document
We attempted to present a detailed design description of the Drowsy Driver Detection System in
this SDD. As a result, we expressed our system's design assertions. In the first section, we present
a brief overview of our system and discuss its essential characteristics. We classified the first part
as 1.1. Purpose and Scope. Glossary 1.2, Stakeholders and Their Concerns 1.3. In 1.1. Purpose
of this Document section, we indicated what this document seeks to convey, as well as the scope
of this project. All special terminology used in this report is defined in 1.3. Glossary. Also, in the
2. Reference part, we indicated references that we used while creating this document.
Following that, in the 4. The system Design part, we revealed our system's full design architecture.
It is divided into three sections: 4.1. Architectural Design and 4.2. User Interface Design, 4.3.
Requirement Matrix. In 4.1. Architectural Design, we presented many schematics of our system
and explained the context of the design idea behind the system. The User Interface Design section
in 4.2 outlines the overall structure of our system. These designs are presented in the form of
figures with brief descriptions. We supplied a table structure in the 5. Requirement Matrix section
that demonstrates the link between components and requirements contained in the SRS document.
We created a link between system components and requirements for this purpose by describing
which requirement is achieved by which component. We verified that each need is linked to the
required component. As a result, this paper will serve as a guideline for drivers to comprehend the
Drowsy Driver Detection System's overall design architecture
## 4.2. System Design
This part of system design includes the Architectural Design of the system and problem
description, and it includes which technologies will be used in our project, User Interface Design,
and Hardware Design. Also, it contains some diagrams such as Sequence Diagram, Activity
Diagram, Data Flow Diagram, and Class Diagram.
###  4.2.1. Architectural Design

To offer a clearer understanding of our architectural design, we explained the challenge,
technologies employed, and many diagrams in this part. As we discussed in earlier parts, our
system will perform three major functions. As a result, we will create an architecture that includes
these duties. The primary construction of the Drowsy Driver Detection System is shown in Figure 1.


![Ekran Alıntısı23](https://user-images.githubusercontent.com/64971014/210830766-5ec4eeca-cefc-4a47-a765-44263d3d5996.PNG)

#### 4.2.1.1. Problem Description
It is a project that has the capacity to provide a certain amount of improvement to car
accidents, which are a problem that cannot be ignored around the world. We will try to find
solutions to some problems in this project, which we set out to obtain a better result than other
projects in the literature. Our system, which can provide classification under different conditions,
will try to keep the driver away from situations that may endanger the driver's life with its alarm
system. Our project, which also focuses on different features, is expected to provide solutions to
technical problems such as data set problems. This project, integrated with machine learning, can
work more autonomously than other detection systems. From the moment the driver starts the
application, our project will do its best to ensure the driver's safety.
#### 4.2.1.2. Technologies Used
There are all the software tools we will use in our system below:
* Python
* We use Python for many operations in our system such as Image Processing, Object
Detection and Machine Learning.
* Jupyter Notebook
 Jupyter Notebook is an open-source development platform for Python.
* Image Processing
 In the field of computer engineering, image processing is used to apply computer
algorithms to perform image processing on images.
* Object Detection
 In the field of computer vision, object detection is used for applying computer vision
algorithms to perform the detection of an object to an image.
* Machine Learning
We will use Machine Learning Techniques for the classification of drowsiness and
the detection of closed, and open eyes in our system. We will use CNN-Inception v3
algorithms. It is the best option for the classification of images and object detection. It is
thought of as a database of classified objects.
* Web Application
 We will use Flask for making web applications in our system to integrate with the backend
of our system. Flask is a micro web framework that is written in Python.
#### 4.2.1.2. Technologies Used
There are all the software tools we will use in our system below:
* Python
 We use Python for many operations in our system such as Image Processing, Object
Detection and Machine Learning.
* Jupyter Notebook
 Jupyter Notebook is an open-source development platform for Python.
* Image Processing
 In the field of computer engineering, image processing is used for applying computer
algorithms to perform image processing on images.
* Object Detection
 In the field of computer vision, object detection is used for applying computer vision
algorithms to perform the detection of an object to an image.
* Machine Learning
 We will use Machine Learning Techniques for the classification of drowsiness and
the detection of closed, and open eyes in our system. We will use CNN-Inception v3
algorithms. It is the best option for the classification of images and object detection. It is
thought of as a database of classified objects.
* Web Application
 We will use Flask for making web applications in our system to integrate with backend
of our system. Flask is a micro web framework that is written in Python.
 OpenCV: This library is used to get video streaming via Camera.
 Scikit-learn: This library is used for applying machine learning algorithms. (SVM,
Clustering etc.)
 TensorFlow: This library is used for applying machine learning algorithms. (ANN etc.)
 Pandas: This library offers different operations for manipulating data.
 Matplotlib: This library is used for visualization, etc.
* Operating System
 Windows or Linux
#####  4.2.1.2.2.Hardware Requirements Specification
* Laptop with basic hardware
* Camera
#### 4.2.1.3. Data Flow Diagram
In Figures 2,3,4,5,6 of this section, data flow diagrams are stated.

 
![Ekran Alıntısı24](https://user-images.githubusercontent.com/64971014/210831735-786d4490-4383-4536-bd54-a54416ba2f09.PNG)
![Ekran Alıntısı25](https://user-images.githubusercontent.com/64971014/210831759-cfdf3d0c-fd28-4569-97c1-e5c1a515a05f.PNG)
![Ekran Alıntısı26](https://user-images.githubusercontent.com/64971014/210831763-b505d047-2206-4d94-9cd0-8e0a10bac6a6.PNG)
#### 4.2.1.4. Activity Diagram

In figure 7, the activity diagram is shown.


![Ekran Alıntısı27](https://user-images.githubusercontent.com/64971014/210831928-08d0e4ba-363f-42d4-b1af-116ac4441f03.PNG) 

#### 4.2.1.5. Class Diagram

In figure 8, class diagram is shown.


![Ekran Alıntısı28](https://user-images.githubusercontent.com/64971014/210832202-24d3dc3e-6a4c-47f8-99e9-56bf98719438.PNG)
#### 4.2.1.6. Sequence Diagram


In figure 9, an activity diagram is stated.

![Ekran Alıntısı29](https://user-images.githubusercontent.com/64971014/210832176-3e6d88be-44e5-4d39-9204-569a69098c07.PNG)
### 4.2.2.User Interface Design
#### 4.2.2.1. Login Page

![Ekran Alıntısı30](https://user-images.githubusercontent.com/64971014/210832344-a47ae291-6935-4bee-a2e0-a3cf329eebdd.PNG)

In the figure above, there is the login page of our application. Driver must log in before using
our app. After this entry, the processes will start automatically. It is designed so that the user can
use it easily and get used to it immediately. Thanks to this design, it is aimed to attract the attention
of the user to the system and to increase its efficiency.
#### 4.2.2.2. Password Page
![Ekran Alıntısı31](https://user-images.githubusercontent.com/64971014/210832498-c2a6887e-cf07-4608-aa20-5188eeb9e563.PNG)

In this figure, the system is the interface to be used to enable the driver to log in again when
an error occurs in any input

#### 4.2.2.3. Detection Page

![Ekran Alıntısı32](https://user-images.githubusercontent.com/64971014/210832694-fbf2160a-3fef-4de8-bb3d-d2641b79f9ce.PNG)

This part is the main part of the application. There is a section where the classification and
detection results are shown, and even the values and warning system according to these results. It
is a very important interface for the system. It is designed simply so that the user can easily perceive
the alert system in any situation.

#### 4.2.2.4. Create Account Page

![Ekran Alıntısı33](https://user-images.githubusercontent.com/64971014/210832848-babf3bf2-3003-4398-94b2-730cca7e6ed8.PNG)

In the figure above, there is the create account page of our application. Driver must create an
account before loginning our app. After this entry, the system will direct the user to the login page
automatically. It is designed so that the user can use it easily and get used to it immediately. Thanks
to this design, it is aimed to attract the attention of the user to the system and to increase its
efficiency.

## 4.3. Requirements Matrix

![Ekran Alıntısı34](https://user-images.githubusercontent.com/64971014/210832967-73f407eb-77ad-4754-85d4-8ca97e3b2d7b.PNG)

## 5.1. References
* IEEE Computer Society. (2009). IEEE Standard for Information Technology—Systems
Design— Software Design Descriptions. IEEE. New York: IEEE. IEEE Std 1016
* Sommerville, I. (2016). Software engineering. Boston: Pearson Education Limited.
* Öztürk, M., Küçükmanı̇Sa, A., & Urhan, O. (2022). Drowsiness detection system based on
machine learning using eye state. Balkan journal of electrical and computer engineering, 10(3),
258-263.
* Park, S., Pan, F., Kang, S., & Yoo, C. D. (2017). Driver drowsiness detection system based on
feature representation learning using various deep networks. In Asian Conference on Computer
Vision (pp. 154-164). Springer, Cham.
* Santoshi, M. G. (2020). AUTOMATED DRIVER DROWSINESS DETECTION FOR NON
2 WHEELERS (Doctoral dissertation, Andhra University).
* BAHARU, B. (2013). DRIVER DROWSINESS DETECTION BY USING WEBCAM.
# 6.WORK PLAN
The figure below depicts our work plan, which defines our tasks for completing the project.
We split them into rows and assigned due dates to each task. We divided each assignment evenly
as a team. As a result, each team member worked on each job listed on the Work Plan table. After
completing each job, the adviser provides comments.

![Ekran Alıntısı35](https://user-images.githubusercontent.com/64971014/210833141-e5bf9f86-a70c-4421-9a09-a798d7fe6e01.PNG)




