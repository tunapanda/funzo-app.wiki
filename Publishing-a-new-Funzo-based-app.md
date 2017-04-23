## Android
### Prerequisites
1. Create a Google developer account
1. [Create a developer key](https://developer.android.com/studio/publish/app-signing.html#secure-key) called `funzo-app` and store it in a `.keystore` file: 
    ```
    KEYSTORE=/PATH/TO/MY.keystore
    keytool -genkey -v -keystore $KEYSTORE -alias funzo-app -keyalg RSA -keysize 2048 -validity 10000
    ```
1. Install the Java JRE
1. Install the Android developer tools (go [here](https://developer.android.com/studio/index.html#downloads), then either install the full Android Studio IDE or scroll down to "Get just the command line tools")
1. Run the Android SDK Manager (`Android/tools/android`) and install the following packages:
  * Android SDK Tools
  * Android SDK Platform Tools
  * Android 6.0 (API 23)
  * In the `Extras` category...
    * Android Support Repository
    * Google Repository
1. Clone this repository and install its dependencies, following the instructions in [README.md](https://github.com/tunapanda/funzo-app/blob/master/README.md)
1. Create a copy of the template file in `config/custom/` called `config/custom/default.js`
1. Edit your `default.js`, and set all the variables to something appropriate for your app
1. Set up the ability to build for android:
    ```
    cd funzo-app/cordova
    cordova platform add android
    ```

## For each new release
Before you begin, make sure you have a copy of your keystore, and know the name and password of your key.

1. Open a command-line terminal in your `funzo-app` directory
1. Make the `zipalign` utility available to the build process by putting the android build tools in your PATH: (the following command assuming the `Android` directory is in your homedir) 
    ```
    export ANDROID_HOME=~/Android
    export PATH=$PATH:${ANDROID_HOME}/build-tools/23.0.3
    ```  
1. Edit `config/custom/default.js` and increment the `app.version` value
1. Build the app: 
    ```
    ember build --environment=production
    ```
1. And now package it for Android 
    ```
    KEYSTORE=/PATH/TO/MY.keystore
    cd cordova
    cordova build android --release -- --keystore=$KEYSTORE --alias=funzo-app
    ```
1. You should now see four `.apk` files when you run `ls *.apk`. You can delete the two that have `unsigned` in their names. 
1. Log into the [Play Developer Console](https://play.google.com/apps/publish/)
1. Select your app
1. On the left menu, click APK
1. Click the Upload new APK button
1. Upload both of the signed APKs
1. Select a publishing option
1. Follow any other prompts you get, and soon your app should appear in the Play store!


## iOS
### Prerequisites
**FIXME:** These instructions are very rough and need work. For now, see [the Cordova iOS docs](https://cordova.apache.org/docs/en/latest/guide/platforms/ios/index.htm) and the Apple docs to which it links for details. 

1. Have a Mac (you cannot build iOS apps without OSX)
1. Follow the instructions [here](https://cordova.apache.org/docs/en/latest/guide/platforms/ios/index.html#installing-the-requirements) to install Xcode and other requirements.
1. Set up a requisite key and signing profile (*FIXME:* get detailed instructions)
1. Clone this repository and install its dependencies, following the instructions in [README.md](https://github.com/tunapanda/funzo-app/blob/master/README.md)
1. Create a copy of the template file in `config/custom/` called `config/custom/default.js`
1. Edit your `default.js`, and set all the variables to something appropriate for your app

# For each new release
*Note:* There's probably a better way to do this without having to use Xcode

1. Run `(cd cordova && cordova build ios)`
1. Open `cordova/platforms/ios/YOUR_APP_NAME.xcodeproj` in Xcode
1. On the *General* tab, make sure *Automatic Signing* is checked, and your team is selected from the Team dropdown
1. On the *Build Settings* tab, under *Code Signing Identity*, and make sure your teams key is selected for all items
1. Optional: test under emulation
    1. Select the device you want to emulate by clicking the device button (to the right of the Play and Stop buttons in the upper left)
    1. Click the Play button
1. Click the device button and select `Generic iOS Device`
1. Select *Product->Archive* 
1. Follow the prompts to upload the build to the Apple store