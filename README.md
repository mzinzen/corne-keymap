# QMK Corne layout
Keyboard layout for the 36 key Corne v4.1. 

The Corne (aka [CRKBD](https://github.com/foostan/crkbd)) is a split keyboard featuring 3x6 column-staggered columns, 3 thumb keys, and 2 additional keys on the innermost columns. Only 36 keys (3x5+3) are in use in this keymap.

### Hardware
The Corne keyboard comes in different configurations. Here is the specific hardware I am using:
- Wired (USB-C) choc v2 Corne v4.1 Keyboard from [Keebart](https://www.keebart.com/) 
- [MagLift tenting kit](https://www.keebart.com/products/maglift) tented at approximately 50°
- Kaihl Purple Iris LP Silent Switches (30gf, 0.8mm pre-travel, 1.8mm total travel)
- [KLP Lamé](https://github.com/braindefender/KLP-Lame-Keycaps) saddled blank keycaps (injection-molded PBT)

# Considerations
Ergonomics and my specific use-cases drive this keyboard layout. In particular, the following were considered while developing the keymap.

### Ergonomics
- Colemak-DH as the alpha key layout. This keeps the fingers on the home row far more than QWERTY in English (Colemak-DH: ~68% vs QWERTY: ~37%). More modern layouts exist (e.g., [Gallium](https://github.com/GalileoBlues/Gallium/), [Graphite](https://github.com/rdavison/graphite-layout)) with better overall statistics, so this is subject to change.
- Avoiding far reaches by using only using the keys directly above and below the home row, and the additional 3 inner keys for the index fingers. To make this work:
	- HRMs (home row mods) are implemented in the Win-Alt-Ctrl-Shift configuration on the left and mirrored in the right such that the strongest finger, the index, is the most frequent used for Shift. All modifiers are used for cross-hand chords when possible.
	- Keys traditionally on the outer rows, namely Esc, Tab, Enter, Backspace, and Delete are placed on the thumb keys.
- Cross-hand layers only to avoid additional strain, inspired by [Miryoku](https://github.com/manna-harbour/miryoku/).
- To avoid frequent reaches for the mouse, there is a text editing layer and a browser/desktop navigation layer. 
### Use-cases
- Typing plain English
- Writing Python code: requires # () [] {} "" : , . _ 
- Writing Mathematica code: requires [] {} () , = : ; - > / +  
- Typesetting maths using LaTeX: requires # $ \ ^ _ % {} & | ~
- Text editing generally
- Navigating Windows desktop/Firefox browser

# Keymap
![All layers](keyboard-layers/all-layers.png)
Full keymap including all layers and hold-tap behaviour.

### Alpha layer
![Alpha layer](keyboard-layers/alpha-layer.png)
Colemak-DH is used for the alpha layer. Double tap the apostrophe to get quotation marks.

### Number layer
![Number layer](keyboard-layers/number-layer.png)
A numpad is placed on the left hand with some of the less commonly used symbols surrounding.

### Symbol layer
![Symbols layer](keyboard-layers/symbols-layer.png)
Symbols layer configured for Python, Mathematica, and LaTeX. Most text editors I use include auto-closure for brackets so the right brackets are combos with the left bracket and the middle left-hand thumb key.

This layer is placed on the right home thumb key as these are used more than numbers.

> [!NOTE] 
> I am not happy with the left-hand thumb keys with the brackets. I am currently experimenting with the right bracket on the left key to retain easy happy faces :), and Space on the middle key to avoid bracket mistypes when typing colon-space in quick succession. 

### Function layer
![Function layer](keyboard-layers/function-layer.png)
Function keys are placed in a numpad configuration accessed via the least ergonomic right thumb key as they are rarely used. There are also three additional F-keys to the left, and a Print Screen button to the right.

### Text editing layer
![Text editing layer](keyboard-layers/text-layer.png)
Text editing layer features navigation, including arrows on the home row, and home, end, and move to the left/right of a word on the bottom layer. The cut/copy/paste buttons are in easy reach of the home row, with undo and redo also included on the top row. The top left key is used to enter navigation of Obsidian file trees, and the bottom left is used for bold as B is in an awkward place in the Colemak-DH layer.

From left to right, the thumb cluster keys are used for right, left, and middle click. This is done via [Neverclick](https://www.neverclick.com/), which brings up hints on the screen that is then typed to click different elements.

### Navigation layer
![Navigation layer](keyboard-layers/navigation-layer.png)
The navigation layer is used for navigating the browser ([Firefox](https://www.firefox.com/en-GB/)) and the machine more generally (running Windows 10/11). 

The home row includes a key to switch to the most recently used window (which is used very frequently with 2 displays to switch to interacting with the other display's open window), new tab, reopen the most recently closed tab, and reload tab. There is also a key to close the tab. On the top row there is a key to minimise all windows (and reopen them), enter task view, move left and right through open tabs in a window, and new window. On the bottom row is a key to select the page link, zoom in/out, and move backwards and forwards through a tab's history.

The thumb keys, in left to right order, are a drag mouse key, double click, and grid based mouse movement, all also using Neverclick.

> [!NOTE] 
> The mouse layer alluded to by the leftmost thumb key is a work in progress.

# Combos
I have yet to experiment extensively with combos, but I have implemented a few so far:
| **Combo** | **Output** |
| -------- | -------- |  
| G + M     | CAPS_WORD |
| { + Space |  } |
| [ + Space | ] | 
| ( + Space | ) |
# Useful resources 
- [Miryoku](https://github.com/manna-harbour/miryoku/)
- Pascal Getreuer's [blog](https://getreuer.info/)
- Credit to [ijprest](https://github.com/ijprest/keyboard-layout-editor?tab=License-1-ov-file)'s [keymap visualisation tool](https://www.keyboard-layout-editor.com/) for the keymap images