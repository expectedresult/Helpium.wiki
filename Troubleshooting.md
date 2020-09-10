This page will detail some common fixes for issues you may encounter. If you have a problem that can't be helped with the fixes below, please raise an issue.

### ChromeDriver incompatibility issue:
If the Chrome and the ChromeDriver version is incompatible, you'll see the following error:  
![ChromeDriver incompatibility error](https://github.com/expectedresult/Helpium/blob/master/Images/ChromeDriverIncompatibilityError.png)  
To fix this issue you can use the default ChromeDriver (v2.44.0) by ensuring the 'Use Custom ChromeDriver' is unticked in the settings window. Otherwise, you will need to download and add a compatible ChromeDriver. Visit the [Update ChromeDriver](https://github.com/expectedresult/Helpium/wiki/Update-ChromeDriver) page and follow the instructions there.

### Timeout increase:
If you encounter the following error:  
```
OpenQA.Selenium.WebDriverException: The HTTP request to the remote WebDriver server for URL
http://localhost:51178/session/b331767a2b974d14c3a0acd0ac1f9d46/element timed out after 1 seconds. --->
System.Net.WebException: The request was aborted: The operation has timed out.
```
Go to the settings window and increase the 'Implicit Timeout' value. By default, this is set to 3 seconds, but if your browser or system is slow, this may need increasing.

### Chrome not started with debugging flag:
If you encounter the following error:
```
An error has occurred:

The HTTP request to the remote WebDriver server for URL http://localhost:53172/session timed out after 3 seconds.

For troubleshooting help, visit https://github.com/expectedresult/Helpium/wiki
```
This might be that Chrome was not started with remote debugging or the debugging port doesn't match the debugging port Chrome was started with. To ensure Chrome is started correctly, follow the instructions in the [Setup](https://github.com/expectedresult/Helpium/wiki/Setup) page.
You can confirm that Chrome has started with the debugging port successfully by navigating to http://127.0.0.1:9222/ (9222 may differ if you have changed the port in the settings window). If you get a site can't be reached page then it wasn't successful, you should see an inspectable pages page.