# RECai: Study Copilot (BUS 205 Final Project)

**Team:** Navya Singh Rajwant and Param Jain

RECai is a Chrome extension for students. Open the page you're studying, hit **REC**, and RECai reads the page,
highlights the key points right on it, and writes short notes in a side panel. Click a highlight to get a
plain-English explanation. Every session is saved in your browser and can be exported as Markdown.

## What's in this folder

| Folder / file | What it is |
|---|---|
| `extension/` | The working Chrome extension (load this into Chrome) |
| `test-pages/` | Three sample lecture pages and a sample quiz page we wrote for testing, plus `answer-keys.json` |
| `tests/core.test.mjs` | 14 unit tests for the rule-based parts (blocklist, cost limit, hallucination guard, demo mode, export, Google Docs) |
| `tests/e2e.mjs` | End-to-end test that loads the real extension in Chrome and saves screenshots |
| `evidence/` | Screenshots, test output and an exported notes file |
| `docs/architecture.png` | System diagram |

## How to install and run (about 3 minutes)

1. Download and unzip this folder.
2. In Chrome, go to `chrome://extensions`.
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and choose the `extension` folder.
5. Pin RECai: click the puzzle-piece icon in the toolbar, then the pin next to RECai.

### Try it without an API key (demo mode)

1. Open one of the sample lectures. Easiest way: in Terminal, run `python3 -m http.server 8765` inside
   `test-pages/`, then visit `http://localhost:8765/segmentation.html`. You can also use any real study page,
   for example a Wikipedia article.
2. Click the RECai icon, then **REC**.
3. A red **REC** pill appears and the notes panel opens on the right. Scroll down, or press **Scan whole page**.
4. Click a yellow highlight to see its note. Press **Export notes** to download them, then **Stop**.
5. Click the RECai icon, then **My saved notes**, to see every saved session.

Demo mode uses simple keyword rules, **not AI**. It exists so the project can be reviewed without an API key.

### Use the real AI (Claude)

1. Get an API key from the Anthropic Console (console.anthropic.com).
2. Click the RECai icon, then **Settings**. Paste the key and press **Save settings**.
3. Hit REC on a page. The panel now says **AI mode (Claude)**.

The key is stored only in your own browser (`chrome.storage.local`). It is **not** included anywhere in this
submission. Default model: `claude-haiku-5-5` (can be changed in Settings). By default, a session stops after
8 AI calls to limit cost.

### Things RECai will not do

- Run on email, banking, payment or exam/proctoring sites, or any page whose address looks like a quiz or exam.
  Try opening `http://localhost:8765/canvas/courses/205/quizzes/3/`: the REC button is greyed out.
- Start on its own. It only reads a page after you click REC, and only the text you can see as you scroll.
- Read Chrome's built-in PDF viewer, images or videos (version 1 reads web-page text only).
- Read the Google Docs editor directly. On a Google Doc, the button changes to **Open study view**, which opens the same doc as plain text. Hit REC there.

### Firefox

Use the `extension-firefox` folder: go to `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on…** and choose its `manifest.json`. Firefox removes temporary add-ons when it closes.

## Running the tests (optional, for reviewers with Node.js)

```bash
node --test tests/core.test.mjs                                   # unit tests
PW_EXPERIMENTAL_SERVICE_WORKER_NETWORK_EVENTS=1 node tests/e2e.mjs # needs Playwright + Chromium
```

The end-to-end test uses demo mode, plus a **mocked** Claude reply (no real API call) to check the AI path and
the hallucination guard.
