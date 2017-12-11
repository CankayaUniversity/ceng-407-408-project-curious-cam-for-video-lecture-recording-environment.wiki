                                              # ÇANKAYA UNIVERSITY
                                    #  Software Requirements Specification
#                              Curious Cam for Video Lecture Recording Environment
##                                        201511407 - Bahar Şengez
##                                       201311003- Elifnur Altuntaş
##                                      201611411- Alihan Doğuş Yalçın
* Table of Contents
*  Abstract.............................................................................................................. 3
* 1.Introduction......................................................................................................... 4
* 1.1 Purpose............................................................................................................ 4
* 1.2 Scope of Project.................................................................................................... 4
* 1.3 Glossary............................................................................................................ 6
* 1.4 Overview............................................................................................................ 7
* 2. Overall Description.................................................................................................. 7
* 2.1 Product Perspective................................................................................................. 7
* 2.2 Development Methodology .............................................................................................7
* 2.3 User Characteristic ................................................................................................ 7
* 2.3.1 User ............................................................................................................. 7
* 3. Requirements Specification .......................................................................................... 8
* 3.1 External Interface Requirements .................................................................................... 8
* 3.1.1 User interfaces................................................................................................... 8
* 3.1.2 Hardware interfaces............................................................................................... 8
* 3.1.3 Software interfaces............................................................................................... 8
* 3.1.4 Communications interfaces......................................................................................... 8
* 3.2 Functional Requirements............................................................................................. 9
* 3.2.1 Profile Management Use Case ...................................................................................... 9
* 3.2.2 Device Settings Use Case......................................................................................... 10
* 3.2.3 Video Recording Settings Use Case................................................................................ 10
* 3.2.4 Video Recording Use Case ........................................................................................ 13
* 3.2.5 File Management Use Case......................................................................................... 14
* 3.2.6 Video Playing Use Case .......................................................................................... 15
* 3.2.7 Camera Orientation Controller Use Case........................................................................... 16
* 3.3 Performance Requirements........................................................................................... 17
* 3.4 Software System Attributes......................................................................................... 19
* 3.4.1 Portability.......................................................................................................19
* 3.4.2 Performance ..................................................................................................... 18
* 3.4.3 Usability ........................................................................................................18
* 3.4.4 Adaptability..................................................................................................... 18
* 3.4.5 Scalability...................................................................................................... 18
* 3.5 Safety Requirement .................................................................................................20
* 4. References.......................................................................................................... 21
* List of Figures
* Figure A Profile Management Use Case.................................................................................... 8
* Figure B Device Settings Use Case....................................................................................... 9
* Figure C Video Recording Settings Use Case ............................................................................ 11
* Figure D Video Recording Use Case ......................................................................................13
* Figure E File Management Use Case ..................................................................................... 14
* Figure F Video Playing Use Case ....................................................................................... 15
* Figure G Camera Orientation Controller Use Case ........................................................................16


**Abstract**

Nowadays the use and importance of e-learning continue to increase, and it is well-known fact
that one of the important components of e-learning is video lectures With video lectures
students can view and study the instructor’s lectures as often as they wish until they
understand the material. Therefore preparation of video lecture became an important issue. In
its simplest form, the preparation of the video lesson requires a camera and a writing board. In
order to increase the quality of video and to bring the traditional classroom environment to the
video course environment, cameraman who will follow the lecturer movements is required.
For some people, the presence of the cameraman can lead to stress and may degrade their
teaching performance. In this respect design and implementation of a camera platform that
mimics cameraman shooting techniques such as following the instructor movements will
provide a more comfortable environment for video lecture recording. Therefore with this
project, a microcontroller that will control camera platform using stepper/servo motors by
continuously receiving inputs from motion sensors, and sound sensors is aimed to provide
video lecture environment. Additionally, image processing subsystem for face recognition
will also be integrated in order to let the camera to follow the instructor in case of more than
one person in the shooting environment. In this document, the need analysis of the project,
which has been researched in the literature survey and the differences of other projects have
been taken, has been analyzed. The software process is divided into software and hardware
and the necessary materials are specified.
***

