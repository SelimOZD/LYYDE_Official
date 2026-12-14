# Assets

Everything the README shows lives here.

| File | What it is |
|---|---|
| `banner.svg` | The header image at the top of the README. Edit the text in the SVG directly. |
| `flow.svg` | The four-step diagram under "What is LYYDE?". |

## Adding screenshots

Screenshots of the real plugin are the most persuasive thing this repository can show, and
they are the one thing that has to come from a running copy. When you have them:

1. Drop them in this folder as **PNG**, 1600–2000 px wide, dark UI, no desktop background.
2. Suggested set:
   - `chat-beat.png` — a beat request and the reply with the part rows
   - `drag.png` — the drag rows under a reply
   - `edit.png` — an edit instruction and the activity list showing `read_pattern` / `edit_drums`
   - `mix.png` — a mix answer with real values
3. Add them to the README with a two-column table so they sit side by side:

```html
| | |
|---|---|
| <img src="assets/chat-beat.png" alt="A beat request and its parts" width="100%"> | <img src="assets/edit.png" alt="Editing a drum pattern" width="100%"> |
| A beat request, answered with parts you can drag. | "Less kick hits" — edited in the real pattern. |
```

Keep the file names lowercase and without spaces, so the links never break.
