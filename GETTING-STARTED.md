# Getting Started with Claude Code

Hey Jenn! This repo is set up for you to build your sushi restaurant website using Claude Code. You don't need to know how to code — Claude Code will write the code for you. Your job is to direct the design and tell it what you want.

## What's Already Here

- A **Next.js project** (the framework that builds the website)
- **3 design concepts** you can browse — open these in your browser:
  - `docs/design/homepage-concepts-022626/homepage-concept-1-retro-futurism.html` — Neon Nights
  - `docs/design/homepage-concepts-022626/homepage-concept-2-editorial.html` — Street Type
  - `docs/design/homepage-concepts-022626/homepage-concept-3-brutalist.html` — Handmade
- A **mood board** with color palettes, typography, and interactive examples

## Your First 5 Minutes

1. **Start the dev server** — ask Claude Code:
   > "Start the dev server"

   This opens a live preview at http://localhost:3000 that updates as you make changes.

2. **Pick a design direction** — tell Claude Code which concept you like:
   > "I like Concept 2 (Street Type). Build the homepage based on that design."

3. **Watch it build** — Claude Code will create components and you'll see the site update live.

4. **Give feedback like a design review** — you can say things like:
   > "The heading is too small — make it bolder"
   > "Add more whitespace between the menu items"
   > "The orange accent should be warmer"
   > "This doesn't match the concept — look at the hero section in the HTML file"

## Example Prompts to Try

### Simple Changes (start here)
- "Change the page title to Jenn's Sushi"
- "Update the colors to use the Neon Nights palette"
- "Make the heading font bigger"
- "Add a tagline under the restaurant name: Neighborhood sushi. Bold rolls. Good vibes."

### Building Sections
- "Build the hero section from Concept 3 (Handmade)"
- "Add a menu section with 6 items — use the menu from the design concepts"
- "Create an hours and location section"
- "Add a simple footer with copyright and social links"

### Design Adjustments
- "The spacing between sections feels too tight — add more breathing room"
- "Can you make this responsive? It should stack on mobile"
- "The font pairing doesn't feel right — try something warmer"
- "Add a hover effect on the menu items"

### Adding Pages
- "Create a full menu page at /menu"
- "Add an about page that tells Jenn's story"
- "Create a contact page with the address and hours"

### Advanced (when you're feeling confident)
- "Add smooth scroll animations when sections come into view"
- "Create a mobile navigation with a hamburger menu"
- "Add dark mode support"
- "Deploy this to Vercel"

## Using Skills

Claude Code has **skills** — specialized workflows for common tasks. You can trigger them by asking for what they do:

| What to Say | What Happens |
|-------------|-------------|
| "Create a mockup for the about page" | Runs the **design-concepts** skill — creates visual HTML concepts |
| "Set up the design system" | Runs **design-system-init** — establishes colors, fonts, spacing as code tokens |
| "Review the design implementation" | Runs **design-qa** — compares what's built to the original concept |
| "Audit the site performance" | Runs **web-quality-audit** — checks speed, accessibility, SEO |
| "Write a plan for adding the menu page" | Runs the **plan** skill — creates a step-by-step implementation plan |

### Example: Using Design QA

After you've built a section, you can ask Claude Code to review it against the original concept:

> "Do a design QA — compare the homepage to Concept 2 (Street Type)"

It will check spacing, typography, colors, and interactions against the concept and tell you what's off.

## Using Subagents

Claude Code can send out **subagents** — think of them as specialized assistants that work on tasks in parallel. This is like having a small team:

### Example: Research + Build at the Same Time

> "Research the best Google Fonts pairings for a Japanese restaurant, and while that's happening, build the hero section from Concept 1"

Claude Code will dispatch one agent to research fonts and another to build the hero — both working simultaneously.

### Example: Build Multiple Sections in Parallel

> "Build the about section, menu section, and footer all at the same time"

Three agents will work on three sections simultaneously, then Claude Code combines the results.

### Example: Get a Code Review

> "Review the code you just wrote — check for any issues"

A separate agent reviews the work with fresh eyes and flags problems.

## Learning Mode

If you want to understand what's happening under the hood, just say:

> "Teach me — explain what you're doing as you build"

Claude Code will add brief explanations alongside the code, using design concepts you already know. For example, it might say "I'm creating a component — think of it like a reusable symbol in Figma."

To turn explanations off:

> "Just build it — skip the explanations"

## Tips

- **Be specific about what you see** — "The heading feels too heavy" is better than "fix the heading"
- **Reference the concepts** — "Match the spacing from Concept 2" gives Claude Code a clear target
- **Ask for options** — "Show me 3 different font pairings for headings" works great
- **Iterate fast** — make a small change, look at it, adjust. Don't try to get everything perfect in one prompt
- **You can undo** — if something looks wrong, just say "undo that last change" or "revert the hero section"
- **Screenshots work** — if you see something off, take a screenshot and share it. Claude Code can see images.