**1. Introduction**

**1.1 Purpose**

The purpose of this document is to explain the camera system we have designed. This
camera system, without the need for any cameraman, speaker's attention is conceived
in order to distribute, creates a more comfortable environment by following the
movements of the instructor. This document includes detailed information about
requirements of the project. It reflects the defined constraints and recommended
software functions. What's more, the SRS document explains how the user interacts
with the camera. This document explains how concerns of the stakeholders are met.

**1.2 Scope of Project**

Today, the use and prominence of e-learning continues to increase and it is well
known that one of the key components of e-learning is video conferencing. With video
conferences, students can view and review the lectures of instructors as often as they
desire. They understand the material. For this reason, preparing the video conference
is an important issue. In its simplest form, a video and a writing board are required to
prepare the video lesson. In order to improve the quality of the video and bring the
traditional classroom environment to the video course environment, the cameraman
will follow the movements of the instructor.
For some people the cameraman may cause the presence of stress and decrease the
teaching performance. In this regard, the design and implementation of a camera
platform that mimics the camcorder's shooting techniques will provide a more
comfortable environment for video conferencing recording, such as tracking the
trainer's movements.
The camera was designed to detect only one instructor on stage. This camera will be
tracked and recorded by the camera as long as s/he is on stage.
For this reason, this project aims to provide a microcontroller, video conferencing
environment that will control the camera platform using step / servo motors by
continuously receiving inputs from motion sensors and sound sensors. In addition, the
image processing subsystem for face recognition will be integrated to allow the
camera to follow the trainer in case of multiple people in the shooting environment.
**1.3 Glossary**
TERM DEFINITION
Participant The user who interacts with the
camera
environment. Trainers, speakers,
private companies.
Stakeholders Any person who has contribution in
the project.
**1.4 Overview**
The second part of the document describes functionalities of the Curious Cam for
Video Lecture Recording Environment, informal requirements are described and it is a
context for technical requirement specification in the Requirement Specification
chapter. Requirement Specification chapter is written for software developers and
details of the functionality of the camera are described in technical terms. In addition
hardware tools are explained. Both of the sections describe the functionalities of the
sameproduct.
**2. Overall Description**
**2.1 Product Perspective**
 Video Conferencing Enrollment Enthusiast Camera is a hardware project that will take
trainer and video recordings in environments such as conference, distance learning or elearning
platforms.
**2.2 Development Methodology**
 For developing the project, we have planned to use incremental and iterative method.
Embedded systems are complex systems, as mentioned in [4]. It requires a team work. This
was important to us because we identified the materials to be picked up at the beginning of the
project and prepared a timeline for ourselves. For this reason, it was ensured that everyone in
the project group was in control of the project. The obvious goal of a design process is to
create a product that does something useful. The obvious goal of a design process is to create
a product that does something useful. Typical specifications for a product will include
functionality, for instance, this camera, manufacturing cost, performance, power consumption,
or other properties. Of course, a design process has several important goals beyond function,
performance, and power. Also, this development methodology makes it possible to create
quality products at the time of planning.
**2.3 User Characteristic**
**2.3.1 User**
1) S/ He must be the only one on stage.
2) A participant speaker or instructor must be a specialist in the field in another sense.
3) S/ He have a prepared operating manual.
**2.3.2 Admin**
1) She /he should has information about the camera's hardware products.
2) S/ He have a prepared operating manual.
**3. Requirements Specification**
**3.1 External Interface Requirements**
**3.1.1 User Interfaces**
The software has a graphical user interface that will be worked on Microsoft Windows Family
operating systems.
**3.1.2 Hardware Interfaces**
The software requires a webcam for video recording and user tracking. A Raspberry Pi 3 and
electric motors (servo and step) are also required to develop camera orientation control
mechanism.
In the project, these components, which are listed in below, are planned to use.
1. Raspberry Pi 3 Model B
2. Raspberry Pi 3 Camera Module
3. Raspberry Pi Universal Power Supply
4. Servo Motors
5. Pan/Tilt Bracket Kit
6. 5V 1A Power Supply
7. Breadboard
8. Breadboard Power Module
9. Female/Male Jumper Wires
10. Male/Male Jumper Wires
**3.1.3 Software Interfaces**
The software (video recorder and user tracker) will work in Windows but the camera
orientation controller will basically work on Raspberry Pi. Since these two separate computer
systems contact through network, socket programming will be used for data transfer between
these two.
**3.1.4 Communications Interfaces**
The software uses wired Ethernet connection to ensure the communication between Raspberry
Pi and PC.
**3.2 Functional Requirements**
 **3.2.1 Profile Management Use Case**
