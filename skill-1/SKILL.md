# SKILL 1: Entity Foundation Builder
## Dennis Yu Framework - Digital Infrastructure & Tracking Setup

### PURPOSE
Build the digital plumbing and entity infrastructure that makes all SEO efforts measurable and effective. This skill addresses Yellow Path businesses from SKILL 0 that scored below 20/30 in Section 2 (Digital Infrastructure).

### WHEN TO USE THIS SKILL
- SKILL 0 score: Yellow Path (50-74) with Section 2 below 20 points
- Business has good operations but missing infrastructure
- No conversion tracking or incomplete tracking
- Agency owns data/accounts (need to transfer ownership)
- Website exists but needs optimization
- Google Business Profile unclaimed or not optimized

### PREREQUISITES (from SKILL 0)
- ✅ Operations are solid (Section 1 score above 15)
- ✅ Review rating above 4.0 stars
- ✅ At least 10 satisfied customers
- ✅ Can handle current lead volume
- ⚠️ Digital infrastructure incomplete (Section 2 below 20)

### TIME TO COMPLETE
- 2-4 weeks of focused work
- Varies by complexity of current setup
- Some tasks are one-time, others require ongoing maintenance

---

## DENNIS YU FOUNDATION PRINCIPLES

### The Entity Framework
The internet is structured around **Entities** connected in the Knowledge Graph:
- **Entity = A noun/thing** (you, your business, locations, products)
- **KGM ID = Knowledge Graph Machine ID** (unique identifier for each entity)
- **Entity Objects = Digital representations** (owned: website | rented: Facebook, YouTube, LinkedIn)
- **Goal: Make Google understand WHO you are and WHAT you do**

### Digital Plumbing (Tracking)
**Dennis Yu's Rule:** "If you can't measure it, you can't improve it."
- Must track from first click → CRM → closed deal → revenue
- End-to-end attribution prevents agency fraud
- Data ownership is non-negotiable
- Tracking must exist BEFORE spending on amplification

### The Infrastructure Stack
**4 Layers of Foundation:**
1. **Entity Layer:** Google knows who you are (GBP, schema, consistent NAP)
2. **Tracking Layer:** Can measure results (GA4, GTM, pixels, CRM integration)
3. **Property Layer:** Own your assets (website, data ownership)
4. **Optimization Layer:** Site structure supports SEO (architecture, pages, content)

---

## SKILL EXECUTION PROTOCOL

This skill is divided into 4 phases, executed sequentially:

**PHASE 1: DISCOVERY & AUDIT (Week 1)**
- Assess current state
- Identify what exists vs what's missing
- Document access issues
- Create implementation roadmap

**PHASE 2: DATA OWNERSHIP & TRACKING (Week 1-2)**
- Transfer admin access from agencies
- Set up conversion tracking infrastructure
- Implement GA4 + GTM properly
- Connect CRM for lead tracking

**PHASE 3: ENTITY ESTABLISHMENT (Week 2-3)**
- Claim/optimize Google Business Profile
- Implement schema markup
- Ensure NAP consistency
- Set up entity objects across platforms

**PHASE 4: WEBSITE OPTIMIZATION (Week 3-4)**
- Homepage as entity hub
- Service pages optimization
- Location pages creation
- Internal linking structure

---

## PHASE 1: DISCOVERY & AUDIT (Week 1)

### STEP 1.1: CURRENT STATE ASSESSMENT

Ask the business these questions and document responses:

**Digital Properties Inventory:**
1. "What is your website URL?"
2. "Do you have a Google Business Profile? What's the listing URL?"
3. "What social media accounts do you have? (Facebook, Instagram, LinkedIn, YouTube, etc.)"
4. "Do you have Google Ads, Local Service Ads, or other paid campaigns running?"
5. "Do you use any CRM software?" (Service Titan, Jobber, HubSpot, Salesforce, etc.)

**Access & Ownership:**
6. "Do you have admin access to your Google Analytics?"
7. "Do you have admin access to your Google Business Profile?"
8. "Do you have admin access to your website/hosting?"
9. "If you work with an agency, what do they control?"
10. "Do you have all login credentials documented securely?"

**Tracking & Measurement:**
11. "How do you currently track where leads come from?"
12. "Can you trace a lead from first click through to closed deal?"
13. "Do you know your cost per lead by marketing channel?"
14. "Do you use call tracking?"
15. "Do you have Google Tag Manager installed?"

**Website Structure:**
16. "How many pages does your website have?"
17. "Do you have separate pages for each service you offer?"
18. "Do you have separate pages for each location/city you serve?"
19. "When was your website last updated?"
20. "Who built your website and who maintains it?"

---

### STEP 1.2: TECHNICAL AUDIT

Use these tools to assess current state:

**Website Technical Audit:**
```
Tools to use:
- PageSpeed Insights: https://pagespeed.web.dev/
- Mobile-Friendly Test: https://search.google.com/test/mobile-friendly
- Schema Markup Validator: https://validator.schema.org/
- Screaming Frog (free version): Desktop crawler for site structure
```

**Check for:**
- [ ] Site loads in under 3 seconds on mobile
- [ ] Mobile-responsive design
- [ ] HTTPS (SSL certificate)
- [ ] Schema markup present (LocalBusiness, Organization)
- [ ] XML sitemap exists
- [ ] Robots.txt configured correctly
- [ ] Google Analytics installed
- [ ] Google Tag Manager installed
- [ ] Conversion tracking pixels present

**Google Business Profile Audit:**
```
Access: https://business.google.com/
```

**Check for:**
- [ ] Profile claimed and verified
- [ ] Business name matches website exactly
- [ ] Address, phone, hours correct (NAP consistency)
- [ ] Primary category selected correctly
- [ ] All relevant categories added (max 10)
- [ ] Service area defined (if applicable)
- [ ] Business description complete (750 characters max)
- [ ] 20+ photos uploaded (exterior, interior, team, work)
- [ ] Products/Services listed
- [ ] Posts published (at least 1 per week)
- [ ] Q&A section managed
- [ ] Reviews responded to (good and bad)
- [ ] Attributes selected (women-led, veteran-owned, etc.)

**Google Analytics Audit:**
```
Access: https://analytics.google.com/
```

**Check for:**
- [ ] GA4 property exists (Universal Analytics deprecated)
- [ ] Data stream configured for website
- [ ] Conversions defined (form submissions, calls, purchases)
- [ ] Goals configured (if still on UA)
- [ ] User has admin access (not just viewer)
- [ ] Cross-domain tracking (if applicable)
- [ ] Internal traffic filtered out
- [ ] Referral exclusions configured
- [ ] E-commerce tracking (if applicable)

---

### STEP 1.3: GAP ANALYSIS

Create a spreadsheet documenting:

| Component | Current State | Desired State | Gap | Priority | Owner | Timeline |
|-----------|--------------|---------------|-----|----------|-------|----------|
| GA4 Setup | Not installed | Fully configured | High | Internal | Week 1 | |
| GTM | Not installed | Installed + configured | High | Internal | Week 1 | |
| GBP | Claimed, not optimized | Fully optimized | Medium | Internal | Week 2 | |
| Schema | None | LocalBusiness + FAQ | High | Developer | Week 2 | |
| Call Tracking | None | CallRail integrated | Medium | Internal | Week 2 | |
| CRM Integration | Manual entry | Auto-sync with GA4 | Low | Developer | Week 3 | |
| Location Pages | None (0) | 5 pages created | High | Content | Week 3 | |

**Priority Levels:**
- **High:** Blocks other work, must fix first
- **Medium:** Important but not blocking
- **Low:** Nice to have, can defer

---

### STEP 1.4: CREATE IMPLEMENTATION ROADMAP

Based on gap analysis, create a phased plan:

**Week 1 Priorities (Must Complete):**
1. Transfer admin access from agency (if applicable)
2. Install Google Tag Manager
3. Set up GA4 properly
4. Configure basic conversion tracking

**Week 2 Priorities:**
1. Optimize Google Business Profile
2. Implement schema markup
3. Set up call tracking (optional but recommended)
4. Ensure NAP consistency across web

**Week 3 Priorities:**
1. Audit website architecture
2. Create missing service pages
3. Create location pages (start with top 5)
4. Implement internal linking structure

**Week 4 Priorities:**
1. Test all tracking (end-to-end)
2. Train team on new systems
3. Document all processes
4. Verify data ownership

---

## PHASE 2: DATA OWNERSHIP & TRACKING (Week 1-2)

### STEP 2.1: TRANSFER ADMIN ACCESS (CRITICAL)

**Why This Matters:**
- If agency owns your accounts, you lose everything when you leave
- Data hostage is unethical but common
- Must own your digital properties BEFORE building on them

**Accounts to Transfer:**

**Google Accounts:**
1. **Google Business Profile**
   - Access: https://business.google.com/
   - Action: Add your email as owner, remove agency as owner (make them manager if still working together)
   - Verify: You can edit all fields without agency permission

2. **Google Analytics**
   - Access: https://analytics.google.com/
   - Action: Add your email with "Administrator" role
   - Verify: You can create properties, change settings, manage users

3. **Google Ads** (if applicable)
   - Access: https://ads.google.com/
   - Action: Request "Administrative" access, not just "Standard"
   - Verify: You can change billing, add/remove users, access all data

