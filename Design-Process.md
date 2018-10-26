[google doc for writing the summary and procee](https://docs.google.com/document/d/1NXgOpI6pqWzeW4MeygGTeQwRhyyjIL7MP7g-uSwMHr0/edit#)
# Conference Poster & Promotional Material
[Conference Poster PDF](../../blob/master/Documents/Presentation2.pdf)
![](../../blob/master/Documents/conferencePosterImage.jpg)

[Brocure](../../blob/master/Documents/deco3500-brochure.pdf)

# Prototype & Instructions for deployment
For our project, it is recommended to use the Android Phone and Google Cardboard installation as it requires less time and effort to get it to run. If a Google cardboard is unavailable, despite the experience being lost, it is still recommended to use the android phone approach. If this option is unavailable, installing it on your computer is the only option left. This particular option requires a lot more time to get it to run.
## Android Phone Prototype(recommended)
- [Prototype for installation on Android Phone](../../blob/master/Builds/17-10-18%20build.apk)
- [Installation guide for Android Phone](../Installation#just-getting-the-dang-prototype-to-run-on-your-android-phone)

## Installation on a computer 
This type of installation requires cloning the most recent copy of our repository and following the steps outlined in [this](../Installation#required-installations-and-versions) installation guide.

# Summary
Our problem space is that teachers are scared of using technology in front of students. With our interview with Dr Boden she stated that “teachers become focused on learning the technology, and lose focus on teaching” she also said that they become quite anxious when having to use technology in front of there students. By using VR technology, such as the Google Cardboard, we hope to find a way to build confidence in technologies use in classrooms. VR will provide added benefits to any curriculum with its immersive element, allowing teachers to use authentic learning techniques. To test this we created a physics concept application, specifically a kinematic motion application designed to be used by physics teachers to teach this type of content. 

# Process
>How did you tackle this problem? Us images and extended captions to explain the design process and how your ideas evolved. Mention any limitations and relevant theory.

Originally we had planned to create our application similar to the below image.
![](https://github.com/deco3500-2018/Team-Robin/blob/master/Images/deco3500_1.jpg)

As you can see the idea of having a plane and a dot to land on has always been apart of the application design. In sketch, there are three sliders present on the left, bottom, and right side of the screen. Originally there were designed to move with the user. The user would have been allowed to move the acceleration, speed/time and other things by using the reticle and the button on top of the VR headset to change the numbers. A more detailed sketch can be found below of the improved version

![](https://github.com/deco3500-2018/Team-Robin/blob/master/Images/deco3500_2.jpg)

This image demonstrates a bit better of how the original application was to work. But as you can probably tell from the scribbled outline, is that this iteration was later abandoned. Having the scrollbars conflicted with one of the VR design principles and also does not fit in with this VR design type. [Google VR Design Principles](https://designguidelines.withgoogle.com/cardboard/designing-for-google-cardboard/physiological-considerations.html#physiological-considerations-head-tracking) state that all 2d elements must be put into a 3d space so the scrollbars had to be replaced with the console. Having the scrollbars constantly there would become distracting. Having the scrollbars there would also not give users control over what they can see, they are forced to have the scrollbars there, so it was decided to remove the scrollbars and instead place a control panel in game to allow a more immersive experience. This is how the below sketch was created.

![](https://github.com/deco3500-2018/Team-Robin/blob/master/Images/finalDraftDesign.JPG)

This sketch demonstrates the introduction of the control panel. This control panel grants the users a more immersive way of controlling the numbers in the application. With this draft, I still kept the scrollbars, but this was later changed to the number pad, which can be seen in the final version of this prototype.

![](https://github.com/deco3500-2018/Team-Robin/blob/master/Images/controlPanel-1.jpg)
This image demonstrates the control panel which users use to input the number for the distance between the brick and dot in order to get it to land in the correct space. To explain in more detail the users are given the initial velocity of _5m/s_ changing _y_ displacement of _30m_, and the user is supposed to figure out the change in _x_ displacement by figuring out the time taken. In the end, _t_ value becomes _2.47s_ which then makes the change in _x_ displacement _12.37m_ or rounded up to be _13m_. Unfortunately due to time constraints, the _t_ aspect was never implemented into the prototype. One limitation of our prototype is it is intended to give multiple authentic learning problems but our current prototype only does one.

# Who did What
## Mikaela Rae Somerville
- interviewed one user [#15](../../issues/15)
- [Proposal](../wiki/Proposal)
- wrote Interview questions for Dr Boden
- Wrote interview transcript for users [#9](../../issues/9) [#5](../../issues/5)
- wrote the [informed consent form](https://github.com/deco3500-2018/Team-Robin/blob/master/Documents/Informed%20Consent.pdf) e363e19
- Did [Paper Prototype](../wiki/Paper-Prototypes) | [history](../Paper-Prototypes/_history)
- Did final prototype 
- prototype [#4](../../issues/4) 523c7dc 49df5be b8e880e 9e941e9 [#22](../../issues/22) [#24](../../issues/24) 46ed368 695d6ea 8d151ce [#21](../../issues/21) 9e941e9 [#10](../../issues/10) [#12](../../issues/12) b23454d 803224d ba36d58 [#23](../../issues/23) c039eaa acacba4 [#26](../../issues/26) c039eaa acacba4 0708634 46ed368
- getting player to move towards and away from the console [#2](../../issues/2)
- The reticle gaze images [#2](../../issues/2) [#3](../../issues/3) c7c2372 5f25f76 523c7dc 474b841
- did [readme.md](../..//blob/master/README.md) | [history](../../commits/master/README.md)
- [Installation Manual](../Installation) 9d86ef3 fb5a767 f126395 aa4885f | [history](../Installation/_history)
- [Digital Prototype](../Prototype-VR-Unity) [#32](../../issues/32) f912360 cef0b78 ac3d500
- [functional & non-functional requirements](../Functional-and-Non-Functional) [#14](../../issues/14) f2d7831 d2d2cc4 e9cf9bc
- [User Stories](../User-Stories) e708e65 2e0c1bf f04f978
- [Design Process](../Design-Process) [#17](../Design-Process)
- removed raw data from github [#29](../../issues/29) 0ca5028
c8ac124 f69c859 468505b


## Salman Mushtaque
- [Conference Poster](../../blob/master/Documents/Presentation2.pdf)
- interviewed 5 users
- [Proposal](../Proposal)
- did [readme.md](../../blob/master/README.md) 813ae4f
- wrote Interview questions for Dr Boden
- reticle images [#3](../../issues/3)
- ~~wrote questions for the users~~ ⚠️ add to issue 9 with proof
- ~~as per users' permission made pictures and did the audio recording of the questions~~
- ~~only 3 users allowed the audio recording~~ ⚠️ add to issue 15, add to raw data folder
- [one user story](../../wiki/User-Stories) [#16](../../issues/16) | [history](../../wiki/User-Stories/_history)
- ~~Had two ideas about making the poster, either a background of Jacaranda or a foreground of a led pencil. Made both of these prototypes on my Samsung Note 5.~~ ⚠️ add to issue #25
- ~~Uploaded the data from interviews to google drive, the data includes pictures and audio clips.~~ ⚠️ add to issue #15

## Sing Jiang Lee(Jason)
- text on console [#1](../../issues/1) [#8](../../issues/8) 90ec0ec 4a14d34 
- [Brocure](../../blob/master/Documents/deco3500-brochure.pdf) a0f8c41 
- [Digital Prototype](../Prototype-VR-Unity) 8554340 1ec54f7 c667d5d
- [Functional Requirements](../Functional-and-Non-Functional) [#14](../../issues/14) | [history](../Functional-and-Non-Functional/_history)
## Jiacheng Peng
- video [#17](../../issues/17)
- [User Stories](../User-Stories) [#16](../../issues/16)