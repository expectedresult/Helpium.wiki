# What is Helpium?
Helpium is a GUI helper for finding and interacting with web elements.

## Wiki Contents
* [Setup](https://github.com/expectedresult/Helpium/wiki/Setup)
* [Using Helpium](https://github.com/expectedresult/Helpium/wiki/Using-Helpium)
* [Main Window](https://github.com/expectedresult/Helpium/wiki/Main-window)
* [Settings Window](https://github.com/expectedresult/Helpium/wiki/Settings-window)
* [Update ChromeDriver](https://github.com/expectedresult/Helpium/wiki/Update-ChromeDriver)
* [Troubleshooting](https://github.com/expectedresult/Helpium/wiki/Troubleshooting)

## Background
A simple GUI was created to help with creating automated scripts and debugging any issues you may encounter. Having to keep re-running tests to get to certain pages or elements you want to interact with can be an arduous task. Helpium provides the ability to try basic Selenium commands on the fly, without the need to run code within an IDE.

## Usage
Helpium will connect to Google Chrome via the debugging port, and allow you to perform your automation actions.  
You will be able to find elements by using the Selenium selectors:
* ClassName
* CssSelector
* Id
* LinkText
* Name
* PartialLinkText
* TagName
* XPath

If the element is found, it will add a red border to the element. It will also feedback and let you know how many elements were found with the given selector.

You can also use the standard methods with a web element:
* Clear
* Click
* GetAttribute
* GetCssValue
* SendKeys
* Submit