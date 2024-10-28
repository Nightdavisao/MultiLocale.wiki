**Android Debug Bridge (ADB)** is a versatile tool included with Google's Android SDK that provides a command-line interface to communicate with an Android device. ADB facilitates various tasks such as installing apps, copying files, and executing system commands.

For this application, ADB is required to grant the `android.permission.CHANGE_CONFIGURATION` permission, which is not accessible through standard app settings. This permission allows us to modify the device's locale settings, which is the core functionality of this app.

If you are unfamiliar with setting up ADB, you can follow this comprehensive [guide from XDA](https://www.xda-developers.com/install-adb-windows-macos-linux/).

## **How to grant the permission:**
- Open your command-line interface and enter the following command:
```
adb shell pm grant io.nightdavisao.multilocale android.permission.CHANGE_CONFIGURATION
```
- Press Enter.
- Restart the app if it continues to request this permission.