# 1. Introduction
Driver drowsiness detection means that technology helps avoid accidents caused by the
drowsiness of the driver. According to data from the US National Highway Traffic Safety Administration
(NHTSA), approximately 100,000 accidents (1.5% of all accidents) and approximately 1500 deaths per
year (4% of all fatal accidents) occur each year due to tired and sleepless driving. A method that can be a
solution to these problems, developing applications is a fundamental goal around the world. Object
detection is the basic method we have that can detect this problem. We must develop it and turn it into an
application. Different research around the world has been made and continues to be done about drowsy
driver detection. In our project, we can develop a method that can result in the problems presented in the
project. We can even put forward a project that can be integrated into real life by taking it further
concerning other projects. In addition, we are proud to be able to apply artificial intelligence and machine
learning to such a problem occurring worldwide. The core focus of our app is drivers. Operations such as
detection, estimation, and inspection proceed entirely through the driver. Car companies are also the
people who need to integrate this app with cars.
##  1.1. Purpose
In this project, our goal is to develop a system that detects the drowsiness of drivers from momentary
videos of them. The main purpose of this project designs a warning system for drivers to decrease the
accidents that occur from drowsiness. This project is not a solution for drowsiness, it is just a warning
and precautionary system. To prevent adverse events that may occur during car driving, the images of the
driver will be watched instantly and thanks to our application, the behavior of the driver will be examined.
In any sleep state, our alert system will work, as a result, we will try to eliminate the problem without
panicking the driver. While doing the project, we design to provide diverse software requirements such
as Artificial Intelligence, Deep Learning, and Machine Learning. This SRS document contains the project
requirements and Software Requirements Specification for drowsiness detection.

##  1.2. Scope
Our project is aimed to make an application that will determine the state of sleep by examining the
state and movement of the user. This determination will not be based solely on the application of computer
vision. Of course, there will be the instant eye, mouth, and face detection, but it is aimed at using machine
learning while eyes detection. In mouth detection, using facial points obtained through different libraries
such as dlib, the number of yawning will be counted instantly, and a warning will be given to the user
after passing a certain threshold. Just keeping the user's eyes closed for a long time will not be the only
option for detecting the user's condition. There are several different projects in this area. We aim to make
an integrated system with the car and not focus only on eye conditions. In addition, it is aimed to improve
the detection of drowsiness according to different environmental conditions. Our system will mainly
include:
*  Face (Object) Detection for detecting drowsiness
*  Deployed trained model for classification
*  Warning System

##  1.3. Product Overview
The Drowsy Driver Detection System is a project that aims to avoid deadly traffic accidents. Driver
sleepiness is one of the leading causes of traffic accidents. They get weary or exhausted and may fall
asleep because of long-distance travel, stress, or sleep deprivation. We want to avoid and decrease such
accidents by developing a sleepy detecting system. Therefore, we will achieve this goal and launch it,
thanks to the application we have developed. In this section, the IDE, algorithm, and similar things to be
used in the project will be briefly mentioned. In addition, general terms to be used in the project will be
briefly mentioned, and important issues such as User Characteristics, Overview of Functional
Requirements will be mentioned.

###  1.3.1. Product Perspective
Our project includes different computer science concepts: detection algorithms (Yawning detection
method, Eyeblink monitoring method), machine algorithms, and computer vision. We will use many
programming languages for these strategies, including Python and C#. Furthermore, different algorithms
(YOLO, CNN, GANs and so on), libraries (Flask, Scikit-learn, Keras, and Tensorflow), and IDEs (Jupyter
Notebook, Spyder, and Kaggle) are utilized in the development process. Different algorithms and different
IDEs can be used for different situations. Because, as we saw in the literature review, there are multiple
algorithms used. No matter how much CNN we said we would use, we believe that using pre-trained
models such as Inception and VGG thanks to transfer learning can give us better results in developing our
application. We will not only do detection but also turn our project into a web application on a web
platform. We will make an application that users will want to use, both in terms of usability and
appearance.

###  1.3.2. Glossary

