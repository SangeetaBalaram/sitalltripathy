# Sitall Tripathy - Website Specification

## 1. Project Overview

- **Project Name**: Sitall Tripathy - Energy Intelligence & Alignment Consultant
- **Project Type**: Single-page personal website
- **Core Functionality**: Professional landing page showcasing energy alignment services with clean, sophisticated design
- **Target Users**: Individuals seeking clarity, life alignment, and energy consulting

---

## 2. UI/UX Specification

### Layout Structure

**Page Sections (in order):**
1. Hero Section
2. My Story
3. Credentials & Formal Training
4. The Energy Intelligence Framework
5. Services
6. Session Format
7. What This Work Is Not
8. Final CTA Section
9. Footer

**Grid/Layout:**
- Max content width: 1100px centered
- Section padding: 100px vertical, 40px horizontal
- Card layouts use CSS Grid

**Responsive Breakpoints:**
- Desktop: 1024px+
- Tablet: 768px - 1023px
- Mobile: < 768px

### Visual Design

**Color Palette:**
- Background Primary: #FAF9F7 (warm off-white)
- Background Secondary: #F0EDE8 (light beige)
- Background Accent: #E8E4DE (soft grey-beige)
- Text Primary: #2D2A26 (warm charcoal)
- Text Secondary: #6B6560 (warm grey)
- Text Muted: #9A958F (light grey)
- Accent: #8B7D6B (muted brown/taupe)
- Border: #DDD8D0 (subtle warm grey)

**Typography:**
- Headings: "Cormorant Garamond", serif (elegant, distinctive)
- Body: "DM Sans", sans-serif (clean, modern)
- Font Sizes:
  - H1 (Hero): 72px desktop / 42px mobile
  - H2 (Section titles): 48px desktop / 32px mobile
  - H3 (Subsection): 28px desktop / 22px mobile
  - Body: 18px desktop / 16px mobile
  - Small: 14px

**Spacing System:**
- Section gap: 120px desktop / 80px mobile
- Element gap: 24px
- Card padding: 40px

**Visual Effects:**
- Subtle box shadows: 0 4px 30px rgba(0,0,0,0.04)
- Smooth transitions: 0.4s ease
- Thin elegant borders on cards
- No gradients, no images, clean lines only

### Components

**Navigation:**
- Fixed top navigation, transparent initially, white background on scroll
- Logo/name on left, nav links on right
- Mobile: hamburger menu

**Buttons:**
- Primary: #2D2A26 background, #FAF9F7 text, 16px padding, 4px border-radius
- Secondary: transparent with #2D2A26 border
- Hover: slight lift with shadow increase
- Button padding: 18px 36px

**Cards:**
- Background: #FFFFFF
- Border: 1px solid #DDD8D0
- Border-radius: 8px
- Padding: 40px
- Subtle hover: translateY(-4px) with shadow

**Section Dividers:**
- Thin horizontal line, centered, #DDD8D0 color

---

## 3. Functionality Specification

### Core Features

**Smooth Scroll Navigation:**
- Clicking nav links smoothly scrolls to corresponding section

**Scroll-based Nav Background:**
- Navigation background becomes solid on scroll

**Responsive Design:**
- Mobile hamburger menu
- Stacked layouts on mobile
- Adjusted font sizes and spacing

### User Interactions
- Hover effects on buttons and cards
- Smooth scroll behavior
- Mobile menu toggle

---

## 4. Acceptance Criteria

1. Page loads with all sections visible
2. Navigation links scroll to correct sections
3. All text content matches the provided copy exactly
4. Design uses only specified colors (no fantasy/crystal imagery)
5. Typography is elegant and readable
6. Mobile responsive at all breakpoints
7. Buttons have proper hover states
8. No horizontal scroll on any device width
