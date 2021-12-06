# UT Timeline Creator

**Version:** iteration-4 (21.12.174)

**Date:** 6th December 2021

## New Features
    1. Add picture to event by url
        a. 'Sündmused' tab ('Events' tab) > Lisa uus sündmus ('Add new event') >
            > Click 'Insert image' button > Click 'Lisa lingiga' ('Add by link') >
            > Insert image url > Click 'OK' button
    
    2. Add Youtube videos
        a. Sündmused' tab ('Events' tab) > Lisa uus sündmus ('Add new event') >
            > Click 'Insert video' button > Insert Youtube video embed code > Click 'OK' button
    
    3. Drag and drop event ordering
        a. 'Sündmused' tab ('Events' tab) > Choose existing event > Click and hold > Drag to chosen place >
            > Drop > Event order changed

    4. Pack and unpack events on timeline
        a.  Choose wheter events are packed/unpacked on timeline ('Sündmused kokku pakitud')
            on settings tab ('Sätted' tab) when first opening timeline
        b.  'Eelvaade' ('Preview') > 'Kuva eelvaade' ('Display preview') > Every event has a button to
            pack/unpack event
        c. 'Eelvaade' ('Preview') > 'Kuva eelvaade' ('Display preview') > There is a button that 
            packs/unpacks all events

    5. Choose between line, dot or text for event label
        a. Settings tab ('Sätted' tab) > Choose event label type on timeline 
       ('Sündmuse märgis ajajoonel') > 'Joon' ('Line'), 'Tekst' ('Text')  or 'Punkt' ('Dot')

    6. Allow user to change 'Read more' wording
        a. Settings tab ('Sätted' tab) > 'Loe rohkem' ('Read more') text field

    7. Choose timeline destination folder when saving
        a. 'File' > 'Salvesta uude kausta' ('Save timeline in a new folder') > Choose destination folder > 
            Save

## Fixed bugs
    1. Picture sizing during event creation.
    2. Show 'Read more' button only when cell content is overflowing.
    3. Opening existing timeline will also update settings.
    4. Saving won't overwrite existing timeline file when correct destination is chosen.

## Known bugs
    1. When the cursor is left for the first character of the text as shown in the image below, when pushing 
       the left arrow, the tab switches to Settings (Sätted) (can switch back to event editor with right arrow 
       key). This small bug cannot be easily fixed without disabling arrow keys inside editor.
    2. On very rare occasion the 'Insert Image' button doesn't appear.
    3. Sometimes image sizing button appears in wrong places. Should appear in the bottom left corner, usually 
       appears on the left side, but not at the corner.
    4. On very rare occasion the editor control replacements fail (Removed buttons stay, added buttons don't 
       appear).


## How to execute the program
   1. Download _interactive-timeline-21.12.174.exe_ file from [HERE](https://github.com/krlkngro/interactive-timeline/releases/tag/iteration-4) (Under 'Assets')
   2. Install application
   3. Locate created _interactive-timeline_ folder (location was chosen during installation)
   4. Execute the program by clicking on _interactive-timeline.exe_ file (might need to be Run as Administrator)
    