# Educate KRD Student Portal (starter project)

A mobile-friendly student portal starter built with plain HTML/CSS/JavaScript, GitHub Pages, and Supabase.

## Included in this first version

- Student sign-up with full name, phone number, college ID, email, and password
- Student login and password-reset email flow
- Personal dashboard with points, volunteering hours, and teaching hours
- Upcoming events and an event calendar
- Event registration
- Available courses and course-interest registration
- Internship and teaching-placement listings with student applications
- Admin publishing for partner opportunities, deadlines and eligibility
- Activity history
- Admin-only area to publish events/courses, view the student directory, and record verified student hours and points
- Database Row Level Security policies so students cannot see other students' profiles or activity records, or award themselves points/hours

## What you need

- A free GitHub account
- A free Supabase account
- A browser

GitHub Pages is static hosting. Supabase provides the actual account system and database. GitHub Pages alone cannot securely run the login/database backend.

## Setup

### 1. Create the Supabase project

1. Go to https://supabase.com and create a free account/project.
2. Give the project a name such as `educate-krd-portal` and choose a strong database password. Save that password privately.
3. When the project is ready, open **SQL Editor** → **New query**.
4. Copy all of `supabase-setup.sql` into the editor and run it.
5. Open **Project Settings** → **API** (or **Data API / API Keys**, depending on the dashboard version).
6. Copy the Project URL and the publishable/anon public key. Never copy the `service_role` or secret key into website code.

### 2. Add the public Supabase settings

1. Make a copy of `config.example.js` and name the copy `config.js`.
2. Open `config.js` and replace the two placeholder values with your Supabase Project URL and publishable/anon key.
3. Save the file. `config.js` contains only the public browser key; database security is enforced by the SQL Row Level Security policies.

### 3. Upload the project to GitHub

1. Sign in at https://github.com.
2. Create a new repository named `educate-krd-portal`.
3. For GitHub Pages on GitHub Free, choose **Public**. The published website is public; student data is not stored in GitHub, it is stored in Supabase behind login and database policies.
4. Upload all project files and folders from this ZIP. Make sure `index.html`, `app.js`, `styles.css`, `config.js`, and `config.example.js` are in the repository's root.
5. Open the repository's **Settings** → **Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
7. Wait for GitHub Pages to publish. Your site URL will look like `https://YOUR-USERNAME.github.io/educate-krd-portal/`.

### 4. Configure Supabase authentication

1. In Supabase, open **Authentication** → **URL Configuration**.
2. Add your GitHub Pages URL as the **Site URL** and as an allowed redirect URL.
3. For a first test, you can leave email confirmation enabled. New students will need to confirm their email before logging in. Configure SMTP before relying on large-scale email delivery; the default email sender has limits.
4. Test creating a student account and logging in.

### 5. Make your account an administrator

1. Create your own account through the website first.
2. In Supabase, open **SQL Editor** and run this query after replacing the email with the exact email you registered with:

```sql
update public.profiles
set role = 'admin'
where email = 'YOUR_EMAIL@example.com';
```

3. Log out and log back in. The Administration menu should appear.
4. To add another administrator, repeat the SQL with their registered email. Only give this role to trusted team members.

## Important privacy and security notes

- The GitHub repository must be public to use GitHub Pages on GitHub Free. Anyone can view the source code. Never put passwords, Supabase service-role keys, private keys, or student records in the repository.
- The Supabase publishable/anon key is intended to be used in browser code. Row Level Security is what protects the database. Do not disable RLS.
- Student names, phone numbers, college IDs, and emails are personal data. Tell students why you collect them, who can access them, how long you keep them, and how they can request corrections/deletion. Collect only what Educate KRD genuinely needs and get appropriate consent before launch.
- Supabase's free tier has quotas and may pause projects after a period of inactivity. Check the current limits before using it as the organization's only official record system.
- This is a functional starter, not a fully audited production system. Before onboarding real students, test account creation, email confirmation, duplicate college IDs, permissions, admin access, and data deletion with test accounts.

## Brand and visual design

The interface follows the Educate.KRD 2026 brand guide: maroon `#66030C`, gold `#FFC52B`, white `#FFFFFF`, cream `#FAF6EF`, and charcoal `#231F20`. It uses Figtree for Latin text and Noto Sans Arabic for Arabic/Kurdish text. The logo symbol in this starter is a simple temporary vector interpretation; replace it with the official SVG/PNG asset from the brand pack before public launch.

## Database update for existing projects

If you already ran an earlier version of `supabase-setup.sql`, run the complete updated SQL file again. The script creates the new internship tables and their row-level security policies using `create table if not exists` and replaceable policies.

## Notes / next improvements

This starter keeps the first release intentionally simple. Useful next steps include editing/cancelling events, course materials, attendance scanning, certificates, exportable reports, student profile editing, admin role management, and a clearer privacy/consent page.
