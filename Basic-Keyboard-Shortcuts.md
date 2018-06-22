# Keyboard Shortcuts

Keyboard shortcuts are an essential part of my configuration. This makes it harder for beginners, but way faster for everyone else.

Please note that this list of shortcuts is by no means complete and is only meant for basic usage.

## i3 (Window Manager)

The Mod key is the Windows key per default but you can change it.

### Navigation

`Mod+n` to go to workspace number n.

`Mod+Shift+n` to go with active window to workspace number n.

`Mod+Arrow_Keys` to shift focus to window in any direction

`Mod+Shift+Arrow_Keys` to switch active window with window in any direction

### Resize Mode
`Mod+r` to enter resize mode.

Use `Arrow_Keys` to expand current window into any direction

### Power Mode
`Mod+Shift+e` to enter power mode.

`s` to shutdown your computer

`r` to restart your computer

`e` to exit your session (logout)

### Other

`Mod+d` to open app search

`Escape` or `Enter` to quit out of modes

`Mod+Shift+r` to reload i3 (also changes wallpaper)

## Neovim (Texteditor)

(`nvim` in a terminal to start it)

`i` to enter insert mode

`Escape` to quit insert mode

### Normal Mode

Note: Use a number before any command to use it multiple times
(e.g. `2w` to go forward two words)

Also, one can usually combine commands (e.g. `0y$` would also copy a line, `di[` would delete everything in selected [])

#### Navigation

##### In Line Navigation

`h` to go left one character

`j` to go down one character

`k` to go up one character

`l` to go right one character

Note: Alternatively to `hjkl` you can use the arrow keys for navigation

`0` to go to start of a line

`$` to go to end of a line

`w` to go forward a word

`b` to go backward a word

`e` to go to the end of a word

`fX` to search after character X in a line

##### Page Navigation

`H` to go to top of the screen

`M` to go to middle of the screen

`L` to go to bottom of the screen

`Ctrl+f` to go forward one page

`Ctrl+d` to go forward half a page

`Ctrl+b` to go backwards a page

`gg` to go to beginning of document

`Shift+g` to go to end of document

`XShift+g` to go to line X of document

##### Searching

`/X` to search after term X

`n` to go to next search result

#### Editing

`i` to go to insert mode

`Shift+a` to go to insert mode at end of line

`dd` to delete the current line

`dw` to delete a word

`rX` to replace a character  with the character X

`R` to enter replace mode

`cw` to change a word (delete it and go to insert mode)

`ciX` to change all text enclosed by X (usually parenthesis)

`v` to enter visual mode

`Shift+v` to enter visual line mode

`Ctrl+v` to enter visual block mode

##### Copying and Pasting

Note: All text you deleted gets automatically sent to your clipboard

`y` (yank) to copy a line

`yX` to copy X lines

`yw` to copy a word

`y$` to copy up to end of line

`p` to paste clipboard

## Termite (Terminal)

### Navigation

`Ctrl+e` to go to end of line

`Ctrl+a` to go to beginning of line

`Alt+f` to go forward a word

`Alt+b` to go back a word

### Other

`Ctrl+c` to cancel an active command

`Ctrl+d` to log out the current session

`Ctrl+l` to clear the screen

`Ctrl+r` to search through command history in reverse

`Ctrl+g` to cancel the search and continue typing