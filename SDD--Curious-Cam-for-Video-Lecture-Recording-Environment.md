#                                               ÇANKAYA UNIVERSITY
***
#                                       Software Requirements Specification

#                              Curious Cam for Video Lecture Recording Environment

##                                        201511407 - Bahar Şengez
##                                       201311003- Elifnur Altuntaş
##                                      201611411- Alihan Doğuş Yalçın
***



# Table of Contents

#  1. Introduction	

## 1.1	Purpose	

## 1.2	Scope	

## 1.3	Glossary
	
## 1.4	Overview of Document	

## 1.5	Motivation	

# 2.	Architectural Design
	
## 2.1	Software Design Approach
	
### 2.1.1	Class Diagram	

## 2.2	Architecture Design of Software	

###  2.2.1     Main Page Use Case
### 
### 2.2.2      Profile Management Use Case
###
### 2.2.3	Settings Use Case
### 	
### 2.2.4	Video Recording Use Case
### 		
### 2.2.5	File Management	Use Case

### 2.2.6	Camera Orientation Controller Use Case

## 2.3	Activity Diagram	

# 3.	Use Case Realization	

## 3.1	Brief Description of Figure 5	

### 3.1.1	GUI	

### 3.1.2	Settings

### 3.1.3	Video Recorder	

### 3.1.4	Profile Manager	

### 3.1.5	File Manager	

# 4.	Environment	

# List of Figure 

### Figure 1 : Detected Face	

### Figure 2 : Gantt Chart 	

### Figure 3 : Class Diagram 	 

### Figure 4 : Activity Diagram 

### Figure 5 : Project Components

# 1.	Introduction

## 1.1	Purpose

The purpose of this Software Design Document is providing the details of project titled Curious Cam for Video Lecture Recording Environment. This camera system, without the need for any cameraman, speaker's attention is conceived in order to distribute, creates a more comfortable environment by following the movements of the instructor. This document includes detailed information about requirements of the project. It reflects the defined constraints and recommended software functions. What's more, the SRS document explains how the user interacts with the camera. Today, the use and prominence of e-learning continues to increase and it is well known that one of the key components of e-learning is video conferencing. With video conferences, students can view and review the lectures of instructors as often as they desire. They understand the material. For this reason, preparing the video conference is an important issue. In its simplest form, a video and a writing board are required to prepare the video lesson. In order to improve the quality of the video and bring the traditional classroom environment to the video course environment, the cameraman will follow the movements of the instructor.

 For some people the cameraman may cause the presence of stress and decrease the teaching performance. In this regard, the design and implementation of a camera platform that mimics the camcorder's shooting techniques will provide a more comfortable environment for video conferencing recording, such as tracking the trainer's movements.

The camera was designed to detect only one instructor on stage. This camera will be tracked and recorded by the camera as long as s/he is on stage.

For this reason, this project aims to provide a microcontroller, video conferencing environment that will control the camera platform using step / servo motors by continuously receiving inputs from motion sensors and sound sensors. In addition, the image processing subsystem for face recognition will be integrated to allow the camera to follow the trainer in case of multiple people in the shooting environment.


## 1.2	Scope 

This document contains a complete description of the design of Curious Cam Video Lecture Recording Environment project.

OpenCV is used in this project. OpenCV (Open Source Computer Vision) is an open source image processing library. Developed by Intel in 1999, the development process continues with the support of companies and communities such as Itseez, Willow, NVidia, AMD, and Google. The first version, OpenCV alpha, went on the market in 2000. In the first place, it started to be developed with the C programming language, and later many algorithms were developed with the C ++ language. Open source is an open source library and is developed under BSD license.

Having a BSD license means that you can use this library free of charge in the project you want. OpenCV is a platform independent library that can run on Windows, Linux, FreeBSD, Android, Mac OS and iOS platforms. OpenCV applications can be easily developed with Perl and Ruby programming languages through different wrappers developed by the community through Visual Basic.Net, C # and Visual C ++ languages via C ++, C, Python, Java, Matlab and EmguCV libraries.

