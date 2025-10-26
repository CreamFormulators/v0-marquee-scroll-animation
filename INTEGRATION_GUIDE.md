# Marquee Scroll Animation - Integration Guide

This guide will help you integrate the scroll-based text animation into your existing Vercel/Next.js project.

## Overview

This animation creates a scroll-hijacking effect where text phrases cycle through as the user scrolls. The left side displays static text while the right side animates through an array of phrases with smooth transitions and gradient overlays.

## Prerequisites

- Next.js 14+ with App Router
- React 18+
- TypeScript
- Tailwind CSS

## Installation Steps

### 1. Install Dependencies

No additional dependencies are required beyond a standard Next.js + Tailwind CSS setup. The animation uses only React hooks and native browser APIs.

### 2. Copy Required Files

Copy these files to your project:

#### Components
- `components/scroll-text.tsx` - Main scroll animation component
- `components/marquee.tsx` - (Optional) Marquee component for additional effects

#### Hooks
- `hooks/use-scroll-direction.ts` - Detects scroll direction and position
- `hooks/use-measure.ts` - Measures element dimensions using ResizeObserver

### 3. File Structure

\`\`\`
your-project/
├── app/
│   └── page.tsx (or your target page)
├── components/
│   ├── scroll-text.tsx
│   └── marquee.tsx (optional)
└── hooks/
    ├── use-scroll-direction.ts
    └── use-measure.ts
\`\`\`

### 4. Add Global CSS (Optional)

Add this to your `globals.css` if you want to prevent scroll during animation:

\`\`\`css
html.animation-active {
  overflow: hidden;
}
\`\`\`

## Usage

### Basic Implementation

\`\`\`tsx
import { ScrollText } from "@/components/scroll-text"

export default function YourPage() {
  const phrases = [
    "NexaClean",
    "PolarClean", 
    "Sweatzyme",
    "SweatStainX",
    "FreshThreads",
    "CollarCleanX"
  ]

  return (
    <div>
      <ScrollText 
        leftText="Patented technology" 
        rightPhrases={phrases} 
      />
      
      {/* Your other content */}
    </div>
  )
}
\`\`\`

### Props

**ScrollText Component:**

| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `leftText` | `string` | Yes | - | Static text displayed on the left side |
| `rightPhrases` | `string[]` | Yes | - | Array of phrases to cycle through on the right |
| `className` | `string` | No | `""` | Additional CSS classes for the container |

### Customization

#### Adjust Scroll Sensitivity

In `scroll-text.tsx`, modify the scroll multiplier (line ~60):

\`\`\`tsx
setInternalScroll((prev) => {
  const newScroll = prev + e.deltaY * 0.7  // Change 0.7 to adjust sensitivity
  // ...
})
\`\`\`

#### Change Text Spacing

Modify the offset calculation (line ~100):

\`\`\`tsx
const offset = (index - activeIndex) * 80  // Change 80 to adjust spacing
\`\`\`

#### Adjust Visibility Threshold

Change when scroll hijacking activates (line ~50):

\`\`\`tsx
const isSubstantiallyVisible = visibilityRatio > 0.8  // Change 0.8 (80% visible)
\`\`\`

#### Modify Colors

Update the text colors in the component:

\`\`\`tsx
// Active text
className="text-black opacity-100"

// Inactive text  
className="text-gray-300 opacity-60"
\`\`\`

#### Adjust Gradient Overlays

Modify gradient heights (lines ~115-116):

\`\`\`tsx
// Top gradient
className="h-40 max-lg:h-32"  // Change height values

// Bottom gradient
className="h-40 max-lg:h-32"  // Change height values
\`\`\`

## How It Works

### 1. Scroll Detection
- Uses `useScrollDirection` hook to monitor scroll events
- Calculates component visibility using `getBoundingClientRect()`
- Activates when component is 80%+ visible in viewport

### 2. Scroll Hijacking
- Prevents default scroll behavior with `e.preventDefault()`
- Maintains internal scroll state independent of page scroll
- Releases control at animation boundaries (first/last phrase)

### 3. State Management
- Tracks internal scroll position (0 to `phrases.length * 100`)
- Each 100px of internal scroll = one phrase transition
- Updates active index based on scroll progress

### 4. Visual Effects
- CSS transforms handle vertical positioning
- Opacity changes create focus on active phrase
- Gradient overlays provide smooth fade transitions
- Server-side rendering fallback for initial load

## Responsive Behavior

- **Desktop (>1024px)**: 
  - Text size: `text-7xl` (72px)
  - Spacing: 80px between phrases
  - Padding: `px-16 py-28`

- **Mobile (≤1024px)**:
  - Text size: `text-5xl` (48px)
  - Spacing: 60px between phrases
  - Padding: `px-8 py-16`

## Performance Considerations

1. **Client-Side Only**: Animation only runs after hydration (`isClient` check)
2. **RequestAnimationFrame**: Smooth scroll calculations
3. **Event Cleanup**: Proper cleanup of event listeners
4. **Passive Events**: Non-passive wheel events for scroll prevention

## Troubleshooting

### Animation doesn't trigger
- Ensure component is 80%+ visible in viewport
- Check that `isClient` state is true
- Verify no conflicting scroll event listeners

### Scroll feels stuck
- Check scroll sensitivity multiplier (default: 0.7)
- Verify phrases array has items
- Ensure no CSS `overflow: hidden` on parent elements

### Text overlaps or spacing issues
- Adjust offset multiplier in transform calculation
- Check responsive breakpoints match your design
- Verify container has adequate height

## Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers with wheel event support

## License

This component is part of the Marquee Scroll Animation project and can be freely used in your Vercel projects.

## Support

For issues or questions, refer to the original project repository or Vercel documentation.
