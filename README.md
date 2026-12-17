# GitHub Pages Static Site

A simple static website (HTML and CSS) deployed for free using GitHub Pages.

**Live website:** https://binnith-hub.github.io/github-pages-static-site/

## What I did

1. Created `index.html` and `style.css`
2. Pushed them to a new GitHub repository (`main` branch)
3. Opened repo -> Settings -> Pages
4. Selected Source: Deploy from a branch, Branch: `main`, Folder: `/ (root)`
5. Saved, and GitHub published the site at the link above
6. Customized the look with CSS (gradient header, card layout)

## Project structure

```
index.html   Main page (default file served by GitHub Pages)
style.css    Styling
screenshots/ Proof screenshots
```

## Screenshots

GitHub Pages settings:

![Pages settings](screenshots/01-pages-settings.png)

Live website:

![Live website](screenshots/02-live-website.png)

## How to update the website

Edit the files, then:

```bash
git add .
git commit -m "Update website"
git push origin main
```

GitHub Pages rebuilds and redeploys automatically in a minute or two.

## Interview questions

**1. What is GitHub Pages?**
A free static hosting service from GitHub. It serves HTML, CSS and JavaScript files directly from a repository.

**2. Can you host dynamic apps here?**
No. There is no server-side code (Node.js, PHP, Python, databases). Only static files are served. Client-side JavaScript works, and it can call external APIs.

**3. What are the limits of GitHub Pages?**
Roughly: published site up to 1 GB, soft bandwidth limit of 100 GB per month, soft limit of 10 builds per hour. It is not meant for commercial use such as online stores or SaaS. Limits can change, so check the GitHub docs.

**4. How do you update the website?**
Change the files, commit and push to the publishing branch. Pages redeploys automatically.

**5. What happens when you delete the repo?**
The site goes offline and the live link shows a 404 error.

**6. What is the default file that loads?**
`index.html` in the root of the publishing folder.

**7. Can you use a custom domain?**
Yes. Add the domain in Settings -> Pages -> Custom domain, and create the DNS records (CNAME for a subdomain, A records for an apex domain) with the domain provider. HTTPS can be enforced from the same page.

## Author

P. Binnith Reddy (binnith-hub)