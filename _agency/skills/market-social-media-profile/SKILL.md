# /market social-media-profile

## Overview

Run this skill to generate a fully optimized social media profile for a client across Instagram, Facebook, and TikTok. It uses the client's BRAND-VOICE.md and client-config.json to produce keyword-rich, SEO-optimized profile copy that drives discoverability, builds trust, and positions the brand correctly on each platform.

**Command:** `/market social-media-profile <client_slug>`

**Example:** `/market social-media-profile emanuel-blueboard`

**Output file:** `SOCIAL-MEDIA-PROFILE.md` saved to `clients/<client_slug>/brand-brain/`

---

## When This Skill Is Invoked

- User runs `/market social-media-profile <client_slug>`
- User asks to "set up the Instagram profile" or "optimize the bio"
- User is onboarding a new client and needs profiles created before content starts
- User wants to audit or refresh an existing client's profiles

---

## Step 1 — Read Client Files

Before generating anything, read both files:

1. `clients/<client_slug>/brand-brain/BRAND-VOICE.md`
2. `clients/<client_slug>/brand-brain/client-config.json`

Extract these key facts:
- Client full name and short name
- Niche and services
- Location and service area
- Phone number
- Website URL
- Years in business and projects completed
- Signature phrases
- Banned words
- Brand voice dimensions (formal/casual, serious/playful, bold/reserved scores)
- Primary and secondary archetypes

If either file is missing, stop and tell the user: "Please run `/market brand <website>` first to generate BRAND-VOICE.md before running this skill."

---

## Step 2 — Keyword Research

Before writing any copy, identify the 10 most important search keywords for this client based on their niche and location.

Apply this logic:

**Service keywords** — what people type when they need this service:
- Format: `[service] + [location]`
- Example: "plastering contractor Framingham MA", "blueboard installation MetroWest"

**Problem keywords** — what people type when they have a problem:
- Format: `[problem] + [location]`
- Example: "cracked plaster repair Massachusetts", "water damage wall repair MetroWest MA"

**Trade keywords** — industry terms real customers and GCs search:
- Example: "skim coat contractor", "blueboard installer", "veneer plaster MA"

**Trust keywords** — terms that signal credibility:
- Example: "licensed insured plasterer MA", "HIC licensed contractor"

Output a ranked keyword list. Mark the top 5 as PRIORITY — these must appear somewhere in every profile.

---

## Step 3 — Platform Research

For each platform, check the reference accounts in client-config.json.

Look at how the top-performing competitor in the niche structures their:
- Name field
- Bio / About section
- Link usage
- Highlight categories (Instagram)
- Page category (Facebook)
- Pinned content strategy

Note what works and what gaps exist that the client can own.

---

## Step 4 — Generate Instagram Profile

### 4.1 Username / Handle
- Should be clean, short, memorable
- Ideally contains the primary service or location keyword
- No random numbers if avoidable
- Recommend 3 options ranked by SEO value

Format:
```
Option 1 (recommended): @emanuelplasteringma
Option 2: @emanuelblueboard
Option 3: @emanuelblueboard_ma
Reasoning: [why option 1 is strongest for SEO]
```

### 4.2 Name Field (30 characters max)
This is Instagram's most important SEO field — it is indexed and searchable.
Must contain the primary service keyword and location.

Format:
```
Recommended: Emanuel | Plastering MA
[character count: 26/30]
Keyword value: "Plastering" + "MA" = searchable by homeowners and GCs in Massachusetts
```

Write 3 options. Rank by SEO strength.

### 4.3 Bio (150 characters max)
Structure every bio with this exact formula:
- Line 1: Credibility anchor (years, projects, location)
- Line 2: Core services (keyword-rich, comma separated)
- Line 3: Brand differentiator (signature phrase adapted)
- Line 4: CTA with emoji pointing to link