4. **Google Tag Manager**
   - Access: https://tagmanager.google.com/
   - Action: Add your email with "Publish" permission
   - Verify: You can publish changes without agency

5. **Google Search Console**
   - Access: https://search.google.com/search-console/
   - Action: Add your email as owner
   - Verify: You can verify ownership, manage users

**Facebook/Meta Accounts:**
1. **Facebook Business Manager**
   - Access: https://business.facebook.com/
   - Action: Add yourself as Admin
   - Verify: You control Pages, Ad Accounts, Pixels

2. **Facebook Ad Account**
   - Action: Ensure you're the owner, not just admin
   - Verify: You can change payment methods, billing

3. **Facebook Pixel**
   - Action: Ensure pixel is owned by your Business Manager
   - Verify: You can see all pixel data

**Other Platforms:**
- LinkedIn Company Page (admin access)
- YouTube Channel (owner access)
- Twitter/X Business account
- Instagram Business account (linked to Facebook)

**How to Request Transfer from Agency:**

Email template:
```
Subject: Admin Access Transfer Request

Hi [Agency],

As part of our data ownership requirements, I need admin/owner access to all digital properties. Please add [your email] with the following permissions:

- Google Business Profile: Owner
- Google Analytics: Administrator
- Google Ads: Administrative access
- Google Tag Manager: Publish permission
- Google Search Console: Owner
- Facebook Business Manager: Admin
- Facebook Ad Account: Owner
- [Other platforms]

Please complete this by [date]. Once verified, you'll remain as [manager/admin] for ongoing work.

Let me know if you need anything from me.

Thanks,
[Your Name]
```

**If Agency Refuses:**
- This is a RED FLAG (unethical behavior)
- Escalate: "Our legal team requires data ownership"
- Last resort: File complaints with Google, Facebook
- Consider terminating relationship immediately

---

### STEP 2.2: SET UP GOOGLE TAG MANAGER (GTM)

**Why GTM Matters:**
- Central hub for all tracking codes
- No developer needed for tag changes
- Clean, organized tracking
- Required for proper GA4 + pixel implementation

**Implementation Steps:**

**1. Create GTM Account**
- Go to: https://tagmanager.google.com/
- Click "Create Account"
- Account Name: Your Business Name
- Container Name: Your Website URL
- Container Type: Web
- Accept Terms
- Click "Create"

**2. Install GTM on Website**
GTM gives you two code snippets:

**Snippet 1 (Head):** Place in `<head>` section
```html
<!-- Google Tag Manager -->
<script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
})(window,document,'script','dataLayer','GTM-XXXXXXX');</script>
<!-- End Google Tag Manager -->
```

**Snippet 2 (Body):** Place immediately after opening `<body>` tag
```html
<!-- Google Tag Manager (noscript) -->
<noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-XXXXXXX"
height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
<!-- End Google Tag Manager (noscript) -->
```

**How to Install:**
- WordPress: Use "Insert Headers and Footers" plugin OR add to theme files
- Wix: Site Settings → Tracking & Analytics → Custom Code
- Squarespace: Settings → Advanced → Code Injection
- Custom Site: Give snippets to developer

**3. Verify GTM Installation**
- Install "Google Tag Assistant" Chrome extension
- Visit your website
- Check that GTM fires (green checkmark)
- Check "Preview" mode in GTM to see tags firing

---

### STEP 2.3: SET UP GOOGLE ANALYTICS 4 (GA4)

**Why GA4 Matters:**
- Universal Analytics is deprecated (stopped collecting data July 2023)
- GA4 is event-based (better for tracking user behavior)
- Required for modern conversion tracking
- Integrates with Google Ads, Search Console

**Implementation Steps:**

**1. Create GA4 Property**
- Go to: https://analytics.google.com/
- Click "Admin" (gear icon, bottom left)
- Click "+ Create Property"
- Property name: Your Business Name
- Time zone: Your time zone
- Currency: Your currency
- Click "Next"
- Industry category: Select yours
- Business size: Select yours
- Click "Create"
- Accept Terms

**2. Create Data Stream**
- Platform: Web
- Website URL: Your website
- Stream name: Your website name
- Click "Create stream"
- Copy "Measurement ID" (format: G-XXXXXXXXXX)

**3. Install GA4 via GTM**
- In GTM, click "Tags" → "New"
- Tag name: "GA4 Configuration"
- Tag type: Google Analytics: GA4 Configuration
- Measurement ID: Paste your G-XXXXXXXXXX
- Trigger: All Pages
- Click "Save"

**4. Verify GA4 Tracking**
- In GTM, click "Preview"
- Enter your website URL
- Navigate your site
- In GA4, go to Reports → Realtime
- You should see yourself as active user
- If yes, tracking works!

**5. Publish GTM Container**
- In GTM, click "Submit" (top right)
- Version name: "Initial Setup - GA4"
- Description: "Added GA4 tracking"
- Click "Publish"

---

### STEP 2.4: CONFIGURE CONVERSION TRACKING

**What to Track (Minimum):**
1. **Form Submissions** (contact forms, quote requests)
2. **Phone Calls** (button clicks to call)
3. **Email Clicks** (mailto: links)
4. **Click-to-Directions** (Google Maps clicks)

**Optional but Recommended:**
5. **Live Chat Initiations**
6. **Downloadable Content** (PDFs, brochures)
7. **Video Views** (YouTube embeds)
8. **Specific Page Views** (thank you pages, service pages)

---

**METHOD 1: Form Submission Tracking**

**For Contact Form 7 (WordPress):**
- Install "Contact Form 7 Google Analytics" plugin
- Configure plugin to send events to GA4
- Test: Submit form, check GA4 Realtime → Events for "form_submit"

**For Generic Forms (Any Platform):**
- In GTM, create trigger:
  - Trigger Type: Form Submission
  - Wait for Tags: Checked (2000ms)
  - Validation: All Forms (or specify form ID)
- Create tag:
  - Tag Type: GA4 Event
  - Event Name: form_submit
  - Event Parameters:
    - form_id: {{Form ID}}
    - form_name: Contact Form
  - Trigger: Form Submission trigger created above
- Test in Preview mode

---

**METHOD 2: Phone Call Tracking**

**Option A: Button Click Tracking (Free)**
- Tracks clicks on phone number links, not actual calls
- In GTM, create trigger:
  - Trigger Type: Click - All Elements
  - Click Element matches CSS selector: `a[href^="tel:"]`
- Create tag:
  - Tag Type: GA4 Event
  - Event Name: phone_click
  - Event Parameters:
    - phone_number: {{Click URL}}
  - Trigger: Phone click trigger

**Option B: Call Tracking Software (Paid, Recommended)**
- Use: CallRail ($30-150/month), CallTrackingMetrics, or similar
- Benefits:
  - Tracks actual calls (duration, recording, caller ID)
  - Dynamic number insertion (different numbers for different sources)
  - Integrates with GA4 automatically
  - Attribution: Know which marketing source led to call

**CallRail Setup (Recommended):**
1. Sign up: https://www.callrail.com/
2. Add tracking number (forwards to your real number)
3. Install CallRail JavaScript on site (via GTM)
4. Configure source tracking (Google, Facebook, Direct, etc.)
5. Enable GA4 integration (sends call data to GA4)
6. Test: Call number, verify it shows in GA4 + CallRail dashboard

---

**METHOD 3: Email Click Tracking**

- In GTM, create trigger:
  - Trigger Type: Click - All Elements
  - Click URL matches RegEx: `^mailto:.*`
- Create tag:
  - Tag Type: GA4 Event
  - Event Name: email_click
  - Event Parameters:
    - email_address: {{Click URL}}
  - Trigger: Email click trigger

---

**METHOD 4: Directions Click Tracking (GBP)**

- In GTM, create trigger:
  - Trigger Type: Click - All Elements
  - Click URL contains: `google.com/maps` OR `maps.google.com`
- Create tag:
  - Tag Type: GA4 Event
  - Event Name: directions_click
  - Trigger: Directions click trigger

---

### STEP 2.5: SET UP CONVERSION EVENTS IN GA4

**Create Conversions:**
1. In GA4: Admin → Data Display → Events
2. Find your events: `form_submit`, `phone_click`, `email_click`
3. Toggle "Mark as conversion" for each
4. These are now "Conversions" (visible in reports and Google Ads)

**Test Conversions:**
- Submit a form on your site
- Click phone number
- Click email link
- In GA4: Reports → Realtime → Conversions
- Verify events show up (may take a few minutes)

---

### STEP 2.6: CREATE UTM PARAMETER SYSTEM

**Why UTM Parameters Matter:**
- Track traffic sources accurately
- Differentiate between campaigns
- Measure true ROI by source

**UTM Parameter Structure:**
```
https://yourwebsite.com/?utm_source=facebook&utm_medium=social&utm_campaign=spring_promo
```

**5 UTM Parameters:**
1. **utm_source** - Where traffic originates (facebook, google, newsletter)
2. **utm_medium** - Marketing medium (social, cpc, email, organic)
3. **utm_campaign** - Specific campaign name (spring_promo, sale_2024)
4. **utm_content** - Ad variant (blue_button, video_ad) [optional]
5. **utm_term** - Paid keyword (plumber+austin) [optional for PPC]

