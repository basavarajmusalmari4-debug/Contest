# Design Guidelines: LIS Algorithm Visualizer with Police-Chase Theme

## Design Approach

**Selected Approach**: Hybrid - Material Design System foundation with custom gaming/animation elements for the police-chase narrative

**Justification**: This educational tool requires clear information architecture and standard controls (Material Design) while incorporating playful, narrative-driven animations (custom gaming elements) to make algorithm learning engaging.

**Key Design Principles**:
- Clarity First: Algorithm steps must be immediately understandable
- Narrative Integration: Police-chase theme woven throughout without overwhelming functionality
- Progressive Disclosure: Complex information revealed through interaction
- Performance Feedback: Visual confirmation at every step

## Core Design Elements

### A. Typography

**Primary Font**: 'Fira Code' (Google Fonts) - monospace for code display and technical elements
**Secondary Font**: 'Inter' (Google Fonts) - sans-serif for UI labels and descriptions

**Hierarchy**:
- Page Title: 2.5rem, bold, tracking-tight
- Section Headers: 1.5rem, semibold
- Algorithm Status: 1.25rem, medium (updates during animation)
- Code Display: 0.875rem, regular, monospace
- UI Labels: 0.875rem, medium
- Metrics/Numbers: 1rem, tabular-nums for alignment
- Button Text: 0.875rem, medium, uppercase tracking

### B. Layout System

**Spacing Primitives**: Tailwind units of 2, 4, 8, 16 (p-2, h-8, m-4, gap-16)

**Grid Structure**:
- Main container: max-w-7xl centered
- Two-column layout on desktop (60/40 split): Visualization area | Controls & Code panel
- Single column stack on mobile with visualization priority
- Fixed header with problem title and metrics bar
- Bottom control panel with play/pause/step controls

**Section Padding**: py-8 mobile, py-16 desktop

### C. Component Library

#### Navigation & Header
- Fixed top bar with problem title "Time Weaver's Thread"
- Real-time metrics display (steps executed, time complexity indicator)
- GitHub link and reset button in top-right

#### Input Interface
- Prominent input card at page top
- Large textarea for sequence input with monospace font
- Example test cases as clickable chips below input
- Validation messaging inline with animated checkmark/error icons
- "Weave Thread" primary action button (large, prominent)

#### Visualization Canvas
**Main Animation Stage**:
- Full-width card with subtle border
- Elements displayed as stylized "police car" icons with numbers inside
- Chase path: horizontal track showing sequence flow
- Binary search visualization: vertical "investigation board" showing tail array positions
- Active comparison highlighted with spotlight effect
- Lockup area: dedicated zone at bottom showing captured LIS elements in "cells"

**Animation States**:
1. Initial: Elements idle on track
2. Searching: Police car icon moves along sequence (pulsing blue lights)
3. Comparing: Two elements face each other with comparison operator between
4. Found: Element glows, moves to lockup with satisfying "lock click" animation
5. Complete: Golden thread connects all lockup elements with particle trail

#### Control Panel
- Play/Pause toggle (icon button, large touch target)
- Step Forward/Backward buttons
- Speed slider (1x to 4x) with labeled ticks
- Reset button
- Algorithm step indicator (e.g., "Step 5/12: Comparing elements...")

#### Code Display Panel
**Tabbed Interface**:
- Tab 1: C++ Implementation (syntax highlighted)
- Tab 2: Algorithm Explanation (prose with diagrams)
- Active line highlighting synchronized with animation state
- Line numbers in gutter

**Features**:
- Copy code button in top-right
- Collapsible on mobile to maximize visualization space

#### Results Display
- Large result card appearing after completion
- LIS length displayed prominently (3rem size)
- "CHRONO THREADS WOVEN" message with triumphant styling
- Visual representation of final LIS sequence
- Complexity achieved badge (O(n log n) checkmark)

#### Metrics Dashboard
- Small cards showing:
  - Total comparisons made
  - Binary search operations
  - Array size
  - Execution time (simulated)
- Update in real-time during animation

### D. Animations & Motion

**Timing Function**: ease-in-out for most, ease-out for attention-grabbing moments

**Police Chase Animations**:
- Police car movement: 0.8s transition along track with slight bounce
- Siren lights: 0.3s pulse loop when active
- Chase acceleration: scale(1.1) when approaching comparison
- Comparison state: 0.5s glow pulse between elements
- Capture animation: 1s sequence (spotlight → shrink → move to lockup → lock slam)
- Lockup bars: staggered appearance 0.2s each

**Binary Search Visualization**:
- Tail array pointer: 0.6s smooth movement
- Position highlight: 0.4s fade in/out
- Insert operation: element slides into position over 0.7s

**Thread Glow Effect** (Final LIS):
- Golden particle trail: 2s animation along connecting line
- Pulse effect: 1.5s loop on LIS elements
- Entrance: staggered reveal 0.3s per element

**Interactive Feedback**:
- Button hover: lift effect (translateY -2px) 0.2s
- Button press: scale(0.98) 0.1s
- Input focus: border glow 0.3s
- Card hover: subtle shadow increase 0.3s

**Performance**:
- Use transform and opacity only for animations
- GPU acceleration via transform3d where needed
- Disable animations on mobile if performance degrades

## Component Enrichment

**Header Enhancements**:
- Animated badge "Live Demo" in corner
- Breadcrumb showing "DSA Contest > LIS Problem"
- Timer showing elapsed demo time

**Input Card Additions**:
- Format hint text: "Space-separated integers (e.g., 10 9 2 5 3 7)"
- Character count showing input length vs max
- Quick action: "Generate Random Sequence" button

**Footer Elements**:
- Mini-tutorial link: "How does this work?"
- Share button for results
- GitHub star count badge (if applicable)
- Credits section with algorithm complexity reference

**Easter Eggs** (Subtle):
- Clicking lockup bars after completion plays satisfying "clang" sound
- Double-clicking police car during animation shows badge number
- Konami code unlocks "Matrix mode" visualization alternative

## Accessibility & Responsive Design

- Keyboard navigation: Tab through all controls, Space/Enter to activate
- Arrow keys control step forward/backward when controls focused
- Screen reader announcements for algorithm steps
- Pause button always accessible (never hidden)
- Reduced motion mode: disable chase animations, show state transitions only
- Mobile: Stack layout, collapsible code panel, simplified animations
- Touch targets minimum 44px

## Images

**No hero image required** - This is a functional tool, not a marketing page.

**Icon Library**: Heroicons via CDN for UI controls (play, pause, code, reset, etc.)

**Custom Illustrations**:
- Police car icon: Simple geometric design with lights (SVG)
- Lockup cell: Minimal jail bar pattern (SVG)
- Thread/glow particle: Small circular gradient (CSS)