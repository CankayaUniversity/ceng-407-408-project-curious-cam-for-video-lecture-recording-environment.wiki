#                                               ÇANKAYA UNIVERSITY
***
#                                       Software Requirements Specification

#                              Curious Cam for Video Lecture Recording Environment

##                                        201511407 - Bahar Şengez
##                                       201311003- Elifnur Altuntaş
##                                      201611411- Alihan Doğuş Yalçın
***



### Table of Contents

Abstract

1.Introduction

1.1 Purpose

1.2 Scope of Project

1.3 Glossary

1.4 Overview of Document

2. Overall Description

2.1 Product Perspective

2.2 Development Methodology

2.3 User Characteristic

2.3.1 User

3. Requirements Specification

3.1 External Interface Requirements

3.1.1 User interfaces

3.1.2 Hardware interfaces

3.1.3 Software interfaces

3.1.4 Communications interfaces

3.2 Functional Requirements

3.2.1 Main Page Use Case

3.2.2 Profile Management Use Case

3.2.3 Settings Use Case

3.2.4 Video Recording Use Case

3.2.5 File Management Use Case

3.2.6 Camera Orientation Controller Use Case

3.3 Performance Requirements

3.4 Software System Attributes

3.4.1 Portability

3.4.2 Performance

3.4.3 Usability

3.4.4 Adaptability

3.4.5 Scalability

3.5 Safety Requirement

4. References

List of Figures

Figure A Main Page Use Case

Figure B Profile Management Use Case

Figure C Settings Use Case

Figure D Video Recording Use Case 

Figure E File Management Use Case 

Figure F Camera Orientation Controller Use Case 


## Abstract

   Nowadays the use and importance of e-learning continue to increase, and it is well-known fact that one of the important components of e-learning is video lectures with video lectures students can view and study the instructor’s lectures as often as they wish until they understand the material. Therefore, preparation of video lecture became an important issue. In its simplest form, the preparation of the video lesson requires a camera and a writing board. In order to increase the quality of video and to bring the traditional classroom environment to the video course environment, cameraman who will follow the lecturer movements is required. For some people, the presence of the cameraman can lead to stress and may degrade their teaching performance. In this respect design and implementation of a camera platform that mimics cameraman shooting techniques such as following the instructor movements will provide a more comfortable environment for video lecture recording. Therefore with this project, a microcontroller that will control camera platform using stepper/servo motors by continuously receiving inputs from motion sensors, and sound sensors is aimed to provide video lecture environment. Additionally, image processing subsystem for face recognition will also be integrated in order to let the camera to follow the instructor in case of more than one person in the shooting environment. In this paper, similarities and differences of similar works with such ideas are investigated with the projects of the past years.


## 1. Introduction

### 1.1 Purpose

   The purpose of this document is to explain the video recording system that we have designed. This system is based on Android smartphone and works without the need of cameraman, personal computer and camera. The system allows the speaker's attention is better reflected in the video and creates a more comfortable environment for learners by following the movements of the instructor.  This section includes detailed information about requirements of the project. It reflects the defined constraints and recommended software functions. What's more, the SRS document explains how the user interacts with the camera. The document also explains how concerns of the stakeholders are met.

   Ethics, security, economic and environmental elements are included in the infrastructure of the project. When video recording is taken during the lesson, only the instructor will be at the camera angle, so no images of the students will be recorded and an ideal environment will be created where the students will not feel pressure. Thus, students will have a classroom environment appropriate to their ethical and security aspects. In addition, students will be included in the video recording only with the audio component. In other words, it is one of the purposes of the project to monitor the video recordings of the students for the purpose of repeating lessons so that they are suitable for the purpose of this project. Since the students want to monitor with minimum noise in the maximum concentration environment while watching these repetitions, the environment element contributes to during the course of video recording. This situation increases in the class the concentration of students. The economic element, which is another factor, is designed to create a system that is environmentally sensitive to use the most up-to-date technology in electricity consumption.

