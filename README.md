# Job Tracker

**A free macOS job search app. Version 1.1.2 (test release).**

![Job Tracker for Mac: searches public company career pages and fills in applications before you send them](assets/job-tracker-launch-hero.png)

Job Tracker searches public company career pages (Greenhouse, Ashby, Lever, and more) for openings that fit your titles and rules, fills in and submits applications, and lets you choose how it applies. To start, you see every answer before anything is sent.

> **Release scope:** This repository hosts the compiled macOS app package. The latest release is `v1.1.2`, hosting `Job-Tracker-1.1.2-mac.zip` (70,596,298 bytes, sha256 `05f85fcf33ae1c9de090ebc23939902bbf2aa55b77f470529563096bb5d4881c`). The zip contains `Job Tracker.app` and `READ ME FIRST.txt`. No Python source code is included in this repository or in the download.

## Download

Go to [Releases](https://github.com/joshuakim-studio/job-tracker/releases/tag/v1.1.2) and download [`Job-Tracker-1.1.2-mac.zip`](https://github.com/joshuakim-studio/job-tracker/releases/download/v1.1.2/Job-Tracker-1.1.2-mac.zip) (70,596,298 bytes, about 70.6 MB).

The zip contains:

- `Job Tracker/Job Tracker.app` (compiled macOS app, version 1.1.2)
- `Job Tracker/READ ME FIRST.txt` (quick start notes)

Also on Gumroad as pay what you want ($0+): [loomway.gumroad.com/l/mac-job-tracker](https://loomway.gumroad.com/l/mac-job-tracker).

## What is new in 1.1.2

- **8,155 public company career pages** (Greenhouse, Ashby, Lever, plus Himalayas, Jobicy, and Remote OK), fixing a duplicate count bug where the sidebar previously showed 8,299.
- **Update notification banner:** Checks GitHub Releases at most once every 24 hours (and via **Settings > App > Check for updates**). Shows a non-blocking banner with **Open download page** and **Dismiss**. Nothing is downloaded or installed silently.
- **In-app feedback button and one-time prompt:** Adds a permanent **Send feedback** button in **Settings > App** (opens an anonymous Google Form in your browser), plus a one-time non-blocking prompt shown 3 days after first start and after at least 1 application sent.
- **macOS 14 or later support** on Apple Silicon Macs (every bundled component declares macOS 14 support; tested on macOS 27).
- **Clearer privacy wording:** Uses "No tracking. Your resume and answers are stored on your Mac. They leave it only when you apply or use a service you connect."
- **1,759 automated tests pass** across both build setups, with zero private strings found.

## Requirements

- A Mac with an Apple chip (M1 or newer)
- macOS 14 or later (every bundled component declares macOS 14 support; tested on macOS 27)
- An internet connection

Windows and Linux are not supported. This is a test version for Apple silicon Macs.

## How to open it the first time (unsigned app)

This test version is not checked by Apple yet, so your Mac will stop it once. Only go on if you trust the person who gave it to you.

1. Double-click `Job-Tracker-1.1.2-mac.zip` to unzip it (or in Terminal: `tar -xf Job-Tracker-1.1.2-mac.zip`), then drag **Job Tracker** into your **Applications** folder.
2. Double-click **Job Tracker** in Applications. Your Mac says it can't check the app. Close that message (do not choose Move to Trash).
3. Open **System Settings**, then **Privacy & Security**. Scroll down to the message about Job Tracker and click **Open Anyway**. Enter your Mac password if asked, then click **Open Anyway** again.
4. Open **Job Tracker** again and follow the setup.

The first time, it also downloads the browser it fills in forms with.

Terminal shortcut (optional): `xattr -dr com.apple.quarantine "/Applications/Job Tracker.app"`

## What it does

- Searches public company career pages (Greenhouse, Ashby, Lever, and more) and filters openings to match your titles and rules. 8,155 public company career pages (Greenhouse, Ashby, Lever, and more) are searchable, plus remote boards (Himalayas, Jobicy, Remote OK) and optional connected sources (Google Jobs via your own SerpApi key, USAJOBS).
- Fills in and submits job applications for you. You choose how it applies:
  - **Show me every answer first** (default): it fills in the form and shows you each answer. Nothing is sent until you press Send application.
  - **Send when I press Apply**: you press Apply on a job, and it is filled in and sent without another check.
  - **Send strong matches without asking**: jobs that match well are applied to on their own. Everything else still waits for you.
- Never asks for your Social Security number, date of birth, or bank details.
- Leaves login-gated job sites (such as LinkedIn or Indeed) and "I'm not a robot" checks (CAPTCHAs) to you.
- Keeps running in the menu bar after setup. You can set it to open when you log in and to keep your Mac awake while it is plugged in (Settings > App).
- AI is optional and off until you add your own key.
- Stores what you enter on your Mac. Delete everything it keeps: **Settings > Your data > Delete all my data**.

The first-time setup walks you through your resume, your contact details, work authorization and common questions, the job titles you want, and how to apply.

## Preview

**Sample data shown; the four fictional companies are not customers or partners.**

**Search and match.** Job matches from public company career pages, with location, pay range, match score, and Apply, Skip, and Open posting buttons.

![Search and match screen with sample job listings](assets/job-tracker-feature-search.png)

**Review before sending.** In the default review mode, every pre-filled answer and a live form preview appear before you press Send application.

![Review before sending screen with a pre-filled application and live form preview](assets/job-tracker-feature-review.png)

## Privacy and safety

- No tracking. Your resume and answers are stored on your Mac. They leave it only when you apply or use a service you connect.
- **Send feedback (optional):** Opens an anonymous Google Form in your browser and sends nothing itself. The form does not ask for your name or email address. Google sees your internet address.
- **Update check:** Checks GitHub Releases for the newest version number at most once a day, or when you press **Check for updates**. Nothing about you, your resume, or how you use the app is sent. GitHub sees your internet address.
- Job Tracker fills in and sends real applications in your name. Start with the default setting, **Show me every answer first**, and only apply to jobs you actually want.
- You are responsible for following each career site's terms and for the accuracy of everything you submit.
- Job Tracker is not affiliated with Greenhouse, Ashby, Lever, or any other job board. Company names in the starter list are public information from public job boards.
- Provided "as is", without warranty of any kind. See LICENSE for full terms.

## License

MIT License. See [LICENSE](LICENSE).

Third-party components bundled inside the app remain under their own licenses. You can read them in the app under **Settings > App > Open-source licenses**.

---

## More from Loomway Studio

Job Tracker is free. If it helped you, these paid templates from the same studio keep the lights on:

- **[Ink & Rule: Interactive Resume Template](https://loomway.gumroad.com/l/ink-and-grid-framer-resume)** (Framer + Print PDF): a Swiss editorial web resume with a case study drawer, light and dark themes, and a one-page print PDF. $19.
- **[Custom Order & Production OS](https://loomway.gumroad.com/l/custom-order-production-os)** (Notion template for custom and handmade shops): order pipeline, proof approval, inventory, and customer message templates. $15+.
- **[Seller Profit & Inventory OS](https://loomway.gumroad.com/l/seller-profit-inventory-os)** (Excel and Google Sheets for Etsy and Shopify sellers): paste raw order CSV exports, get real profit, fees, COGS, and stock alerts. $12+.

See everything at [loomway.gumroad.com](https://loomway.gumroad.com).
