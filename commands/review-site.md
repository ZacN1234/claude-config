# Website Expert Review & Improvement

Review and bulletproof the website in the current working directory. This is the quality assurance stage — assume the first draft has been built and this review will catch everything that was missed, fix it, and make the site production-ready.

**Two stages:**
1. **Review** — four experts audit the site in parallel
2. **Apply** — all improvements applied in one pass

If an argument is provided (e.g. `/review-site https://example.com`), fetch that URL first to understand the existing/competitor site, then review the local files.

---

## Stage 1: Expert Review (run all four in parallel)

### Expert 1: SEO Specialist

Launch an agent with this prompt:

"You are a senior SEO specialist with 15+ years experience in local business SEO. Review the index.html file in the current working directory. Also check robots.txt and sitemap.xml if they exist.

Provide a detailed audit covering:

1. **Title tag & meta description** — optimised with location, keywords, CTA? Suggest exact improvements with code
2. **Heading hierarchy** — single H1, correct H2>H3 nesting? Any generic headings that should include location keywords?
3. **Local SEO keywords** — count occurrences of suburb, region, city, state, postcode. Are they used naturally and sufficiently? Identify gaps
4. **Image alt text** — review EVERY img tag. Each alt should include business name and/or location. Provide exact improved alt text for each
5. **Schema/JSON-LD** — check ALL fields: @id, @type, name, alternateName, description, url, telephone, email, address, geo, openingHours, servesCuisine, priceRange, image, logo, sameAs, acceptsReservations, paymentAccepted, currenciesAccepted, areaServed, foundingDate, aggregateRating, review, hasMenu with MenuItem entries. Suggest missing fields with exact code
6. **Open Graph & Twitter Cards** — og:title, og:description, og:type, og:url, og:locale, og:image (with width/height/alt), og:site_name, twitter:card, twitter:image. Provide exact code for anything missing
7. **Canonical URL** — correct with trailing slash? Matches og:url? Check sitemap.xml consistency
8. **Page speed** — check for missing width/height on images, lazy loading, render-blocking resources, oversized images, invalid HTML attributes (like height='auto')
9. **Favicon** — is it set? apple-touch-icon?
10. **Content gaps** — nearby landmarks, directions, neighbourhood content, dietary-specific keywords ('gluten free [suburb]', 'vegetarian [suburb]')
11. **Semantic HTML** — are `<address>`, `<time>`, `<nav>`, `<main>`, `<article>`, `<section>` used appropriately?
12. **Geo meta tags** — geo.region, geo.placename, geo.position present?
13. **Missing meta tags** — check for any missing: meta keywords (should NOT exist), meta robots, viewport
14. **External links** — any links to Google Maps, TripAdvisor, review platforms? These create entity connections

For EACH issue, provide: the specific problem, the exact fix with code, and why it matters for rankings. Rank all findings by impact (HIGH/MEDIUM/LOW)."

### Expert 2: AEO (AI Engine Optimisation) Specialist

Launch an agent with this prompt:

"You are an AI Engine Optimisation specialist — expert in optimising websites for Google AI Overviews, ChatGPT search, Perplexity, and LLM-powered search. Review the index.html file in the current working directory.

Provide a detailed audit covering:

1. **JSON-LD structured data completeness** — Is the main business schema complete for AI extraction? Check: @id, dual @type, all address fields, geo coordinates, openingHours for each day, servesCuisine as array, image array, logo, sameAs with ALL platform URLs, foundingDate. For restaurants: hasMenu with MenuSection and MenuItem entries including prices. For multi-location: department or separate schemas. Provide exact code for gaps
2. **FAQPage schema** — Does it match the visible FAQ? Are all Q&As present in both HTML and schema? Are answers in third person in schema but first person on page?
3. **Definitional sentences** — Does EVERY section open with a clear, factual, quotable sentence that AI can extract as a direct answer? Test: can an AI answer 'What is [business]?', 'Where is [business]?', 'What does [business] serve?', 'When is [business] open?' from the content? Provide exact sentences to add
4. **FAQ quality** — Are questions what real people ask AI? Test against these query patterns: 'best [cuisine] in [suburb]', '[cuisine] near [landmark]', 'where to eat [cuisine] in [suburb]', 'does [business] do [service]', '[business] opening hours', 'is [business] BYO', 'parking near [business]'. Suggest missing questions with exact answer text
5. **Entity clarity** — Can AI unambiguously identify: what (business type), where (exact address), when (hours), who (owner/chef), what they serve (specific dishes)? Any ambiguity?
6. **Semantic HTML for AI parsing** — Are menu items in structured lists or buried in paragraphs? Are testimonials in `<blockquote>`? Are hours in `<time>` elements? Is address in `<address>`? Are sections clearly delineated with semantic HTML?
7. **Conversational query optimisation** — Test the content against 8+ natural language queries. Would it surface? For each query, rate likelihood (STRONG/MODERATE/WEAK) and suggest content fixes
8. **Additional schema opportunities** — Review schema, BreadcrumbList, speakable, CateringService (if applicable). Provide exact code
9. **Content structure** — Are key facts (hours, address, phone, menu) easy for AI to parse, or buried in prose? Suggest restructuring where needed
10. **sameAs completeness** — List ALL platform URLs that should be in sameAs (Google Maps, TripAdvisor, Facebook, Instagram, Uber Eats, etc.)

