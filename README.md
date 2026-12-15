# Math Gym page

This repository holds the Math Gym page that is embedded in the common Canvas shells for UTSA math service courses. Edits pushed here show up in every course that embeds it, usually within about 10 minutes.

## Updating

1. Open `index.html` on GitHub and click the pencil icon.
2. Edit the sections marked `EDIT` (hours, SI sessions, dates, announcement box).
3. Change the "Last updated" date.
4. Click **Commit changes**.

To post a closure or announcement, remove the word `hidden` from the announcement box. Add it back to hide the box again.

## Setup (one time)

1. Create a public repository named `math-gym` and upload `index.html` and this README.
2. Go to **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
3. After a minute or two the site is live at `https://USERNAME.github.io/math-gym/`.
4. In the Canvas page HTML, replace `USERNAME` with the GitHub account name (it appears twice).