### 1.2 Scope of Project

   Today, the use and prominence of e-learning continues to increase and it is well known that one of the key components of e-learning is video conferencing. With video conferences, students can view and review the lectures of instructors as often as they desire. They understand the material. For this reason, preparing the video conference is an important issue. In its simplest form, a video camera and a writing board are required to prepare the video lesson. And, to improve the video recording quality and ensure a natural class environment, a cameraman is needed to follow the movements of the instructor.

   For some people, the cameraman may cause the presence of stress and decrease the teaching performance. Besides, a cameraman is not be present most of the time. In this regard, the design and implementation of a camera platform that mimics the cameraman's shooting techniques will provide a more comfortable environment for video conference recording.

   In this project, the system was designed to track one or more instructors on the stage. The instructors will be tracked by the system as long as they are before camera or on the stage. For this reason, this project aims to provide, using a microcontroller, a video conferencing environment that will control and orient the camera (Android smartphone) using step/servo motors by continuously receiving inputs from motion and sound sensors. Image processing techniques and face recognition will be integrated to the system to continuously locate the instructor on the stage. In case of multiple instructors, the system will orient the camera to the middle point calculated according to the coordinates of instructors on the stage.


## 1.3 Glossary

![](http://www.imgim.com/6585incia7353069.png)

## 1.4 Overview of Document

   The second part of the document describes functionalities of the CuriousCam system. Informal requirements are described and it provides a context for technical requirement specification in Section 3 called Requirement Specification chapter. This chapter has been  prepared for software developers to present the details of system functionalities and hardware in technical terms. 

## 2. Overall Description

   CuriousCam is a hardware project that takes video recordings by automatically tracking the speaker in environments such as course, conference, distance learning or e-learning platforms.

### 2.1 Product Perspective

 Video Conferencing Enrollment Enthusiast Camera is a hardware project that will take
trainer and video recordings in environments such as conference, distance learning or e-learning
platforms.

### 2.2 Development Methodology

   For developing the project, we have planned to use incremental and iterative method. Embedded systems are complex systems, as mentioned in [4]. It requires a team work. This was important to us because we identified the materials at the beginning of the project and prepared a timeline for ourselves. 

   The obvious goal of a design process is to create a product that does something useful. Typical specifications for a product include functionalities, hardware specifications such as the smartphone properties, manufacturing cost, performance, power consumption, or other properties. Of course, a design process has several important goals beyond function, performance, and power. Also, this development methodology makes it possible to create quality products at the time of planning.


### 2.3 User Characteristic

### 2.3.1 User

1) S/ He must be one on the stage
2) S/ He have a prepared operating manual.
3) A participant, speaker or instructor must be a specialist in the field in another sense.

### 2.3.2 Admin

1) S /He should have information about the camera's hardware products.
2) S/ He have a prepared operating manual.
3) S/ He must have the necessary computer knowledge.

## 3. Requirements Specification

 ### 3.1 External Interface Requirements

### 3.1.1 User Interfaces

The software has a graphical user interface that will be worked on Android operating systems.

### 3.1.2 Hardware Interfaces

The software requires an android smartphone for video recording and user tracking. A Raspberry Pi 3 and electric motors (servo and step) are also required to develop camera orientation control mechanism.

In the project, these components, which are listed in below, are planned to use.

1. Android Smartphone
2. Raspberry Pi 3 Model B
3. Raspberry Pi Universal Power Supply
4. Servo Motors
5. Pan/Tilt Bracket Kit
6. 5V 1A Power Supply
7. Breadboard
8. Breadboard Power Module
9. Female/Male Jumper Wires
10. Male/Male Jumper Wires


### 3.1.3 Software Interfaces

The software (video recorder and user tracker) will work on Android but the camera orientation controller will basically work on Raspberry Pi. Since these two separate computer systems contact through network, socket programming will be used for data transfer between these two.

### 3.1.4 Communications Interfaces

The software uses wireless Ethernet connection to ensure the communication between Raspberry Pi and smartphone.

### 3.2 Functional Requirements

 ### 3.2.1 Main Page Use Case

Use Case : 

* Open Profile Management Page
* Open Settings Page
* Open Video Recording Page
* Open File Management Page
* Open Camera Controller Page

Diagram:

