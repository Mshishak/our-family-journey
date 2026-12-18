# Our Family Journey

An editorial-style family travel journal for Netlify, with a no-code editing dashboard powered by Decap CMS.

## What's included
- Responsive travel-magazine homepage
- One dedicated page per trip
- Multiple story sections, each with text and multiple photos
- Decap CMS dashboard at `/admin/`
- Uploadable cover photos and section photos
- Automatic trip listing generation during Netlify deploy

## Deploy to Netlify

1. Create a **public or private** GitHub repository named `our-family-journey`.
2. Upload all files in this folder to the **root** of that repository.
3. Open `admin/config.yml` and replace `YOUR_GITHUB_USERNAME` with your GitHub username.
4. In Netlify, choose **Add new site → Import an existing project**, connect GitHub, and select `our-family-journey`.
5. Keep the build command as `node scripts/build-index.js` and publish directory as `.` (these are also in `netlify.toml`).
6. Deploy. Netlify will give you a free `*.netlify.app` address.

## Enable the no-code editor login

The editor uses the Decap CMS GitHub backend. GitHub OAuth must be configured before `/admin/` can save changes.

1. In GitHub, open **Settings → Developer settings → OAuth Apps → New OAuth App**.
2. Application name: `Our Family Journey CMS`.
3. Homepage URL: your Netlify address, e.g. `https://your-site-name.netlify.app`.
4. Authorization callback URL: `https://api.netlify.com/auth/done`.
5. Register the app and generate a Client Secret. Keep the Client ID and Client Secret private.
6. In Netlify, open your site **Project configuration → Access & security → OAuth → Authentication providers** and install the GitHub provider using that Client ID and Client Secret.
7. Visit `https://your-site-name.netlify.app/admin/` and sign in with the GitHub account that has write access to the repository.

Do not publish the Client Secret in this repository or in `config.yml`.

## Add a trip

In `/admin/`, choose **Family Trips → New Family Trip**. Fill in the title, slug, date, year, location, description and cover photo. Add story sections; each section can have a heading, text and multiple photos with captions. Save/publish. Netlify rebuilds the homepage trip list automatically.

## Important privacy note

The public website can be read by anyone. Keep the repository private if desired, but the site content and uploaded photos are public after publication. Do not publish home addresses, private contact details, or photos without the permission of people shown.

## Current setup note

Netlify Git Gateway is deprecated for new configurations. This project uses Decap's GitHub backend with Netlify's GitHub OAuth provider instead.
