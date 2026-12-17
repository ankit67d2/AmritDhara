# Amrit Dhara website
Responsive static catalogue website based on the supplied 9-page PDF.

## Preview
Open `index.html` in a browser, or run `python -m http.server 8000` in this folder.

## Free Cloudflare Pages deployment
1. Extract this ZIP.
2. Upload the project contents to a GitHub repository.
3. In Cloudflare Dashboard choose Workers & Pages → Create → Pages → Connect to Git.
4. Select the repository. Choose Framework preset: None. Leave build command blank. Set output directory to `/` or `.` as prompted.
5. Deploy. Cloudflare provides a free `*.pages.dev` address.

Alternative: use Netlify's manual deploy and drag the extracted folder into its deploy area.

This is a static site; no backend is required. The original PDF is included. The page images are catalogue-page previews; replace them with approved individual product photos for an even stronger gallery. Verify all packaging artwork and claims before launch. A custom domain costs extra; the hosting subdomain is free.
