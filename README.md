# Mariam-Birthday ♡

A static birthday website: HTML, CSS and vanilla JavaScript. No Node, no npm, no build step.

## 1. Open the project in PyCharm
1. Unzip `Mariam-Birthday.zip` somewhere easy (for example, Documents).
2. In PyCharm choose **File → Open…**, select the `Mariam-Birthday` folder, click **OK**.
3. If asked, choose **This Window** and **Trust Project**.

The folders and files already exist. You only edit them; there is nothing to paste.

| File | What it does |
|---|---|
| `index.html` | Page structure |
| `css/style.css` | Colors, fonts, layout, animations |
| `js/script.js` | **All your personal content** (top of the file) plus the interactions |
| `assets/images/` | Your photos |
| `assets/audio/` | Your song |

If you ever need to create a file by hand: right-click a folder in PyCharm → **New → File**.

## 2. Add your photos
1. Copy your pictures into `assets/images/`.
2. Name them `photo1.jpg` … `photo5.jpg` (replacing the placeholders), **or** keep your own names and edit the `src` lines in `birthdayConfig.photos`.
3. Change each `caption` in the same list.
4. More photos: copy one `{ ... }` line inside `photos`, add a comma, and edit it.
   `size` is `"l"`, `"m"` or `"s"`. `tall: true` suits portrait photos.

Tip: resize photos to about 1200 px wide so the site loads fast on phones.

## 3. Add your music
Copy your MP3 into `assets/audio/` and name it `birthday-song.mp3`
(or change `musicPath` in `js/script.js`).
Music starts only after Mariam taps **Open Your Surprise**, and she can pause it with the button at the bottom right.
If the file is missing, a short message tells you where to put it.

## 4. Edit the letter, quiz and final message
Open `js/script.js`. The top of the file is `birthdayConfig`:
- `recipientName`, `senderName`: names used throughout.
- `birthdayMessage`: the letter. One quoted line = one paragraph.
- `signatureText`: the handwritten sign-off. Your name follows it.
- `finalSurpriseMessage`: lines shown one by one after the gift opens.
- `questions`: each question has `q`, `options` (any number), `answer` (the right option's position, starting at 0), and `right` / `wrong` feedback texts. Add or remove questions freely.
- `quizEnd`: the final congratulations text.

Keep each text inside its quotation marks and keep the commas between items.
A straight apostrophe inside text is fine; a double quote inside text needs a backslash (`\"`).

## 5. Run it from PyCharm
**Option A: open in browser (simplest).** Open `index.html` in the editor. Move your mouse near the top-right corner of the editor: a row of browser icons appears. Click one (Chrome, Firefox, Safari, Edge).

**Option B: right-click.** Right-click `index.html` in the Project panel → **Open in → Browser** → choose a browser.

**Option C: built-in preview.** In the editor, click the browser icon, or use PyCharm's built-in web server: it opens `http://localhost:63342/Mariam-Birthday/index.html`. This works too, and refreshes when you save.

Double-clicking `index.html` in your file manager also works, because every path is relative.

## 6. Send it to her
- Phone preview on the same Wi-Fi: use Option C and open the address on your phone.
- To share online, upload the whole folder to any free static host (GitHub Pages, Netlify Drop). Keep the folder structure.

## Troubleshooting
- **Photo shows "Add your photo here":** file name or extension doesn't match `src`. Names are case-sensitive on some systems (`.JPG` vs `.jpg`).
- **No music:** check the MP3 name, and tap the music button once (phones require a tap).
- **Fancy fonts missing:** they load from Google Fonts when online. Offline, the site uses elegant system serif and script fonts.
- **Changes don't appear:** save the file and hard-refresh the browser (Ctrl+Shift+R, or Cmd+Shift+R).
