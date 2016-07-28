1. Search word under cursor

`* search forward`

`# search backward`

2. Insert mode text completion


`<c-n> Complete current word with forward search`

`<c-p> Complete current word with backward search`

3. The . key

`. repeat last change`

4. The % key

% key to jump to a matching opening or closing parenthesis, square bracket or a curly brace

5. Indent using == and =

To indent the current line issue == in normal mode. Use Shift-V to go into visual mode, select a couple of lines and do = to indent them.

6. Undo and redo

You can use u to undo the last change. CTRL-R redoes a change that has been undone. U returns the current line to its original state.
You can use g- or g+ to go between text-states. To go to a text state 1 minute earlier, you can use:

`:eariler 1m`

7. Turn off auto-indent when pasting text

`:set pastetoggle=<F3>`

Now you can use <F3> to toggle between paste mode (and no paste mode).

8. Macros

To start recording, press qa in the normal mode, this will save your recording in the a register. Now do your actions. After you are done, stop recording by issuing q in normal mode.
To replay your recording issue @a in normal mode.
