# New Client Website Build

Build a complete client website from scratch. This is the full end-to-end process for Zac's web design business.

**Usage:** `/new-client https://their-current-website.com`

The argument is the URL of the client's current/old website. If no URL is provided, ask for it.

---

## Phase 1: Research the Business

### 1a. Fetch and review the old website
Use WebFetch on the provided URL to extract:
- Business name, type, and description
- Address, phone number, email
- Opening hours
- Menu items, services, or products with prices
- Any existing photos/images (get ALL image URLs)
- Social media links

### 1b. Search for additional info
Use WebSearch to find:
- Google rating and review count
- Facebook rating and review count
- TripAdvisor rating and review count (if applicable)
- 6-8 of their best customer reviews (actual quotes with reviewer names)
- Instagram handle
- How long they've been in business
- Any other useful details (awards, features, popular items)

### 1c. Look up their domain registrar
Run: `whois theirdomain.com | grep -i "registrar name\|registrant\|name server"`
Note the registrar and current nameservers for later.

### 1d. Present findings to user
Show a summary of everything found and ask the user to confirm before proceeding. Ask if there's anything to add or correct.

---

## Phase 2: Set Up the Project

### 2a. Create the project folder
```bash
mkdir ~/websites/[client-name]
cd ~/websites/[client-name]
git init
```

Use a kebab-case version of the business name (e.g. "fusion-point", "manly-pizza", "beach-bites").

### 2b. Download all images from the old site
Create an `images/` directory and download every image found in Phase 1 using curl. This includes:
- Logo
- Food/product photos
- Interior/exterior shots
- Gallery images
- Any other relevant images

### 2c. Review the downloaded images
Read each image file to understand what it shows (food, interior, people, etc.) and plan where to use each one in the new site.

---

## Phase 3: Brand Guide

Before building, establish the brand direction. **Each website must feel unique** — never default to the same palette for every client.

### 3a. Analyse the existing brand
Look at everything collected in Phases 1-2 to extract the client's existing brand identity:

1. **Logo colours** — Read the downloaded logo image and identify the dominant colours and style (e.g. maroon, bright red, navy, earthy tones). These are the most important brand signal.
2. **Photo palette** — Review the downloaded photos for recurring colours in the interior, signage, uniforms, furniture, packaging. Note materials too (rustic timber, modern steel, beachy whites, industrial concrete).
3. **Old website colours** — Note any colours used on their existing site (backgrounds, buttons, headings, accents).
4. **Business vibe** — Based on the photos, reviews, and business type, determine the personality: upscale vs casual, rustic vs modern, beachy vs urban, family vs date-night, traditional vs trendy.

### 3b. Build a unique palette
Using the analysis above, create a colour palette that reflects THIS specific business. Consider these approaches:

- **Dark theme** (dark background + coloured accent) — suits moody, evening, upscale, or industrial vibes
- **Light/warm theme** (cream/white background + rich accent) — suits casual, daytime, family-friendly, beachy, or neighbourhood vibes
- **Bold theme** (coloured background sections + contrasting accent) — suits trendy, energetic, or unique businesses

The accent colour should be derived from or complement the client's existing brand colours (logo, signage, interior). Never just pick gold by default.

### 3c. Choose typography
Pick a Google Fonts pairing that matches the business personality:
- **Elegant/upscale:** Playfair Display + Lato
- **Modern/clean:** Montserrat + Inter
- **Casual/friendly:** Poppins + Open Sans
- **Rustic/artisan:** Bitter + Source Sans 3
- **Bold/energetic:** Oswald + Roboto

### 3d. Present the brand guide
Show the user:
- Background colour + card/section colour
- Accent colour (with explanation of why — e.g. "pulled from your logo" or "matches your interior")
- Text + subtle text colours
- Font pairing
- Overall vibe in one sentence (e.g. "Rustic, casual, neighbourhood pizza joint")
- A note on how this differs from previous builds

Ask the user if they want to adjust anything or go with the recommendation.

---

## Phase 4: Build the Website

Create three files: `index.html`, `robots.txt`, `sitemap.xml`

### index.html requirements:

