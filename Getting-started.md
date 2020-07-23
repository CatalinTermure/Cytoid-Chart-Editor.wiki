When you first open the app you will be greeted by the main screen. This is where the chart editing will happen.

# UI Overview
https://imgur.com/6PYNCBp

### The play area
In the center of the screen, as a grid, you will see the play area. ALL of the notes will be snapped to the intersections of the grid lines to assure proper timing. If you find yourself needing to place notes outside the grid, you probably have the wrong BPM.

### The beat divisor slider
In the top right corner we have the beat divisor slider. This controls the amount of horizontal lines, which will always be 1 above the value of the divisor slider. i.e. if the divisor slider is at 1/8(the default), there will be 9 horizontal lines.

### Adding and moving notes
On either side of the play area, you will find 8 buttons that let you add or move notes. Their functionality is as follows, from top to bottom and left to right:
* Adding Click notes.
* Adding Hold notes. The default hold time will be equal to the page size divided by the beat divisor.
* Adding Long hold notes. The default hold time will be equal to the page size divided by the beat divisor.
* Adding Drag head notes or Drag childs, if there is already a Drag note or child selected, it will create a child that links to the highlighted note. Drag childs cannot be added before their parents.
* Adding CDrag head notes or CDrag childs, if there is already a CDrag note or child selected, it will create a child that links to the highlighted note. CDrag childs cannot be added before their parents.
* Adding Flick notes.
* Moving notes. While this is selected, you can move notes by dragging them. If you drag them on the left or right of the screen, outside the play field, they will be deleted.
* Adding scanline/BPM notes. These notes are used to change the tempo(BPM) of the chart to match the song. Simply add this and fill in the second row with the BPM of the song. The first row is for the music offset, this only works on the first scanline note of the song and sets the music_offset property of the chart to the specified value. By default, every chart starts with a scanline of 120bpm.

### Navigation buttons
On the top left, there are 3 buttons for navigating between screen in the editor. Their functionality is as follows, from left to right:
* Navigating to the Chart Select screen. This will allow you to select existing levels and charts, while also allowing you to create levels from music files and create charts to existing levels. More on this in its specific wiki page.
* Navigating to the Level Options screen. This will allow you to edit most level properties from the level.json. Notably missing are the background and music preview properties, as they are defaulted to "background.jpg" and "preview.mp3", respectively. It is encouraged that you change these values to suit your level accordingly. Also, from here you can navigate to the Chart Options screen, which will allow you to edit the name, type and difficulty of the chart.
* Navigating to the Editor Settings screen. This allows you to edit the hitsound volume, which will be saved even upon exiting the editor.

On top of this, in the top center of the screen there is the Save Chart button, which will save your progress to the chart file.

### The bottom bar
On the bottom bar there are 4 UI elements, whose functions are as follows, from left to right:
* The left button. Turns to the previous page.
* The right button. Turns to the next page.
* The timeline. Allows quick navigation to a certain part of the song, snapped to the start of a page.
* The play/pause button. If the chart is not playing, it will schedule the playing after 0.5 seconds from pressing the button. This is done to ensure timing is proper when playing the chart. If the chart is playing, pressing the button will pause it.
