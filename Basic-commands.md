Download and install Node.js  
Download and install the **[PhoneGap Developer](https://play.google.com/store/apps/details?id=com.adobe.phonegap.app)** app from the Google Play Store.  
  
Open command prompt and run the following commands:  
`npm install -g phonegap`  
`npm install -g cordova`  
  
To create an app, run:  
`cordova create <app name>`  
  
To serve an app to the PhoneGap Developer app, run:  
`phonegap serve`  
In the PhoneGap Developer app, enter the IP address and port shown on the screen.  
  
You can also run:
`cordova serve`  
But this doesn't update the app in realtime.  
  
To add plugins to your app, run:  
`cordova plugin add <plugin name>`  
  
To remove plugins to your app, run:  
`cordova plugin remove <plugin name>`  
  
To list plugins in your app, run:  
`cordova plugin list`  
  
To search for plugins, run:  
`cordova plugin search <plugin keyword>`  
  
To add a plaform for your app, run:  
`cordova platform add android`  
  
To build your app for a platform, run:  
`cordova build android`  