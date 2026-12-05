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

**Signing in**
- Everyone signs in with their **name** and a password.
- New people click **Register with your name** on the sign-in page. They enter their name, phone, department and password.
- Admin can also add people in **Master → Manage Users**.

**Roles**

| Role | Sees | Can do |
|---|---|---|
| **Admin** | Admin & Civil Issues, Checklist, Master (3 boxes) | Everything: edit records, tasks and issues, delete, manage users and permissions. |
| **Manager** (Admin & Civil dept.) | Admin & Civil Issues, Master (2 boxes) | See all issues and update TAT (Admin), TAT (Civil), dates, Work Status and Remarks. View all checklists (read-only). |
| **Employee** | Admin & Civil Issues | Raise issues and see the status of their own issues. |
| **+ Checklist access** | adds the Checklist tab | Any person the admin ticks can fill the Daily/Weekly checklist. |

**Admin & Civil Issues tab**
- The form has: Employee Name, Phone No., Department, Any Problem, Any Image of the Problem (optional photo) and Work Urgency.
- Admin and managers fill in: TAT (Admin), TAT (Civil), Expected Date to Complete, Actual Date of Work complete, Work Status and Remarks.
- When Work Status is set to Completed, the Actual Date fills in by itself.

**Master tab**
Each box opens a pop-up with the full table:
- **Manage Checklist:** all submitted checklists. Admin also gets a **Checklist tasks** tab to edit the task list.
- **Manage Issues:** every issue, with search, filters, an **Update** button on each row, and a CSV download.
- **Zone Leader Performance Evaluation (Monthly):** the performance parameters and their weightage %. The weightages must add up to 100%.
- **Zone Leaders** (Admin only): Leader Name, Emp ID, Department, Phone No., Zone Location and Line Location.
- **Registered Users** (Admin only): Emp Name, Emp ID, Phone No. and Department of everyone who registered.

In both people tables, the **⚙** button on a row opens a pop-up where you can edit every detail and choose **Save**, **Reset password** or **Delete**. The details you can edit are: name, sign-in name, Emp ID, phone, department, zone and line, role, Checklist access, "My issues" access, and Active.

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
- **Your name:** **Admin**
- **Password:** **Admin@123**

Admin@123 is easy to guess. Change it with **Change password** at the bottom-left; only Admin sees this option.

If you forget the Admin password, run this in the Supabase SQL Editor. Replace `NewPass123` with your new password, and `admin` with your sign-in name if you changed it, using dots instead of spaces:
```sql
update auth.users set encrypted_password = extensions.crypt('NewPass123', extensions.gen_salt('bf'))
where email = 'admin@sunstarforge.com';
```

### Step 7: Give people access
1. Share your website link with everyone. They click **Register with your name** and become **Employees**, who can raise issues. They appear in **Master → Registered Users**.
2. As Admin, click **⚙** on a person to open their settings:
   - **Admin & Civil department staff:** set Role to **Manager**.
   - **Checklist fillers:** tick **Checklist**. They then move to **Zone Leaders**.
   - **People who should see their own issues:** tick **See "My issues" table**.
3. Use **+ Add zone leader** or **+ Add person** to add someone yourself. Their name is what they sign in with.

---

## Later
- **Changing a file:** open it on GitHub, click the ✏️ pencil, then **Commit changes**. Render updates the site within a minute.
  - When you upload new versions, **don't overwrite `config.js`** unless the new copy has your keys in it.
- **Backups:** once a month, go to **Records → All dates → Download CSV**.
- **Paused project:** free Supabase projects pause after about a week with no use. If the app can't load data, open supabase.com and click **Restore project**. Nothing is lost.
- **Names as logins:** Supabase needs an e-mail format, so "Ramesh Kumar" is saved as `ramesh.kumar@sunstarforge.com`. No e-mails are ever sent. Names must use English letters. If two people share a name, the second registers with a surname or a number, for example "Ramesh Kumar 2".
- **Photos:** they are shrunk before upload (usually 100 to 300 KB). The free Supabase plan includes 1 GB, which is roughly 4,000 or more photos.
