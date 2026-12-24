SKATE CITY - YOUR DRAFT, KEPT AS-IS + ADDED
- Everything from your draft is kept: nav, hero, KES 1,500, What You Will Learn, price, payment, booking form, WhatsApp, colours, layout.
- Added: Session Details (Who Can Join / What To Bring / Safety First / How A Session Works)
- Added: Gallery section - 6 photos, tap to view big. Replace files in public/images/ with same names.
- Added: Gallery link in nav.

RUN LOCALLY:
1. npm install (first time only)
2. npm run dev  -> preview at http://localhost:5173
3. npm run build -> creates dist/ folder for publishing locally
4. npm run preview -> preview the built dist/ folder

PUBLISH LOCALLY / VERCEL:
- Push folder to GitHub > Vercel > Add New Project > Import > Deploy. Vercel uses vercel.json.
- Or serve dist/ locally after build.

EDIT:
- Location / days: in index.html hero
- Payment: in Payment Details section
- WhatsApp: WHATSAPP_NUMBER in script at bottom, start with 254
- Photos: public/images/gallery-1.jpg to gallery-6.jpg