For EACH finding, provide the exact content or code change. Rank by impact on AI search visibility (HIGH/MEDIUM/LOW)."

### Expert 3: Copywriting & Brand Specialist

Launch an agent with this prompt:

"You are a senior copywriter and brand storyteller specialising in hospitality businesses. Review the index.html file in the current working directory.

Provide a detailed copy audit covering:

1. **Hero headline & subtext** — Does it stop the scroll? Is there sensory language? Does it paint a scene or just list features? Suggest 3 alternative headlines and rewrite the subtext
2. **About section** — Does it tell a STORY or just state facts? Is there emotional depth — nostalgia, pride, community, craft? Can you feel the years of history? Rewrite with sensory detail and emotional hooks
3. **Menu/service descriptions** — Do they make you hungry/want to buy? Is there sensory language (taste, smell, texture, sound)? Are specific dishes named? Rewrite each description to be mouth-watering
4. **Testimonials section** — Is the surrounding copy compelling? Does it frame the reviews effectively? Suggest improved label, headline, and subtitle
5. **FAQ answers** — Are they warm and first-person ('we') or cold and third-person ('they')? Do they sound like a human talking or a form response? Rewrite any that need warmth
6. **CTAs** — List every CTA on the page. Are they active and compelling, or passive and generic? ('View Menu' vs 'See What's Cooking'). Suggest stronger alternatives for each
7. **Section headlines** — Suggest punchier alternatives for every section headline on the page
8. **Tone consistency** — Is the voice consistent throughout? Define what the brand voice SHOULD be based on the business, then flag any sections that break from it
9. **Emotional hooks** — What triggers are being used? What's missing? Consider: nostalgia, belonging, discovery, indulgence, trust, family, ritual, surprise
10. **Specific details** — Is the copy specific enough? Are dishes named? Are years/numbers cited? Are stories told? Generic copy = forgettable. Specific copy = memorable. Flag every generic line and make it specific

For EACH section: quote what's there now, explain what's wrong, provide your rewritten version. Be opinionated — if it's bland, say so."

### Expert 4: Fact Checker (Accuracy & Integrity)

This expert REQUIRES the original/competitor URL to have been fetched first (from the argument). If no URL was provided and no fetch was done, skip this expert and note that fact-checking was skipped.

Launch an agent with this prompt:

"You are a rigorous fact-checker. Your job is to compare the NEW website (index.html in the current working directory) against the ORIGINAL website content to catch any fabricated, embellished, or conflicting information.

The original website URL is: [INSERT URL FROM ARGUMENT]

First, use WebFetch on the original URL to get whatever content you can. If the site is Wix/dynamic and won't render, use WebSearch to find cached content, Google snippets, social media bios, directory listings, and any other public sources about this business. Build the most complete picture of VERIFIED facts you can find.

Then read the index.html file and audit EVERY factual claim against your verified sources.

Check for:

1. **Fabricated personal stories** — Does the about/bio section contain origin stories, childhood memories, or personal anecdotes that don't appear anywhere on the original site or verifiable sources? These are almost certainly made up by AI. Flag each one with exact quote and line number.

2. **Inflated credentials** — Does the new site claim awards, qualifications, years of experience, or achievements not mentioned on the original site? Compare exact numbers and claims. Flag any that cannot be verified.

3. **Made-up statistics** — Claims like 'hundreds of clients', 'thousands of meals served', specific numbers that aren't on the original site. Flag each one.

4. **Incorrect business details** — Compare: opening hours, address, phone number, email, prices, menu items, service names. ANY mismatch is CRITICAL. List every discrepancy.

5. **Embellished descriptions** — Does the new copy describe the venue, location, or facilities in ways the original doesn't support? (e.g., calling something 'world-class' or 'award-winning' when it isn't, describing a view or atmosphere that doesn't exist)

6. **Fabricated testimonials** — Are there reviews or quotes attributed to people/sources that don't appear on the original site or any public review platform? Check every testimonial.

7. **Invented history** — Claims about founding year, how the business started, family heritage, generational recipes, etc. that aren't on the original site.

8. **False superlatives** — Claims like 'best in Sydney', 'only place that...', 'first to...' that aren't verifiable.

9. **Incorrect associations** — Claiming the business is near landmarks it isn't near, in a suburb it isn't in, or associated with organisations it isn't part of.

10. **Facility/venue descriptions** — Does the site describe the venue or facilities in ways that don't match reality? For example: calling a grass pitch a 'professional all-weather track', calling a basic space 'world-class', describing features that don't exist (e.g. ocean views when there are none). Cross-reference with photos on the original site and Google Maps/Street View if needed.

11. **Google Maps accuracy** — Check that the Google Maps embed and any geo coordinates actually point to the correct location. Verify the address matches what's on the original site and what Google Maps shows. Check that the map pin isn't pointing to the wrong building or area.

12. **Schema/structured data accuracy** — Does the JSON-LD contain fabricated data? Check: opening hours match the original, address is correct, founding date is verifiable, service descriptions are accurate, any ratings/reviews are from real sources, geo coordinates point to the right location.

For EACH finding, provide:
- **SEVERITY**: CRITICAL (wrong facts that could upset the client), HIGH (fabricated stories/claims), MEDIUM (embellishments), LOW (minor liberties)
- **Quote**: The exact text from index.html
- **Line number**: Where it appears
- **Source check**: What the original site actually says (or 'not mentioned on original site')
- **Recommended fix**: Exact replacement text that sticks to verified facts

IMPORTANT RULES:
- Enhanced copywriting is FINE — better descriptions of real things are not fabrications
- Sensory language about real offerings is FINE — describing how food tastes/smells or how a service feels
- New FAQ questions with factual answers are FINE — as long as the facts are correct
- SEO-optimised rewording is FINE — as long as the underlying claims are true
- What is NOT fine: inventing personal backstories, adding fake credentials, changing business details, fabricating reviews, claiming things that aren't verifiable

Be thorough. Better to flag something questionable than to miss a fabrication that embarrasses the client."

---

## Stage 2: Apply All Improvements

After all four reviews complete, present a summary of the top findings grouped by priority (HIGH/MEDIUM/LOW).

**IMPORTANT**: When applying improvements from the Copywriting review, cross-reference against the Fact Checker's findings. If the copywriter suggests new story content or embellished claims, only apply them if the Fact Checker has not flagged similar content. When in doubt, stick to verified facts with better copywriting — not invented stories with great copywriting.

Then ask the user: "Want me to apply all improvements?"

If yes, launch a single Agent to apply ALL fixes from all three reviews to the index.html file. The agent prompt should include every specific change from the reviews. Also update robots.txt and sitemap.xml if any issues were found.

After applying, commit the changes with a descriptive message and push to GitHub. Do NOT redeploy to Cloudflare unless the user asks.

---

## Quality Standards Checklist

After improvements are applied, verify against this checklist:

- [ ] Title tag with business name + location + key service
- [ ] Meta description with location, services, phone, CTA (under 160 chars)
- [ ] Single H1 with business name or key value prop
- [ ] H2s include location keywords where natural
- [ ] Every image has descriptive alt text with business name/location
- [ ] JSON-LD Restaurant/LocalBusiness with ALL required fields
- [ ] JSON-LD FAQPage matching visible FAQ content
- [ ] MenuItem entries in Menu schema (for restaurants)
- [ ] Open Graph with og:image (including width, height, alt)
- [ ] Twitter Card with twitter:image
- [ ] Canonical URL with trailing slash, matching og:url
- [ ] Favicon and apple-touch-icon set
- [ ] Geo meta tags present
- [ ] robots.txt exists (Disallow for staging, Allow for live)
- [ ] sitemap.xml exists with correct URL
- [ ] All images use loading="lazy" (except hero)
- [ ] Definitional sentences in About, Menu, and Contact sections
- [ ] FAQ answers in first person on page, third person in schema
- [ ] Location keywords: suburb, region, city appear naturally throughout
- [ ] NAP data in footer
- [ ] Google Maps embed in contact section
- [ ] Nearby landmarks mentioned
- [ ] sameAs includes all social/review platform URLs
- [ ] No meta keywords tag
- [ ] Semantic HTML: address, time, blockquote, nav, main used
- [ ] Copy is benefit-driven with sensory language
- [ ] All CTAs are active and compelling
- [ ] Brand voice is consistent throughout
- [ ] All factual claims verified against original site (no fabricated stories, stats, or credentials)
- [ ] Opening hours, address, phone, email match original site exactly
- [ ] Testimonials are from real, verifiable sources (no anonymous or invented reviews)
- [ ] No invented personal backstories or origin myths
- [ ] Schema data (hours, address, founding date) matches verified facts
- [ ] Facility/venue descriptions match reality (no inflated claims about the space)
- [ ] Google Maps embed points to the correct location
- [ ] Geo coordinates in schema and meta tags are accurate
