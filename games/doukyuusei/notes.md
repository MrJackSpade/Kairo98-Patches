# Doukyuusei (Elf)

> This patch's script is a **machine translation (AI/MTL)**, not a human translation. It will be retired if a human translation is released.

Source image: `Doukyuusei/Doukyuusei [FD] [Set 1]/Doukusei_A.fdi` (sha256 in `strings.json`).
Clearance: no PC-98 English release or announcement found on 2026-12-30 (`research/clearance.json`).

## Engine

Elf's **AI5** (`AI5.EXE`): the script is 290 `*.MES` files with text, bytecode with a dictionary of the file's most frequent characters; `pc98tl/ai5.py` documents it.  Every script tokenizes from its start to its end.

The floppies use Elf's own file system (ELFDOS, `pc98tl/elfdos.py`) and have no room for a longer script, so the patch lays the game out on a DOS hard-disk image the way its own hard-disk installer does: every disk's files in `NANPA/`, started by the base image's own `AUTOEXEC.BAT`.  The base image is the collection's `Doukyuusei/Doukyuusei [HD]/Doukyuusei.hdi` with its own game removed.

* Nothing in a script is an address, so the scripts are rebuilt with the English in place of the Japanese.
* English is written as the engine's half-width strings (06 ... 06), between commands that set the character width to one column and back to two; the program is not changed.
* Lines are wrapped between words to the text window the script set up (its own commands, or a subroutine it calls), and a new page (a key wait and a clear) starts before a line would run past the window's bottom.
* Menu items are drawn by the menu itself, which takes characters only: their English is written in full-width letters.

## Script

27098 strings: 1212 menu items, 21 labels, 25865 messages.

Translation and the content classification (♥) are done by the translation model; 0 of 27098 strings have English so far.

## Limits

* Messages (`m` ids): any length within the script's buffer (below); `\n` starts a new line.  `max_cells` is a line's room in its window (English letters); longer text wraps between words and pages.
* `{X0}` is the hero's name (the script's subroutine 0): keep it in the English.
* A script runs where it is loaded, at DS:0000 before the engine's variables at DS:E000h: a script with its English may take 57344 bytes.  Each English letter is one byte; a message takes up to twenty bytes more for the commands around it (two where messages follow one another), and a full-width character or a name call in it about twenty more.  A build whose script outgrows its buffer is refused and names the script and its strings.
* Menu items (`i` ids): `max_cells` is the Japanese item's width in cells; the English is written full-width, so it holds half as many letters.  Longer ones are cut and reported.
* Labels (`l` ids: text the script puts in a slot of its own, such as the name entry's buttons): one line, `max_cells` half-width letters; longer ones are cut and reported.

## Not handled

* Text drawn into the artwork (the title logo, pictures).
* The name entry's character grid stays Japanese: the entry picks characters by their place in it.
* `AI5.EXE`'s one message (put disk A in drive 1) and `INSTALL.EXE`'s: the hard-disk game shows neither.
* The default name `たくろう`, in the saved state `FLAG0`: the player can enter another.

## Test status (np21w, `tools/boot_all.sh`)

| Test | Result |
|---|---|
| The floppies laid out on the hard disk; the set-up menus (monitor, machine) and the start menu | OK: boots; the menus' items as full-width filler |
| Name entry | OK: its prompt and buttons in half-width filler, the grid Japanese; the default name taken with the arrow keys and Enter. The bracket after the name (］, a message) must stay one character: longer filler ran out of the panel |
| The opening monologue | OK: filler half-width, wrapped between words in the 48-column box, up to its four lines, a page a key, the hero's name in its place |
| The first scene after it (the hero's room, the phone call) | OK: speakers' brackets and colours kept, filler wrapped and paged |
| Scripts over the 57344-byte buffer with full filler (Y15, MADCIN, REIBAI, TIM_IN) | the --pseudo build cuts their filler to fit (reported per script); a real build over it is refused |
| The town map, the action captions (見る・調べる, はなす and the others) | not yet seen |
| Gameplay past the opening scenes, save/load, endings | not yet seen |

Extracting needs the nine floppies only (`.fdi` or `.hdm`, disks B-I beside disk A under the names in `game.json`); patching also needs the base hard-disk image. The hard-disk release's `.hdi` is taken by both scripts too: its 291 scripts are the same, byte for byte.
