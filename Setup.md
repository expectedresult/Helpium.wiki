Download the latest release [here](https://github.com/domlwilliams/Helpium/releases).  
  
To start Helpium, unzip the folder and click on the 'Helpium.exe'. You can create a shortcut to your desktop and also pin this to your taskbar for quick starting.

As Chrome needs to be started with the remote debugging port, you have two options on how to use Helpium.

## Option one (recommended)
Configuring Chrome to always start with the debugging port and leaving the settings to their defaults. This will allow you to be able to connect to any Chrome window at any point.

### Configuration
* Start Helpium and leave all settings as the default values.
* In Helpium, click on the 'Create Shortcut' button. This will create a shortcut called 'Google Chrome' and place this on your desktop.
* Unpin Chrome from your Windows taskbar and close any instance of Chrome which is open.
* Right-click the shortcut and choose the 'Pin to Start' option.
* You can now use the desktop shortcut or the Chrome icon in the taskbar to start Chrome.

Whenever Chrome is started via the shortcut, taskbar or within Helpium, it will be started with the remote debugging port.

## Option two
You are able to configure Helpium to use a separate data profile from the default in Chrome. The downside of this is you aren't able to connect to your default Chrome instance. This means you need to intentionally start Chrome with a different data profile. This wouldn't have your bookmarks and personal data so you would be less likely to be using this Chrome instance. Option one is favoured as you will be able to use Helpium whenever you like.

### Configuration
* Start Helpium and in the settings window, change the 'User Data Location' from 'C:\Users\%username%\AppData\Local\Google\Chrome\User Data' to 'C:\Users\%username%\AppData\Local\Google\Chrome\Helpium'.
* You can keep the debugging port to the default or change this if you wish.
* In Helpium, click on the 'Start Browser' button.

This will start a Chrome instance using the new profile called 'Helpium' which will be treated separately from the default Chrome instance. You will have to start Chrome from Helpium, or via the command line using the debugging port and user data profile you've set.  
```
<chrome exe path>chrome.exe --remote-debugging-port=<debugging port> --user-data-dir=<profile location>
```