![](http://www.imgim.com/mainpage.png)

<p align="center"><b>Figure A Main Page Use Case Diagram</b></p>

Brief Description:

The Main Page Diagram (Figure A) serve as a starting point and main menu of the application. The user can go to the main parts of the application using the main page.

Initial Step by Step Description:

1. When the user presses on the “Profile” button, the Profile Management page will be opened.
2. When the user presses on the “Settings” button, the Settings page will be opened.
3. When the user presses on the “Recording” button, the Video Recording page will be opened.
4. When the user presses on the “Files” button, the File Management page will be opened.
5. When the user presses on the “Controller” button, the Camera Controller page will be opened.
6. When the user presses on the “About” button, the About Us page will be opened.

 ### 3.2.2 Profile Management Use Case

Use Case:

*  Update User Information
*  Select User Photo
*  Remove User Photo
*  Capture User Photo from Camera

Diagram:

![](http://www.imgim.com/profilemanagement.png)

<p align="center"><b>Figure B Profile Management Use Case</b></p>

Brief Description:

The Profile Management Diagram (Figure B) shows the basic operations related to the management of the user personal information. User personal information will be used to set video file properties, including owner, producer and copyright information. User photo is to optionally add on videos, as a small image at a corner of the video frame.

Initial Step by Step Description:

1. The user information fields (name, surname, institution, contact details) will be filled with string “Unknown” by default.
2. The user photo will be a general portrait drawing by default.
3. The user can update personal information.
4. The user can select a portrait photo of his or hers or any image to be optionally used in video recordings.
5. The user can select a photo from a file in the hard drive.
6. The user can capture the photo from camera.


 ### 3.2.3 Settings Use Case

Use Case:


*  Test camera
*  Test Microphone
*  Test Camera Orientation Controller

Diagram:

<p align="center">
<img src="http://www.imgim.com/settings.png">
<br>
<b>Figure C Settings Use Case</b></p>

Brief Description:

The Settings diagram (Figure C) demonstrates the basic operations (testing and settings) related to the software and hardware (internal or external devices) of the system. The user can test the devices (camera and microphone) if they work properly. Similarly, the user can test the Camera Orientation Controller.

Initial Step by Step Description:

1. When the user presses "Test Camera" button, a preview will be displayed to the user.
2. If a microphone selected properly, the audio level sensed by it will be shown on the window.
3. When the user press "Test Camera Orientation Controller" button, the message about the system is shown, including, "Test Successful" or "Test Unsuccessful".


### 3.2.4 Video Recording Use Case

Use Case:

* Start Recording
* Pause Recording
* Continue Recording
* Stop Recording
* Activate Audio Filtering
* Deactivate Audio Filtering
* Enable User Tacking
* Disable User Tracking
* Set Text on Video
* Remove Text on Video
* Put User Photo on Video
* Remove User Photo from Video


Diagram:

<p align="center">
<img src="http://www.imgim.com/videorecording.png">
<br>
<b>Figure D Video Recording Use Case</b></p>

Brief Description:

Figure D shows the basic operations of video recording. The user can start, pause, continue and stop video recording. The user does these operation by conventionally pressing buttons. Recording starts or continue after a 5s count- down. Additionally, the diagram shows demonstrates the basic operations related to video recording, including customizing video frame, user tracking and camera orientation. The user can customize video frame by putting any text, date and time or his or her photo on the frame. The user can start or stop user tracking and activate audio filter to get clearer videos.

Initial Step by Step Description:

1. The video files are named automatically named using [user name + sequence no].
2. The sequence no is a time stamp that will be taken from the system.
3. The system shall record video from a webcam.
4. Video recording shall start or continue after 5s countdown with a beep warning.
5. The user can increase the countdown duration.
6. The user can decrease the countdown duration.
7. The user shall start video recording by pressing “Start” button.
8. The user can pause video recording by pressing “Pause” button”.
9. The user can continue video recording by pressing “Continue” button”.
10. The user can stop/end video recording by pressing “Stop” button”.
11. When the user press “Activate Audio Filtering” button, video is recorded by filtering background noise out.
12. When the user press “Deactivate Audio Filtering”, audio filtering is not applied during video recording.
13. When the user press “Enable User Tracking” button, video is recorded by tracking the user.
14. When the user press “Deactivate Use Tracking”, user tracking is deactivated.
15. As the user tracking is activated the camera orientation controller functions automatically.
16. As the user tracking is disabled, the camera orientation controller can still function manually.
17. Put Text on Video
     a.	The user can add date, time or any text on the video frame.
     b.	The user can remove the texts from video.
18. When the user press “Put my Photo” button, the user’s photo is put on the video.
19. When the user press “Remove my Photo” button, the user photo is removed from the video.


### 3.2.5 File Management Use Case

Use Case:

*  List Video Files
*  Remove Video File
*  Rename Video File
*  See Video File Properties
*  Change Video File Properties

Diagram:

<p align="center">
<img src="http://www.imgim.com/filemana.png">
<br>
<b>Figure E File Management Use Case</b></p>

Brief Description:

The Video File Management Use Case (see Figure E) demonstrates operations listing and removing video file generated by the software of existing in the “Save” directory. The user can also see or change the basic information of a video file, including, owner, director, producer, etc.

Initial Step by Step Description:

1. The user can remove previously recorded video files.
2. The user can rename previously recorded video files.
3. The user can see video file properties, including psychical properties and producer, copyright etc.
4. The user can change video file properties.


### 3.2.6 Camera Orientation Controller Use Case

Use Case:
*  Turn Camera Left
*  Turn Camera Right
*  Increase Turning Step Length
*  Decrease Turning Step Length
*  Reset Camera Position

Diagram:

<p align="center">
<img src="http://www.imgim.com/cameraorientation.png">
<br>
<b>Figure F Camera Orientation Controller Use Case</b></p>

Brief Description:

Camera Orientation Controller Use Case diagram (Figure F) demonstrates the basic operations of Raspberry Pi based orientation controller. If the automatic mode is disabled, the user can change the camera orientation from software and reset the camera position to specified starting location. The mouse buttons will be used to turn camera right and left.

Initial Step by Step Description:

1. The user selects a camera turning step length from 1 to 5 degrees.

    a. When the user press “Increase” button, step length is increased 1 degree.

    b. When the user press “Decrease” button, step length is decreased 1 degree.

2. When the user presses the “Left” button, the camera turns a step left.

3. When the user presses the “Right” button, the camera turns a step right.

4. When the user pressed the “Reset” button, the camera turns back to its initial position.

## 3.3 Performance Requirements

Video recording frame rate should be 25 per second at least even if user tracking is on. This requirement is depended on many aspects of the user Smartphone. Minimum requirements for running the software are:

1. CPU: 1.2 Ghz - Quad Core or above
2. RAM: 1.5 GB or more
3. Smartphone Regular Video Graphic Card
4. Smartphone Embedded Video Camera width a resolution 1MP or above
5. Operating system: Android 5.1.1 (Lollipop) or above


##  3.4 Software System Attributes

### 3.4.1 Portability

*  The software will be developed in a manner to work on Android Family operating after version 5.1.1 Lollipop.
*  The software will be developed in 32bit mod.
*  User tracking will be based on Image Processing, so it does not require any additional hardware.
*  A special mechanism will be developed using Raspberry Pi and electric motors to realize camera orientation control system. It is therefore unique.
*  Smartphones between 4’’ to 5.5’’ will be able to be mounted to the orientation mechanism.


 ### 3.4.2 Performance

* Video recording frame rate must be 25 frames per second.
* The video file size should not be restricted by the software.
* The recording should be paused if no audio and movement is detected for 5 seconds.
*  User tracking must be fast enough to ensure the desired video frame rate.
*  Camera orientation controlling must be fast enough to ensure the desired video frame rate.

### 3.4.3 Usability

*  The software should be designed "usable" in general.
*  Mobile user interface design principles should be applied during development.
*  The software should have a modern aesthetic design to compete its opponents.
*  The smartphone should be easily mounted to the mechanism.
*  When the video recording is started, paused or continued, appropriate audio and visual feedback should be given to the user.
*  The user should be able to ready the software video recording in a minute.

### 3.4.4 Adaptability

*  The software shall record video files in mpeg format.

### 3.4.5 Scalability

*  There is no scalability requirement for the software.

## 3.5 Safety Requirement

*  The user should be careful with the camera adjustment system. It includes electric motors and has a swinging system. It can cause the user’s hair or fingers to be damaged.

## 4. References

 [1] H. Lei, F. Ganjeizadeh, P. Jayachandran and P. Ozcan, "A statistical analysis of the effects of Scrum and Kanban on software development projects", 2016.

[2] Raberry Pie 3, https://www.raspberrypi.org/, Visited : 7.12.2017