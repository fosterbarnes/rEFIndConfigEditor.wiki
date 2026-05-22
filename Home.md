# rEFInd Config Editor — documentation

Reference pages for the [rEFInd Config Editor](https://github.com/fosterbarnes/rEFIndConfigEditor) Windows app.

## Pages

| Page | Description |
| --- | --- |
| [Tokens](Tokens) | Every global `refind.conf` option, OS stanza field, and submenu keyword (from [rEFInd’s config file docs](https://www.rodsbooks.com/refind/configfile.html)). In-app token links open anchors on this page. |
| [Themes](Themes) | Community rEFInd themes included in the editor’s theme browser (from the [rEFInd theme collection](https://refind-themes-collection.netlify.app/)). |

## Updating these pages

Content is generated in the main repository, then published to this wiki.

1. Regenerate reference markdown (from the repo root, PowerShell 7):

   ```powershell
   pwsh .scripts/scrapeTokens.ps1
   pwsh .scripts/scrapeThemes.ps1 -AllWithImages   # optional; refreshes theme list and previews
   ```

2. Publish to GitHub Wiki.

   **First time only (browser):** GitHub does not create the wiki git remote until Wikis are enabled and you save at least one page.

   - [Repo settings → Features](https://github.com/fosterbarnes/rEFIndConfigEditor/settings) — turn on **Wikis** — Save
   - [Wiki tab](https://github.com/fosterbarnes/rEFIndConfigEditor/wiki) — **Create the first page** — title `Home`, any short body — **Save Page**

   **Then (PowerShell, from repo root):**

   ```powershell
   pwsh .scripts/publishWiki.ps1 -WikiClonePath .\rEFIndConfigEditor.wiki -Initialize
   cd .\rEFIndConfigEditor.wiki
   git add Home.md Tokens.md Themes.md
   git commit -m "Add token and theme reference pages"
   git push -u origin main
   ```

   Later updates: `pwsh .scripts/publishWiki.ps1 -WikiClonePath .\rEFIndConfigEditor.wiki` then commit and push from the wiki folder. You can use `git clone` instead of `-Initialize` once the wiki exists.

Canonical copies also live under `.resources/docs/` in the main repo for browsing without the wiki.
