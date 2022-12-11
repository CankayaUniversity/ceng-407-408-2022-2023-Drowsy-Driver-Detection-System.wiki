# 1. Introduction
Driver drowsiness detection means that a technology to helps avoid the accidents caused by the
drowsiness of the driver. According to data from the US National Highway Traffic Safety Administration
(NHTSA), approximately 100,000 accidents (1.5% of all accidents) and approximately 1500 deaths per
year (4% of all fatal accidents) occur each year due to tired and sleepless driving. A method that can be a
solution to these problems, developing applications is a fundamental goal around the world. Object
detection is the basic method we have that can detect this problem. We must develop it and turn it into an
application. Different research around the world has been made and continue to be done about drowsy
driver detection. In our project, we can develop a method that can result in the problems presented in the
project. We can even put forward a project that can be integrated into real life by taking it further
concerning other projects. In addition, we are proud to be able to apply artificial intelligence and machine
learning to such a problem occurring worldwide. The core focus of our app is drivers. Operations such as
detection, estimation, and inspection proceed entirely through the driver. Car companies are also the
people who need to integrate this app with cars.
##  1.1. Purpose
In this project, our goal is to develop a system that detect the drowsiness of driver from momentarily
videos of them. The main purpose of this project designs a warning system for the drivers to decrease the
accidents that occur from drowsiness. This project not a solution for the drowsiness, it is just a warning
and precaution system. To prevent adverse events that may occur during car driving, the images of the
driver will be watched instantly and thanks to our application, the behavior of the driver will be examined.
In any sleep state our alert system will work, as a result we will try to eliminate the problem without
panicking the driver. While doing the project, we design to provide diverse software requirements such
as Artificial Intelligence, Deep Learning, Machine Learning. This SRS documents contains the project
requirements, and Software Requirements Specification for drowsiness detection.

##  1.2. Scope
Our project is aimed to make an application that will determine the state of sleep by examining the
state and movement of the user. This determination will not be based solely on the application of computer
vision. Of course, there will be instant eye, mouth, and face detection, but it is aimed to use machine
learning while eyes detection. In mouth detection, using facial points obtained through different libraries
such as dlib, the number of yawning will be counted instantly, and a warning will be given to the user
after passing a certain threshold. Just keeping the user's eyes closed for a long time will not be the only
option for detecting the user's condition. There are several different projects in this area. We aim to make
an integrated system with the car and not focus only on eye conditions. In addition, it is aimed to improve
the detection of drowsiness according to different environmental conditions. Our system will mainly
include:
• Face (Object) Detection for detecting drowsiness
• Deployed trained model for classification
• Warning System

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
method, Eye blink monitoring method), machine algorithms and computer vision. We will use many
programming languages for these strategies, including Python and C#. Furthermore, different algorithms
(YOLO, CNN and so on), libraries (Flask, Scikit-learn, Keras, and Tensorflow), and IDEs (Jupyter
Notebook, Spyder, Kagle) are utilized in the development process. Different algorithms and different
IDEs can be used for different situations. Because, as we saw in the literature review, there are multiple
algorithms used. No matter how much CNN we said we would use, we believe that using pre-trained
models such as Inception and VGG thanks to transfer learning can give us better results in developing our
application. We will not only do detection but also turn our project into a web application on a web
platform. We will make an application that users will want to use, both in terms of usability and
appearance.

###  1.3.2. Glossary

| Term   | Definition |
| --------------------------------------------------| -------------------------------------------------------------------------------|
| Actor | An actor can be a user like driver. It can be also another software system that interacts with the system|
| Python  | Python is high-level programming language, which is preferable when Machine Learning, Deep Learning algorithms are used.|
| Software Requirement Specification (SRS)| A document that contains a detailed explanation of the system's operations, needs, restrictions, and operatingconditions. The following document is an SRS document.|
| User  | Users can be drivers who will drive and provide us with the dataset taken from their videos and make our application good.|
| Object Detection|The detection of objects is a computer science technology. The computer decides and recognizes what thething is using visual methods.|
| Convolutional Neural Network (CNN)|It's a feed-forward artificial neural network with a high level of complexity.|
|Artificial Neural Network (ANN)|Computer model that processing components that inputs and output results based on predetermined activation functions.|


### 1.3.3 User Characteristics
### 1.3.3.3. Driver
 The driver is the person responsible for driving the car. The image will be taken by the camera
system. The driver is the person whose image will be processed by the other system and drowsiness
detection will be made. Tasks of driver are given below:
• Driving a car
• Starting the application

### 1.3.3.4. System
It is the characteristic system that will do the main operations of the application. All face detection
operations, warning operations, making the camera shoot video are the part of the trained model. It
constitutes the main and very important part of the project. Tasks of system are given below:
• Face recognition system
• Implementation of the trained model
• Making Classification (Drowsiness detection)
• Taking video of the driver
• Obtaining frames from video
• Detection of the mouth and eye areas
• Activation of the warning system in case of detected drowsiness
• Ensuring system recovery in any system error

## 1.3.4. Overview of Functional Requirements
| Use Case Title| Description|
| --------------------------------------------------| -------------------------------------------------------------------------------|
|Capture Frame|Obtains the pictures from momentarily videos.|
|Capture Real Time Video|Record the real time video of driver.|
|Detect Mouth |Determines the position of mouth and detect yawning|
|Detect Eyes|Detects the eyes of driver and calculate aperture size|
|Detect Face |Detect the facial expression of driver|
|Detect Status of Head|Detect the position of the head of driver|
|Performs Alerts|Give a alarm when detect drowsiness|
|Detect Drowsiness|Calculate the data with given algorithms and detect drowsiness|

## 1.3.5. Limitations
This system starts to take a video of the driver after startup. The frames obtained from this video; it
tries to predict the driver's condition with the help of pre-trained models. According to this prediction
result, the system may give an alert. That is, the system decides for itself whether there is a suspicious
situation or not. In addition, thanks to the mouth opening obtained while performing face detection, it can
reach the yawning number and give a warning after a certain number. Therefore, it must always work
correctly. There are some cases where this system requires limitations.
• An attempt has been made to find a solution to the drowsiness problem. However, it is difficult to
find a solution for each different situation. Likely, the project will not work well in certain
environmental conditions.
• In the eye recognition process, which plays an important role in the perception of the drowsiness
state, it becomes difficult for the system to function properly when different eye positions occur.
For this, mouth detection is also used, but the same problem applies here.
• Keeping the user's head down causes the system to misunderstand the status of the drowsiness.
• There is no dual-user availability.
• If the system cannot identify the status of drowsiness in seconds, the system should give an alert
about the identification.

# 2. Reference
● IEEE Computer Society. (2009). IEEE Standard for Information Technology—Systems Design—
Software Design Descriptions. IEEE. New York: IEEE. IEEE Std 1016
● Sommerville, I. (2016). Software engineering. Boston: Pearson Education Limited

# 3. Specific Requirements
## 3.1. External Interfaces
## 3.2. Detailed Description of Functional Requirements
### 3.2.1. Use Case Diagram
