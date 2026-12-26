# Job Tracker

**A free macOS job search app. Version 1.0.1 (test release).**

![Job Tracker for Mac: searches public company career pages and fills in applications before you send them](assets/job-tracker-launch-hero.png)

Job Tracker searches public company career pages (Greenhouse, Ashby, Lever, and more) for openings that fit your titles and rules, fills in and submits applications, and lets you choose how it applies. To start, you see every answer before anything is sent.

> **Release scope:** This repository hosts the compiled macOS app package. The release tag is `v1.0.0` and it hosts the current `1.0.1` test build as `Job-Tracker-1.0.1-mac.zip` (the tag name stays `v1.0.0` so existing links keep working). The zip contains `Job Tracker.app` and `READ ME FIRST.txt`. No Python source code is included in this repository or in the download.

## Download

Go to [Releases](https://github.com/joshuakim-studio/job-tracker/releases/tag/v1.0.0) and download [`Job-Tracker-1.0.1-mac.zip`](https://github.com/joshuakim-studio/job-tracker/releases/download/v1.0.0/Job-Tracker-1.0.1-mac.zip) (about 53 MB; about 195 MB once unzipped).

The zip contains:

- `Job Tracker/Job Tracker.app` (compiled macOS app, version 1.0.1)
- `Job Tracker/READ ME FIRST.txt` (quick start notes)

Also on Gumroad as pay what you want ($0+): [loomway.gumroad.com/l/mac-job-tracker](https://loomway.gumroad.com/l/mac-job-tracker).

## What changed in 1.0.1

- Job Tracker no longer opens at login by default. It only does if you tick "Open Job Tracker when you log in" on the last page of setup or in Settings, so macOS no longer shows the "can run in the background" notice that 1.0.0 triggered.
- The last page of setup now includes that "Open Job Tracker when you log in" switch, and it saves as soon as you tick or clear it. The hint under the switch now says the app stays in the menu bar and that your Mac may tell you it can run in the background.
- The build script now stops if the app is open from app/dist, and 1,563 automated tests pass on this build.
- Same features, same requirements.

## Requirements

- A Mac with an Apple chip (M1 or newer)
- macOS 27
- An internet connection

Windows and Linux are not supported. This is a test version for Apple silicon Macs.

## How to open it the first time (unsigned app)

This test version is not checked by Apple yet, so your Mac will stop it once. Only go on if you trust the person who gave it to you.

1. Double-click `Job-Tracker-1.0.1-mac.zip` to unzip it (or in Terminal: `tar -xf Job-Tracker-1.0.1-mac.zip`), then drag **Job Tracker** into your **Applications** folder.
2. Double-click **Job Tracker** in Applications. Your Mac says it can't check the app. Close that message (do not choose Move to Trash).
3. Open **System Settings**, then **Privacy & Security**. Scroll down to the message about Job Tracker and click **Open Anyway**. Enter your Mac password if asked, then click **Open Anyway** again.
4. Open **Job Tracker** again and follow the setup.

The first time, it also downloads the browser it fills in forms with.

Terminal shortcut (optional): `xattr -dr com.apple.quarantine "/Applications/Job Tracker.app"`

## What it does

- Searches public company career pages (Greenhouse, Ashby, Lever, and more) and filters openings to match your titles and rules. 151 US employers are preloaded in **Settings > Job search**, and you can add or remove companies.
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

- What you enter stays on your Mac, except what goes on the applications you send and to services you choose to connect.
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

- **[Ink & Grid: Interactive Resume Template](https://loomway.gumroad.com/l/ink-and-grid-framer-resume)** (Framer + Print PDF): a Swiss editorial web resume with a case study drawer, light and dark themes, and a one-page print PDF. $34.
- **[Custom Order & Production OS](https://loomway.gumroad.com/l/custom-order-production-os)** (Notion template for custom and handmade shops): order pipeline, proof approval, inventory, and customer message templates. $15+.
- **[Seller Profit & Inventory OS](https://loomway.gumroad.com/l/seller-profit-inventory-os)** (Excel and Google Sheets for Etsy and Shopify sellers): paste raw order CSV exports, get real profit, fees, COGS, and stock alerts. $12+.

See everything at [loomway.gumroad.com](https://loomway.gumroad.com).
