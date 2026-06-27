# Deploying Greenfield to greenfield.build

Step-by-step walkthrough to take the site from "files on your laptop" to "live at https://greenfield.build."

**What you'll need:** credit card (~$15 for the domain) and ~30–45 minutes.

---

## Step 1 — Create personal Gmail (free, ~5 min)

This is the **root login** for everything Greenfield. Do NOT reuse your PI Gmail.

1. Go to https://accounts.google.com/signup
2. Name: `Greenfield` / `Build` (or whatever you want)
3. Username: try `greenfield.build@gmail.com`, `ashley.greenfield@gmail.com`, or `greenfieldbuilds@gmail.com`
4. Add a recovery email and phone — important
5. Done. Sign in.

---

## Step 2 — Create GitHub account (free, ~3 min)

1. Go to https://github.com/signup
2. Use your **new** Greenfield Gmail
3. Username: try `greenfield-build`, `abrown-greenfield`, or `greenfieldstudio`
4. Verify your email
5. Skip the "Tell us about yourself" survey (or click through it)

---

## Step 3 — Push the site to GitHub (~3 min)

1. Go to https://github.com/new
2. **Repository name:** `greenfield-site`
3. **Public** (Cloudflare Pages free tier requires public — or upgrade to Pro for private)
4. **Do NOT** check "Initialize with README" — we already have one
5. Click **Create repository**
6. Open WSL terminal and run:

```bash
cd ~/web-business/site
git remote add origin https://github.com/YOUR-USERNAME/greenfield-site.git
git branch -M main
git push -u origin main
```

Replace `YOUR-USERNAME` with whatever you picked in step 2. GitHub will ask you to authenticate — use a Personal Access Token (Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token, give it `repo` permission).

---

## Step 4 — Buy the domain at Cloudflare (~$15, ~5 min)

1. Go to https://dash.cloudflare.com/sign-up
2. Use your **new** Greenfield Gmail
3. Verify email
4. In the dashboard, click **Domain Registration → Register Domains**
5. Search `greenfield.build`
6. Should be ~$15/yr. Click **Purchase**
7. Use your card — registration is instant. DNS is auto-configured.

---

## Step 5 — Deploy with Cloudflare Pages (~3 min)

1. In Cloudflare dashboard, click **Workers & Pages** in the sidebar
2. Click **Create application → Pages → Connect to Git**
3. **Authorize Cloudflare** to read your GitHub
4. Select the `greenfield-site` repo
5. **Project name:** `greenfield-site`
6. **Production branch:** `main`
7. **Framework preset:** None
8. **Build command:** *(leave blank)*
9. **Build output directory:** `/`
10. Click **Save and Deploy**
11. Wait ~1 min. Site goes live at `greenfield-site.pages.dev`

Open that URL — your site should load.

---

## Step 6 — Connect greenfield.build to Pages (~2 min)

1. In the Pages project dashboard, click **Custom domains**
2. Click **Set up a custom domain**
3. Enter `greenfield.build`
4. Click **Continue** then **Activate domain**
5. Cloudflare auto-configures DNS
6. Wait ~5 min for DNS to propagate. Open https://greenfield.build — your site is live with HTTPS.

---

## Step 7 — Email forwarding (~5 min)

1. In Cloudflare dashboard, click your `greenfield.build` domain
2. Sidebar → **Email → Email Routing → Get started**
3. **Destination address:** your Greenfield Gmail. Verify via the email Cloudflare sends.
4. **Routing rules → Create address:**
   - `hello@greenfield.build` → your Gmail
   - `ash@greenfield.build` → your Gmail
   - *(Optional)* Catch-all: everything else → your Gmail
5. **Enable Email Routing** at the top

To send **from** `hello@greenfield.build` in Gmail later:
- Gmail → Settings → Accounts and Import → Send mail as → Add another email
- This needs an SMTP relay (use the Cloudflare guide or set up a free SMTP relay later — not urgent for launch)

---

## Done.

Total spend: **~$15.** Total time: **~30 min.**

You now have:
- ✅ Live site at https://greenfield.build
- ✅ Auto-deploy from GitHub (push to `main` → live in 30 sec)
- ✅ Email at hello@greenfield.build forwarding to your Gmail

---

## After launch — next things to do

| Priority | Task | Why |
|---|---|---|
| Soon | Create a real `og-image.png` (1200×630) and add to repo root | So link previews show a nice image card |
| Soon | Gumroad account | Start selling your first Greenfield app |
| When you have a paying client | TX LLC + EIN + Stripe | Liability protection + invoicing |
| Eventually | Etsy account, social handles | Marketing reach |

## Updating the site after launch

```bash
cd ~/web-business/site
# edit index.html
git add .
git commit -m "describe what changed"
git push
```

Live site updates in ~30 seconds. That's it.
