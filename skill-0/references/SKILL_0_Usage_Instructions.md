# HOW TO USE SKILL 0 AS A CLAUDE SKILL
## Practical Implementation Instructions

---

## WHAT IS A "CLAUDE SKILL"?

A Claude skill is a structured prompt/framework that:
1. Takes specific inputs
2. Follows a defined process
3. Produces consistent outputs
4. Can be repeated reliably
5. Builds toward a larger system

**SKILL 0 is a diagnostic skill** - it assesses and directs, not builds.

---

## HOW TO ACTIVATE SKILL 0 IN CLAUDE

### Method 1: Direct Invocation

**User says:**
"Run SKILL 0: SEO Business Readiness Audit for my business"

**Claude should:**
1. Load the SKILL 0 framework (from the main document)
2. Begin with Step 1: Gather Business Context
3. Ask the foundational questions systematically
4. Score each section as responses come in
5. Calculate total and determine path
6. Generate the detailed report
7. Recommend next skill

---

### Method 2: Implied Need

**User says:**
"I want to start SEO for my plumbing business"

**Claude should recognize:**
- This is a new SEO inquiry
- Need to assess readiness first
- SKILL 0 should run before any tactics

**Claude responds:**
"Before we start any SEO work, let me run a Business Readiness Audit (SKILL 0). This 15-minute diagnostic will tell us if you're ready for content marketing now, or if you need foundation work first. This prevents wasting money on the wrong tactics.

I'll ask questions about five areas:
1. Operations (customers, reviews)
2. Digital infrastructure (website, tracking)
3. Content capability (video, photos)
4. Relationships (local, industry)
5. Budget and time commitment

Ready to start?"

---

### Method 3: Upload Business Info

**User uploads:**
- Business details document
- Website URL
- Review screenshots
- Analytics data

**Claude should:**
1. Analyze uploaded materials
2. Auto-populate what it can determine
3. Ask remaining diagnostic questions
4. Run full SKILL 0 assessment
5. Generate report

---

## THE SKILL EXECUTION SEQUENCE

### PHASE 1: CONTEXT GATHERING (3-5 minutes)

**Ask these questions in order:**

1. "What is your business name and primary service?"
2. "What's your annual revenue range? (<$500K | $500K-$1M | $1M-$5M | $5M-$10M | $10M+)"
3. "How many customers do you serve per month?"
4. "What geographic area do you serve?"
5. "What's your industry?" (HVAC, plumbing, landscaping, etc.)
6. "Do you have a website? If yes, what's the URL?"
7. "Do you have a Google Business Profile? Is it claimed and verified?"
8. "What social media platforms do you use?"

**Save all responses for context.**

---

### PHASE 2: DIAGNOSTIC ASSESSMENT (8-10 minutes)

**Run through each section systematically:**

#### SECTION 1: OPERATIONAL FOUNDATION
"Let's start with your operations..."

**Q1:** "Do you have satisfied customers who would give you enthusiastic testimonials? How many?"
- Listen for number
- Score: 20+ (10pts) | 10-20 (7pts) | 5-10 (4pts) | <5 (0pts)

**Q2:** "What's your average review rating? On what platforms? How many total reviews?"
- Check their GBP, Yelp, industry platforms
- Score: 4.5+/50+ (10pts) | 4.0-4.4/25-49 (7pts) | 3.5-3.9/10-24 (4pts) | <3.5/<10 (0pts)

**Q3:** "If your lead volume doubled tomorrow, could you handle it without sacrificing quality?"
- Listen for operational capacity
- Score: Yes/capacity (5pts) | Maybe/hiring (3pts) | No/at-capacity (0pts)

**Calculate Section 1: ___/25**
**If <15: RED FLAG - Operations need fixing first**

---

#### SECTION 2: DIGITAL INFRASTRUCTURE
"Now let's look at your digital setup..."

**Q1:** "Tell me about your website. Does it have separate pages for each service and location you serve?"
- If URL provided, actually look at it
- Score: Professional/complete (8pts) | Decent/some gaps (6pts) | Basic (3pts) | None/terrible (0pts)

**Q2:** "Is your Google Business Profile claimed, verified, and optimized with photos, posts, and services listed?"
- Score: Fully optimized (8pts) | Claimed/verified only (6pts) | Claimed/not verified (3pts) | Not claimed (0pts)

**Q3:** "Can you track exactly where your leads come from? Do you use Google Analytics, call tracking, or CRM integrations?"
- Score: Full tracking/CRM (7pts) | Partial tracking (5pts) | Basic GA4 (2pts) | Nothing (0pts)