Rules:
- Use line breaks — one idea per line
- Include at least 2 priority keywords naturally
- Match brand voice exactly — check boldness and seriousness scores
- No banned words
- No exclamation marks if brand is serious (score below 4/10)

Write 3 bio options:
- Option A: Lead with credentials
- Option B: Lead with differentiator
- Option C: Lead with location + service

### 4.4 Link in Bio
Recommend what to put here based on what the client has:
- If website exists: link directly to it
- If no website: recommend a simple link page with phone, Google Maps, and one CTA
- Note: Instagram allows only one link — make it count

### 4.5 Story Highlights
Recommend 5 highlight categories with:
- Category name (short, clear)
- What content goes inside
- Suggested cover color (aligned with brand aesthetics)

Standard contractor highlight structure:
| Highlight Name | Content Inside | Cover Color |
|---|---|---|
| Our Work | Before/after job photos and videos | Brand primary |
| Services | One story per service with description | Brand secondary |
| Process | How it works — 4-5 step walkthrough | Neutral |
| Reviews | Screenshots of Google reviews, testimonials | Trust green |
| About | Who we are, team, behind the scenes | Warm neutral |

Adapt names and content to the specific client niche.

### 4.6 Pinned Posts Strategy
Recommend what the first 3 pinned posts should be when the account launches:
- Post 1: Best before/after transformation (social proof)
- Post 2: "Who we are" introduction reel (trust)
- Post 3: Most impressive technical work (authority)

Explain why this order builds the right first impression.

### 4.7 Instagram SEO Notes
List 5 specific actions to improve Instagram discoverability:
- Alt text strategy for posts
- Caption keyword placement (first line matters most)
- Location tagging approach
- Hashtag strategy reminder (already in hashtag agent — reference it)
- Story keyword usage

---

## Step 5 — Generate Facebook Page Profile

### 5.1 Page Name
Facebook page name should match the legal business name exactly for trust and search.
Recommend the exact string to use.

### 5.2 Page Category
Recommend the single most accurate Facebook category.
For contractors this is usually: "Contractor", "Home Improvement", or the specific trade.
Note: Category affects how Facebook shows the page in local search.

### 5.3 Page Username / URL
Facebook allows a custom URL: facebook.com/yourpagename
Recommend a clean, keyword-rich username.
Format: `facebook.com/EmanuelbluboardMA` or similar.

### 5.4 Short Description (255 characters)
This appears in search results and on the page header.
Must be keyword-dense and action-oriented.
Include: primary service + location + years + one differentiator + CTA.

Write 2 options.

### 5.5 Long Description / About Section
Full paragraph — no character limit.
Structure:
- Paragraph 1: Who they are, how long, where (keyword-rich)
- Paragraph 2: What makes them different (brand differentiator)
- Paragraph 3: Services list (keyword-rich)
- Paragraph 4: Service area (location keywords for local SEO)
- Paragraph 5: CTA — how to get in touch

This section is indexed by Google. Write it with both Facebook users and Google search in mind.

### 5.6 Contact Information Checklist
List every field that must be filled in on the Facebook Page:
- Phone number
- Website
- Email
- Address or service area
- Hours
- Price range (if applicable)
- WhatsApp button (if client uses it)

Mark each as REQUIRED or OPTIONAL. Incomplete contact info hurts local search ranking.

### 5.7 Facebook Local SEO Notes
5 specific actions to improve Facebook local discoverability:
- How to set up service area correctly
- Why reviews matter for local ranking and how to get the first 5
- Check-in strategy for job sites
- Local awareness ad setup (if budget allows later)
- Linking Facebook Page to Google Business Profile

---

## Step 6 — Generate TikTok Profile

### 6.1 Username
TikTok username rules: letters, numbers, underscores, periods. Max 24 characters.
Recommend 3 options — prioritize memorability and niche keywords.

### 6.2 Display Name (30 characters)
Same SEO principle as Instagram — this is searchable.
Include service keyword and location.

