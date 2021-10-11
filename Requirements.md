# Functional 
## Timeline content 
#### **FR-1:** As a creator, I want to add cells, so the timeline is divided into events. [Issue #19](https://github.com/krlkngro/interactive-timeline/issues/19) [Issue #45](https://github.com/krlkngro/interactive-timeline/issues/45)
  *  In the timeline editor there exists an "Add" button that adds a new cell. (Design, text and position of this button is not determined)
  *  A cell editor and a save button appear once the user clicked "Add" button.
  *  In the opened cell editor the user can insert content as a text.
  *  The save button saves cell editor content.
  *  Content of empty cell editor would not be saved even after clicking save button.
  *  Added cell is visible in a list of cells.
  *  Added cell is visible in a preview.
  *  After saving cell, the editor and save button disappear.
 
#### **FR-2:** As a creator, I want to add text into cells, so visitors could read new information. [Issue #20](https://github.com/krlkngro/interactive-timeline/issues/20)
  *  In a cell editor user can write a text.
  *  Saved text in the cell is visible in a preview.

#### **FR-3:** As a creator I want to format text, so the texts would not be boring and plain. [Issue #26](https://github.com/krlkngro/interactive-timeline/issues/26)
  *  There is a bar with text customization buttons in a cell editor.
  *  Saved formatted text is visible in a preview. 

