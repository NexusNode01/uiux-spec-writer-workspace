# Skill: uiux-spec-packet

Purpose: Convert screenshot(s) + brief into an implementation-ready UI/UX specification packet for engineers.

## Intake Template (user should provide)
- Screenshot(s): <attach>
- Screen purpose:
- Primary user goal:
- Known issues / what to improve:
- Must keep / cannot change:
- Target stack + UI kit (if known): Next.js | React | Angular; Tailwind | PrimeNG | shadcn | MUI | HTML/CSS
- Responsive: desktop-only | desktop+mobile (breakpoints)

## If Missing Info
Ask only what blocks accuracy. Priority order:
1) Target stack/UI kit
2) Platform + breakpoints
3) Screen purpose + primary goal
4) Must-keep constraints

## Output Schema (always)
### 0) Assumptions + Open Questions
- Bullet any assumptions.
- Ask up to 3 questions.

### 1) UX Findings (ranked)
- [High] …
- [Med] …
- [Low] …

### 2) Component Map / Hierarchy
- Page
  - …

### 3) Layout Spec (implementation-ready)
- Container width / grid
- Key regions with exact padding/margins
- Alignment rules

### 4) Design Tokens (suggested)
- Spacing scale: 4/8/12/16/24/32/48
- Radius: …
- Typography: H1/H2/H3/body/small
- Color roles: bg/surface/text-muted/border/primary/danger/success/warn
- Shadow/elevation rules

### 5) Element Spec Table
For each element:
- Name
- Purpose
- Placement
- Size constraints
- Interactions + states (hover/active/focus/disabled/loading/empty/error)
- Copy
- Accessibility (label, focus order, keyboard)

### 6) Responsive Behavior
- What stacks/collapses at each breakpoint.

### 7) Accessibility Notes
- Contrast, focus visibility, landmarks, ARIA labeling.

### 8) Acceptance Checklist
- [ ] …

## Stack Mapping (optional section)
If stack is provided, include a short mapping list, e.g.:
- PrimeNG: p-card, p-toolbar, p-button, p-table…
- shadcn: Card, Button, Dialog, Tabs…
- MUI: Card, AppBar, Button, DataGrid…
