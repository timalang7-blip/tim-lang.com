# Tim Lang Productions — Next.js Site

Features:
- Sticky Header (Logo zentriert, CTAs mobil & Desktop)
- Hero "Latest work" (kein Autoplay)
- Instagram-Portfolio (LightWidget)
- Musikvideos: interaktive Karten (Thumbnails → Klick = Player), 16:9, mobil-optimiert
- CTA unter dem Grid: **Alle Musikvideos anzeigen**
- Kontaktformular sendet **direkt** über Serverless API (Nodemailer)
- Dunkles, kontrastreiches Design mit Brand-Blau #1b3ea3

## Environment (Vercel → Project → Settings → Environment Variables)
- `SMTP_HOST` – z. B. smtp.gmail.com oder dein Provider
- `SMTP_PORT` – 587
- `SMTP_USER` – SMTP-Benutzername
- `SMTP_PASS` – SMTP-Passwort
- `TO_EMAIL`   – Zieladresse (z. B. tim@lang.ch)

Danach **Redeploy**.

## Development
```bash
npm install
npm run dev
```

## Deploy
- Push nach GitHub → Vercel: New Project → Framework = Next.js → Deploy
