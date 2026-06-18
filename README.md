# Icon to CDN to website demo

A minimal, hands-on version of what Jason needs to build for the design-system-foundations repo: change a file, push, and a workflow automatically republishes it to a stable public URL that any website can point to.

## What's in here

icons/icon.svg is the "design asset" (a stand-in for a real icon or logo).

.github/workflows/deploy-pages.yml is the workflow. It runs on every push to main and publishes this whole folder to GitHub Pages, which acts as our free CDN for this demo.

index.html is a tiny website that loads the icon from its published URL instead of storing a local copy of it.

## Set it up

1. Create a new public repo on GitHub, for example icon-cdn-demo. Don't add a README or .gitignore when creating it, since this folder already has one.

2. Open a terminal in this folder and run:

   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/icon-cdn-demo.git
   git push -u origin main

3. On GitHub, go to the repo's Settings, then Pages. Under "Build and deployment," set Source to GitHub Actions.

4. Go to the Actions tab. You'll see "Publish to GitHub Pages" running, or about to start. Give it 30 to 60 seconds.

5. Once it's green, the icon is live at:

   https://YOUR-USERNAME.github.io/icon-cdn-demo/icons/icon.svg

   Open that in a browser tab to confirm.

6. Open index.html, replace both instances of YOUR-USERNAME with your actual GitHub username, then commit and push again:

   git add index.html
   git commit -m "Point the page at the live URL"
   git push

7. The site is now live at https://YOUR-USERNAME.github.io/icon-cdn-demo/. Open it. You should see the icon, loaded from the URL, not from a file sitting next to index.html.

## The part that makes it click

Open icons/icon.svg and change v1 to v2, or change the fill colour. Commit and push. Watch the Actions tab fire automatically. Once it finishes, refresh the icon's URL, or the website. It's updated, and you didn't touch index.html or re-upload anything anywhere.

That's the exact mechanism Jason's CDN workflow will give the foundations repo: anyone consuming an icon by URL gets the new version the moment it changes at the source, with no manual re-export from Figma and no manual re-upload into Xurrent.

## Where this differs from the real thing

GitHub Pages is standing in for whatever CDN UCL ends up using, but the mechanics are the same: one source of truth, a workflow triggered on change, and a stable public URL that consumers reference instead of keeping local copies.

The one piece this demo skips entirely is the CSS variable naming Jason mentioned. That's a separate, real problem, agreeing on token names like --ucl-color-purple-500 so Drupal can consume them consistently, and it has nothing to do with the CDN mechanism itself.

If you want to push this further, try splitting it into two separate repos, one that only holds icons and the workflow, and a second, completely separate site that references the first repo's published URL. That's a closer match to how MyServices would eventually consume icons from the foundations repo rather than from Xurrent uploads.
