# Build Your Sushi Website — Step by Step

This walkthrough takes you from the current blank Next.js project to a complete Jenn's Sushi website. Each step is a prompt you can give Claude Code. Go at your own pace — you can stop and pick up where you left off anytime.

---

## Phase 1: Pick a Direction and Set Up the Foundation

### Step 1: Browse the Concepts

Open the design concepts in your browser to decide which direction you like:

> "Open the design concepts in my browser"

Look at all three. You can also mix — maybe you like the colors from one and the layout from another.

### Step 2: Choose Your Direction

Tell Claude Code which concept to use:

> "Let's build with Concept [1/2/3]. Set up the design system — colors, fonts, and spacing — based on that concept."

This triggers the **design-system-init** skill, which creates all the design tokens as code before anything else gets built. Think of it like setting up your Figma styles before designing screens.

### Step 3: Start the Dev Server

> "Start the dev server so I can see changes live"

Keep http://localhost:3000 open in your browser. It updates automatically as Claude Code writes code.

---

## Phase 2: Build the Homepage

### Step 4: Hero Section

> "Build the hero section. Big bold restaurant name, tagline, and a CTA button. Match the style from the concept."

Look at the result. Give feedback:

> "Make the heading larger"
> "The button color should be [color]"
> "Add more padding above and below"

### Step 5: About Section

> "Add an about section below the hero. Short story about Jenn — she opened a neighborhood sushi spot where great fish doesn't need a dress code."

### Step 6: Menu Highlights

> "Add a menu highlights section with these items:
> - Dragon Roll — $16
> - Spicy Tuna Crunch — $14
> - Salmon Nigiri (2pc) — $8
> - Jenn's Special Roll — $18 (chef's choice, changes weekly)
> - Edamame — $5
> - Miso Soup — $4"

### Step 7: Hours & Location

> "Add an hours and location section:
> Tue-Thu 11:30am–9pm, Fri-Sat 11:30am–10pm, Sun 12pm–8pm, Mon Closed
> 2847 SE Hawthorne Blvd, Portland, OR 97214
> (503) 555-0147"

### Step 8: Footer

> "Add a simple footer with copyright, Instagram link, and Yelp link"

### Step 9: Review

> "Do a design QA — compare what we built to the original concept"

This sends out a **subagent** that reviews the implementation against the HTML concept file and tells you what's different.

---

## Phase 3: Make It Feel Real

### Step 10: Navigation

> "Add a navigation bar at the top with the restaurant name and links to each section. It should be sticky on scroll."

### Step 11: Smooth Scrolling

> "Add smooth scroll animations — sections should fade in as they come into view"

### Step 12: Mobile Responsive

> "Make sure everything looks good on mobile. The nav should collapse to a hamburger menu."

Take a screenshot on your phone (or use browser dev tools) and share it if something looks off.

### Step 13: Polish

This is where your UX design skills shine. Look at the site and direct the details:

> "The transition between the hero and about section is too abrupt — add a visual divider"
> "The menu cards need more hover feedback"
> "The footer feels disconnected — match the background to the nav"

---

## Phase 4: Add More Pages (Optional)

### Step 14: Full Menu Page

> "Create a /menu page with the complete menu. Organize it into sections: Rolls, Nigiri, Appetizers, Drinks"

### Step 15: About Page

> "Create an /about page with Jenn's full story, the team, and a photo gallery placeholder"

### Step 16: Contact Page

> "Create a /contact page with hours, location map placeholder, phone, and a simple contact form"

---

## Phase 5: Launch Prep (Optional)

### Step 17: Performance Check

> "Audit the site for performance and accessibility"

This triggers the **web-quality-audit** skill and gives you a report with specific fixes.

### Step 18: SEO Basics

> "Add SEO basics — meta descriptions, Open Graph tags, and a sitemap"

### Step 19: Deploy

> "Deploy this site to Vercel"

---

## Bonus: Power User Moves

Once you're comfortable, try these:

### Parallel Building
> "Build the menu page, about page, and contact page all at the same time using subagents"

Three agents work simultaneously on three pages.

### Design Iteration with Concepts
> "Create 2 design variations for the menu page — one with cards and one with a simple list"

Gets you visual HTML concepts to compare before building.

### Skills You Can Trigger

| Say This | Skill | What It Does |
|----------|-------|-------------|
| "Create a mockup for..." | design-concepts | Visual HTML concepts for a page or feature |
| "Set up the design system" | design-system-init | Establishes design tokens in code |
| "Review the implementation" | design-qa | Compares build to design intent |
| "Write a plan for..." | plan | Creates implementation steps before building |
| "Audit the site" | web-quality-audit | Performance, accessibility, SEO report |
| "Research best practices for..." | research | Investigates a topic and writes findings |

---

## Remember

- **You're the designer** — Claude Code is your builder. Direct it like you'd direct a developer.
- **Be visual** — describe what you see and what you want to see. Screenshots help.
- **Iterate small** — one change at a time is faster than trying to get everything right in one go.
- **Your design instincts are right** — if something feels off, say so. You don't need to know why technically.