| Term   | Definition |
| --------------------------------------------------| -------------------------------------------------------------------------------|
| Actor | An actor can be a user like a driver. It can be also another software system that interacts with the system|
| Python  | Python is a high-level programming language, which is preferable when Machine Learning, Deep Learning algorithms are used.|
| Software Requirement Specification (SRS)| A document that contains a detailed explanation of the system's operations, needs, restrictions, and operating conditions. The following document is an SRS document.|
| User  | Users can be drivers who will drive and provide us with the dataset taken from their videos and make our application good.|
| Object Detection|The detection of objects is a computer science technology. The computer decides and recognizes what the thing is using visual methods.|
| Convolutional Neural Network (CNN)|It's a feed-forward artificial neural network with a high level of complexity.|
|Artificial Neural Network (ANN)|Computer model that processes components that input and outputs results based on predetermined activation functions.|
|Generative Adversarial Networks (GANs)|GANs have revolutionized the field of machine learning by providing a way to create synthetic data that closely resembles real-world examples.|

### 1.3.3 User Characteristics
#### 1.3.3.1. Driver
 The driver is the person responsible for driving the car. The image will be taken by the camera
system. The driver is the person whose image will be processed by the other system and drowsiness
detection will be made. The tasks of the driver are given below:
* Driving a car
* Starting the application

#### 1.3.3.2. System
It is the characteristic system that will do the main operations of the application. All face detection
operations, warning operations, and making the camera shoot video are part of the trained model. It
constitutes the main and very important part of the project. Tasks of the system are given below:
* Face recognition system
* Implementation of the trained model
* Making Classification (Drowsiness detection)
* Taking video of the driver
* Obtaining frames from video
* Detection of the mouth and eye areas
* Activation of the warning system in case of detected drowsiness
* Ensuring system recovery in any system error

### 1.3.4. Overview of Functional Requirements
| Use Case Title| Description|
| --------------------------------------------------| -------------------------------------------------------------------------------|
|Capture Frame|Obtains pictures from momentary videos.|
|Capture Real-Time Video|Record the real-time video of the driver.|
|Detect Mouth |Determines the position of the mouth and detects yawning|
|Detect Eyes|Detects the eyes of the driver and calculates aperture size|
|Detect Face |Detect the facial expression of the driver|
|Detect Status of Head|Detect the position of the head of the driver|
|Performs Alerts|Give an alarm when detecting drowsiness|
|Detect Drowsiness|Calculate the data with given algorithms and detect drowsiness|

### 1.3.5. Limitations
This system starts to take a video of the driver after startup. The frames obtained from this video; it
tries to predict the driver's condition with the help of pre-trained models. According to this prediction
result, the system may give an alert. That is, the system decides for itself whether there is a suspicious
situation or not. In addition, thanks to the mouth opening obtained while performing face detection, it can
reach the yawning number and give a warning after a certain number. Therefore, it must always work
correctly. There are some cases where this system requires limitations.
* An attempt has been made to find a solution to the drowsiness problem. However, it is difficult to
find a solution for each different situation. Likely, the project will not work well in certain
environmental conditions.
* In the eye recognition process, which plays an important role in perceiving the drowsiness state, it becomes difficult for the system to function properly when different eye positions occur.
* For this, mouth detection is also used, but the same problem applies here.
* Keeping the user's head down causes the system to misunderstand the status of the drowsiness.
* There is no dual-user availability.
* If the system cannot identify the status of drowsiness in seconds, the system should give an alert about the identification.
* The model we will develop for this project strongly depends on ambient light.
* Face, eye detection, etc. are strongly dependent on the distance of the camera from the driver's face.

### 1.3.6. Dependency and Assumptions

We will assume that this system is used under the following assumptions and dependencies.

* The device is connected to an integrated camera system in the car.
* For now, it is assumed that the driver is not driving in the dark.
* It is assumed that the driver is not wearing sunglasses.

# 2. Reference
* IEEE Computer Society. (2009). IEEE Standard for Information Technology—Systems Design— Software Design Descriptions. IEEE. New York: IEEE. IEEE Std 1016
* Sommerville, I. (2016). Software engineering. Boston: Pearson Education Limited

