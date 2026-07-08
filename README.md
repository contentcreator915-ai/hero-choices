# Hero Choices

A behavior-learning app for one hero in training. 100 real-life situations across 9 places (home, school, mall, street, building, sport club, supermarket, playground, swimming pool). Each situation shows two picture choices. Tap one: the app answers RIGHT ✔ or NOT THIS ONE ✘, explains why in simple language (max 7 words per sentence), and always ends on the successful choice.

Design principles baked in:
- **Feelings are never "wrong."** Only actions are labeled. Anger and sadness are met with a hero action (deep breath, ask for a hug), never punished.
- **Errorless ending.** A wrong tap gently explains, grays out, and guides to the right choice — every situation ends in success.
- **No sound.** Fully silent by design (sound sensitivity safe). All feedback is visual.
- **First-try bonus.** 2 points first try, 1 point after a retry, one star per situation. 100 stars total.

## Run it

Open `index.html` in any browser. That's it — one file, no install, works offline after first load (fonts fall back gracefully).

## Publish on GitHub Pages (5 minutes)

1. Go to github.com → **New repository** → name it `hero-choices` → Public → Create.
2. Click **uploading an existing file** → drag in `index.html` and `README.md` → Commit.
3. Repo **Settings** → **Pages** (left sidebar) → Source: **Deploy from a branch** → Branch: **main**, folder **/ (root)** → Save.
4. Wait ~1 minute. Your app is live at:
   `https://YOUR-USERNAME.github.io/hero-choices/`
5. On the phone/tablet: open that link → browser menu → **Add to Home Screen**. It now launches like a real app.

## Editing situations

All content lives in one `DATA` array at the top of the `<script>` in `index.html`. Each situation is one line:

```js
{t:"The situation.", r:["emoji","Right action","Why it is right."], w:["emoji","Wrong action","Why it is wrong."]}
```

Keep every sentence at 7 words or fewer. Add, remove, or reword freely — the counters update automatically.
