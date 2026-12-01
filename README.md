# HSK Study Path

Study app for 新HSK教程 levels 1, 2, 3 and 4 (4上 Lessons 1–10 and 4下 Lessons 11–20): new words with audio, texts, grammar, stroke-order writing practice and quizzes. Pick the level with the HSK 1 / 2 / 3 / 4 tabs on the home page; progress is kept separately for each level.

## Put it online with GitHub Pages
1. On github.com, create a new **public** repository, for example `hsk4a`.
2. Click **Add file → Upload files**, drag in `index.html`, the `lessons*.json` files, `chars.json` and the `audio` folder, then **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After about a minute the site is live at `https://<your-username>.github.io/hsk4a/`.

## Notes
- Progress (XP, learned words, quiz scores) is saved in each visitor's own browser.
- Audio uses the device's built-in Chinese voice.
- Opening `index.html` directly from your computer will not load the data; it needs to be served from a website (GitHub Pages works).
- Stroke data: hanzi-writer-data (Arphic Public License).
