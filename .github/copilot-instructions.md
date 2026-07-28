# Copilot Instructions for Magesh's Portfolio

## Project Overview
This is a minimal, single-page portfolio website for Magesh showcasing AI, XR, Robotics, and Digital Twin interests. The project consists of 4 interconnected HTML pages with consistent navigation and styling.

## Architecture & Structure

### Page Structure
- **index.html** - Homepage with animated hero title and call-to-action
- **about.html** - About page with card-based content layout
- **gallery.html** - Project gallery using CSS Grid with auto-fit responsive layout
- **contact.html** - Contact form with inline validation alert

### Navigation Pattern
All pages include identical navigation bars linking to all four pages:
```html
<nav>
<a href="index.html">Home</a>
<a href="about.html">About</a>
<a href="gallery.html">Gallery</a>
<a href="contact.html">Contact</a>
</nav>
```
**Update all 4 pages when modifying navigation**

## Design & Styling Conventions

### Color Palette
- **Background**: `#0f172a` (dark navy)
- **Primary Accent**: `#38bdf8` (cyan blue) - used for hover effects, buttons, and text highlights
- **Secondary Background**: `#1e293b` (slate) - cards and containers
- **Text**: `#fff` (white), `#cbd5e1` (light gray for descriptions), `#94a3b8` (muted gray for labels)
- **Gradients**: Used on backgrounds (`135deg` angles) and text (with `-webkit-background-clip:text`)

### Styling Patterns
- **Modern Typography**: 'Segoe UI' font family for professional appearance
- **Gradients**: Linear gradients on nav bar, buttons, hero section, and cards for depth
- **Spacing**: Generous padding (30-40px in containers, 14px in form fields)
- **Borders**: `border-radius: 12px` for cards, `6px` for form elements, `8px` for buttons
- **Shadows**: `box-shadow: 0 20px 40px rgba(56,189,248,0.15)` on hover for elevation effect
- **Transitions**: `transition: all 0.3s ease` on interactive elements
- **Animations**: CSS keyframes (e.g., `slideDown` on hero h1, shimmer effect on project cards)

### Responsive Design
- Gallery uses `grid-template-columns: repeat(auto-fit, minmax(280px,1fr))`
- All containers use `max-width` with `margin: auto` for centering
- `<meta name="viewport">` tag on all pages for mobile responsiveness
- Flexbox on nav (`display:flex;justify-content:center;gap:30px`)
- Mobile-first approach with no explicit media queries yet

### Navigation Bar Pattern
- Sticky positioning with gradient background and shadow
- Hover effect with underline animation (`:after` pseudo-element)
- Flex layout with centered gap spacing
- Color transition on hover: `#e0e7ff` → `#38bdf8`

### Card & Component Hover Effects
All interactive elements use consistent hover patterns:
1. **Lift**: `transform:translateY(-8px)` or `-12px`
2. **Border Glow**: Border color changes to `rgba(56,189,248,0.5-0.6)`
3. **Shadow Depth**: Shadow intensifies (e.g., `0 20px 40px rgba(56,189,248,0.15-0.4)`)
4. **Shimmer (Gallery)**: Pseudo-element sweeps left to right on `:hover:before`

## Key Patterns to Replicate

1. **Consistent Navigation** - Sticky nav with gradient, underline hover animation across all pages
2. **Dark Theme** - Always use dark background; accent with cyan gradients
3. **Gradient Text**: Use `-webkit-background-clip:text; -webkit-text-fill-color:transparent` for heading gradients
4. **Card Components** - Wrap in `.card` or `.project-card` with gradient background and hover elevation
5. **Interactive Elements** - Buttons use cyan gradient background with transform on hover
6. **Form Elements** - Dark semi-transparent background, subtle border, smooth focus state
7. **Icon Integration** - Add emoji icons to cards for visual hierarchy (🤖, 🥽, 🤾, 🌐)
8. **Skill Tags** - Use `background:rgba(56,189,248,0.15); border:1px solid rgba(56,189,248,0.3)` pattern

## Git Configuration
`.gitignore` currently ignores only `.env` file. Add environment-specific files if needed.

## Development Notes
- No external dependencies or build tools
- No backend services - pure static HTML/CSS
- Contact form uses inline `onclick` alert (can be replaced with proper backend later)
- All styling is page-specific; consider extracting to shared stylesheet for future scaling
