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

# Troubleshooting
Most troubles can be solved by uninstalling and reinstalling either unity or Android SDk<br><br>
**Problem:** I keep getting this adb.exe error? <br>
**Solution:** How I fixed it was uninstalling everyhting android sdk realated and starting over again. Previously I had Android Studio installed witha  a wrong version so I uninstalled android studio and used the ```sdkmanager``` comannd line tool.<br><br>
**Problem:*** I just won't work? <br>
**Solution:** Well that is not a very specific probelm but I would suggest checking that you have all teh Android packages installed and that the unity version you are using is ```2018.2.8f1``` <br>
<br>
**Problem:** Unity says a package is missing?<br>
**Solution:** If it is a GoogleVr package then Unity probably means [this one](https://developers.google.com/vr/develop/unity/get-started-android)