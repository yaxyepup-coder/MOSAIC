# MOSAIC

Standalone collaborative creation network.

## Deploy
Open repository Settings → Pages. Set Build and deployment to GitHub Actions. The included workflow publishes the root website on pushes to main.

## Supabase
Connected project: `qrxatqurzzeezqtixnjr` (Frankfurt). Browser code uses the public publishable key only; never add a service-role key to frontend code.

Email/password authentication, creation publishing, discovery/search, contributions, comments, reactions, bookmarks, following feed and private/public visibility are connected to the existing Supabase tables and RLS policies.

### Google sign-in
The Google button is wired to Supabase OAuth. To activate it, enable Google under Supabase Dashboard → Authentication → Sign In / Providers, add your Google OAuth client ID and secret there, and set the site URL and redirect URLs to `https://yaxyepup-coder.github.io/MOSAIC/`. Do not put OAuth secrets in this repository.

This first release does not yet include direct messages, media uploads, realtime push notifications or an admin moderation console.