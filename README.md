# Wedding Invitation: setup guide

A single `index.html` (all CSS and JS inline) plus an `assets/` folder. No backend, no build step, no API keys.

## 1. Edit the details

Open `index.html` and find the **`window.CONFIG`** block (search for `WEDDING CONFIGURATION`). Every name, date, venue, phone number and photo lives there.

- Leave a field `""` or a list `[]` empty and that feature is **hidden**, so no broken links get published.
- Times are local to the venue, 24-hour `"HH:MM"`. Dates are `"YYYY-MM-DD"`. Keep `utcOffset` in step with `timezone` (`Asia/Kolkata` = `"+05:30"`).
- Mark exactly one event `main: true`. It drives the countdown and the "Main ceremony" badge.
- Also edit the `<title>` and `og:` / `description` tags at the top of the file. Chat apps read those tags directly and don't run the config script.

## 2. Asset manifest (`assets/`)

| File | Required? | Notes |
|---|---|---|
| `hero.jpg` (or any name set in `CONFIG.hero.src`) | Optional | Portrait, ~1600×2000, under 400 KB. With no hero image, the page shows the illustrated monogram hero. |
| Gallery photos (names set in `CONFIG.gallery`) | Optional | ~1200 px on the long edge, JPG/WebP, under 250 KB each. Set `width`/`height` to the real pixel size. |
| `preview.jpg` | Recommended | 1200×630 social preview. Put its **absolute** URL in `og:image` after deploying. |
| Music file (e.g. `music.mp3`) | Optional | **Licensed music only.** It never autoplays: guests press play. |
| `hero.jpg`, `gallery-1.jpg` … `gallery-6.jpg` | Replace | **Dummy photos** from Unsplash (free Unsplash License; photographers credited in the page footer). Swap in your own photos with the same names, then clear `photoCredit`. |

A missing image or music file is hidden automatically. Open the browser console to see a list of what's missing or unconfirmed.

## 3. Missing-data checklist (the brief was blank)

All of these currently hold **sample** values:

- [ ] Bride and groom names, name order, monogram
- [ ] Both sets of parents' names (exact spelling and honorifics)
- [ ] City and invitation line
- [ ] Main venue name, full address, Google Maps URL
- [ ] Every function: name, date, start **and end** time, venue, full address, Maps URL, dress code, colours
  - ⚠ Sangeet has **no end time**, so a *proposed* 3-hour slot is used and labelled "End time to be confirmed". Please confirm it.
- [ ] Which functions actually happen (delete unused ones; add extra customs freely)
- [ ] Our Story milestones (approved only), or leave empty to hide the section
- [ ] Hero portrait and gallery photos with alt text and captions
- [ ] Music file (licensed) or leave empty
- [ ] RSVP contact name, WhatsApp number (international format), RSVP deadline
- [ ] Call contacts (name, role, phone), with consent to publish
- [ ] Travel and hotel details, or leave empty
- [ ] Closing family line and blessing text
- [ ] Consent from everyone whose name, photo or number appears

## 4. Preview locally

From this folder:

```powershell
python -m http.server 8000
```

Then open http://localhost:8000. You can also double-click `index.html`, but sharing and the clipboard work best over http.

## 5. Deploy (free static hosting)

Upload `index.html` together with the `assets/` folder to any static host, for example:

- **Netlify Drop**: drag the folder onto app.netlify.com/drop
- **GitHub Pages**: push to a repository, then go to Settings → Pages
- **Cloudflare Pages** or **Vercel**: import the folder or repository

After deploying, set `og:url` and `og:image` to absolute `https://` URLs and re-share the link.

## Notes

- **Privacy:** `noindex` only asks search engines not to list the page. Anyone with the link can still open it, so publish only details everyone has agreed to share.
- **Calendar:** "Google Calendar" opens a draft that the guest saves. `.ics` files download and open in Apple, Outlook or Google Calendar. The page never touches anyone's calendar directly.
- **RSVP:** this opens WhatsApp with a pre-written message, and the guest presses Send. No responses are stored anywhere.
- **Without JavaScript**, guests see the page shell and a short notice, because the content is generated from `CONFIG`.
