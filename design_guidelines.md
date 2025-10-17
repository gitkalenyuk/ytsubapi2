# Design Guidelines: YouTube Subtitle Downloader

## Design Approach

**Selected Approach:** Design System - Material Design  
**Justification:** This is a utility-focused tool prioritizing efficiency and clarity. The user explicitly requested a simple, functional design with white background and straightforward UI elements.

## Core Design Principles

1. **Functional Simplicity** - Clean, distraction-free interface focused on the primary task
2. **Clarity First** - Clear visual hierarchy and obvious interaction patterns
3. **Accessibility** - High contrast, readable text, and intuitive controls

## Color Palette

### Light Mode (Primary)
- **Background:** Pure white (#FFFFFF)
- **Primary Action:** 37 99% 65% (Blue - for buttons and primary interactions)
- **Text Primary:** 0 0% 13% (Near black for main content)
- **Text Secondary:** 0 0% 45% (Gray for labels and helper text)
- **Border/Divider:** 0 0% 90% (Light gray for subtle separation)
- **Success:** 142 71% 45% (Green for successful subtitle fetch)
- **Error:** 0 84% 60% (Red for error messages)

### Dark Mode (Optional Support)
- **Background:** 0 0% 7%
- **Surface:** 0 0% 12%
- **Text Primary:** 0 0% 98%
- **Borders:** 0 0% 20%

## Typography

**Font Families:**
- Primary: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif
- Monospace (for raw subtitles): 'Fira Code', 'Courier New', monospace

**Type Scale:**
- Page Title: text-2xl font-semibold (24px)
- Section Headers: text-lg font-medium (18px)
- Body Text: text-base (16px)
- Labels/Helper: text-sm (14px)
- Code/Raw Output: text-sm font-mono

## Layout System

**Spacing Primitives:** Use Tailwind units of 2, 4, 6, 8, 12, 16
- Component padding: p-4, p-6, p-8
- Section spacing: mb-6, mb-8, mb-12
- Input fields: px-4 py-3
- Buttons: px-6 py-3

**Container Strategy:**
- Main content: max-w-4xl mx-auto (centered, readable width)
- Full viewport height: min-h-screen
- Consistent horizontal padding: px-4 md:px-6

## Component Library

### A. Navigation/Header
- Simple header with app title and API docs link
- Sticky positioning optional
- Layout: flex justify-between items-center
- Minimal styling: border-b with subtle shadow

### B. Main Input Section
- **URL Input Field:**
  - Full-width with max-width constraint
  - Border: 2px solid with focus ring
  - Placeholder: "Enter YouTube video URL..."
  - Height: h-12 for comfortable touch target
  - Rounded corners: rounded-lg

- **Download Button:**
  - Primary blue background
  - White text, font-semibold
  - Size: px-8 py-3 (generous click area)
  - Rounded: rounded-lg
  - Hover state: slight darkening
  - Loading state: Disabled appearance with spinner icon

### C. Results Display Area
- **Container:**
  - White background with subtle border
  - Rounded corners: rounded-lg
  - Padding: p-6
  - Max height with scroll: max-h-96 overflow-y-auto
  
- **Content:**
  - Raw subtitle text in monospace font
  - Language indicator badge (subtle, top-right)
  - Word wrap enabled: whitespace-pre-wrap
  - Line height: leading-relaxed for readability

- **Empty State:**
  - Centered message with icon
  - Light gray text
  - Instructional copy

### D. Error/Success States
- **Error Messages:**
  - Red background tint (bg-red-50)
  - Red text with icon
  - Border-left accent (border-l-4 border-red-500)
  - Padding: p-4

- **Success Indicators:**
  - Green accent for successful fetch
  - Subtle animation on result appearance

### E. API Documentation Page
- **Layout:**
  - Single column, max-w-4xl
  - Organized sections with clear headings
  - Code blocks with dark background contrast
  - Syntax highlighting optional but preferred

- **Sections:**
  1. Overview/Introduction
  2. Endpoints documentation
  3. Request/Response examples
  4. Error handling
  5. Usage examples (cURL, JavaScript, Python)

- **Code Blocks:**
  - Dark background: bg-gray-900
  - Light text with syntax colors
  - Copy button in top-right corner
  - Rounded corners: rounded-md
  - Padding: p-4

### F. Copy-to-Clipboard Functionality
- Icon button next to results
- Tooltip on hover
- Success feedback animation

## Responsive Behavior

**Mobile (< 768px):**
- Single column layout
- Full-width input and button
- Stacked elements with mb-4 spacing
- Touch-friendly sizing (min 44px tap targets)

**Desktop (>= 768px):**
- Centered layout with comfortable max-width
- Optional: Input and button in flex row
- Generous whitespace

## Animations

**Minimal, Purposeful Only:**
- Fade-in for results: transition-opacity duration-200
- Button loading spinner: Simple rotating animation
- Copy success: Brief checkmark animation
- Error shake: Optional gentle shake on error

## Accessibility

- All interactive elements keyboard accessible
- Focus visible states for all inputs
- ARIA labels for icon-only buttons
- Error messages programmatically associated with inputs
- High contrast ratios (4.5:1 minimum for text)
- Semantic HTML structure

## Images

**No hero images required** - This is a functional tool, not a marketing page. The focus is entirely on the input/output functionality.

**Optional Icon/Logo:**
- Small app icon/logo in header (24x24 or 32x32px)
- Simple, recognizable symbol
- Could use YouTube-related iconography with proper styling

## Page Structure

### Main Page (`/`)
1. Header with title and API docs link
2. Input section (centered, prominent)
3. Results display area (appears below after fetch)
4. Footer with minimal info (optional)

### API Documentation Page (`/api-docs`)
1. Page header with back link
2. Documentation content (sections as listed above)
3. Code examples with copy buttons
4. Quick reference table