Use Case:
 Update User Information
 Select User Photo
 Remove User Photo
 Capture User Photo from Camera
Diagram:
Figure A Profile Management Use Case
Brief Description:
The Profile Management Diagram (Figure A) shows the basic operations related to the
management of the user personal information and user authentication. User personal
information will be used to set video file properties, including owner, producer and
copyright information. User photo is to optionally add on videos, as a small image at a
corner of the video frame.
Initial Step by Step Description:
1. The user information fields (name, surname, institution, contact details) will be filled
with string “Unknown” by default.
2. The user photo will be a general portrait drawing by default.
3. The user can update personal information.
4. The user can select a photo or any image to be optionally used in video recordings
5. The user can select a photo from a file in the hard drive.
6. The user can capture the photo from camera.
Profile Management
Update User Information
Select User Photo
Remove User Photo
Capture User Photo from
Camera
User
 **3.2.2 Device Settings Use Case**
Use Case:
 Select camera
 Set Camera Properties
 Test camera
 Select Microphone
 Set Audio Properties
 Test Microphone
 Test Camera Orientation Controller
Diagram:
Figure B Device Settings Use Case
Device Settings
Select camera
Set Camera Properties
Test Camera
Select Microphone
Set Audio Properties
Test Microphone
Test Camera Orientation
Controller
User
Brief Description:
The Device Settings diagram (Figure B) demonstrates the basic operations (selecting, testing
and settings) related to the external devices used by the software. If they are already
installed, the software will use operating system default camera and microphone. The user
can also select any camera or microphone installed on the system. The user can test the
selected devices if they work properly. Similarly, the user can test the Camera Orientation
Controller.
Initial Step by Step Description:
1. The user can select a video source.
2. When the user presses “Test Camera” button, a preview will be displayed to the user.
3. When the user presses the “Video Properties” button, operating system provided basic
video properties window will be shown to the user.
4. The user can select an audio source.
5. If a microphone selected properly, the audio level sensed by if will be shown on the
window.
6. When the user presses the “Audio Properties” button, operating system basic audio
properties window will be shown to the user.
7. When the user press “Test Camera Orientation Controller” button, the message about
the system is shown, including, “Test Successful” or “Test Unsuccessful”.
**3.2.3 Video Recording Settings Use Case**
Use Case:
 Select default video “Save” directory
 Set Video Quality
 Set Audio Quality
 Activate Audio Filtering
 Deactivate Audio Filtering
 Enable User Tacking
 Disable User Tracking
 Enable Manual Camera Orientation
 Disable Manual Camera Orientation
 Set Text on Video
 Remove Text on Video
 Put User Photo on Video
 Remove User Photo from Video
