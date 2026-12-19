# Secret Santa Club (Comic Edition)

A modern, mobile-first, comic-style Secret Santa web app with:
- Room creation & unique room codes
- Invitation card, WhatsApp sharing & QR code generation
- Admin-blind dashboard with exclusion rules
- Cryptographic derangement draw (zero self-assignments, odd & even groups)
- Animated gift box reveal & confetti
- Private wishlists (up to 5 ideas + links + preferences)
- Spoiler-free PNG shareable reveal card
- Info & legal pages (How It Works, About, FAQ, Privacy, Terms)

## Deploy Live on GitHub Pages (2 Minutes)

1. Go to [github.com/new](https://github.com/new) and create a **public** repository (for example, `secret-santa-club`).
2. Click **uploading an existing file**, drag and drop `index.html`, `README.md`, and `.nojekyll` from this folder, then click **Commit changes**.
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**, select **main** and **/ (root)**, then click **Save**.
5. Wait ~1 minute—your live URL will appear at:
   `https://<your-username>.github.io/<repo-name>/`

## Important Note About Shared Rooms
This package runs as a static site (all data saves in each visitor's browser via `localStorage`). Every share link, QR code, and page loads live on your public URL, but to let friends and colleagues join the **exact same room across different phones**, you will need a shared backend database (such as **Supabase** or **Firebase**) plus an SMS OTP provider (such as **MSG91** or **Twilio**).