Since Android Smartphone is targeted, Java is preferred as programming language. As described above, OpenCV is compatible with Java.

Phyton is preferred as programming language. As described above, OpenCV is compatible with Phyton. Most popular modules in Phyton are : 

•	PIL (Pillow)

•	Numpy

•	Matplotlib

•	OpenCV

OpenCV is probably the most recognized, reputable, and reputable among these 4 modules. It can also be used on C ++, Python does not have "image" restrictions like PIL, and video processing support. In short, many operations return through OpenCV. The one of the important point is face detection. Face detection is photo / picture taking technology used in camera and new generation mobile phone models. It is the technology that enables the human to perceive the face and find out the facial lines more clearly.

![](http://www.imgim.com/detected.png)
<p align="left"><b>Figure 1: Detected Face</b></p>

The picture shown in Figure A is a trial run for the demo at the end of the semester. Face recognition technology has been used by the camera in the photo, and the program has been received by the program within a hundred-square frame of the recognized image.

##  1.3 Glossary

![](http://www.imgim.com/374incig8767273.png)

## 1.4 Overview of Document

The remaining chapters and their contents are listed below. The remaining chapters and their contents are listed below. Section 2 is the Architectural Design which describes the project development phase. And, it contains class diagram of the system and architecture design of the project which describes actors, exceptions, basic sequences, priorities, pre- conditions and post conditions. Additionally, this section includes activity diagram of video recording. Section 3 is for Use Case Realization. In this section, a block diagram of the system, which is designed according to use cases in SRS document, is displayed and explained. Section 4 is related to Environment. In this section, the environmental conditions for the use of the camera are explained.

## 1.5 Motivation

Today, electronic learning is very popular among students and educators. Because almost all students use the internet and follow or repeat their lessons online. The project is designed for students who can follow their courses, have the chance to repeat the courses they have missed, or who are not registered in the course but who want to learn about the course.

First of all, what kind of camera do we want, what features we should have, and what type of equipment should we use, what should we use for the software. We searched these questions and found answers.

# 2. Architectural Design

We planned to use a phased and iterative method for the development of the project. Embedded systems are complex systems as described in the SRS document. Team work is required. This was important to us because we identified the materials to be collected at the beginning of the project and prepared a timetable for ourselves.

The clear aim of the design process is to create a product that does something useful. Typical features of a product will include functions such as, for example, the camera, production cost, performance, power consumption or other features. Of course, a design process has several key goals beyond its function, performance and power. In addition, this development methodology makes it possible to create quality products at the planning stage.

<p align="center">
<img src="http://www.imgim.com/ganntchart.png">
<br>
<b>Figure 2: Gannt Chart</b></p>

In the Gantt chart shown in Figure 2, the distribution of the transactions performed during the period is shown. This chart is an intersection of the timeline chart on the page of the senior project and the schedule chart that we have grouped in the beginning of the semester.

## 2.1 Software Design Approach

### 2.1.1 Class Diagram

![](http://www.imgim.com/classdiagram.png)
<p align="center"><b>Figure 3: Class Diagram</b></p>

Figure 3 shows the class diagram of CuriousCam project. The diagram depicts the connections between system components. CuriousCam class is the main class and responsible of managing the software in general. ProfileManager class hold the user personal information and provides other components with that information, particularly FileManager.

FileManager directs the video files generated by the system. It’s also responsible of creating video files and serve them to VideoRecorder. Therefore, FileManager uses File class, which is a basic class that represent a video file.

VideoRecoder generates and customize video files. It also start and stop user tracking and camera control. CameraController class connect to the controller device and realizes the functionality of Camera Controller. It manages and make use the Rasberry Pi based camera controller system. UserTracker, when it’s enabled during video recording, tracks the user and provide the coordinates or tilt angle to which the camera will be oriented.

## 2.2	Architecture Design of Software

### 2.2.1 Main Page Use Case

Summary: The Main Page Diagram (Figure A) serve as a starting point and main menu of the application. The user can go to the main parts of the application using the main page.

Actor: User

Precondition: User must run the program.

Basic Sequence:

1. When the user presses on the "Profile" button, the Profile Management page will be opened.
2. When the user presses on the "Settings" button, the Settings page will be opened.
3. When the user presses on the "Recording" button, the Video Recording page will be opened.
4. When the user presses on the "Files" button, the File Management page will be opened.
5. When the user presses on the "Controller" button, the Camera Controller page will be opened.
6. When the user presses on the "About" button, the About Us page will be opened.

Exception: None.

Post Conditions: None

Priority: High

### 2.2.2 Profile Management Use Case

Summary: Profile Management includes the basic operations related to the management of the user personal information (and user authentication if necessary). The user can set his or her personnel information and choice a photo. This information will then be available to be used in setting video file properties produced by the user, including owner, producer, copyright information, etc. User photo is to optionally be added on videos, as a small image at a corner of the video frame.
 
Actor: User

Precondition: User must run the program.

Basic Sequence:

1. The user information fields (name, surname, institution, contact details) are filled with string “Unknown” by default.
2. If it’s not selected one by the user, user photo is a general portrait picture by default.
3. The user can update personal information.
4. The user can select a photo or any image to be optionally used in video recordings
5. The user can select a photo from a file in the hard drive.
6. The user can capture the photo from camera.

Exception: Camera might be unavailable at the attempt of photo capturing. There might be problem with data files in which user information is saved.

Post Conditions: None

Priority: Low

### 2.2.3 Settings Use Case

Summary: The Settings module bases the software system in general. The user can test the selected devices if they work properly. Similarly, the user can test the Camera Orientation Controller.

Actor: User

Precondition: User must run the program.

Basic Sequence:

1. The user can test camera and see a preview.
2. The audio level sensed by the microphone will be shown on the window.
3. The user can test the Camera Orientation Controller if it’s connected to computer.

Exception: Devices might be unplugged.

Post Conditions: None

Priority: Medium

### 2.2.4 Video Recording Use Case

Summary: Video Recording is the module responsible of capturing and recording video. It therefore includes basic operations of video recording. The user can start, pause, continue and stop video recording. The user does this operation by conventionally pressing buttons. Recording starts or continue after a 5s count-down. Moreover, the Video Recording module determines the basic properties of the video to be recorded. It encompasses operations of customizing video output, enabling user tracking and automatic camera orientation. The user can customize video frame by putting any text, date and time or his or her photo on the frame. The user can start or stop user tracking and activate audio filter to get clearer videos. 

Actor: User

Precondition: User must run the program. Required devices must be plugged in.

Basic Sequence:

1. The video files are named automatically named using [user name + sequence no].
2. The sequence no is a time stamp that will be taken from the system.
3. The system shall record video from smartphone camera.
4. Video recording shall start or continue after 5s countdown with a beep warning.
5. The user can increase the countdown duration.
6. The user can decrease the countdown duration.
7. The user shall start video recording.
8. The user can pause video recording.
9. The user can continue video recording.
10. The user can stop/end video recording.
11. The software saves video in “curiouscam” folder.
12. The user can activate or deactivate Audio Filtering option to filter out background noise out during video recording.
13. The user can enable or disable automatic user tracking to enable the software record video by automatically tracking the user.
14. As the user tracking is activated the camera orientation controller functions automatically.
15. The user can put text on the video.
16. The text that is to be put on the video can be date, time or any other text.
17. The user can select a position (corners of the video frame) for the text.
18. The user can out his or her photo on the video.

Exception: Camera might be unavailable. The hard drive might be full. There might be problem with the camera controller.

Post Conditions: None

Priority: High

### 2.2.5 File Management Use Case

Summary: The Video File Management system is a simple system to manage video files generated by the system. It has operations of listing and removing video files existing in the "Save" directory. The user can also see or change the basic information of a video file, including, owner, director, producer, etc.

Actor: User

Precondition: User must run the program. User must be recorded some video.

Basic Sequence:

1. The user can remove previously recorded video files.
2. The user can rename previously recorded video files.
3. The user can see video file properties, including psychical properties and producer, copyright etc.
4. The user can change video file properties.

Exception: The video file might be already open.

Post Conditions: None

Priority: Low

### 2.2.6 Camera Orientation Controller Use Case

Summary: Camera Orientation Controller system realizes the basic operations of Raspberry Pi based camera orientation controller. If the automatic mode is disabled, the user can change the camera orientation from software and reset the camera position to specified starting location. The mouse buttons will be used to turn camera right and left.

Actor: User

Precondition: User must run the program. The camera controller must be plugged in and turned on.

Basic Sequence:

1. The user can manually turn the camera a step left by pressing the Left button.
2. The user can manually turn the camera a step right by pressing the Right button.
3. The user can select a camera turning step length from 1 to 5 degrees.
4. The user can reset the camera position to its initial position.

Exception:  The camera controller might be unplugged or turned off.

Post Conditions: None

Priority: High

## 2.3 Activity Diagram

![](http://www.imgim.com/activitydiag.png)
<p align="left"><b>Figure 4: Activity Diagram of Video Recording</b></p>

Figure 4 shows the activity diagram of video recording. It demonstrates how video recording works. When the user opens the software, s/he first need to test devices,  camera and microphone and see if the controller is properly connected to the system After that, the user decides on customizing video frame by putting text or photo on the video frame. Then, the user decides on enabling audio filtering and the automatic camera controlling or orientation. If the electronic camera controller is plugged in, the user can enable automatic user tracking to have the full potential of CuriousCam. Finally, the user starts video recording.

# 3. Use Case Realization

![](http://www.imgim.com/usecaserealization.png)
<p align="center"><b>Figure 5: Project Components of Curious Cam Project</b></p>

## 3.1 Brief Description of Figure 5

Components of the CuriousCam Project are shown in the Figure 5. All designed systems of the simulation are displayed in the block diagram in the figure. There are six main components of the system which have their own sub-systems.

### 3.1.1 GUI

GUI design is responsible for interaction between the user and the system. There are seven sub-systems in this design which are Main Menu, Profile Management form, File Management Form, Video Recording Form, Settings form and Camera Controller form. In short, as well as a main menu to start system’s components, it includes a separate form for each main system component.

### 3.1.2 Settings

Setting is the component of the system like those of similar video recording software. There are three types of external devices used by the software, including a microphone for audio recording, a webcam for video capturing and a special design camera controller. Settings component is responsible of enabling the user to test these devices and do any settings related to the software.

### 3.1.3 Video Recorder

Video Recorder, in a sense, is the heart of the software and combines many important sub components. It includes 3 sub components: Audio Filtering, User Tracking and Camera Controller. After some video customization, Video Recording component allow the user to record the video captured. Additionally, user tracking with automatic camera controlling is directed thorough this component because these are designed for video recording.

### 3.1.4 Profile Manager

Profile Manager save the user personal information for further use. It provides file manager and video recorder with necessary user information. It has no sub system.

### 3.1.5 File Manager

File Manager is responsible of managing video files generate by the software. It provides the functionalities of listing, renaming, copying and removing video files. It can also change the user information of video files. It has no sub system

# 4. Environment

Since the system uses a large portion of the Raspberry-Pi3’s CPU, the CPU is quickly reaching high temperatures. As the CPU temperature increases, the image processing speed drops. To prevent high temperature, an aluminum heat sink and a fan are used on the CPU. In order to maximize the efficiency of the system, the system must be used at room temperature. The camera that we use to record images has 5MP, 3.6mm lens size and f / 2.9 apertures. The system should be used in an environment where the user's face and body are bright. Also, the quietness of the environment is a factor that allows video recording to be performed with full efficiency. 
























