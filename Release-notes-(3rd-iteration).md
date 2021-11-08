# UT Timeline Creator

**Version:** iteration-3 (21.11.101)

**Date:** 8th November 2021

## New Features
    1. Add picture to event
        a. 'Sündmused' tab ('Events' tab) > Lisa uus sündmus ('Add new event') >
            > Click 'Insert Image' button > Choose picture file from computer
    
    2. Edit picture size (has known bugs)
        a. 'Sündmused' tab ('Events' tab) > Lisa uus sündmus ('Add new event') >
            > Click 'Picture' button > Choose picture file from computer > 
            > Click on picture > There should be a blue dot that can be moved
    
    3. Confirmation when deleting existing event on editor tab
        a. 'Sündmused' tab ('Events' tab) > Choose existing event > 'Kustuta' ('Delete) button 
           > Confirm deletion message appears > 'Kustuta' ('Delete') or 'Katkesta' ('Cancel')

    4. Confirmation when closing program
        a. 'Alusta uut ajajoont' ('Start new timeline') or 'Ava salvestatud ajajoon' ('Open saved timeline') 
            > Close program > Confirmation message appears > 'Salvesta ja jätka' ('Save and continue'),
           'Jätka' ('Continue') or 'Katkesta' ('Cancel')

    5. Update preview automatically
        a. Open preview window > Saving, editing, deleting an event and saving settings will 
           update preview window

    6. Open saved timeline
        a. 'Ava salvestatud ajajoon' ('Open saved timeline') > Choose data.js file from folder that
           contains all other necessary files (timeline.html, timelineGenerator.js, style.css)

    7. 'See More' button on timeline preview
        a. When event cell has too much information the 'See More' button will display the full cell
           content in a modal

## Known bugs
    1. Sometimes picture sizing button doesn't appear (most of the time it can be found when fullscreening the 
       program and looking at the right side of the picture)
    2. On occasion the 'Insert Image' button doesn't appear
    3. Currenty we see the 'See more' button on every event cell > We should only show it when cell content
       is overflowing
    4. When opening a timeline from a different directory than result directory, saving it and then start a
       new timeline without closing the program > We will overwrite that previous timeline instead of saving 
       the new timeline to result folder
    5. After saving the timeline, we will still ask confirmation to close program > We should only ask confirmation 
       when changes have not been saved

## How to execute the program
   1. Download _interactive-timeline-21.11.101.exe_ file from [HERE](https://github.com/krlkngro/interactive-timeline/releases/tag/iteration-3) (Under 'Assets')
   2. Install application
   3. Locate created _interactive-timeline_ folder (location was chosen during installation)
   4. Execute the program by clicking on _interactive-timeline.exe_ file (might need to be Run as Administrator)
    