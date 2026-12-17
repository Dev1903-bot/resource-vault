# Resource & Video Vault

A lightweight, serverless, mobile-first **Video & Website Reference Vault** built with **HTML/CSS/JS**, **Google Sheets**, and **Google Apps Script**.

It runs 24/7 for free on GitHub Pages, works offline as an installable app (PWA) on both **Android** and **Windows PC**, and stores all your saved links safely inside your own private Google Sheet—protected by a personal **Secret PIN**.

---

## Features

- **Smart Filtering & Search:** Filter by **Category**, **Platform/Source** (`YouTube`, `Instagram`, `Website`, `GitHub`), and exact-match **Tags** (case-insensitive deduplication), plus instant substring search across titles, notes, and tags.
- **Auto Title & Platform Detection:** Paste any URL and tap **Auto Title** to automatically fetch the title via `noembed.com` and detect the platform.
- **Duplicate URL Guard:** Flags duplicate links even if they contain tracking parameters (`?si=`, `utm_`, etc.) and jumps straight to the existing card.
- **Optional Timestamps & Notes:** Add quick notes or video timestamps per link (auto-enabled for coding/3D categories).
- **Optional Thumbnails & Favicons:** Toggle YouTube video thumbnails and website favicons per card.
- **One-Tap Copy Link:** Mobile- and desktop-compatible clipboard copy with fallback support for local/non-HTTPS contexts.
- **Multi-User Sheet Switcher (`⚙️`):** Anyone can connect their own private Google Sheet URL right from the app without editing code.
- **Private PIN Lock:** Every `doGet` and `doPost` call verifies your personal `SECRET_KEY` so no one else can read or edit your Google Sheet.
- **Installable PWA:** Add to your phone's home screen or Windows PC taskbar with instant `localStorage` caching.

---

## How to Set Up & Use Personally (Free)

### Step 1: Create Your Private Google Sheet

1. Go to [Google Sheets](https://sheets.google.com) and create a new spreadsheet named **`Resource Vault`**.
2. Keep the bottom sheet tab named **`Sheet1`**.
3. In **Row 1**, add these exact 8 column headers:

| A | B | C | D | E | F | G | H |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `ID` | `Title` | `Category` | `Platform` | `URL` | `Tags` | `Notes` | `ShowPreview` |

---

### Step 2: Deploy the Google Apps Script (`Code.gs`)

1. Inside your Google Sheet, click **Extensions > Apps Script**.
2. Delete existing code and paste the `Code.gs` script.
3. On **line 2**, replace `MY_SECRET_PIN` with your own private PIN/password:
   ```javascript
   const SECRET_KEY = "YOUR_PRIVATE_PIN";
   ```
4. Press `Ctrl + S` to save.
5. Click **Deploy > New deployment**:
   - Type: **Web app**
   - Execute as: **Me**
   - Who has access: **Anyone** *(Required for browser `fetch()` requests; your `SECRET_KEY` protects the data.)*
6. Authorize access and copy the generated **Web app URL** (ends with `/exec`).

---

### Step 3: Host on GitHub Pages (or Connect to an Existing App)

- **Option A — Use Your Own GitHub Pages Copy:**
  1. Fork or upload `index.html`, `manifest.json`, `sw.js`, and `icon.png` to your own GitHub repository.
  2. Open `index.html`, paste your `/exec` URL into `DEFAULT_API_URL` (without `?key=...`), and commit.
  3. Go to **Settings > Pages**, set Branch to **`main`** and **`/ (root)`**, and click **Save**.
- **Option B — Use the Shared App Link (Zero Code):**
  1. Open the live app link, tap **`⚙️`**, paste your personal `/exec` URL, and tap **Save & Connect**.

---

### Step 4: Install as an App on Phone & PC

- **Android Phone (Chrome):** Open your live URL > tap **`⋮`** > **Add to Home screen** > **Install**. Enter your Secret PIN to unlock.
- **Windows PC (Chrome or Edge):** Open your live URL > click the **Install icon** in the address bar > **Install**. Enter your Secret PIN to unlock.

---

## Managing & Troubleshooting

- **Forgot Your PIN?** Open your Google Sheet > **Extensions > Apps Script** and check line 2 (`const SECRET_KEY = "..."`).
- **Changing Your PIN:** Update `SECRET_KEY` in Apps Script, save (`Ctrl + S`), then click **Deploy > Manage deployments > Edit (pencil) > Version: New version > Deploy**.
- **Updating Files on GitHub:** If your installed app shows an old version or old icon, bump `CACHE_NAME` in `sw.js` (e.g., `vault-app-v3` → `vault-app-v4`), commit, and reinstall/refresh.
- **Locking Your Device:** Tap the **🔒** icon in the top bar to clear the saved PIN from that browser/device.

---

## Logo & License Attribution

This project includes a vector logo icon sourced from **Vecteezy** (`Media icon vector logo design template2.eps`, created **9/10/2023** for **Hridoy Khan**).

Under the **Vecteezy Free License** terms included in this repository (`Vecteezy-License-Information.pdf`):
- Attribution to the author/platform is required when using the resource under the Free License, by adding **"Vecteezy.com"** and linking to **https://www.vecteezy.com** where possible.
- If you prefer to use the logo without attribution, you can upgrade to a **Vecteezy Pro License**.
- Different rules may apply depending on whether the resource is used in a digital project versus a print project, and the **Vecteezy Terms of Use** supersede any summary terms in the license PDF.

**Credit:** Vector logo resource via [Vecteezy.com](https://www.vecteezy.com) (original artwork metadata: *Hridoy Khan*, created 9/10/2023). *Eezy Inc. All rights reserved.*