**Technical:**
- All CSS inline in the HTML (no separate CSS file)
- Static HTML/CSS only — no frameworks, no build tools
- Mobile responsive with breakpoints at 1024px, 768px, 480px
- All images use `loading="lazy"` (except hero background)
- All images have descriptive alt text including business name and location
- `<meta name="robots" content="noindex, nofollow">` (staging — removed when going live)
- Favicon using their logo

**SEO:**
- Title tag with business name, location, and key service
- Meta description with location, services, and phone number
- Canonical URL
- Open Graph tags including og:image
- Twitter Card tags including twitter:image
- Proper heading hierarchy (single H1, H2s for sections, H3s for sub-items)
- Location keywords naturally throughout (suburb, region, state, postcode)
- `<address>` semantic element for contact info
- Geo meta tags

**AEO:**
- JSON-LD structured data for the business type (Restaurant, LocalBusiness, Store, etc.) with ALL fields: @id, @type, name, description, url, telephone, email, address, geo, openingHours, priceRange, image, logo, sameAs, acceptsReservations, paymentAccepted, currenciesAccepted, areaServed, foundingDate
- JSON-LD FAQPage schema matching visible FAQ section
- MenuItem entries in Menu schema (for restaurants)
- CateringService schema (if applicable)
- Definitional sentences that AI can quote directly
- `<time>` elements for hours
- `<blockquote>` for testimonials

**Required content (all must be present, but order and layout MUST vary between builds):**
- **Sticky navigation** — logo, section links, phone number CTA button, mobile hamburger menu
- **Hero** — compelling headline, subtext with sensory language, CTA buttons, background image
- **About** — the business story, what makes them special, real photos
- **Menu/Services** — actual items with real prices, not just categories
- **Catering/Additional Services** (if applicable)
- **Testimonials** — real reviews with names/sources, rating badges
- **Gallery** — responsive image grid with real photos
- **FAQ** — 12+ questions for AI search, first person answers, third person in schema
- **Contact** — full NAP, hours, map, social links, landmarks
- **Footer** — NAP, quick links, social links, copyright

**CRITICAL: Layout Diversity**
Every website must look and feel different. Never use the same section order, layout patterns, or visual structure as previous builds. Vary ALL of the following:

**Section order** — Choose a unique arrangement each time. Examples:
- Hero → About → Menu → Reviews → Gallery → FAQ → Contact (standard)
- Hero → Menu → About → Gallery → Reviews → FAQ → Contact (menu-first)
- Hero → Reviews → About → Menu → FAQ → Gallery → Contact (social-proof-first)
- Hero → About → Gallery → Menu → Reviews → FAQ → Contact (visual-story)
- Hero → Quick Info → Menu → Reviews → About → FAQ → Contact (utility-first)

**Hero styles** — Vary between:
- Full-screen background image with overlay
- Split layout (text left, image right)
- Minimal text with floating food images
- Video-style hero with image slideshow effect
- Compact hero with large CTA and info bar below

**Menu layouts** — Vary between:
- Tabbed categories (click to switch)
- Accordion/collapsible sections
- Card grid with images
- Clean table/list format
- Side-scrolling category cards on mobile

**Testimonial layouts** — Vary between:
- Card grid (2 or 3 columns)
- Single featured review with carousel dots
- Alternating left/right quote blocks
- Masonry-style layout
- Rating badges above, quotes below vs integrated

**About layouts** — Vary between:
- Text left, images right (standard)
- Full-width story with images between paragraphs
- Timeline/milestone style
- Quote-led (big pull quote, then story below)
- Image-heavy with text overlays

**Gallery layouts** — Vary between:
- 3-column grid
- Masonry/Pinterest-style
- 2-column with alternating large/small
- Horizontal scroll strip
- Full-width featured image with thumbnails below

**Contact layouts** — Vary between:
- Two columns (info + map)
- Three columns (location, hours, contact)
- Single column with map above
- Card-based with icon headers

**Visual patterns to vary:**
- Section dividers: lines, shapes, gradients, none
- Card styles: rounded vs sharp corners, shadows vs borders, filled vs outlined
- Section backgrounds: all same vs alternating vs accent-coloured sections
- Spacing rhythm: generous vs compact
- Animation/hover effects: zoom, fade, slide, glow, border-change

