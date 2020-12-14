To create customs hotkey, navigate to the LocalLow application data folder(by doing %appdata%, going up a level in the directory tree, then you should see LocalLow folder), then navigate to the folder "Chovvy", then "Cytoid Editor" and create a file named "Hotkeys.txt". In it, there should be overrides in the format: `HotkeyName:Button1+Button2`, one hotkey per line, this means that the hotkey with the name `HotkeyName` will get triggered when `Button2` gets pressed while `Button1` is pressed(`Button1` can be `None`).

Refer to this page(the Properties section) for the button names: https://docs.unity3d.com/ScriptReference/KeyCode.html

List of all hotkey names and their default bindings:
```
Copy:LeftControl+C
Paste:LeftControl+V
SelectAll:LeftControl+A
Mirror:LeftControl+M
NudgeLeft:None+A
NudgeRight:None+D
NudgeUp:None+W
NudgeDown:None+S
MoveTool:None+Z
LockY:None+X
ClickNote:None+Alpha1
HoldNote:None+Alpha2
LongHoldNote:None+Alpha3
DragNote:None+Alpha4
CDragNote:None+Alpha5
FlickNote:None+Alpha6
ScanlineNote:None+Alpha7
ClickNoteTransform:LeftControl+Alpha1
HoldNoteTransform:LeftControl+Alpha2
LongHoldNoteTransform:LeftControl+Alpha3
DragNoteTransform:LeftControl+D
CDragNoteTransform:LeftControl+Alpha5
FlickNoteTransform:LeftControl+Alpha6
NextPage:None+RightArrow
PreviousPage:None+LeftArrow
IncreaseHoldTime:None+UpArrow
DecreaseHoldTime:None+DownArrow
BackToStart:None+F
PlayPause:None+Space
Save:LeftControl+S
Delete:None+Delete
Flip:LeftControl+F
IncreasePlaybackSpeed:None+Equals
DecreasePlaybackSpeed:None+Minus
```