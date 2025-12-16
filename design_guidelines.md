# Skill4Career Design Guidelines

## Design Approach
**Reference-Based Strategy** drawing inspiration from:
- **Coursera/Udemy**: Course card layouts, lesson navigation, progress indicators
- **LinkedIn Learning**: Career-focused content presentation, skill badges
- **Linear**: Clean dashboard aesthetics, modern typography hierarchy
- **Notion**: Content organization, nested information architecture

## Typography System

**Primary Font**: Inter (via Google Fonts CDN)
**Secondary Font**: Poppins (for headings/emphasis)

Hierarchy:
- Hero Headlines: `text-5xl md:text-6xl font-bold` (Poppins)
- Section Headers: `text-3xl md:text-4xl font-semibold` (Poppins)
- Card Titles: `text-xl font-semibold` (Inter)
- Body Text: `text-base leading-relaxed` (Inter)
- Captions/Meta: `text-sm` (Inter)
- Buttons/CTAs: `text-base font-medium` (Inter)

## Layout System

**Spacing Primitives**: Use Tailwind units of 2, 4, 6, 8, 12, 16, 20, 24 consistently
- Component padding: `p-4` to `p-8`
- Section spacing: `py-12` to `py-24`
- Card gaps: `gap-6` to `gap-8`
- Container max-width: `max-w-7xl mx-auto px-4`

**Grid Patterns**:
- Course Cards: `grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6`
- Dashboard Stats: `grid-cols-2 md:grid-cols-4 gap-4`
- Lesson List: Single column with `space-y-4`

## Component Library

### Navigation
Top navbar with logo left, navigation center, user menu right. Include language switcher and theme toggle icons. On mobile: hamburger menu transitioning to full-screen overlay.

### Hero Section (Landing Page)
Full-width hero with background gradient treatment. Large headline emphasizing career transformation, subheadline about skill-to-job matching, dual CTAs ("Start Learning" + "Explore Courses"). Include hero image showing diverse students/professionals in learning environment.

### Course Cards
Rounded corners (`rounded-xl`), shadow on hover, course thumbnail image top, category badge overlay, title, instructor name with avatar, skill tags (pill-shaped), progress bar for enrolled courses, rating stars, enrollment count, prominent "Enroll" or "Continue" button.

### Career Dashboard
Grid layout with multiple panels:
- Job Match Card: Large card showing matched role, skill match percentage (circular progress), required vs acquired skills comparison (two-column checklist), readiness score gauge
- Salary Info Card: Estimated salary range, location filter
- Companies Hiring: Horizontal scrolling logos or cards
- Skill Gap Analyzer: Visual skill tree showing completed (filled) and needed (outlined) skills

### Learning Roadmap
Vertical or stepped horizontal timeline showing course progression. Use connecting lines between course nodes. Each node shows course thumbnail, title, status (completed/current/locked), estimated duration. Highlight current position with pulsing indicator.

### Progress Tracking
Linear progress bars with percentage labels. Circular progress indicators for overall completion. Lesson checklist with checkmark animations. Time-based milestones with badge icons.

### Doubt System
Chat-like interface with student questions left-aligned, instructor responses right-aligned. Include timestamps, user avatars, status badges (Pending/Answered). Floating "Ask Question" button with `+` icon.

### Analytics Dashboard
Card-based layout with charts (use Chart.js or Recharts):
- Line graph for learning streak
- Bar chart for time per course
- Pie chart for skill distribution
- Achievement badges grid

### Certificate Display
Modal or dedicated page with border frame, official logo, student name large, course title, completion date, unique certificate ID, instructor signatures, download/share buttons.

### Forms (Registration/Login)
Centered card on gradient background, generous padding (`p-8`), floating label inputs, password strength indicator, social login options (icons for Google/LinkedIn), error messages inline below fields, prominent submit button spanning full width.

### Instructor Course Creator
Multi-step form with progress indicator at top. Left sidebar showing course outline tree, main area for content editing. Drag-and-drop lesson reordering. Rich text editor for lesson content. Media upload zones with preview.

### Admin Panel
Sidebar navigation with user/course/analytics sections. Data tables with search/filter, action buttons (Edit/Delete), pagination. Modal overlays for quick actions.

## Images

**Hero Image**: Vibrant image of diverse students collaborating on laptops in modern learning space. Position right side of hero or as background with overlay. Use blur backdrop for text readability.

**Course Thumbnails**: Category-specific imagery (coding screens, design tools, business graphs). Consistent aspect ratio 16:9. 

**Job Role Icons**: Professional illustrations representing different career paths (developer, designer, analyst). Use throughout career dashboard.

**Empty States**: Friendly illustrations for no courses enrolled, no doubts submitted, no certificates yet.

**User Avatars**: Circular with default gradient backgrounds and initials if no photo.

## Animations

**Page Transitions**: Subtle fade-in on route change using Framer Motion (`initial={{ opacity: 0 }} animate={{ opacity: 1 }}`)

**Course Completion**: Confetti animation overlay, certificate modal slide-up with bounce effect

**Progress Updates**: Smooth fill animations for progress bars, number counting animations for statistics

**Card Interactions**: Lift on hover (`hover:translate-y-[-4px]`), shadow expansion

**Loading States**: Skeleton screens for course cards, pulsing placeholders

## Responsive Behavior

Mobile-first approach. Stack cards vertically on mobile, multi-column on desktop. Hide complex visualizations on small screens, show simplified versions. Collapsible sidebar for dashboards. Bottom navigation for mobile app feel on student dashboard.