# Figma Review Loop — comment in Figma, Claude applies it

The loop we use to review a working app through Figma:

1. The app runs locally.
2. Claude captures every screen and places the captures in a Figma page.
3. A reviewer (Dan, Quetzalli…) leaves comments on the captures.
4. Claude reads every comment, applies it in code, checks it in Chrome, recaptures, and says it's ready.
5. Repeat.

Load it together with `/soda-front` and the project skill (e.g. `/soda-yardzen`).

---

## 0. Setup (once per machine)

- **Figma MCP** connected, with your Figma account able to edit the file. Check with `whoami`.
- **Claude in Chrome**, to test every flow before saying "listo".
- **Playwright** available to Node, for the captures (`npm i -D playwright && npx playwright install chromium` in any tools folder).
- The app's dev server running. Example: the Yardzen design studio preview is on `localhost:4220/preview.html#/designer`.

## 1. How the Figma page is organized

- **One page holds only the latest round.** Old rounds go to an archive page, so comments never land on stale frames.
- **One section per flow** (Dashboard, Account, "New design V1 · full flow"…). The section has a big title and a one-line subtitle explaining the flow.
- **Each screen is a group:**
  - A note **group** (not a frame, so Figma shows no floating name label) named `Note · <screen>`. It holds the title and **1–2 bullets of a few words each**: what changed. No repeated captions and no restating the title. Cut anything the screenshot already shows.
  - Below it, the capture frame(s), named `<screen> · <state> · v0`. Each one has an image fill.
  - Behind the group, a rectangle named `Group bg`: rounded 24, fill **#DADADA** (between the section gray and white, so the mockup edges still show) and locked.
- Captures are **2x PNGs**. The frame size is the PNG size / 2. No side of the uploaded image may exceed **4096px**; downscale if needed.
- Desktop only (1440 wide) unless the reviewer asks for mobile.

Keep a JSON map `screen-key → frame id` (e.g. `fig-ids.json`), so recaptures replace images in place and never create new rows.

## 2. Reading comments

- `get_comments` on the file, then filter to the review page's frames and to unresolved comments.
- Group the comments by screen. Read each comment together with its frame screenshot (`get_screenshot` of the node the comment is pinned to). Many comments only make sense with the picture.
- Style references (screenshots of other apps) mean "apply this pattern everywhere similar". When a round has many comments, run one agent that applies them across all the screens and looks for the same problem elsewhere.
- **Never resolve comments** unless the reviewer asks. They resolve them after checking.
- If a comment is ambiguous, apply the most likely reading and **say which reading you took** in the summary. Don't stop to ask at night.

## 3. Applying

- Use real components only (the project's UI lib). If a pattern is missing, add it to the lib **additively**: a new prop or variant, never a one-off style.
- Global feel comments ("todo en tono negro", "botones menos redondos") go into the theme tokens, not into each screen.
- Run type-check, prettier and the project's guards after each batch.
- **No commit and no push** until the reviewer has tested and says go.

## 4. Verifying

Open every changed screen in Claude in Chrome: reload, check the screenshot, click the main flow. Never hand over a link or say "listo" without doing this.

## 5. Recapturing and uploading

1. **Capture** with a Playwright script:
   - Viewport 1440×900 with `deviceScaleFactor: 2`.
   - Hide dev overlays.
   - Full-page shots expand the viewport to the scroll height, capped at 6000.
   - Card or menu shots clip to the element plus 16px.
   - Drive the app's states by clicking (open menus, fill uploads, submit).
   - Log a line per shot and print the `pageerror`s at the end. If a label changed, fix the selector rather than skipping the shot.
2. **Plan** with a python step:
   - For each key → frame id, record the size (png/2).
   - Downscale anything over 4096px.
   - Write `plan.json`.
   - Flag any PNG older than 15 minutes as stale (a step failed).
3. **Resize** the frames to the new sizes with `use_figma` in one call. Load `/figma-use` first.
4. Call **`upload_assets`** with `nodeIds` (all frame ids, same order), `count` and `currentPageId`. It returns one submit URL per node.
5. **POST** each PNG to its URL, 8 in parallel:
   - `curl -X POST -H 'Content-Type: image/png' --data-binary @file url`
   - All of them must return 200.
   - The URLs expire in 10 minutes, so upload right after step 4.
6. Run `get_screenshot` on one section to confirm.

## 6. Reporting

Write a short Spanish summary of a few lines:

- what changed;
- any interpretation you made;
- what's left.

Then run `say "ready dan"` (or the reviewer's name) when the round is done or you need them.
