# Zone Leader Checklist

A website for daily and weekly zone checklists. It runs on **GitHub** (stores the files), **Render** (puts the site online, free, never sleeps) and **Supabase** (database and logins). There's no coding and nothing to install.

## What's in this folder

| File | What it is | What you do with it |
|---|---|---|
| `index.html` | The whole app | Upload to GitHub. |
| `config.js` | Your 2 Supabase keys | Paste the keys in (Step 3), then upload. |
| `favicon.svg` | The small icon in the browser tab | Upload to GitHub. |
| `render.yaml` | Render settings | Upload to GitHub. |
| `supabase-setup.sql` | The only SQL file: creates the database, security rules, all 48 checklist tasks and the admin login **Admin / Admin@123** | Paste into Supabase once (Step 2). Don't upload it. |
| `README.md` | This guide | Upload it if you like. |

## What the app does
- **Login:** a short login ID such as **Admin** or **ramesh**, plus a password.
- **Checklist tab** (everyone):
  - **Daily** and **Weekly** buttons.
  - Columns: Task ID, Description, Responsible Department (Daily only, a dropdown), Frequency, Status (Yes/No/NA) and Remarks.
  - Status is required on every row, and so is the Department on Daily. Remarks are optional.
  - **▼ Filter** opens a popup: Department and Date on Daily, Date only on Weekly.
  - Each new day starts empty. After submitting, that day is locked and saved.
- **Admin only:**
  - **Records:** see, edit or delete every submission, filter by date and download CSV.
  - **Manage Tasks:** add, edit, renumber or switch off tasks, and paste a list from Word or Excel.
  - **Users:** add zone leaders, reset passwords, disable or delete them.
- **Zone leaders** see only the Checklist tab.

---

## Setup (about 15 minutes, once)

### Step 1: Create the Supabase project
1. Go to **supabase.com** and sign in.
2. Click **New project**.
   - Name: `zone-checklist`.
   - Database password: anything. Save it somewhere.
   - Region: **South Asia (Mumbai)**.
3. Click **Create** and wait about 2 minutes.

### Step 2: Create the database
1. Open **SQL Editor**, then **New query**.
2. Open `supabase-setup.sql` in Notepad. Press **Ctrl+A**, then **Ctrl+C**.
3. Paste it into the editor and click **Run**. If Supabase warns about a "destructive operation", click **Run this query**.
4. You should see **Success**.
5. Go to **Authentication → Sign In / Providers → Email**. Turn **OFF** "Confirm email" and click **Save**.
   - Keep "Allow new users to sign up" **ON**. The app itself blocks anyone you haven't added.

### Step 3: Put your keys in `config.js`
1. In Supabase, click **Connect** at the top of the project page.
2. Copy the **Project URL** (`https://....supabase.co`).
3. Copy the **Publishable key** (`sb_publishable_...`). An older **anon public** key (`eyJ...`) also works.
   - Never use the secret or service_role key.
4. Open `config.js` in Notepad, paste the two values between the quotes and save the file.

### Step 4: Upload to GitHub
1. On **github.com**, click **+**, then **New repository**.
2. Name it `zone-leader-checklist`, then click **Create repository**.
3. Click **uploading an existing file**. Drag in `index.html`, `config.js`, `favicon.svg`, `render.yaml` and `README.md`.
4. Click **Commit changes**.

### Step 5: Put it online with Render
1. On **render.com**, sign in with GitHub.
2. Click **+ New**, then **Static Site**, and pick `zone-leader-checklist`.
3. Leave **Build Command** empty and set **Publish Directory** to `./`.
4. Click **Deploy Static Site**. After about a minute you get your link, for example `https://zone-leader-checklist.onrender.com`.

Instead of steps 2 to 4, you can choose **+ New**, then **Blueprint**, and pick the repository. Render then reads `render.yaml` by itself.

### Step 6: Sign in as admin
The SQL file from Step 2 already created your admin login. Open your link and sign in:
- **Login ID:** **Admin**
- **Password:** **Admin@123**

Admin@123 is easy to guess. You can change it with **Change password** at the bottom-left. If you ever forget it, run `supabase-setup.sql` again and the password goes back to Admin@123.

### Step 7: Add your zone leaders
1. In the app, go to **USERS → Add a user**.
2. Enter a name, a login ID (for example **ramesh**), a password and the role **Zone leader**.
3. Send them the link, their login ID and their password.

---

## Later
- **Changing a file:** open it on GitHub, click the ✏️ pencil, then **Commit changes**. Render updates the site within a minute.
  - When you upload new versions, **don't overwrite `config.js`** unless the new copy has your keys in it.
- **Backups:** once a month, go to **Records → All dates → Download CSV**.
- **Paused project:** free Supabase projects pause after about a week with no use. If the app can't load data, open supabase.com and click **Restore project**. Nothing is lost.
- **Login IDs:** they are saved as `id@sunstarforge.com` because Supabase needs an e-mail format. No e-mails are ever sent.
