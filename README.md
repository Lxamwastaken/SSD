# Skyshard

Explore the floating islands of the Verdant Isles, Emberfall and the Astral Ruins. Summon a team of four, chain attacks and take down the three guardians in this single-player pixel art RPG.

**18 collectible heroes · 9 enemies · 12 stages · 3 chapters**

## Play

Download `index.html` and open it in a browser. All game logic, artwork, animation, sound effects and fonts are embedded. You can also play on the GitHub Pages site once the repository owner enables it.

- Choose **Gifts** for the welcome chest. Earn more gems and gold through quests and battles.
- Open **Heroes** to change party members or level them up. Summons use in-game currency.
- Select **Battle** and pick an enemy. Attack to recover MP, use a skill to spend it, or trigger a burst when the gold gauge fills.
- To try a character before summoning them, open **Guide**. **Preview idles** lets you pause and step through each of the five frames. **Preview attacks** shows combat moves for the entire cast.

Progress saves in the current browser when storage is available. Each player starts with their own team. Saves stay on that device and browser. Opening the game on a different website starts a separate save.

<details>
<summary><strong>Publish your own copy on GitHub Pages</strong></summary>

### 1. Prepare the game

On Windows, right-click the ZIP and choose **Extract All**. If you downloaded the HTML directly, you can skip extraction. Double-click the game to check that it opens. The filename must be exactly `index.html`, in lowercase. If Windows hides extensions, turn on **View → Show → File name extensions** in File Explorer before renaming a duplicate download.

### 2. Put it on GitHub

1. Sign in and open [the new repository form](https://github.com/new?name=skyshard&description=A+pixel-art+RPG+with+turn-based+battles+and+18+collectible+heroes).
2. Use the name `skyshard`. For a public game on GitHub Free, choose **Public**. Anyone can view the files. If you only want a private backup, choose **Private** and skip the Pages step.
3. Turn on **Add README** and click **Create repository**.
4. In the repository's **Code** tab, select **Add file → Upload files**. Drag in the extracted `index.html`. The game needs just this one file. You can also upload the included `README.md` to replace the starter description.
5. Enter a short message such as “Add Skyshard game and animations”. Commit the upload to the default branch, usually `main`. If you use a separate branch, merge the pull request into the default branch first.
6. Confirm that the **Code** tab lists `index.html` at the top level beside the README. Uploading only a ZIP or placing the game inside another folder will prevent this setup from launching it.

### 3. Get the playable link

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select `main` (or whichever branch contains the game), choose `/ (root)`, and select **Save**.
4. Allow up to ten minutes. Return to **Settings → Pages** and select **Visit site**. Copy that URL for friends. For a repository named `skyshard`, the default link looks like `https://YOUR-USERNAME.github.io/skyshard/`.
5. Open the link in a private browser window. Check the **Guide** previews and start a battle to verify the game loads for a new player.

### Updates and troubleshooting

- **Only the README appears** — Check that the HTML file is at the top level of the published branch and has the exact lowercase name. Watch for renamed downloads like `index (1).html` or `index.html.html`.
- **The link shows GitHub's file list** — Use the link from **Visit site** under Pages.
- **The site returns 404** — Check the published branch and root folder. Review the most recent Pages deployment in the repository's **Actions** tab.
- **To update** — Upload a new version with the same filename to the same branch. Confirm the commit, wait for Pages to rebuild and refresh the game.

[GitHub file uploads](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository) · [Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) · [Viewing the published site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site#viewing-your-published-site)

</details>

## Credits

The game uses original fantasy characters and AI-generated pixel art. The Lora and DM Sans font licenses are included in the HTML.
