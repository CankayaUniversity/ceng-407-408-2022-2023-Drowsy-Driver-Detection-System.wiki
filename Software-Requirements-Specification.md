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

# 1.2. Scope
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