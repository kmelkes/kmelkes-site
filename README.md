# kmelkes.co.uk – how to put the site live

The site is three pages (`index.html`, `book.html` and `teaching.html`), one stylesheet (`style.css`), an `images` folder and a `CNAME` file. There is no build step: what's in this folder is the website.

Target: switch DNS around **20–22 December 2026**, before the Wix plan lapses on 29 December.

---

## 1. Contact form (Formspree) – 5 minutes

1. Sign up free at formspree.io with **kenelkes@gmail.com**.
2. Create a new form called "kmelkes.co.uk". It gives you an endpoint like `https://formspree.io/f/abcdwxyz`.
3. In **both** `index.html` and `teaching.html` (book.html links to the home-page form), replace `YOUR_FORM_ID` with that code (e.g. `abcdwxyz`). Search for `YOUR_FORM_ID`: it appears in a comment and in the form line of each file.
4. The free plan allows 50 submissions a month, which is plenty. The hidden `_gotcha` field filters spam bots.

## 2. GitHub Pages – 15 minutes

1. Create a free GitHub account (personal, not WEMA).
2. New repository, **Public**, named e.g. `kmelkes-site`.
3. "Add file" › "Upload files": drag in everything in this folder, including the `images`, `fonts`, `about`, `editor-services` and `contact` folders and the `CNAME` file. Commit.
4. Settings › Pages › Source: "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
5. After a minute the site is visible at `https://YOUR-USERNAME.github.io/kmelkes-site/`. **Check it there first**, on a phone too, and test the contact form.
6. Settings › Pages › Custom domain: it should already show `kmelkes.co.uk` (from the CNAME file). Leave "Enforce HTTPS" until step 4.
7. Recommended: verify the domain (your profile Settings › Pages › "Add a domain") to protect against domain takeover. GitHub gives you a TXT record to add at Fasthosts in step 3.

## 3. DNS at Fasthosts – 10 minutes, then wait

Do 3a **before** 3b. Records you edit at Fasthosts don't take effect until 3b.

**3a. Advanced DNS (kmelkes.co.uk › Advanced DNS)**

- Remove the A record with blank host › `88.208.252.9`
- Remove the A record `www` › `88.208.252.9`
- Add four A records, host blank (or `@`):
  - `185.199.108.153`
  - `185.199.109.153`
  - `185.199.110.153`
  - `185.199.111.153`
- Add a CNAME: host `www` › `YOUR-USERNAME.github.io`
- Add the GitHub verification TXT record if you did step 2.7
- **Leave all mail records alone** (MX, SPF TXT, the livemail DKIM CNAMEs, mail/smtp/webmail A records).

**3b. Name servers (kmelkes.co.uk › Domain Name › Update Name Servers)**

- Select **Default name servers** (ns1/ns2/ns3.livedns.co.uk). Save.

Changes usually show within a few hours; allow up to 48.

## 4. Finish

1. Once `https://kmelkes.co.uk` shows the new site, go to GitHub Settings › Pages and tick **Enforce HTTPS** (the certificate can take up to a day to appear).
2. Check `kmelkes.co.uk` and `www.kmelkes.co.uk` both work.
3. Then cancel/let lapse the Wix plan. Before 29 December, check the Wix inbox for any unanswered contact-form messages.

## Editing later

- Text: edit the HTML file in GitHub (pencil icon) and commit. Live in about a minute.
- Images: upload into `images/` with the same filename to replace one.
- Old Wix addresses (`/about`, `/editor-services`, `/contact`) redirect to the matching section of the new site, so old links in bios and listings still work. Anything else shows `404.html`.
