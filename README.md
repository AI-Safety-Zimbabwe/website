# AI Safety Zimbabwe website

The public website of AI Safety Zimbabwe, live at **https://aisafetyzimbabwe.org**.

This repository holds the website's files only: the same files anyone can already see on the live site. It never holds applicant data, form submissions, passwords, keys or internal documents.

## What's in this repository

| Path | What it is |
| --- | --- |
| `site/` | The website itself. Everything in this folder is published, exactly as it is. |
| `site/index.html` | The main site (Home, About, Our Work, Programmes, Research, Community, Get Involved, Contact) |
| `site/roles.html` | The open volunteer roles, at `/roles` |
| `site/volunteer.html` | The volunteer application form, at `/volunteer` |
| `site/cohort.html` | Interest form for the Foundations course, at `/cohort` |
| `site/thank-you.html`, `site/404.html` | Form fallback page and "page not found" page |
| `site/assets/` | Illustrations and share images |
| `site/netlify.toml` | Netlify settings: security headers and caching |
| `CONTRIBUTING.md` | How to propose a change, and the content rules |
| `CHANGELOG.md` | What changed, and when |

There is **no build step**. The pages are plain HTML, CSS and JavaScript.

## Where it's hosted

- **Hosting:** Netlify (free plan), project `aisafetyzimbabwe`, signed in as operations@aisafetyzimbabwe.org.
- **Domain:** `aisafetyzimbabwe.org`, registered with Squarespace Domains. `www.aisafetyzimbabwe.org` redirects to it. The old `aisafetyzimbabwe.netlify.app` address still works.
- **DNS at Squarespace:** an `A` record on `@` pointing to `75.2.60.5`, and a `CNAME` on `www` pointing to `aisafetyzimbabwe.netlify.app`. **Never change the MX or TXT records**: they deliver our Google Workspace email.

## Previewing a change on your own computer

Open `site/index.html` in a browser, or run a small local server from the `site` folder:

```
cd site
python3 -m http.server 8000
```

Then open http://localhost:8000. Forms only send on the live site.

## Publishing

Publishing is done by a co-founder, after a pull request has been reviewed and merged:

1. Download the repository (green **Code** button, then **Download ZIP**) and unzip it.
2. In Netlify, open the project, then **Deploys**, and drag the **`site`** folder onto the upload area. Upload the `site` folder only, never the whole repository.
3. Check the live site on desktop and phone.

Each publish uses 15 of the free plan's 300 monthly credits, so we group changes together. Automatic publishing from GitHub is switched off for now for the same reason.

## Content you can update easily

Most content lives in labelled lists near the bottom of `site/index.html`: `PROGRAMMES`, `PROJECTS`, `EVENTS`, `ROADMAP` and `PUBLICATIONS`. Volunteer roles are in `site/roles.html`, with matching tick boxes in `site/volunteer.html`.

The rolling application date (first review **10 January 2027**) appears in `roles.html`, `volunteer.html`, `cohort.html` and `index.html`. Search for "10 January" to change it.

## Forms and personal data

The forms send to Netlify Forms, with email notifications to operations@. Submissions stay in Netlify and the restricted volunteer tracker. **Never copy submissions, names, emails or phone numbers into this repository.**
