First we need to locate the `symbolicatecrash` executable:

```
find `xcode-select -print-path` -name symbolicatecrash -type f
```

On my system this prints out:

```
/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/Library/PrivateFrameworks/DTDeviceKitBase.framework/Versions/A/Resources/symbolicatecrash
```

Let's make an alias for that so that we can just call `symbolicatecrash` without that long path. If you need to run this tool often you can add this alias to your `$HOME/.profile` file.

```
alias symbolicatecrash='/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/Library/PrivateFrameworks/DTDeviceKitBase.framework/Versions/A/Resources/symbolicatecrash'
```

The `symbolicatecrash` needs the `DEVELOPER_DIR` environment variable to be set:

```
export DEVELOPER_DIR=`xcode-select -print-path`
```

Now connect your device, open Xcode and select Window -> Organizer. Locate your crash report on your connected device and export it. (On newer versions of Xcode, this can be done under Window -> Devices -> (Your device) -> "View device logs", select the log and use the "Export" option from the context menu)

A `.crash` file will be created. To run `symbolicatecrash` we also need the path to the `.app` folder of our. If you use the Eclipse plugin this will be located in the `.metadata/.plugins/org.robovm.eclipse.ui/build` folder in your Eclipse workspace. If you use the Maven plugin you should have the `.app` folder in the `target/` folder. If the crash report comes from iTunesConnect you should have the `.app` folder in the folder where you created the `.IPA` file.

Having the `.crash` file and the `.app` folder we can now run `symbolicatecrash`:

```
symbolicatecrash "MyApp 2014-02-13 07-15.crash" path/to/eclipse/workspace/.metadata/.plugins/org.robovm.eclipse.ui/build/MyApp/MyApp/ios/thumbv7/MyApp.app
```

You can output the symbolicated crash report by piping it with the `>` operator as follows:

```Shell
symbolicatecrash "MyApp 2014-02-13 07-15.crash" path/to/eclipse/workspace/.metadata/.plugins/org.robovm.eclipse.ui/build/MyApp/MyApp/ios/thumbv7/MyApp.app > "MyApp 2014-02-13 07-15-symbolicated.crash"
```