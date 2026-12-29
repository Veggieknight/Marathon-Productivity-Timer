# Marathon Timer

A study-session timer for finishing a big assignment in one long sitting. You break the work into checkpoints and small timed tasks, check them off as you go, and earn game breaks along the way. Professor Mara keeps time, cheers you on, and hands out medals, stickers and a weekly report card.

## Use it

Open `index.html` in a browser, or turn on GitHub Pages for this repository (Settings → Pages → Deploy from a branch → `main`) and open the link it gives you.

Everything is one page plus the image folders next to it. There is nothing to install or build.

## First visit

The first time you open it in a browser, the timer asks one question:

- **Load save state** if you have a save file from another browser. You see a side-by-side check of what is in the file before anything is loaded.
- **Start fresh** to set it up for yourself: what Mara should call you, up to three times you often work until (each becomes a one-tap countdown, next to midnight), and two optional weekday check-in times.

You can change the name and times later from the floppy disk button in Mara's office.

## Save state

The floppy disk button in Mara's office saves everything to one file: your desk, shelf, clipboard, medals, lifetime records and your settings. Load that file in another browser to pick up where you left off.

- Loading never erases anything. The file is merged with what is already there, and every record is checked first so nothing goes down.
- A backup of how things were is kept in the browser before each load, and the last load can be undone.
- The save file holds your project names. Keep it somewhere private, and do not add it to a public repository.

## Good to know

- **Your data stays in your browser.** Nothing is uploaded anywhere. A different browser or device starts empty until you load a save file, and clearing site data erases what is there.
- **Some extras only work inside Claude.** This page was built as a Claude artifact. Cloud sync between devices, Google Drive backups, Mara's AI help (splitting a task, smart sort), read-aloud, dictation and PDF export are switched off here; the timer, plans, breaks, medals, stats and save files all work.
- **This is a public copy.** The starter plan is a generic sample, and personal details from the original live in a save file's settings, not in the code.

## Plan format

Paste a plan as plain text. A line starting with `#` is a checkpoint; a line starting with `-` is a task, with its minutes after a `|`:

```
# First draft
- Outline the main points | 10
- Write the opening | 15
```
