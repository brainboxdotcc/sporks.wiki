### Ctrl-A (PC), Cmd-A (Mac)
Select the whole content of the editor.
### Esc
When multiple selections are present, this deselects all but the primary selection.
### Ctrl-K (Mac)
Emacs-style line killing. Deletes the part of the line after the cursor. If that consists only of whitespace, the newline at the end of the line is also deleted.
### Ctrl-D (PC), Cmd-D (Mac)
Deletes the whole line under the cursor, including newline at the end.
### Cmd-Backspace (Mac)
Delete the part of the line from the left side of the visual line the cursor is on to the cursor.
### Cmd-Delete (Mac)
Delete the part of the line from the cursor to the right side of the visual line the cursor is on.
### Ctrl-Z (PC), Cmd-Z (Mac)
Undo the last change. Note that, because browsers still don't make it possible for scripts to react to or customize the context menu, selecting undo (or redo) from the context menu in a CodeMirror instance does not work.
### Ctrl-Y (PC), Shift-Cmd-Z (Mac), Cmd-Y (Mac)
Redo the last undone change.
### Ctrl-U (PC), Cmd-U (Mac)
Undo the last change to the selection, or if there are no selection-only changes at the top of the history, undo the last change.
### Alt-U (PC), Shift-Cmd-U (Mac)
Redo the last change to the selection, or the last text change if no selection changes remain.
### Ctrl-Home (PC), Cmd-Up (Mac), Cmd-Home (Mac)
Move the cursor to the start of the document.
### Ctrl-End (PC), Cmd-End (Mac), Cmd-Down (Mac)
Move the cursor to the end of the document.
### Alt-Left (PC), Ctrl-A (Mac)
Move the cursor to the start of the line.
### Home
Move to the start of the text on the line, or if we are already there, to the actual start of the line (including whitespace).
### Alt-Right (PC), Ctrl-E (Mac)
Move the cursor to the end of the line.
### Cmd-Right (Mac)
Move the cursor to the right side of the visual line it is on.
### Cmd-Left (Mac)
Move the cursor to the left side of the visual line it is on. If this line is wrapped, that may not be the start of the line.
### Up, Ctrl-P (Mac)
Move the cursor up one line.
### Down, Ctrl-N (Mac)
Move down one line.
### PageUp, Shift-Ctrl-V (Mac)
Move the cursor up one screen, and scroll up by the same distance.
### PageDown, Ctrl-V (Mac)
Move the cursor down one screen, and scroll down by the same distance.
### Left, Ctrl-B (Mac)
Move the cursor one character left, going to the previous line when hitting the start of line.
### Right, Ctrl-F (Mac)
Move the cursor one character right, going to the next line when hitting the end of line.
### Alt-B (Mac)
Move the cursor to the start of the previous word.
### Alt-F (Mac)
Move the cursor to the end of the next word.
### Ctrl-Left (PC), Alt-Left (Mac)
Move to the left of the group before the cursor. A group is a stretch of word characters, a stretch of punctuation characters, a newline, or a stretch of more than one whitespace character.
### Ctrl-Right (PC), Alt-Right (Mac)
Move to the right of the group after the cursor (see above).
### Shift-Backspace, Ctrl-H (Mac)
Delete the character before the cursor.
### Delete, Ctrl-D (Mac)
Delete the character after the cursor.
### Alt-Backspace (Mac)
Delete up to the start of the word before the cursor.
### Alt-D (Mac)
Delete up to the end of the word after the cursor.
### Ctrl-Backspace (PC), Alt-Backspace (Mac)
Delete to the left of the group before the cursor.
### Ctrl-Delete (PC), Ctrl-Alt-Backspace (Mac), Alt-Delete (Mac)
Delete to the start of the group after the cursor.
### Shift-Tab
Auto-indent the current line or selection.
### Ctrl-] (PC), Cmd-] (Mac)
Indent the current line or selection by one indent unit.
### Ctrl-[ (PC), Cmd-[ (Mac)
Dedent the current line or selection by one indent unit.
### Tab
Insert a tab character at the cursor.
### Ctrl-T (Mac)
Swap the characters before and after the cursor.
### Enter
Insert a newline and auto-indent the new line.
### Insert
Switch between overwite and insert mode.
### Ctrl-F (PC), Cmd-F (Mac)
Find
### Ctrl-G (PC), Cmd-G (Mac)
Find next
### Shift-Ctrl-G (PC), Shift-Cmd-G (Mac)
Find previous
### Shift-Ctrl-F (PC), Cmd-Alt-F (Mac)
Replace
### Shift-Ctrl-R (PC), Shift-Cmd-Alt-F (Mac)
Replace all