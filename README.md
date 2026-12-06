# KSM Christmas Jeopardy 🎄

A Christmas party game for a room full of people and one host. Pick a clue, buzz in live, and award the winnings to the team that gets it right.

The game board is a single HTML file, designed for a **1920 × 1080 TV**. There is no installation, build step, or server required for local play.

## What's included

- **Single Jeopardy:** 8 categories, 40 clues, and values from $200 to $1,000.
- **Three or four teams:** name your teams before starting.
- **Simple scoring:** award the full clue value to one team, with no deductions.
- **Saved progress:** team names, used clues, awards, and an open clue survive a refresh in the same browser.
- **Host corrections:** reopen a used clue to move or undo an award, or make an unawarded clue available again.
- **Judges' reference:** printable clues, correct responses, accepted alternatives, and sourced fun facts.
- **Clue editor:** edit the JSON file, including fun facts and their source links.

Buzzing in and judging happen in person. The board handles clue availability and team winnings.

## Start a game

1. Download the repository and open **`index.html`** in your browser, or visit the game board after GitHub Pages is enabled.
2. Choose three or four teams and enter their names.
3. Use the fullscreen button, or your browser's fullscreen command, for the TV display.
4. Click a dollar amount to show its clue. Opening a clue immediately marks it as used.
5. After the judges confirm the response, select a team to award the clue value. Choose **No correct response** to close it without scoring.

Used tiles remain clickable for corrections. **New game** asks for confirmation before clearing that game's saved progress.

Progress is stored in the browser's local storage. It is separate for each browser, device, and site address; a local file and the hosted website do not share a game. If storage is blocked, the board displays a warning. Clearing browser storage removes saved progress.

## Print the judges' reference

Open **`judges.html`** and select **Print reference**.

- Use **US Letter, landscape, 100% scale**, with browser headers and footers turned off.
- The layout pairs two categories per sheet.
- Correct responses and accepted alternatives are always included.
- Fun facts appear below the responses and print automatically. Their source links are available on screen.
- **Include judging notes** adds explanations and calculation details; these may increase the page count.

The page includes a copy of the current clues for immediate offline use. Use **Load clues.json** to load a newer file from your computer. When served over HTTP or HTTPS, it also attempts to load the adjacent `clues.json` automatically.

## Edit clues and fun facts

1. Open **`clue-editor.html`** in a desktop browser.
2. Choose **Open clues.json** and select the file from your downloaded project folder.
3. Select a category and edit its name, clues, correct responses, fun facts, or source links.
4. Use the expandable section for accepted alternatives, judging notes, and clue source links.
5. Select **Save changes** to overwrite the selected file in browsers that support direct file access, such as desktop Chrome or Edge. The browser may request permission to write the file.

If direct saving is unavailable, download the updated JSON and replace `clues.json` yourself. **Download a copy** is also available separately. Clue IDs and dollar amounts stay fixed; responses should be phrased as questions, and source links must use HTTP or HTTPS.

Saving in the editor updates your local JSON file. It does **not** commit changes to GitHub or refresh the HTML files' embedded copies.

## Keep the board and reference up to date

`clues.json` is the editable source of the clues. The game board deliberately embeds its data so it remains a single, self-contained HTML file.

After editing `clues.json`:

1. In `index.html`, replace only the JSON inside `<script id="clue-data" type="application/json">` with the complete updated contents of `clues.json`.
2. To update the judges' offline copy, do the same inside `<script id="reference-data" type="application/json">` in `judges.html`. Alternatively, use that page's **Load clues.json** button for the current session.
3. Commit and push the updated files to GitHub to publish them.

Keep the script tags themselves. JSON does not allow comments or trailing commas. If a clue contains a literal `</script>` sequence, encode its opening `<` as `\u003c` when embedding it in HTML.

For a new game with a different clue set, change the top-level JSON `id` before embedding it. Saved progress is associated with that ID, so the new set gets its own saved game.

### Clue format

The complete file contains a game `id` and 8 categories. Each category has an `id`, `name`, and 5 clues ordered by value: **200, 400, 600, 800, 1000**. IDs must be unique and stable.

An individual clue can look like this:

```json
{
  "id": "sample-200",
  "value": 200,
  "text": "This British holiday is celebrated on December 26.",
  "response": "What is Boxing Day?",
  "acceptedResponses": [],
  "funFact": "",
  "funFactSources": [],
  "verificationNote": "",
  "sources": ["https://www.timeanddate.com/holidays/uk/boxing-day"]
}
```

The board displays `text` during play. Responses and reference metadata are for the judges. The dataset also retains original wording and editorial notes for substantive corrections; estimates and folklore in fun facts are labeled accordingly. Recheck supporting sources when changing factual content.

## Publish with GitHub Pages

Once the files are committed to `main`:

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then click **Save**.
4. Wait for the Pages deployment to finish; the **Actions** tab shows its progress.

The `.nojekyll` file lets GitHub Pages serve these static files without Jekyll processing. See [GitHub's publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

After Pages is enabled, the expected addresses are:

| Page | Address |
| --- | --- |
| Game board | [folding.github.io/KSM-Christmas-Jeopardy/](https://folding.github.io/KSM-Christmas-Jeopardy/) |
| Judges' reference | [judges.html](https://folding.github.io/KSM-Christmas-Jeopardy/judges.html) |
| Clue editor | [clue-editor.html](https://folding.github.io/KSM-Christmas-Jeopardy/clue-editor.html) |

**This is a public repository and public website.** All uploaded files, including correct responses, are accessible to anyone. The correct responses are also present in the board's HTML source even though they are hidden during play. The hosted editor edits files you select on your computer; it does not write into the public repository.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Self-contained TV game board with embedded clues and browser-local game state |
| `clues.json` | Editable clue data, question-form responses, alternatives, source links, and fun facts |
| `clue-editor.html` | Local JSON editor with direct-save support and a download fallback |
| `judges.html` | Printable judges' reference with an embedded offline copy and JSON loading |
| `Category-Clue-List.txt` | Original category and clue list |
| `.nojekyll` | Disables Jekyll processing for GitHub Pages |

## Browser notes

Use a current desktop browser. The game and reference need JavaScript. Direct file overwrite depends on browser support and permissions; downloading a replacement is the fallback. Internet access is unnecessary for local play with the downloaded HTML files, though following source links requires a connection.

Have a merry game night!
