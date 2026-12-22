# Auth Showcase

A portfolio-quality authentication demo built with Next.js, Supabase, and TypeScript. This project demonstrates a complete auth flow with production-minded security practices, polished UI, and clean architecture—suitable as a public GitHub showcase for freelance clients and recruiters.

## Features

- **Email/password** — Sign up, log in, email verification, forgot/reset password
- **Google OAuth** — One-click sign-in with Google
- **Protected routes** — Server-side protection with redirects and session refresh
- **Profiles table** — Postgres table linked to `auth.users` with RLS
- **Row Level Security** — Users can only view/update their own profile
- **Server Actions** — Form handling with validation (Zod)
- **Split-screen auth layout** — Polished, responsive design
- **Loading & error states** — Clear UX feedback

## Tech Stack

- **Next.js 16** (App Router)
- **React 19**
- **TypeScript**
- **Tailwind CSS**
- **Supabase Auth** (email/password, OAuth, password reset, email verification)
- **Supabase Postgres** (profiles table, RLS)
- **Zod** (validation)

## Screenshots

**Landing page**

![Landing page](docs/screenshots/landing.png)

**Log in**

![Log in page](docs/screenshots/login.png)

**Sign up**

![Sign up page](docs/screenshots/signup.png)

## Project Structure

```
auth-showcase/
├── app/
│   ├── (auth)/           # Login, signup, forgot/reset password, verify email
│   ├── (protected)/      # Dashboard, account (require auth)
│   ├── auth/callback/    # OAuth & magic link handler
│   └── ...
├── components/
│   ├── ui/               # Button, Input, Card, StatusBanner
│   ├── auth/             # AuthCard, SocialSignIn, AuthFormLayout
│   └── layout/           # Header, HeaderAuth
├── lib/
│   ├── supabase/         # Browser & server clients
│   ├── auth.ts           # getUser, requireAuth
│   └── validations.ts    # Zod schemas
├── actions/
│   └── auth.ts           # Server actions (signUp, signIn, signOut, etc.)
├── supabase/
│   └── migrations/       # SQL for profiles + RLS
└── proxy.ts              # Session refresh + route protection
```

## Local Setup

### 1. Clone and install

```bash
git clone https://github.com/cfetterolf37/supabase-auth-showcase.git
cd supabase-auth-showcase
npm install
```

### 2. Supabase project

1. Create a project at [supabase.com](https://supabase.com)
2. Go to **Settings > API** and copy:
   - Project URL
   - `anon` (public) key

### 3. Environment variables

Create `.env.local`:

```bash
cp .env.example .env.local
```

Edit `.env.local`:

```
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

### 4. Database setup

In the Supabase SQL Editor, run the migration:

```bash
# Copy contents of supabase/migrations/001_profiles.sql
```

Or paste the SQL from `supabase/migrations/001_profiles.sql` into the Supabase SQL Editor and run it.

### 5. Auth configuration (Supabase Dashboard)

1. **Authentication > Providers**
   - Enable **Email**
   - Enable **Confirm email** (recommended for email/password)
   - Enable **Google** if using OAuth

2. **Authentication > URL Configuration**
   - Site URL: `http://localhost:3000` (or your production URL)
   - Redirect URLs: add `http://localhost:3000/auth/callback` (and production URL when deploying)

### 6. Google OAuth (optional)

1. [Google Cloud Console](https://console.cloud.google.com/) → Create project or select existing
2. **APIs & Services > Credentials** → Create OAuth 2.0 Client ID (Web application)
3. Authorized redirect URI: `https://your-project-id.supabase.co/auth/v1/callback`
4. Copy Client ID and Client Secret
5. Supabase **Authentication > Providers > Google** → Paste Client ID and Secret

### 7. Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Demo Steps

1. **Sign up** — Go to Sign up, enter email/password, submit
2. **Verify email** — Check inbox for verification link (or use Supabase Inbucket in dev)
3. **Log in** — After verification, log in with email/password
4. **Google sign-in** — Log out, then use “Google” on login/signup
5. **Forgot password** — Request reset, check email, set new password
6. **Protected routes** — Visit `/dashboard` and `/account` when logged in
7. **Redirect behavior** — Visit `/dashboard` when logged out → redirects to `/login?redirectTo=/dashboard`
8. **RLS** — Profiles are scoped to the current user; other users’ data is inaccessible

## What Clients/Recruiters Should Notice

- **Security** — No service role key in client; RLS on data; validation on forms; safe redirects
- **Architecture** — Clear separation of server/client Supabase; proxy for session refresh; Server Actions for mutations
- **UX** — Loading states, error banners, disabled buttons during submit, accessible forms
- **Code quality** — TypeScript throughout, reusable components, modular structure
- **Production patterns** — Defense-in-depth, generic error messages (no sensitive leaks)

## Security Notes

- Uses Supabase `anon` key only (never `service_role` in client)
- RLS policies enforce per-user data access
- Email verification required for email/password signups
- Redirect URLs validated; no open redirects
- Form validation (Zod) before server actions
- Submit buttons disabled during pending requests

## Architecture Notes

- **Proxy** — Refreshes Supabase session on each request; protects `/dashboard` and `/account`
- **Server client** — Used in Server Components, Server Actions, Route Handlers; reads/writes cookies
- **Browser client** — Used in Client Components; singleton, cookie-based
- **Auth callback** — Handles OAuth code exchange and magic links; sets session cookies
- **Profiles** — Trigger creates profile on `auth.users` insert; RLS allows select/update own row

## Future Improvements

- [ ] Add more OAuth providers (GitHub, etc.)
- [ ] MFA / 2FA
- [ ] Rate limiting on auth endpoints
- [ ] Audit logging for auth events
- [ ] Profile edit form
- [ ] Session management (view/revoke devices)

## Troubleshooting

### "Email link is invalid or has expired" (otp_expired)

This often happens due to **email prefetching**: Gmail, Outlook, and other clients automatically scan links in emails before you click. That consumes the single-use token before you use it.

**Workarounds:**
- Use a different email (e.g. personal Gmail instead of work Outlook)
- Click the new link immediately after resending
- For local dev: disable "Confirm email" in Supabase (Authentication > Providers > Email) to skip verification
- Use Supabase Inbucket (local Supabase) for testing—it doesn't prefetch

## Disclaimer

This is a **portfolio/demo project** demonstrating production-minded patterns. It is not a certified compliance product (e.g., SOC 2, HIPAA). Use it as a reference for building auth in your own applications.

## License

MIT
