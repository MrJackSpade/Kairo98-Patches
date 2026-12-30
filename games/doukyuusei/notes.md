# Doukyuusei (Elf)

> This patch's script is a **machine translation (AI/MTL)**, not a human translation. It will be retired if a human translation is released.

Source image: `Doukyuusei/Doukyuusei [FD] [Set 1]/Doukusei_A.fdi` (sha256 in `strings.json`).
Clearance: no PC-98 English release or announcement found on 2026-12-30 (`research/clearance.json`).

## Engine

Elf's **AI5** (`AI5.EXE`): the script is 290 `*.MES` files with text, bytecode with a dictionary of the file's most frequent characters; `pc98tl/ai5.py` documents it.  Every script tokenizes from its start to its end.

The floppies use Elf's own file system (ELFDOS, `pc98tl/elfdos.py`) and have no room for a longer script, so the patch lays the game out on a DOS hard-disk image the way its own hard-disk installer does: every disk's files in `NANPA/`, started by the base image's own `AUTOEXEC.BAT`.  The base image is the collection's `Doukyuusei/Doukyuusei [HD]/Doukyuusei.hdi` with its own game removed.

* Nothing in a script is an address, so the scripts are rebuilt with the English in place of the Japanese.
* `START.MES`, the start script, stays in memory and every scene is loaded after it, so the English is kept out of the scripts (`pc98tl/ai5_far.py`): a rebuilt script's half-width strings become references (06 7Fh, an offset, 06) into its English, which follows the script in its own file.  `AI5.EXE` is unpacked (EXEPACK) and given a helper: reading a script puts its English into a 64 KB segment of its own (the memory the program asks for grows by it), and the half-width string statement draws a reference's letters from there.  English is written between commands that set the character width to one column and back to two.
* Lines are wrapped between words to the text window the script set up (its own commands, or a subroutine it calls), and a new page (a key wait and a clear) starts before a line would run past the window's bottom.
* Menu items are drawn by the game's menu script, each in a slot of the same width: their English is written half-width, up to the slot's width whatever the Japanese item's.

## Script

27102 strings: 968 menu items, 21 labels, 26113 messages.

Translation and the content classification (♥) are done by the translation model; 0 of 27102 strings have English so far.

## Limits

* Messages (`m` ids): any length within the script's buffer (below); `\n` starts a new line.  `max_cells` is a line's room in its window (English letters); longer text wraps between words and pages.
* `{X0}` is the hero's name (the script's subroutine 0): keep it in the English.
* A script's English may take about 63 KB, and the script without it what `START.MES` leaves of 57344 bytes (about 48,500): full filler, 2.5 times the Japanese, fits in every script.  A build past either is refused and names the script.
* Menu items (`i` ids): `max_cells` half-width letters, the width of the menu's slot.  Longer ones are cut and reported.
* Labels (`l` ids: text the script puts in a slot of its own, such as the name entry's buttons): one line, `max_cells` half-width letters; longer ones are cut and reported.

## Not handled

* Text drawn into the artwork (the title logo, pictures).
* The name entry's character grid stays Japanese: the entry picks characters by their place in it.
* `AI5.EXE`'s one message (put disk A in drive 1) and `INSTALL.EXE`'s: the hard-disk game shows neither.
* The default name `たくろう`, in the saved state `FLAG0`: the player can enter another.

## Test status (np21w, `tools/boot_all.sh`)

| Test | Result |
|---|---|
| The floppies laid out on the hard disk; the set-up menus (monitor, machine) and the start menu | OK: boots; the menus' items as half-width filler, 14 letters in the menu's slot |
| Name entry | OK: its prompt and buttons in half-width filler, the grid Japanese; the default name taken with the arrow keys and Enter. The bracket after the name (］, a message) must stay one character: longer filler ran out of the panel |
| The opening monologue | OK: filler half-width, wrapped between words in the 48-column box, up to its four lines, a page a key, the hero's name in its place |
| The first scene after it (the hero's room, the phone call) | OK: speakers' brackets and colours kept, filler wrapped and paged |
| The town map (TOWN1, the largest script; reached by a test image whose opening leads straight to it), a house entered from it and left | OK, the same as the Japanese build beside it. Before 2026-12-30 a long translation froze here: the scripts were let grow to 57344 bytes, the room without START.MES, and ran over the engine's variables |
| The scripts with the most English, full filler (TIM_IN, Y15 up to the staff roll, MADCIN; reached the same way) | OK: scenes, choices and filler text shown, none cut to fit |
| The action captions (見る・調べる, はなす and the others) | not yet seen |
| Gameplay past the opening scenes, save/load, endings | not yet seen |

Extracting needs the nine floppies only (`.fdi` or `.hdm`, disks B-I beside disk A under the names in `game.json`); patching also needs the base hard-disk image. The hard-disk release's `.hdi` is taken by both scripts too: its 291 scripts are the same, byte for byte.
