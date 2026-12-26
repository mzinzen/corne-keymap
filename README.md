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
- Colemak-DH as the alpha key layout. This keeps the fingers on the home row far more than QWERTY in English (Colemak-DH: ~68% vs QWERTY: ~37% upper). More modern layouts exist (e.g., [Gallium](https://github.com/GalileoBlues/Gallium/), [Graphite](https://github.com/rdavison/graphite-layout)) with better overall statistics, so this is subject to change.
- Avoiding far reaches by using only using the keys directly above and below the home row, and the additional 3 inner keys for the index fingers. To make this work:
	- HRMs (home row mods) are implemented in the Win-Alt-Ctrl-Shift configuration on the left and mirrored in the right such that the strongest finger, the index, is the most frequent used for Shift. All modifiers are used for cross-hand chords when possible.
	- Cross-hand layers only, inspired by [Miryoku](https://github.com/manna-harbour/miryoku/).
	- Keys traditionally on the outer rows, namely Esc, Tab, Enter, Backspace, and Delete are placed on the thumb keys.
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


### Alpha layer
![Alpha layer](keyboard-layers/alpha-layer.png)

### Number layer
![Number layer](keyboard-layers/number-layer.png)

### Symbol layer
![Symbols layer](keyboard-layers/symbols-layer.png)

### Function layer
![Function layer](keyboard-layers/function-layer.png)

### Text editing layer
![Text editing layer](keyboard-layers/text-layer.png)

### Navigation layer
![Navigation layer](keyboard-layers/navigation-layer.png)


> Note: The mouse layer alluded to by the leftmost thumb key is a work in progress.
# Useful resources 
- [Miryoku](https://github.com/manna-harbour/miryoku/)
- Pascal Getreuer's [blog](https://getreuer.info/)
- Credit to [ijprest](https://github.com/ijprest/keyboard-layout-editor?tab=License-1-ov-file)'s keymap visualisation tool ([website](https://www.keyboard-layout-editor.com/)) for the keymap images