# Welcome to the wave_forcast wiki!

## Set up environment

1. Connect your Android device to your computer:
Use a USB cable to connect your Android device to your computer.

1. Enable USB Debugging on your Android device:
On your Android device, go to Settings > About phone and tap on the Build number seven times to enable Developer Options. Then, go to Developer Options and enable USB Debugging.

1. Transfer the APK file to your Android device:
Once your Android device is connected, transfer the APK file (app2.apks or app.apks) from your computer to your Android device. You can do this by copying the file and pasting it into the device's storage.

1. Install the APK using a File Manager:
On your Android device, open the File Manager or any suitable file browsing app. Navigate to the location where you transferred the APK file.

1. Install the APK:
Tap on the APK file, and the system should prompt you to install the application. You might need to allow installations from unknown sources or enable the app that's providing the APK file if it's the first time you're installing from that source.

1. Follow the installation prompts:
Follow the on-screen instructions to complete the installation. Once the installation is successful, you should find the app in your device's app drawer.

## Deployment

* Building APKs without Installation:
```
bundletool-all-1.14.0.jar build-apks --bundle=application-af163141-8a55-486e-b9f9-873fd647f4f2.aab --output=app.apks
```
This creates APKs (now in a file called app.apks) from the provided AAB without immediately installing them.

* Installing the Newly Built APKs:
```
bundletool-all-1.14.0.jar install-apks --apks=app.apks
```
This installs the APKs generated in the app.apks file onto a connected Android device or emulator.
