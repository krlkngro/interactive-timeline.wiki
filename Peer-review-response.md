## Installation test
#### From installation wizard:
The installation wizard is very nice, the .exe can be opened afterwards from the installed directory. Everything worked as supposed to.

#### From source code:
After configuring the paths and updating the dependencies, the application opened as promised with the suggested command. Some warnings were outputted in the terminal, but nothing critical nor red showed up. However, the some error messages on the way were pretty cryptic (for example an Execution default-compile of goal org.apache.maven.plugins:maven-compiler-plugin:3.8.1:compile failed: Unsupported major.minor version 59.0 error could be solved by refreshing JDK to a newer version).
> **Response:**
> No action was taken since nothing critical was found.

Installation test was performed on Windows 10 Home Build 19043. Maybe add some installation tips for MacOS or Linux users?
> **Response:**
> This application is currently developed only for Windows. There is no MacOS or Linux support. This choice was established with the client in the beginning of the project.

## Code review
The code is well structured. Maybe controllers should be further separated into a 'controllers' folder, so 'App' can be a standalone launchable front-end in the ee.ut folder.
> **Response:**
> Addressed with issue [#138](https://github.com/krlkngro/interactive-timeline/issues/138).

Blocks of code are properly formatted and separated. Some methods are very long (for example startTimeline() in App.java and startEdit() in EventsController.java), which makes it hard to read. Maybe some sub-methods can be implemented for better readability? More comments wouldn't hurt and make code easier to understand. More empty lines can also give reader some breathing room.
> **Response:**
> No action was taken, because the result would not be worth the effort to refactor everything. 

IntelliJ IDEA tool SpotBugs found 17 bugs from your code of which 15 are 'of concern' and 2 are 'troubling'. From the 'of concern' bugs, many reference 'misuse of static fields' or 'storing reference to mutable object'. Maybe making your window instances extend Singleton class will fix this problem? 'Troubling' bugs are not concerning and irrelevant in the code context of your code, but still interesting to check through (Possible NullPointer dereference in App.java lines 304-309).
> **Response:**
> No action was taken, because the result would not be worth the effort to refactor everything.

## Acceptance test
Acceptance tests are based on the release notes of iteration 3.

### Events tab (Sündmused)
**Functionalities**
* It is possible to add new events.
* Users can delete existing events. When doing so, the program asks the user if they really want to delete the event which is nice.
* Users can add new events.
* Users can edit existing events.
* Editing the content of the event works well:
  * It is possible to choose between a paragraph and different types of headings (1–6).
  * Users can edit the font size, make it bold, underline it, strike it through and insert horizontal rules.
  * It is also possible to align the text (left, middle, right, justify), add indentations, bulleted and numbered lists.
  * Users can add pictures to the event.
  * Changing the picture size works when the program is in fullscreen.
* Adding a label to the event works.
* Giving an order number for the event works well - the events are displayed in the order they are marked.
* Users can cancel adding a new event.
* Users can save a new event to the timeline.
* Users can edit existing events.

**Bugs and improvements**

* Changing the picture size did not work when the program was not fullscreen. When not in fullscreen:
  * Sometimes the button for resizing did not appear at all.
  * Sometimes the button did appear, but dragging it did nothing.
  * Sometimes after deleting the added picture, the resize button still stays there.
  * But this bug was mentioned in the release notes for iteration 3.
> **Response:**
> Addressed with issue [#107](https://github.com/krlkngro/interactive-timeline/issues/107).
* When the cursor is left for the first character of the text as shown in the image below, when pushing the left arrow, the tab switches to Settings (Sätted).
> **Response:**
> Addressed with issue [#122](https://github.com/krlkngro/interactive-timeline/issues/122), but during investigation it proved to be difficult to fix without disabling arrow keys altogether. Since moving cursor in editor with arrow keys is important, this small bug was not fixed.

### Settings tab (Sätted)

**Functionalities**
* Users can change the label of the event on the timeline.
* Users can change the gap size between the events on the timeline
* Users can choose whether the events on the timeline are packed or not.
* Users can save the changes they made on the settings tab.

**Bugs and improvements**
* When resizing the program window, the 'Save' button may be left out of the viewable area.
> **Response:**
> Addressed with issue [#124](https://github.com/krlkngro/interactive-timeline/issues/124).
* When opening an existing timeline, the saved settings are not displayed on the settings tab, instead the settings are always the same: Joon, 200 and the packing option unticked.
> **Response:**
> Addressed with issue [#123](https://github.com/krlkngro/interactive-timeline/issues/123).
* It is not clear what the difference between the options 'Joon' and 'Punkt' are. When checking the preview, it looks the same with both options.
> **Response:**
> Addressed with issue [#115](https://github.com/krlkngro/interactive-timeline/issues/115).
* It is also unclear what the option for packing the events does. With 3 events on the timeline with gap 200, the preview looks the same with the option to pack enabled or disabled.
> **Response:**
> Packing and unpacking was not implemented yet, this functionality has been implemented in 4th iteration.
### Preview tab
**Functionalities**
* When opening the preview tab and making changes to the timeline, the changes appear on the preview after they have been saved. This is very nice.
* When pressing the button 'Read more ...' the event is opened in front of the preview.

**Bugs and improvements**
* The preview tab seems to work very well and no bugs were discovered.
### Opening and closing the program
**Functionalities**
* When opening the program the users can choose to open either a new timeline or an existing timeline.
* Users can save the timeline from 'file' -> 'Salvesta ajajoon'.
* It is also possible to save the timeline when already editing a timeline and closing the program. Before the program is closed, it asks if the user would like to Save and close (Salvesta ja jätka), Close (Jätka) or Cancel (Katkesta).

**Bugs and improvements**
* If there is an existing timeline, and the user chooses to create a new timeline and save it, it writes over the file where the initial timeline was. However, a similar problem was mentioned under the Known bugs section of the release notes of iteration 3.
> **Response:**
> Addressed with issue [#112](https://github.com/krlkngro/interactive-timeline/issues/112).
### Design
* All in all the program is designed to be easy to use and all the actions seem clear.
* Adding some styling to the default style could make the program visually look nicer.
> **Response:**
> This was not addressed because of time issues. 
* The timeline.html document created as a result could have a stronger emphasis on the style, maybe add some shadows, borders, background.
> **Response:**
> Addressed with already existing issue [#116](https://github.com/krlkngro/interactive-timeline/issues/116). The client wanted a timeline with very simple style since timeline itself will likely have photos/videos and the timeline will be added to a webpage.
* The styling of the close button of the closer view of a timeline item (opened when pressing Read more ...) is a bit weak at the moment.
> **Response:**
> Not addressed, we like the simplicity of the close button.
* When resizing the program window, on some buttons the entire text does not stay visible. For example, Muuda and Kustuta on the Events tab. Since the text on those buttons is very short, the buttons could have a minimal with.
> **Response:**
> Addressed with issue [#124](https://github.com/krlkngro/interactive-timeline/issues/124).
* The placing of the button 'Salvesta' on the Settings tab could be better, right now there is a big gap between the button and the rest of the content. Also, the button should not disappear from view when making the window smaller.
> **Response:**
> Addressed with issue [#124](https://github.com/krlkngro/interactive-timeline/issues/124).
* Most of the language used in the user interface is Estonian, but there are a couple of things in English. For example: file, 'Read more ...' (in the preview tab).
> **Response:**
> Addressed with issue [#125](https://github.com/krlkngro/interactive-timeline/issues/125).
* Capitalization of the names of the options and tabs is inconsistent. For example: file and eelvaade vs Sätted and Sündmused.
> **Response:**
> Addressed with issue [#126](https://github.com/krlkngro/interactive-timeline/issues/126).