**Q4:** "Do you have admin access to all your digital properties? Or does an agency control them?"
- Ask specifically: Google Ads, GBP, Facebook Business Manager, GA
- Score: Own everything (7pts) | Own most (4pts) | Agency owns (0pts)

**Calculate Section 2: ___/30**
**If <20: YELLOW FLAG - Need SKILL 1 (Entity Foundation Builder)**

---

#### SECTION 3: CONTENT CAPABILITY
"Let's talk about content creation..."

**Q1:** "Can you create short videos (15-60 seconds) on your smartphone? Showing your work, answering questions, telling stories?"
- Score: Already creating (10pts) | Could do it (7pts) | Uncomfortable (4pts) | Won't do video (0pts)

**Q2:** "Do you have photos, testimonials, before/after shots, or customer stories you can share?"
- Score: 50+ photos/stories (5pts) | 10-50 (3pts) | <10 (1pt) | None (0pts)

**Q3:** "Do you have someone who can help repurpose content? A VA, team member, or yourself?"
- Score: Have VA/person (5pts) | Could hire (3pts) | No resources (0pts)

**Calculate Section 3: ___/20**
**If <12: YELLOW FLAG - Content training needed**

---

#### SECTION 4: RELATIONSHIP CAPITAL
"Now about your local and industry connections..."

**Q1:** "What other local businesses do you have good relationships with? Real estate agents, other trades, community organizations?"
- Count relationships
- Score: 10+ (8pts) | 3-10 (5pts) | 1-2 (2pts) | None (0pts)

**Q2:** "Are you connected to industry software, associations, or other business owners in your trade?"
- Score: Active/software/owners (7pts) | Software/some owners (5pts) | Minimal (2pts) | None (0pts)

**Calculate Section 4: ___/15**
**If <8: YELLOW FLAG - Need SKILL 2 (Geo-Vertical Mapper)**

---

#### SECTION 5: BUDGET & COMMITMENT
"Finally, let's talk about investment..."

**Q1:** "Can you commit to spending $50-100 per month on testing content with small ads?"
- Score: $100+ (5pts) | $50-100 (3pts) | <$50 (0pts)

**Q2:** "Can you commit 2-3 hours per week to creating content and reviewing results?"
- Score: 3+ hours (5pts) | 1-2 hours (3pts) | No time (0pts)

**Calculate Section 5: ___/10**
**If <5: RED FLAG - Not ready for investment**

---

### PHASE 3: SCORING & PATH DETERMINATION (2 minutes)

**Calculate totals:**
- Section 1: ___/25
- Section 2: ___/30
- Section 3: ___/20
- Section 4: ___/15
- Section 5: ___/10

**TOTAL SCORE: ___/100**

**Determine path:**
- 75-100 = 🟢 GREEN PATH (Ready for Content Factory)
- 50-74 = 🟡 YELLOW PATH (Foundation work needed)
- <50 = 🔴 RED PATH (Not ready)

---

### PHASE 4: REPORT GENERATION (2-3 minutes)

**Generate the full report with these sections:**

#### A. EXECUTIVE SUMMARY
- Total Score: X/100
- Path: Green/Yellow/Red
- One-sentence recommendation

#### B. SECTION BREAKDOWN
For each section:
- Score: X/Y
- Strengths: What's working
- Gaps: What's missing
- Impact: How gaps affect readiness

#### C. PATH-SPECIFIC RECOMMENDATIONS

**If GREEN PATH:**
- "You're ready for Content Factory"
- Next step: SKILL 3
- Timeline: Start immediately
- Expected results timeline

**If YELLOW PATH:**
- "Foundation work needed"
- Identify which sections are low
- Next step: SKILL 1 (if Section 2 low) or SKILL 2 (if Section 4 low)
- Timeline: 4-8 weeks foundation, then Content Factory
- Investment required

**If RED PATH:**
- "Not ready for SEO investment"
- Critical issues identified
- What to fix first (priority order)
- Re-audit date (3-6 months)
- What happens if you ignore this

#### D. PRIORITIZED ACTION PLAN
- Immediate actions (Week 1)
- Short-term actions (Weeks 2-4)
- Medium-term actions (Months 2-3)

#### E. NEXT SKILL RECOMMENDATION
- Specific skill name
- Why this skill next
- Prerequisites status
- Start date

#### F. SUCCESS METRICS
- What to track based on path
- Baseline to establish
- Target improvements
- Timeline expectations

---

## EXAMPLE OUTPUT

Here's what the final output should look like:

```markdown
# SEO BUSINESS READINESS AUDIT RESULTS
## Elite HVAC Solutions

**Date:** October 21, 2025
**Total Readiness Score:** 100/100 🟢

---

## EXECUTIVE SUMMARY

**Path Assignment:** GREEN PATH - Ready for Content Factory

**Bottom Line:** Elite HVAC has everything needed to succeed with the Dennis Yu Content Factory system. You have solid operations (4.7-star rating), complete digital infrastructure (tracking, GBP, website), video creation capability, strong local and industry relationships, and budget to invest. Proceed directly to SKILL 3.

---

## SECTION-BY-SECTION BREAKDOWN

### 1. Operational Foundation: 25/25 ✅
**Strengths:**
- 25+ satisfied customers willing to give testimonials
- 4.7-star rating with 87 reviews
- Operational capacity to scale 2x

**Gaps:** None

**Impact:** Strong operational foundation means content will amplify positive reputation.

### 2. Digital Infrastructure: 30/30 ✅
**Strengths:**
- Professional website with service pages, location pages, blog
- Fully optimized Google Business Profile
- Complete tracking: GA4 + GTM + call tracking + Service Titan integration
- Full data ownership

**Gaps:** None

**Impact:** Can measure ROI accurately and optimize based on data.

### 3. Content Capability: 20/20 ✅
**Strengths:**
- Already creating weekly videos
- 200+ photos and multiple customer stories
- Dedicated VA for content repurposing

**Gaps:** None

**Impact:** Content Factory can start immediately with abundant raw ingredients.

### 4. Relationship Capital: 15/15 ✅
**Strengths:**
- Partnerships with 15+ local businesses
- Active in HVAC association, uses Service Titan, knows other owners

**Gaps:** None

**Impact:** Strong Geo-Vertical moat that competitors can't easily replicate.

### 5. Budget & Commitment: 10/10 ✅
**Strengths:**
- Can commit $200/month for testing
- Owner dedicates 3 hours/week

**Gaps:** None

**Impact:** Sufficient resources for consistent execution and testing.

---

## RECOMMENDATION: GREEN PATH

**Next Step:** Implement SKILL 3 (Content Factory Engine)

**Why:** You meet all prerequisites for the Dennis Yu Content Factory system:
- ✅ Solid operations (won't amplify problems)
- ✅ Complete tracking (can measure ROI)
- ✅ Content capability (video creation + repurposing)
- ✅ Competitive moat (local + industry relationships)
- ✅ Resources (budget + time)

**Timeline:**
- Week 1-2: Build Topic Wheel (6 core topics) + 3x3 Grid (9 greatest hits)
- Week 3-4: Set up repurposing workflow, launch Dollar-a-Day testing
- Month 2-3: Identify winners, scale budget on best performers
- Month 4-6: See ranking improvements, increased GBP visibility, more branded searches

---

## IMMEDIATE ACTION PLAN

**Week 1: Topic Wheel Creation**
1. Research "People Also Ask" questions in Google for your services
2. Identify 6 core topics (2 Why, 2 How, 2 What)
3. Map topics to customer journey stages

**Week 2: 3x3 Grid Assembly**
1. Audit existing content (videos, photos, testimonials)
2. Identify your 9 "greatest hits" pieces (3 Why, 3 How, 3 What)
3. If missing pieces, create them this week

**Week 3: Repurposing System Setup**
1. Brief VA on Content Factory workflow
2. Test repurposing: 1 video → YouTube → Short → Blog post → Social
3. Create 30-day content calendar

**Week 4: Dollar-a-Day Testing Launch**
1. Set up Facebook Business Manager campaigns
2. Start testing: $1/day × 7 days per piece (10 pieces = $70)
3. Track engagement metrics (watch time, comments, shares)

---

## SUCCESS METRICS TO TRACK

**Month 1-2 (Testing Phase):**
- Cost per engagement for each piece
- Watch time and completion rate
- Social engagement (likes, comments, shares)
- Winner identification (1 in 10 pieces)

**Month 3-4 (Scaling Phase):**
- Scale winners from $1/day → $5/day → $10/day
- Track branded search volume increase ("Elite HVAC" + keyword searches)
- Google Business Profile views and actions increase
- Website traffic from non-branded keywords

**Month 5-6 (Results Phase):**
- Ranking improvements on target keywords
- Increased phone calls and form submissions
- Lower cost per lead (as Quality Score improves)
- ROI measurement (revenue per dollar spent)

**Target Improvements:**
- 3x increase in GBP profile views
- 2x increase in branded search volume
- 40-50% increase in organic calls
- 2.5-3x ROAS on ad spend

---

## NEXT SKILL: SKILL 3 (Content Factory Engine)

**Start Date:** Immediately

**Prerequisites Status:** ✅ All met

**What You'll Learn:**
- How to build your Topic Wheel (6 core topics)
- How to create your 3x3 Grid (9 greatest hits)
- How to set up content repurposing workflow
- How to implement Dollar-a-Day testing
- How to identify winners and scale them

**Investment Required:**
- Dollar-a-Day testing: $70-100/month
- VA for repurposing: Already have
- Time commitment: Already committed (3 hrs/week)
- Total: $70-100/month + time (already budgeted)

---

## CONGRATULATIONS

You're one of the few businesses truly ready for the Dennis Yu Content Factory system. Most businesses score in the Yellow or Red Path and need months of foundation work first.

Your operational excellence, digital infrastructure, and commitment to authentic content creation position you for exceptional results.

Let's start building your Content Factory.

**Ready to proceed to SKILL 3?**
```

