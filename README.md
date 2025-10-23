# Local SEO Skills Framework

![Skills](https://img.shields.io/badge/Skills-4-blue) ![Status](https://img.shields.io/badge/Status-Complete-green) ![Framework](https://img.shields.io/badge/Framework-Dennis%20Yu-orange) ![License](https://img.shields.io/badge/License-MIT-yellow)

> Dennis Yu's 4-skill progressive framework for mastering local SEO - from business readiness audit to content factory automation

## Table of Contents

- [Overview](#overview)
- [Skills Structure](#skills-structure)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Skill Progression Path](#skill-progression-path)
- [Directory Structure](#directory-structure)
- [Usage](#usage)
- [Skills Breakdown](#skills-breakdown)
  - [SKILL 0: SEO Business Readiness Audit](#skill-0-seo-business-readiness-audit)
  - [SKILL 1: Entity Foundation Builder](#skill-1-entity-foundation-builder)
  - [SKILL 2: Geo-Vertical Authority Mapper](#skill-2-geo-vertical-authority-mapper)
  - [SKILL 3: Content Factory Engine](#skill-3-content-factory-engine)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

The **Local SEO Skills Framework** is a comprehensive, progressive system created by Dennis Yu that transforms businesses from basic SEO concepts into full-scale content factories. This framework consists of 4 interconnected skills that build upon each other:

1. **Diagnose** business readiness (SKILL 0)
2. **Build** digital infrastructure (SKILL 1)
3. **Establish** relationship authority (SKILL 2)
4. **Execute** content factory systems (SKILL 3)

Each skill is self-contained with complete implementation guides, reference materials, and placeholders for automation scripts and assets.

**Total Content:** 6,389+ lines of actionable SEO methodology

---

## Skills Structure

```
skills/
├── skill-0/          # SEO Business Readiness Audit (606 lines)
├── skill-1/          # Entity Foundation Builder (2,350 lines)
├── skill-2/          # Geo-Vertical Authority Mapper (1,537 lines)
└── skill-3/          # Content Factory Engine (1,896 lines)
```

Each skill folder contains:
- **SKILL.md** - Main skill implementation guide
- **scripts/** - Automation scripts (ready for development)
- **references/** - Supporting documentation and checklists
- **assets/** - Images, templates, resources (ready for upload)

---

## Installation

### Prerequisites
- **Claude Code** (Anthropic's official CLI for Claude)
- Git (for version control)

### Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/local-seo-skills-framework.git
   cd local-seo-skills-framework
   ```

2. **Access with Claude Code:**
   ```bash
   # Navigate to skills directory
   cd /path/to/local-seo-skills-framework

   # Use Claude Code to read and implement skills
   claude code
   ```

3. **Or read directly:**
   ```bash
   # Read the main framework overview
   cat README.md

   # Start with SKILL 0
   cat skill-0/SKILL.md
   ```

---

## Quick Start

### Step 1: Run the Readiness Audit
```bash
cat skill-0/SKILL.md
```
Complete the 20-question diagnostic to determine your path:
- **Green Path (75-100):** Ready for Content Factory (→ SKILL 3)
- **Yellow Path (50-74):** Need foundation work (→ SKILL 1 & 2)
- **Red Path (<50):** Not ready for SEO investment (fix operations first)

### Step 2: Follow Your Prescribed Path

**If Green Path:**
```bash
cat skill-3/SKILL.md  # Jump to Content Factory
```

**If Yellow Path:**
```bash
cat skill-1/SKILL.md  # Build Entity Foundation first
cat skill-2/SKILL.md  # Then establish Geo-Vertical Authority
```

### Step 3: Execute and Iterate
Follow the detailed implementation steps in each SKILL.md file, referencing supporting documentation in the `references/` subdirectories.

---

## Skill Progression Path

```
START
  ↓
SKILL 0 (Audit)
  ↓
┌─────┴─────┐
↓           ↓
GREEN       YELLOW
PATH        PATH
↓           ↓
│      ┌────┴────┐
│      ↓         ↓
│   SKILL 1   SKILL 2
│   (Entity)  (Geo-Vert)
│      ↓         ↓
└──────┴─────────┘
       ↓
  SKILL 3 (Content Factory)
       ↓
  CONTINUOUS IMPROVEMENT
```

---

## Directory Structure

```
/Users/troyvanmaanen/project/skills/
│
├── README.md (This file - Framework overview and usage guide)
├── QUICK_START.md (Fast-track implementation guide)
├── IMPLEMENTATION_COMPLETE.md (Development history)
├── DIRECTORY_TREE.txt (Visual directory map)
│
├── skill-0/ (SEO Business Readiness Audit)
│   ├── SKILL.md (Main implementation guide - 606 lines)
│   ├── scripts/ (Empty - for future automation)
│   ├── assets/ (Empty - for images/templates)
│   └── references/
│       ├── README.md
│       ├── SKILL_0_Quick_Reference_Card.md
│       └── SKILL_0_Usage_Instructions.md
│
├── skill-1/ (Entity Foundation Builder)
│   ├── SKILL.md (Main implementation guide - 2,350 lines)
│   ├── scripts/ (Empty - for future automation)
│   ├── assets/ (Empty - for images/templates)
│   └── references/
│       └── SKILL_1_Phase3_Enhancements_Summary.md
│
├── skill-2/ (Geo-Vertical Authority Mapper)
│   ├── SKILL.md (Main implementation guide - 1,537 lines)
│   ├── scripts/ (Empty - for future automation)
│   ├── assets/ (Empty - for images/templates)
│   └── references/
│       ├── FRAMEWORK_STATUS.md
│       └── SKILL_2_Quick_Reference_Checklist.md
│
└── skill-3/ (Content Factory Engine)
    ├── SKILL.md (Main implementation guide - 1,896 lines)
    ├── scripts/ (Empty - for future automation)
    ├── assets/ (Empty - for images/templates)
    └── references/
        ├── SKILL_3_Part1_Topic_Wheel.md
        ├── SKILL_3_Part2_3x3_Grid.md
        ├── SKILL_3_Part3_Repurposing_DollarADay.md
        └── SKILL_3_Quick_Reference_Checklist.md
```

**Totals:**
- 4 skill directories
- 4 main SKILL.md files (6,389 lines)
- 12 subdirectories (scripts, references, assets for each skill)
- 11 reference documents
- 3 meta documentation files

---

## Usage

### 1. Start with SKILL 0
Always begin with the diagnostic audit to determine business readiness:
```bash
cat skill-0/SKILL.md
```

### 2. Access Reference Materials
Each skill has supporting documentation:
```bash
# List all references
ls skill-*/references/

# Read specific reference
cat skill-0/references/SKILL_0_Quick_Reference_Card.md
```

### 3. Use Claude Code for Implementation
This framework is designed to work seamlessly with Claude Code:
```bash
# Ask Claude to guide you through a skill
"Claude, walk me through SKILL 0 - SEO Business Readiness Audit"

# Get specific help
"Claude, help me implement the Topic Wheel from SKILL 3"
```

### 4. Track Progress
Use the checklists in `references/` subdirectories to track completion.

---

## Skills Breakdown

### SKILL 0: SEO Business Readiness Audit
**Purpose:** Diagnose business readiness for SEO and determine path forward
**File:** `skill-0/SKILL.md` (606 lines)

**What it does:**
- 20-question diagnostic covering 5 critical areas
- Scoring system (Green/Yellow/Red path determination)
- Business readiness analysis
- Clear next steps based on score

**Scoring System:**
- **Green Path (75-100 points):** Ready for Content Factory
- **Yellow Path (50-74 points):** Need foundation work
- **Red Path (<50 points):** Not ready for SEO investment

**Supporting Docs:**
- Quick Reference Card
- Usage Instructions
- README

**When to use:** ALWAYS start here - every business, every time

---

### SKILL 1: Entity Foundation Builder
**Purpose:** Build digital infrastructure and tracking for measurable SEO
**File:** `skill-1/SKILL.md` (2,350 lines)

**What it does:**
- Establish data ownership and conversion tracking
- Optimize Google Business Profile
- Build entity foundation (schema, NAP consistency)
- Website optimization for SEO

**Four Focus Areas:**
1. Data ownership and tracking setup
2. Google Business Profile optimization
3. Entity establishment (schema, citations)
4. Website technical SEO

**Supporting Docs:**
- Phase 3 Enhancements Summary

**When to use:** Yellow Path businesses before SKILL 3, or when infrastructure is missing

---

### SKILL 2: Geo-Vertical Authority Mapper
**Purpose:** Build relationship capital for competitive moat
**File:** `skill-2/SKILL.md` (1,537 lines)

**What it does:**
- Map geographic authority opportunities
- Map vertical authority opportunities
- Build relationship systems
- Create unassailable competitive position

**Two Axes:**
- **Geographic Authority:** Local dominance through relationships
- **Vertical Authority:** Industry expertise recognition

**Outcome:** Relationships become your competitive moat

**Supporting Docs:**
- Framework Status
- Quick Reference Checklist

**When to use:** Yellow Path businesses, or when building market dominance

---

### SKILL 3: Content Factory Engine
**Purpose:** Create Dennis Yu's content system for organic + paid amplification
**File:** `skill-3/SKILL.md` (1,896 lines)

**What it does:**
- Build Topic Wheel (6 core topics from PAA questions)
- Create 3x3 Grid (9 greatest hits pieces)
- Execute Repurposing Workflow (1 video → 10+ pieces)
- Implement Dollar-a-Day strategy for amplification

**Three Components:**
1. **Topic Wheel:** 6 core topics with 6 sub-topics each
2. **3x3 Grid:** 9 greatest hits content pieces
3. **Repurposing System:** Turn 1 video into 10+ content pieces

**Supporting Docs:**
- Part 1: Topic Wheel
- Part 2: 3x3 Grid
- Part 3: Repurposing & Dollar-a-Day
- Quick Reference Checklist

**When to use:** Green Path businesses, or after completing SKILL 1 & 2

---

## Contributing

We welcome contributions! Here's how you can help:

### Areas for Contribution:
1. **Automation Scripts** - Add Python/JavaScript automation to `scripts/` directories
2. **Templates & Assets** - Contribute templates, images, diagrams to `assets/` directories
3. **Case Studies** - Share real-world implementation examples
4. **Improvements** - Suggest enhancements to existing skills

### Contribution Process:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-script`)
3. Commit your changes (`git commit -m 'Add amazing automation script'`)
4. Push to the branch (`git push origin feature/amazing-script`)
5. Open a Pull Request

### Guidelines:
- Follow the existing directory structure
- Add documentation for any scripts or tools
- Test thoroughly before submitting
- Keep the Dennis Yu methodology intact

---

## License

MIT License

Copyright (c) 2025 Local SEO Skills Framework

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

## Acknowledgments

**Framework Creator:** Dennis Yu
**Methodology:** Dennis Yu SEO Framework
**Implementation Date:** October 2025
**Total Skills:** 4 progressive skills
**Total Content:** 6,389+ lines of actionable SEO methodology

---

**Ready to transform your local SEO? Start with SKILL 0 and follow your path to content factory mastery!**