Diagram:
Figure C Video Recording Settings Use Case
Video Recording Settings
Select default video “Save”
directory
Set Video Quality
Set Audio Quality
Activate Audio Filtering
Deactivate Audio Filtering
Enable User Tacking
Disable User Tracking
Enable Manual Camera
Orientation
Disable Manual Camera
Orientation
Set Text on Video
Remove Text on Video
Put User Photo on Video
Remove User Photo from Video
User
Brief Description:
The Video Recording Settings diagram (Figure C) demonstrate the basic operations related
to video recording, including video file save location, video quality, audio quality,
customizing video output, user tracking and camera orientation. The user can set video
quality or resolution and audio quality (mono or stereo). The user can also customize video
frame by putting any text, date and time or his or her photo on the frame. The user can start
or stop user tracking and activate audio filter to get clearer videos. The user can use manual
or automatic camera orientation. In manual mode the user can change the camera orientation
using the mouse.
Initial Step by Step Description:
1. The software save video in “C:\videos” folder by default.
2. The user can change “save” directory, by pressing the “Change Directory” button.
3. The user shall select video quality.
a. The system should record video in various resolutions.
4. The user shall select audio quality.
a. Video should be recorded mono or stereo.
b. Video should be recorder in various frequencies.
5. When the user press “Activate Audio Filtering” button, video is recorded by filtering
background noise out.
6. When the user press “Deactivate Audio Filtering”, audio filtering is not applied during
video recording.
7. When the user press “Enable User Tracking” button, video is recorded by tracking the
user.
8. When the user press “Deactivate Use Tracking”, user tracking is deactivated.
9. As the user tracking is activated the camera orientation controller functions
automatically.
10. As the user tracking is disabled, the camera orientation controller can still function
manually.
a. When the user presses on “Manual Camera Orientation” button, the controller
can be set manually.
b. When the user presses on “Disable Manual Camera Orientation” button, the
controller cannot be set manually.
11. Put Text on Video
a. The user can add date, time or any text on the video frame.
b. The user can remove the texts from video.
12. When the user press “Put my Photo” button, the user’s photo is put on the video.
13. When the user press “Remove my Photo” button, the user photo is removed from the
video.
**3.2.4 Video Recording Use Case**
Use Case:
 Start Recording
 Pause Recording
 Continue Recording
 Stop Recording
Diagram:
Figure D Video Recording Use Case
Brief Description:
Figure D shows the basic operations of video recording. The user can start, pause, continue
and stop video recording. The user does these operation by conventionally pressing buttons
and alternatively clapping his or her hands. Recording starts or continue after a 5s countdown.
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
11. The user can start video recording by clapping hands.
12. The user can pause video recording by clapping hands.
13. The user can continue the video by clapping hands.
Video Recording
Start Recording
Pause Recording
Continue Recording
Stop Recording
User
**3.2.5 File Management Use Case**
Use Case:
 List Video Files
 Remove Video File
 Rename Video File
 See Video File Properties
 Change Video File Properties
Diagram:
Figure E File Management Use Case
Brief Description:
The Video File Management Use Case (see Figure E) demonstrates operations listing and
removing video file generated by the software of existing in the “Save” directory. The user
can also see or change the basic information of a video file, including, owner, director,
producer, etc.
Initial Step by Step Description:
1. The user can remove previously recorded video files.
2. The user can rename previously recorded video files.
3. The user can see video file properties, including psychical properties and producer,
copyright etc.
4. The user can change video file properties.
**3.2.6 Video Playing Use Case**
Use Case:
File Management
List Video Files
Remove Video File
Rename Video File
See Video File Properties
Change Video File Properties
User
 Start playing
 Pause playing
 Stop playing
 Fast Forward playing
 Fast Backward playing
 Play video after a selected time
 Toggle full screen
