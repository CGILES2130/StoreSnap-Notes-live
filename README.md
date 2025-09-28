# StoreSnap Notes (Next.js)

Capture store visit notes and photos, generate a branded report, and email it with **PDF + photo attachments**.

## Run locally
```bash
npm install
npm run dev
# http://localhost:3000
```

## Deploy via GitHub → Vercel
1. Create a new repo and push this folder.
2. Import the repo at https://vercel.com/new and click Deploy.

### Email attachments (SendGrid)
Add these environment variables in Vercel → Project → Settings → Environment Variables:
- `SENDGRID_API_KEY` — your SendGrid API key
- `SEND_FROM` — a verified sender (e.g., reports@yourdomain.com)
