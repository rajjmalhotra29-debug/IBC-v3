# K C Mehta — IBC Deal Desk · Go-Live Package

This package contains everything to put your IBC deal-origination service online. It is split into **two folders that go to two different places.**

```
.
├── public-site/         →  PUBLIC website. Safe to publish on GitHub Pages.
│   ├── index.html              landing page
│   ├── ibc-watch.html          free public tool (live IBBI list)
│   ├── ibc_listings.json       public listings feed (no client data)
│   ├── scrape_public.py        daily public-only IBBI scraper
│   ├── requirements.txt
│   └── .github/workflows/ibc-watch.yml
│
├── app-private/         →  CONFIDENTIAL. Private repo + login only.
│   ├── jarvis.html             the subscriber dashboard
│   ├── opportunities.json      matched targets (CONTAINS CLIENT NAMES)
│   ├── jarvis_pipeline.py      scraper + matcher (your IP)
│   ├── seen.json               new-target memory (starts empty)
│   ├── requirements.txt
│   ├── READ_FIRST_CONFIDENTIAL.txt
│   └── .github/workflows/jarvis.yml
│
└── README.md            (this file)
```

---

## ⚠️ Read this first — the confidentiality split

The two folders are **not** uploaded to the same place.

- **`public-site/` is public.** It only ever shows the IBBI public register — no client names, no matching. Publish it freely.
- **`app-private/` is confidential.** It contains your client names, the matched opportunities, and your matching logic, and it reads your client master. It must live in a **private** repository and be served to subscribers **behind a login**. **Never** publish it, and **never** commit `KCM_IBC_Client_Master.xlsx` to a public repo.

Putting the Jarvis app on a public site would expose your entire client list and matching intelligence to competitors. Keep the two apart.

---

## A. Publish the public site (~15 minutes)

1. Create a new GitHub repository (public is fine) — e.g. `kcm-ibc-watch`.
2. Upload **everything inside `public-site/`** to the repo root: `index.html`, `ibc-watch.html`, `ibc_listings.json`, `scrape_public.py`, `requirements.txt`, and the `.github` folder.
3. **Settings → Pages → Deploy from a branch → `main` / `/root`.** Your site goes live at `https://<you>.github.io/<repo>/`.
4. **Set your contact email.** In `index.html` and `ibc-watch.html`, search-replace `ibc@kcmehta.com` with the real address that should receive "Request access" enquiries.
5. **(Optional) Keep it fresh automatically.** The included Action (`.github/workflows/ibc-watch.yml`) scrapes the IBBI register each morning and updates `ibc_listings.json`. It runs on schedule once the repo exists; or trigger it once from the **Actions** tab. Until then, the site shows the snapshot bundled in `ibc_listings.json`.

That's the public funnel live: the landing page and the free IBC Watch tool, with "Request access" pointing prospects to you.

---

## B. Deploy the Jarvis app — PRIVATE (~30 minutes)

1. Create a **separate, PRIVATE** GitHub repository — e.g. `kcm-jarvis`.
2. Upload **everything inside `app-private/`** to it.
3. **Add your client master:** upload `KCM_IBC_Client_Master.xlsx` to this private repo's root. (It lives here and nowhere public.)
4. **(Alerts) Wire Teams/Outlook.** Build a Power Automate flow with a *"When an HTTP request is received"* trigger followed by a Teams post and/or Outlook email; copy the trigger URL into a repo secret named **`ALERT_URL`** (Settings → Secrets and variables → Actions).
5. **Run the pipeline once** from the Actions tab to verify. The Action (`.github/workflows/jarvis.yml`) then runs daily: scrape → match → refresh `opportunities.json` → alert new fits only.
6. **Serve `jarvis.html` to subscribers behind authentication** — e.g. an access-controlled static host, or private hosting with a login. `jarvis.html` reads the co-located `opportunities.json` automatically (no extra config), defaults to the **days-to-bid** sort, and shows the Form-G tracker, financial snapshot, and stage flags for every matched target.

---

## Go-live checklist

- [ ] `public-site/` uploaded and GitHub Pages enabled — site is live
- [ ] Contact email replaced in both public pages
- [ ] (optional) IBC Watch Action run once
- [ ] **Separate private** repo created, `app-private/` uploaded
- [ ] Client master added to the private repo
- [ ] `ALERT_URL` secret set (for Teams/Outlook alerts)
- [ ] Jarvis Action run once — `opportunities.json` refreshed
- [ ] `jarvis.html` served behind authentication

---

## Notes

- **Data is real.** Everything comes from the IBBI public register; nothing is fabricated. "Days to bid" is an *estimate* of runway to each target's Form G / EoI window, derived from the ~75-day timeline; it sharpens to the exact deadline once Form G publishes. Detailed ₹ financials still require a paid MCA / Probe42 / Tofler feed — that's separate from this automation.
- **The one fragile point** is the IBBI page layout. Both scrapers parse its public HTML table; if IBBI changes that layout, the scraper needs a small tweak.
- **Cost.** GitHub Pages and Actions are free at this volume (~1 run/day). Power Automate is part of your Microsoft 365. No AI or API keys are used.
