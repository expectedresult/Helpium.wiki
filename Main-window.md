This page will detail what each field and button does in the main window.

## Left menu
### Create shortcut
Clicking this button will create a shortcut called 'Google Chrome' and place this on your desktop. It will configure the shortcut to open Chrome with the debugging port that is set in the settings window.
### Start Browser
This will start an instance of Chrome using the remote debugging port and user data profile set in the settings window.
### Clear highlight
When an element has been found a red border highlight is put around the element for visual feedback. This will clear all the highlights made on the current page.
### Settings
This will open the settings window.
### Help
This is a link that will take you to the Helpium Wiki.

## Finding elements
### Selector Type
This drop down contains eight different selector types. When finding an element you can choose any one of these from this drop down.

If `selectorType` is the type of selector, then code would look like:

`driver.FindElement(By.<selectorType>(".my .selector .text"))`

### Selector Text
This is the selector text that will be used to find the element. 

If `selectorText` is your selector text, then code would look like:

`driver.FindElement(By.<selectorType>("<selectorText>"))`

### Find Element
This button will execute the code that finds the element on the page. For this to work, a Chrome instance matching the settings will need to be active. You will also have to choose the correct selector type and enter your selector text.

## Executing methods
### Methods
The drop down contains six different types of methods you can execute on an element.

If `method` is the method you have chosen, then code would look like:

`driver.FindElement(By.<selectorType>("<selectorText>")).<method>()`

### Parameter
When a method is chosen that requires a parameter then the 'Parameter' text box is displayed. You can then put the text required for the parameter for the method you have chosen.

So if `parameterText` was the text you entered into the 'Parameter' text box, the code would look like:

`driver.FindElement(By.<selectorType>("<selectorText>")).<method>("<parameterText>")`

### Execute Method
When executing a method it has the same prerequisites as the 'Find Element' button. This will use the selector type and selector text to find the element, and then perform your chosen method on the element.

## Response
This is where any feedback from Helpium is seen. If there are any errors or issues it should be displayed here stating 'can't connect to Chrome' or 'can't find the element'.

When finding an element, the information on that element will be displayed here. Also, any success text for other actions, like executing a method or clearing the highlight.