Diagram:
Figure F Video Playing Use Case
Brief Description:
Figure F shows Video Playing Use Case diagram. The diagram demonstrates basic video
playing operations.
Initial Step by Step Description:
1. The user shall watch the recorded videos.
2. When the user press “Play” button, the video is played.
Video Playing
Start Playing
Pause Playing
Stop Playing
Fast Forward Playing
Fast Backward Playing
Play Video after a Selected
Toggle Full Screen
Toggle Window
User
3. When the user press “Pause” button, the video is paused.
4. When the user press “Continue” button, the video is continued.
5. When the user press “Stop” button, the video is stopped.
6. When the user press “Fast Forward” button, the video is played faster.
7. When the user press “Fast Backward” button, the video is played faster backward.
8. When the user clicks at location on time slider, the video will be continued to be
played after that time point
9. When the user press “Full Screen” button, the video is displayed full screen.
10. When the user press “ESC” at full screen mode, the video is displayed back in the
window.
**3.2.7 Camera Orientation Controller Use Case**
Use Case:
 Turn Camera Left
 Turn Camera Right
 Increase Turning Step Length
 Decrease Turning Step Length
 Reset Camera Position
Diagram:
Figure G Camera Orientation Controller Use Case
Camera Orientation Controller
Turn Camera Left
Turn Camera Right
Increase Turning Step Length
Decrease Turning Step Length
Reset Camera Position
User
Brief Description:
Camera Orientation Controller Use Case diagram (Figure G) demonstrates the basic
operations of Raspberry Pi based orientation controller. If the automatic mode is disabled,
the user can change the camera orientation from software and reset the camera position to
specified starting location. The mouse buttons will be used to turn camera right and left
Initial Step by Step Description:
1. The user selects a camera turning step length from 1 to 5 degrees.
a. When the user press “Increase” button, step length is increased 1 degree.
b. When the user press “Decrease” button, step length is decreased 1 degree.
2. When the user presses the “Left” button, the camera turns a step left.
3. When the user presses the “Right” button, the camera turns a step right.
4. During video recording
a. When the user presses the left button of the mouse, the camera turns a step left.
b. When the user presses the right button of the mouse, the camera turns a step
right.
5. When the user pressed the “Reset” button, the camera turns back to its initial position.
** 3.3 Performance Requirements**
Video recording frame rate should be 25 per second at least even if user tracking is on. This
requirement is depended on many aspects of the user pc. Minimum requirements for running
the software are:
1. CPU: Intel i5-4590/AMD FX 8350 equivalent or better
2. RAM: 4 GB or more
3. USB port: 1x USB 2.0 or better port
4. Regular Video Graphic Card
5. Regular Webcam
6. Operating system: Windows 7, Windows 8, Windows 8.1, Windows 10
 3.4 Software System Attributes
**3.4.1 Portability**
 The software will be developed in a manner to work on Microsoft Windows Family
operating after Windows 7, 8 and 10.
 The software will be developed in 32bit mod.
 The software can function with a common webcam.
 User tracking will be based on Image Processing, so it does not require any additional
hardware.
 A special mechanism will be developed using Raspberry Pi and electric motors to
realize camera orientation control system. It is therefore unique.
 Most of the webcams should be able to be mounted to the orientation mechanism.
 **3.4.2 Performance**
 Video recording frame rate must be 25 frames per second.
 The video file size should not be restricted by the software.
 The recording should be paused if no audio and movement is detected for 5 seconds.
 User tracking must be fast enough to ensure the desired video frame rate.
 Camera orientation controlling must be fast enough to ensure the desired video frame
rate.
** 3.4.3 Usability**
 The software should be designed “usable” in general.
 The software should have a modern aesthetic design to compete its opponents.
 The camera should be easily mounted to the mechanism.
 When the video recording is started, paused or continued, appropriate audio and visual
feedback should be given to the user.
 The user should be able to ready the software video recording in a minute.
** 3.4.4 Adaptability**
 The software shall record video files in mpeg format.
 **3.4.5 Scalability**
 There is no scalability requirement for the software.
3.5 Safety Requirement
 The user should be careful with the camera adjustment system. It includes electric
motors and has a swinging system. It can cause the user’s hair or fingers to be
damaged. 
**4. References**
[1] H. Lei, F. Ganjeizadeh, P. Jayachandran and P. Ozcan, "A statistical analysis of the effects
of Scrum and Kanban on software development projects", 2016.
[2] Raberry Pie 3, https://www.raspberrypi.org/, Visited : 7.12.2017