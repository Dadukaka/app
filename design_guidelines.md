# UKG Workforce Management Demo - Design Guidelines

## Design Approach

**Selected System**: Material Design 3 for enterprise dashboards
**Justification**: Enterprise HR management tool requiring professional polish, data-dense layouts, clear information hierarchy, and established interaction patterns for dashboard interfaces.

**Key Principles**:
- Data clarity and scanability
- Progressive disclosure of complex information
- Professional enterprise aesthetics
- Functional hierarchy over decorative elements

## Typography

**Font Family**: 
- Primary: Roboto (via Google Fonts CDN)
- Monospace: Roboto Mono (for numerical data)

**Hierarchy**:
- Page Title (H1): 2.5rem / font-weight: 300
- Section Headers (H2): 1.75rem / font-weight: 400
- Card Titles (H3): 1.25rem / font-weight: 500
- Body Text: 1rem / font-weight: 400
- Data Labels: 0.875rem / font-weight: 500
- Numerical Values: 1.125rem / font-weight: 600 / Roboto Mono

## Layout System

**Spacing Primitives**: Use Tailwind units of 2, 4, 6, 8, 12, 16, 20
- Component padding: p-6 or p-8
- Card spacing: gap-6 or gap-8
- Section margins: mb-12 or mb-16
- Element spacing: space-y-4 or space-y-6

**Grid Structure**:
- Main container: max-w-7xl mx-auto px-6
- Dashboard cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6
- Full-width sections: Single column with appropriate max-width

## Component Library

### Navigation Bar
- Fixed top bar with subtle elevation
- Logo/title left-aligned
- Navigation items right-aligned
- Height: h-16
- Padding: px-8

### Action Buttons Section
- Horizontal pill-style button group
- Rounded-full buttons with hover elevation
- Icon + text combination
- Spacing: gap-4
- Size: px-6 py-3

### Dashboard Cards
- Elevated cards with rounded-lg borders
- Card padding: p-6
- Card header with icon + title
- Divider between header and content
- Shadow: shadow-md with hover:shadow-lg transition

### Data Display Cards
Structure per card:
- Icon badge top-left (rounded background)
- Metric label (small, muted)
- Large numerical value (Roboto Mono, bold)
- Trend indicator with percentage change
- Small sparkline chart (optional for depth)

### Employee Data Table
- Striped rows for scanability
- Hover state on rows
- Sort indicators in headers
- Sticky header on scroll
- Cell padding: px-4 py-3

### Chart Containers
- Embedded within elevated cards
- Chart title as card header
- Padding around chart: p-6
- Min-height: 300px for readability
- Legend positioned appropriately

### Modals/Dialogs (for ROE generation, etc.)
- Centered overlay with backdrop blur
- Card-style container: rounded-xl
- Header with title and close button
- Content padding: p-8
- Action buttons bottom-right

### Report Download Section
- Prominent download button with icon
- File format indicators (CSV, PDF icons)
- Last updated timestamp
- Button style: Filled primary with icon-left

## Visualization Guidelines

**Chart Types**:
- Salary comparisons: Vertical bar charts
- Leave distribution: Donut charts (not pie)
- Accrual trends: Line charts with area fill
- Retro pay timeline: Horizontal bar or timeline visualization

**Chart Styling**:
- Remove unnecessary gridlines
- Use accent colors strategically
- Ensure adequate padding
- Responsive sizing
- Tooltips on hover for data points

## Layout Sections

1. **Header/Navigation** (h-16, fixed)
2. **Hero Section with Key Metrics** (grid of 4 metric cards)
3. **Interactive Button Panel** (centered, pill-style buttons)
4. **Dynamic Dashboard Area** (adaptive based on selection)
5. **Footer** (minimal, with version info)

## Interactive States

- Button hover: Subtle elevation increase, no color shift
- Card hover: Shadow elevation from md to lg
- Row hover: Background tint
- Active button: Filled state with icon emphasis
- Loading states: Skeleton screens for data panels

## Professional Enhancements

- Micro-animations on card entry (stagger effect)
- Smooth transitions between dashboard views (fade)
- Empty states with helpful illustrations/messages
- Confirmation dialogs for destructive actions
- Toast notifications for success/error feedback
- Breadcrumb navigation for context

## Depth Techniques

- Layered card elevations (base, raised, floating)
- Subtle gradient overlays on metric cards
- Frosted glass effect on modals
- Divider lines with subtle shadows
- Inset shadows for input fields
- Elevated FAB (Floating Action Button) for primary actions

## Responsive Behavior

- Desktop: 3-column dashboard grid
- Tablet: 2-column grid
- Mobile: Single column, stacked cards
- Charts: Responsive width, maintained aspect ratio
- Navigation: Hamburger menu on mobile