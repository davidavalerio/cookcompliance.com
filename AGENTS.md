# cookcompliance.com

The Cook Compliance Solutions website: one screen in the refined brand (white ground, black type, red as accent only). David and Alma's business; David runs the site. The design record is the design page "Cook Website Options" (https://mini.tail6bc577.ts.net:8444/cook-website-options/), whose Option A is the live page; the earlier multi-section design is the artboards in the Drive at `Administrative/David/Branding/source/website/` (`Main.dc.html` desktop, `Phone.dc.html` phone). The brand rules and voice are in the Cook Design System (files in the Cook folder's `.claude/templates/`) and `Branding/README.md`. Change the live site here, in the repo; a redesign starts on the design page, a copy or layout fix starts here.

## Stack

Static HTML with inline CSS, no build step and no script. Two faces: Metropolis Bold for headlines and numerals, the face nearest the logo's lettering, served from this repo (`metropolis-bold.woff2`, public domain) so every device shows it, and Inter (Regular for text, the question under the hook included at the service titles' 20px, 18px on the phone, 700 for the button and phone number) for the rest, a face drawn for screens in the line of her old site's Helvetica, served from this repo too (`inter.woff2`, SIL Open Font License), text falling to Helvetica Neue, then Arial, where it does not load. Nothing is fetched from Google Fonts. One responsive layout. Above 1024px the page is one screen from about 800px of window height up, the copyright line sitting at the bottom of the window (David's direction), and scrolls a little on anything shorter, the services set large and open by David's direction, their row spacing growing with the window's height: the header (logo alone), then the hook, its question, the email button and the phone number on the left, the six services on the right, and the copyright line at the foot; the body fills the window (`100svh`) and grows when the content needs more. To 720px the two halves stack, and below that is the phone layout. There are no in-page links and no navigation: the email button and the phone number are the only ways out.

## Files

- `index.html` — the whole site: header, `.hero`, `.services` (six rows), footer.
- `404.html` — branded not-found page; its Contact link opens an email to hello@cookcompliance.com.
- `logo-horizontal.svg` (header), `logo.svg` (the full stacked logo, used on the 404 page), `favicon.ico`, `favicon.png`, `apple-touch-icon.png` — copies of the logo set in `Branding/logo/` (the vector masters in `print/`, the icons in `icons/`); replace them there, then copy.
- `metropolis-bold.woff2` — the heading face, a copy of `Branding/source/fonts/Metropolis-Bold.woff2`.
- `inter.woff2` — the text face, a copy of `Branding/source/fonts/Inter.woff2`: one file for every weight from 300 to 700. Its `@font-face` sets it at 94.5% of nominal size, which makes its letters the height and width of Helvetica Neue's, so the layout is the one drawn for Helvetica Neue.
- `CNAME` — `cookcompliance.com`.

## Left off the page

David's cuts from the earlier design: Why Cook?, the black sign-off band, the audience line under the services heading, the header links, the gray rule under the header (here and on the not-found page), the footer logo and the promise under it. The earlier page, with all of them, the longer wording of each service and the switched-off client-quote block, is in the git history before the one-screen rebuild. The old Wix site's one testimonial (Andy Wagoner, Wagoner Enterprises, a former client) is in the Drive at `Reference/Website Archive/text/home.md`.

## Deployment

GitHub Pages from `main`, repo `davidavalerio/cookcompliance.com`. `_config.yml` keeps the instruction files (`CLAUDE.md`, `AGENTS.md`, `HISTORY.md`) out of the published site. `/deploy` ships changes. HTTPS is enforced in the Pages settings.

## Domain

Registered at GoDaddy in Alma's name; David manages the DNS there (GoDaddy's web UI, no API access). Records that make the site work: four A records on `@` (GitHub Pages' `185.199.108.153` through `185.199.111.153`) and `www` as a CNAME to `davidavalerio.github.io`, so `www.cookcompliance.com` redirects to the apex. The mailbox is hello@cookcompliance.co in Cook's Google Workspace, where cookcompliance.com is an alias domain, so `hello@cookcompliance.com` lands in the same mailbox. The .com's mail records at GoDaddy are Google's (MX to Google, the SPF TXT record including `_spf.google.com`, Google's DKIM key at `google._domainkey`, and the Google site-verification TXT record) and are left alone: the MX records carry incoming .com mail, SPF and DKIM let outgoing .com mail pass other servers' checks, and the verification record keeps the domain proven to Google.

Contact details on the page: `hello@cookcompliance.com` (the hello@ mailbox, through the alias domain) and `(713) 478-9395` — David's number, since he handles sales end to end (Alma's (608) line stays in her email signature, not on the site).