# 3. Specific Requirements
## 3.1. External Interfaces
## 3.2. Detailed Description of Functional Requirements
### 3.2.1. Use Case Diagram
![Ekran Görüntüsü (334)](https://user-images.githubusercontent.com/64971014/206914699-f207a133-e0ae-4ab8-ac30-e59e00c0bcdc.png)
### 3.2.2. Driver Use Cases
![Ekran Görüntüsü (336)](https://user-images.githubusercontent.com/64971014/206914620-ebc50520-664e-4274-92c1-fe77ef6df53b.png)
![Ekran Görüntüsü (338)](https://user-images.githubusercontent.com/64971014/206914655-b04675b4-3fbe-4a15-96d9-ec9e8458b121.png)
### 3.2.3. System Use Cases
![Ekran Görüntüsü (340)](https://user-images.githubusercontent.com/64971014/206914896-e4b4de80-1d6e-4a60-b887-83f5e37aebe2.png)
![Ekran Görüntüsü (348)](https://user-images.githubusercontent.com/64971014/206915120-9f2f9136-abef-49c8-9792-74f12de98860.png)
![Ekran Görüntüsü (349)](https://user-images.githubusercontent.com/64971014/206915121-289730e8-842e-4577-ad78-371db92be054.png)
![Ekran Görüntüsü (350)](https://user-images.githubusercontent.com/64971014/206915130-904871a2-7cef-42f2-89f7-fe4e95c85018.png)
![Ekran Görüntüsü (351)](https://user-images.githubusercontent.com/64971014/206915132-6d1e81b6-8531-4825-a119-60153a605d06.png)
![Ekran Görüntüsü (352)](https://user-images.githubusercontent.com/64971014/206915134-8e3c3153-b079-4d3b-af17-1a6295d4ec72.png)
![Ekran Görüntüsü (353)](https://user-images.githubusercontent.com/64971014/206915139-91ec668d-fc6e-4a02-9a93-3beaf2ac358f.png)
![Ekran Görüntüsü (354)](https://user-images.githubusercontent.com/64971014/206915142-17753a11-ab33-4d51-8960-da92ededa7d3.png)
## 3.3. Non-Functional Requirements
### 3.3.1. Safety Requirements
| Safety Requirements| Description|
| --------------------------------------------------| -------------------------------------------------------------------------------|
|Safe Controlling |When the system becomes unusable, the driver must be informed, and the system must be restarted.|
|Accurately and Safely Alerting|The system must report system faults by alerts accurately and safely. |
|Detection |The system needs to detect face, mouth, and eyes from frames of video and clarify the state of the driver if it detects drowsiness.|


### 3.3.2. Security Requirements
| Security Requirements| Description|
| --------------------------------------------------| -------------------------------------------------------------------------------|
|Wi-fi Connection|The system should send video continuously via Wi-Fi if we use a web application. This connection should be proper|
|Application Access|A system will be developed in which the videos will be automatically transferred to the system. These images must be transferred in a protected manner to apply the algorithm and clarify the state of the driver.|


### 3.3.3. Software Quality Attributes

| Software Quality Attributes| Definition|
| --------------------------------------------------| -------------------------------------------------------------------------------|
|Reliability|Every functionality of the code that we created should be able to work without error in any typical scenario|
|Robustness|The system will work properly in different environmental conditions and in different views.|
|Portability |The system should work on Windows. |
|Correctness|System must predict the state of the driver by drowsiness with high accuracy. |
|Learnability |System will be easy to understand and simple.|
|Maintainability|When a failure happens, the system must recover it without causing fatal changes to the code structure and it should be restarted to work properly.|
|Extensibility|System can be improved with additional features in terms of different algorithms. Therefore, the new system is extendable. |
|Testability|The system must function without mistakes and be tested in various situations.|
|Efficiency|The system should work with maximum performance.|
|Usability|By using our system which is easy to use, our system can be operated. |
## 3.4. Functional Modeling (DFD)

### 3.4.1 DFD Diagrams 
In this section, a data flow diagram is stated.

![Ekran Görüntüsü (360)](https://user-images.githubusercontent.com/64971014/206916531-23e25953-a467-4305-8b58-24116a4a0d8d.png)
![Ekran Görüntüsü (361)](https://user-images.githubusercontent.com/64971014/206916533-077315fb-30fa-487b-add1-63d06657c3c6.png)
![Ekran Görüntüsü (362)](https://user-images.githubusercontent.com/64971014/206916535-18dc3796-9106-4ab3-be9f-457e2301d4b2.png)
![Ekran Görüntüsü (363)](https://user-images.githubusercontent.com/64971014/206916536-11d493a8-3509-40cf-834d-4d01d3eee58e.png)
![Ekran Görüntüsü (364)](https://user-images.githubusercontent.com/64971014/206916537-7b6d4471-eeb0-4b7d-bc6e-b526d70ff310.png)
