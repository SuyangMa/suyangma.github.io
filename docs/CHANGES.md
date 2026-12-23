# Approved homepage changes

## 2026-11-21: Portrait

- Replaced initials avatar with the owner-supplied portrait.
- Removed EXIF/XMP/IPTC metadata before adding the source to the repository; original JPEG scan data and ICC color profile are retained. Desktop original was not changed.
- Astro generates responsive WebP images at 192, 304, and 456 pixels wide (8-28 KB).
- Preserved the square avatar frame and positioned the photo at 50% / 20% to include both faces.
- No other visual features were added.
- Astro check: zero errors. Production build and optimized image assertions passed.
- Previous deployed baseline is retained as v0-live-base. Revert the portrait commit to undo only this change.

## 2026-11-21: Approved larger portrait and profile layout

- Published the owner-approved local preview from commits 1a05e76 and 5b9f432.
- Enlarged the portrait from 96-152px to 220-320px square while retaining the original 8px corners, object-fit cover and 50% / 20% framing. The source JPEG and person/corgi proportions are unchanged.
- Placed the photo to the left of the profile and links, with natural wrapping on compact screens.
- Responsive WebP sources now use 320, 640 and 960px widths.
- Previous production state: 5aad405f0b5ebc8f96ab9522c0f24204e308717b. Revert this layout commit to restore it; no Pages settings changes are needed.

## 2026-11-21: Confirmed academic identity

- Updated the homepage subtitle and author bio to the owner-confirmed "Ph.D. Student @ HUST".
- Updated the page description to use the same identity.
- Previous production state: 1e2aa804663af436788b2c0a1e24e59677d7f12e. Revert this identity commit to restore it.

## 2026-11-21: Portrait site icons

- Replaced template favicons and mobile home-screen icons with the owner's existing homepage portrait, preserving its square framing and rounded corners.
- Added a root favicon.ico fallback and versioned icon URLs to refresh cached template icons.
- scripts/generate-favicons.mjs reproduces all icon sizes from the unchanged sanitized portrait source using the existing Sharp dependency.
- Previous production state: b32a0720eb5ddf378a044d9cccb47a1cf92fda95. Revert this icon commit to restore it.

## 2026-11-21: English and Chinese pages

- Added an independent Simplified Chinese route at /zh-cn/ and a header language switch, following the referenced site's English/Chinese page pattern.
- Root URL stays English without automatic language detection or preference redirects. Switching preserves the current section hash when JavaScript is available.
- Translated navigation, profile identity, section headings, placeholder records, accessibility labels and page metadata. Updated the English introduction to the confirmed doctoral-student identity.
- Shared the page component between languages; existing portrait framing and favicon assets are unchanged.
- Added reciprocal alternate-language links and language-specific document metadata.
- Maintenance instructions: docs/BILINGUAL.md. Previous production commit: b8ec22a2aef7a2471bd5592c6f4eba234b061dcc.

## 2026-11-21: Visible language buttons

- Replaced the subtle single language link with an outlined English / Chinese button group, with both languages visible and the current language highlighted.
- Preserved native links, keyboard focus styling and section hashes on both options.
- Allowed the header to wrap naturally so controls remain visible on narrow screens.
- Previous production commit: 8d9d8f80b6a0fd48b6fc0445154757fa3921564e.

## 2026-11-21: Approved bilingual biography

- Replaced the introductory paragraphs in both languages with the owner's approved biography: doctoral student at HUST advised by Professor Yu Zhang, B.Eng. from CUMT, and research interests in high-performance systems for LLM agents.
- Removed the Preview notice from the introduction. Other placeholder records and the existing indexing setting are unchanged.
- Previous production commit: fdb3d259e325a9d721e9f58f1c78f2d07a343994. Revert this biography commit to restore it.

## 2026-11-21: Emphasize research interests

- Bolded the research-interest phrase in both English and Chinese biographies, preserving the approved wording.
- Previous production commit: 7ce4b103c3555c1331ce3f589f6d864e779d1208.

## 2026-11-22: First publication and acceptance News

- Replaced publication placeholders with the verified SSI paper (DOI 10.1360/SSI-2026-0127) in both languages.
- Added the owner-corrected, publisher-verified 2026.09.09 acceptance News with a linked paper title.
- Added optional publication journal/year and language-note rendering, and day-aware News sorting.
- Highlighted the owner's name and retained full author order. Journal name is bold italic on its own line; unknown volume/issue/pages remain omitted.
- Metadata evidence and maintenance notes: docs/PUBLICATIONS.md.
- Previous production commit: 97f4817c28846f1d6a3e415bf71d56e2cc0a1aa8.

## 2026-11-22: Weave accepted at KDD 2027

- Added the updated Weave title and all eight authors in the supplied PDF order, with the owner's name bold.
- Added a 2027 publication group, accepted status and the 2026.11.14 acceptance News in both languages.
- Per owner instruction, the new paper and News have no links, and no manuscript or acceptance-email assets are uploaded.
- Added optional conference-name rendering alongside the existing journal field. Existing SSI metadata and link are preserved.
- Previous production commit: da252435b404a8bd143d75e250f7cf27bca6953a.

## 2026-11-22: Author emphasis, CCF badge and venue/year layout

- Changed the Chinese advisor name to the owner-confirmed Chinese spelling.
- Added underlines to the existing bold owner names in both publication lists.
- Added a small CCF A badge to KDD in both languages, leaving SSI unlabelled.
- Replaced the flex venue/year row with inline flow and a nonbreaking final word/year/badge group to prevent the year from wrapping alone.
- Preserved the restriction on Weave links and manuscript publication.
- Previous production commit: b6de01af45841761daad57e71e22b9f507050fcd.

