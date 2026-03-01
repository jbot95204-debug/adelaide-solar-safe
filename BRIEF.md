# Adelaide Solar Safe — New Website Build Brief

## Business Info
- **Company:** Adelaide Solar Safe (adelaidesolarsafe.com.au)
- **Owner:** Andy Turner (established 2009). Family business — sons Brett (admin/project management) and Ash (field installing, Chief Installer)
- **Location:** 2/13-23 Unley Rd, Parkside SA 5063 (by appointment)
- **Phone:** 0438 420 561
- **Email:** hello@adelaidesolarsafe.com.au
- **Tagline:** "We won't leave you in the dark!"
- **CEC Approved Solar Retailer, CEC Member, CEC Award Finalist 2016**
- **500+ installations in Adelaide**
- **25yr panel warranty, 5/10yr inverter warranty**

## Services
1. Residential Solar Power Systems (grid-connected)
2. Battery Storage (backup power, self-consumption, VPP)
3. EV Charging Systems (Zappi etc)
4. Commercial Solar
5. In-Home Energy Audits (free)
6. System Design & Monitoring

## Brands They Carry
SMA, Tesla Powerwall, REC, QCells, LG Chem, SolarEdge, Enphase, Fronius, Sonnen

## Current Site Problems (from analysis)
- Looks like 2015 — Beanstalk template, purple/yellow, cluttered layout
- No clear hero CTA above the fold
- No social proof (reviews/ratings) visible immediately
- Too many nav items (7+) — customers don't browse solar sites like a catalogue
- Not mobile optimised — two-column layout with sidebars
- "Zero Solar" promo is confusing without context
- Brand logos crammed into footer looks cluttered
- Contact form has 9 radio buttons — overwhelming
- Embedded Facebook widget looks unprofessional
- Benefits page is a wall of unformatted text
- No battery/EV content prominent despite being growth areas

## Design Requirements

### Tech Stack
- Static HTML/CSS/JS — single index.html with anchor sections
- Tailwind CSS via CDN for rapid modern styling
- No build tools, no frameworks, no WordPress
- Mobile-first responsive
- Fast loading (<2 seconds)
- SEO-ready (meta tags, structured data, Open Graph)

### Colour Scheme
- Primary: Deep navy (#1a2332) — trust, professionalism
- Accent: Warm amber/gold (#f59e0b) — energy, solar
- Secondary: Clean white backgrounds with light grey (#f8fafc) alternating sections
- Text: Dark slate (#1e293b) body, white on dark backgrounds
- Success green (#22c55e) for CTAs and positive indicators

### Structure (Single Page with anchor nav)

#### 1. Sticky Header
- Logo (left), Nav links (center), Phone number + "Get Quote" button (right)
- Nav: Home | Services | About | Reviews | Contact
- Mobile: hamburger menu
- Phone number clickable (tel: link)

#### 2. Hero Section
- Full-width background: gradient overlay on a solar rooftop image (use placeholder)
- H1: "Adelaide's Trusted Solar & Battery Experts"
- Sub: "Family-owned since 2009. CEC Approved. 500+ local installations."
- Two CTAs: "Get Your Free Quote" (primary amber) + "Call 0438 420 561" (outline white)
- Trust badges row below: CEC Approved Retailer | 15+ Years Experience | 500+ Installs | 25 Year Warranty

#### 3. Services Section
- 4 cards in a grid:
  - ☀️ Solar Power Systems — "Custom-designed grid-connected solar for your home. Reduce bills by up to 80%."
  - 🔋 Battery Storage — "Store your solar energy. Backup power when the grid goes down. VPP ready."
  - ⚡ EV Charging — "Future-proof your home with smart EV charging. Zappi & more."
  - 🏢 Commercial Solar — "Complete project management for businesses. Design to commissioning."
- Each card has an icon, title, 2-line description, and "Learn More →" link

#### 4. Why Choose Us / About Section
- Split layout: Team photo on left, content on right
- "A Local Family You Can Trust"
- Brief story: Andy established in 2009, Brett handles project management, Ash is Chief Installer
- Key points with checkmark icons:
  - ✅ CEC Accredited — Clean Energy Council Approved Retailer
  - ✅ Local SA Business — living in southern Adelaide for 25+ years
  - ✅ Full Service — from energy audit to installation to monitoring
  - ✅ Premium Brands — SMA, Tesla, REC, Enphase, Fronius, QCells
  - ✅ Warranty Backed — 25yr panels, 5-10yr inverters

#### 5. Social Proof / Reviews Section
- Large star rating display: "★★★★★ Rated 5/5 on SolarQuotes" (or whatever their actual rating is)
- 3 testimonial cards with customer name, suburb, and quote
- "Read more reviews on Google →" link
- Brand logos in a clean single row (not crammed): SMA | Tesla | REC | QCells | Enphase | Fronius

#### 6. CTA / Quote Section
- Dark background section
- "Ready to Go Solar? Get Your Free Quote Today"
- Simple form: Name, Phone, Email, Suburb, "What are you interested in?" (dropdown: Solar, Battery, EV Charging, Commercial, Not Sure), Message (optional)
- Big amber "Get My Free Quote" button
- "Or call us: 0438 420 561"
- Privacy note: "We'll never share your details. Expect a call within 24 hours."

#### 7. Footer
- Company info, address, phone, email
- Quick links
- CEC Approved Retailer badge
- "© 2026 Adelaide Solar Safe. ABN [their ABN]."
- Social links (Facebook)

### Additional Pages (linked from nav/footer)
- /commercial — dedicated commercial solar page
- /battery-storage — dedicated battery page
- /ev-charging — dedicated EV charging page

### SEO
- Title: "Adelaide Solar Safe — Solar Panels, Batteries & EV Charging Adelaide"
- Description: "Adelaide's trusted family-owned solar installer since 2009. CEC Approved. Solar panels, battery storage, EV charging. Free quotes. Call 0438 420 561."
- Schema.org LocalBusiness markup
- Open Graph tags for social sharing

### Placeholder Images
Use these Unsplash placeholder URLs (will be replaced with real photos):
- Hero: https://images.unsplash.com/photo-1509391366360-2e959784a276?w=1920 (solar panels on roof)
- Team: https://images.unsplash.com/photo-1560250097-0b93528c311a?w=800 (professional man - placeholder for team)
- Solar install: https://images.unsplash.com/photo-1508514177221-188b1cf16e9d?w=800
- Battery: https://images.unsplash.com/photo-1620714223084-8fcacc6dfd8d?w=800

Build the complete website as index.html with inline Tailwind CSS. Make it production-ready.
