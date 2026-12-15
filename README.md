# cass.run

My own lil URL shortener powered by [Netlify Redirects](https://docs.netlify.com/manage/routing/redirects/overview/).

[![Netlify Status](https://api.netlify.com/api/v1/badges/97d21626-4a0e-4a5b-b658-9f559133e4aa/deploy-status)](https://app.netlify.com/sites/cass-run/deploys)

## Make your own

Clicking this button will clone the repo and deploy it to Netlify, be sure to rename your repo afterwards (and delete all of my personal redirects)!

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/cassidoo/cass.run&utm_source=github&utm_medium=cassidoo)

Step-by-step:

- This sets up a blank Netlify site
- You add whatever domain name you'd like (mine is cass.run, hence the repo name)
- You remove all of my personal redirects in `_redirects`
- You add your own manually or with the CLI

To use the CLI:

You can add a link by running `npm run shorten websitelink path` where `websitelink` is the route you want to shorten, and `path` is the path that'll replace it. If you omit `path`, it'll give you a random string!