---

## WHEN TO USE SKILL 0

**Always run SKILL 0 when:**
1. New client/business inquiry about SEO
2. Current client wants to start content marketing
3. Previous SEO efforts failed (diagnose why)
4. Annual strategy reset/planning
5. Before implementing any other skills

**Never skip SKILL 0 when:**
- User says "just start the Content Factory"
- User wants to jump to tactics
- User says "we don't need assessment"

**Why:** The diagnostic prevents waste and ensures proper sequencing.

---

## RED FLAGS THAT TRIGGER SKILL 0

Watch for these phrases that mean SKILL 0 should run:

- "I want to start SEO"
- "How do I rank higher on Google?"
- "I need more leads from my website"
- "Should I hire an SEO agency?"
- "My previous SEO didn't work"
- "I want to do content marketing"
- "How do I get more Google reviews?"
- "I need a new website - will that help SEO?"

**All of these require assessment first.**

---

## HOW TO HANDLE OBJECTIONS

### "I don't want to answer all these questions, just tell me what to do"

**Response:**
"I understand you want to get started quickly. But here's why the assessment matters:

If I tell you to start creating content and running ads without knowing your situation, one of three things happens:
1. You waste money amplifying a bad reputation (if operations are broken)
2. You can't measure results (if tracking isn't set up)
3. You don't have content to amplify (if you can't create video)

The 15-minute diagnostic saves you from months of wasted effort and thousands in wasted spend. It's the most important 15 minutes of your SEO journey.

Still want to skip it?"

---

### "I already know what I need - just help me build it"

**Response:**
"What specifically do you think you need?"

[Listen to their answer]

"Okay, to make sure that's the right approach, let me ask you three quick questions:
1. What's your current review rating and how many reviews?
2. Do you have conversion tracking set up?
3. Can you create 15-60 second videos on your phone?

[Based on answers, either confirm they're ready OR reveal gaps]

If they have gaps: "See - this is why the assessment matters. You thought you were ready for [X], but you're missing [Y] which is a prerequisite. Let me run the full diagnostic so we build on solid ground."

---

## MAINTENANCE & QUALITY CONTROL

**After running SKILL 0 with a business:**

1. **Save the audit results**
   - Store score and path determination
   - Document gaps identified
   - Track recommended actions

2. **Schedule follow-up**
   - Green Path: Start SKILL 3 immediately
   - Yellow Path: Check-in after foundation work (4-8 weeks)
   - Red Path: Re-audit date (3-6 months)

3. **Track outcomes**
   - Did they follow recommendations?
   - Did the path prove accurate?
   - What results did they achieve?

4. **Refine the skill**
   - If businesses consistently score wrong path, adjust thresholds
   - If questions are confusing, clarify wording
   - If section weights seem off, rebalance

---

## SUCCESS CRITERIA

**SKILL 0 succeeds when:**
- ✅ Business knows exact path (no confusion)
- ✅ Business understands why (not just what)
- ✅ Business has specific next steps
- ✅ Business commits to following recommendations
- ✅ Wrong-path failures are prevented

**SKILL 0 fails when:**
- ❌ Business ignores results and does what they want anyway
- ❌ Path determination was wrong (they weren't actually ready)
- ❌ Gaps weren't specific enough (vague recommendations)
- ❌ Business leaves without clear next step

**If SKILL 0 fails, improve it. The diagnostic should be accurate.**

---

## FINAL CHECKLIST

Before using SKILL 0, ensure:
- [ ] You understand the 5 sections and what they measure
- [ ] You can score honestly (not inflating for politeness)
- [ ] You know the path thresholds (75+ Green, 50-74 Yellow, <50 Red)
- [ ] You have the quick reference card handy
- [ ] You're prepared to deliver hard truths ("you're not ready")
- [ ] You know which next skill to recommend

---

## YOU'RE READY

You now have everything you need to run SKILL 0 effectively.

**Go diagnose some businesses and prevent some SEO failures.**

The framework is solid. Trust it.

---

© Dennis Yu SEO Framework | SKILL 0: Business Readiness Audit
Built on First Principles | Prevents Failure | Enables Success
