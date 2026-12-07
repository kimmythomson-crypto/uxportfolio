# kimsum.studio

The static site for Kim Sum Studio (金心工作室). Plain HTML and CSS, with a few lines of JavaScript for the video button. There's no build step.

## Put it live on GitHub Pages

1. **Back up what's there now.** In your kimsum.studio repo, open the Branch dropdown, type `backup-dec-2026` and choose *Create branch*. Then switch back to `main`.
2. **Clear out the old files** on `main`, but keep `CNAME`. The quickest way is GitHub Desktop: delete the files in the repo folder on your computer, then commit.
3. **Upload these files.** Choose **Add file → Upload files**, drag in *everything inside this folder* (not the folder itself), then click **Commit changes**.
   - `.nojekyll` is hidden on a Mac. In Finder, press **Cmd + Shift + .** to show it, and include it.
4. **Check Settings → Pages.** Source should be "Deploy from a branch", branch `main`, folder `/ (root)`, custom domain `kimsum.studio`, with "Enforce HTTPS" ticked.
5. **Wait a minute or two**, then visit https://kimsum.studio. If you still see the old version, hard-refresh with **Cmd + Shift + R**.

## What's where

| Page | File |
|---|---|
| Home | `index.html` |
| Projects | `projects/index.html` |
| Academy | `academy/index.html` |
| About | `about/index.html` |
| 01 Fuel Card Launch | `projects/fuel-card-launch/index.html` (**hidden from search engines**) |
| 02 Exhibitor Recommendations | `projects/exhibitor-recommendations/index.html` |
| 03 mirrOR | `projects/mirror-surgical-interface/index.html` |
| 04 FIBO | `projects/fibo-ar-treasure-hunt/index.html` |

- Images, the video, the fonts and the school services PDF are in `assets/`.
- The Fuel Card page has a `noindex` tag. `robots.txt` and `sitemap.xml` also keep it out of search results.
- Links start with `/`, so pages open properly on kimsum.studio. They won't work if you double-click a file on your computer.

## Small text edits

Open the page's `index.html` on GitHub, click the pencil icon, change the words, then commit. The site updates within a minute or two.
