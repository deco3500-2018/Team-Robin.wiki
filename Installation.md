# Required Installations and versions
Java jdk1.8.0_101(Unity should automatically install this if not then install online)
Follow [this](https://docs.unity3d.com/Manual/android-sdksetup.html) tutorial for setting unity up for Android development
> NOTE: For step 2 I did 2a, so I installed via the Command Line Tool for windows. I found [this](https://developer.android.com/studio/command-line/sdkmanager) website handy when operating the command line tools.

# installing the Android SDK via the command line tools
1. Select and download the command line tool form [this](https://developer.android.com/studio/#downloads) for your operating system
2. Navigate to where you saved your downloaded zip file and unzip it, I choose to leave mine in the downloads folder.
3. Navigate to the unzipped Android SDK in the command line tool (or terminal if you are using mac), e.g. <br>
```cd Downloads\sdk-tools-windows-4333796\tools\bin```
4. Continue to follow [this](https://docs.unity3d.com/Manual/android-sdksetup.html) tutorial, you should be at step 5 of that tutorial.
> I found [this](https://developer.android.com/studio/command-line/sdkmanager) very handy when using the ```sdkmanager```
5. Install these packages:
   * build-tools;26.0.3 version 26.0.3
   * Google USB Driver version 11
   * SDK Patch Applier v4 version 1 
   * Android SDK Platform-Tools version 28.0.1
   * Android SDK Platform 26 version 2
   * Sources for Android 26 version 1
   * Android SDK Tools version  26.1.1

```sdkmanager "build-tools;26.0.3" "extras;google;usb_driver" "patcher;v4" "platform-tools" "platforms;android-26" "sources;android-26" "tools"``` <br><br>
6. Finish completing the unity Android environment setup, you do not need to do any of the IL2cpp stuff as we did not do any of it.

# Tutorial with Unity
Just follow [this](https://docs.unity3d.com/Manual/android-sdksetup.html) tutorial to get started and you should be fine
# Building
Ensure the SDK and JDK paths are filled in in ```Edit > External Tools > Android```

# Just getting the dang prototype to run on my computer
If you have followed the above instructions you should now be able to start and run the prototype on your computer. Hit the play button in unity, but before that ensure that in the scene mode in the drop-down that the "both eyes" is checked. The images below provide a step-by-step guide of how to ensure that the correct jkfjdhafsjk is selected.
<p> just a side not our prototype is designed to be used with a Google Cardboard headest where the most recent build would be on a phone. So how you will be viewing our prototype will being testing mode. The google cardboard we will be using is this one.

![front view](https://github.com/deco3500-2018/Team-Robin/blob/master/Images/cardboard-frontView.jpg)

![side view with button visible](https://github.com/deco3500-2018/Team-Robin/blob/master/Images/cardboard-sideView.jpg)

## How to get to the control panel
Simply gaze at the text "jfjfjkfskjfsklj" and wait for the timer to finish and you will be teleported closer to the console so you can type on the keypad. 

## How to type on the keypad
On the google cardboard there is only one button on the top right of the viewer, but in unity, you just use your left mouse button to click on the numbers.

## how to move around
In our prototype, you can only move backwards and forwards, you do this by gazing at the text on the control panel. There will always be two text options on the control panel that will let you teleport towards and away from the control panel "view control panel" and "move back". Gazing at either of these text options with the reticle(red dot) should expand the dot, change the text colour and start the gaze timer. You hold your gaze at the text until the timer has completed, when the timer has completed you then will be teleported either towards or away from the control panel depending on what text you gazed at. TAKE PHOTOS IN UNITY TO SHOW BEING AT AND AWAY FROM THE CONTROL PANEL.

## How to Make the Brick Fly
ADD IMAGE OF BUTTON TO PRESS TO MAKE BRICK FLY ALONG WITH DESCRIPTIONS. #11

# Troubleshooting
Most troubles can be solved by uninstalling and reinstalling either unity or Android SDk<br><br>
**Problem:** I keep getting this adb.exe error? <br>
**Solution:** How I fixed it was uninstalling everything android sdk related and starting over again. Previously I had Android Studio installed with a wrong version so I uninstalled android studio and used the ```sdkmanager``` command line tool.<br><br>
**Problem:*** I just won't work? <br>
**Solution:** Well that is not a very specific problem but I would suggest checking that you have all the Android packages installed and that the unity version you are using is ```2018.2.8f1``` <br>
<br>
**Problem:** Unity says a package is missing?<br>
**Solution:** If it is a GoogleVr package then Unity probably means [this one](https://developers.google.com/vr/develop/unity/get-started-android)