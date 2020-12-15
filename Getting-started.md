When you first open the app you will be greeted by the main screen. This is where the chart editing will happen.
Head over to the [Chart Select screen](https://github.com/CatalinTermure/Cytoid-Chart-Editor/wiki/The-Chart-Select-screen) to load a chart.

# UI Overview
![Main Screen](https://i.imgur.com/FZ13CRu.png)

### The play area
In the center of the screen, as a grid, you will see the play area. ALL of the notes will be snapped to the intersections of the grid lines to assure proper timing. If you find yourself needing to place notes outside the grid, you probably have the wrong BPM.

### The beat divisor slider
In the top right corner we have the beat divisor slider. This controls the amount of horizontal lines, which will always be 1 above the value of the divisor slider. i.e. if the divisor slider is at 1/8(the default), there will be 9 horizontal lines. By pressing the divisor number, you can input any divisor up to 64.

### Adding and moving notes
On either side of the play area, you will find 5 buttons along with a scroll view that let you add, move notes or change other options. Their functionality is as follows, from top to bottom and left to right:
* Adding Click notes.
* Adding Hold notes. The default hold time will be equal to the page size divided by the beat divisor. This button cycles between Hold notes and Long Hold notes.
* Adding Drag notes, if there is already a Drag note or child selected, it will create a child that links to the highlighted note. Drag childs cannot be added before their parents. This button cycles between Drag Notes and Click Drag Notes
* Adding Flick notes.
* Adding scanline/BPM notes. These notes are used to change the tempo(BPM) of the chart to match the song. Simply add this and fill in the second row with the BPM of the song. The first row is for the music offset, this only works on the first scanline note of the song and sets the music_offset property of the chart to the specified value. By default, every chart starts with a scanline of 120bpm.
* Moving notes. While this is selected, you can move notes by dragging them. If you drag them on the left or right of the screen, outside the play field, they will be deleted.
* The other options scroll view, which includes:
  * Changing the offset of the editor. This does not affect music_offset. If the notes are ahead of the music, increase the offset and vice-versa.
  * Changing playback speed. There are 3 valid playback speeds you can cycle through: 50%, 75%, 100%. This does not affect the final chart, it's sole purpose is to be able to listen more closely to the rhythm.
  * Sweep toggle. This changes the scanline direction of the page, clicking on Up/Down toggles it to the other direction.
  * Copying, pasting and mirroring patterns by selecting the notes to be copied/mirrored. Mirroring mirrors the x position of the selected notes with respect to the center of the chart.
  * Dragify selection button. This transforms a selection of notes into a drag chain. If all the notes are already drags, they will be transformed into c-drags, along with all of the remaining drag notes in the chain. If all the notes are c-drags, they will be transformed into click notes.

### Navigation buttons
On the top left, there are 3 buttons for navigating between screen in the editor. Their functionality is as follows, from left to right:
* Navigating to the Chart Select screen. This will allow you to select existing levels and charts, while also allowing you to create levels from music files and create charts to existing levels. More on this in its specific wiki page.
* Navigating to the Level Options screen. This will allow you to edit most level properties of the the level.json. Also, from here you can navigate to the Chart Options screen, which will allow you to edit the name, type, difficulty and file name(the name of the actual chart file when saving, this should be unique in your level) of the chart.
* Navigating to the Editor Settings screen. This allows you to edit the hitsound volume, the amount of vertical grid bars the play area snaps to, the size of the notes(editor only, does not change the actual size parameter of charts/notes), if you want a more precise offset calibration(in increments of 1ms rather than 5), if you want hitsounds to play on the end of hold and if you want to show notes that are approaching while the chart is not playing, which will all be saved even upon exiting the editor.

On top of this, in the top center of the screen there is the Save Chart button, which will save your progress to the chart file.

### The bottom bar
On the bottom bar there are 4 UI elements, whose functions are as follows, from left to right:
* The left button. Turns to the previous page.
* The right button. Turns to the next page.
* The timeline. Allows quick navigation to a certain part of the song, snapped to the start of a page.
* The play/pause button. If the chart is not playing, it will schedule the playing after 0.5 seconds from pressing the button. This is done to ensure timing is proper when playing the chart. If the chart is playing, pressing the button will pause it.