## 2026-11-22: Subtle raised CCF badge

- Removed the English and Chinese parenthetical acceptance notes after the KDD title.
- Updated the CCF A label with a warm ivory gradient, fine border, inset highlight and subtle shadow, as requested.
- Previous production commit: 37153fb73e6767aca08d78dc20b0742782663566.

## 2026-11-22: External links open in new tabs

- Added shared build-time external-link attributes to profile, footer, News, publication and project links, as well as Markdown body links.
- External HTTP(S) destinations use target=_blank and rel=noopener noreferrer. Same-origin URLs, language switches, section anchors, email and other non-web schemes retain their navigation behavior.
- Uses native links and works without JavaScript; Weave remains unlinked until formal publication.
- Previous production commit: 33cacdb549874a97ff3056a02f536df30bbb1749.

## 2026-11-22: Search descriptions and crawl eligibility

- Applied the owner's exact English and Chinese Meta Description text; Open Graph and Twitter descriptions share the same values.
- Verified the active Astro template already outputs the tags. Disabled the old preview noindex/nofollow flag so search indexing is allowed as requested.
- Added the public IndexNow ownership file for submitting the two updated public page URLs after deployment.
- Preserved the shared page title, localized visible biography, existing paper restrictions and all other body content.
- Source verification and indexing notes: docs/SEO.md. Previous production commit: 59c5d210d0ea41725cbc96bd95bec1e5c246b65a.

## 2026-11-22: Stronger visual hierarchy

- Added decorative section icons following the referenced homepage: News, Publications, Education and Honors, with matching icons for optional sections.
- Enlarged section headings to 24-32px and made them bold. Decorative icons are hidden from assistive technology.
- Publication year groups now use semantic h3 headings at 20px, bold and dark warm accent color.
- News dates and publication venue labels now use 16px bold dark accent text. Other metadata is at least 14px with stronger contrast, and the existing CCF badge has a semibold label.
- Preserved bilingual text, section IDs, link behavior, SEO descriptions and unpublished-paper restrictions.
- Previous production commit: 5650e7a7656c51bc20b8cf1afdfae31a24d3d38a.

## 2026-11-22: Compact section headings and inline entry labels

- Reduced section headings from 24-32px to the owner-approved 22-26px preview, preserving bold weight and decorative icons.
- News dates now flow inline with their text, with a colon separator and a small typographic gap instead of a fixed-width metadata column.
- Publication venue labels now appear inline at the start of each title; author and venue details use the full entry width.
- Applied the layout consistently to both languages and all news/publication entries, preserving dates, authors, links, CCF badges, year wrapping and SEO settings.
- Previous production commit: 912b069995ae2a6b4e5830ed8aa8817d1b1266bb.

## 2026-11-22: CCF badge beside publication title

- Moved CCF badges from the conference/year line to the end of the publication title line in both languages.
- Preserved badge appearance, conference/year wrapping, paper metadata and unpublished-paper link restrictions.
- Previous production commit: a23e51105184897281e927b9b404d8b61c23a71b.

## 2026-11-22: Bing description length and crawl discovery files

- Shortened English search/social descriptions to 139 characters, preserving the existing Chinese description and visible page content.
- Added an open robots.txt and a bilingual XML sitemap containing only the two canonical homepage routes.
- Preserved Bing verification, existing indexing settings, language alternates and unpublished-paper restrictions.
- Previous production commit: cc7b40581ab291747f382e154ce007e8cf83ab6f.

## 2026-11-22: Public email and Google Scholar contact links

- Added the owner-provided public HUST email as visible text with a native mailto link, without requiring client-side email reconstruction.
- Added the supplied Google Scholar profile and ID; automatic citation crawling remains disabled.
- Header contacts now show email, GitHub and localized Google Scholar text in a warm dark accent, reusing existing icons and wrapping whole links naturally on small screens.
- Preserved external new-tab behavior, profile image, academic content and SEO metadata.
- Previous production commit: 441a5cb3c5b1a0a3d4f9f4f3fdf2e72afe4847ab.

## 2026-11-23: Site-hosted PDF for SSI paper

- Added a warm-accent [PDF] resource link after the SSI journal/year line in both languages. The PDF opens in a new tab directly from /files/ssi-2026-0127.pdf on this site.
- Stored the exact publisher-hosted, open-access accepted manuscript from https://www.sciengine.com/sci-open/api/v1/open/file/pdfView/C449E061912F4845966E62E881E1252D in public/files/ssi-2026-0127.pdf. Original Accepted/For Review Only cover and all 25 pages are preserved; this is not the final typeset version.
- Identity checked against DOI 10.1360/SSI-2026-0127 and the six authors. SHA256: 0d331e488c2a8a014041741e96311c00929f8a7c8fc47aa29d7932c194f7eaad.
- Retained the title's DOI destination and all existing publication metadata. Weave has no PDF or other added resource links.
- Previous production commit: 5dfb9a4f4ba9d8ac14b65b7538935064e81c9dd2.

## 2026-12-23: Weave open-source repository link

- Added [Code] after Weave's conference/year line in both languages, linking to the owner-provided public repository https://github.com/SuyangMa/Weave.
- Shared the existing PDF resource-link styling: warm accent, persistent underline and compact inline placement. External code links open in a separate tab.
- Preserved the SSI PDF link and all paper metadata; no Weave PDF or publication link was added.
- Previous production commit: 273fd6c52ef34a5a3b14335970b8b5112a34e85e.
