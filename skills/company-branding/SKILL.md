---
name: company-branding
description: Applies a company's brand colors and typography to artifacts. Use when brand colors, style guidelines, visual formatting, or corporate design standards are needed.
---

# Company Brand Styling

## Overview

Use this skill when you need to apply consistent brand identity to documents, slides, or other artifacts.

**Keywords**: branding, corporate identity, visual identity, styling, brand colors, typography, visual formatting

## Brand Guidelines (Default Palette)

Replace with the target company's values when known.

### Colors

**Main:**
- Dark: `#1a1a1a` - Primary text and dark backgrounds
- Light: `#f8f8f8` - Light backgrounds
- Mid Gray: `#6b7280` - Secondary elements
- Light Gray: `#e5e7eb` - Subtle backgrounds

**Accents:**
- Primary: `#2563eb` - Links and emphasis
- Secondary: `#059669` - Success or secondary accent
- Tertiary: `#dc2626` - Alerts or highlights

### Typography

- **Headings**: System sans (e.g. Inter, Helvetica, Arial)
- **Body**: System serif (e.g. Georgia) or sans
- Use fallbacks when custom fonts are unavailable

## Application Rules

- Apply heading font to titles (e.g. 24pt and larger)
- Use body font for paragraphs
- Use accent colors for non-text shapes; cycle primary, secondary, tertiary for variety
- Preserve text hierarchy and readability

## Technical Notes

- Use RGB values for consistency
- In python-pptx use `RGBColor` for fills and text
- Prefer system or widely available fonts unless brand specifies otherwise
