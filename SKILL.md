---
name: design-md-manager
description: "Manages and browses 58 DESIGN.md design system files from awesome-design-md collection. Invoke when user wants to browse design systems, copy a design spec to their project, or get UI/UX design recommendations based on real company designs (Vercel, Stripe, Apple, etc.)."
---

# Design MD Manager

Browse, explore, and utilize 58 curated DESIGN.md design system specifications from popular companies and products.

## What is DESIGN.md?

DESIGN.md is a plain-text design system document that AI agents read to generate consistent UI. It's introduced by Google Stitch as the markdown format for defining visual design systems.

Each DESIGN.md contains:
- **Visual Theme & Atmosphere** - Mood, density, design philosophy
- **Color Palette & Roles** - Semantic names + hex values + functional roles
- **Typography Rules** - Font families, hierarchy tables
- **Component Stylings** - Buttons, cards, inputs, navigation with states
- **Layout Principles** - Spacing scale, grid, whitespace philosophy
- **Depth & Elevation** - Shadow system, surface hierarchy
- **Do's and Don'ts** - Design guardrails and anti-patterns
- **Responsive Behavior** - Breakpoints, touch targets
- **Agent Prompt Guide** - Quick color reference, ready-to-use prompts

## Available Design Systems (58 total)

### AI & Machine Learning (12)
| Brand | Description |
|--------|-------------|
| claude | Anthropic's AI assistant. Warm terracotta accent, clean editorial layout |
| cohere | Enterprise AI platform. Vibrant gradients, data-rich dashboard aesthetic |
| elevenlabs | AI voice platform. Dark cinematic UI, audio-waveform aesthetics |
| minimax | AI model provider. Bold dark interface with neon accents |
| mistral.ai | Open-weight LLM provider. French-engineered minimalism, purple-toned |
| ollama | Run LLMs locally. Terminal-first, monochrome simplicity |
| opencode.ai | AI coding platform. Developer-centric dark theme |
| replicate | Run ML models via API. Clean white canvas, code-forward |
| runwayml | AI video generation. Cinematic dark UI, media-rich layout |
| together.ai | Open-source AI infrastructure. Technical, blueprint-style design |
| voltagent | AI agent framework. Void-black canvas, emerald accent, terminal-native |
| x.ai | Elon Musk's AI lab. Stark monochrome, futuristic minimalism |

### Developer Tools & Platforms (15)
| Brand | Description |
|--------|-------------|
| cursor | AI-first code editor. Sleek dark interface, gradient accents |
| expo | React Native platform. Dark theme, tight letter-spacing, code-centric |
| linear.app | Project management for engineers. Ultra-minimal, precise, purple accent |
| lovable | AI full-stack builder. Playful gradients, friendly dev aesthetic |
| mintlify | Documentation platform. Clean, green-accented, reading-optimized |
| posthog | Product analytics. Playful hedgehog branding, developer-friendly dark UI |
| raycast | Productivity launcher. Sleek dark chrome, vibrant gradient accents |
| resend | Email API for developers. Minimal dark theme, monospace accents |
| sentry | Error monitoring. Dark dashboard, data-dense, pink-purple accent |
| supabase | Open-source Firebase alternative. Dark emerald theme, code-first |
| superhuman | Fast email client. Premium dark UI, keyboard-first, purple glow |
| vercel | Frontend deployment platform. Black and white precision, Geist font |
| warp | Modern terminal. Dark IDE-like interface, block-based command UI |
| zapier | Automation platform. Warm orange, friendly illustration-driven |

### Infrastructure & Cloud (6)
| Brand | Description |
|--------|-------------|
| clickhouse | Fast analytics database. Yellow-accented, technical documentation style |
| composio | Tool integration platform. Modern dark with colorful integration icons |
| hashicorp | Infrastructure automation. Enterprise-clean, black and white |
| mongodb | Document database. Green leaf branding, developer documentation focus |
| sanity | Headless CMS. Red accent, content-first editorial layout |
| stripe | Payment infrastructure. Signature purple gradients, weight-300 elegance |

### Design & Productivity (10)
| Brand | Description |
|--------|-------------|
| airtable | Spreadsheet-database hybrid. Colorful, friendly, structured data aesthetic |
| cal | Open-source scheduling. Clean neutral UI, developer-oriented simplicity |
| clay | Creative agency. Organic shapes, soft gradients, art-directed layout |
| figma | Collaborative design tool. Vibrant multi-color, playful yet professional |
| framer | Website builder. Bold black and blue, motion-first, design-forward |
| intercom | Customer messaging. Friendly blue palette, conversational UI patterns |
| miro | Visual collaboration. Bright yellow accent, infinite canvas aesthetic |
| notion | All-in-one workspace. Warm minimalism, serif headings, soft surfaces |
| pinterest | Visual discovery platform. Red accent, masonry grid, image-first |
| webflow | Visual web builder. Blue-accented, polished marketing site aesthetic |

### Fintech & Crypto (4)
| Brand | Description |
|--------|-------------|
| coinbase | Crypto exchange. Clean blue identity, trust-focused, institutional feel |
| kraken | Crypto trading platform. Purple-accented dark UI, data-dense dashboards |
| revolut | Digital banking. Sleek dark interface, gradient cards, fintech precision |
| wise | International money transfer. Bright green accent, friendly and clear |

