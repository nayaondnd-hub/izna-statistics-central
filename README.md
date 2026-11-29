# izna Statistics Central

A mobile-friendly, static fan statistics website designed for GitHub Pages.

## Publish it with GitHub Pages

1. Sign in to GitHub and create a **public** repository, for example `izna-statistics-central`.
2. Upload `index.html` and `stats.json` to the repository's root folder.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait a few minutes. GitHub will show your public website URL in Settings → Pages. It will look like:
   `https://YOUR-USERNAME.github.io/izna-statistics-central/`

## Let selected NAYAs update the website

GitHub Pages itself is read-only for visitors. To let trusted contributors update the shared statistics:

1. Open the repository's **Settings → Collaborators** (or **Collaborators and teams**).
2. Invite each NAYA's GitHub username.
3. Give them **Write** access only if you trust them to edit the public website and its data.
4. Contributors edit `stats.json` and commit the changes. GitHub Pages republishes the site automatically after the commit.

Do not give repository access to people you do not trust. Anyone with write access can change the site files.

## How to update statistics

Edit `stats.json`. Keep the same field names and valid JSON syntax. Examples:

- Song: `{"song":"IWALY","streams":"12,345,678","as_of":"2026-11-29"}`
- Chart: `{"country":"South Korea","chart":"Melon Daily","song":"IWALY","position":"#85","as_of":"2026-11-29"}`
- Sale: `{"album":"Album title","chart":"Hanteo","sales":"10,000","period":"First week","as_of":"2026-11-29"}`

Add records to the matching arrays: `songs`, `music_videos`, `charts`, `sales`, `social`, or `achievements`. Update `last_updated` when you make a change.

## Important

- The website does not scrape or automatically fetch live statistics. It links to sources and displays the latest values contributors enter in `stats.json`.
- Record the source and date for every statistic where possible.
- Keep Hanteo and Circle sales separate; they measure/report sales differently.
- This is an unofficial fan project and is not affiliated with izna or their agency.
- The starter data intentionally uses blank values rather than unverified numbers.
