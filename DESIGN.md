# Portfolio Design System — Anton Yatsenko (2026)

## Visual Thesis & Surface Archetype
- **Archetype:** Editorial Portfolio Index + Interactive Case Study Reader (Explore / Decide).
- **Aesthetic lineage:** Swiss editorial typography + Vercel shadow-as-border precision + Sanity nocturnal showcase panels.
- **Core rule:** Content and metrics carry the authority; zero decorative chrome, zero tech-blue/violet gradients, zero glassmorphism, zero generic 3-icon feature grids.

## Color Tokens
| Token | Hex / Value | Role |
|---|---|---|
| `--bg` | `#F7F6F2` | Gallery paper canvas |
| `--surface` | `#FFFFFF` | Elevated cards, interactive controls |
| `--surface-alt` | `#EFECE5` | Subtle inset bands, table hover |
| `--showcase` | `#0E0F11` | Nocturnal exhibit frames (dark data/product showcases) |
| `--showcase-surface` | `#16181C` | Inner panels inside nocturnal frames |
| `--ink` | `#141413` | Primary editorial text & display headings |
| `--ink-2` | `#52524D` | Secondary body prose |
| `--muted` | `#807F78` | Metadata, dates, tabular labels |
| `--border` | `rgba(20, 20, 19, 0.10)` | Hairline structural dividers |
| `--shadow-border` | `0 0 0 1px rgba(20, 20, 19, 0.08)` | Vercel-inspired crisp card elevation |
| `--accent` | `#D44527` | Single editorial vermilion accent (active states, key metric highlights) |
| `--accent-soft` | `rgba(212, 69, 39, 0.09)` | Subtle accent tint for tags & pills |

## Typography (Full Cyrillic)
- **Display & Body:** `Golos Text` (400, 500, 600, 700). Display tracking `-0.035em`, line-height `1.04`. Body line-height `1.58`.
- **Editorial Accent Serif:** `Lora` (italic 500/600) used sparingly for pull quotes and one focal phrase in hero.
- **Tabular Data & System Metadata:** `IBM Plex Mono` (400, 500) with `font-variant-numeric: tabular-nums` for KPIs, case numbers, dates, and uppercase micro-labels.

## Layout & Craft Rules
- **Grid:** Asymmetric 12-column editorial layout, max-width `1240px`, generous section breathing room (`80px-112px`).
- **Interactive features:** Live category filtering for cases, interactive data-sorting workbench inside Case 02, smooth section navigation, downloadable PDF portfolio button.
- **Copywriting discipline:** Zero em-dashes, zero en-dashes, zero AI clichés. Short, concrete, verifiable Russian statements.
- **NDA discipline:** Zero employer or client brand names for B2B cases. Public names limited strictly to Фонд «Усадьба Киискиля» and СПбПУ им. Петра Великого.
