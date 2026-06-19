# Client Pitch & DNS Materials

Generate all printable client materials for the website in the current working directory. This creates the pitch document, DNS guide, and QR codes.

**Usage:** `/client-materials` (run from the client's project directory)

---

## Step 1: Gather Context

Read the `index.html` in the current directory to extract:
- Business name, address, phone, email
- How long they've been running
- Key selling points (what makes the new site better)
- The pages.dev URL for the project

Run `whois [domain]` to find:
- Registrar name and URL
- Current nameservers
- Domain owner name

Check if QR codes already exist in images/. If not, generate them:
```bash
qrencode -o images/[client]-qr.png -s 10 -m 2 "https://[client-name].pages.dev/"
```

Copy Zac's website QR if not already present:
```bash
cp ~/websites/fusion-point/images/zac-website-qr.png images/ 2>/dev/null
```

---

## Step 2: Create the Pitch (pitch.html)

A 2-page A4 printable document.

### Page 1: The Personal Note
Use the same warm, personal style as the Fusion Point pitch:
- Warm background (#fffcf7), Playfair Display headings, Inter body
- Decorative corner blobs in the business's accent colour
- "A Note From a Local 15-Year-Old" label
- "Hi, I'm Zac" headline
- Personal intro mentioning Manly 2095 and web design
- Compliment the business and mention what's wrong with their current site
- "I rebuilt your website from scratch, completely free"
- QR code to scan the new site
- $30/month pricing box
- Zero-pressure closing
- Sign-off with phone (0401 102 066), email (zacmanzacmanoz@gmail.com), QR to Zac's site
- Footer: "Designed for [Business]" + one-line description

### Page 2: What We Improved
- "What Your New Website Does Better" headline
- Side-by-side comparison table (red old vs green new) covering:
  - Website status/speed
  - Google search data / structured data
  - AI search optimisation
  - Contact info visibility
  - Menu/services presentation
  - Customer reviews
  - Business story
  - Mobile experience
  - Security (HTTPS)
  - Any business-specific improvements
- "What's Included" 2-column checklist (6 items with green checkmarks)
- Matching footer

---

## Step 3: Create the DNS Guide (dns-guide.html)

A single-page A4 printable guide for the client to change their nameservers.

### Research the registrar first
- Use the whois data to identify the actual registrar platform
- Search for "[registrar name] change nameservers step by step" to get exact navigation
- Common Australian registrars and their platforms:
  - Web Address Registration Pty Ltd → Crazy Domains (crazydomains.com.au)
  - GoDaddy → godaddy.com
  - Synergy Wholesale → depends on reseller
  - VentraIP → ventraip.com.au
  - Netregistry → netregistry.com.au

### CRITICAL: Check for Cloudflare Pages compatibility
- If the domain is already on Cloudflare (different account), Option A (edit DNS in existing Cloudflare) will NOT work for Pages. The domain must be on the SAME Cloudflare account as the Pages project. The only option is changing nameservers.
- If the domain is NOT on Cloudflare, changing nameservers is the standard approach.

### CRITICAL: Email safety
- Changing nameservers means ALL DNS records move. If MX, SPF, DKIM records aren't recreated on Zac's Cloudflare account, EMAIL WILL BREAK.
- The guide must say Zac will handle email records BEFORE the switch.
- Never tell the client "email won't be affected" without the caveat that Zac sets it up first.

### Guide content
- Header with business name, "Prepared by Zac Nowytarger", phone number
- Simple intro explaining what we're changing
- Email reassurance: "I'll set up your email records on the new system first. I won't ask you to make this change until everything is ready."
- Step-by-step for their specific registrar with exact click paths
- Old nameservers crossed out, new ones in green (dave.ns.cloudflare.com / shubhi.ns.cloudflare.com)
- Timing note
- "I'll handle everything else" done box with phone number
- Footer with business owner name

### Fact-check
After creating the DNS guide, launch a separate Agent to fact-check every technical claim. The agent should verify:
1. Will the approach actually work for this specific setup?
2. Is the email safety claim accurate?
3. Are the registrar navigation steps correct?
4. Are the timing estimates reasonable?
5. Are there any edge cases that could break things?

If the fact-checker finds issues, fix them before presenting to the user.

---

## Step 4: Open for Review

Open both files in the browser for the user to preview:
```bash
open pitch.html
open dns-guide.html
```

Tell the user both are ready to print with Cmd+P.