**UTM Naming Convention:**
Create standard naming structure:

**Sources:**
- facebook, instagram, linkedin, twitter (social platforms)
- google, bing (search engines)
- newsletter, email (email marketing)
- referral (other websites)
- direct (no source)

**Mediums:**
- social (organic social media)
- cpc (paid search - cost per click)
- paid_social (paid social media ads)
- email (email campaigns)
- referral (links from other sites)
- organic (organic search)

**Campaigns:**
- Use descriptive names: summer_2024, grand_opening, veterans_day
- Keep consistent: lowercase, underscores instead of spaces
- Date-based: 2024_q1, jan_2024

**UTM Builder Tool:**
- Use: https://ga-dev-tools.google/campaign-url-builder/
- Fill in parameters
- Copy generated URL
- Use in ads, emails, social posts

**Document Your UTM Strategy:**
Create a spreadsheet with all campaigns and their UTM parameters for consistency.

---

### STEP 2.7: INTEGRATE CRM WITH GA4 (Optional but Valuable)

**Why CRM Integration Matters:**
- Tracks leads from first click → closed deal
- Proves marketing ROI with revenue data
- Identifies which channels close deals (not just generate leads)

**CRM Platforms That Integrate with GA4:**
- Service Titan (HVAC, plumbing, home services)
- Jobber (field services)
- HubSpot (general CRM)
- Salesforce (enterprise CRM)
- Pipedrive (sales CRM)

**Integration Methods:**

**Method 1: Native Integration**
- Some CRMs have built-in GA4 integration
- Service Titan: Settings → Integrations → Google Analytics
- HubSpot: Settings → Tracking & Analytics → Connect GA4
- Follow platform-specific instructions

**Method 2: Zapier Integration**
- Use if CRM doesn't integrate directly
- Create Zap: GA4 Event → CRM New Lead
- Requires Zapier Pro account ($20/month)

**Method 3: Manual Import (Last Resort)**
- Export leads from CRM weekly
- Import into GA4 Data Import
- Not real-time but better than nothing

**What to Track:**
- Lead created (timestamp, source)
- Lead converted to customer (yes/no)
- Revenue from customer (dollar amount)
- Customer lifetime value

**With this data, you can calculate:**
- Cost per lead by source
- Cost per customer by source
- Revenue per source
- True ROI (not just vanity metrics)

---

## PHASE 3: ENTITY ESTABLISHMENT (Week 2-3)

### STEP 3.1: OPTIMIZE GOOGLE BUSINESS PROFILE (GBP)

**Why GBP Is Critical:**
- 76% of local searches result in a phone call within 24 hours
- Google Business Profile is FREE and most powerful local SEO tool
- Shows up in Maps, Local Pack (top 3 results), and Knowledge Panel
- Reviews on GBP are the #1 ranking factor for local search

**Complete Optimization Checklist:**

**Basic Information (Must Complete):**
- [ ] Business name matches website exactly (no keyword stuffing)
- [ ] Address is physical location (not PO Box)
- [ ] Phone number is local (not 1-800 number)
- [ ] Website URL is correct and working
- [ ] Hours are accurate (including holidays)
- [ ] Business category is correct (primary + 9 secondary)
  - Primary category MUST be most specific (e.g., "Plumbing" not "Home Services")
- [ ] Service area defined (if you serve customers at their location)
  - List all cities/zip codes you serve (max 20)

**Business Description (750 characters max):**
```
Template:
[Business Name] provides [services] to [locations] since [year]. We specialize in [specialties] with [unique value prop]. Our team of [number] [certified/licensed/experienced] [professionals] serves [customer count] customers annually with [key benefit]. [Trust signal: family-owned, veteran-owned, etc.]. [CTA: Call for same-day service, free estimates, etc.]

Example (HVAC):
Elite HVAC Solutions provides heating, cooling, and air quality services to Austin, TX since 2010. We specialize in emergency repairs, energy-efficient installations, and preventative maintenance with 24/7 availability. Our team of 15 NATE-certified technicians serves 3,000+ customers annually with same-day service and lifetime warranties. Family-owned and operated. Call now for your free estimate and $50 off first service.
```

**Photos (Minimum 20, Ideally 50+):**
- **Exterior photos (3-5):**
  - Building exterior with signage visible
  - Parking area
  - Different angles/times of day

- **Interior photos (3-5):**
  - Reception/office area
  - Workshop/warehouse
  - Equipment/tools

- **Team photos (5-10):**
  - Individual headshots of each team member
  - Team group photo
  - Technicians at work
  - Include names in captions

- **Work photos (10-30):**
  - Before/after shots (these perform best)
  - Completed projects
  - Work in progress
  - Different service types
  - Real projects, not stock photos

- **Vehicle photos (2-5):**
  - Company trucks/vans with branding
  - Fleet overview
  - Clean, professional appearance

**Photo Tips:**
- Upload at least 3 photos per week (consistency matters)
- Use high-resolution (minimum 720px wide)
- Add captions describing what's shown
- Name files descriptively (before uploading): `hvac-repair-austin-tx.jpg`
- Take photos on job sites constantly (smartphone is fine)

**Products/Services:**
- List every service you offer (not just main ones)
- Each service should have:
  - Name (e.g., "Emergency Plumbing Repair")
  - Description (100-300 characters)
  - Photo (service-specific)
  - Price range (optional but helpful: $$, $$$, $$$$)

**Posts (Weekly):**
- Create 1-2 posts per week (minimum)
- Post types:
  - **Offer Post:** Special promotions, discounts
  - **Event Post:** Community events, trade shows
  - **Update Post:** Company news, tips, project highlights
  - **Product Post:** New services, equipment

**Post Template:**
```
[Eye-catching photo]
[50-100 word description]
[Call-to-action with link]

Example:
[Photo of completed AC installation]
Beat the Texas heat! We just installed this high-efficiency AC system in Round Rock, saving the homeowner $50/month on energy bills. Ask about our $500 summer installation special - limited time only!

Call 512-555-1234 or visit [link] to schedule your free estimate.
```

**Q&A Section:**
- Pre-populate with 10-15 common questions
- Questions to answer:
  - What is your service area?
  - Do you offer emergency service?
  - Are you licensed and insured?
  - Do you offer free estimates?
  - What forms of payment do you accept?
  - Do you offer warranties/guarantees?
  - What is your typical response time?
  - Do you offer financing?
  - Are your technicians background-checked?
  - What brands do you work with?

**Reviews Management:**
- Respond to EVERY review (good and bad) within 24 hours
- **Good review response template:**
```
Thank you, [Name]! We're thrilled you're happy with [specific service mentioned]. [Personalized comment about their experience]. We look forward to serving you again!
- [Your Name], [Business Name]
```

- **Bad review response template (CRITICAL):**
```
Hi [Name], we're sorry to hear about your experience. This isn't the standard we hold ourselves to. I'd like to learn more and make this right. Please call me directly at [your number] or email [your email]. We value your feedback.
- [Your Name], Owner/Manager
```

**Review response rules:**
- Always professional (even if review is unfair)
- Address specific concerns mentioned
- Take offline quickly (offer phone/email)
- Never argue or get defensive
- Never reveal customer details publicly
- Personalize each response (no templates that look copy/paste)

**Attributes:**
- Select all that apply to your business:
  - Women-led, Veteran-led, LGBTQ+ friendly
  - Wheelchair accessible
  - Free Wi-Fi (if applicable)
  - Outdoor seating (if applicable)
  - Debit cards, Credit cards, Cash only, Checks
  - Online appointments, Same-day service, Emergency service

**Booking/Appointment Links:**
- If you use scheduling software (Calendly, Service Titan, Jobber), add booking link
- Google will display "Book" button on your profile

**Messaging:**
- Enable messaging (customers can text directly from GBP)
- Respond within 24 hours (Google tracks this)
- Use auto-replies for after-hours

---

### STEP 3.2: IMPLEMENT SCHEMA MARKUP

**What is Schema Markup?**
- Structured data that helps Google understand your content
- "Translates" your website for search engines
- Creates rich results in search (star ratings, prices, hours)
- Critical for entity establishment in Knowledge Graph

**Required Schema Types for Local Businesses:**

**1. LocalBusiness Schema (Homepage)**
```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Elite HVAC Solutions",
  "image": "https://yourwebsite.com/logo.png",
  "telephone": "+15125551234",
  "email": "info@elitehvac.com",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "123 Main Street",
    "addressLocality": "Austin",
    "addressRegion": "TX",
    "postalCode": "78701",
    "addressCountry": "US"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": "30.2672",
    "longitude": "-97.7431"
  },
  "url": "https://yourwebsite.com",
  "priceRange": "$$",
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "08:00",
      "closes": "18:00"
    },
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Saturday"],
      "opens": "09:00",
      "closes": "14:00"
    }
  ],
  "areaServed": [
    {
      "@type": "City",
      "name": "Austin"
    },
    {
      "@type": "City",
      "name": "Round Rock"
    },
    {
      "@type": "City",
      "name": "Cedar Park"
    }
  ],
  "sameAs": [
    "https://www.facebook.com/elitehvac",
    "https://www.linkedin.com/company/elitehvac",
    "https://www.youtube.com/elitehvac"
  ]
}
</script>
```

