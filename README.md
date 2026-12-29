# Marathon Timer

A study-session timer for finishing a big assignment in one long sitting. You break the work into checkpoints and small timed tasks, check them off as you go, and earn game breaks along the way. Professor Mara keeps time, cheers you on, and hands out medals, stickers and a weekly report card.

## Use it

Open `index.html` in a browser, or turn on GitHub Pages for this repository (Settings → Pages → Deploy from a branch → `main`) and open the link it gives you.

Everything is one page plus the image folders next to it. There is nothing to install or build.

## Good to know

- **Your data stays in your browser.** Projects, the shelf, the clipboard and your medals are saved in that browser's local storage. A different browser or device starts empty, and clearing site data erases it.
- **Some extras only work inside Claude.** This page was built as a Claude artifact. Cloud sync between devices, Google Drive backups, Mara's AI help (splitting a task, smart sort), read-aloud, dictation and PDF export are switched off here; the timer, plans, breaks, medals and stats all work.
- **This is a public copy.** The starter plan is a generic sample, and personal details from the original were removed.

## Plan format

Paste a plan as plain text. A line starting with `#` is a checkpoint; a line starting with `-` is a task, with its minutes after a `|`:

```
# First draft
- Outline the main points | 10
- Write the opening | 15
```
