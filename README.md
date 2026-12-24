# MyWalletTracker

A personal wallet recovery and QR tracking system. Attach unique QR codes to your wallets — when someone finds a lost wallet and scans the code, they can securely contact you without ever seeing your private contact information.

## Features

- **Unique QR Codes** — Each wallet gets its own unguessable QR code
- **Private Recovery** — Finders contact you through a secure form; your phone/email/address never exposed
- **Scan Tracking** — See when and how often each wallet's QR code is scanned
- **Message Management** — View all recovery messages with read/unread status
- **Multiple Wallets** — Manage as many wallets as you need
- **Secure by Design** — Row Level Security, secure database functions, no service keys in frontend

## Tech Stack

- HTML5, CSS3, Vanilla JavaScript (ES6+)
- Supabase (PostgreSQL + Auth)
- Netlify (deployment)
- QRCode.js (QR generation)

## Quick Start

### 1. Create a Supabase Project

1. Go to [supabase.com](https://supabase.com) and create a new project
2. Wait for the project to be ready (1-2 minutes)
3. Go to **Settings → API** and copy:
   - **Project URL** (e.g., `https://abcdefgh.supabase.co`)
   - **Anon/Public Key** (starts with `eyJ...`)

### 2. Set Up the Database

1. In Supabase, go to **SQL Editor**
2. Click **New Query**
3. Copy the entire contents of `database/schema.sql` and paste it
4. Click **Run** (or press Ctrl/Cmd + Enter)
5. You should see "Success. No rows returned" — the schema is created

### 3. Configure the Application

1. Copy `.env.example` to `.env` (or create a new `.env` file):
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` and add your Supabase credentials:
   ```env
   SUPABASE_URL=https://your-project.supabase.co
   SUPABASE_ANON_KEY=your-anon-key-here
   ```

3. Open `js/config.js` and replace the placeholder values with your actual credentials:
   ```javascript
   const SUPABASE_URL = 'https://your-project.supabase.co';
   const SUPABASE_ANON_KEY = 'your-anon-key-here';
   ```

### 4. Create Your Owner Account

Since there's no public registration, create your account directly in Supabase:

1. Go to **Authentication → Users** in Supabase Dashboard
2. Click **Add User → Invite User**
3. Enter your email and a strong password
4. **Important**: Uncheck "Auto Confirm User" if you want to confirm via email, or leave checked for instant access
5. Click **Invite User**

### 5. Run Locally

You need a local web server (ES modules don't work with `file://` protocol).

**Option A: VS Code Live Server** (easiest)
1. Open the `MyWalletTracker` folder in VS Code
2. Install "Live Server" extension
3. Right-click `index.html` → "Open with Live Server"

**Option B: Python**
```bash
cd MyWalletTracker
python -m http.server 8000
# Open http://localhost:8000
```

**Option C: Node.js**
```bash
cd MyWalletTracker
npx serve
# Open the URL shown
```

### 6. Test the Application

1. Open the landing page
2. Click "Access Dashboard" or go to `login.html`
3. Sign in with the account you created in Supabase
4. You should see the dashboard

## Using the Dashboard

### Add a Wallet
1. Go to **My Wallets** in the sidebar
2. Click **Add Wallet**
3. Enter:
   - **Wallet Name** — e.g., "Everyday Wallet", "Travel Wallet"
   - **Recovery Message** — What finders will see (e.g., "Please call me at 555-0199. Reward offered!")
   - **Active** — Toggle on/off (inactive wallets won't show recovery page)
4. Click **Save Wallet**

### View & Download QR Code
1. In **My Wallets**, click the QR code icon (square) for any wallet
2. A modal opens showing the QR code and recovery URL
3. Click **Download PNG** to save a high-quality image
4. Click **Copy URL** to copy the recovery link

### Print QR Codes
- Print the downloaded PNG files on sticker paper or regular paper
- Cut out and attach to your wallets (tape, laminate, or use a label maker)
- Recommended size: at least 2.5cm × 2.5cm (1" × 1") for reliable scanning

### View Scan History
- **Overview** — Shows total wallets, scans, messages, and recent activity
- **Scan History** — Complete list of every scan with timestamps
- **Messages** — All recovery messages with finder details

## Deploy to Netlify

### Option A: Drag & Drop (Quickest)
1. Run a production build (just copy files — no build step needed)
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
3. Drag the entire `MyWalletTracker` folder to the drop zone
4. Your site is live at a random `.netlify.app` URL

### Option B: Git Integration (Recommended)
1. Push your project to GitHub/GitLab/Bitbucket
2. In Netlify, click **Add New Site → Import from Git**
3. Connect your repository
4. Build settings:
   - **Build command**: (leave empty)
   - **Publish directory**: `.` (root)
5. Add environment variables in **Site Settings → Environment Variables**:
   - `SUPABASE_URL` = your project URL
   - `SUPABASE_ANON_KEY` = your anon key
6. Deploy

### Option C: Netlify CLI
```bash
npm install -g netlify-cli
cd MyWalletTracker
netlify deploy --prod
```

## How the Recovery System Works

```
┌─────────────┐     Scan QR      ┌──────────────────┐
│   Finder    │ ───────────────▶ │  Recovery Page   │
│  (stranger) │                  │  (recovery.html) │
└─────────────┘                  └────────┬─────────┘
                                          │
                              ┌───────────┴───────────┐
                              ▼                       ▼
                      ┌───────────────┐       ┌───────────────┐
                      │  See Message  │       │  Submit Form  │
                      │  (your text)  │       │  (name, msg)  │
                      └───────────────┘       └───────┬───────┘
                                                      │
                              ┌───────────────────────┘
                              ▼
                      ┌───────────────┐
                      │  Database     │
                      │  (messages)   │
                      └───────┬───────┘
                              │
                              ▼
                      ┌───────────────┐
                      │  Your         │
                      │  Dashboard    │
                      └───────────────┘
```

### What the Finder Sees
- Your **display name** (from Supabase profile)
- The **wallet name** (e.g., "Everyday Wallet")
- Your **custom recovery message**
- A **Contact Owner** button
- A secure form (name optional, contact optional, message required)

### What the Finder NEVER Sees
- ❌ Your phone number
- ❌ Your email address
- ❌ Your home address
- ❌ Your dashboard
- ❌ Other wallets
- ❌ Scan history
- ❌ Other messages

### What You See in Dashboard
- ✅ All your wallets
- ✅ Scan counts per wallet
- ✅ Full scan history with timestamps
- ✅ All recovery messages with finder details
- ✅ Read/unread status
- ✅ QR codes for printing

## Security Architecture

### Database Security (Row Level Security)
| Table | Owner Access | Public Access |
|-------|-------------|---------------|
| profiles | Read/Write own | None |
| wallets | Full CRUD | Read active only (limited fields) |
| scans | Read own wallets | Insert via secure function |
| messages | Full CRUD | Insert via secure function |

### Secure Database Functions
- `record_scan(wallet_id)` — Validates wallet exists & is active, then inserts scan
- `submit_recovery_message(wallet_id, name, contact, message)` — Validates wallet & message, inserts message
- `get_wallet_for_recovery(wallet_id)` — Returns only public-safe fields

### No Secrets in Frontend
- Only the **anon/publishable key** is in the browser (safe by design)
- **Service role key** never leaves Supabase dashboard
- All sensitive operations go through RLS-protected functions

## Project Structure

```
MyWalletTracker/
├── index.html          # Landing page
├── login.html          # Authentication
├── dashboard.html      # Private dashboard
├── recovery.html       # Public recovery page
├── css/
│   └── style.css       # All styles
├── js/
│   ├── config.js       # Supabase config
│   ├── auth.js         # Authentication
│   ├── dashboard.js    # Dashboard logic
│   └── recovery.js     # Recovery page logic
├── database/
│   └── schema.sql      # Complete DB schema + RLS
├── assets/
│   └── images/         # (empty — for your assets)
├── .env.example        # Template for credentials
├── .gitignore
└── README.md
```

## Troubleshooting

### "Supabase client not configured"
- Check `js/config.js` has your actual URL and anon key
- Make sure you're running via a web server (not `file://`)

### "Failed to load dashboard data"
- Verify your Supabase project is active
- Check the anon key is correct (not service role key)
- Open browser DevTools → Console for detailed errors

### QR codes not generating
- Check browser console for errors
- Ensure `qrcode.min.js` loads (check Network tab)
- Try a different browser

### "Wallet not found" on recovery page
- Wallet ID in URL must match exactly (case-sensitive UUID)
- Wallet must be **Active** in dashboard
- Check the wallet wasn't deleted

### RLS Policy Errors
- Ensure you ran the full `schema.sql` including policies
- Check you're logged in as the wallet owner in dashboard
- Verify `auth.uid()` matches `owner_id` in wallets table

## Customization

### Change Colors
Edit CSS variables in `css/style.css`:
```css
:root {
    --accent: #10b981;        /* Emerald green */
    --accent-hover: #059669;  /* Darker green */
    --bg-primary: #ffffff;    /* White background */
    --text-main: #0f172a;     /* Near-black text */
}
```

### Modify Recovery Message Template
Edit the default in `schema.sql`:
```sql
recovery_message TEXT NOT NULL DEFAULT 'Your custom default message here',
```

## License

Personal use only. Not for commercial distribution.

## Support

This is a personal project. For issues:
1. Check the troubleshooting section above
2. Review browser DevTools console
3. Verify Supabase dashboard for database/auth issues

---

**Built with ❤️ for personal wallet security**