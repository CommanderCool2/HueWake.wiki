1. Get acces to the developer settings:  
1.1 Go to Settings -> About phone -> Tap the "Build number" field 7 times  
2. Enable USB debugging:  
2.1 Go to Settings -> Developer options -> Check the checkbox at "USB debugging"  
3. Connect your device to your computer  
4. Start your project via "react-native run-android" (make sure there is no other android device connected an no emulator running)  


If you now have problems regarding server connection via port 8081, do the following:  
1. Open dev settings from the app: shake your device -> dev settings  
2. "Debug server host & port for device" -> type in your computers ip address and the port 8081 (e.g. 192.168.0.27:8081)  
3. Restart the app on your device.

Source: https://facebook.github.io/react-native/docs/running-on-device.html - Method 2: Connect via Wi-Fi