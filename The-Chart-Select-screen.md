# Selecting charts

![File Select Screen](https://i.imgur.com/YrTKcQf.png)

### The Editor folder
By default, the editor folder will be in your device's appdata folder, it's up to you to navigate to whichever folder you want to use for the editor and once you do, press the "Set current folder as editor folder" button, this will save it as the default even upon exiting the app.

### Loading and creating levels
Once you press the "Set current folder as editor folder" button, all the music files and level.json files in the current folder and any of the folders directly inside the current folder will be displayed in the levels section. Here, there are 2 types of items: music files and level files. You can search for them using the search input field at the top right.

If you want to create a level from an already existing music file, press on the item with a music icon on the left and it will create the level in memory, **it will not create the level file unless you edit the level options**. **MAKE SURE THE MUSIC FILE DOES NOT HAVE SPECIAL CHARACTERS(ONLY LETTERS AND NUMBERS)!**

Officially supported music file formats are: .mp3(not supported on PC), .ogg and .wav.

If you want to edit an already existing level, click on the item with no icon on the left that shows the id of the level.

### Unpacking .cytoidlevel files
Any .cytoidlevel file will appear in the level list, clicking on it will unpack it to a directory that has the same name as it and is on the same level as it. For example, let's say you have a file "charter.songname.cytoidlevel", it will extract the level in a folder called "charter.songname".

### Loading and creating charts
After selecting a level, all the charts of the level will be loaded in the charts section, including an option to create a new chart, simply select whichever you wish and press OK. This will take some time(~2-5 seconds depending on the music file length) as the music is loaded and decompressed into memory.

Also, whenever you create a chart, it's name will always be initialized with PLACEHOLDER.json, please change the name manually from a file manager and edit it in the level.json, this will be implemented in-app later.
