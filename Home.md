Welcome to the wave_forcast wiki!

* Building APKs without Installation:
```
bundletool-all-1.14.0.jar build-apks --bundle=application-af163141-8a55-486e-b9f9-873fd647f4f2.aab --output=app.apks
```
Similar to the first build command, this creates APKs (now in a file called app.apks) from the provided AAB without immediately installing them.

* Installing the Newly Built APKs:
```
bundletool-all-1.14.0.jar install-apks --apks=app.apks
```
This installs the APKs generated in the app.apks file onto a connected Android device or emulator.