**Where to place:** In `<head>` section of homepage

---

**2. Organization Schema (Homepage)**
```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Elite HVAC Solutions",
  "url": "https://yourwebsite.com",
  "logo": "https://yourwebsite.com/logo.png",
  "description": "Professional HVAC services in Austin, TX since 2010",
  "foundingDate": "2010",
  "founders": [
    {
      "@type": "Person",
      "name": "John Smith"
    }
  ],
  "contactPoint": {
    "@type": "ContactPoint",
    "telephone": "+1-512-555-1234",
    "contactType": "Customer Service",
    "areaServed": "US",
    "availableLanguage": ["English", "Spanish"]
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.8",
    "reviewCount": "127"
  }
}
</script>
```

---

**3. Service Schema (Service Pages)**
```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Service",
  "serviceType": "HVAC Repair",
  "provider": {
    "@type": "LocalBusiness",
    "name": "Elite HVAC Solutions"
  },
  "areaServed": {
    "@type": "City",
    "name": "Austin"
  },
  "description": "Emergency HVAC repair services available 24/7 in Austin, TX",
  "offers": {
    "@type": "Offer",
    "priceCurrency": "USD",
    "price": "150.00",
    "description": "Starting price for diagnostic visit"
  }
}
</script>
```

**Where to place:** On each service page (AC Repair, Heating Installation, etc.)

---

**4. FAQ Schema (FAQ Pages or Sections)**
```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Do you offer emergency HVAC service?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes, we offer 24/7 emergency HVAC service throughout Austin and surrounding areas. Call 512-555-1234 anytime."
      }
    },
    {
      "@type": "Question",
      "name": "How much does AC repair cost?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "AC repair costs start at $150 for diagnostics. Most repairs range from $200-$800 depending on the issue. We provide free estimates before any work begins."
      }
    }
  ]
}
</script>
```

---

**How to Implement Schema:**

**Method 1: Manual (If you have developer access)**
- Copy the JSON-LD code above
- Customize with your business information
- Paste in `<head>` section of relevant pages
- Test with Schema Markup Validator: https://validator.schema.org/

**Method 2: WordPress Plugin**
- Install "Schema Pro" or "Rank Math" plugin
- Both have visual schema builders (no coding)
- Follow plugin instructions to add schema

**Method 3: Google Tag Manager**
- Create Custom HTML tag with schema code
- Fire on specific pages (e.g., homepage, service pages)
- Publish GTM container

**Validate Schema:**
- Go to: https://validator.schema.org/
- Enter your URL
- Check for errors (should be zero)
- Check for warnings (fix if critical)
- Schema should show "No errors detected"

---

### STEP 3.3: ENSURE NAP CONSISTENCY

**What is NAP?**
- **N**ame, **A**ddress, **P**hone
- Must be EXACTLY the same across all platforms
- Google uses NAP to verify entity identity
- Inconsistency = Google doesn't trust you're the same business

**NAP Format Rules:**
- Business name: Exactly as registered (no keyword stuffing)
  - ✅ "Elite HVAC Solutions"
  - ❌ "Elite HVAC Solutions - Best AC Repair Austin TX"
- Address: Consistent abbreviations
  - ✅ "123 Main Street, Suite 100"
  - ❌ "123 Main St, Ste 100" (different from above)
- Phone: Same format everywhere
  - ✅ "(512) 555-1234"
  - ❌ "512-555-1234" or "5125551234" (pick one format, use everywhere)

