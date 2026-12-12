# Creature

A small personal agent: tasks, gym days, a thought map and a rabbit-hole feed, looked after by a grumpy little creature.

It's a single static web page (`index.html`) plus ten voice clips in `voice/`. There's no build step and no server. Your data stays in your own browser (localStorage).

## Publish it on GitHub Pages

### Option A: in the browser, no tools needed

1. Sign in at github.com, click **+** (top right), then **New repository**.
2. Name it `creature` (or anything you like), set it to **Public**, and click **Create repository**.
3. On the new repo page, click **uploading an existing file**.
4. Unzip `creature.zip` on your computer. Drag in `index.html`, `README.md` and the whole `voice` folder, so the `voice/` path is kept.
5. Click **Commit changes**.
6. Go to **Settings**, then **Pages** (left sidebar).
7. Under **Build and deployment**, set **Source** to *Deploy from a branch*, **Branch** to `main`, folder `/ (root)`, then click **Save**.
8. Wait a minute or two and refresh. The site's address appears at the top of that page, for example:
   `https://YOUR-USERNAME.github.io/creature/`

### Option B: from a terminal with git

```bash
cd creature                      # the unzipped folder
git init
git add .
git commit -m "Creature"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/creature.git
git push -u origin main
```

Then do steps 6–8 above to turn on Pages.

### Updating later

Replace `index.html` in the repo (upload it again, or commit and push). Pages redeploys on its own in about a minute.

## What works differently outside Claude

Inside Claude, the app had a few extras that came from the Claude platform. On GitHub Pages:

- **Rabbit holes** uses the reads, videos and quotes built into the page rather than the daily-refreshed list. Everything still works; it just won't update itself.
- **Research sparks** ("find" studies for your thoughts) is hidden, because it asked Claude to do the research.
- **Google Calendar** sync is off. Tasks and reminders still work.
- Tasks, gym log, thoughts, reminders and settings are saved in the browser you use. They don't sync between your phone and laptop.

Voice clips, the creature, the splash screen, the mind map and all the styling work as they did.

## Add it to your phone's home screen

Open the Pages address in Safari (iPhone) or Chrome (Android). Choose **Share → Add to Home Screen** or **⋮ → Add to Home screen**. It opens like an app.
