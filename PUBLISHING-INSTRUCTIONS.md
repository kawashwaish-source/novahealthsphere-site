# Nova Health Sphere — Publishing Guide

This folder contains your complete website:
- `index.html` — the single-page site
- `logo.png` — your logo (referenced by the HTML)

You also need to add **one photo** before publishing (see Step 1 below).

---

## STEP 1 — Add your photo from Adobe Stock

The site has a placeholder in the "About" section for one hero photo. Recommended Adobe Stock searches (paste these into stock.adobe.com):

**Top picks for the About section** (vertical/portrait orientation, 4:5 ratio works best):
1. **"diverse healthcare leadership team meeting"** — a multicultural team of clinicians + executives collaborating around a table
2. **"healthcare strategy consultation"** — professionals reviewing data/screens with a hospital setting visible
3. **"hospital executive boardroom diverse"** — formal but warm leadership setting
4. **"physician consultant discussion modern hospital"** — one expert in conversation, less staged

**What to look for:**
- Real-looking people (not overly stock-photo perfect)
- Natural lighting, blues/teals or neutral tones (pairs with your brand)
- People in business attire — not scrubs-only — to signal consulting + clinical
- Wide enough to crop to portrait orientation

Once you have it:
1. Save it as `about-photo.jpg` in the site folder (same folder as `index.html`)
2. The placeholder text will automatically disappear and your photo will show

**Optional second photo:** If you want a hero background image too, let me know and I'll add that section to the HTML.

---

## STEP 2 — Why NOT Google Sites (and what to do instead)

Google Sites is free, but it has real limitations for your situation:
- It heavily restricts custom HTML/CSS — only allowing small "embed" blocks
- The custom domain setup works but is more fragile than the alternatives
- You'd lose most of the design polish in this build

**My recommendation: Cloudflare Pages.** It's free forever, supports your custom domain perfectly, gives you automatic HTTPS, and is faster than Google Sites. **Total cost: $0/year.**

Alternative free options if you prefer them:
- **Netlify** — equally good, drag-and-drop deployment
- **GitHub Pages** — free, but requires a GitHub account

---

## STEP 3 — Publish on Cloudflare Pages (recommended, ~15 minutes)

### 3a. Create the account
1. Go to **https://dash.cloudflare.com/sign-up** and create a free account
2. Verify your email

### 3b. Upload the site
1. In the Cloudflare dashboard, go to **Workers & Pages** in the left sidebar
2. Click **Create** → **Pages** tab → **Upload assets**
3. Project name: `novahealthsphere` (this becomes your temporary URL: `novahealthsphere.pages.dev`)
4. Drag the entire `novahealthsphere-site` folder (containing `index.html`, `logo.png`, and `about-photo.jpg`) into the upload box
5. Click **Deploy site**

Within 60 seconds, your site is live at `https://novahealthsphere.pages.dev`. Check it on your phone too.

### 3c. Connect your custom domain (novahealthsphere.com)

You currently have the domain at Squarespace. You have two paths:

**Path A — Keep DNS at Squarespace (easier, faster):**
1. In Cloudflare Pages, open your project → **Custom domains** → **Set up a custom domain**
2. Enter `novahealthsphere.com` and follow the prompts
3. Cloudflare will give you DNS records (a CNAME and/or A record)
4. Log into Squarespace → **Settings** → **Domains** → click `novahealthsphere.com` → **DNS Settings**
5. Add the records Cloudflare gave you (delete old records pointing to Squarespace's website if any)
6. Repeat for `www.novahealthsphere.com`
7. Wait 15 min – 24 hours for DNS to propagate

**Path B — Move DNS to Cloudflare (recommended long-term, more reliable):**
1. In Cloudflare dashboard, click **+ Add a site** at the top
2. Enter `novahealthsphere.com`, choose the Free plan
3. Cloudflare scans existing records and shows you nameservers like `xxx.ns.cloudflare.com`
4. Log into Squarespace → **Settings** → **Domains** → `novahealthsphere.com` → **Advanced Settings** → **Nameservers**
5. Replace Squarespace's nameservers with the Cloudflare ones
6. Wait for activation email from Cloudflare (usually 1–24 hours)
7. Once active, go to your Pages project → **Custom domains** → add `novahealthsphere.com` and `www.novahealthsphere.com` — it'll be one-click

After this, **HTTPS is automatic** and **free forever**.

---

## STEP 4 — Make the contact form actually work

The form currently points to a placeholder (`YOUR_FORM_ID`). To make it functional:

1. Go to **https://formspree.io** and sign up free (free tier = 50 submissions/month)
2. Create a new form, name it "Nova Health Sphere Contact"
3. Set the destination email to `email@novahealthsphere.com` (or your real email)
4. Formspree gives you a URL like `https://formspree.io/f/xpzgkrwq`
5. Open `index.html`, search for `YOUR_FORM_ID`, and replace `https://formspree.io/f/YOUR_FORM_ID` with your actual Formspree URL
6. Re-upload to Cloudflare Pages (drag the updated folder over)

**Alternatives if you outgrow Formspree:** Web3Forms (free, unlimited), Basin, or a Squarespace form embed.

---

## STEP 5 — Set up the contact email (email@novahealthsphere.com)

If you don't already have that email working: I'd suggest **Cloudflare Email Routing** (free) which forwards `email@novahealthsphere.com` to your personal Gmail/Outlook. Or use **Google Workspace** ($6/mo) for a full hosted email.

Setup for free Cloudflare Email Routing (requires Path B above — DNS at Cloudflare):
1. In Cloudflare dashboard → **Email** → **Email Routing** → **Get started**
2. Add a route: `email@novahealthsphere.com` → forwards to your personal email
3. Verify your destination email
4. Cloudflare adds the MX records automatically

---

## STEP 6 — Future updates

To update text or images later:
1. Open `index.html` in any text editor (VS Code, Notepad++, even Notepad)
2. Make changes
3. Drag the updated folder back to Cloudflare Pages → **Create deployment**
4. Live in ~30 seconds

Or send me the changes and I'll produce a new file for you.

---

## What I'd recommend adding later

These aren't necessary for launch, but would strengthen the site:
- **2–3 client logos or testimonials** (huge trust signal for B2B consulting)
- **Brief leader bios** — yours as principal, plus a short note on the advisor network
- **One case study or anonymized engagement summary**
- **Insights / thought-leadership section** if you write articles
- **LinkedIn link** in the footer

When you're ready, just send the content and I'll integrate it.

---

## Quick troubleshooting

- **Logo looks pixelated?** Replace `logo.png` with a higher-res version (ideally 1024px+ wide). Keep the filename exactly `logo.png`.
- **About photo not showing?** Make sure it's named exactly `about-photo.jpg` (case-sensitive on most hosts) and in the same folder as `index.html`.
- **Custom domain not working after 24 hours?** DNS propagation issue — message me and I'll help diagnose.

---

**You're ready to launch.** Total time from this point: roughly 20–30 minutes including domain setup.
