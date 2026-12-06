# Toolora — premium online tools platform

A React + Vite starter for a browser-first online tools website. It includes 15 working utilities:
- Image resizer, compressor and format converter (PNG/JPG/WebP)
- Image to PDF (JPG/PNG)
- Merge PDF, extract PDF pages, structural PDF optimization, PDF to JPG
- Salary gross-pay converter, percentage, age, loan calculators
- Word counter, QR generator, unit converter

## Run locally
1. Install Node.js 20 LTS or newer: https://nodejs.org/
2. Extract this project.
3. Open a terminal in the project folder.
4. Run:
   ```bash
   npm install
   npm run dev
   ```
5. Open the local URL printed by Vite (usually http://localhost:5173).

## Build
```bash
npm run build
npm run preview
```
The production site is generated in `dist/`.

## Deploy to Cloudflare Pages (free tier)
1. Create a GitHub account and a new **public** repository named `toolora`.
2. Upload the project files (the contents of this folder, not the ZIP itself).
3. In Cloudflare, open Workers & Pages → Create → Pages → Connect to Git.
4. Select the `toolora` repository.
5. Set build command to `npm run build`.
6. Set build output directory to `dist`.
7. Save and deploy. Future pushes to `main` will trigger deployments.

No backend or environment variables are required for this starter. Use the `*.pages.dev` address initially. A custom domain can be connected later.

## Before publishing
- Replace `YOUR-DOMAIN.com` in `public/robots.txt` and `public/sitemap.xml`.
- Replace `hello@YOUR-DOMAIN.com` in `src/App.jsx` with a monitored email address.
- Review and expand the Privacy page to reflect actual analytics, cookies, advertising, and any third-party services you enable.
- Add a proper Terms of Use page and a cookie notice if required for the advertising/analytics tools you use.
- Add a real sitemap and submit it to Google Search Console after connecting your domain.
- Test all tools on mobile and with representative files.

## Important feature limitations (transparent by design)
- PDF compression here rewrites the PDF structure; it does **not** downsample embedded images. It may not reduce the file size.
- PDF-to-JPG is implemented with PDF.js and exports each page separately.
- PDF-to-Word and PDF-to-Excel are **not included yet**. High-quality conversion needs dedicated parsing/OCR/layout handling and must be built and tested separately; this starter does not pretend those conversions work.
- Salary calculator reports gross pay only and currently displays USD. It does not calculate tax or net take-home pay for any country.
- Unit converter covers common length, weight and temperature units.
- Image tools support still images; animated images are flattened.

## AdSense
Do not insert ad code until your AdSense account/site is approved and Google provides the publisher code. Ad approval and earnings are not guaranteed. Publish useful original content, provide accurate privacy disclosures, clear navigation, contact/about information, and comply with AdSense policies. Avoid accidental clicks, invalid traffic, copied content, and pages that exist only to show ads.

## Security and privacy
The file tools in this starter process selected files in the browser where noted. That does not mean the whole website is automatically compliant with privacy laws. Review dependencies, add clear disclosures, and test before production use.