**Where NAP Must Match:**
1. Your website (footer, contact page, homepage)
2. Google Business Profile
3. Facebook Business Page
4. LinkedIn Company Page
5. Yelp Business Page
6. Better Business Bureau (BBB)
7. Angi (formerly Angie's List)
8. HomeAdvisor
9. Thumbtack
10. Yellow Pages
11. Industry-specific directories (HVAC.com, Plumbers Guild, etc.)
12. Local directories (Austin Chamber of Commerce, etc.)

**NAP Audit Process:**
1. Document your official NAP (from Google Business Profile)
2. Create spreadsheet of all platforms where you're listed
3. Check each platform manually
4. Note discrepancies
5. Update each platform to match official NAP
6. Re-check monthly for changes

**Common NAP Errors:**
- Using different phone numbers (office vs mobile vs tracking number)
- Abbreviating street differently (St vs Street, Ste vs Suite)
- Including or excluding suite/unit numbers inconsistently
- Old address after moving (must update everywhere)
- Business name variations (Elite HVAC vs Elite HVAC Solutions)

**Tools to Find Your NAP Listings:**
- Moz Local (paid): https://moz.com/products/local
- BrightLocal (paid): https://www.brightlocal.com/
- Manual: Google your business name + city and check all results

---

### STEP 3.4: CLAIM ENTITY OBJECTS (Social Profiles)

**What Are Entity Objects?**
- Digital representations of your business
- **Owned:** Your website (full control)
- **Rented:** Social media (platform controls, you use)

**Why They Matter:**
- More entity objects = stronger entity signal
- Google verifies you're real by seeing multiple profiles
- Provides backlinks (some are nofollow, but still valuable)
- Channels for content distribution (future Content Factory)

**Minimum Entity Objects to Claim:**

**1. Facebook Business Page**
- Claim: https://www.facebook.com/pages/create/
- Optimize:
  - Business name matches NAP
  - Address, phone, hours match GBP
  - About section: Full business description (750 chars)
  - Profile photo: Logo (square, 180x180px min)
  - Cover photo: Team photo or service photo (820x312px)
  - Call-to-action button: "Call Now" or "Contact Us"
  - Services listed
  - Reviews enabled
  - Link to website
- Username: facebook.com/yourbusinessname (if available)

**2. Instagram Business Profile**
- Convert personal to business: Settings → Account → Switch to Professional Account
- Optimize:
  - Username matches Facebook
  - Bio: Short description + website link + phone
  - Profile photo: Same logo as Facebook
  - Link Facebook Page (for cross-posting)
  - Add contact buttons (call, email, directions)

**3. LinkedIn Company Page**
- Create: https://www.linkedin.com/company/setup/new/
- Optimize:
  - Company name matches NAP
  - Industry, size, type
  - Logo and cover image (same as Facebook)
  - About section: Full description
  - Website link
  - Employees connect their personal profiles to company page

**4. YouTube Channel**
- Create: https://www.youtube.com/create_channel
- Optimize:
  - Channel name matches business name
  - About: Description + website + contact
  - Channel art: Cover image (2560x1440px)
  - Links to website and other social profiles
  - Create playlists: Services, Tips, Customer Testimonials

**5. Twitter/X Business Profile**
- Create: https://twitter.com/signup
- Optimize:
  - Username: @yourbusinessname
  - Display name matches business name
  - Bio: 160 characters, include location and link
  - Profile photo: Logo
  - Header image: Same cover as Facebook
  - Location: City, State
  - Website link

**Optional but Valuable:**
- Pinterest Business: Good for visually-driven businesses (landscaping, design)
- TikTok Business: Growing for home services (DIY tips, before/after)
- Nextdoor Business: Hyper-local neighborhood platform

**After Creating All Profiles:**
1. Update homepage schema with "sameAs" links (see Step 3.2)
2. Link all profiles to each other (cross-linking)
3. Post the same content across all platforms (Content Factory will automate this)

---

## PHASE 4: WEBSITE OPTIMIZATION (Week 3-4)

### STEP 4.1: HOMEPAGE AS ENTITY HUB

**Dennis Yu Principle:** Homepage is your entity's central hub in the Knowledge Graph.

**What Should Be on Homepage:**
- **Above the fold:**
  - Business name (H1 tag)
  - Primary service + location
  - Phone number (large, clickable)
  - Call-to-action button
  - Trust signals (licensed, insured, X years, X customers)

- **Hero section:**
  - Compelling headline with primary keyword
  - Subheadline with unique value proposition
  - Image of team or work (not stock photo)
  - Clear CTA (Call Now, Get Free Estimate)

- **Services overview:**
  - Grid or list of primary services (3-6 services)
  - Each service links to dedicated service page
  - Brief description (1-2 sentences) per service

- **Trust section:**
  - Years in business
  - Number of customers served
  - Certifications/licenses
  - Awards/recognition
  - Association memberships
  - BBB rating

- **Social proof:**
  - Review widget showing recent Google reviews
  - Star rating + review count
  - Video testimonials (if available)
  - Before/after photo gallery

- **Service area:**
  - List of cities/neighborhoods served
  - Each city name links to location page
  - Map showing service coverage

- **About snippet:**
  - 2-3 sentences about company story
  - Photo of owner or team
  - Link to full About page

- **Footer:**
  - NAP (exactly as in GBP)
  - Links to all pages
  - Social media icons
  - Copyright
  - Privacy policy, Terms of service
  - Sitemap link

**Technical Requirements:**
- H1 tag: Business name + primary keyword
  - Example: "Elite HVAC Solutions - Austin's Trusted AC & Heating Experts"
- H2 tags: Section headings (Services, About, Service Area)
- Title tag: Business name | Primary service | Location
  - Example: "Elite HVAC Solutions | AC Repair & Heating Services | Austin, TX"
- Meta description: 150-160 characters with CTA
  - Example: "Austin's top-rated HVAC company since 2010. Same-day service, licensed technicians, 100% satisfaction guarantee. Call (512) 555-1234 for a free estimate today!"
- URL: https://yourwebsite.com/ (no /home or /index)
- Schema: LocalBusiness + Organization (see Step 3.2)
- Load time: Under 3 seconds
- Mobile responsive: Must look good on all devices

---

### STEP 4.2A: SERVICE DISCOVERY & ARCHITECTURE (Do This First)

**CRITICAL:** Don't just list "what you do" - discover what customers NEED and competitors OFFER.

---

#### **SERVICE DISCOVERY PROCESS**

**Step 1: Identify Your Core Services**

List what you currently offer:
- Primary services (main revenue drivers)
- Secondary services (complementary)
- Seasonal services (if applicable)

**Example (Dumpster Company):**
- Primary: Dumpster rental
- Primary: Junk removal
- Secondary: Cleanouts, debris removal, furniture removal

---

**Step 2: Service Architecture Analysis**

**Question:** Should "cleanouts" and "debris removal" be separate pages?

**Answer:** Only if they target different keywords/customers. Otherwise, nest under parent service.

**Parent/Child Structure:**
```
DUMPSTER RENTAL (Parent page)
└─ Residential dumpster rental (child - if significant volume)
└─ Commercial dumpster rental (child - if significant volume)
└─ Construction dumpster rental (child - if significant volume)

JUNK REMOVAL (Parent page)
└─ Estate cleanouts (child page)
└─ Foreclosure cleanouts (child page)  
└─ Hoarding cleanouts (child page)
└─ Construction debris removal (child page)
└─ Furniture removal (child page)
└─ Appliance removal (child page)
```

**Rule:** Create child pages when:
- Search volume exists for specific variation
- Service process is meaningfully different
- Customers search using that specific term
- Competitors have dedicated pages (they found demand)

---

**Step 3: 3-Tier Competitor Analysis** ⭐

**WHY THIS MATTERS:**
Local competitors show you baseline. Big city competitors show you what's possible.

**TIER 1: Local Competitors (Baseline Services)**

Google: "[your service] [your city]"
Example: "junk removal cullman al"

Analyze top 5 local results:
- [ ] List all services they advertise
- [ ] Note which services appear on multiple competitor sites (must-haves)
- [ ] Note their URL structure (/service-name or /services/service-name)
- [ ] Check what's in their main navigation

**Document findings:**
```
Local Competitor Analysis (Cullman, AL):

North Alabama Dumpsters:
- Dumpster rental (residential, commercial, construction)
- Roll-off services
- Pricing by size

American Dumpster Company:
- Dumpster rental  
- 15/20/30 yard sizes
- Contractor services

Baseline: All local competitors offer basic dumpster rental + sizing options
Gap: None offering specialized cleanout services
```

---

**TIER 2: Regional Competitors 50-100mi (Advanced Services)**

Google: "[your service] [regional city 1]"
Google: "[your service] [regional city 2]"

**For Dutch Dumpsters example:**
- Birmingham, AL (60 miles, pop 200K)
- Huntsville, AL (50 miles, pop 215K)
- Decatur, AL (35 miles, pop 57K)

Analyze top 3-5 in EACH city:
- [ ] What services do they offer that locals don't?
- [ ] What specializations exist?
- [ ] What premium/niche services?
- [ ] What customer segments do they target?

**Document findings:**
```
Regional Competitor Analysis:

Birmingham Competitors:
- Same-day commercial junk removal
- Estate sale cleanup packages
- HOA violation removal services
- Post-construction cleaning
- Office relocation junk removal

Huntsville Competitors:
- Foreclosure property cleanouts
- Hoarding cleanup services (with discretion/care messaging)
- Yard waste removal programs
- Hot tub/spa removal specialists
- Basement/attic cleanout packages

Services YOU can offer that Cullman competitors don't advertise:
✅ Estate cleanouts (people search for this)
✅ Foreclosure cleanouts (realtors need this)
✅ Hoarding cleanouts (specialized, empathetic)
✅ Commercial office cleanouts (when businesses move)
✅ Hot tub removal (specific pain point)
```

---

**TIER 3: Major Market Competitors 100-200mi (Premium Services)**

Google: "[your service] [major city]"

**For Dutch Dumpsters example:**
- Nashville, TN (120 miles, major market)
- Atlanta, GA (200 miles, major market)
- Memphis, TN (250 miles - optional)

Analyze top 5-7 in major city:
- [ ] What premium services exist?
- [ ] What unique value propositions?
- [ ] What customer problems are they solving?
- [ ] What service tiers/packages?

**Document findings:**
```
Major Market Competitor Analysis:

Nashville/Atlanta Premium Services:
- White-glove estate liquidation services
- Charitable donation coordination (tax deduction help)
- Storm debris emergency response teams
- Multi-property management cleanout contracts
- Eco-friendly recycling programs (marketed as green)
- Senior move management services
- Post-renovation deep cleaning
- Subscription programs for property managers

Premium positioning you could adopt:
✅ "Eco-friendly disposal" (recycle/donate when possible)
✅ Storm debris emergency service (market during storm season)
✅ Senior-focused compassionate cleanouts
✅ Property manager subscription programs
```

---

**Step 4: Reddit & Forum Research**

**Why:** Find pain points competitors haven't addressed yet.

**Search These:**
- Reddit: "junk removal" site:reddit.com
- Reddit: r/homeimprovement "cleanout"
- Reddit: r/realestate "estate cleanout"
- Reddit: r/[regional city] "junk removal" OR "dumpster"
- Google: "[your service] reddit"

**Look for:**
- [ ] Common complaints about competitors
- [ ] Unmet needs
- [ ] Pricing confusion
- [ ] Service gaps
- [ ] Questions people ask repeatedly

**Document findings:**
```
Reddit Pain Points Found:

Common Complaints:
- "They quoted $200, charged $600" → Transparency opportunity
- "Showed up 4 hours late" → Same-day/punctual messaging
- "Wouldn't take mattresses" → List what you DO take
- "Had to sort everything myself" → Full-service offering

Questions Asked Repeatedly:
- How to dispose of mattresses? → Mattress removal service page
- Cost to clean out hoarder house? → Hoarding cleanout page  
- Quickest way to clear garage? → Garage cleanout service
- Do they remove furniture? → Furniture removal dedicated page

Service Opportunities:
✅ Mattress removal/disposal (legal, proper)
✅ Garage transformation packages
✅ "We load it" services (customers don't touch anything)
```

---

**Step 5: Finalize Service List**

Based on Tier 1, 2, 3 + Reddit research, create final list:

**Parent Services** (main nav, full pages):
1. Dumpster Rental
2. Junk Removal

**Child Services** (under Junk Removal, individual pages):
3. Estate Cleanouts
4. Foreclosure Cleanouts
5. Hoarding Cleanouts
6. Garage Cleanouts
7. Basement/Attic Cleanouts
8. Furniture Removal
9. Appliance Removal
10. Mattress Disposal
11. Hot Tub Removal
12. Construction Debris Removal
13. Yard Waste Removal
14. Commercial Office Cleanouts

**Premium/Seasonal Services** (optional additional pages):
15. Storm Debris Emergency Service
16. Property Manager Programs
17. Eco-Friendly Disposal Service

**Total: 2 parent pages + 12-15 child pages = 14-17 service pages**

---

**Step 6: Prioritize for Phased Rollout**

**Don't create all 15 pages Day 1.** Build gradually.

**Phase 1 (Week 1): Core services - 2 pages**
- Dumpster Rental
- Junk Removal

**Phase 2 (Week 2-3): High-demand services - 4 pages**
- Estate Cleanouts
- Furniture Removal
- Construction Debris  
- Garage Cleanouts

**Phase 3 (Month 2): Specialized services - 4 pages**
- Foreclosure Cleanouts
- Hoarding Cleanouts
- Hot Tub Removal
- Appliance Removal

**Phase 4 (Month 3+): Niche services - 4+ pages**
- Mattress Disposal
- Basement/Attic Cleanouts
- Yard Waste Removal
- Commercial Office Cleanouts
- Storm Debris (seasonal)

**Why phased approach:**
- Build with real content (photos from actual jobs)
- Test what resonates with customers
- Avoid thin content penalty
- Focus on quality over quantity

---

### STEP 4.2B: CREATE/OPTIMIZE SERVICE PAGES

**Why Service Pages Matter:**
- Rank for "[service] + [city]" keywords
- Demonstrate expertise on specific services
- Move users down the funnel (informational → transactional intent)

**How Many Service Pages:**
- One page per PRIMARY service
- Don't create pages for every tiny variation
- Example (HVAC): 
  - ✅ AC Repair, Heating Repair, AC Installation, Heating Installation, Maintenance Plans
  - ❌ Separate pages for "AC Filter Replacement", "Thermostat Repair", "Duct Cleaning" (combine into broader service pages)

**Service Page Structure:**

**1. Header Section**
- H1: [Service] in [City/Area]
  - Example: "AC Repair in Austin, TX"
- Subheadline: Benefit-driven description
  - Example: "Fast, Affordable AC Repair - Same-Day Service Available"
- Primary CTA: Call Now button
- Secondary CTA: Get Free Estimate button
- Hero image: Technician performing service (real photo, not stock)

**2. Service Description (300-500 words)**
- What the service includes
- Who needs this service (pain points)
- Why choose your company for this service
- Process overview (3-5 steps)
- What to expect (timeline, what happens on service day)

**3. Benefits Section**
- 3-6 key benefits (bulleted list)
- Each benefit is 1-2 sentences
- Focus on outcomes, not features
  - ✅ "Stay cool all summer with reliable AC that won't break down"
  - ❌ "We fix air conditioners"

**4. Pricing Information**
- Transparency builds trust
- Options:
  - Starting prices: "AC repair starts at $150 for diagnostics"
  - Price ranges: "Most AC repairs: $200-$800"
  - "Contact for custom quote" if pricing too variable
- Include what's included in price
- Mention financing options if available

**5. FAQ Section (5-10 questions)**
- Use FAQ schema (see Step 3.2)
- Answer common service-specific questions:
  - How long does [service] take?
  - Do you offer emergency [service]?
  - What brands do you work with?
  - Is [service] covered by warranty?
  - How often should I get [service]?

**6. Trust Signals**
- Certifications relevant to this service
- Warranties/guarantees specific to service
- Number of times you've done this service
- Photos of completed work (before/after if possible)

**7. Service Area Coverage**
- List neighborhoods/suburbs where you offer this service
- Links to location pages
- "We serve [City] and surrounding areas"

**8. Related Services**
- Links to 2-3 related service pages
- Example: AC Repair page links to AC Installation, AC Maintenance

**9. Call-to-Actions (Multiple)**
- After description: Call now
- After benefits: Get free estimate
- After FAQ: Schedule service
- End of page: Contact form or phone number

**10. Customer Testimonials**
- 2-3 reviews specific to THIS service
- Include customer name, photo if possible
- Star rating

**Technical Requirements:**
- H1: [Service] in [City]
- H2: Section headings (Benefits, FAQ, Pricing, etc.)
- H3: Sub-sections, FAQ questions
- Title tag: [Service] [City] | [Business Name] | [Benefit]
  - Example: "AC Repair Austin TX | Elite HVAC | Same-Day Service"
- Meta description: Service + location + CTA
  - Example: "Need AC repair in Austin? Elite HVAC offers same-day service, licensed technicians, and 100% satisfaction guaranteed. Call (512) 555-1234 now!"
- URL: /services/ac-repair or /ac-repair (clean, descriptive)
- Schema: Service schema (see Step 3.2)
- Internal links:
  - Link to homepage
  - Link to related services
  - Link to about page
  - Link to contact page
  - Link TO this page from homepage

**Images:**
- Minimum 3-5 images per page
- Real work photos (not stock)
- Alt text: "[Service] [location] - [description]"
  - Example: "AC repair Austin - technician repairing air conditioning unit"
- File names: descriptive (ac-repair-austin-technician.jpg)

---

### STEP 4.3: CREATE LOCATION PAGES

**CRITICAL: Location Pages Done Wrong = Google Penalty**

**Common Mistake (DON'T DO THIS):**
- Creating 50 location pages with same template
- "Mad Libs" content: Just changing city name
- No unique value per page
- No real photos from that location
- No local stories or experience

**Google's Response:**
- Duplicate content penalty
- Pages won't rank
- May hurt entire site

**Dennis Yu's Rule:** E-E-A-T = Experience, Expertise, Authority, Trust
- Each location page MUST have real experience from that location
- Real photos of work in that city
- Real customer stories from that city
- Local landmarks and details

---

### STEP 4.3A: LOCATION DISCOVERY (Do This First)

**CRITICAL:** Don't guess which cities to target. Use systematic radius search.

---

#### **LOCATION DISCOVERY PROCESS**

**Step 1: Define Base of Operations**

Where are you physically located?
- Street address
- City name
- This is your "hub" for service radius

**Example:** Dutch Dumpsters
- Base: Cullman, Alabama
- Coordinates: 34.1748° N, 86.8436° W

---

**Step 2: Determine Service Radius**

What's your maximum drive time/distance?
- 15 miles = ~20 min drive
- 25 miles = ~30-40 min drive
- 50 miles = ~60+ min drive

**For most service businesses:** 25-30 mile radius is optimal
- Close enough for same-day service
- Far enough for decent market size
- Not too spread thin on travel time

---

**Step 3: Map-Based City Discovery**

**Method A: Google Maps (Visual)**

1. Go to Google Maps
2. Search your base city
3. Right-click → "Measure distance"
4. Click points to create circle showing radius
5. Note all cities/towns within circle

**Method B: FreeMapTools.com/radius (Automated)**

1. Visit: https://www.freemaptools.com/find-zip-codes-inside-radius.htm
2. Enter your address
3. Enter radius (25 miles)
4. Click "Draw"
5. Get list of zip codes in radius
6. Convert zip codes to city names

**Method C: Radius Around Point Tool**

1. Visit: https://oalley.net/app/radius/
2. Enter base address
3. Set radius (25 miles)
4. See all cities on map

---

**Step 4: Create Master City List**

Document ALL cities within radius:

**Example: 25-mile radius from Cullman, AL:**

| City | Distance | Population | Priority |
|------|----------|-----------|----------|
| Cullman | 0 mi | 15,000 | PRIMARY |
| Hartselle | 15 mi | 14,500 | HIGH |
| Arab | 20 mi | 8,200 | HIGH |
| Hanceville | 10 mi | 3,500 | MEDIUM |
| Holly Pond | 12 mi | 800 | LOW |
| Dodge City | 15 mi | 300 | LOW |
| Good Hope | 8 mi | 2,500 | MEDIUM |
| Vinemont | 18 mi | 900 | LOW |
| Baileyton | 20 mi | 700 | LOW |
| Bremen | 22 mi | 300 | LOW |

**Total cities found: 10** (your list will vary)

---

**Step 5: Population Research**

For each city, find population:
- Google: "[city name] [state] population"
- Or visit: https://www.census.gov/quickfacts

**Why population matters:**
- Higher population = more customers = higher priority
- But don't ignore small towns if they're close and loyal

---

**Step 6: Prioritize by 3 Factors**

Score each city:

**Factor 1: Population (40% weight)**
- 10K+ residents = 10 points
- 5K-10K = 7 points
- 1K-5K = 4 points
- Under 1K = 2 points

**Factor 2: Distance (30% weight)**
- Under 10 miles = 10 points
- 10-20 miles = 7 points
- 20-30 miles = 4 points
- Over 30 miles = 2 points

**Factor 3: Revenue History (30% weight)**
- If you have customer data:
  - Top 3 cities by revenue = 10 points
  - Top 4-7 cities = 7 points
  - Top 8-10 cities = 4 points
  - Others = 2 points
- If new business: Score 5 points for all

**Example Scoring (Dutch Dumpsters):**

| City | Pop Score | Distance Score | Revenue Score | Total | Tier |
|------|-----------|----------------|---------------|-------|------|
| Cullman | 10 | 10 | 10 | 30 | PRIMARY |
| Hartselle | 10 | 7 | 7 | 24 | HIGH |
| Arab | 7 | 4 | 7 | 18 | HIGH |
| Hanceville | 4 | 10 | 4 | 18 | MEDIUM |
| Good Hope | 4 | 10 | 4 | 18 | MEDIUM |
| Holly Pond | 2 | 7 | 4 | 13 | LOW |
| Vinemont | 2 | 7 | 4 | 13 | LOW |

---

**Step 7: Create Phased Rollout Plan**

Based on tier scoring:

**Phase 1 (Week 3-4): PRIMARY + HIGH Tier - 3-4 pages**
- Cullman (your base city - MUST have)
- Hartselle (14K pop, 15 mi)
- Arab (8K pop, 20 mi)
- (Highest priority locations)

**Phase 2 (Month 2): MEDIUM Tier - 2-3 pages**
- Hanceville (close proximity, decent pop)
- Good Hope (close proximity)
- (Only create if you have real content from jobs there)

**Phase 3 (Month 3+): LOW Tier - Only If Demand Exists**
- Holly Pond (smaller, but if you do lots of work there)
- Other small towns (only with real customer stories)

**Total Target:** 3-4 location pages initially, grow to 6-8 over 3 months

---

**Step 8: Validate Location Choices**

Before creating pages, verify:

**[ ] Do you have actual customers in this city?**
- Need at least 5-10 customers for authentic page

**[ ] Do you have photos from jobs in this city?**
- Need before/after from actual work

**[ ] Can you name specific neighborhoods/landmarks?**
- Need local knowledge, not just city name

**[ ] Do competitors target this city?**
- Google: "[your service] [city name]"
- If 3+ competitors have pages, market exists

**If NO to most of these → Don't create page yet**
Wait until you have real experience in that location.

---

**Step 9: Monitor Search Volume (Optional)**

Use Google Keyword Planner (free with Google Ads account):

Search: "[your service] [city name]"
Example: "dumpster rental hartselle al"

- 100+ searches/month = Definitely create page
- 10-100 searches/month = Create if you have content
- Under 10 searches/month = Low priority, skip for now

---

**Step 10: Document Final List**

Create spreadsheet:

| City | Priority | Page Status | Photos Available | Customer Stories | Est. Creation Date |
|------|----------|-------------|------------------|-----------------|-------------------|
| Cullman | PRIMARY | Create Week 3 | Yes (15+) | Yes (10+) | Jan 15 |
| Hartselle | HIGH | Create Week 3 | Yes (8) | Yes (6) | Jan 15 |
| Arab | HIGH | Create Week 4 | Yes (5) | Yes (4) | Jan 22 |
| Hanceville | MEDIUM | Create Month 2 | Need more | Need 2 more | Feb 15 |

**This becomes your location page roadmap.**

---

**RESULT:** You now have a data-driven list of 6-10 cities, prioritized by population + distance + revenue, with phased rollout plan.

---

**How Many Location Pages to Create:**

**Priority Formula:**
1. Rank cities by revenue contribution (80/20 rule)
2. Create pages for top 20% of cities first (typically 3-5 cities)
3. Only create more if you have REAL content for each

**Example (HVAC serving Austin metro):**
- **Priority 1 (Week 3):** Austin (main city), Round Rock, Cedar Park
- **Priority 2 (Month 2):** Georgetown, Pflugerville
- **Priority 3 (Month 3+):** Leander, Lakeway, Westlake

Don't create 20 location pages on day 1. Build them gradually as you accumulate real content from each location.

---

**Location Page Structure:**

**1. Header**
- H1: [Service] in [City], [State]
  - Example: "HVAC Services in Round Rock, TX"
- Subheadline: Local benefit
  - Example: "Serving Round Rock Homeowners Since 2010"
- Hero image: Photo of work in THAT city (with recognizable local feature if possible)

**2. Local Introduction (150-300 words)**
- Mention how long you've served this city
- Reference local landmarks/neighborhoods
  - "We've served families throughout Round Rock, from Old Town to Brushy Creek"
- Local weather/conditions relevant to service
  - "Round Rock's extreme summer heat puts extra strain on AC systems"
- Number of customers served in this city
  - "We've completed 500+ HVAC jobs in Round Rock"

**3. Services Offered in This City**
- List of services available (link to service pages)
- Any city-specific variations
  - "Round Rock homes often have crawl space HVAC systems"
- Response time to this city
  - "We're located just 15 minutes from Round Rock and offer same-day service"

**4. Neighborhoods Served (Hyper-Local)**
- List 5-10 specific neighborhoods/subdivisions
  - "We serve: Brushy Creek, Forest Creek, Westwood, Teravista, University Oaks, Cat Hollow"
- This adds local keyword density naturally

**5. Local Projects / Customer Stories**
- 2-3 specific stories from THIS city
- Real customer names (with permission) or "Homeowner in Forest Creek"
- Photos from those projects
- Problems solved specific to this location

**Example:**
"Last month, we helped the Johnson family in Brushy Creek replace their 18-year-old AC system that finally gave out during the heatwave. We installed a high-efficiency Trane system and they're already seeing $60/month in energy savings."

**6. Why Choose Us in [City]**
- Proximity: "Located just 15 minutes away"
- Local knowledge: "We understand Round Rock homes and common HVAC issues"
- Community involvement: "Proud members of Round Rock Chamber of Commerce"
- Local references available

**7. Local Trust Signals**
- Reviews from customers in THIS city (pull from GBP)
- Photos of trucks/team in this city
- If you sponsor local teams/events, mention here

**8. Directions / Service Area Map**
- Embed Google Map showing your location + this city
- Driving time from your location
- "We're conveniently located off I-35 and serve all of Round Rock"

**9. Local FAQ (3-5 questions)**
- Questions specific to THIS city
  - "Do you have any current customers in Round Rock who can provide references?"
  - "How quickly can you get to Round Rock for an emergency?"
  - "Are you familiar with the common AC problems in Round Rock homes?"

**10. CTAs**
- Multiple: Call Now, Get Free Estimate, Schedule Service
- Phone number (same as everywhere)
- Contact form

**Technical Requirements:**
- H1: [Primary Service] in [City], [State]
- H2: Section headings (Services, Neighborhoods, Projects, etc.)
- Title tag: [Primary Service] [City], [State] | [Business Name]
  - Example: "HVAC Services Round Rock, TX | Elite HVAC Solutions"
- Meta description: Service + local benefit + CTA
  - Example: "Expert HVAC services in Round Rock, TX. Serving Round Rock homeowners since 2010 with same-day service. Call (512) 555-1234 for your free estimate!"
- URL: /locations/round-rock or /round-rock-tx
- Schema: LocalBusiness + Service (with areaServed: Round Rock)
- Images: MUST be from this location (5+ photos minimum)
  - Alt text: "[service] [city] - [description]"
- Internal links:
  - Link to homepage
  - Link to service pages
  - Link to other location pages (nearby cities)

**Unique Content Requirement:**
- At least 70% of content must be unique to this page
- Can't just swap city name in template
- Must have real local experience embedded

---

**Location Page Content Sources:**

Where to get unique content for each city:

1. **CRM/Service Software:**
   - Pull jobs completed in that city
   - Customer names/addresses (with permission)
   - Before/after photos from those jobs
   - Common problems in that area

2. **Team Photos:**
   - Take photo of team with city sign/landmark
   - "Our team in front of Round Rock's famous Rock"
   - Photos of truck in that city

3. **Local Research:**
   - City population, history (1-2 sentences)
   - Wikipedia: Local landmarks, neighborhoods
   - City website: Parks, schools, attractions to mention

4. **Customer Reviews:**
   - Filter GBP reviews by location
   - Include reviews from customers in this city

5. **Local Weather/Climate:**
   - NOAA data for temperature extremes
   - How climate affects your service
   - "Round Rock summers average 96°F, putting strain on AC systems"

---

### STEP 4.4: INTERNAL LINKING STRUCTURE

**Why Internal Linking Matters:**
- Distributes "link juice" from homepage to other pages
- Helps Google understand site structure
- Improves user navigation
- Boosts rankings for target pages

**Dennis Yu Concept: Homepage as DR Hub**
- Homepage has highest Domain Rating (DR)
- Link from homepage passes authority to other pages
- Strategic internal linking amplifies important pages

---

**Internal Linking Strategy:**

**1. Homepage Links:**
From homepage, link to:
- All service pages (in services section)
- Top 3-5 location pages (in service area section)
- About page
- Contact page
- Blog/resources (if exists)

**2. Service Page Links:**
From each service page, link to:
- Homepage (in breadcrumb and/or footer)
- Related service pages (2-3 links in "Related Services" section)
- Relevant location pages ("We offer this service in: Austin, Round Rock, Cedar Park")
- Contact page
- About page (if relevant to establishing expertise)

**3. Location Page Links:**
From each location page, link to:
- Homepage
- All service pages (in "Services Offered" section)
- Nearby location pages ("We also serve: Cedar Park, Georgetown")
- Contact page

**4. Blog/Resource Links** (if you have blog):
From each blog post, link to:
- Relevant service page (naturally within content)
- Relevant location page (if locally-specific)
- Other related blog posts
- Homepage

---

**Anchor Text Best Practices:**

**Good Anchor Text:**
- Descriptive: "AC repair services" (not "click here")
- Natural: Fits in sentence flow
- Varied: Don't use same anchor text every time
- Keyword-relevant: Includes target keyword for destination page

**Examples:**
- "Learn more about our **AC repair services in Austin**"
- "We also offer **heating installation** for new construction"
- "Read our guide to **choosing the right HVAC system**"

**Bad Anchor Text:**
- "Click here" (no context)
- "Learn more" (vague)
- Over-optimized: "best cheap AC repair Austin TX near me" (keyword stuffing)

---

**Link Placement:**

**Contextual Links (Most Powerful):**
- Within paragraph text
- Naturally woven into content
- User clicks because it's relevant

**Navigation Links:**
- Header menu
- Footer menu
- Sidebar (if applicable)

**Call-to-Action Links:**
- Buttons (less SEO value but high conversion value)
- "Get Free Estimate" links

---

**Internal Linking Checklist:**

- [ ] Every page links back to homepage (via logo or breadcrumb)
- [ ] Homepage links to all service pages
- [ ] Homepage links to top location pages
- [ ] Service pages link to related service pages
- [ ] Service pages link to location pages
- [ ] Location pages link to service pages
- [ ] Location pages link to nearby location pages
- [ ] No broken links (404 errors)
- [ ] No orphan pages (pages with zero internal links TO them)
- [ ] Anchor text is descriptive and varied
- [ ] Links open in same window (not new tab, for internal links)

**Tools to Audit Internal Links:**
- Screaming Frog SEO Spider (free up to 500 pages)
- Google Search Console → Links → Internal Links
- Ahrefs Site Audit (paid)
- Semrush Site Audit (paid)

---

## PHASE 4 COMPLETION: FINAL CHECKLIST

Before considering SKILL 1 complete, verify:

### Entity Foundation Checklist:
- [ ] Google Business Profile: Claimed, verified, fully optimized
- [ ] Schema markup: Implemented and validated (LocalBusiness, Organization, Service)
- [ ] NAP consistency: Verified across top 10 platforms
- [ ] Entity objects: Facebook, Instagram, LinkedIn, YouTube claimed and linked

### Tracking Foundation Checklist:
- [ ] Google Tag Manager: Installed and firing correctly
- [ ] Google Analytics 4: Configured with data stream
- [ ] Conversion tracking: Form, phone, email tracking active
- [ ] UTM parameters: System documented and in use
- [ ] CRM integration: Connected (if applicable) or on roadmap

### Data Ownership Checklist:
- [ ] Google Business Profile: Admin access secured
- [ ] Google Analytics: Administrator role secured
- [ ] Google Ads: Administrative access secured (if applicable)
- [ ] Google Tag Manager: Publish permission secured
- [ ] Google Search Console: Owner access secured
- [ ] Facebook Business Manager: Admin access secured
- [ ] All credentials: Documented in password manager

### Website Structure Checklist:
- [ ] Homepage: Optimized as entity hub
- [ ] Service pages: Created for all primary services (minimum 3)
- [ ] Location pages: Created for top 3-5 cities with unique content
- [ ] Internal linking: Homepage → services → locations connected
- [ ] Mobile responsive: Site works on all devices
- [ ] Page speed: Under 3 seconds load time
- [ ] HTTPS: SSL certificate active

### Testing Checklist:
- [ ] Submit test form → Shows in GA4 conversions
- [ ] Click phone number → Shows in GA4 events (or CallRail)
- [ ] Click email → Shows in GA4 events
- [ ] Visit from UTM link → Shows correct source in GA4
- [ ] Check schema → Zero errors in validator
- [ ] Check GBP → All sections complete, green checkmarks
- [ ] Check mobile → Site loads properly on smartphone

---

## POST-IMPLEMENTATION: ONGOING MAINTENANCE

**Weekly Tasks (30 minutes):**
- [ ] Post to Google Business Profile (1-2 posts)
- [ ] Respond to new reviews within 24 hours
- [ ] Check GA4 for unusual traffic drops/spikes
- [ ] Upload new photos to GBP (3-5 from recent jobs)

**Monthly Tasks (1-2 hours):**
- [ ] Review GA4 conversion data
- [ ] Calculate cost per lead by source
- [ ] Update GBP hours/services if changed
- [ ] Check NAP consistency (spot check 3-5 platforms)
- [ ] Create 1 new location page (if expanding to new city)
- [ ] Review and optimize worst-performing service page

**Quarterly Tasks (2-3 hours):**
- [ ] Full NAP audit (all platforms)
- [ ] Review all tracking pixels (still firing correctly?)
- [ ] Update schema if business info changed
- [ ] Audit internal links (any broken?)
- [ ] Refresh homepage content (update stats, testimonials)
- [ ] Review data ownership (still have admin access?)

---

## MEASURING SUCCESS: SKILL 1 KPIs

**After 30 Days, You Should See:**
- ✅ Google Business Profile views: 2-3x increase
- ✅ Website traffic: Tracked accurately in GA4
- ✅ Lead source attribution: Know where each lead came from
- ✅ GBP post impressions: 500+ per post
- ✅ Schema validation: Zero errors

**After 60 Days, You Should See:**
- ✅ Organic traffic: 20-30% increase
- ✅ GBP ranking: Moving up in local pack
- ✅ Conversion tracking: 10+ conversions recorded
- ✅ Cost per lead: Calculated per channel
- ✅ Location pages: Starting to rank for "[service] [city]"

**After 90 Days, You Should See:**
- ✅ Top 3 local pack: Appearing for primary keywords
- ✅ Service pages: Ranking on page 1-2 for target keywords
- ✅ Branded searches: Increasing month-over-month
- ✅ Review velocity: 2-4 new reviews per month
- ✅ ROI measurement: Know exact cost per customer by source

---

## COMMON ISSUES & TROUBLESHOOTING

### Issue: GA4 Not Tracking Conversions
**Symptoms:** Forms submitted, but zero conversions in GA4
**Causes:**
- GTM not installed correctly
- Conversion trigger not configured
- Ad blockers preventing tracking
- Form uses AJAX (no page reload)

**Solutions:**
1. Check GTM is installed: View page source, search for "GTM-"
2. Test in GTM Preview mode: See if form trigger fires
3. Check GA4 Realtime events while submitting form
4. For AJAX forms: Add custom trigger for form submission event
5. Use dataLayer.push() in form success callback

---

### Issue: GBP Verification Failed
**Symptoms:** Google won't verify your Business Profile
**Causes:**
- Address doesn't match public records
- Business category not eligible (some require manual review)
- Postcard lost in mail
- Video verification rejected

**Solutions:**
1. Request new postcard (can request again after 14 days)
2. Try video verification (if available): Film business exterior with signage
3. Ensure address matches utility bill, business license
4. Call Google Business Profile support: 1-844-491-9665
5. Check eligibility: Some business types require extra verification

---

### Issue: Schema Errors in Validator
**Symptoms:** validator.schema.org shows errors
**Common Errors:**
- Missing required fields (name, address, telephone)
- Invalid date formats
- URL formatting issues
- Missing closing brackets in JSON

**Solutions:**
1. Use JSON-LD validator: https://jsonld.com/json-ld-validator/
2. Check all required fields present
3. Ensure JSON syntax correct (commas, brackets)
4. Test with sample schema first
5. Use schema generator tools: https://www.jamesdflynn.com/json-ld-schema-generator/

---

### Issue: Location Pages Not Ranking
**Symptoms:** Location pages created but no organic traffic
**Causes:**
- Duplicate content (too similar to other location pages)
- No unique local content
- No backlinks to page
- Competing with stronger sites

**Solutions:**
1. Add more unique content (300+ words unique per page)
2. Add 5+ photos specific to that location
3. Add customer stories from that city
4. Build local citations (directories) linking to page
5. Get local backlinks (chamber of commerce, local blogs)
6. Give it time: New pages take 60-90 days to rank

---

### Issue: Can't Transfer Admin Access from Agency
**Symptoms:** Agency refuses to give admin access
**Causes:**
- Agency owns accounts (not connected to your business)
- Contract dispute
- Agency trying to keep you locked in

**Solutions:**
1. Review contract: Do you own the accounts?
2. Send formal written request (email + certified mail)
3. Threaten to file complaint with Google/Facebook
4. File complaint if they refuse:
   - Google: https://support.google.com/business/answer/7107242
   - Facebook: Report to Business Support
5. Last resort: Lawyer sends cease and desist
6. Start over if necessary: Create new accounts, redirect old ones

**Prevention:** Always get admin access from day 1 of working with any agency.

---

## SKILL 1 COMPLETION CRITERIA

You've successfully completed SKILL 1 when:

✅ **Entity Established:**
- Google knows who you are (GBP optimized, schema implemented)
- Consistent NAP across top 10+ platforms
- All social entity objects claimed and linked

✅ **Tracking Functional:**
- GA4 tracking all traffic sources correctly
- Conversion tracking working for forms, phones, emails
- Can trace lead from click → CRM → revenue
- UTM parameters in use for all campaigns

✅ **Data Owned:**
- Admin access to ALL digital properties
- No agency holds data hostage
- Credentials documented securely
- Backup admin accounts created

✅ **Website Optimized:**
- Homepage is entity hub
- Service pages created (minimum 3)
- Location pages created with unique content (minimum 3)
- Internal linking structure implemented
- Mobile responsive, fast load times

✅ **Measurable:**
- Can calculate cost per lead by source
- Can identify which marketing channels work
- Can prove ROI with data
- Foundation ready for Content Factory (SKILL 3)

---

## NEXT STEP: SKILL 3 (CONTENT FACTORY ENGINE)

**Now that foundation is solid, you're ready for:**
- Topic Wheel creation (6 core topics)
- 3x3 Grid (9 greatest hits pieces)
- Content repurposing workflow
- Dollar-a-Day amplification testing

**Timeline:**
- SKILL 1 complete: Week 4
- Brief pause: Test all tracking (Week 5)
- SKILL 3 starts: Week 6

**Why the pause?**
- Verify tracking is working correctly
- Let schema index in Google (2-4 weeks)
- Gather content raw ingredients (photos, testimonials)
- Ensure all SKILL 1 items are actually complete

**Don't rush to Content Factory if foundation isn't solid.**

Foundation → Content → Amplification → Optimization

You're now at the end of Foundation phase. Well done! 🎉

---

## END OF SKILL 1: ENTITY FOUNDATION BUILDER

**Time to Complete:** 2-4 weeks
**Difficulty:** Medium (some technical tasks)
**Prerequisites:** Yellow Path from SKILL 0, operations solid
**Next Skill:** SKILL 3 (Content Factory Engine)

**What You Built:**
- Digital plumbing (tracking that proves ROI)
- Entity infrastructure (Google knows who you are)
- Data ownership (you control all accounts)
- Website foundation (structure supports SEO)

**What This Enables:**
- Measurable marketing (no more guessing)
- Content amplification (SKILL 3 ready)
- True ROI calculation (know what works)
- Competitive moat (foundation others don't have)

You've transformed from a business with digital presence to a business with digital infrastructure. Everything from here builds on this foundation.

---

© Dennis Yu SEO Framework | SKILL 1: Entity Foundation Builder
Built on First Principles | Tracking Before Spending | Entity Before Amplification
