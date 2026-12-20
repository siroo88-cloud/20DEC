# Magna 360° — Vercel Deployment

Static HTML dashboard package for Vercel.

## Deploy using Vercel Dashboard
1. Extract this ZIP.
2. Import the project into Vercel, or deploy the folder using the Vercel CLI.
3. No build command is required.
4. Set the output directory to `.` (project root), if prompted.
5. Deploy.

## Deploy using Vercel CLI
Run these commands from this folder:

```bash
vercel
vercel --prod
```

## Package contents
- `index.html` — dashboard entry point
- `vercel.json` — Vercel static hosting configuration

## Important
This is a static frontend prototype. It uses illustrative demo data and browser local storage. Supabase, Razorpay, WhatsApp, secure authentication, and live multi-user data are not connected. Chart.js is loaded from a public CDN and requires an internet connection.