### Enterprise & Consumer (7)
| Brand | Description |
|--------|-------------|
| airbnb | Travel marketplace. Warm coral accent, photography-driven, rounded UI |
| apple | Consumer electronics. Premium white space, SF Pro, cinematic imagery |
| ibm | Enterprise technology. Carbon design system, structured blue palette |
| nvidia | GPU computing. Green-black energy, technical power aesthetic |
| spacex | Space technology. Stark black and white, full-bleed imagery, futuristic |
| spotify | Music streaming. Vibrant green on dark, bold type, album-art-driven |
| uber | Mobility platform. Bold black and white, tight type, urban energy |

### Car Brands (5)
| Brand | Description |
|--------|-------------|
| bmw | Luxury automotive. Dark premium surfaces, precise German engineering aesthetic |
| ferrari | Luxury automotive. Chiaroscuro black-white editorial, Ferrari Red with extreme sparseness |
| lamborghini | Luxury automotive. True black cathedral, gold accent, LamboType custom Neo-Grotesk |
| renault | French automotive. Vivid aurora gradients, NouvelR proprietary typeface, zero-radius buttons |
| tesla | Electric vehicles. Radical subtraction, cinematic full-viewport photography, Universal Sans |

## How to Use This Skill

### 1. Browse Design Systems

When user asks about available design systems or wants to see options:

```
User: "Show me available design systems"
User: "What design specs do you have?"
User: "I need a dark theme design system"
```

**Response**: Display categorized list of all 58 design systems with descriptions.

### 2. Get Specific Design System Details

When user wants details about a specific brand's design:

```
User: "Tell me about Vercel's design system"
User: "Show me Apple's DESIGN.md"
User: "What colors does Stripe use?"
```

**Action**: Read the corresponding `DESIGN.md` file from:
```
./awesome-design-md/design-md/<brand-name>/DESIGN.md
```

### 3. Copy Design System to Project

When user wants to use a design system in their project:

```
User: "Copy Vercel's design to my project"
User: "Use Apple's design for this page"
User: "Apply Stripe's design system here"
```

**Action**: 
1. Confirm target directory (default: current project root)
2. Copy `DESIGN.md` to target location
3. Provide usage instructions

### 4. Get Design Recommendations

When user needs help choosing or applying a design:

```
User: "Which design fits my SaaS dashboard?"
User: "Recommend a design for my e-commerce site"
User: "I want a minimalist look like Linear"
```

**Action**: 
1. Analyze user's requirements (type of product, target audience, desired vibe)
2. Recommend matching design systems from the collection
3. Explain why each recommendation fits
4. Offer to copy the chosen DESIGN.md

## Design System Selection Guide

Use this guide to recommend appropriate designs based on project type:

### For SaaS / Dashboard Products
**Recommended**: Vercel, Linear, PostHog, Supabase, Cursor, Sentry
- Characteristics: Dark themes, data-dense layouts, developer-friendly aesthetics
- Best for: Analytics platforms, developer tools, admin panels

### For E-commerce / Consumer Apps
**Recommended**: Airbnb, Spotify, Notion, Intercom, Coinbase
- Characteristics: Friendly, trustworthy, warm colors
- Best for: Marketplaces, social apps, consumer services

### For Enterprise / B2B
**Recommended**: IBM, HashiCorp, MongoDB, Stripe, ClickHouse
- Characteristics: Professional, clean, structured
- Best for: Enterprise software, documentation sites, corporate tools

### For Creative / Portfolio Sites
**Recommended**: Figma, Framer, Clay, Ferrari, Lamborghini
- Characteristics: Bold, artistic, motion-focused
- Best for: Portfolios, creative agencies, landing pages

### For AI / Tech Startups
**Recommended**: Claude, Cohere, ElevenLabs, Together.ai, xAI
- Characteristics: Futuristic, dark interfaces, neon/gradients
- Best for: AI products, ML platforms, tech startups

## File Locations

All DESIGN.md files are stored at:
```
./awesome-design-md/design-md/<brand-name>/DESIGN.md
```

Additional files in each directory:
- `README.md` - Overview of the design system
- `preview.html` - Visual catalog (light mode)
- `preview-dark.html` - Visual catalog (dark mode)

## Commands Reference

### List all available brands
```powershell
Get-ChildItem "./awesome-design-md/design-md" -Directory | Select-Object Name
```

### Read a specific DESIGN.md
```powershell
Get-Content "./awesome-design-md/design-md/vercel/DESIGN.md" -Raw
```

### Copy to project
```powershell
Copy-Item "./awesome-design-md/design-md/vercel/DESIGN.md" "./DESIGN.md"
```

## Tips for Users

1. **Preview first**: Check `preview.html` or `preview-dark.html` before copying to see visual examples
2. **Combine elements**: You can mix and match components from different design systems
3. **Customize**: Use DESIGN.md as a starting point, then adapt to your needs
4. **Version control**: Commit DESIGN.md to your repo so team members can reference it

## Example Workflows

### Workflow 1: New Project Setup
```
User: "I'm building a new SaaS dashboard, help me choose a design"
→ Recommend 3-5 options (Vercel, Linear, Supabase, etc.)
→ Show preview of top choice
→ Copy DESIGN.md to project root
→ Explain how to use it in development
```

### Workflow 2: Redesign Existing App
```
User: "My app looks outdated, suggest a modern redesign"
→ Analyze current app type and audience
→ Recommend suitable design systems
→ Show before/after comparison possibilities
→ Copy chosen DESIGN.md
→ Provide migration guidance
```

### Workflow 3: Component-Specific Help
```
User: "I need a button style like Stripe's"
→ Read Stripe's DESIGN.md
→ Extract button component specifications
→ Provide CSS/Tailwind code snippets
→ Show color values and hover states
```

## Maintenance

The design collection is updated via git pull on the awesome-design-md repository:
```bash
cd ./awesome-design-md && git pull
```

New design systems will automatically become available after update.
