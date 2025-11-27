# Design Guidelines: Fitness & Nutrition Web Application

## Design Approach
**System-Based Approach** drawing from Material Design principles with inspiration from leading fitness apps (MyFitnessPal, Strava, Nike Training Club). Focus on clarity, data visualization, and motivational user experience.

## Typography Hierarchy
- **Primary Font**: Inter or Manrope (Google Fonts) for UI elements, data, and forms
- **Accent Font**: Poppins for headings and motivational content
- **Scale**:
  - Hero Headlines: text-5xl to text-6xl, font-bold
  - Section Headers: text-3xl to text-4xl, font-semibold
  - Card Titles: text-xl, font-semibold
  - Body Text: text-base
  - Captions/Labels: text-sm, font-medium
  - Data/Stats: text-2xl to text-4xl, font-bold (tabular numbers)

## Layout System
**Spacing Units**: Tailwind primitives of 4, 6, 8, 12, 16, 20 for consistent rhythm
- Component padding: p-6 to p-8
- Section spacing: py-16 to py-24
- Card gaps: gap-6 to gap-8
- Container: max-w-7xl with px-6

## Page Structure

### Hero Section (Landing)
- Full-width hero with large background image showing fitness/health lifestyle
- Height: 85vh to 90vh
- Centered content with headline, subheadline, and primary CTA
- Overlay gradient for text readability
- CTA button with blurred background (backdrop-blur-md)
- Trust indicators below CTA: "Join 50,000+ members achieving their goals"

### Features Section
- 3-column grid (lg:grid-cols-3 md:grid-cols-2 grid-cols-1)
- Feature cards with icons, titles, and descriptions
- Icons: Use Heroicons via CDN
- Cards: Subtle borders, rounded-2xl, p-8
- Highlight key features: AI-Powered Plans, Personalized Nutrition, Custom Workouts

### User Onboarding Form
- Multi-step wizard layout (single column, max-w-2xl centered)
- Progress indicator at top showing steps 1-4
- Large form inputs with clear labels above (not placeholders)
- Input groups: Personal Data → Goals → Activity Level → Preferences
- Generous spacing between fields (space-y-6)
- Large, prominent "Generate My Plan" button

### Dashboard Layout
- Two-column layout (lg:grid-cols-3):
  - Main content area (col-span-2): Plans display
  - Sidebar (col-span-1): User stats, quick metrics
- Stats cards: Grid display showing BMI, Daily Calories, Weight Progress
- Use data visualization: Simple progress bars, percentage circles

### Meal Plan Display
- Card-based layout organized by meals
- Each meal card: 
  - Meal time header (Breakfast, Lunch, Dinner, Snacks)
  - Food items in list format
  - Nutritional breakdown (Calories, Protein, Carbs, Fats) in 4-column mini-grid
  - Preparation tips in expandable section
- Daily total summary card at bottom

### Exercise Routine Display
- Weekly calendar view (7-column grid for desktop, stacked for mobile)
- Each day card shows:
  - Day name header
  - Exercise list with sets/reps
  - Rest day indicator (if applicable)
  - Duration estimate
- Exercise details: Icon + Name + Sets x Reps format

## Component Library

### Navigation
- Fixed top navbar with logo left, navigation center, user profile right
- Transparent on hero, solid white/background on scroll
- Mobile: Hamburger menu

### Buttons
- Primary CTA: Large (px-8 py-4), rounded-full, font-semibold
- Secondary: Outlined, rounded-full
- On images: backdrop-blur-md background
- No custom hover states (use framework defaults)

### Cards
- Base style: rounded-2xl, border, p-6 to p-8
- Stat cards: Large number display, label below, icon accent
- Plan cards: Header section, content section, action footer
- Hover: Subtle lift effect (transform translateY)

### Form Inputs
- Height: h-12 to h-14
- Rounded: rounded-lg
- Labels: text-sm font-medium, mb-2
- Focus states: Ring emphasis
- Error states: Red border + message below

### Data Visualization
- Progress bars: Rounded-full, height h-3, percentage fill
- Metric circles: SVG-based circular progress
- Charts: Use Chart.js for weight tracking graphs

## Images

### Hero Image
Large, inspiring fitness/nutrition lifestyle image showing active individuals, healthy meals, or fitness environment. Should convey motivation and wellness. Place as background with overlay gradient (from-black/60 to-transparent).

### Feature Section Icons
Use Heroicons for: Scale icon (nutrition), Lightning bolt (energy), Chart bar (progress), Heart (wellness), Dumbbell representation, Calendar (planning).

## Accessibility
- Consistent form input implementation across all forms
- Clear focus states on all interactive elements
- Sufficient contrast ratios for all text
- Keyboard navigation support
- ARIA labels for data visualizations

## Responsive Behavior
- Mobile: Single column stacks, full-width cards
- Tablet: 2-column grids where appropriate
- Desktop: 3-column maximum for card grids
- Form wizard: Always centered single column
- Dashboard: Sidebar stacks below main content on mobile