#### **FR-4:** As a creator, I want to add pictures into cells, so I can add more illustrative content. [Issue #21](https://github.com/krlkngro/interactive-timeline/issues/21) 
  *  There is a button for adding pictures in a cell editor. [Issue #66](https://github.com/krlkngro/interactive-timeline/issues/66) 
  *  A window opens once the user clicked the button.
  *  There is a "Select picture" button.
  *  There is a textfield for entering a title of the picture. [Issue #67](https://github.com/krlkngro/interactive-timeline/issues/67)
  *  There is a "Save" button for inserting picture in the cell editor.
  *  A file manager opens once the user clicked "Select picture" button.
  *  The user can choose the picture he/she needs.
  *  After saving added picture is visible in a preview.


#### **FR-5:** As a creator, I want to add videos into cells, so I can add more illustrative content. [Issue #27](https://github.com/krlkngro/interactive-timeline/issues/27)
  *  There is a button for adding videos in a cell editor. [Issue #73](https://github.com/krlkngro/interactive-timeline/issues/73)
  *  A window opens once the user clicked the button.
  *  There is a "Select video" button.
  *  A file manager opens once the user clicked "Select video" button.
  *  There is a textfield for entering a title of the picture.
  *  There is a "Save" button for inserting picture in the cell editor.
  *  The user can choose the video he/she needs.
  *  After saving added video is playable in a preview.

  
## Editing timeline structure  
#### **FR-6:** As a creator, I want to see a preview of the timeline, so I can see how the result would look like. [Issue #22](https://github.com/krlkngro/interactive-timeline/issues/22) [Issue #23](https://github.com/krlkngro/interactive-timeline/issues/23) [Issue #43](https://github.com/krlkngro/interactive-timeline/issues/43) [Issue #47](https://github.com/krlkngro/interactive-timeline/issues/47) [Issue #50](https://github.com/krlkngro/interactive-timeline/issues/53)
  *  There is a window next to the timeline editor with a preview. [Issue #56](https://github.com/krlkngro/interactive-timeline/issues/56)
  *  The preview window can be closed.
  *  There exists a button to open the preview window on timeline editor. [Issue #46](https://github.com/krlkngro/interactive-timeline/issues/46)
  *  The preview updates always after editing, adding or removing a cell or rearranging cells. [Issue #68](https://github.com/krlkngro/interactive-timeline/issues/68)
  *  The videos are playable.
  *  The cells are packable and unpackable. [Issue #69](https://github.com/krlkngro/interactive-timeline/issues/69) [Issue #70](https://github.com/krlkngro/interactive-timeline/issues/70)
  *  "See more" in a cell is clickable and once clicked will expand the cell content. [Issue #71](https://github.com/krlkngro/interactive-timeline/issues/71)
  
#### **FR-7:** As a creator, I want to edit already saved cells, so I can correct misspelled words. [Issue #28](https://github.com/krlkngro/interactive-timeline/issues/28) [Issue #48](https://github.com/krlkngro/interactive-timeline/issues/48)
  *  There is a edit button next to each cell that opens a cell editor.
  *  In the opened cell editor an user can edit content.
  *  Saved changes are visible in a preview.

#### **FR-8:** As a creator, I want to delete already saved, so I can get rid of unwanted content. [Issue #29](https://github.com/krlkngro/interactive-timeline/issues/29) [Issue #50](https://github.com/krlkngro/interactive-timeline/issues/50)
  *  There is a delete button next to each cell.
  *  Clicking on the button asks for confirmation. [Issue #84](https://github.com/krlkngro/interactive-timeline/issues/84)
  *  Deleted cell disappears from a list of cells.
  *  Deleted cell disappears from a preview.

#### **FR-9:** As a creator, I want to have the opportunity to rearrange some cells, so I do not have to insert them from the start in the sequence I would like to see them. [Issue #33](https://github.com/krlkngro/interactive-timeline/issues/33) [Issue #76](https://github.com/krlkngro/interactive-timeline/issues/76) [Issue #77](https://github.com/krlkngro/interactive-timeline/issues/77) [Issue 81](https://github.com/krlkngro/interactive-timeline/issues/81)
  *  There is an order number field in cell editor.
  *  Creating/editing event will insert new event in correct place.
  *  Existing events on event editor are draggable.
  *  Dragging and dropping an event will change the order of events.
  *  The changes of rearranging cells are visible in a preview.
  
## Working with saved timeline
#### **FR-10:** As a creator, I want to save the created timeline in a file, so I can use the timeline in my webpage. [Issue #24](https://github.com/krlkngro/interactive-timeline/issues/24) [Issue #78](https://github.com/krlkngro/interactive-timeline/issues/78)
  *  There is a "Save" button for saving current timeline in the program toolbar.
  *  A file manager opens once a user clicked "Save" button.
  *  In the file manager the user can choose where to save timeline. [Issue #85](https://github.com/krlkngro/interactive-timeline/issues/85)
  *  After saving timeline related files appear in a given folder. 
  *  A notification windows opens after the timeline was successfully saved. [Issue #86](https://github.com/krlkngro/interactive-timeline/issues/86)

#### **FR-11:** As a creator, I want to open the saved timeline, so I can edit it. [Issue #25](https://github.com/krlkngro/interactive-timeline/issues/25) [Issue #72](https://github.com/krlkngro/interactive-timeline/issues/72)
  *  There is a "Open" button for open files in the program toolbar.
  *  A file manager opens once a user clicked "Open" button. [Issue #87](https://github.com/krlkngro/interactive-timeline/issues/87)
  *  The user choose a saved timeline location.
  *  Opened timeline is visible in a preview.
  *  Opened time is editable in the program.

#### **FR-12:** As a creator, I want the program to ask me if I really want to quit without saving timeline, so I could avoid a situation where I unintentionally lose all my progress. [Issue #30](https://github.com/krlkngro/interactive-timeline/issues/30)
  *  There is a "X" button for closing the program.
  *  There is a confirmation dialog once a user clicked "X" button and timeline has unsaved changes. [Issue #74](https://github.com/krlkngro/interactive-timeline/issues/74)
  *  Opened dialog has "Quit" button. 
  *  Timeline last changes would not be saved if the user clicks "Quit" button.
  *  Opened dialog has "Cancel" button.
  *  The user returns to the program, if the user clicks "Cancel" button.
  *  There would not a confirmation dialog if timeline has not unsaved changes.
  
## Timeline appearance  
#### **FR-13:** As a visitor, I want to be able to open a picture, so I can watch it closer. [Issue #31](https://github.com/krlkngro/interactive-timeline/issues/31)
  *  There is a picture in a timeline cell.
  *  The picture is clickable.
  *  The picture opens in a small window, that overlays the timeline. [Issue #75](https://github.com/krlkngro/interactive-timeline/issues/75)
  *  There is "X" button for closing the small window.

#### **FR-14:** As a visitor, I want the videos to play correctly, so I can watch and pause it without problems. [Issue #32](https://github.com/krlkngro/interactive-timeline/issues/32)
  *  There is a video in a timeline cell.
  *  The video is clickable.
  *  The video opens in a small window, that overlays the timeline.
  *  The video starts playing once a user clicked "Play".
  *  There is "X" button for closing the small window.  

#### **FR-15:** As a visitor, I want a "see more" button for cells that have a lot of content (more than 75 words), so I would not have to scroll long texts and this would seem more compact. [Issue #34](https://github.com/krlkngro/interactive-timeline/issues/34)
  *  There is a clickable "see more" text at the end of cell text. [Issue #71](https://github.com/krlkngro/interactive-timeline/issues/71)
  *  The cell shows hidden content once a user clicked "see more".

#### **FR-16:** As a creator, I want to choose if there are dates or just lines shown on timeline at the places where new cells start, because sometimes the date is not important but only the sequence. [Issue #35](https://github.com/krlkngro/interactive-timeline/issues/35) [Issue #40](https://github.com/krlkngro/interactive-timeline/issues/41)
  *  There is an option in settings.
  *  A user can choose on the toggle button "Show years" or "Show lines".
  *  The user choice is visible in a preview. 
  
## Packing cells
#### **FR-17:** As a visitor, I want to be able pack-unpack all cells with one click, so I do not have to do it one-by-one. [Issue #36](https://github.com/krlkngro/interactive-timeline/issues/36)
  *  There is a button for packing-unpacking all cells with text "Pack/unpack all". [Issue #70](https://github.com/krlkngro/interactive-timeline/issues/70)
  *  Once a user clicked the button all cells pack, if at least one cell is unpacked.
  *  Once the user clicked the button all cells unpack, if all cells are packed.

#### **FR-18:** As a visitor, I want to be able pack-unpack a cell, so after reading I could mark it to myself that this one is read. [Issue #37](https://github.com/krlkngro/interactive-timeline/issues/37) [Issue #69](https://github.com/krlkngro/interactive-timeline/issues/69)
  *  There is a "Pack/Unpack" button next to each cell.
  *  Once the user clicked the button the cell packs, if it was unpacked.
  *  Once the user clicked the button the cell unpacks, if it was packed.

#### **FR-19:** As a creator, I want to decide if a whole timeline is packed or unpacked by default, so the timeline could better match with a situation. [Issue #38](https://github.com/krlkngro/interactive-timeline/issues/38) [Issue #40](https://github.com/krlkngro/interactive-timeline/issues/41)
  *  There is a toggle button with choices "Pack" and "Unpack" all cells by default in settings.
  *  The user choice is visible in a preview.
  
# Non-functional
#### **NFR-1:**  As an employee of UT, I want the timeline appearance to follow UT style requirements, so the timeline would fit the overall picture. 
#### **NFR-2:**  As an administrator of the university homepages, I want a saved timeline to be able to nest into a web page in 10 minutes, so the timeline implementation would not take long.
#### **NFR-3:**  As a timeline creator, I want the editor program to open in 5 sec or less at least 9 times out of 10, so I don't have to wait a long time to start creating a timeline.
#### **NFR-4:**  As a timeline creator, I want the changes in preview after saving a cell or rearranging cells to be displayed in 3 seconds or less at least 8 times out of 10, so I can quickly see what my changes look like.
#### **NFR-5:**  As a timeline creator, I want the timeline saving to take 3 seconds or less from clicking the "Save" button to receiving notification about successful saving at least 7 times out of 10, so I can faster implement the timeline into a webpage.
#### **NFR-6:**  As a viewer of the timeline, I want cells to pack-unpack themselves in 1 sec or less at least 8 times out of 10, so that I would not have to wait long to see the information that I want.
#### **NFR-7:**  At least 3 creators(that see the software for first time) out of 4 are able to make a simple timeline. This would be a sign, that almost everybody is capable to learn this program fast.
#### **NFR-8:**  As a viewer of the timeline, I want to be able to see at least 4 cells at the same time on a web page if cells are not opened by “see more” and are not packed, so that I can see an optimal amount of new information.
#### **NFR-9:**  As a timeline creator, I want the program to open a saved timeline and show a preview of that in 5 sec or less at least 7 times out of 10, so it would not take too much time to make a small change if needed. Testing would include different sizes of timelines.
#### **Architectural choices** (They may change over time)
  *  Java for for the application
  *  JavaFX for GUI
  *  HTML/Javascript/JQuery for displaying timeline.
