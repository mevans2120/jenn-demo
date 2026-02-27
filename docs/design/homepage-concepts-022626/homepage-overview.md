# Jenn's Sushi — Design Concepts

## Design Challenge
Create a website for a neighborhood sushi bar that feels fun, bold, and energetic — like discovering a hidden gem down a Tokyo alley. Must be approachable (not pretentious), and capture the casual-but-quality spirit of a place where regulars sit at the bar and newcomers become regulars.

## Design Intent
- **Emotional targets**: Fun + Bold + Energetic
- **Non-digital reference**: Tokyo street food alley — neon signs, smoke, discovery, character packed into narrow spaces
- **Anti-reference**: Not overly fancy — no intimidation, no stuffiness, no dress-code energy
- **Design hero**: The warmth and chaos of Omoide Yokocho meets modern web design

## Key Insights
1. Neighborhood restaurants succeed online when personality comes through — generic templates kill the vibe
2. The menu doesn't need to be exhaustive on the homepage — highlights create curiosity
3. Hours/location/phone need to be dead simple to find (most visits are "where is it / when is it open")
4. Tokyo street food energy = layered, dense, glowing, discoverable — not minimal and sterile

---

## Concept 1: "Neon Nights" — Retro-Futurism Lens

**File**: `homepage-concept-1-retro-futurism.html`

**Approach**: Dark theme inspired by Tokyo's neon-lit yokocho alleys. Glowing text effects, electric color accents, pulsing animations. Feels like walking down a buzzy alley at night and spotting the glow of a great sushi spot.

**Typography**: Righteous (display) + Outfit (body)

**Colors**: Near-black base with hot pink, electric cyan, warm amber, and neon purple accents

**Strengths**:
- Immediately distinctive — you remember this site
- The neon glow effects create energy and movement
- Dark theme makes food photography (when added) pop
- Strong nightlife / going-out energy matches "fun + bold"

**Tradeoffs**:
- Dark themes can feel less approachable to some audiences
- Neon effects need restraint or they overwhelm
- Readability requires careful contrast management

---

## Concept 2: "Street Type" — Editorial Lens

**File**: `homepage-concept-2-editorial.html`

**Approach**: Magazine-editorial design where typography IS the design. Massive Syne headlines, asymmetric layouts, pure black & white with a single vermillion orange accent. Treats the restaurant like a feature story in a cool food magazine.

**Typography**: Syne (headlines) + DM Sans (body)

**Colors**: Off-white base, pure black text, vermillion orange (#FF4D00) as the only accent

**Strengths**:
- Incredibly confident and hip — typography does all the heavy lifting
- The constraint of one accent color creates strong visual identity
- Scales beautifully across screen sizes with clamp()
- Feels premium without being pretentious — editorial, not corporate

**Tradeoffs**:
- Relies entirely on typography — less visual variety
- May feel too minimal for audiences expecting food imagery
- The editorial style might read as "too cool" for family audiences

---

## Concept 3: "Handmade" — Brutalist/Organic Lens

**File**: `homepage-concept-3-brutalist.html`

**Approach**: Raw, honest, handmade. Anti-corporate neighborhood energy. Dashed borders, slight rotations, hand-drawn typography mixed with monospace structure. Like a hand-painted chalkboard menu crossed with a zine. Warm cream background with wasabi green and ginger orange accents.

**Typography**: Caveat (handwritten) + JetBrains Mono (structured) + Nunito (body)

**Colors**: Warm cream base, wasabi green, ginger orange, soy brown, charcoal

**Strengths**:
- Most approachable and warm of the three concepts
- The imperfect rotations and dashed borders feel genuinely human
- Monospace hours section is clever and scannable
- Best match for "neighborhood" and "come as you are" energy
- The witty copy annotations ("street parking is chaos but worth it") add personality

**Tradeoffs**:
- Handmade aesthetic can look unpolished if not carefully executed
- Three font families need careful hierarchy management
- The casual style may not convey quality to first-time visitors

---

## Mood Board

**File**: `homepage-mood-board.html`

Covers all three directions with color palettes, typography samples, non-digital inspiration references (Omoide Yokocho, noren curtains, vintage matchbox art), and interactive component examples with hover states.

---

## Recommendation

All three concepts deliver on "fun + bold + energetic" through very different strategies. The choice depends on which facet of the restaurant's personality to lead with:

- **Neon Nights** if the vibe is "nightlife discovery" — best for a younger crowd, date-night energy
- **Street Type** if the vibe is "confident and cool" — best for food-scene credibility, editorial personality
- **Handmade** if the vibe is "your neighborhood spot" — best for warmth, approachability, family-friendly

Concepts can also be mixed: e.g., Handmade's warmth + Street Type's bold typography, or Neon Nights' color palette on a lighter background.

## Next Steps
- [ ] Review all 3 concepts in a browser
- [ ] Pick a direction (or mix elements from multiple)
- [ ] Refine chosen direction with real content and imagery
- [ ] Implement as Next.js components in the jen-demo project