Before building, explicitly state which layout choices you're making and why they suit this specific business.

**Copywriting style:**
- Warm, confident, slightly cheeky
- First person ("we", "our", "us")
- Sensory language for food/products — make people taste/feel it
- Benefit-driven, not feature-driven
- Name specific items, don't be generic
- Reference their history/longevity if they have it
- No jargon, no corporate speak

### robots.txt (staging version):
```
User-agent: *
Disallow: /
```

### sitemap.xml:
Standard sitemap with the client's domain URL.

---

## Phase 5: Expert Review

Run the `/review-site` skill to launch three parallel expert reviews (SEO, AEO, Copywriting).

Present the combined findings to the user and ask if they want improvements applied.

If yes, apply ALL improvements from all three experts in a single pass using an Agent.

---

## Phase 6: Pitch Materials

### 6a. Generate QR codes
```bash
qrencode -o images/[client]-qr.png -s 10 -m 2 "https://[client-name].pages.dev/"
qrencode -o images/zac-website-qr.png -s 10 -m 2 "https://zac-web-design.pages.dev/"
```

### 6b. Create pitch.html
A single-page, printable (A4) pitch document in the style of a personal note. Warm background (#fffcf7), Playfair Display headings, Inter body text. Include:
- Client's logo positioned top-right corner of page 1 (absolute positioned, max-height 50px, max-width 120px)
- "A Note From a Local 15-Year-Old" label
- "Hi, I'm Zac" headline
- Personal intro mentioning Manly 2095 and web design business
- Casual, low-key compliment — mention walking past or knowing the place as a local, cite their Google rating and years in business. Keep it chill — DON'T say things like "it's been part of my life" or "for as long as I can remember" or "I've always known". Just a quick "I walk past all the time, I know how popular you are" vibe. Use Aussie-casual language ("reckon", "heaps", "you guys")
- Mention what's wrong with their current site (be specific but not harsh)
- "I rebuilt your website from scratch, completely free"
- QR code to scan and see the new site
- $30/month pricing box — "no setup fee, no lock-in, cancel anytime"
- "If it's not for you, that's completely fine" — zero pressure
- Sign-off with phone (0401 102 066), email (zacmanzacmanoz@gmail.com), and QR code to Zac's website
- Footer: "Designed for [Business Name]" and a one-line description

### 6c. Create godaddy-guide.html (or appropriate registrar guide)
A single-page printable guide showing the client how to change their nameservers. Include:
- The client's specific registrar (from whois lookup)
- Step-by-step with exact click paths
- Their current nameservers shown crossed out
- The new Cloudflare nameservers (leave as placeholders if not yet set up, or fill in if known)
- "Will this affect my email?" reassurance
- "I'll handle everything else" closing with Zac's phone number

---

## Phase 7: Deploy and Push

### 7a. Deploy to Cloudflare Pages (staging)
```bash
export PATH="/opt/homebrew/opt/node@22/bin:$PATH"
wrangler pages project create [client-name] --production-branch main
wrangler pages deploy . --project-name [client-name] --commit-dirty=true
```

### 7b. Push to GitHub
```bash
git add -A
git commit -m "Initial [client-name] website build"
gh repo create [client-name] --public --source=. --push
```

### 7c. Report back
Tell the user:
- Live staging URL: `https://[client-name].pages.dev/`
- GitHub URL: `https://github.com/ZacN1234/[client-name]`
- Remind them the site has noindex so Google won't crawl it yet
- Ask if they want to open it in the browser

---

## Going Live Checklist (for when the client says yes)

When the user runs this skill with "go-live" as the argument, do the following:
1. Remove `<meta name="robots" content="noindex, nofollow">` from index.html
2. Update robots.txt to `Allow: /` with sitemap reference
3. Redeploy with wrangler
4. Push to GitHub
5. Remind the user to:
   - Add the domain to Cloudflare dashboard ("Add a domain")
   - Note the Cloudflare nameservers
   - Fill them into the godaddy-guide.html (or equivalent)
   - Give the guide to the client