### 6.3 Bio (80 characters only — much shorter than Instagram)
80 characters is tight. Every word must earn its place.
Structure: [who] + [what] + [where] + [CTA]
Example: `Plastering & blueboard | MetroWest MA | Free estimates ↓`

Write 3 options.

### 6.4 Link
TikTok allows one link (requires 1000+ followers on personal accounts, or immediately on Business accounts).
Recommend same link as Instagram.
Note: If under 1000 followers, advise client to add phone number in bio instead temporarily.

### 6.5 TikTok Content Positioning Strategy
TikTok is different from Instagram — algorithm is purely interest-based, not follower-based.
New accounts can go viral immediately if content is strong.

Recommend positioning strategy specific to the niche:

**Content angle for trades on TikTok:**
- "Satisfying trades" content performs extremely well (smooth plaster reveals, clean finishes)
- Educational "did you know" format performs well for homeowners
- "POV: hiring the right contractor" format drives engagement
- Before/after reveals are the highest-performing format in home improvement

**Posting frequency:** 3–5x per week minimum for algorithm traction in first 30 days
**Optimal video length:** 15–30 seconds for maximum completion rate
**Audio strategy:** Use trending sounds from TikTok's commercial music library only (business accounts)

### 6.6 TikTok SEO Notes
TikTok is now a search engine — especially for Gen Z and millennials researching services.

5 specific actions:
- Use keywords in the first line of every caption — TikTok indexes caption text
- Say keywords out loud in videos — TikTok auto-transcribes and indexes spoken words
- Use specific hashtags: mix of niche (#plastering #skimcoat) + location (#massachusetts #metrowest) + discovery (#homeimprovement #contractor)
- Pin the best-performing video — it becomes the first impression
- Respond to every comment in first hour — TikTok algorithm rewards early engagement velocity

---

## Step 7 — Cross-Platform Consistency Audit

After generating all three profiles, run a consistency check:

| Element | Instagram | Facebook | TikTok | Consistent? |
|---|---|---|---|---|
| Business name | | | | |
| Core service keywords | | | | |
| Location keywords | | | | |
| Phone number | | | | |
| Website link | | | | |
| Brand voice tone | | | | |
| Visual identity note | | | | |

Flag any inconsistencies and recommend fixes.

---

## Step 8 — Output File

Save everything to: `clients/<client_slug>/brand-brain/SOCIAL-MEDIA-PROFILE.md`

Structure the output file as:

```markdown
# Social Media Profile Guide
## [Client Name]
### Generated: [Date]

---

## Keywords (Priority)
[ranked keyword list]

---

## Instagram
### Username options
### Name field
### Bio (3 options)
### Link in bio
### Story highlights
### Pinned posts strategy
### SEO notes

---

## Facebook
### Page name
### Category
### Username/URL
### Short description
### Long description / About
### Contact checklist
### Local SEO notes

---

## TikTok
### Username options
### Display name
### Bio (3 options)
### Link
### Content positioning strategy
### SEO notes

---

## Cross-platform consistency audit

---

## Implementation checklist
[ ] Instagram profile updated
[ ] Facebook Page created and filled
[ ] TikTok account created
[ ] All links pointing to same destination
[ ] Phone number consistent across all platforms
[ ] First highlight covers created
[ ] First 3 Instagram posts pinned
[ ] Facebook reviews requested from past customers
```

---

## Scoring

After generating the profiles, score the overall social media presence readiness:

| Dimension | Score | Notes |
|---|---|---|
| Keyword coverage | /10 | Are priority keywords in all key fields? |
| Bio clarity | /10 | Can a visitor understand what this business does in 5 seconds? |
| Trust signals | /10 | License, years, location, contact info present? |
| CTA clarity | /10 | Is it obvious what to do next? |
| Cross-platform consistency | /10 | Same brand, same message everywhere? |
| **Overall** | **/50** | |

Provide 3 specific improvement recommendations based on the lowest-scoring dimensions.
