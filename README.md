# WATERFALL v2
## Engineering Excellence Standard

```
Classification:  Internal Engineering Standard
Release:         1.0.0 (Production)
Document:        WATERFALL v2
Stack:           Next.js 15+ / React 19+ / TypeScript 5+
Quality Target:  Production-grade, award-worthy
Design System:   Material Design 3 (Google)
```

---

## FOREWORD: WHY "WATERFALL"?

### The Irony is Intentional

In software engineering, "Waterfall" traditionally refers to the sequential development methodology introduced by Winston Royce in 1970—a rigid, phase-by-phase approach where requirements flow downward like a waterfall: Requirements → Design → Implementation → Verification → Maintenance. For decades, this methodology was criticized for its inflexibility, its inability to accommodate change, and its assumption that perfect requirements could be captured upfront.

**This document is not that.**

We chose the name WATERFALL deliberately, as a reclamation. Where the original methodology was rigid, this standard is principled. Where the original assumed perfection, this standard enforces quality through iteration. Where the original resisted change, this standard embraces evolution within guardrails.

### Why v2?

WATERFALL v1 was an internal experiment—a collection of best practices, tribal knowledge, and hard-won lessons accumulated across dozens of production applications. It was useful but inconsistent, comprehensive but disorganized, and existed primarily in engineers' heads rather than in documentation.

WATERFALL v2 is the formalization. It represents a complete rewrite that:

1. **Codifies industry standards** rather than inventing proprietary approaches. Every design decision traces to an authoritative source: W3C, Google, OWASP, IETF, or established thought leaders.

2. **Adopts Material Design 3** as the singular design system, eliminating the "design by committee" problem where every project reinvented typography scales, color systems, and spacing rules.

3. **Prioritizes enforcement over suggestion.** The original WATERFALL was advisory. This version is mandatory. Code that doesn't meet this standard doesn't ship.

4. **Embraces modern tooling.** Next.js 15, React 19, TypeScript 5.5+, and the latest stable versions of every dependency.

### The Philosophy

The traditional Waterfall methodology failed because it optimized for predictability over adaptability. WATERFALL v2 succeeds because it optimizes for quality over speed—with the understanding that quality ultimately produces speed.

When every engineer shares the same mental model for typography, the same color tokens, the same component patterns, and the same security practices, cognitive overhead disappears. Decisions that previously required meetings now require only reference to this document.

**This is not bureaucracy. This is liberation through constraint.**

The 32 incorporated standards in this document represent humanity's best current thinking on accessibility, security, performance, and design. By standing on these shoulders, we free ourselves to solve the problems that actually matter: the unique challenges of our products and the needs of our users.

---

# PART I: FOUNDATION

## 1.0 THE STANDARD

This document defines the engineering standard for building production applications. Code that does not meet this standard does not ship.

**The Prime Directive:**
```
QUALITY = INTENTION × CRAFT × RESTRAINT
```

- **Intention**: Every element exists for a reason you can articulate
- **Craft**: Every element is executed at the highest level
- **Restraint**: Nothing exists that doesn't need to

### Incorporated Standards

This framework enforces the following industry standards:

| Domain | Standard | Version | Authority |
|--------|----------|---------|-----------|
| **Design System** | **Material Design 3** | **Latest** | **Google** |
| Accessibility | WCAG | 2.2 AA | W3C |
| Accessibility | ARIA APG | Latest | W3C WAI |
| Performance | Core Web Vitals | 2024 | Google |
| Security | OWASP Top 10 | 2021 | OWASP Foundation |
| Security | Content Security Policy | Level 3 | W3C |
| Security | Secret Management | git-secrets | AWS Labs |
| Privacy | Privacy by Design | GDPR Art. 25 | EU GDPR |
| Architecture | 12-Factor App | 1.0 | Heroku (Adam Wiggins) |
| Architecture | ADRs | MADR 3.0 | adr.github.io |
| Documentation | Diátaxis | Latest | Daniele Procida |
| API Documentation | OpenAPI | 3.1 | OpenAPI Initiative |
| API Errors | Problem Details | RFC 9457 | IETF |
| API Lifecycle | Sunset Header | RFC 8594 | IETF |
| API Performance | Rate Limiting | Token Bucket | Industry Standard |
| Reliability | SLI/SLO/SLA | SRE Book | Google |
| PWA | Web App Manifest | Latest | W3C |
| Observability | OpenTelemetry | Latest | CNCF |
| Date/Time | ISO 8601 | 2019 | ISO |
| Internationalization | BCP 47 | RFC 5646 | IETF |
| Commits | Conventional Commits | 1.0.0 | conventionalcommits.org |
| Versioning | Semantic Versioning | 2.0.0 | semver.org |
| Changelog | Keep a Changelog | 1.1.0 | keepachangelog.com |
| Deployment | Feature Flags | Martin Fowler | ThoughtWorks |
| SEO | Schema.org | Latest | Google/Microsoft/Yahoo |
| TypeScript | Strict Mode | 5.0+ | Microsoft |
| Testing | Testing Library Principles | Latest | Kent C. Dodds |

**Note:** Material Design 3 (M3) is the foundational design system for this framework. All visual design decisions—typography, color, shape, motion, and elevation—must align with M3 specifications.

---

## 1.1 THE LAWS

These are inviolable. No exceptions. No "just this once."

### LAW 1: WIRING
```
A component does not exist until it is imported and rendered.
```
- Never create orphan files
- Every component must be immediately integrated into the application tree
- Deliver working, connected code—not fragments

### LAW 2: CONTRACTS FIRST
```
Define the interface before the implementation.
```
- Types before code
- Props before components
- Schema before API
- The contract is the source of truth

### LAW 3: TYPE SOVEREIGNTY
```
TypeScript is the source of truth.
```
- `strict: true` always
- `any` never—use `unknown` and narrow
- `@ts-ignore` never
- If TypeScript complains, the code is wrong

### LAW 4: ACCESSIBILITY (WCAG 2.2 AA)
```
If it cannot be used with a keyboard, it cannot be used.
```

**WCAG 2.2 AA Compliance (Mandatory):**

```
PERCEIVABLE
├─ 1.1.1  Non-text content has text alternatives
├─ 1.2.1  Audio/video has captions or transcripts
├─ 1.3.1  Info and relationships programmatically determinable
├─ 1.3.2  Meaningful sequence preserved
├─ 1.3.3  Instructions don't rely solely on sensory characteristics
├─ 1.4.1  Color is not sole means of conveying information
├─ 1.4.2  Audio control available for auto-playing sounds
├─ 1.4.3  Contrast ratio ≥4.5:1 (text), ≥3:1 (large text)
├─ 1.4.4  Text resizable to 200% without loss
├─ 1.4.5  Images of text avoided (except logos)
├─ 1.4.10 Content reflows at 320px (no horizontal scroll)
├─ 1.4.11 Non-text contrast ≥3:1 (UI components, graphics)
├─ 1.4.12 Text spacing adjustable without loss
└─ 1.4.13 Hover/focus content dismissible, hoverable, persistent

OPERABLE
├─ 2.1.1  All functionality keyboard accessible
├─ 2.1.2  No keyboard traps
├─ 2.1.4  Single-key shortcuts can be disabled/remapped
├─ 2.2.1  Time limits adjustable (if any)
├─ 2.2.2  Moving content can be paused/stopped
├─ 2.3.1  No content flashes >3 times per second
├─ 2.4.1  Skip navigation link provided
├─ 2.4.2  Pages have descriptive titles
├─ 2.4.3  Focus order logical and meaningful
├─ 2.4.4  Link purpose clear from context
├─ 2.4.5  Multiple ways to find pages
├─ 2.4.6  Headings and labels descriptive
├─ 2.4.7  Focus indicator visible
├─ 2.4.11 Focus not obscured by other content
├─ 2.5.1  Pointer gestures have single-pointer alternative
├─ 2.5.2  Pointer cancellation supported
├─ 2.5.3  Accessible name matches visible label
├─ 2.5.4  Motion-triggered functions have alternatives
└─ 2.5.8  Target size ≥24x24px (44x44px recommended)

UNDERSTANDABLE
├─ 3.1.1  Page language identified in HTML
├─ 3.1.2  Language changes marked in content
├─ 3.2.1  Focus doesn't trigger context change
├─ 3.2.2  Input doesn't trigger unexpected context change
├─ 3.2.3  Navigation consistent across pages
├─ 3.2.4  Components identified consistently
├─ 3.3.1  Errors identified and described
├─ 3.3.2  Labels and instructions provided
├─ 3.3.3  Error suggestions provided
├─ 3.3.4  Error prevention on legal/financial submissions
└─ 3.3.8  Accessible authentication (no cognitive tests)

ROBUST
├─ 4.1.2  Name, role, value programmatically determinable
└─ 4.1.3  Status messages announced without focus change
```

**Implementation Checklist:**
```
Every interactive element:
□ Focusable via keyboard
□ Has visible focus indicator (2px+ outline, 3:1 contrast)
□ Operable via Enter/Space
□ Has accessible name (visible text, aria-label, or aria-labelledby)

Every image:
□ Has alt text (descriptive) or alt="" (decorative)
□ Complex images have extended description

Every form:
□ Labels associated with inputs (htmlFor/id)
□ Required fields indicated (aria-required)
□ Errors linked to fields (aria-describedby)
□ Error state indicated (aria-invalid)

Every page:
□ Has descriptive <title>
□ Has skip link to main content
□ Has logical heading hierarchy (h1 → h2 → h3)
□ Has lang attribute on <html>

Every animation:
□ Respects prefers-reduced-motion
□ Can be paused if auto-playing
□ Duration <5 seconds or has stop control
```

### ARIA Authoring Practices Guide (APG)

The W3C ARIA APG provides design patterns for accessible custom widgets. Follow these patterns when building interactive components.

**APG Pattern Reference:**

```
WIDGET PATTERNS
═══════════════════════════════════════════════════════════════

DISCLOSURE (Expandable sections)
─────────────────────────────────────────────────────────────
Role:           button (trigger)
States:         aria-expanded="true|false"
Keyboard:       Enter/Space toggles, Tab moves focus
Example:        FAQ accordions, collapsible panels

DIALOG (Modal)
─────────────────────────────────────────────────────────────
Role:           dialog + aria-modal="true"
Labels:         aria-labelledby (title), aria-describedby (content)
Focus:          Trap focus inside, return on close
Keyboard:       Escape closes, Tab cycles through focusables

TABS
─────────────────────────────────────────────────────────────
Roles:          tablist, tab, tabpanel
Selection:      aria-selected="true" on active tab
Association:    aria-controls (tab→panel), aria-labelledby (panel→tab)
Keyboard:       Arrow keys move between tabs, Tab to content

MENU
─────────────────────────────────────────────────────────────
Roles:          menu/menubar, menuitem
States:         aria-expanded (submenus), aria-haspopup
Keyboard:       Arrows navigate, Enter selects, Escape closes

COMBOBOX (Autocomplete)
─────────────────────────────────────────────────────────────
Role:           combobox + listbox
States:         aria-expanded, aria-activedescendant
Association:    aria-controls (input→listbox)
Keyboard:       Arrows navigate, Enter selects, Escape closes

LISTBOX (Select)
─────────────────────────────────────────────────────────────
Roles:          listbox, option
States:         aria-selected, aria-checked (multi-select)
Keyboard:       Arrows navigate, Space toggles, Enter confirms

SLIDER
─────────────────────────────────────────────────────────────
Role:           slider
Attributes:     aria-valuemin, aria-valuemax, aria-valuenow
Labels:         aria-valuetext (human-readable value)
Keyboard:       Arrows adjust, Home/End for min/max

TOOLTIP
─────────────────────────────────────────────────────────────
Role:           tooltip
Association:    aria-describedby on trigger
Behavior:       Shows on focus/hover, hides on Escape
Note:           Don't put interactive content in tooltips

TREE VIEW
─────────────────────────────────────────────────────────────
Roles:          tree, treeitem, group
States:         aria-expanded, aria-selected
Keyboard:       Arrows navigate, Enter expands/selects
```

**Keyboard Interaction Patterns:**

```typescript
// Example: Disclosure component
function Disclosure({ title, children }) {
  const [isOpen, setIsOpen] = useState(false);
  const contentId = useId();

  return (
    <div>
      <button
        onClick={() => setIsOpen(!isOpen)}
        aria-expanded={isOpen}
        aria-controls={contentId}
      >
        {title}
      </button>
      <div
        id={contentId}
        role="region"
        hidden={!isOpen}
      >
        {children}
      </div>
    </div>
  );
}

// Example: Keyboard navigation for tabs
function Tabs({ tabs }) {
  const [activeIndex, setActiveIndex] = useState(0);
  
  function handleKeyDown(e: KeyboardEvent, index: number) {
    switch (e.key) {
      case 'ArrowRight':
        setActiveIndex((index + 1) % tabs.length);
        break;
      case 'ArrowLeft':
        setActiveIndex((index - 1 + tabs.length) % tabs.length);
        break;
      case 'Home':
        setActiveIndex(0);
        break;
      case 'End':
        setActiveIndex(tabs.length - 1);
        break;
    }
  }

  return (
    <div role="tablist">
      {tabs.map((tab, i) => (
        <button
          key={tab.id}
          role="tab"
          aria-selected={i === activeIndex}
          aria-controls={`panel-${tab.id}`}
          tabIndex={i === activeIndex ? 0 : -1}
          onKeyDown={(e) => handleKeyDown(e, i)}
        >
          {tab.label}
        </button>
      ))}
    </div>
  );
}
```

**APG Compliance Checklist:**

```
□ Use native HTML elements first (<button>, <select>, <dialog>)
□ Only use ARIA when HTML semantics are insufficient
□ Follow APG keyboard patterns exactly
□ Manage focus appropriately (trap in modals, restore on close)
□ Announce state changes to screen readers
□ Test with actual assistive technology
```

### LAW 5: PERFORMANCE (Core Web Vitals 2024)
```
Core Web Vitals are requirements, not goals.
```

**Google Core Web Vitals Thresholds (Mandatory):**

```
METRIC          GOOD        NEEDS WORK    POOR
─────────────────────────────────────────────────
LCP             ≤2.5s       ≤4.0s         >4.0s
INP             ≤200ms      ≤500ms        >500ms
CLS             ≤0.1        ≤0.25         >0.25
─────────────────────────────────────────────────

Supporting Metrics (Recommended):
FCP             ≤1.8s       ≤3.0s         >3.0s
TTFB            ≤800ms      ≤1800ms       >1800ms
TBT             ≤200ms      ≤600ms        >600ms
```

**Measurement:**
- Use 75th percentile (p75) across real user data
- Measure mobile AND desktop separately
- Field data (CrUX) is source of truth for ranking

**LCP Optimization:**
```
□ Preload LCP image: <link rel="preload" as="image">
□ Use priority={true} on hero images
□ Serve images in WebP/AVIF format
□ Size images appropriately (use sizes attribute)
□ Minimize server response time (TTFB <800ms)
□ Remove render-blocking resources
□ Preconnect to required origins
```

**INP Optimization:**
```
□ Break up long tasks (>50ms)
□ Yield to main thread during heavy work
□ Minimize JavaScript bundle size
□ Use web workers for heavy computation
□ Debounce/throttle event handlers
□ Avoid layout thrashing (batch DOM reads/writes)
```

**CLS Optimization:**
```
□ Always include width/height on images
□ Reserve space for dynamic content
□ Avoid inserting content above existing content
□ Use transform for animations (not top/left/width/height)
□ Preload fonts with font-display: optional or swap
□ Avoid FOIT/FOUT with proper font loading
```

**Lighthouse Targets:**
```
Performance:     ≥90
Accessibility:   =100 (mandatory)
Best Practices:  ≥90
SEO:             ≥90
```

If your implementation cannot meet these thresholds, simplify until it can.

---

## 1.2 THE METHODOLOGY

### Phase 1: UNDERSTAND
Before any code:
- What is the user trying to accomplish?
- What should the experience feel like?
- What is the ONE thing this must do brilliantly?
- What is explicitly out of scope?

If you can't answer these, stop and clarify.

### Phase 2: DESIGN
- Select tools from the Approved Registry
- Define the component architecture
- Identify the data flow
- Map the user journey

### Phase 3: RESEARCH
Before implementing anything you're not 100% certain about:
- Read the official documentation
- Understand the intended usage pattern
- Identify common pitfalls
- Verify information is current

### Phase 4: IMPLEMENT
```
1. Define types (contract)
2. Create structure (skeleton)
3. Implement logic (function)
4. Add resilience (errors)
5. Wire to parent (integration)
```

### Phase 5: VERIFY
- Types compile
- Component renders
- All states work (default, hover, focus, active, disabled, loading, error, empty)
- Keyboard navigation complete
- Performance budget maintained

### Phase 6: POLISH
- Motion refined (custom easing, intentional timing)
- Micro-interactions complete
- Edge cases handled
- The last 10% is done

---

# PART II: DESIGN SYSTEM

## 2.0 THE VISUAL LANGUAGE

Great interfaces share common traits: clear hierarchy, intentional spacing, restrained color, and typography that does the heavy lifting. This section defines how to think about these elements.

---

## 2.1 TYPOGRAPHY (Material Design 3)

Typography is 90% of design. Material Design 3 defines a systematic type scale with 15 tokens organized into 5 roles.

### M3 Type Scale (15 Tokens)

```
MATERIAL DESIGN 3 TYPOGRAPHY TOKENS
═══════════════════════════════════════════════════════════════

DISPLAY (For heroes and large headlines - decorative, expressive)
─────────────────────────────────────────────────────────────
Token             Size    Weight    Line Height   Tracking
display-large     57px    400       64px          -0.25px
display-medium    45px    400       52px          0
display-small     36px    400       44px          0

HEADLINE (For high-emphasis, short text - section headers)
─────────────────────────────────────────────────────────────
Token             Size    Weight    Line Height   Tracking
headline-large    32px    400       40px          0
headline-medium   28px    400       36px          0
headline-small    24px    400       32px          0

TITLE (For medium-emphasis text - card titles, list items)
─────────────────────────────────────────────────────────────
Token             Size    Weight    Line Height   Tracking
title-large       22px    400       28px          0
title-medium      16px    500       24px          0.15px
title-small       14px    500       20px          0.1px

BODY (For longer passages of text - paragraphs, descriptions)
─────────────────────────────────────────────────────────────
Token             Size    Weight    Line Height   Tracking
body-large        16px    400       24px          0.5px
body-medium       14px    400       20px          0.25px
body-small        12px    400       16px          0.4px

LABEL (For utilitarian text - buttons, tabs, captions)
─────────────────────────────────────────────────────────────
Token             Size    Weight    Line Height   Tracking
label-large       14px    500       20px          0.1px
label-medium      12px    500       16px          0.5px
label-small       11px    500       16px          0.5px
```

### CSS Custom Properties (M3 Type Scale)

```css
:root {
  /* M3 Reference Typefaces */
  --md-ref-typeface-brand: 'Roboto', system-ui, sans-serif;
  --md-ref-typeface-plain: 'Roboto', system-ui, sans-serif;
  
  /* Display */
  --md-sys-typescale-display-large-size: 57px;
  --md-sys-typescale-display-large-line-height: 64px;
  --md-sys-typescale-display-large-weight: 400;
  --md-sys-typescale-display-large-tracking: -0.25px;
  
  --md-sys-typescale-display-medium-size: 45px;
  --md-sys-typescale-display-medium-line-height: 52px;
  --md-sys-typescale-display-medium-weight: 400;
  --md-sys-typescale-display-medium-tracking: 0;
  
  --md-sys-typescale-display-small-size: 36px;
  --md-sys-typescale-display-small-line-height: 44px;
  --md-sys-typescale-display-small-weight: 400;
  --md-sys-typescale-display-small-tracking: 0;
  
  /* Headline */
  --md-sys-typescale-headline-large-size: 32px;
  --md-sys-typescale-headline-large-line-height: 40px;
  --md-sys-typescale-headline-large-weight: 400;
  
  --md-sys-typescale-headline-medium-size: 28px;
  --md-sys-typescale-headline-medium-line-height: 36px;
  --md-sys-typescale-headline-medium-weight: 400;
  
  --md-sys-typescale-headline-small-size: 24px;
  --md-sys-typescale-headline-small-line-height: 32px;
  --md-sys-typescale-headline-small-weight: 400;
  
  /* Title */
  --md-sys-typescale-title-large-size: 22px;
  --md-sys-typescale-title-large-line-height: 28px;
  --md-sys-typescale-title-large-weight: 400;
  
  --md-sys-typescale-title-medium-size: 16px;
  --md-sys-typescale-title-medium-line-height: 24px;
  --md-sys-typescale-title-medium-weight: 500;
  --md-sys-typescale-title-medium-tracking: 0.15px;
  
  --md-sys-typescale-title-small-size: 14px;
  --md-sys-typescale-title-small-line-height: 20px;
  --md-sys-typescale-title-small-weight: 500;
  --md-sys-typescale-title-small-tracking: 0.1px;
  
  /* Body */
  --md-sys-typescale-body-large-size: 16px;
  --md-sys-typescale-body-large-line-height: 24px;
  --md-sys-typescale-body-large-weight: 400;
  --md-sys-typescale-body-large-tracking: 0.5px;
  
  --md-sys-typescale-body-medium-size: 14px;
  --md-sys-typescale-body-medium-line-height: 20px;
  --md-sys-typescale-body-medium-weight: 400;
  --md-sys-typescale-body-medium-tracking: 0.25px;
  
  --md-sys-typescale-body-small-size: 12px;
  --md-sys-typescale-body-small-line-height: 16px;
  --md-sys-typescale-body-small-weight: 400;
  --md-sys-typescale-body-small-tracking: 0.4px;
  
  /* Label */
  --md-sys-typescale-label-large-size: 14px;
  --md-sys-typescale-label-large-line-height: 20px;
  --md-sys-typescale-label-large-weight: 500;
  --md-sys-typescale-label-large-tracking: 0.1px;
  
  --md-sys-typescale-label-medium-size: 12px;
  --md-sys-typescale-label-medium-line-height: 16px;
  --md-sys-typescale-label-medium-weight: 500;
  --md-sys-typescale-label-medium-tracking: 0.5px;
  
  --md-sys-typescale-label-small-size: 11px;
  --md-sys-typescale-label-small-line-height: 16px;
  --md-sys-typescale-label-small-weight: 500;
  --md-sys-typescale-label-small-tracking: 0.5px;
}
```

### TypeScript Type System (M3)

```typescript
// types/typography.ts

type M3TypeRole = 'display' | 'headline' | 'title' | 'body' | 'label';
type M3TypeScale = 'large' | 'medium' | 'small';
type M3TypeToken = `${M3TypeRole}-${M3TypeScale}`;

interface M3TypeStyle {
  fontSize: string;
  lineHeight: string;
  fontWeight: 400 | 500;
  letterSpacing: string;
}

const m3TypeScale: Record<M3TypeToken, M3TypeStyle> = {
  'display-large':   { fontSize: '57px', lineHeight: '64px', fontWeight: 400, letterSpacing: '-0.25px' },
  'display-medium':  { fontSize: '45px', lineHeight: '52px', fontWeight: 400, letterSpacing: '0' },
  'display-small':   { fontSize: '36px', lineHeight: '44px', fontWeight: 400, letterSpacing: '0' },
  'headline-large':  { fontSize: '32px', lineHeight: '40px', fontWeight: 400, letterSpacing: '0' },
  'headline-medium': { fontSize: '28px', lineHeight: '36px', fontWeight: 400, letterSpacing: '0' },
  'headline-small':  { fontSize: '24px', lineHeight: '32px', fontWeight: 400, letterSpacing: '0' },
  'title-large':     { fontSize: '22px', lineHeight: '28px', fontWeight: 400, letterSpacing: '0' },
  'title-medium':    { fontSize: '16px', lineHeight: '24px', fontWeight: 500, letterSpacing: '0.15px' },
  'title-small':     { fontSize: '14px', lineHeight: '20px', fontWeight: 500, letterSpacing: '0.1px' },
  'body-large':      { fontSize: '16px', lineHeight: '24px', fontWeight: 400, letterSpacing: '0.5px' },
  'body-medium':     { fontSize: '14px', lineHeight: '20px', fontWeight: 400, letterSpacing: '0.25px' },
  'body-small':      { fontSize: '12px', lineHeight: '16px', fontWeight: 400, letterSpacing: '0.4px' },
  'label-large':     { fontSize: '14px', lineHeight: '20px', fontWeight: 500, letterSpacing: '0.1px' },
  'label-medium':    { fontSize: '12px', lineHeight: '16px', fontWeight: 500, letterSpacing: '0.5px' },
  'label-small':     { fontSize: '11px', lineHeight: '16px', fontWeight: 500, letterSpacing: '0.5px' },
};
```

### M3 Typography Role Semantics

```
WHEN TO USE EACH ROLE
═══════════════════════════════════════════════════════════════

DISPLAY
─────────────────────────────────────────────────────────────
Use for:     Hero sections, marketing headlines, splash screens
Don't use:   Long text, small viewports without scaling
Example:     "Welcome to the App" on landing page

HEADLINE
─────────────────────────────────────────────────────────────
Use for:     Page titles, section headers, high-emphasis short text
Don't use:   Long passages, body content
Example:     "Settings", "Your Profile", "Recent Activity"

TITLE
─────────────────────────────────────────────────────────────
Use for:     Card titles, list item titles, dialog titles
Don't use:   Page-level headers, body content
Example:     "John Doe" in contact card, "Meeting Notes" in list

BODY
─────────────────────────────────────────────────────────────
Use for:     Paragraphs, descriptions, long-form content
Don't use:   Buttons, labels, headers
Example:     Article content, product descriptions, help text

LABEL
─────────────────────────────────────────────────────────────
Use for:     Buttons, tabs, captions, input labels, badges
Don't use:   Long text, headers
Example:     "Submit", "Cancel", "12 items", form field labels
```

### Tailwind CSS Typography Classes (M3-Aligned)

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      fontSize: {
        // M3 Type Scale
        'display-large':  ['57px', { lineHeight: '64px', letterSpacing: '-0.25px', fontWeight: '400' }],
        'display-medium': ['45px', { lineHeight: '52px', letterSpacing: '0', fontWeight: '400' }],
        'display-small':  ['36px', { lineHeight: '44px', letterSpacing: '0', fontWeight: '400' }],
        'headline-large': ['32px', { lineHeight: '40px', letterSpacing: '0', fontWeight: '400' }],
        'headline-medium':['28px', { lineHeight: '36px', letterSpacing: '0', fontWeight: '400' }],
        'headline-small': ['24px', { lineHeight: '32px', letterSpacing: '0', fontWeight: '400' }],
        'title-large':    ['22px', { lineHeight: '28px', letterSpacing: '0', fontWeight: '400' }],
        'title-medium':   ['16px', { lineHeight: '24px', letterSpacing: '0.15px', fontWeight: '500' }],
        'title-small':    ['14px', { lineHeight: '20px', letterSpacing: '0.1px', fontWeight: '500' }],
        'body-large':     ['16px', { lineHeight: '24px', letterSpacing: '0.5px', fontWeight: '400' }],
        'body-medium':    ['14px', { lineHeight: '20px', letterSpacing: '0.25px', fontWeight: '400' }],
        'body-small':     ['12px', { lineHeight: '16px', letterSpacing: '0.4px', fontWeight: '400' }],
        'label-large':    ['14px', { lineHeight: '20px', letterSpacing: '0.1px', fontWeight: '500' }],
        'label-medium':   ['12px', { lineHeight: '16px', letterSpacing: '0.5px', fontWeight: '500' }],
        'label-small':    ['11px', { lineHeight: '16px', letterSpacing: '0.5px', fontWeight: '500' }],
      },
    },
  },
};
```

### Line Length / Measure (Research-Backed)

Based on readability research (optimal reading speed and comprehension):

```
OPTIMAL:          45-75 characters per line
IDEAL:            65-70 characters per line
MAXIMUM:          80 characters per line

IMPLEMENTATION:
─────────────────────────────────────────────────────────────
max-width: 65ch;     /* Optimal paragraph width */
max-width: 75ch;     /* Maximum paragraph width */
max-width: 45ch;     /* Narrow columns, mobile */
```

### Font Rendering
```css
body {
  font-family: 'Roboto', system-ui, -apple-system, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-rendering: optimizeLegibility;
}
```

### M3 Typography Checklist
```
□ Using M3's 15 typography tokens (no custom sizes)
□ Body text uses body-large (16px) minimum
□ Buttons use label-large
□ Page titles use headline-* tokens
□ Card titles use title-* tokens
□ Line height follows M3 specifications
□ Letter spacing (tracking) applied per token
□ Font weight: 400 (Regular) or 500 (Medium) only
□ Text resizable to 200% without loss (WCAG)
□ Sufficient contrast (4.5:1 normal, 3:1 large)
```

---

## 2.2 SPACING

Spacing creates rhythm. Consistent rhythm creates polish.

### The Spacing Scale
Use a base-4 or base-8 scale. Never arbitrary values.

```
4px   (0.25rem)  - Tight, within elements
8px   (0.5rem)   - Related elements
12px  (0.75rem)  - Element padding
16px  (1rem)     - Standard gap
24px  (1.5rem)   - Section elements
32px  (2rem)     - Component separation
48px  (3rem)     - Section padding (small)
64px  (4rem)     - Section padding (medium)
96px  (6rem)     - Section padding (large)
128px (8rem)     - Major section breaks
```

### The Spacing Rule
Related things are close. Unrelated things are far. The ratio of closeness signals relationship.

### Fluid Spacing
Section padding should breathe with viewport:
```css
--section-padding: clamp(3rem, 8vw, 8rem);
```

---

## 2.3 COLOR (Material Design 3 Color System)

Material Design 3 uses a systematic color approach with tonal palettes and semantic color roles.

### M3 Color Roles

```
MATERIAL DESIGN 3 COLOR ROLES
═══════════════════════════════════════════════════════════════

PRIMARY (Key components: FAB, prominent buttons, active states)
─────────────────────────────────────────────────────────────
primary                 Main brand color
on-primary              Text/icons on primary
primary-container       Toned background for primary elements
on-primary-container    Text/icons on primary-container

SECONDARY (Less prominent: filter chips, supporting actions)
─────────────────────────────────────────────────────────────
secondary               Secondary brand color
on-secondary            Text/icons on secondary
secondary-container     Toned background for secondary elements
on-secondary-container  Text/icons on secondary-container

TERTIARY (Contrasting accents: input fields, badges)
─────────────────────────────────────────────────────────────
tertiary                Accent color for balance
on-tertiary             Text/icons on tertiary
tertiary-container      Toned background for tertiary elements
on-tertiary-container   Text/icons on tertiary-container

ERROR (Errors, delete actions, critical issues)
─────────────────────────────────────────────────────────────
error                   Error indication color
on-error                Text/icons on error
error-container         Toned background for error elements
on-error-container      Text/icons on error-container

SURFACE (Backgrounds, containers, cards)
─────────────────────────────────────────────────────────────
surface                 Default background
on-surface              Primary text on surface
surface-variant         Alternative surface (deprecated)
on-surface-variant      Secondary text on surface

SURFACE CONTAINERS (Tonal elevation - replaces shadow elevation)
─────────────────────────────────────────────────────────────
surface-dim             Dimmer surface
surface-bright          Brighter surface
surface-container-lowest   Lowest elevation container
surface-container-low      Low elevation container
surface-container          Default container
surface-container-high     High elevation container
surface-container-highest  Highest elevation container

OUTLINE & UTILITY
─────────────────────────────────────────────────────────────
outline                 Important boundaries, text fields
outline-variant         Decorative, dividers
inverse-surface         Inverted surface (snackbars)
inverse-on-surface      Text on inverted surface
inverse-primary         Primary on inverted surface
scrim                   Modal overlays (opacity)
```

### CSS Custom Properties (M3 Color Tokens)

```css
:root {
  /* Primary */
  --md-sys-color-primary: #6750A4;
  --md-sys-color-on-primary: #FFFFFF;
  --md-sys-color-primary-container: #EADDFF;
  --md-sys-color-on-primary-container: #21005D;
  
  /* Secondary */
  --md-sys-color-secondary: #625B71;
  --md-sys-color-on-secondary: #FFFFFF;
  --md-sys-color-secondary-container: #E8DEF8;
  --md-sys-color-on-secondary-container: #1D192B;
  
  /* Tertiary */
  --md-sys-color-tertiary: #7D5260;
  --md-sys-color-on-tertiary: #FFFFFF;
  --md-sys-color-tertiary-container: #FFD8E4;
  --md-sys-color-on-tertiary-container: #31111D;
  
  /* Error */
  --md-sys-color-error: #B3261E;
  --md-sys-color-on-error: #FFFFFF;
  --md-sys-color-error-container: #F9DEDC;
  --md-sys-color-on-error-container: #410E0B;
  
  /* Surface */
  --md-sys-color-surface: #FEF7FF;
  --md-sys-color-on-surface: #1D1B20;
  --md-sys-color-on-surface-variant: #49454F;
  
  /* Surface Containers (Tonal Elevation) */
  --md-sys-color-surface-dim: #DED8E1;
  --md-sys-color-surface-bright: #FEF7FF;
  --md-sys-color-surface-container-lowest: #FFFFFF;
  --md-sys-color-surface-container-low: #F7F2FA;
  --md-sys-color-surface-container: #F3EDF7;
  --md-sys-color-surface-container-high: #ECE6F0;
  --md-sys-color-surface-container-highest: #E6E0E9;
  
  /* Outline */
  --md-sys-color-outline: #79747E;
  --md-sys-color-outline-variant: #CAC4D0;
  
  /* Inverse */
  --md-sys-color-inverse-surface: #322F35;
  --md-sys-color-inverse-on-surface: #F5EFF7;
  --md-sys-color-inverse-primary: #D0BCFF;
  
  /* Utility */
  --md-sys-color-scrim: #000000;
  --md-sys-color-shadow: #000000;
}

/* Dark Theme */
.dark {
  --md-sys-color-primary: #D0BCFF;
  --md-sys-color-on-primary: #381E72;
  --md-sys-color-primary-container: #4F378B;
  --md-sys-color-on-primary-container: #EADDFF;
  
  --md-sys-color-secondary: #CCC2DC;
  --md-sys-color-on-secondary: #332D41;
  --md-sys-color-secondary-container: #4A4458;
  --md-sys-color-on-secondary-container: #E8DEF8;
  
  --md-sys-color-tertiary: #EFB8C8;
  --md-sys-color-on-tertiary: #492532;
  --md-sys-color-tertiary-container: #633B48;
  --md-sys-color-on-tertiary-container: #FFD8E4;
  
  --md-sys-color-error: #F2B8B5;
  --md-sys-color-on-error: #601410;
  --md-sys-color-error-container: #8C1D18;
  --md-sys-color-on-error-container: #F9DEDC;
  
  --md-sys-color-surface: #141218;
  --md-sys-color-on-surface: #E6E0E9;
  --md-sys-color-on-surface-variant: #CAC4D0;
  
  --md-sys-color-surface-dim: #141218;
  --md-sys-color-surface-bright: #3B383E;
  --md-sys-color-surface-container-lowest: #0F0D13;
  --md-sys-color-surface-container-low: #1D1B20;
  --md-sys-color-surface-container: #211F26;
  --md-sys-color-surface-container-high: #2B2930;
  --md-sys-color-surface-container-highest: #36343B;
  
  --md-sys-color-outline: #938F99;
  --md-sys-color-outline-variant: #49454F;
  
  --md-sys-color-inverse-surface: #E6E0E9;
  --md-sys-color-inverse-on-surface: #322F35;
  --md-sys-color-inverse-primary: #6750A4;
}
```

### M3 Color Role Usage

```
COMPONENT COLOR MAPPING
═══════════════════════════════════════════════════════════════

BUTTONS
─────────────────────────────────────────────────────────────
Filled button:        primary / on-primary
Filled tonal:         secondary-container / on-secondary-container
Outlined button:      outline border, primary text
Text button:          primary text
FAB:                  primary-container / on-primary-container

CARDS & SURFACES
─────────────────────────────────────────────────────────────
Elevated card:        surface-container-low
Filled card:          surface-container-highest
Outlined card:        surface + outline-variant border

TEXT
─────────────────────────────────────────────────────────────
Primary text:         on-surface
Secondary text:       on-surface-variant
Disabled text:        on-surface @ 38% opacity

INPUTS
─────────────────────────────────────────────────────────────
Text field:           surface-container-highest
Focused border:       primary
Error border:         error
Label:                on-surface-variant
```

### Generating M3 Color Schemes

Use the Material Theme Builder to generate color schemes from a seed color:

```typescript
// Using @material/material-color-utilities
import { 
  argbFromHex, 
  themeFromSourceColor,
  hexFromArgb 
} from '@material/material-color-utilities';

function generateM3Scheme(seedColor: string) {
  const sourceColor = argbFromHex(seedColor);
  const theme = themeFromSourceColor(sourceColor);
  
  // Light scheme
  const light = theme.schemes.light;
  const lightColors = {
    primary: hexFromArgb(light.primary),
    onPrimary: hexFromArgb(light.onPrimary),
    primaryContainer: hexFromArgb(light.primaryContainer),
    onPrimaryContainer: hexFromArgb(light.onPrimaryContainer),
    // ... other colors
  };
  
  // Dark scheme
  const dark = theme.schemes.dark;
  const darkColors = {
    primary: hexFromArgb(dark.primary),
    onPrimary: hexFromArgb(dark.onPrimary),
    // ... other colors
  };
  
  return { light: lightColors, dark: darkColors };
}
```

### WCAG 2.2 Contrast Requirements (Mandatory)

```
TEXT CONTRAST (WCAG 1.4.3 - Level AA)
─────────────────────────────────────────────────
Normal text (<18pt / <24px):        ≥4.5:1
Large text (≥18pt / ≥24px):         ≥3:1
Large bold text (≥14pt / ≥18.66px): ≥3:1

NON-TEXT CONTRAST (WCAG 1.4.11 - Level AA)
─────────────────────────────────────────────────
UI components (buttons, inputs):    ≥3:1
Graphical objects:                  ≥3:1
Focus indicators:                   ≥3:1
```

**M3 Accessibility Note:** M3 color roles are designed to meet accessibility requirements automatically. Always use the paired "on-*" color for text/icons on any surface.

```typescript
// ✅ CORRECT: Use paired colors
<Button style={{ 
  backgroundColor: 'var(--md-sys-color-primary)', 
  color: 'var(--md-sys-color-on-primary)' 
}} />

// ❌ WRONG: Mismatched colors (poor contrast)
<Button style={{ 
  backgroundColor: 'var(--md-sys-color-tertiary-container)', 
  color: 'var(--md-sys-color-primary-container)' 
}} />
```

### M3 Color Checklist
```
□ Using M3 color role tokens (not arbitrary colors)
□ All text uses paired "on-*" colors
□ Buttons follow M3 button color mapping
□ Cards use surface-container-* tokens
□ Error states use error/on-error tokens
□ Dark mode properly inverts all color pairs
□ Dynamic color generated from seed (optional)
□ All text meets 4.5:1 contrast (3:1 for large)
□ Focus indicators use primary color
□ Disabled states use appropriate opacity (38%)
```

---

## 2.4 MOTION (Material Design 3)

Motion in Material Design 3 is purposeful, expressive, and physically grounded.

### M3 Motion Principles

```
MATERIAL DESIGN 3 MOTION PRINCIPLES
═══════════════════════════════════════════════════════════════

INFORMATIVE
─────────────────────────────────────────────────────────────
Motion shows spatial relationships, hierarchy, and functionality.
It guides attention and provides feedback.

FOCUSED
─────────────────────────────────────────────────────────────
Motion directs attention to what matters.
One animated element at a time when possible.

EXPRESSIVE
─────────────────────────────────────────────────────────────
Motion communicates personality and brand.
It should feel natural and delightful, not mechanical.
```

### M3 Duration Tokens

```
MATERIAL DESIGN 3 DURATION SCALE
═══════════════════════════════════════════════════════════════

SHORT (Quick feedback)
─────────────────────────────────────────────────────────────
short1:   50ms    Ultra-fast state changes
short2:   100ms   Quick feedback (hover, ripple)
short3:   150ms   State changes, selections
short4:   200ms   Small component animations

MEDIUM (Standard transitions)
─────────────────────────────────────────────────────────────
medium1:  250ms   Standard component transitions
medium2:  300ms   Opening/closing small elements
medium3:  350ms   Complex component animations
medium4:  400ms   Page-level transitions

LONG (Elaborate animations)
─────────────────────────────────────────────────────────────
long1:    450ms   Complex page transitions
long2:    500ms   Full-screen transitions
long3:    550ms   Elaborate animations
long4:    600ms   Extended motion sequences

EXTRA LONG (Special cases)
─────────────────────────────────────────────────────────────
extra-long1:  700ms   Complex orchestrated motion
extra-long2:  800ms   Background transitions
extra-long3:  900ms   Delayed animations
extra-long4:  1000ms  Longest standard duration
```

### M3 Easing Functions

```css
:root {
  /* Standard easing - For most transitions */
  --md-sys-motion-easing-standard: cubic-bezier(0.2, 0, 0, 1);
  
  /* Standard decelerate - Elements entering screen */
  --md-sys-motion-easing-standard-decelerate: cubic-bezier(0, 0, 0, 1);
  
  /* Standard accelerate - Elements leaving screen */
  --md-sys-motion-easing-standard-accelerate: cubic-bezier(0.3, 0, 1, 1);
  
  /* Emphasized - For more expressive motion */
  --md-sys-motion-easing-emphasized: cubic-bezier(0.2, 0, 0, 1);
  
  /* Emphasized decelerate - Dramatic entrance */
  --md-sys-motion-easing-emphasized-decelerate: cubic-bezier(0.05, 0.7, 0.1, 1);
  
  /* Emphasized accelerate - Dramatic exit */
  --md-sys-motion-easing-emphasized-accelerate: cubic-bezier(0.3, 0, 0.8, 0.15);
  
  /* Duration tokens */
  --md-sys-motion-duration-short1: 50ms;
  --md-sys-motion-duration-short2: 100ms;
  --md-sys-motion-duration-short3: 150ms;
  --md-sys-motion-duration-short4: 200ms;
  --md-sys-motion-duration-medium1: 250ms;
  --md-sys-motion-duration-medium2: 300ms;
  --md-sys-motion-duration-medium3: 350ms;
  --md-sys-motion-duration-medium4: 400ms;
  --md-sys-motion-duration-long1: 450ms;
  --md-sys-motion-duration-long2: 500ms;
}
```

### M3 Motion Use Cases

```
WHEN TO USE EACH EASING
═══════════════════════════════════════════════════════════════

STANDARD
─────────────────────────────────────────────────────────────
Use:       Most UI transitions (default choice)
Examples:  Tabs switching, chips toggling, form states
Duration:  short3 (150ms) to medium2 (300ms)

STANDARD DECELERATE
─────────────────────────────────────────────────────────────
Use:       Elements entering the screen
Examples:  Dialogs appearing, menus opening, FAB showing
Duration:  medium1 (250ms) to medium3 (350ms)

STANDARD ACCELERATE
─────────────────────────────────────────────────────────────
Use:       Elements leaving the screen
Examples:  Dialogs closing, snackbars dismissing
Duration:  short4 (200ms) to medium1 (250ms)

EMPHASIZED
─────────────────────────────────────────────────────────────
Use:       Hero transitions, page-level navigation
Examples:  Shared element transitions, route changes
Duration:  medium3 (350ms) to long2 (500ms)
```

### Implementation with Framer Motion

```typescript
// lib/motion.ts - M3 Motion Presets

export const m3Easing = {
  standard: [0.2, 0, 0, 1],
  standardDecelerate: [0, 0, 0, 1],
  standardAccelerate: [0.3, 0, 1, 1],
  emphasized: [0.2, 0, 0, 1],
  emphasizedDecelerate: [0.05, 0.7, 0.1, 1],
  emphasizedAccelerate: [0.3, 0, 0.8, 0.15],
} as const;

export const m3Duration = {
  short1: 0.05,
  short2: 0.1,
  short3: 0.15,
  short4: 0.2,
  medium1: 0.25,
  medium2: 0.3,
  medium3: 0.35,
  medium4: 0.4,
  long1: 0.45,
  long2: 0.5,
} as const;

// Common animation variants
export const m3Variants = {
  fadeIn: {
    initial: { opacity: 0 },
    animate: { opacity: 1 },
    exit: { opacity: 0 },
    transition: { 
      duration: m3Duration.medium1, 
      ease: m3Easing.standard 
    },
  },
  slideUp: {
    initial: { opacity: 0, y: 20 },
    animate: { opacity: 1, y: 0 },
    exit: { opacity: 0, y: 20 },
    transition: { 
      duration: m3Duration.medium2, 
      ease: m3Easing.emphasizedDecelerate 
    },
  },
  scaleIn: {
    initial: { opacity: 0, scale: 0.8 },
    animate: { opacity: 1, scale: 1 },
    exit: { opacity: 0, scale: 0.8 },
    transition: { 
      duration: m3Duration.medium2, 
      ease: m3Easing.emphasizedDecelerate 
    },
  },
};
```

### The 60fps Rule

Animation must run at 60fps. If it can't, simplify until it can.

Only animate `transform` and `opacity`. Everything else triggers layout.

### Reduced Motion (WCAG 2.3.3)

```tsx
const prefersReducedMotion = useReducedMotion();

<motion.div
  animate={{ opacity: 1, y: 0 }}
  transition={{ 
    duration: prefersReducedMotion ? 0 : m3Duration.medium2,
    ease: m3Easing.standard
  }}
/>
```

Content must be accessible without animation.

### M3 Motion Checklist
```
□ Using M3 duration tokens (not arbitrary values)
□ Using M3 easing functions (not linear or generic ease)
□ Enter animations use decelerate easing
□ Exit animations use accelerate easing
□ Standard easing for state changes
□ Emphasized easing for hero transitions
□ Respects prefers-reduced-motion
□ Only animating transform and opacity
□ Running at 60fps (test on low-end devices)
```

---

## 2.5 SHAPE (Material Design 3)

Shape in Material Design 3 uses a systematic scale of corner radii.

### M3 Shape Scale

```
MATERIAL DESIGN 3 SHAPE TOKENS
═══════════════════════════════════════════════════════════════

Token           Corner Radius    Use Cases
─────────────────────────────────────────────────────────────
none            0px              Square corners
extra-small     4px              Small chips, badges
small           8px              Chips, text fields, small cards
medium          12px             Cards, dialogs, menus
large           16px             Large cards, sheets
extra-large     28px             FABs, large floating elements
full            50% / 9999px     Pills, circular buttons
```

### CSS Custom Properties (M3 Shape)

```css
:root {
  --md-sys-shape-corner-none: 0px;
  --md-sys-shape-corner-extra-small: 4px;
  --md-sys-shape-corner-small: 8px;
  --md-sys-shape-corner-medium: 12px;
  --md-sys-shape-corner-large: 16px;
  --md-sys-shape-corner-extra-large: 28px;
  --md-sys-shape-corner-full: 9999px;
}
```

### M3 Shape Component Mapping

```
COMPONENT SHAPE ASSIGNMENTS
═══════════════════════════════════════════════════════════════

EXTRA SMALL (4px)
─────────────────────────────────────────────────────────────
- Badges
- Small chips (assist, filter)
- Tooltips

SMALL (8px)
─────────────────────────────────────────────────────────────
- Chips (all types)
- Text fields
- Menus
- Snackbars
- Time picker

MEDIUM (12px)
─────────────────────────────────────────────────────────────
- Cards
- Small dialogs
- Date picker
- Switch track

LARGE (16px)
─────────────────────────────────────────────────────────────
- Large cards
- Dialogs
- Bottom sheets
- Navigation drawers
- Search bars

EXTRA LARGE (28px)
─────────────────────────────────────────────────────────────
- FAB (Floating Action Button)
- Extended FAB
- Large FAB

FULL (50% / 9999px)
─────────────────────────────────────────────────────────────
- Icon buttons
- Small FAB
- Segmented buttons
- Sliders
```

### Tailwind CSS Shape Classes (M3-Aligned)

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    borderRadius: {
      'none': '0px',
      'xs': '4px',     // extra-small
      'sm': '8px',     // small
      'md': '12px',    // medium
      'lg': '16px',    // large
      'xl': '28px',    // extra-large
      'full': '9999px', // full (pill)
    },
  },
};
```

### M3 Shape Checklist
```
□ Using M3 shape tokens (not arbitrary border-radius)
□ Cards use medium (12px) corner radius
□ Chips use small (8px) corner radius
□ FABs use extra-large (28px) corner radius
□ Text fields use small (8px) corner radius
□ Dialogs use large (16px) corner radius
□ Icon buttons use full (pill) shape
□ Consistent shape language across app
```

---

## 2.6 ELEVATION (Material Design 3 Tonal Surfaces)

Material Design 3 replaces shadow-based elevation with tonal color elevation.

### M3 Elevation Levels

```
MATERIAL DESIGN 3 ELEVATION
═══════════════════════════════════════════════════════════════

M3 uses TONAL SURFACES instead of shadows to indicate elevation.
Higher elevation = higher tonal value (more prominent surface color)

Level   Shadow   Tonal Surface              Use Cases
─────────────────────────────────────────────────────────────
0       0dp      surface                    Page backgrounds
1       1dp      surface-container-low      Elevated cards
2       3dp      surface-container          Sheets, menus
3       6dp      surface-container-high     Dialogs, drawers
4       8dp      surface-container-highest  Snackbars
5       12dp     surface-container-highest  FAB
```

### CSS Implementation

```css
/* M3 Elevation using tonal surfaces (recommended) */
.elevation-0 { background-color: var(--md-sys-color-surface); }
.elevation-1 { background-color: var(--md-sys-color-surface-container-low); }
.elevation-2 { background-color: var(--md-sys-color-surface-container); }
.elevation-3 { background-color: var(--md-sys-color-surface-container-high); }
.elevation-4 { background-color: var(--md-sys-color-surface-container-highest); }
.elevation-5 { background-color: var(--md-sys-color-surface-container-highest); }

/* Shadow elevation (optional, for emphasis) */
.shadow-elevation-1 { box-shadow: 0 1px 2px 0 rgb(0 0 0 / 0.05); }
.shadow-elevation-2 { box-shadow: 0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1); }
.shadow-elevation-3 { box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1); }
.shadow-elevation-4 { box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1); }
.shadow-elevation-5 { box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1); }
```

### M3 Elevation Component Mapping

```
COMPONENT ELEVATION ASSIGNMENTS
═══════════════════════════════════════════════════════════════

LEVEL 0 (surface)
─────────────────────────────────────────────────────────────
- Page backgrounds
- Outlined cards
- Banner backgrounds

LEVEL 1 (surface-container-low)
─────────────────────────────────────────────────────────────
- Elevated cards
- App bars (scrolled)
- Bottom navigation

LEVEL 2 (surface-container)
─────────────────────────────────────────────────────────────
- Modal bottom sheets
- Menus
- Dropdown panels

LEVEL 3 (surface-container-high)
─────────────────────────────────────────────────────────────
- Dialogs
- Navigation drawers
- Modal side sheets

LEVEL 4-5 (surface-container-highest)
─────────────────────────────────────────────────────────────
- Snackbars
- FAB
- Tooltips
```

### M3 Elevation Checklist
```
□ Using tonal surfaces for elevation (not just shadows)
□ Cards use surface-container-low
□ Dialogs use surface-container-high
□ FAB uses surface-container-highest
□ Menus use surface-container
□ Shadow reserved for emphasis, not hierarchy
□ Dark mode elevation properly inverted
```

---

## 2.7 HIERARCHY & LAYOUT

### The Hierarchy Principle
At any moment, there is ONE thing the user should focus on. Everything else supports that focus.

### Visual Weight (Highest to Lowest)
```
1. Size (larger = more important)
2. Color (saturated/contrasting = more important)
3. Position (top/center = more important)
4. Motion (moving = more important)
5. Density (isolated = more important)
```

### The Squint Test
Squint at the interface. The most important element should still be obvious.

### Container Strategy
```css
.container {
  width: min(100% - 2rem, 1200px);
  margin-inline: auto;
}
```

Never edge-to-edge on content. Always breathe.

---

## 2.8 RESPONSIVE DESIGN (WCAG 2.2 + Google Standards)

Mobile is not a breakpoint. It's the foundation.

### Mobile-First
Build for mobile, enhance for desktop.

```css
/* Mobile (default) */
.element { padding: 1rem; }

/* Tablet */
@media (min-width: 768px) {
  .element { padding: 2rem; }
}

/* Desktop */
@media (min-width: 1024px) {
  .element { padding: 3rem; }
}
```

In Tailwind:
```
className="p-4 md:p-8 lg:p-12"
```

### Breakpoint Philosophy
Don't design for devices. Design for content.

Ask: "At what width does this layout break?"
That's your breakpoint.

```
sm:  640px   Large phones
md:  768px   Tablets
lg:  1024px  Laptops
xl:  1280px  Desktops
2xl: 1536px  Large screens
```

### Touch Target Standards (WCAG 2.5.8 + Google)

```
WCAG 2.2 AA REQUIREMENTS
─────────────────────────────────────────────────
Minimum size:            24x24 CSS pixels
Spacing from other targets: Count toward the 24px

GOOGLE MATERIAL DESIGN RECOMMENDATIONS
─────────────────────────────────────────────────
Minimum touch target:    48x48dp (48x48 CSS pixels)
Minimum spacing:         8dp between targets

APPLE HIG RECOMMENDATIONS
─────────────────────────────────────────────────
Minimum tappable area:   44x44pt (44x44 CSS pixels)
```

**Implementation:**
```tsx
// Even if visual size is small, touch target must be 44x44
<button className="p-3 min-w-[44px] min-h-[44px]">
  <Icon className="w-5 h-5" />
</button>

// For inline links, add padding
<a className="py-2 -my-2"> {/* Negative margin maintains visual position */}
  Learn more
</a>
```

**Touch Target Checklist:**
```
□ All buttons ≥44x44px touch area
□ All links ≥44x44px touch area (inline links: add vertical padding)
□ Form inputs ≥44px height
□ Checkboxes/radios ≥44x44px touch area
□ Close buttons ≥44x44px touch area
□ Navigation items ≥44px height
□ Minimum 8px spacing between adjacent targets
□ Tested on actual touch devices
```

### Responsive Typography
Never fixed pixel values. Always fluid.

```css
font-size: clamp(1rem, 0.5rem + 2vw, 2rem);
```

### Viewport Requirements (WCAG 1.4.10)
```
□ Content reflows at 320px width (no horizontal scroll)
□ Content readable at 400% zoom
□ No loss of content or functionality at any size
□ Two-dimensional scrolling only for content requiring it (maps, tables)
```

### Responsive Testing Checklist
```
□ Tested at 320px width (minimum supported)
□ Tested at 375px width (common phone)
□ Tested at 768px width (tablet)
□ Tested at 1024px width (laptop)
□ Tested at 1440px width (desktop)
□ Tested at 200% browser zoom
□ Tested on actual iOS device
□ Tested on actual Android device
□ Touch targets verified on real device
□ Text readable without zooming on mobile
```

---

## 2.9 PROJECT STRUCTURE

Consistency enables velocity.

```
src/
├── app/                    # Next.js App Router
│   ├── (marketing)/        # Route group: marketing pages
│   │   ├── page.tsx        # Home
│   │   ├── about/
│   │   └── pricing/
│   ├── (app)/              # Route group: authenticated app
│   │   ├── layout.tsx      # Shared app layout
│   │   └── dashboard/
│   ├── api/                # API routes
│   ├── layout.tsx          # Root layout
│   ├── loading.tsx         # Global loading
│   ├── error.tsx           # Global error
│   └── not-found.tsx       # Global 404
│
├── components/
│   ├── ui/                 # Primitives (button, input, card)
│   ├── forms/              # Form components
│   ├── layout/             # Layout components (header, footer)
│   └── [feature]/          # Feature-specific components
│
├── lib/                    # Utilities and helpers
│   ├── utils.ts            # General utilities
│   ├── db.ts               # Database client
│   └── auth.ts             # Auth utilities
│
├── hooks/                  # Custom React hooks
├── schemas/                # Zod schemas
├── actions/                # Server Actions
├── types/                  # TypeScript types
└── styles/                 # Global styles
```

### Naming Conventions
```
Components:    PascalCase     (Button.tsx, UserProfile.tsx)
Utilities:     camelCase      (formatDate.ts, useDebounce.ts)
Constants:     SCREAMING_CASE (MAX_FILE_SIZE, API_ENDPOINTS)
Routes:        kebab-case     (/user-settings, /pricing-plans)
```

### File Naming
```
component.tsx       # Component
component.test.tsx  # Tests
component.stories.tsx # Storybook
index.ts            # Barrel export (use sparingly)
```

---

## 2.10 THE PREMIUM FEEL

What separates good from exceptional? The intangibles.

### Weight
Premium interfaces have weight. Elements feel grounded, not floating.
- Shadows with realistic diffusion
- Borders that contain, not divide
- Padding that breathes

### Timing
Premium interfaces have rhythm. Nothing snaps.
- Enter with deceleration
- Exit with acceleration
- Let elements settle

### Restraint
Premium interfaces don't shout. They don't need to.
- Limited palette
- Ample whitespace
- Typography does the work

### Consistency
Premium interfaces feel inevitable. Every element belongs.
- Same spacing rhythm
- Same motion curves
- Same interaction patterns

### The Premium Test
Ask: "Could this be in Vercel's marketing site? Linear's app?"
If no, identify what's missing and fix it.

---

# PART III: COMPONENT ENGINEERING

## 3.0 COMPONENT STANDARD

Every component follows this structure:

```typescript
// 1. Imports
import { type ComponentProps } from "react";
import { cn } from "@/lib/utils";

// 2. Types (contract first)
interface ButtonProps extends ComponentProps<"button"> {
  /** What this prop does */
  variant?: "default" | "secondary";
}

// 3. Component
export function Button({
  variant = "default",
  className,
  children,
  ...props
}: ButtonProps) {
  return (
    <button
      className={cn(
        "base-styles",
        variant === "secondary" && "variant-styles",
        className
      )}
      {...props}
    >
      {children}
    </button>
  );
}
```

---

## 3.1 COMPONENT STATES

Every interactive component must handle all states:

```
Required:
├─ Default (resting state)
├─ Hover (mouse over)
├─ Focus (keyboard focus—MUST be visible)
├─ Active (being pressed)
├─ Disabled (non-interactive)

Contextual:
├─ Loading (async operation pending)
├─ Error (something went wrong)
├─ Empty (no content to display)
├─ Success (operation completed)
```

### Focus States
Focus states must be:
- Visible (obvious ring or outline)
- Consistent (same treatment everywhere)
- High contrast (passes 3:1)

```css
:focus-visible {
  outline: 2px solid var(--ring);
  outline-offset: 2px;
}
```

Never remove focus indicators. Never.

---

## 3.2 INTERACTIVE PATTERNS

### Buttons

```
Primary:    Main action (one per section maximum)
Secondary:  Supporting actions
Ghost:      Tertiary, low emphasis
Destructive: Dangerous actions (delete, remove)
```

Every button needs:
- Clear label (verb, not noun: "Save" not "Okay")
- Visible hover state
- Visible focus state
- Disabled state when appropriate
- Loading state for async actions

### Links

Links go somewhere. Buttons do something.

```tsx
// Goes somewhere → Link
<Link href="/pricing">View pricing</Link>

// Does something → Button
<button onClick={handleSave}>Save changes</button>
```

### Form Inputs

Every input needs:
- Associated label (always visible, not placeholder)
- Clear focus state
- Error state with message
- Disabled state
- Appropriate autocomplete attribute

```tsx
<div>
  <label htmlFor="email">Email address</label>
  <input
    id="email"
    type="email"
    autoComplete="email"
    aria-describedby={error ? "email-error" : undefined}
    aria-invalid={error ? true : undefined}
  />
  {error && <p id="email-error">{error}</p>}
</div>
```

---

## 3.3 LOADING PATTERNS

### Skeleton Loading
For content with known structure:
```tsx
function CardSkeleton() {
  return (
    <div className="animate-pulse">
      <div className="h-4 bg-muted rounded w-3/4" />
      <div className="h-4 bg-muted rounded w-1/2 mt-2" />
    </div>
  );
}
```

### Spinner Loading
For actions with unknown duration:
```tsx
<Button disabled={isLoading}>
  {isLoading ? <Spinner /> : null}
  {isLoading ? "Saving..." : "Save"}
</Button>
```

### Optimistic Updates
For fast, confident actions:
```tsx
// Update UI immediately, reconcile after
mutate(newData, {
  optimisticData: newData,
  rollbackOnError: true,
});
```

### The Loading Rule
Users should never wonder if something is happening. Always show progress.

---

## 3.4 ERROR PATTERNS

### Error Philosophy
Errors should:
- Inform (what happened)
- Reassure (not your fault, or how to fix)
- Guide (next steps)
- Recover (offer a path forward)

### Error Messages
```
BAD:  "Error 500"
BAD:  "Something went wrong"
GOOD: "Couldn't save your changes. Check your connection and try again."
```

### Error Hierarchy
```
Field-level:     Inline, beneath the field
Form-level:      Above submit button
Page-level:      error.tsx boundary
Global-level:    Toast notification
```

### Error Template
```tsx
export default function Error({
  error,
  reset,
}: {
  error: Error;
  reset: () => void;
}) {
  return (
    <div role="alert">
      <h2>Something went wrong</h2>
      <p>We couldn't load this page. This has been reported.</p>
      <Button onClick={reset}>Try again</Button>
      <Button variant="ghost" asChild>
        <Link href="/">Go home</Link>
      </Button>
    </div>
  );
}
```

---

# PART IV: DATA ARCHITECTURE

## 4.0 DATA PRINCIPLES

```
Server data:   TanStack Query (fetch, cache, sync)
Client state:  Zustand (global) or useState (local)
URL state:     nuqs (filters, pagination, tabs)
Form state:    React Hook Form + Zod
```

---

## 4.1 SERVER VS CLIENT

### The Rendering Decision
```
Needs user interaction (onClick, useState)?     → Client
Needs browser APIs (window, localStorage)?      → Client
Fetches data same for all users?               → Server
Fetches user-specific data?                    → Server
Just renders props?                            → Server
```

Default to Server Components. Add `"use client"` only when required.

### Data Fetching Location
```
Page-level data (needed by whole page):        → Fetch in page.tsx
Component-specific data:                       → Fetch in component
User-triggered data:                           → TanStack Query
Real-time data:                                → TanStack Query + polling/WS
```

---

## 4.2 CACHING STRATEGY

```
"How fresh must this data be?"

Static (never changes):          → force-cache (default)
Semi-static (changes rarely):    → revalidate: 3600
User-specific:                   → no-store
Real-time:                       → no-store + polling
```

---

## 4.3 WATERFALL PREVENTION

```typescript
// BAD: Sequential
const user = await getUser();
const posts = await getPosts(user.id);

// GOOD: Parallel
const [user, config] = await Promise.all([
  getUser(),
  getConfig(),
]);
```

Fetch in parallel whenever possible. Sequential only when data depends on previous result.

---

## 4.4 FORM ARCHITECTURE

```
Zod Schema (shared)
    ↓
React Hook Form (client validation)
    ↓
Server Action (server validation, same schema)
    ↓
Response (success or error)
```

```typescript
// 1. Schema (shared)
const schema = z.object({
  email: z.string().email("Invalid email"),
  message: z.string().min(10, "Too short"),
});

// 2. Server Action
export async function submit(data: unknown) {
  const result = schema.safeParse(data);
  if (!result.success) {
    return { error: result.error.flatten() };
  }
  // Process...
  return { success: true };
}

// 3. Form
const form = useForm({
  resolver: zodResolver(schema),
});
```

---

## 4.5 12-FACTOR APP (Cloud Architecture)

The 12-Factor App methodology defines best practices for building scalable, maintainable cloud-native applications. Originated at Heroku (Adam Wiggins, 2011).

```
THE 12 FACTORS
═══════════════════════════════════════════════════════════════

I. CODEBASE
   One codebase tracked in version control, many deploys
   ─────────────────────────────────────────────────────────
   ✓ One repo per application (monorepo for microservices OK)
   ✓ Same codebase deploys to dev, staging, prod
   ✓ Different deploys = different configs, same code
   ✗ Never share codebases between apps

II. DEPENDENCIES
    Explicitly declare and isolate dependencies
    ─────────────────────────────────────────────────────────
    ✓ Use package.json with exact versions (package-lock.json)
    ✓ Never rely on system-wide packages
    ✓ Include all dependencies (dev + prod)
    ✓ Use npm ci for reproducible installs

III. CONFIG
     Store config in the environment
     ─────────────────────────────────────────────────────────
     ✓ Environment variables for all config
     ✓ Never commit secrets to codebase
     ✓ Use .env.local for development (gitignored)
     ✓ Different values per environment (dev/staging/prod)

IV. BACKING SERVICES
    Treat backing services as attached resources
    ─────────────────────────────────────────────────────────
    ✓ Database, cache, email, etc. are attached via config
    ✓ Swap services without code changes (just change URL)
    ✓ Local PostgreSQL = Neon = Supabase (same interface)
    ✓ No distinction between local and third-party services

V. BUILD, RELEASE, RUN
   Strictly separate build and run stages
   ─────────────────────────────────────────────────────────
   ✓ Build: Convert code to executable (npm run build)
   ✓ Release: Combine build with config (deploy)
   ✓ Run: Execute the app (npm start)
   ✓ Immutable releases with unique IDs (git SHA)

VI. PROCESSES
    Execute the app as one or more stateless processes
    ─────────────────────────────────────────────────────────
    ✓ Processes are stateless and share-nothing
    ✓ Persistent data in backing services (DB, Redis, S3)
    ✓ Never store session state in memory (use DB/Redis)
    ✓ File uploads go to object storage (S3, R2)

VII. PORT BINDING
     Export services via port binding
     ─────────────────────────────────────────────────────────
     ✓ App is completely self-contained
     ✓ Exports HTTP via port (Next.js on :3000)
     ✓ No external web server required (no Apache/nginx)
     ✓ One app can become another app's backing service

VIII. CONCURRENCY
      Scale out via the process model
      ─────────────────────────────────────────────────────────
      ✓ Scale horizontally by running more instances
      ✓ Never rely on single-instance assumptions
      ✓ Vercel/Cloudflare handle this automatically
      ✓ Design for parallel execution (no shared state)

IX. DISPOSABILITY
    Maximize robustness with fast startup and graceful shutdown
    ─────────────────────────────────────────────────────────
    ✓ Fast startup (< 10 seconds ideal)
    ✓ Graceful shutdown on SIGTERM
    ✓ Finish current requests before stopping
    ✓ Workers can be stopped/started at any time

X. DEV/PROD PARITY
   Keep development, staging, and production as similar as possible
   ─────────────────────────────────────────────────────────
   ✓ Time gap: Deploy hours after development (not weeks)
   ✓ Personnel gap: Developers deploy their own code
   ✓ Tools gap: Same backing services (PostgreSQL everywhere)
   ✓ Use Docker for local development if needed

XI. LOGS
    Treat logs as event streams
    ─────────────────────────────────────────────────────────
    ✓ App writes to stdout/stderr (never to files)
    ✓ Environment routes logs to destination
    ✓ Use structured logging (JSON)
    ✓ Log aggregation via Vercel/Sentry/Axiom

XII. ADMIN PROCESSES
     Run admin/management tasks as one-off processes
     ─────────────────────────────────────────────────────────
     ✓ Database migrations as one-off scripts
     ✓ Run against same release/config as app
     ✓ Ship admin code with application code
     ✓ Use npm scripts: npm run db:migrate
```

### Next.js Implementation

```typescript
// ✓ Factor III: Config - Environment variables
// .env.local (gitignored)
DATABASE_URL="postgresql://..."
NEXT_PUBLIC_API_URL="http://localhost:3000/api"
STRIPE_SECRET_KEY="sk_..."

// env.ts - Validate at build time
import { z } from "zod";

const envSchema = z.object({
  DATABASE_URL: z.string().url(),
  STRIPE_SECRET_KEY: z.string().startsWith("sk_"),
  NEXT_PUBLIC_API_URL: z.string().url(),
});

export const env = envSchema.parse(process.env);
```

```typescript
// ✓ Factor VI: Stateless Processes
// ✗ BAD: In-memory session storage
const sessions = new Map(); // Lost on restart!

// ✓ GOOD: External session storage
import { Redis } from "@upstash/redis";
const redis = Redis.fromEnv();
await redis.set(`session:${id}`, data, { ex: 3600 });
```

```typescript
// ✓ Factor IX: Graceful Shutdown
// next.config.js - Enable graceful shutdown
module.exports = {
  experimental: {
    // Allows graceful shutdown handling
    instrumentationHook: true,
  },
};

// instrumentation.ts
export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') {
    const { gracefulShutdown } = await import('./lib/shutdown');
    process.on('SIGTERM', gracefulShutdown);
    process.on('SIGINT', gracefulShutdown);
  }
}

// lib/shutdown.ts
export async function gracefulShutdown() {
  console.log('Received shutdown signal, closing connections...');
  // Close database connections, finish requests, etc.
  await db.$disconnect();
  process.exit(0);
}
```

```typescript
// ✓ Factor XI: Structured Logging
// lib/logger.ts
import pino from "pino";

export const logger = pino({
  level: process.env.LOG_LEVEL ?? "info",
  formatters: {
    level: (label) => ({ level: label }),
  },
  // Writes to stdout (Factor XI)
  transport: process.env.NODE_ENV === "development"
    ? { target: "pino-pretty" }
    : undefined,
});

// Usage
logger.info({ userId, action: "login" }, "User logged in");
logger.error({ error, requestId }, "Request failed");
```

```typescript
// ✓ Factor XII: Admin Processes
// package.json
{
  "scripts": {
    "db:migrate": "prisma migrate deploy",
    "db:seed": "tsx prisma/seed.ts",
    "db:reset": "prisma migrate reset",
    "cleanup:sessions": "tsx scripts/cleanup-expired-sessions.ts"
  }
}
```

### 12-Factor Compliance Checklist

```
BEFORE DEPLOY
─────────────────────────────────────────────────
□ All config via environment variables
□ No secrets in codebase (git-secrets scan)
□ All dependencies in package.json
□ Stateless processes (no in-memory state)
□ File uploads to object storage (not filesystem)
□ Sessions in external store (Redis/DB)
□ Logs to stdout/stderr only
□ Graceful shutdown handler
□ Database migrations as separate script
□ Build artifacts are immutable
```

---

# PART V: QUALITY ENGINEERING

## 5.0 QUALITY THRESHOLDS

These are blocking. Code that fails does not ship.

### Build-Time
```
TypeScript:      0 errors
ESLint:          0 errors
Tests:           All passing
Build:           Successful
```

### Runtime
```
Lighthouse Performance:    ≥ 90
Lighthouse Accessibility:  = 100
Lighthouse Best Practices: ≥ 90
Lighthouse SEO:            ≥ 90
```

### Core Web Vitals
```
LCP:  ≤ 2.5s
CLS:  ≤ 0.1
INP:  ≤ 200ms
FCP:  ≤ 1.8s
TTFB: ≤ 800ms
```

---

## 5.1 TESTING (Testing Library Principles)

### The Testing Philosophy
```
"The more your tests resemble the way your software is used,
the more confidence they can give you."
— Kent C. Dodds
```

**Guiding Principles:**
1. Test behavior, not implementation
2. Test from the user's perspective
3. Avoid testing implementation details
4. If a refactor breaks your test but not behavior, the test was bad

### Query Priority (Testing Library)

Use queries in this priority order:

```
1. ACCESSIBLE BY EVERYONE
   getByRole        ← Preferred (reflects accessibility tree)
   getByLabelText   ← Forms
   getByPlaceholderText
   getByText        ← Non-interactive elements
   getByDisplayValue

2. SEMANTIC QUERIES
   getByAltText     ← Images
   getByTitle       ← Tooltips, title attribute

3. TEST IDs (Last Resort)
   getByTestId      ← Only when other queries aren't possible
```

**Examples:**
```tsx
// GOOD: Tests like a user
const button = screen.getByRole('button', { name: /submit/i });
const input = screen.getByLabelText(/email/i);
const heading = screen.getByRole('heading', { name: /welcome/i });

// BAD: Tests implementation
const button = container.querySelector('.submit-btn');
const input = wrapper.find('input').first();
```

### What to Test
```
ALWAYS:
├─ Business logic (pure functions)
├─ User authentication flows
├─ Payment/checkout flows
├─ Critical user journeys
├─ Form validation
├─ Error states and recovery

USUALLY:
├─ Complex component interactions
├─ Conditional rendering
├─ Data transformations
├─ Edge cases in critical paths

SOMETIMES:
├─ Integration between components
├─ API response handling
├─ Loading states

NEVER:
├─ Implementation details (state, props, methods)
├─ Third-party library internals
├─ Static content / copy
├─ CSS class names
├─ Component internal state shape
```

### Testing Levels

```
UNIT (Vitest)
├─ Pure functions
├─ Utility functions
├─ Custom hooks (renderHook)
├─ Data transformations
└─ Run: On save, pre-commit

COMPONENT (Testing Library + Vitest)
├─ User interactions
├─ Form submissions
├─ Conditional rendering
├─ Accessibility (axe-core)
├─ Error boundaries
└─ Run: Pre-commit, CI

E2E (Playwright)
├─ Critical user flows
├─ Authentication flows
├─ Checkout/payment flows
├─ Cross-browser testing
└─ Run: CI, pre-deploy
```

### Test Structure (AAA Pattern)
```tsx
describe('Component', () => {
  it('should do something when user does action', async () => {
    // Arrange
    render(<Component />);
    
    // Act
    await userEvent.click(screen.getByRole('button', { name: /submit/i }));
    
    // Assert
    expect(screen.getByText(/success/i)).toBeInTheDocument();
  });
});
```

### Async Testing
```tsx
// Wait for element to appear
await screen.findByRole('button', { name: /submit/i });

// Wait for element to disappear
await waitForElementToBeRemoved(() => screen.queryByText(/loading/i));

// Wait for assertion
await waitFor(() => {
  expect(screen.getByText(/success/i)).toBeInTheDocument();
});
```

### Accessibility Testing
```tsx
import { axe, toHaveNoViolations } from 'jest-axe';
expect.extend(toHaveNoViolations);

it('should have no accessibility violations', async () => {
  const { container } = render(<Component />);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

### Mock Best Practices
```tsx
// Mock at the boundary (API calls, not internal modules)
const server = setupServer(
  rest.get('/api/user', (req, res, ctx) => {
    return res(ctx.json({ name: 'John' }));
  })
);

// Don't mock what you don't own excessively
// Prefer integration tests over mocked unit tests when possible
```

### Coverage Guidelines
```
Target: 80% coverage on critical paths
Focus: Business logic, not UI boilerplate

Don't chase 100%:
├─ Coverage ≠ confidence
├─ Test behavior, not lines
└─ Some code is tested better manually
```

---

## 5.2 SECURITY (OWASP Top 10 2021)

### The Security Mindset
```
Assume all input is malicious.
Assume all secrets will leak if exposed.
Assume all users will try unexpected things.
```

### OWASP Top 10 2021 Compliance

```
A01: BROKEN ACCESS CONTROL
├─ Deny by default (except public resources)
├─ Implement access control once, reuse everywhere
├─ Enforce record ownership (users can only access their data)
├─ Disable directory listing
├─ Log access control failures, alert on repeated failures
├─ Rate limit API access
├─ Invalidate sessions on logout
└─ Use short-lived JWT tokens

A02: CRYPTOGRAPHIC FAILURES
├─ Classify data by sensitivity
├─ Don't store sensitive data unnecessarily
├─ Encrypt all data in transit (TLS 1.2+)
├─ Encrypt sensitive data at rest
├─ Use strong, up-to-date algorithms (AES-256, RSA-2048+)
├─ Never hardcode secrets
└─ Use authenticated encryption (not just encryption)

A03: INJECTION
├─ Use parameterized queries / prepared statements
├─ Use ORMs (Drizzle) with proper escaping
├─ Validate and sanitize all input
├─ Use allowlists, not blocklists
├─ Escape special characters for the target interpreter
└─ Use LIMIT to prevent mass disclosure on SQL injection

A04: INSECURE DESIGN
├─ Establish secure development lifecycle
├─ Use threat modeling for critical flows
├─ Integrate security from design phase
├─ Limit resource consumption per user/session
└─ Segregate tenants at all layers

A05: SECURITY MISCONFIGURATION
├─ Minimal platform (remove unused features)
├─ Review cloud storage permissions
├─ Disable default accounts/passwords
├─ Error handling doesn't reveal stack traces
├─ Security headers configured (see below)
└─ Keep dependencies updated

A06: VULNERABLE COMPONENTS
├─ Remove unused dependencies
├─ Inventory all components and versions
├─ Monitor CVE databases (npm audit, Snyk)
├─ Obtain components from official sources
└─ Pin versions, use lockfiles

A07: AUTHENTICATION FAILURES
├─ Use established auth solution (Clerk)
├─ Implement multi-factor authentication
├─ Don't ship default credentials
├─ Implement weak password checks
├─ Limit failed login attempts (rate limit)
└─ Use secure session management

A08: DATA INTEGRITY FAILURES
├─ Use digital signatures for critical data
├─ Verify npm/yarn integrity (lockfiles)
├─ Don't use untrusted serialization
├─ Review CI/CD pipeline security
└─ Ensure proper code review process

A09: LOGGING FAILURES
├─ Log authentication events
├─ Log access control failures
├─ Log input validation failures
├─ Ensure logs have integrity protection
├─ Establish monitoring and alerting
└─ Use centralized log management (Sentry)

A10: SERVER-SIDE REQUEST FORGERY (SSRF)
├─ Validate and sanitize all client-supplied URLs
├─ Use allowlist of permitted URLs/domains
├─ Disable HTTP redirections
├─ Don't send raw responses to clients
└─ Use network segmentation
```

### Security Headers (Mandatory)

```typescript
// next.config.js
const securityHeaders = [
  {
    key: 'Content-Security-Policy',
    value: `
      default-src 'self';
      script-src 'self' 'unsafe-inline' 'unsafe-eval';
      style-src 'self' 'unsafe-inline';
      img-src 'self' blob: data: https:;
      font-src 'self';
      object-src 'none';
      base-uri 'self';
      form-action 'self';
      frame-ancestors 'none';
      upgrade-insecure-requests;
    `.replace(/\n/g, '')
  },
  {
    key: 'Strict-Transport-Security',
    value: 'max-age=63072000; includeSubDomains; preload'
  },
  {
    key: 'X-Content-Type-Options',
    value: 'nosniff'
  },
  {
    key: 'X-Frame-Options',
    value: 'DENY'
  },
  {
    key: 'X-XSS-Protection',
    value: '0' // Disabled, rely on CSP instead
  },
  {
    key: 'Referrer-Policy',
    value: 'strict-origin-when-cross-origin'
  },
  {
    key: 'Permissions-Policy',
    value: 'camera=(), microphone=(), geolocation=(), browsing-topics=()'
  }
];

module.exports = {
  async headers() {
    return [{ source: '/(.*)', headers: securityHeaders }];
  },
};
```

### Content Security Policy (CSP Level 3)

**Strict CSP with Nonces (Recommended):**

```typescript
// middleware.ts - Generate nonce per request
import { NextResponse } from 'next/server';

export function middleware(request: Request) {
  const nonce = Buffer.from(crypto.randomUUID()).toString('base64');
  
  const cspHeader = `
    default-src 'self';
    script-src 'self' 'nonce-${nonce}' 'strict-dynamic';
    style-src 'self' 'nonce-${nonce}';
    img-src 'self' blob: data: https:;
    font-src 'self';
    object-src 'none';
    base-uri 'self';
    form-action 'self';
    frame-ancestors 'none';
    upgrade-insecure-requests;
  `.replace(/\s{2,}/g, ' ').trim();

  const response = NextResponse.next();
  response.headers.set('Content-Security-Policy', cspHeader);
  response.headers.set('x-nonce', nonce);
  
  return response;
}
```

```tsx
// app/layout.tsx - Use nonce in scripts
import { headers } from 'next/headers';
import Script from 'next/script';

export default function RootLayout({ children }) {
  const nonce = headers().get('x-nonce') ?? '';
  
  return (
    <html>
      <body>
        {children}
        <Script
          src="https://analytics.example.com/script.js"
          nonce={nonce}
        />
      </body>
    </html>
  );
}
```

**CSP Directives Reference:**

```
CSP DIRECTIVES (Level 3)
═══════════════════════════════════════════════════════════════

FETCH DIRECTIVES (Where resources load from)
─────────────────────────────────────────────────────────────
default-src     Fallback for all fetch directives
script-src      JavaScript sources
style-src       CSS sources
img-src         Image sources
font-src        Font sources
connect-src     XHR, fetch, WebSocket connections
media-src       Audio/video sources
object-src      <object>, <embed>, <applet> (set to 'none')
frame-src       <iframe> sources
worker-src      Web worker sources
child-src       Deprecated (use frame-src + worker-src)

DOCUMENT DIRECTIVES
─────────────────────────────────────────────────────────────
base-uri        Restricts <base> URLs (set to 'self')
sandbox         Enables sandbox (like iframe sandbox)

NAVIGATION DIRECTIVES
─────────────────────────────────────────────────────────────
form-action     Form submission URLs (set to 'self')
frame-ancestors Embedding (set to 'none' to prevent clickjacking)
navigate-to     Navigation destinations (CSP 3)

REPORTING DIRECTIVES
─────────────────────────────────────────────────────────────
report-uri      Deprecated, use report-to
report-to       Endpoint for violation reports

SOURCE VALUES
─────────────────────────────────────────────────────────────
'none'          Block all
'self'          Same origin only
'unsafe-inline' Allow inline (avoid if possible)
'unsafe-eval'   Allow eval() (avoid if possible)
'nonce-xxx'     Allow specific nonce
'sha256-xxx'    Allow specific hash
'strict-dynamic' Trust scripts loaded by trusted scripts
https:          Any HTTPS URL
data:           Data URIs (for images)
blob:           Blob URIs
```

**CSP Violation Reporting:**

```typescript
// Report CSP violations to monitoring
const cspHeader = `
  ...
  report-uri /api/csp-report;
  report-to csp-endpoint;
`;

// API route for CSP reports
// app/api/csp-report/route.ts
export async function POST(request: Request) {
  const report = await request.json();
  
  // Log to monitoring (Sentry, etc.)
  console.error('CSP Violation:', {
    documentUri: report['csp-report']?.['document-uri'],
    violatedDirective: report['csp-report']?.['violated-directive'],
    blockedUri: report['csp-report']?.['blocked-uri'],
  });
  
  return new Response(null, { status: 204 });
}
```

### Input Validation Pattern
```typescript
// ALWAYS validate at the boundary
export async function action(data: unknown) {
  const result = schema.safeParse(data);
  if (!result.success) {
    return { error: "Invalid input" };
  }
  // Now data is trusted
}
```

### Environment Variables
```
NEXT_PUBLIC_*:   Safe for browser (public URLs, feature flags)
No prefix:       Server-only (API keys, secrets, DB URLs)
```

Never expose server secrets to the client. Ever.

### Authentication Boundaries
```
Middleware:      Route protection (redirect if not authenticated)
Server Action:   First line auth check (return error if not authenticated)
API Route:       First line auth check (return 401 if not authenticated)
```

Check authentication before any operation.

---

## 5.3 PERFORMANCE

### Image Optimization
```tsx
<Image
  src="/hero.jpg"
  alt="Description"
  width={1200}
  height={600}
  priority              // For LCP images
  sizes="100vw"        // Or appropriate sizes
/>
```

Every image needs `width`, `height`, `alt`, and appropriate `sizes`.

### Font Optimization
```tsx
import { Inter } from 'next/font/google';

const inter = Inter({ 
  subsets: ['latin'],
  display: 'swap',
});
```

Use `next/font`. Always `display: 'swap'`.

### Bundle Size
```
Per-route JS:    ≤ 250KB (compressed)
First Load JS:   ≤ 100KB (compressed)
```

Monitor bundle size. Lazy load when appropriate.

---

## 5.4 SEO & STRUCTURED DATA

### Metadata (Every Page Requires)
```tsx
export const metadata: Metadata = {
  title: "Page Title | Site",          // Unique, <60 chars
  description: "...",                   // Compelling, <160 chars
  openGraph: {
    title: "...",
    description: "...",
    images: ["/og-image.jpg"],
    type: "website",
    siteName: "Your Site",
  },
  twitter: {
    card: "summary_large_image",
    title: "...",
    description: "...",
    images: ["/og-image.jpg"],
  },
  robots: {
    index: true,
    follow: true,
  },
  alternates: {
    canonical: "https://yoursite.com/page",
  },
};
```

### Schema.org Structured Data (JSON-LD)

**Organization:**
```tsx
// app/layout.tsx
<script
  type="application/ld+json"
  dangerouslySetInnerHTML={{
    __html: JSON.stringify({
      "@context": "https://schema.org",
      "@type": "Organization",
      "name": "Your Company",
      "url": "https://yoursite.com",
      "logo": "https://yoursite.com/logo.png",
      "sameAs": [
        "https://twitter.com/yourcompany",
        "https://linkedin.com/company/yourcompany"
      ]
    })
  }}
/>
```

**Website with Search:**
```tsx
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "Your Site",
  "url": "https://yoursite.com",
  "potentialAction": {
    "@type": "SearchAction",
    "target": "https://yoursite.com/search?q={search_term_string}",
    "query-input": "required name=search_term_string"
  }
}
```

**Article/Blog Post:**
```tsx
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Article Title",
  "description": "Article description",
  "image": "https://yoursite.com/article-image.jpg",
  "author": {
    "@type": "Person",
    "name": "Author Name"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Your Site",
    "logo": {
      "@type": "ImageObject",
      "url": "https://yoursite.com/logo.png"
    }
  },
  "datePublished": "2024-01-15",
  "dateModified": "2024-01-20"
}
```

**Product:**
```tsx
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Product Name",
  "image": "https://yoursite.com/product.jpg",
  "description": "Product description",
  "brand": {
    "@type": "Brand",
    "name": "Your Brand"
  },
  "offers": {
    "@type": "Offer",
    "price": "99.99",
    "priceCurrency": "USD",
    "availability": "https://schema.org/InStock"
  }
}
```

**FAQ:**
```tsx
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Question 1?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Answer 1"
      }
    }
  ]
}
```

**BreadcrumbList:**
```tsx
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://yoursite.com"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Products",
      "item": "https://yoursite.com/products"
    }
  ]
}
```

### Technical SEO Requirements
```
□ Unique <title> per page (<60 chars)
□ Meta description (<160 chars)
□ Canonical URL on all pages
□ Open Graph tags (title, description, image, type)
□ Twitter Card tags
□ Semantic heading hierarchy (one h1 per page)
□ Meaningful URLs (/pricing not /page/123)
□ sitemap.xml (auto-generated)
□ robots.txt
□ 404 page with helpful navigation
□ Mobile-friendly (viewport meta tag)
□ Fast load times (Core Web Vitals green)
□ Valid HTML (no major parsing errors)
□ Hreflang for multi-language sites
□ Image alt text on all meaningful images
```

### sitemap.xml
```tsx
// app/sitemap.ts
import { MetadataRoute } from 'next';

export default function sitemap(): MetadataRoute.Sitemap {
  return [
    {
      url: 'https://yoursite.com',
      lastModified: new Date(),
      changeFrequency: 'yearly',
      priority: 1,
    },
    {
      url: 'https://yoursite.com/about',
      lastModified: new Date(),
      changeFrequency: 'monthly',
      priority: 0.8,
    },
  ];
}
```

### robots.txt
```tsx
// app/robots.ts
import { MetadataRoute } from 'next';

export default function robots(): MetadataRoute.Robots {
  return {
    rules: {
      userAgent: '*',
      allow: '/',
      disallow: ['/api/', '/admin/'],
    },
    sitemap: 'https://yoursite.com/sitemap.xml',
  };
}
```

---

## 5.5 WEB APP MANIFEST (PWA)

The Web App Manifest is a W3C specification that defines how a PWA appears when installed on a device.

### Manifest File

```json
// public/manifest.json (or app/manifest.ts)
{
  "name": "My Application",
  "short_name": "MyApp",
  "description": "A description of your application",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#000000",
  "orientation": "portrait-primary",
  "scope": "/",
  "id": "/",
  "icons": [
    {
      "src": "/icons/icon-192x192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "/icons/icon-512x512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "/icons/icon-maskable-512x512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "maskable"
    }
  ],
  "screenshots": [
    {
      "src": "/screenshots/desktop.png",
      "sizes": "1280x720",
      "type": "image/png",
      "form_factor": "wide"
    },
    {
      "src": "/screenshots/mobile.png",
      "sizes": "750x1334",
      "type": "image/png",
      "form_factor": "narrow"
    }
  ],
  "shortcuts": [
    {
      "name": "New Project",
      "short_name": "New",
      "description": "Create a new project",
      "url": "/projects/new",
      "icons": [{ "src": "/icons/shortcut-new.png", "sizes": "96x96" }]
    }
  ],
  "categories": ["productivity", "utilities"]
}
```

### Next.js Manifest Generation

```tsx
// app/manifest.ts (Type-safe manifest)
import { MetadataRoute } from 'next';

export default function manifest(): MetadataRoute.Manifest {
  return {
    name: 'My Application',
    short_name: 'MyApp',
    description: 'A description of your application',
    start_url: '/',
    display: 'standalone',
    background_color: '#ffffff',
    theme_color: '#000000',
    icons: [
      {
        src: '/icons/icon-192x192.png',
        sizes: '192x192',
        type: 'image/png',
      },
      {
        src: '/icons/icon-512x512.png',
        sizes: '512x512',
        type: 'image/png',
      },
    ],
  };
}
```

### Icon Requirements

```
REQUIRED ICONS (Minimum)
─────────────────────────────────────────────────
192×192  PNG   General use, Android home screen
512×512  PNG   Splash screens, high-res displays

RECOMMENDED ICONS (Complete Set)
─────────────────────────────────────────────────
48×48    PNG   Android notification
72×72    PNG   Android low-res devices
96×96    PNG   Shortcut icons
128×128  PNG   Chrome Web Store
144×144  PNG   iOS retina (minimum for install)
152×152  PNG   iPad touch icon
167×167  PNG   iPad Pro
180×180  PNG   iPhone touch icon (apple-touch-icon)
192×192  PNG   Android home screen
384×384  PNG   Android high-res
512×512  PNG   Splash screen, maskable base

MASKABLE ICONS (Safe Zone)
─────────────────────────────────────────────────
512×512  PNG   purpose: "maskable"
               Safe zone: inner 80% circle
               Background should extend to edges
               Used for adaptive icon shapes
```

### Icon Configuration

```typescript
// Icon generation script (scripts/generate-icons.ts)
import sharp from 'sharp';
import fs from 'fs/promises';
import path from 'path';

const ICON_SIZES = [48, 72, 96, 128, 144, 152, 167, 180, 192, 384, 512];
const SOURCE_ICON = 'assets/icon-source.png'; // 1024×1024 recommended
const OUTPUT_DIR = 'public/icons';

async function generateIcons() {
  await fs.mkdir(OUTPUT_DIR, { recursive: true });

  for (const size of ICON_SIZES) {
    await sharp(SOURCE_ICON)
      .resize(size, size)
      .png()
      .toFile(path.join(OUTPUT_DIR, `icon-${size}x${size}.png`));
  }

  // Generate maskable icon with padding
  await sharp(SOURCE_ICON)
    .resize(410, 410) // 80% of 512 for safe zone
    .extend({
      top: 51,
      bottom: 51,
      left: 51,
      right: 51,
      background: { r: 255, g: 255, b: 255, alpha: 1 }
    })
    .png()
    .toFile(path.join(OUTPUT_DIR, 'icon-maskable-512x512.png'));
}

generateIcons();
```

### iOS/Safari Specific

```html
<!-- app/layout.tsx - Required Apple meta tags -->
<head>
  {/* iOS home screen */}
  <link rel="apple-touch-icon" href="/icons/apple-touch-icon.png" />
  <link rel="apple-touch-icon" sizes="152x152" href="/icons/icon-152x152.png" />
  <link rel="apple-touch-icon" sizes="180x180" href="/icons/icon-180x180.png" />
  
  {/* iOS standalone mode */}
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="default" />
  <meta name="apple-mobile-web-app-title" content="MyApp" />
  
  {/* iOS splash screens (startup images) */}
  <link 
    rel="apple-touch-startup-image" 
    href="/splash/iphone.png"
    media="(device-width: 375px) and (device-height: 812px)"
  />
</head>
```

### Display Modes

```
standalone    App looks like native app (recommended)
              No browser UI, own window
              
fullscreen    Takes entire screen
              No status bar (games, media)
              
minimal-ui    Minimal browser controls
              Back button, reload
              
browser       Normal browser tab
              Full browser chrome
```

### PWA Checklist

```
INSTALLABILITY (Required)
─────────────────────────────────────────────────
□ Web manifest linked in HTML <head>
□ name or short_name defined
□ start_url defined
□ display: standalone or fullscreen
□ Icon 192×192 PNG
□ Icon 512×512 PNG
□ HTTPS (or localhost)
□ Service worker registered

ENHANCED (Recommended)
─────────────────────────────────────────────────
□ Maskable icon for adaptive shapes
□ Apple touch icons for iOS
□ theme_color matches app branding
□ background_color matches splash
□ description for app stores
□ screenshots for install prompts
□ shortcuts for quick actions
□ categories for app stores

SERVICE WORKER (app/sw.ts or next-pwa)
─────────────────────────────────────────────────
□ Cache static assets
□ Offline fallback page
□ Background sync for forms
□ Push notification support
```

### Next.js PWA Setup

```bash
npm install next-pwa
```

```typescript
// next.config.js
const withPWA = require('next-pwa')({
  dest: 'public',
  register: true,
  skipWaiting: true,
  disable: process.env.NODE_ENV === 'development',
});

module.exports = withPWA({
  // Next.js config
});
```

---

## 5.6 API DESIGN (REST + OpenAPI 3.1 + RFC 9457)

### REST Conventions

```
RESOURCE NAMING
─────────────────────────────────────────────────
✓ Use nouns, not verbs:     /users, /projects
✗ Avoid verbs:              /getUsers, /createProject
✓ Use plurals:              /users, /projects
✗ Avoid singulars:          /user, /project
✓ Use kebab-case:           /user-settings
✗ Avoid camelCase:          /userSettings

HIERARCHY
─────────────────────────────────────────────────
/users                      Collection
/users/123                  Single resource
/users/123/projects         Nested collection
/users/123/projects/456     Nested resource

QUERY PARAMETERS
─────────────────────────────────────────────────
?page=1&limit=20            Pagination
?sort=createdAt&order=desc  Sorting
?filter[status]=active      Filtering
?include=author,comments    Related resources
?fields=id,name,email       Sparse fieldsets
```

### HTTP Methods (RFC 7231)

```
METHOD    SAFE   IDEMPOTENT   REQUEST BODY   USE CASE
───────────────────────────────────────────────────────────
GET       ✓      ✓            No             Retrieve resource(s)
POST      ✗      ✗            Yes            Create resource
PUT       ✗      ✓            Yes            Replace resource (full update)
PATCH     ✗      ✗            Yes            Partial update
DELETE    ✗      ✓            No             Remove resource
HEAD      ✓      ✓            No             Same as GET without body
OPTIONS   ✓      ✓            No             Describe options

Safe:       Does not modify server state
Idempotent: Multiple identical requests = same result as one
```

### HTTP Status Codes (RFC 7231)

```
2XX SUCCESS
─────────────────────────────────────────────────
200 OK                   Request succeeded (GET, PUT, PATCH)
201 Created              Resource created (POST) - include Location header
202 Accepted             Request accepted, processing async
204 No Content           Success, no response body (DELETE)

3XX REDIRECTION
─────────────────────────────────────────────────
301 Moved Permanently    Resource permanently moved
302 Found                Temporary redirect
304 Not Modified         Cached version is current

4XX CLIENT ERRORS
─────────────────────────────────────────────────
400 Bad Request          Malformed request syntax
401 Unauthorized         Authentication required/failed
403 Forbidden            Authenticated but not permitted
404 Not Found            Resource doesn't exist
405 Method Not Allowed   HTTP method not supported
409 Conflict             Request conflicts with current state
410 Gone                 Resource permanently deleted
422 Unprocessable Entity Validation failed (semantic errors)
429 Too Many Requests    Rate limit exceeded

5XX SERVER ERRORS
─────────────────────────────────────────────────
500 Internal Server Error  Unexpected server error
502 Bad Gateway            Invalid response from upstream
503 Service Unavailable    Server temporarily unavailable
504 Gateway Timeout        Upstream timeout
```

### API Route Template
```typescript
import { NextResponse } from "next/server";
import { z } from "zod";
import { auth } from "@/lib/auth";

const schema = z.object({
  // Define input schema
});

export async function POST(request: Request) {
  // 1. Authenticate
  const session = await auth();
  if (!session) {
    return NextResponse.json(
      { error: { code: "UNAUTHORIZED", message: "Sign in required" } },
      { status: 401 }
    );
  }

  // 2. Validate input
  const body = await request.json();
  const result = schema.safeParse(body);
  if (!result.success) {
    return NextResponse.json(
      { error: { code: "VALIDATION_ERROR", message: "Invalid request", details: result.error.flatten() } },
      { status: 422 }  // 422 for validation errors, not 400
    );
  }

  // 3. Process
  try {
    const data = await createResource(result.data);
    return NextResponse.json(
      { data },
      { 
        status: 201,  // 201 for created
        headers: { Location: `/api/resources/${data.id}` }
      }
    );
  } catch (error) {
    console.error('[API] Error:', error);
    return NextResponse.json(
      { error: { code: "INTERNAL_ERROR", message: "Something went wrong" } },
      { status: 500 }
    );
  }
}
```

### Response Format (JSON:API Inspired)

```typescript
// Success - Single resource
{
  data: {
    id: "123",
    type: "user",
    attributes: { name: "John", email: "john@example.com" }
  }
}

// Success - Collection
{
  data: [...],
  meta: {
    total: 100,
    page: 1,
    limit: 20
  }
}
```

### Error Response Format (RFC 9457 Problem Details)

The RFC 9457 standard defines a machine-readable format for API errors using `application/problem+json`:

```typescript
// RFC 9457 Problem Details Interface
interface ProblemDetails {
  type: string;       // URI identifying the problem type (required)
  title: string;      // Human-readable summary (should not change)
  status: number;     // HTTP status code
  detail?: string;    // Human-readable explanation specific to this occurrence
  instance?: string;  // URI identifying the specific occurrence
  [key: string]: unknown; // Extension fields allowed
}
```

**Standard Error Responses:**

```typescript
// 400 Bad Request
{
  "type": "https://api.example.com/problems/validation-error",
  "title": "Validation Error",
  "status": 400,
  "detail": "The request body contains invalid fields",
  "instance": "/api/users/123",
  "errors": [
    { "field": "email", "message": "Must be a valid email address" },
    { "field": "age", "message": "Must be a positive integer" }
  ]
}

// 401 Unauthorized
{
  "type": "https://api.example.com/problems/unauthorized",
  "title": "Unauthorized",
  "status": 401,
  "detail": "Authentication is required to access this resource"
}

// 403 Forbidden
{
  "type": "https://api.example.com/problems/forbidden",
  "title": "Forbidden",
  "status": 403,
  "detail": "You do not have permission to access this resource"
}

// 404 Not Found
{
  "type": "https://api.example.com/problems/not-found",
  "title": "Resource Not Found",
  "status": 404,
  "detail": "User with ID '123' does not exist",
  "instance": "/api/users/123"
}

// 409 Conflict
{
  "type": "https://api.example.com/problems/conflict",
  "title": "Resource Conflict",
  "status": 409,
  "detail": "A user with this email already exists"
}

// 422 Unprocessable Entity
{
  "type": "https://api.example.com/problems/unprocessable",
  "title": "Unprocessable Entity",
  "status": 422,
  "detail": "The request was well-formed but semantically invalid",
  "errors": [
    { "field": "startDate", "message": "Start date must be before end date" }
  ]
}

// 429 Too Many Requests
{
  "type": "https://api.example.com/problems/rate-limited",
  "title": "Rate Limit Exceeded",
  "status": 429,
  "detail": "You have exceeded the rate limit of 100 requests per minute",
  "retryAfter": 60
}

// 500 Internal Server Error
{
  "type": "https://api.example.com/problems/internal-error",
  "title": "Internal Server Error",
  "status": 500,
  "detail": "An unexpected error occurred. Please try again later.",
  "instance": "/api/users/123",
  "traceId": "abc123-def456"  // For debugging, never expose stack traces
}
```

**Problem Details Helper:**

```typescript
// lib/problem-details.ts
import { NextResponse } from "next/server";

interface ProblemDetailsOptions {
  type: string;
  title: string;
  status: number;
  detail?: string;
  instance?: string;
  extensions?: Record<string, unknown>;
}

export function problemResponse(options: ProblemDetailsOptions): NextResponse {
  const { type, title, status, detail, instance, extensions } = options;
  
  return NextResponse.json(
    {
      type: `https://api.example.com/problems/${type}`,
      title,
      status,
      ...(detail && { detail }),
      ...(instance && { instance }),
      ...extensions,
    },
    {
      status,
      headers: {
        "Content-Type": "application/problem+json",
      },
    }
  );
}

// Common problem types
export const Problems = {
  unauthorized: () => problemResponse({
    type: "unauthorized",
    title: "Unauthorized",
    status: 401,
  }),
  
  forbidden: () => problemResponse({
    type: "forbidden",
    title: "Forbidden",
    status: 403,
  }),
  
  notFound: (resource: string, id: string) => problemResponse({
    type: "not-found",
    title: "Resource Not Found",
    status: 404,
    detail: `${resource} with ID '${id}' does not exist`,
  }),
  
  validationError: (errors: Array<{ field: string; message: string }>) => problemResponse({
    type: "validation-error",
    title: "Validation Error",
    status: 422,
    detail: "The request contains invalid fields",
    extensions: { errors },
  }),
  
  rateLimited: (retryAfter: number) => problemResponse({
    type: "rate-limited",
    title: "Rate Limit Exceeded",
    status: 429,
    extensions: { retryAfter },
  }),
  
  internalError: (traceId?: string) => problemResponse({
    type: "internal-error",
    title: "Internal Server Error",
    status: 500,
    detail: "An unexpected error occurred",
    extensions: traceId ? { traceId } : {},
  }),
};
```

**Usage in API Routes:**

```typescript
import { Problems } from "@/lib/problem-details";

export async function GET(
  request: Request,
  { params }: { params: { id: string } }
) {
  const session = await auth();
  if (!session) {
    return Problems.unauthorized();
  }

  const user = await db.user.findUnique({ where: { id: params.id } });
  if (!user) {
    return Problems.notFound("User", params.id);
  }

  return NextResponse.json({ data: user });
}
```

### Rate Limiting Headers

```
X-RateLimit-Limit:      100        Max requests per window
X-RateLimit-Remaining:  95         Remaining requests
X-RateLimit-Reset:      1640995200 Unix timestamp when limit resets
Retry-After:            60         Seconds until retry (on 429)
```

### Pagination

```typescript
// Cursor-based (preferred for large datasets)
{
  data: [...],
  meta: {
    hasMore: true,
    nextCursor: "eyJpZCI6MTAwfQ=="
  }
}

// Offset-based (simpler, for small datasets)
{
  data: [...],
  meta: {
    total: 1000,
    page: 1,
    limit: 20,
    totalPages: 50
  }
}
```

### API Versioning

```
URL path (recommended):   /api/v1/users
Header:                   Accept: application/vnd.api+json;version=1
Query param:              /api/users?version=1
```

### OpenAPI 3.1 Documentation (Mandatory)

Every API must be documented using OpenAPI 3.1 specification:

```yaml
# openapi.yaml
openapi: "3.1.0"
info:
  title: "My API"
  version: "1.0.0"
  description: "API description"
  contact:
    name: "API Support"
    email: "support@example.com"
  license:
    name: "MIT"
    url: "https://opensource.org/licenses/MIT"

servers:
  - url: "https://api.example.com/v1"
    description: "Production"
  - url: "https://staging-api.example.com/v1"
    description: "Staging"

paths:
  /users:
    get:
      operationId: "getUsers"
      summary: "List all users"
      description: "Retrieve a paginated list of users"
      tags:
        - "Users"
      parameters:
        - name: "page"
          in: "query"
          schema:
            type: "integer"
            default: 1
        - name: "limit"
          in: "query"
          schema:
            type: "integer"
            default: 20
            maximum: 100
      responses:
        "200":
          description: "Successful response"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/UserList"
        "401":
          $ref: "#/components/responses/Unauthorized"
        "500":
          $ref: "#/components/responses/InternalError"

    post:
      operationId: "createUser"
      summary: "Create a user"
      tags:
        - "Users"
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CreateUserRequest"
      responses:
        "201":
          description: "User created"
          headers:
            Location:
              schema:
                type: "string"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/User"
        "422":
          $ref: "#/components/responses/ValidationError"

components:
  schemas:
    User:
      type: "object"
      required:
        - "id"
        - "email"
        - "name"
      properties:
        id:
          type: "string"
          format: "uuid"
        email:
          type: "string"
          format: "email"
        name:
          type: "string"
          minLength: 1
          maxLength: 100
        createdAt:
          type: "string"
          format: "date-time"

    CreateUserRequest:
      type: "object"
      required:
        - "email"
        - "name"
      properties:
        email:
          type: "string"
          format: "email"
        name:
          type: "string"
          minLength: 1
          maxLength: 100

    # RFC 9457 Problem Details
    ProblemDetails:
      type: "object"
      required:
        - "type"
        - "title"
        - "status"
      properties:
        type:
          type: "string"
          format: "uri"
        title:
          type: "string"
        status:
          type: "integer"
        detail:
          type: "string"
        instance:
          type: "string"
          format: "uri"

  responses:
    Unauthorized:
      description: "Authentication required"
      content:
        application/problem+json:
          schema:
            $ref: "#/components/schemas/ProblemDetails"

    ValidationError:
      description: "Validation failed"
      content:
        application/problem+json:
          schema:
            allOf:
              - $ref: "#/components/schemas/ProblemDetails"
              - type: "object"
                properties:
                  errors:
                    type: "array"
                    items:
                      type: "object"
                      properties:
                        field:
                          type: "string"
                        message:
                          type: "string"

    InternalError:
      description: "Server error"
      content:
        application/problem+json:
          schema:
            $ref: "#/components/schemas/ProblemDetails"

  securitySchemes:
    bearerAuth:
      type: "http"
      scheme: "bearer"
      bearerFormat: "JWT"

security:
  - bearerAuth: []
```

**OpenAPI Requirements Checklist:**

```
DOCUMENTATION
─────────────────────────────────────────────────
✓ Every endpoint has operationId (unique identifier)
✓ Every endpoint has summary and description
✓ Every endpoint is tagged for grouping
✓ Every parameter has description and constraints
✓ Every request body has schema with validation
✓ Every response has schema (including errors)
✓ All schemas use $ref for reusability

VALIDATION
─────────────────────────────────────────────────
✓ Required fields marked in schema
✓ String constraints: minLength, maxLength, pattern
✓ Number constraints: minimum, maximum
✓ Array constraints: minItems, maxItems
✓ Format hints: email, uri, uuid, date-time

ERRORS (RFC 9457)
─────────────────────────────────────────────────
✓ All error responses use application/problem+json
✓ Error schemas extend ProblemDetails base
✓ Common errors in components/responses

SECURITY
─────────────────────────────────────────────────
✓ Security schemes defined in components
✓ Global security or per-operation security
✓ Protected endpoints documented
```

**Generating Types from OpenAPI:**

```bash
# Generate TypeScript types from OpenAPI spec
npx openapi-typescript openapi.yaml -o src/types/api.ts

# Generate client SDK
npx @hey-api/openapi-ts -i openapi.yaml -o src/client
```

### Error Code Standards

```typescript
// Authentication
UNAUTHORIZED          401   Not authenticated
INVALID_TOKEN         401   Token expired/invalid
FORBIDDEN             403   Not permitted

// Validation
VALIDATION_ERROR      422   Input validation failed
MISSING_FIELD         422   Required field missing
INVALID_FORMAT        422   Wrong data format

// Resources
NOT_FOUND             404   Resource doesn't exist
ALREADY_EXISTS        409   Resource already exists
CONFLICT              409   State conflict

// Rate Limiting
RATE_LIMITED          429   Too many requests

// Server
INTERNAL_ERROR        500   Unexpected error
SERVICE_UNAVAILABLE   503   Temporarily unavailable
```

---

## 5.7 CODE STYLE

Code should read like well-written prose.

### Naming
```typescript
// Functions: verb + noun
function getUser() {}
function createProject() {}
function validateInput() {}

// Booleans: is/has/should prefix
const isLoading = true;
const hasError = false;
const shouldRefetch = true;

// Event handlers: handle + event
function handleClick() {}
function handleSubmit() {}
function handleChange() {}

// Components: noun (what it is)
function UserProfile() {}
function PricingCard() {}
function NavigationMenu() {}
```

### Structure
```typescript
// Imports: external, then internal, then relative
import { useState } from "react";
import { cn } from "@/lib/utils";
import { Button } from "./button";

// Early returns for guard clauses
function Component({ user }: Props) {
  if (!user) return null;
  if (user.isBlocked) return <Blocked />;
  
  // Main logic
  return <Profile user={user} />;
}

// Destructure props
function Component({ title, description, onClick }: Props) {}
```

### Comments
```typescript
// Do: Explain WHY, not WHAT
// Compensate for API returning dates as strings
const date = new Date(response.createdAt);

// Don't: State the obvious
// Set loading to true
setLoading(true);
```

---

## 5.8 TANSTACK QUERY PATTERNS

### Query Key Factory
```typescript
// lib/queries/users.ts
export const userKeys = {
  all: ['users'] as const,
  lists: () => [...userKeys.all, 'list'] as const,
  list: (filters: UserFilters) => [...userKeys.lists(), filters] as const,
  details: () => [...userKeys.all, 'detail'] as const,
  detail: (id: string) => [...userKeys.details(), id] as const,
};

// Usage
useQuery({
  queryKey: userKeys.detail(userId),
  queryFn: () => getUser(userId),
});
```

### Mutations with Optimistic Updates
```typescript
const mutation = useMutation({
  mutationFn: updateUser,
  onMutate: async (newData) => {
    await queryClient.cancelQueries({ queryKey: userKeys.detail(id) });
    const previous = queryClient.getQueryData(userKeys.detail(id));
    queryClient.setQueryData(userKeys.detail(id), newData);
    return { previous };
  },
  onError: (err, newData, context) => {
    queryClient.setQueryData(userKeys.detail(id), context?.previous);
  },
  onSettled: () => {
    queryClient.invalidateQueries({ queryKey: userKeys.detail(id) });
  },
});
```

### Query Client Setup
```typescript
// lib/query-client.ts
import { QueryClient } from '@tanstack/react-query';

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60 * 1000,        // 1 minute
      gcTime: 5 * 60 * 1000,       // 5 minutes
      retry: 1,
      refetchOnWindowFocus: false,
    },
  },
});
```

---

## 5.9 TOAST & NOTIFICATION PATTERNS

### Toast Setup (sonner)
```typescript
// app/layout.tsx
import { Toaster } from 'sonner';

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Toaster 
          position="bottom-right"
          richColors
          closeButton
        />
      </body>
    </html>
  );
}
```

### Toast Usage
```typescript
import { toast } from 'sonner';

// Success
toast.success('Changes saved');

// Error
toast.error('Failed to save changes');

// Promise (loading → success/error)
toast.promise(saveData(), {
  loading: 'Saving...',
  success: 'Saved!',
  error: 'Failed to save',
});

// With action
toast('Item deleted', {
  action: {
    label: 'Undo',
    onClick: () => undoDelete(),
  },
});
```

### Toast Principles
```
- Success: Brief, no action needed
- Error: Explain what happened + how to fix
- Loading: Show progress for >1s operations
- Undo: Offer for destructive actions
```

---

## 5.10 MODAL & DIALOG PATTERNS

### Dialog Template
```tsx
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
} from "@/components/ui/dialog";

export function ConfirmDialog({
  trigger,
  title,
  description,
  onConfirm,
  destructive = false,
}: ConfirmDialogProps) {
  const [open, setOpen] = useState(false);

  return (
    <Dialog open={open} onOpenChange={setOpen}>
      <DialogTrigger asChild>{trigger}</DialogTrigger>
      <DialogContent>
        <DialogHeader>
          <DialogTitle>{title}</DialogTitle>
          <DialogDescription>{description}</DialogDescription>
        </DialogHeader>
        <DialogFooter>
          <Button variant="outline" onClick={() => setOpen(false)}>
            Cancel
          </Button>
          <Button
            variant={destructive ? "destructive" : "default"}
            onClick={() => {
              onConfirm();
              setOpen(false);
            }}
          >
            Confirm
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  );
}
```

### Modal Principles
```
- Focus trapped inside modal
- Escape closes modal
- Click outside closes (unless destructive)
- Return focus on close
- Scroll locked on body
```

---

## 5.11 DATABASE PATTERNS (DRIZZLE)

### Schema Definition
```typescript
// db/schema.ts
import { pgTable, text, timestamp, uuid } from 'drizzle-orm/pg-core';

export const users = pgTable('users', {
  id: uuid('id').defaultRandom().primaryKey(),
  email: text('email').notNull().unique(),
  name: text('name').notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
});

export type User = typeof users.$inferSelect;
export type NewUser = typeof users.$inferInsert;
```

### Database Client
```typescript
// db/index.ts
import { drizzle } from 'drizzle-orm/neon-http';
import { neon } from '@neondatabase/serverless';
import * as schema from './schema';

const sql = neon(process.env.DATABASE_URL!);
export const db = drizzle(sql, { schema });
```

### Query Patterns
```typescript
// Get one
const user = await db.query.users.findFirst({
  where: eq(users.id, id),
});

// Get many with filter
const activeUsers = await db.query.users.findMany({
  where: eq(users.status, 'active'),
  orderBy: desc(users.createdAt),
  limit: 10,
});

// Insert
const [newUser] = await db.insert(users)
  .values({ email, name })
  .returning();

// Update
await db.update(users)
  .set({ name, updatedAt: new Date() })
  .where(eq(users.id, id));

// Delete
await db.delete(users).where(eq(users.id, id));
```

---

## 5.12 ENVIRONMENT CONFIGURATION

### Environment Files
```
.env.local          # Local development (git-ignored)
.env.development    # Development defaults
.env.production     # Production defaults
.env.example        # Template for team (committed)
```

### Environment Schema
```typescript
// env.ts
import { z } from 'zod';

const envSchema = z.object({
  // Server-only
  DATABASE_URL: z.string().url(),
  CLERK_SECRET_KEY: z.string().min(1),
  STRIPE_SECRET_KEY: z.string().min(1),
  RESEND_API_KEY: z.string().min(1),
  
  // Public (browser-safe)
  NEXT_PUBLIC_APP_URL: z.string().url(),
  NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY: z.string().min(1),
  NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY: z.string().min(1),
});

export const env = envSchema.parse(process.env);
```

### Environment Validation
```typescript
// Validate at build time
// next.config.js
import './env';
```

Never deploy without validating environment variables.

---

## 5.13 DATE & TIME (ISO 8601)

All dates and times must use ISO 8601 format for consistency, sortability, and international compatibility.

### Format Reference

```
DATE FORMATS (ISO 8601)
═══════════════════════════════════════════════════════════════

DATES
─────────────────────────────────────────────────────────────
YYYY-MM-DD              2024-12-04      Complete date
YYYY-MM                 2024-12         Year and month
YYYY                    2024            Year only

TIMES (24-hour)
─────────────────────────────────────────────────────────────
hh:mm:ss                14:30:00        Hours, minutes, seconds
hh:mm:ss.sss            14:30:00.123    With milliseconds
hh:mm                   14:30           Hours and minutes

DATETIME (Combined)
─────────────────────────────────────────────────────────────
YYYY-MM-DDThh:mm:ssZ           2024-12-04T14:30:00Z      UTC
YYYY-MM-DDThh:mm:ss±hh:mm      2024-12-04T14:30:00-05:00 With offset
YYYY-MM-DDThh:mm:ss.sssZ       2024-12-04T14:30:00.123Z  With ms

DURATIONS
─────────────────────────────────────────────────────────────
P1Y                     1 year
P1M                     1 month
P1D                     1 day
PT1H                    1 hour
PT1M                    1 minute
PT1S                    1 second
P1Y2M3DT4H5M6S          1 year, 2 months, 3 days, 4h 5m 6s
```

### Implementation Rules

```typescript
// ✓ CORRECT: Always use ISO 8601
const createdAt = new Date().toISOString();
// Output: "2024-12-04T14:30:00.123Z"

// ✓ CORRECT: Store and transmit in UTC
const utcDate = date.toISOString();

// ✓ CORRECT: Display in user's timezone
const localDate = new Intl.DateTimeFormat('en-US', {
  dateStyle: 'medium',
  timeStyle: 'short',
  timeZone: userTimeZone,
}).format(new Date(isoString));

// ✗ WRONG: Ambiguous formats
const badDate = "12/04/2024";  // US or UK format?
const badDate2 = "04-12-2024"; // Ambiguous

// ✗ WRONG: Locale-dependent strings in storage/API
const badDate3 = date.toLocaleDateString(); // Don't store this
```

### Database Storage

```typescript
// Drizzle: Use timestamp with timezone
import { timestamp } from 'drizzle-orm/pg-core';

export const posts = pgTable('posts', {
  id: text('id').primaryKey(),
  createdAt: timestamp('created_at', { withTimezone: true })
    .defaultNow()
    .notNull(),
  updatedAt: timestamp('updated_at', { withTimezone: true })
    .defaultNow()
    .notNull(),
  publishedAt: timestamp('published_at', { withTimezone: true }),
});
```

### API Responses

```typescript
// Always return ISO 8601 strings in API responses
return NextResponse.json({
  data: {
    id: user.id,
    createdAt: user.createdAt.toISOString(),  // "2024-12-04T14:30:00.123Z"
    updatedAt: user.updatedAt.toISOString(),
  }
});
```

### Date Library (date-fns)

```typescript
import { parseISO, formatISO, format } from 'date-fns';
import { formatInTimeZone } from 'date-fns-tz';

// Parse ISO string
const date = parseISO('2024-12-04T14:30:00Z');

// Format to ISO
const isoString = formatISO(date);

// Display in user's timezone
const displayDate = formatInTimeZone(
  date,
  userTimeZone,
  'MMM d, yyyy h:mm a'
);
```

### ISO 8601 Checklist

```
STORAGE & TRANSMISSION
─────────────────────────────────────────────────────────────
□ Store all dates in UTC
□ Use ISO 8601 format in database
□ Transmit ISO 8601 strings in API
□ Include timezone offset when needed
□ Use millisecond precision for sorting

DISPLAY
─────────────────────────────────────────────────────────────
□ Convert to user's timezone for display
□ Use Intl.DateTimeFormat for localized display
□ Never display raw ISO strings to users
□ Handle timezone display preferences
```

---

## 5.14 INTERNATIONALIZATION (BCP 47)

Use BCP 47 language tags for all locale and language identification.

### BCP 47 Format

```
LANGUAGE TAG STRUCTURE
═══════════════════════════════════════════════════════════════

language[-script][-region][-variant]

COMPONENTS
─────────────────────────────────────────────────────────────
language    2-3 letters    ISO 639-1/2     en, es, zh, ja
script      4 letters      ISO 15924       Latn, Hans, Cyrl
region      2 letters      ISO 3166-1      US, GB, CN, JP
            3 digits       UN M.49         419 (Latin America)

EXAMPLES
─────────────────────────────────────────────────────────────
en                  English (generic)
en-US               English (United States)
en-GB               English (United Kingdom)
es                  Spanish (generic)
es-ES               Spanish (Spain)
es-419              Spanish (Latin America)
zh-Hans             Chinese (Simplified script)
zh-Hant             Chinese (Traditional script)
zh-Hans-CN          Chinese (Simplified, China)
zh-Hant-TW          Chinese (Traditional, Taiwan)
sr-Cyrl             Serbian (Cyrillic script)
sr-Latn             Serbian (Latin script)
pt-BR               Portuguese (Brazil)
pt-PT               Portuguese (Portugal)
```

### Next.js i18n Configuration

```typescript
// next.config.js
module.exports = {
  i18n: {
    locales: ['en-US', 'es-ES', 'fr-FR', 'de-DE', 'ja-JP', 'zh-Hans'],
    defaultLocale: 'en-US',
    localeDetection: true,
  },
};
```

### HTML lang Attribute

```tsx
// app/layout.tsx
export default function RootLayout({
  children,
  params: { locale },
}: {
  children: React.ReactNode;
  params: { locale: string };
}) {
  return (
    <html lang={locale}>  {/* BCP 47 tag */}
      <body>{children}</body>
    </html>
  );
}
```

### JavaScript Intl API

```typescript
// Number formatting
const price = new Intl.NumberFormat('en-US', {
  style: 'currency',
  currency: 'USD',
}).format(1234.56);
// Output: "$1,234.56"

const priceDE = new Intl.NumberFormat('de-DE', {
  style: 'currency',
  currency: 'EUR',
}).format(1234.56);
// Output: "1.234,56 €"

// Date formatting
const date = new Intl.DateTimeFormat('en-US', {
  dateStyle: 'long',
}).format(new Date());
// Output: "December 4, 2024"

const dateJP = new Intl.DateTimeFormat('ja-JP', {
  dateStyle: 'long',
}).format(new Date());
// Output: "2024年12月4日"

// Relative time
const rtf = new Intl.RelativeTimeFormat('en-US', { numeric: 'auto' });
rtf.format(-1, 'day');    // "yesterday"
rtf.format(2, 'hour');    // "in 2 hours"

// List formatting
const list = new Intl.ListFormat('en-US', { type: 'conjunction' });
list.format(['Apple', 'Banana', 'Cherry']);
// Output: "Apple, Banana, and Cherry"

// Pluralization
const pr = new Intl.PluralRules('en-US');
pr.select(0);  // "other"
pr.select(1);  // "one"
pr.select(2);  // "other"
```

### Translation Files Structure

```
locales/
├── en-US/
│   ├── common.json
│   ├── auth.json
│   └── errors.json
├── es-ES/
│   ├── common.json
│   ├── auth.json
│   └── errors.json
└── ...
```

```json
// locales/en-US/common.json
{
  "greeting": "Hello, {name}!",
  "items": {
    "one": "{count} item",
    "other": "{count} items"
  },
  "price": "{amount, number, ::currency/USD}"
}
```

### i18n Checklist

```
LANGUAGE TAGS
─────────────────────────────────────────────────────────────
□ Use BCP 47 format for all locale identifiers
□ Set <html lang="..."> attribute
□ Include lang attribute on translated content
□ Store user locale preference in BCP 47 format

FORMATTING
─────────────────────────────────────────────────────────────
□ Use Intl API for numbers, dates, currencies
□ Use Intl.RelativeTimeFormat for relative times
□ Use Intl.PluralRules for pluralization
□ Never hardcode date/number formats

CONTENT
─────────────────────────────────────────────────────────────
□ Externalize all user-facing strings
□ Support RTL languages (Arabic, Hebrew)
□ Handle text expansion (German ~30% longer)
□ Use ICU message format for complex strings
```

---

## 5.15 OBSERVABILITY (OpenTelemetry)

OpenTelemetry provides vendor-neutral observability with traces, metrics, and logs.

### The Three Pillars

```
OBSERVABILITY SIGNALS
═══════════════════════════════════════════════════════════════

TRACES
─────────────────────────────────────────────────────────────
Track request flow across services
├─ Span: Unit of work with start/end time
├─ Trace ID: Unique identifier for request
├─ Span ID: Unique identifier for operation
└─ Parent Span ID: Links spans together

METRICS
─────────────────────────────────────────────────────────────
Quantitative measurements over time
├─ Counter: Monotonically increasing value
├─ Gauge: Current value (can go up/down)
├─ Histogram: Distribution of values
└─ Summary: Pre-calculated percentiles

LOGS
─────────────────────────────────────────────────────────────
Timestamped records of events
├─ Structured: JSON with consistent schema
├─ Correlated: Linked to traces via IDs
└─ Contextual: Include relevant attributes
```

### Setup (Next.js)

```typescript
// instrumentation.ts
export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') {
    const { NodeSDK } = await import('@opentelemetry/sdk-node');
    const { OTLPTraceExporter } = await import(
      '@opentelemetry/exporter-trace-otlp-http'
    );
    const { OTLPMetricExporter } = await import(
      '@opentelemetry/exporter-metrics-otlp-http'
    );
    const { getNodeAutoInstrumentations } = await import(
      '@opentelemetry/auto-instrumentations-node'
    );
    const { Resource } = await import('@opentelemetry/resources');
    const { ATTR_SERVICE_NAME, ATTR_SERVICE_VERSION } = await import(
      '@opentelemetry/semantic-conventions'
    );

    const sdk = new NodeSDK({
      resource: new Resource({
        [ATTR_SERVICE_NAME]: 'my-app',
        [ATTR_SERVICE_VERSION]: process.env.npm_package_version,
      }),
      traceExporter: new OTLPTraceExporter({
        url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT + '/v1/traces',
      }),
      metricReader: new OTLPMetricExporter({
        url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT + '/v1/metrics',
      }),
      instrumentations: [getNodeAutoInstrumentations()],
    });

    sdk.start();
  }
}
```

### Structured Logging

```typescript
// lib/logger.ts
import pino from 'pino';

export const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  formatters: {
    level: (label) => ({ level: label }),
  },
  base: {
    service: 'my-app',
    version: process.env.npm_package_version,
    env: process.env.NODE_ENV,
  },
  // Writes to stdout (12-Factor compliant)
  transport: process.env.NODE_ENV === 'development'
    ? { target: 'pino-pretty' }
    : undefined,
});

// Usage with context
logger.info({ userId, action: 'login' }, 'User logged in');
logger.error({ error, requestId }, 'Request failed');
logger.warn({ rateLimitRemaining: 5 }, 'Approaching rate limit');
```

### Custom Spans

```typescript
import { trace, SpanStatusCode } from '@opentelemetry/api';

const tracer = trace.getTracer('my-app');

export async function processOrder(orderId: string) {
  return tracer.startActiveSpan('processOrder', async (span) => {
    try {
      span.setAttribute('order.id', orderId);
      
      // Nested span for sub-operation
      await tracer.startActiveSpan('validatePayment', async (childSpan) => {
        const result = await validatePayment(orderId);
        childSpan.setAttribute('payment.valid', result.valid);
        childSpan.end();
      });
      
      span.setStatus({ code: SpanStatusCode.OK });
      return { success: true };
    } catch (error) {
      span.setStatus({
        code: SpanStatusCode.ERROR,
        message: error.message,
      });
      span.recordException(error);
      throw error;
    } finally {
      span.end();
    }
  });
}
```

### Custom Metrics

```typescript
import { metrics } from '@opentelemetry/api';

const meter = metrics.getMeter('my-app');

// Counter (monotonically increasing)
const requestCounter = meter.createCounter('http.requests.total', {
  description: 'Total HTTP requests',
});
requestCounter.add(1, { method: 'GET', route: '/api/users' });

// Histogram (distribution of values)
const requestDuration = meter.createHistogram('http.request.duration', {
  description: 'HTTP request duration in milliseconds',
  unit: 'ms',
});
requestDuration.record(150, { method: 'GET', route: '/api/users' });

// Gauge (current value)
const activeConnections = meter.createObservableGauge(
  'db.connections.active',
  {
    description: 'Active database connections',
  }
);
activeConnections.addCallback((result) => {
  result.observe(pool.activeCount);
});
```

### Log Correlation

```typescript
import { trace, context } from '@opentelemetry/api';

// Extract trace context for log correlation
function getTraceContext() {
  const span = trace.getSpan(context.active());
  if (!span) return {};
  
  const spanContext = span.spanContext();
  return {
    traceId: spanContext.traceId,
    spanId: spanContext.spanId,
  };
}

// Include in logs
logger.info({
  ...getTraceContext(),
  userId,
  action: 'order.created',
}, 'Order created successfully');
```

### Observability Checklist

```
TRACES
─────────────────────────────────────────────────────────────
□ Auto-instrumentation enabled for HTTP, DB
□ Custom spans for business operations
□ Trace context propagated across services
□ Meaningful span names and attributes
□ Error recording with exceptions

METRICS
─────────────────────────────────────────────────────────────
□ Request count and latency tracked
□ Error rates monitored
□ Business metrics (orders, signups)
□ Resource metrics (CPU, memory, connections)
□ SLI/SLO metrics defined

LOGS
─────────────────────────────────────────────────────────────
□ Structured JSON logging
□ Log levels used appropriately
□ Trace IDs included in logs
□ Sensitive data redacted
□ Logs written to stdout (12-Factor)

ALERTS
─────────────────────────────────────────────────────────────
□ Error rate thresholds defined
□ Latency percentile alerts (p95, p99)
□ Resource utilization alerts
□ Business metric anomaly detection
```

---

## 5.16 AUTHENTICATION (OAuth 2.1 / OIDC)

Follow OAuth 2.1 best practices for secure authentication.

### OAuth 2.1 Key Requirements

```
OAUTH 2.1 MANDATORY REQUIREMENTS
═══════════════════════════════════════════════════════════════

PKCE REQUIRED
─────────────────────────────────────────────────────────────
✓ PKCE (Proof Key for Code Exchange) is REQUIRED for all clients
✓ Use S256 challenge method (not plain)
✓ Generate cryptographically random code_verifier (43-128 chars)
✓ Never store code_verifier in URL or localStorage

DEPRECATED FLOWS (DO NOT USE)
─────────────────────────────────────────────────────────────
✗ Implicit Grant (response_type=token) - REMOVED
✗ Resource Owner Password Credentials - REMOVED
✗ Bearer tokens in query strings - FORBIDDEN

REFRESH TOKEN SECURITY
─────────────────────────────────────────────────────────────
✓ One-time use: Invalidate after use, issue new token
✓ OR sender-constrained: Bound to client (DPoP, mTLS)
✓ Rotate refresh tokens on every use
✓ Set reasonable expiration times

REDIRECT URI VALIDATION
─────────────────────────────────────────────────────────────
✓ Exact string matching (no wildcards)
✓ HTTPS required (except localhost)
✓ Validate against pre-registered URIs only
```

### PKCE Implementation

```typescript
// lib/auth/pkce.ts
import { randomBytes, createHash } from 'crypto';

export function generateCodeVerifier(): string {
  // 43-128 characters from unreserved URI characters
  return randomBytes(32)
    .toString('base64url')
    .slice(0, 43);
}

export function generateCodeChallenge(verifier: string): string {
  // S256: BASE64URL(SHA256(code_verifier))
  return createHash('sha256')
    .update(verifier)
    .digest('base64url');
}

// Usage in authorization request
export function getAuthorizationUrl(
  clientId: string,
  redirectUri: string,
  codeVerifier: string,
  state: string
): string {
  const codeChallenge = generateCodeChallenge(codeVerifier);
  
  const params = new URLSearchParams({
    response_type: 'code',
    client_id: clientId,
    redirect_uri: redirectUri,
    scope: 'openid profile email',
    state: state,
    code_challenge: codeChallenge,
    code_challenge_method: 'S256',
  });
  
  return `https://auth.example.com/authorize?${params}`;
}
```

### Token Security

```typescript
// lib/auth/tokens.ts

// ✓ Store tokens securely
// Server: httpOnly cookies (not accessible to JS)
// Client: Memory only (not localStorage/sessionStorage)

export function setAuthCookies(
  response: NextResponse,
  accessToken: string,
  refreshToken: string
) {
  // Access token: short-lived, httpOnly
  response.cookies.set('access_token', accessToken, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    maxAge: 15 * 60, // 15 minutes
    path: '/',
  });
  
  // Refresh token: longer-lived, httpOnly, restricted path
  response.cookies.set('refresh_token', refreshToken, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'strict',
    maxAge: 7 * 24 * 60 * 60, // 7 days
    path: '/api/auth', // Only sent to auth endpoints
  });
}

// ✓ Validate tokens on every request
export async function validateAccessToken(token: string): Promise<TokenPayload | null> {
  try {
    const payload = await verifyJWT(token, publicKey);
    
    // Check expiration
    if (payload.exp < Date.now() / 1000) {
      return null;
    }
    
    // Check issuer
    if (payload.iss !== expectedIssuer) {
      return null;
    }
    
    // Check audience
    if (!payload.aud.includes(expectedAudience)) {
      return null;
    }
    
    return payload;
  } catch {
    return null;
  }
}
```

### OAuth 2.1 Checklist

```
AUTHENTICATION SETUP
─────────────────────────────────────────────────────────────
□ Using Authorization Code flow (not Implicit)
□ PKCE implemented with S256
□ State parameter for CSRF protection
□ Nonce parameter for replay protection (OIDC)

TOKEN HANDLING
─────────────────────────────────────────────────────────────
□ Access tokens in httpOnly cookies
□ Refresh tokens path-restricted
□ Tokens not in localStorage/sessionStorage
□ Tokens not in URLs or query strings
□ Token expiration validated

REFRESH TOKENS
─────────────────────────────────────────────────────────────
□ Rotated on every use
□ Reasonable expiration (7-30 days)
□ Revocation on logout
□ Family/lineage tracking for theft detection

VALIDATION
─────────────────────────────────────────────────────────────
□ Redirect URIs exact-match only
□ Token issuer validated
□ Token audience validated
□ Token signature verified
```

---

## 5.17 SUBRESOURCE INTEGRITY (SRI)

Use SRI to ensure third-party resources haven't been tampered with.

### SRI Implementation

```html
<!-- External scripts with SRI -->
<script
  src="https://cdn.example.com/library.js"
  integrity="sha384-oqVuAfXRKap7fdgcCY5uykM6+R9GqQ8K/uxy9rx7HNQlGYl1kPzQho1wx4JwY8wC"
  crossorigin="anonymous"
></script>

<!-- External stylesheets with SRI -->
<link
  rel="stylesheet"
  href="https://cdn.example.com/styles.css"
  integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm"
  crossorigin="anonymous"
/>
```

### Generating SRI Hashes

```bash
# Using OpenSSL
openssl dgst -sha384 -binary file.js | openssl base64 -A

# Using shasum (add sha384- prefix manually)
shasum -a 384 file.js | awk '{print $1}' | xxd -r -p | base64

# Using Node.js
node -e "
const crypto = require('crypto');
const fs = require('fs');
const hash = crypto.createHash('sha384')
  .update(fs.readFileSync('file.js'))
  .digest('base64');
console.log('sha384-' + hash);
"
```

### Next.js SRI Implementation

```typescript
// next.config.js
module.exports = {
  // Generate SRI hashes for scripts
  experimental: {
    sri: {
      algorithm: 'sha384',
    },
  },
};
```

```tsx
// For external scripts in app router
import Script from 'next/script';

export default function Layout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Script
          src="https://analytics.example.com/script.js"
          integrity="sha384-abc123..."
          crossOrigin="anonymous"
          strategy="afterInteractive"
        />
      </body>
    </html>
  );
}
```

### SRI Checklist

```
IMPLEMENTATION
─────────────────────────────────────────────────────────────
□ All external scripts have integrity attribute
□ All external stylesheets have integrity attribute
□ Using SHA-384 or SHA-512 (not SHA-256 alone)
□ crossorigin="anonymous" set for cross-origin resources

MAINTENANCE
─────────────────────────────────────────────────────────────
□ Update hashes when upgrading dependencies
□ Automated hash generation in build process
□ CI/CD validates SRI hashes
□ Monitor for SRI failures in production

CDN REQUIREMENTS
─────────────────────────────────────────────────────────────
□ CDN supports CORS headers
□ Access-Control-Allow-Origin set correctly
□ Resources served over HTTPS
```

---

## 5.18 HTTP CACHING (RFC 9111)

Implement proper caching headers for performance and freshness.

### Cache-Control Directives

```
CACHE-CONTROL DIRECTIVES (RFC 9111)
═══════════════════════════════════════════════════════════════

RESPONSE DIRECTIVES
─────────────────────────────────────────────────────────────
max-age=N           Cache for N seconds
s-maxage=N          Shared cache (CDN) max age
no-cache            Revalidate before use
no-store            Never cache (sensitive data)
private             User-specific, no shared cache
public              Allow shared caching
must-revalidate     Must revalidate when stale
proxy-revalidate    Proxies must revalidate
immutable           Never changes (cache indefinitely)
stale-while-revalidate=N   Serve stale while fetching fresh
stale-if-error=N    Serve stale if origin errors

COMMON PATTERNS
─────────────────────────────────────────────────────────────
Static assets:      public, max-age=31536000, immutable
API responses:      private, no-cache
Sensitive data:     no-store
HTML pages:         no-cache (or short max-age)
Images/fonts:       public, max-age=31536000, immutable
```

### Next.js Caching Implementation

```typescript
// Static assets (automatic in Next.js for _next/static)
// Cache-Control: public, max-age=31536000, immutable

// API routes with caching
export async function GET(request: Request) {
  const data = await fetchData();
  
  return NextResponse.json(data, {
    headers: {
      // Cache for 1 hour, allow stale for 1 day while revalidating
      'Cache-Control': 'public, max-age=3600, stale-while-revalidate=86400',
    },
  });
}

// Dynamic API route - no caching
export async function POST(request: Request) {
  const result = await processData();
  
  return NextResponse.json(result, {
    headers: {
      'Cache-Control': 'no-store',
    },
  });
}

// User-specific data - private caching
export async function GET(request: Request) {
  const session = await auth();
  const userData = await getUserData(session.userId);
  
  return NextResponse.json(userData, {
    headers: {
      // Private cache only, revalidate always
      'Cache-Control': 'private, no-cache',
    },
  });
}
```

### Cache Busting with Hashed Filenames

```typescript
// next.config.js
module.exports = {
  // Enable content hashing for cache busting
  generateBuildId: async () => {
    return process.env.GIT_COMMIT_SHA || 'development';
  },
  
  // Assets get hashed filenames automatically:
  // /_next/static/chunks/[hash].js
  // /_next/static/css/[hash].css
};
```

### ETag and Conditional Requests

```typescript
// API route with ETag support
import { createHash } from 'crypto';

export async function GET(request: Request) {
  const data = await fetchData();
  const json = JSON.stringify(data);
  
  // Generate ETag from content hash
  const etag = `"${createHash('md5').update(json).digest('hex')}"`;
  
  // Check If-None-Match header
  const ifNoneMatch = request.headers.get('If-None-Match');
  if (ifNoneMatch === etag) {
    return new Response(null, { status: 304 });
  }
  
  return NextResponse.json(data, {
    headers: {
      'ETag': etag,
      'Cache-Control': 'private, no-cache',
    },
  });
}
```

### Caching Checklist

```
STATIC ASSETS
─────────────────────────────────────────────────────────────
□ Hashed filenames for cache busting
□ Long max-age with immutable
□ CDN caching enabled
□ Compression (gzip/brotli) enabled

API RESPONSES
─────────────────────────────────────────────────────────────
□ Appropriate Cache-Control per endpoint
□ Private for user-specific data
□ no-store for sensitive data
□ ETag support for conditional requests

HTML PAGES
─────────────────────────────────────────────────────────────
□ Short max-age or no-cache
□ stale-while-revalidate for performance
□ Proper Vary headers for content negotiation
```

---

## 5.19 CORS CONFIGURATION

Configure CORS securely to prevent unauthorized cross-origin access.

### CORS Headers Reference

```
CORS HEADERS
═══════════════════════════════════════════════════════════════

RESPONSE HEADERS
─────────────────────────────────────────────────────────────
Access-Control-Allow-Origin      Allowed origin(s)
Access-Control-Allow-Methods     Allowed HTTP methods
Access-Control-Allow-Headers     Allowed request headers
Access-Control-Allow-Credentials Allow cookies/auth
Access-Control-Expose-Headers    Headers client can access
Access-Control-Max-Age           Preflight cache duration

REQUEST HEADERS (Set by browser)
─────────────────────────────────────────────────────────────
Origin                           Request origin
Access-Control-Request-Method    Method for preflight
Access-Control-Request-Headers   Headers for preflight
```

### Secure CORS Configuration

```typescript
// middleware.ts
import { NextResponse } from 'next/server';

// Allowlist of trusted origins
const ALLOWED_ORIGINS = [
  'https://myapp.com',
  'https://admin.myapp.com',
  'https://staging.myapp.com',
];

// Development origins (only in dev mode)
const DEV_ORIGINS = process.env.NODE_ENV === 'development'
  ? ['http://localhost:3000', 'http://localhost:3001']
  : [];

const ALLOWED = [...ALLOWED_ORIGINS, ...DEV_ORIGINS];

export function middleware(request: Request) {
  const origin = request.headers.get('origin');
  const response = NextResponse.next();
  
  // Only set CORS headers for API routes
  if (request.nextUrl.pathname.startsWith('/api/')) {
    // Validate origin against allowlist
    if (origin && ALLOWED.includes(origin)) {
      response.headers.set('Access-Control-Allow-Origin', origin);
      response.headers.set('Access-Control-Allow-Credentials', 'true');
    }
    
    // Handle preflight
    if (request.method === 'OPTIONS') {
      response.headers.set(
        'Access-Control-Allow-Methods',
        'GET, POST, PUT, DELETE, OPTIONS'
      );
      response.headers.set(
        'Access-Control-Allow-Headers',
        'Content-Type, Authorization, X-Request-ID'
      );
      response.headers.set('Access-Control-Max-Age', '86400');
    }
  }
  
  return response;
}
```

### CORS Anti-Patterns

```typescript
// ✗ WRONG: Wildcard with credentials
response.headers.set('Access-Control-Allow-Origin', '*');
response.headers.set('Access-Control-Allow-Credentials', 'true');
// This will be blocked by browsers!

// ✗ WRONG: Reflecting origin without validation
const origin = request.headers.get('origin');
response.headers.set('Access-Control-Allow-Origin', origin);
// Allows any origin to access your API!

// ✗ WRONG: Allowing null origin
response.headers.set('Access-Control-Allow-Origin', 'null');
// Can be exploited by sandboxed iframes!

// ✓ CORRECT: Validate against allowlist
const origin = request.headers.get('origin');
if (origin && ALLOWED_ORIGINS.includes(origin)) {
  response.headers.set('Access-Control-Allow-Origin', origin);
}
```

### Public API CORS (No Credentials)

```typescript
// For truly public APIs that don't need credentials
export async function GET(request: Request) {
  const data = await fetchPublicData();
  
  return NextResponse.json(data, {
    headers: {
      // Allow any origin for public read-only data
      'Access-Control-Allow-Origin': '*',
      // Do NOT set Allow-Credentials with wildcard
    },
  });
}
```

### CORS Checklist

```
SECURITY
─────────────────────────────────────────────────────────────
□ Origins validated against allowlist
□ No wildcard (*) with credentials
□ No null origin allowed
□ No dynamic origin reflection without validation

CONFIGURATION
─────────────────────────────────────────────────────────────
□ Only necessary methods allowed
□ Only necessary headers exposed
□ Preflight cached (Access-Control-Max-Age)
□ Credentials only when needed

MONITORING
─────────────────────────────────────────────────────────────
□ CORS errors logged server-side
□ Unexpected origins flagged
□ Preflight request patterns monitored
```

---

## 5.20 DEPLOYMENT CHECKLIST

### Before Every Deploy
```
□ All tests pass
□ Build succeeds locally
□ No TypeScript errors
□ No ESLint errors
□ Environment variables set
□ Database migrations applied
```

### Before Production Launch
```
□ Error tracking configured (Sentry)
□ Analytics configured (PostHog)
□ Monitoring configured
□ Backups configured
□ Rate limiting configured
□ Security headers set
□ SSL/HTTPS enabled
□ Domain configured
□ SEO meta tags complete
□ Open Graph images created
□ Favicon and app icons
□ robots.txt configured
□ sitemap.xml generated
□ 404 page styled
□ Error pages styled
□ Loading states complete
□ Mobile responsive verified
□ Cross-browser tested
□ Performance audit passed (Lighthouse ≥90)
□ Accessibility audit passed (100)
```

---

## 5.21 ARCHITECTURE DECISION RECORDS (ADRs)

Document architectural decisions to preserve context and rationale for future teams.

### Why ADRs Matter

```
PROBLEMS ADRS SOLVE
═══════════════════════════════════════════════════════════════

Context Loss          New team members don't know why decisions were made
Repeated Debates      Same discussions happen multiple times
Knowledge Silos       Critical knowledge leaves with departing engineers
Inconsistency         Similar problems solved differently across the codebase
```

### MADR Format (Markdown Any Decision Record)

```markdown
# ADR-001: Use PostgreSQL as Primary Database

## Status

Accepted

## Context

We need a reliable, ACID-compliant database for our application.
Our team has extensive PostgreSQL experience.
We expect complex queries and relationships between entities.

## Decision

We will use PostgreSQL as our primary database.

## Consequences

### Positive
- Strong consistency guarantees
- Rich query capabilities (JSON, full-text search)
- Team familiarity reduces onboarding time
- Excellent tooling ecosystem

### Negative
- Horizontal scaling more complex than NoSQL
- Requires more operational expertise than managed NoSQL

### Neutral
- Need to set up connection pooling (PgBouncer)
- Will use Drizzle ORM for type-safe queries

## Alternatives Considered

### MySQL
- Rejected: Less advanced JSON support, fewer features

### MongoDB
- Rejected: Eventual consistency concerns for financial data

### PlanetScale
- Considered: Good option but PostgreSQL features preferred
```

### ADR Directory Structure

```
docs/
└── decisions/
    ├── README.md              # Index of all ADRs
    ├── adr-001-database.md
    ├── adr-002-auth-provider.md
    ├── adr-003-state-management.md
    ├── adr-004-styling-approach.md
    └── templates/
        └── adr-template.md
```

### ADR Template

```markdown
# ADR-XXX: [Short Title]

## Status

[Proposed | Accepted | Deprecated | Superseded by ADR-XXX]

## Date

YYYY-MM-DD

## Context

[What is the issue that we're seeing that is motivating this decision?]

## Decision

[What is the change that we're proposing and/or doing?]

## Consequences

### Positive
- [What becomes easier?]

### Negative
- [What becomes harder?]

### Neutral
- [What trade-offs are we accepting?]

## Alternatives Considered

### [Alternative 1]
- Rejected because: [reason]

### [Alternative 2]
- Rejected because: [reason]
```

### When to Write an ADR

```
REQUIRES AN ADR
─────────────────────────────────────────────────────────────
□ Choosing a framework or major library
□ Selecting a database or data store
□ Defining authentication/authorization approach
□ Establishing API design patterns
□ Setting up infrastructure or deployment strategy
□ Significant architectural changes
□ Security-critical decisions
□ Breaking changes to existing patterns

DOES NOT REQUIRE AN ADR
─────────────────────────────────────────────────────────────
□ Minor library updates
□ Bug fixes
□ Code style preferences (use ESLint/Prettier)
□ Individual component implementations
```

### ADR Lifecycle

```
┌──────────────────────────────────────────────────────────────┐
│  PROPOSED → ACCEPTED → [DEPRECATED | SUPERSEDED]            │
└──────────────────────────────────────────────────────────────┘

Proposed:     Initial draft, open for discussion
Accepted:     Decision finalized, implementation proceeds
Deprecated:   No longer relevant (system removed)
Superseded:   Replaced by a newer ADR (link to successor)
```

### ADR Checklist

```
CREATION
─────────────────────────────────────────────────────────────
□ Clear problem statement in Context
□ Explicit decision statement
□ At least 2 alternatives considered
□ Consequences documented (positive AND negative)
□ Date and status recorded
□ Numbered sequentially (ADR-001, ADR-002...)

MAINTENANCE
─────────────────────────────────────────────────────────────
□ Review ADRs quarterly
□ Update status when decisions change
□ Link superseding ADRs to predecessors
□ Keep ADR index (README) up to date
```

---

## 5.22 DOCUMENTATION FRAMEWORK (Diátaxis)

Structure documentation around user needs using the Diátaxis framework.

### The Four Documentation Types

```
                        PRACTICAL                           
                           ▲                                
                           │                                
           ┌───────────────┼───────────────┐                
           │               │               │                
           │   TUTORIALS   │   HOW-TO      │                
           │   (Learning)  │   GUIDES      │                
           │               │   (Goals)     │                
LEARNING ◄─┼───────────────┼───────────────┼─► WORKING      
           │               │               │                
           │  EXPLANATION  │  REFERENCE    │                
           │  (Understanding)│ (Information)│               
           │               │               │                
           └───────────────┼───────────────┘                
                           │                                
                           ▼                                
                       THEORETICAL                          
```

### Documentation Types Defined

```
TUTORIALS
═══════════════════════════════════════════════════════════════
Purpose:        Help beginners LEARN by doing
Orientation:    Learning-oriented
Form:           Lessons with step-by-step instructions
Analogy:        Teaching a child to cook

Example:        "Getting Started: Build Your First App"

Characteristics:
- Allow user to learn by doing
- Get the user started (not to proficiency)
- Make sure the tutorial works
- Ensure the user sees results immediately
- The tutorial should be repeatable
- Focus on concrete steps, not abstract concepts

HOW-TO GUIDES
═══════════════════════════════════════════════════════════════
Purpose:        Help users ACCOMPLISH a specific task
Orientation:    Task-oriented
Form:           Series of steps to achieve a goal
Analogy:        A recipe in a cookbook

Example:        "How to Configure OAuth with Google"

Characteristics:
- Solve a specific problem
- Don't explain concepts (link to explanation)
- Provide flexibility for real-world variations
- Omit unnecessary information
- Name the guide with "How to..."
- Focus on results, not understanding

REFERENCE
═══════════════════════════════════════════════════════════════
Purpose:        Provide INFORMATION about the system
Orientation:    Information-oriented
Form:           Technical descriptions, API docs
Analogy:        Encyclopedia article

Example:        "API Reference", "Component Props"

Characteristics:
- Describe the machinery (structure, behavior)
- Be accurate and complete
- Organized around the code structure
- Consistent format and style
- No tutorials or explanations mixed in
- Just the facts

EXPLANATION
═══════════════════════════════════════════════════════════════
Purpose:        Help users UNDERSTAND concepts
Orientation:    Understanding-oriented
Form:           Discursive explanations
Analogy:        Article on culinary history

Example:        "Understanding Server Components"

Characteristics:
- Clarify and illuminate
- Provide context and connections
- Discuss alternatives and opinions
- Don't give instructions
- Allow for multiple perspectives
- Connect to bigger picture
```

### Documentation Structure

```
docs/
├── tutorials/
│   ├── getting-started.md
│   ├── first-api-route.md
│   └── deploying-to-production.md
├── how-to/
│   ├── authentication.md
│   ├── database-migrations.md
│   ├── file-uploads.md
│   └── testing.md
├── reference/
│   ├── api/
│   │   ├── endpoints.md
│   │   └── error-codes.md
│   ├── components/
│   │   ├── button.md
│   │   └── form.md
│   └── configuration.md
└── explanation/
    ├── architecture.md
    ├── security-model.md
    └── performance.md
```

### Content Type Indicators

```typescript
// In your documentation site, clearly label content types:

const DocTypeBadge = ({ type }: { type: 'tutorial' | 'how-to' | 'reference' | 'explanation' }) => {
  const config = {
    tutorial: { label: '📚 Tutorial', color: 'green' },
    'how-to': { label: '🎯 How-to', color: 'blue' },
    reference: { label: '📖 Reference', color: 'purple' },
    explanation: { label: '💡 Explanation', color: 'orange' },
  };
  
  return <Badge {...config[type]} />;
};
```

### Diátaxis Checklist

```
TUTORIALS
─────────────────────────────────────────────────────────────
□ Titled as an activity ("Getting Started with...")
□ Works from start to finish (tested!)
□ User achieves something concrete
□ No unexplained steps
□ Minimal explanation (link out instead)

HOW-TO GUIDES
─────────────────────────────────────────────────────────────
□ Titled "How to [accomplish X]"
□ Assumes user knows the basics
□ Focused on a single task
□ Handles real-world variations
□ Links to reference for details

REFERENCE
─────────────────────────────────────────────────────────────
□ Organized by code structure
□ Complete (all options documented)
□ Consistent format throughout
□ No tutorials or explanations mixed in
□ Examples are minimal and illustrative

EXPLANATION
─────────────────────────────────────────────────────────────
□ Discusses "why" not "how"
□ Provides context and background
□ Connects concepts together
□ Acknowledges alternatives
□ Appropriate for reading (not reference)
```

---

## 5.23 SLI / SLO / SLA FRAMEWORK (Google SRE)

Define and measure service reliability using the Google SRE model.

### Definitions

```
SERVICE LEVEL INDICATOR (SLI)
═══════════════════════════════════════════════════════════════
A carefully defined quantitative measure of some aspect of the
level of service that is provided.

Formula:  SLI = Good Events / Total Events × 100%

Examples:
- Request latency:    Requests < 200ms / Total requests
- Availability:       Successful requests / Total requests  
- Error rate:         (1 - Failed requests / Total requests)
- Throughput:         Requests processed / Time period


SERVICE LEVEL OBJECTIVE (SLO)
═══════════════════════════════════════════════════════════════
A target value or range of values for a service level that is
measured by an SLI.

Examples:
- "99.9% of requests complete in < 200ms"
- "99.95% availability over a 30-day rolling window"
- "Error rate < 0.1% per day"


SERVICE LEVEL AGREEMENT (SLA)
═══════════════════════════════════════════════════════════════
An explicit contract with customers that includes consequences
of meeting (or missing) the SLOs they contain.

Example:
- "We guarantee 99.9% uptime. If we fall below this, you receive
   service credits proportional to downtime."


ERROR BUDGET
═══════════════════════════════════════════════════════════════
The acceptable level of unreliability.

Formula:  Error Budget = 100% - SLO Target

Example:  99.9% SLO = 0.1% error budget = 43.2 minutes/month
```

### The Golden Signals

```
GOOGLE'S FOUR GOLDEN SIGNALS
═══════════════════════════════════════════════════════════════

LATENCY
─────────────────────────────────────────────────────────────
The time it takes to service a request.

Measure:  Response time distribution (p50, p95, p99)
Why:      Users experience latency directly
Alert:    p99 latency > 500ms for 5 minutes

TRAFFIC
─────────────────────────────────────────────────────────────
A measure of demand on your system.

Measure:  Requests per second, concurrent users
Why:      Indicates system load and growth
Alert:    Traffic spike > 2x normal (potential attack)

ERRORS
─────────────────────────────────────────────────────────────
The rate of requests that fail.

Measure:  Error rate (5xx / total requests)
Why:      Direct measure of user impact
Alert:    Error rate > 0.5% for 5 minutes

SATURATION
─────────────────────────────────────────────────────────────
How "full" your service is.

Measure:  CPU%, Memory%, Connection pool utilization
Why:      Predicts future problems
Alert:    CPU > 80% sustained for 10 minutes
```

### SLI Specification

```typescript
// lib/sli/specifications.ts

interface SLISpecification {
  name: string;
  description: string;
  implementation: {
    numerator: string;
    denominator: string;
  };
  goals: {
    target: number;      // e.g., 99.9
    window: string;      // e.g., "30d rolling"
  };
}

const sliSpecifications: SLISpecification[] = [
  {
    name: 'API Availability',
    description: 'Percentage of successful API responses',
    implementation: {
      numerator: 'count of HTTP 2xx/3xx responses',
      denominator: 'count of all HTTP responses (excluding 499)',
    },
    goals: {
      target: 99.9,
      window: '30d rolling',
    },
  },
  {
    name: 'API Latency',
    description: 'Percentage of fast API responses',
    implementation: {
      numerator: 'count of responses < 200ms',
      denominator: 'count of all responses',
    },
    goals: {
      target: 95,
      window: '30d rolling',
    },
  },
  {
    name: 'Checkout Success Rate',
    description: 'Percentage of successful checkout completions',
    implementation: {
      numerator: 'count of successful order creations',
      denominator: 'count of checkout initiations',
    },
    goals: {
      target: 99.5,
      window: '7d rolling',
    },
  },
];
```

### Error Budget Calculation

```typescript
// lib/sli/error-budget.ts

interface ErrorBudgetStatus {
  sloTarget: number;           // e.g., 99.9
  currentSli: number;          // e.g., 99.7
  budgetTotal: number;         // minutes of allowed downtime
  budgetConsumed: number;      // minutes of actual downtime
  budgetRemaining: number;     // minutes left
  budgetPercentUsed: number;   // percentage of budget consumed
  status: 'healthy' | 'warning' | 'critical';
}

function calculateErrorBudget(
  sloTarget: number,
  currentSli: number,
  windowDays: number = 30
): ErrorBudgetStatus {
  const totalMinutes = windowDays * 24 * 60;
  const budgetPercent = 100 - sloTarget;
  const budgetTotal = (budgetPercent / 100) * totalMinutes;
  
  const actualDowntimePercent = 100 - currentSli;
  const budgetConsumed = (actualDowntimePercent / 100) * totalMinutes;
  const budgetRemaining = Math.max(0, budgetTotal - budgetConsumed);
  const budgetPercentUsed = (budgetConsumed / budgetTotal) * 100;
  
  let status: 'healthy' | 'warning' | 'critical';
  if (budgetPercentUsed < 50) {
    status = 'healthy';
  } else if (budgetPercentUsed < 80) {
    status = 'warning';
  } else {
    status = 'critical';
  }
  
  return {
    sloTarget,
    currentSli,
    budgetTotal: Math.round(budgetTotal),
    budgetConsumed: Math.round(budgetConsumed),
    budgetRemaining: Math.round(budgetRemaining),
    budgetPercentUsed: Math.round(budgetPercentUsed),
    status,
  };
}

// Example:
// 99.9% SLO with 99.7% actual = 
// Budget: 43.2 min, Consumed: 129.6 min, Status: CRITICAL
```

### SLO Document Template

```markdown
# Service Level Objectives: [Service Name]

## Overview
Brief description of the service and its users.

## SLIs and SLOs

### Availability SLO
| Metric | Target | Window |
|--------|--------|--------|
| Success Rate | 99.9% | 30-day rolling |

**SLI Definition:**
- Numerator: Count of HTTP 2xx/3xx responses
- Denominator: Count of all HTTP responses (excluding health checks)

### Latency SLO
| Metric | Target | Window |
|--------|--------|--------|
| p50 Latency | < 100ms | 30-day rolling |
| p99 Latency | < 500ms | 30-day rolling |

## Error Budget Policy

### When budget is healthy (< 50% consumed)
- Normal development velocity
- Standard change approval process

### When budget is warning (50-80% consumed)
- Prioritize reliability work
- Extra scrutiny on risky changes

### When budget is critical (> 80% consumed)
- Feature freeze until budget recovers
- All hands on reliability
- Postmortem for any incidents

## Alerting

### Page (Wake someone up)
- Availability < 99.5% in 5-minute window
- p99 latency > 1000ms in 5-minute window

### Ticket (Business hours)
- Error budget burn rate > 2x normal
- Availability < 99.8% in 1-hour window
```

### SLI/SLO Checklist

```
DEFINING SLIS
─────────────────────────────────────────────────────────────
□ SLIs measure user experience (not system metrics)
□ SLIs are ratios (good events / total events)
□ SLIs are objective and measurable
□ Limited to 3-5 SLIs per service

SETTING SLOS
─────────────────────────────────────────────────────────────
□ SLOs are achievable (not 100%)
□ SLOs have a time window (rolling 30 days)
□ SLOs are documented and agreed upon
□ SLOs have stakeholder buy-in

ERROR BUDGETS
─────────────────────────────────────────────────────────────
□ Error budget policy is documented
□ Consequences of budget exhaustion defined
□ Budget burn rate monitored
□ Budget reviewed weekly/monthly

ALERTING
─────────────────────────────────────────────────────────────
□ Alerts tied to SLO violations
□ Multi-window alerting (5m, 1h, 6h)
□ Burn rate alerts implemented
□ Escalation paths defined
```

---

## 5.24 API DEPRECATION & SUNSET (RFC 8594)

Manage API lifecycle with proper deprecation and sunset practices.

### Deprecation vs Sunset

```
DEPRECATION
═══════════════════════════════════════════════════════════════
The API is still functional but no longer recommended.
Clients should migrate to the new version.

Signal:   Deprecation HTTP header
Meaning:  "This still works, but plan to move"


SUNSET
═══════════════════════════════════════════════════════════════
The API will be shut down at a specific date.
After sunset, the API will return errors.

Signal:   Sunset HTTP header (RFC 8594)
Meaning:  "This will stop working on [date]"
```

### HTTP Headers for Deprecation

```typescript
// middleware.ts - Adding deprecation headers

import { NextResponse } from 'next/server';

export function middleware(request: Request) {
  const response = NextResponse.next();
  const path = request.nextUrl.pathname;
  
  // Deprecate v1 API
  if (path.startsWith('/api/v1/')) {
    // RFC 9745: Deprecation header
    response.headers.set('Deprecation', 'true');
    
    // RFC 8594: Sunset header (when it will be removed)
    response.headers.set('Sunset', 'Sat, 31 Dec 2025 23:59:59 GMT');
    
    // Link to deprecation policy and migration guide
    response.headers.set('Link', 
      '</docs/api/v2-migration>; rel="deprecation"; type="text/html", ' +
      '</docs/api/sunset-policy>; rel="sunset"; type="text/html"'
    );
  }
  
  return response;
}
```

### OpenAPI Deprecation

```yaml
# openapi.yaml

paths:
  /api/v1/users:
    get:
      deprecated: true
      description: |
        **DEPRECATED**: This endpoint will be removed on 2025-12-31.
        Please migrate to `/api/v2/users`.
        
        See [Migration Guide](/docs/v2-migration) for details.
      responses:
        200:
          description: List of users
          headers:
            Deprecation:
              schema:
                type: string
              example: "true"
            Sunset:
              schema:
                type: string
              example: "Sat, 31 Dec 2025 23:59:59 GMT"

components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: string
        fullName:
          type: string
          deprecated: true
          description: "Use `firstName` and `lastName` instead"
        firstName:
          type: string
        lastName:
          type: string
```

### Deprecation Implementation Pattern

```typescript
// lib/deprecation.ts

import { NextResponse } from 'next/server';

interface DeprecationConfig {
  sunsetDate: Date;
  migrationGuide: string;
  replacement?: string;
}

const deprecatedEndpoints: Record<string, DeprecationConfig> = {
  '/api/v1/users': {
    sunsetDate: new Date('2025-12-31'),
    migrationGuide: '/docs/v2-migration',
    replacement: '/api/v2/users',
  },
  '/api/v1/posts': {
    sunsetDate: new Date('2025-06-30'),
    migrationGuide: '/docs/v2-migration#posts',
    replacement: '/api/v2/posts',
  },
};

export function addDeprecationHeaders(
  path: string,
  response: NextResponse
): NextResponse {
  const config = deprecatedEndpoints[path];
  if (!config) return response;
  
  response.headers.set('Deprecation', 'true');
  response.headers.set('Sunset', config.sunsetDate.toUTCString());
  
  const links = [
    `<${config.migrationGuide}>; rel="deprecation"; type="text/html"`,
  ];
  
  if (config.replacement) {
    links.push(`<${config.replacement}>; rel="successor-version"`);
  }
  
  response.headers.set('Link', links.join(', '));
  
  // Log deprecation usage for monitoring
  console.warn(`Deprecated endpoint accessed: ${path}`);
  
  return response;
}

// Check if endpoint is past sunset
export function isPastSunset(path: string): boolean {
  const config = deprecatedEndpoints[path];
  if (!config) return false;
  return new Date() > config.sunsetDate;
}
```

### Sunset Response Handler

```typescript
// app/api/v1/[...path]/route.ts

import { NextRequest, NextResponse } from 'next/server';
import { isPastSunset, addDeprecationHeaders } from '@/lib/deprecation';

export async function GET(request: NextRequest) {
  const path = request.nextUrl.pathname;
  
  // Return 410 Gone if past sunset date
  if (isPastSunset(path)) {
    return NextResponse.json(
      {
        type: 'https://api.example.com/problems/endpoint-sunset',
        title: 'Endpoint No Longer Available',
        status: 410,
        detail: 'This API endpoint has been sunset and is no longer available.',
        instance: path,
        migrationGuide: '/docs/v2-migration',
      },
      { 
        status: 410,
        headers: { 'Content-Type': 'application/problem+json' }
      }
    );
  }
  
  // Process request normally but add deprecation headers
  const data = await fetchData();
  const response = NextResponse.json(data);
  
  return addDeprecationHeaders(path, response);
}
```

### Deprecation Timeline

```
DEPRECATION TIMELINE
═══════════════════════════════════════════════════════════════

6 MONTHS BEFORE SUNSET
─────────────────────────────────────────────────────────────
□ Add Deprecation header to responses
□ Update documentation with deprecation notice
□ Announce via changelog, blog, email
□ Publish migration guide

3 MONTHS BEFORE SUNSET
─────────────────────────────────────────────────────────────
□ Add Sunset header with date
□ Send targeted communication to high-usage clients
□ Increase monitoring of deprecated endpoint usage
□ Offer migration support

1 MONTH BEFORE SUNSET
─────────────────────────────────────────────────────────────
□ Final communication to remaining users
□ Add warning response header
□ Prepare 410 Gone responses
□ Document remaining clients for follow-up

SUNSET DATE
─────────────────────────────────────────────────────────────
□ Switch endpoint to return 410 Gone
□ Keep documentation live (marked as sunset)
□ Monitor for error spikes from lagging clients
□ Provide error response with migration info
```

### Deprecation Checklist

```
BEFORE DEPRECATING
─────────────────────────────────────────────────────────────
□ Alternative/replacement is available and stable
□ Migration guide is written and tested
□ Deprecation period is at least 6 months
□ Sunset date is announced and documented

DURING DEPRECATION
─────────────────────────────────────────────────────────────
□ Deprecation header on all responses
□ Sunset header with specific date
□ Link header to migration documentation
□ Usage monitoring to track migration progress

AFTER SUNSET
─────────────────────────────────────────────────────────────
□ Return 410 Gone with helpful error message
□ Documentation still accessible
□ Support channel for late migrators
□ Postmortem on deprecation effectiveness
```

---

## 5.25 FEATURE FLAGS (Martin Fowler)

Control feature rollout without code deployment using feature flags.

### Feature Flag Categories

```
FEATURE FLAG TYPES
═══════════════════════════════════════════════════════════════

RELEASE TOGGLES (Short-lived)
─────────────────────────────────────────────────────────────
Purpose:    Hide incomplete features in production
Lifespan:   Days to weeks
Example:    Hide new checkout flow until QA complete
Remove:     As soon as feature is stable

EXPERIMENT TOGGLES (Short-lived)
─────────────────────────────────────────────────────────────
Purpose:    A/B testing and multivariate testing
Lifespan:   Days to weeks
Example:    Test new pricing page layout
Remove:     When experiment concludes

OPS TOGGLES (Long-lived)
─────────────────────────────────────────────────────────────
Purpose:    Control operational aspects of system
Lifespan:   Months to permanent
Example:    Disable expensive feature under load
Remove:     May be permanent (circuit breakers)

PERMISSION TOGGLES (Long-lived)
─────────────────────────────────────────────────────────────
Purpose:    Control feature access per user/tier
Lifespan:   Permanent
Example:    Premium features for paid users
Remove:     Permanent (part of product)
```

### Feature Flag Implementation

```typescript
// lib/feature-flags/types.ts

type FlagType = 'release' | 'experiment' | 'ops' | 'permission';

interface FeatureFlag {
  key: string;
  type: FlagType;
  description: string;
  enabled: boolean;
  rolloutPercentage?: number;  // 0-100 for gradual rollout
  allowlist?: string[];        // User IDs always enabled
  blocklist?: string[];        // User IDs always disabled
  expiresAt?: Date;            // Auto-expire for release flags
  createdAt: Date;
  owner: string;               // Team/person responsible
}

// lib/feature-flags/client.ts

interface FeatureFlagContext {
  userId?: string;
  userTier?: 'free' | 'pro' | 'enterprise';
  environment?: 'development' | 'staging' | 'production';
  percentage?: number;  // Pre-computed for sticky bucketing
}

class FeatureFlagClient {
  private flags: Map<string, FeatureFlag>;
  
  isEnabled(key: string, context: FeatureFlagContext = {}): boolean {
    const flag = this.flags.get(key);
    if (!flag) return false;
    
    // Global kill switch
    if (!flag.enabled) return false;
    
    // Check blocklist first
    if (context.userId && flag.blocklist?.includes(context.userId)) {
      return false;
    }
    
    // Check allowlist
    if (context.userId && flag.allowlist?.includes(context.userId)) {
      return true;
    }
    
    // Check expiration
    if (flag.expiresAt && new Date() > flag.expiresAt) {
      console.warn(`Feature flag ${key} has expired`);
      return false;
    }
    
    // Gradual rollout
    if (flag.rolloutPercentage !== undefined && context.percentage !== undefined) {
      return context.percentage < flag.rolloutPercentage;
    }
    
    return flag.enabled;
  }
}
```

### React Feature Flag Hook

```typescript
// hooks/useFeatureFlag.ts

import { useContext, useMemo } from 'react';
import { FeatureFlagContext, UserContext } from '@/contexts';

export function useFeatureFlag(flagKey: string): boolean {
  const flags = useContext(FeatureFlagContext);
  const user = useContext(UserContext);
  
  return useMemo(() => {
    return flags.isEnabled(flagKey, {
      userId: user?.id,
      userTier: user?.tier,
      percentage: user?.flagBucket,
    });
  }, [flags, flagKey, user]);
}

// Usage in component
function CheckoutPage() {
  const showNewCheckout = useFeatureFlag('new-checkout-flow');
  
  if (showNewCheckout) {
    return <NewCheckoutFlow />;
  }
  
  return <LegacyCheckoutFlow />;
}
```

### Feature Flag Wrapper Component

```typescript
// components/FeatureFlag.tsx

interface FeatureFlagProps {
  flag: string;
  children: React.ReactNode;
  fallback?: React.ReactNode;
}

export function FeatureFlag({ flag, children, fallback = null }: FeatureFlagProps) {
  const isEnabled = useFeatureFlag(flag);
  
  return isEnabled ? <>{children}</> : <>{fallback}</>;
}

// Usage
<FeatureFlag flag="new-dashboard" fallback={<LegacyDashboard />}>
  <NewDashboard />
</FeatureFlag>
```

### Server-Side Feature Flags

```typescript
// lib/feature-flags/server.ts

import { cookies } from 'next/headers';
import { getUser } from '@/lib/auth';
import { flagClient } from './client';

export async function getServerFeatureFlag(flagKey: string): Promise<boolean> {
  const user = await getUser();
  const cookieStore = cookies();
  
  // Get or create stable bucket for percentage rollouts
  let bucket = parseInt(cookieStore.get('flag-bucket')?.value || '');
  if (isNaN(bucket)) {
    bucket = Math.floor(Math.random() * 100);
  }
  
  return flagClient.isEnabled(flagKey, {
    userId: user?.id,
    userTier: user?.tier,
    percentage: bucket,
    environment: process.env.NODE_ENV,
  });
}

// Usage in Server Component
export default async function DashboardPage() {
  const showNewDashboard = await getServerFeatureFlag('new-dashboard');
  
  if (showNewDashboard) {
    return <NewDashboard />;
  }
  
  return <LegacyDashboard />;
}
```

### Feature Flag Hygiene

```typescript
// scripts/audit-feature-flags.ts

interface FlagAudit {
  key: string;
  type: FlagType;
  age: number;         // Days since creation
  status: 'active' | 'stale' | 'expired';
  recommendation: string;
}

function auditFlags(flags: FeatureFlag[]): FlagAudit[] {
  const now = new Date();
  
  return flags.map(flag => {
    const age = Math.floor((now.getTime() - flag.createdAt.getTime()) / (1000 * 60 * 60 * 24));
    
    let status: 'active' | 'stale' | 'expired';
    let recommendation: string;
    
    if (flag.expiresAt && now > flag.expiresAt) {
      status = 'expired';
      recommendation = 'Remove immediately';
    } else if (flag.type === 'release' && age > 30) {
      status = 'stale';
      recommendation = 'Should be removed or converted to permanent';
    } else if (flag.type === 'experiment' && age > 14) {
      status = 'stale';
      recommendation = 'Experiment should have concluded';
    } else {
      status = 'active';
      recommendation = 'No action needed';
    }
    
    return { key: flag.key, type: flag.type, age, status, recommendation };
  });
}
```

### Feature Flag Checklist

```
CREATION
─────────────────────────────────────────────────────────────
□ Clear, descriptive flag name
□ Type categorized (release/experiment/ops/permission)
□ Owner assigned (team/person)
□ Expiration date set (for release/experiment)
□ Documentation written

IMPLEMENTATION
─────────────────────────────────────────────────────────────
□ Minimal toggle points (check at entry points only)
□ Default to OFF for new features
□ Feature works correctly in both states
□ Tests cover both flag states

CLEANUP
─────────────────────────────────────────────────────────────
□ Create removal ticket when flag is added
□ Set expiration date as reminder
□ Weekly/monthly flag audit
□ Remove dead code paths when flag removed

MONITORING
─────────────────────────────────────────────────────────────
□ Track flag evaluation counts
□ Alert on expired flags still in use
□ Dashboard showing all active flags
□ Flag change audit log
```

---

## 5.26 KEEP A CHANGELOG

Maintain a human-readable changelog following the Keep a Changelog format.

### Changelog Format

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- New user profile page with avatar upload

### Changed
- Improved error messages for form validation

## [2.1.0] - 2024-12-04

### Added
- OAuth login with Google and GitHub
- Dark mode support
- Export data to CSV feature

### Changed
- Redesigned dashboard layout
- Upgraded to Next.js 15

### Fixed
- Memory leak in real-time notifications
- Timezone handling in date picker

### Security
- Updated dependencies to patch CVE-2024-XXXXX

## [2.0.0] - 2024-11-01

### Added
- New API v2 with improved performance
- Team collaboration features

### Changed
- **BREAKING**: API response format changed (see migration guide)
- **BREAKING**: Minimum Node.js version is now 20

### Deprecated
- API v1 endpoints (will be removed in 3.0.0)

### Removed
- Legacy authentication system
- Unused analytics endpoints

## [1.0.0] - 2024-10-01

### Added
- Initial release
- User authentication
- Basic CRUD operations

[Unreleased]: https://github.com/user/repo/compare/v2.1.0...HEAD
[2.1.0]: https://github.com/user/repo/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/user/repo/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/user/repo/releases/tag/v1.0.0
```

### Change Types

```
CHANGE CATEGORIES
═══════════════════════════════════════════════════════════════

Added       New features
Changed     Changes in existing functionality
Deprecated  Soon-to-be removed features
Removed     Now removed features
Fixed       Bug fixes
Security    Vulnerability fixes
```

### Changelog Guidelines

```
GUIDING PRINCIPLES
═══════════════════════════════════════════════════════════════

✓ Changelogs are for humans, not machines
✓ There should be an entry for every version
✓ Same types of changes should be grouped
✓ Versions and sections should be linkable
✓ Latest version comes first
✓ Release date of each version is displayed
✓ Follow Semantic Versioning

BAD CHANGELOG ENTRIES
─────────────────────────────────────────────────────────────
✗ "Fixed stuff"
✗ "Various improvements"
✗ "Updated dependencies"
✗ "Merged PR #123"
✗ Raw commit messages

GOOD CHANGELOG ENTRIES
─────────────────────────────────────────────────────────────
✓ "Fixed pagination bug that skipped every 10th item"
✓ "Improved loading time on dashboard by 40%"
✓ "Added dark mode toggle in settings"
✓ "Deprecated /api/v1/users endpoint (use /api/v2/users)"
✓ "BREAKING: Changed date format from MM/DD/YYYY to ISO 8601"
```

### Automated Changelog Generation

```typescript
// scripts/generate-changelog.ts

import { execSync } from 'child_process';

interface Commit {
  type: string;
  scope?: string;
  description: string;
  breaking?: boolean;
}

function parseConventionalCommit(message: string): Commit | null {
  const match = message.match(
    /^(\w+)(?:\(([^)]+)\))?(!)?:\s*(.+)$/
  );
  
  if (!match) return null;
  
  return {
    type: match[1],
    scope: match[2],
    breaking: match[3] === '!',
    description: match[4],
  };
}

function generateChangelog(fromTag: string, toTag: string): string {
  const commits = execSync(
    `git log ${fromTag}..${toTag} --pretty=format:"%s"`
  ).toString().split('\n');
  
  const changes: Record<string, string[]> = {
    Added: [],
    Changed: [],
    Deprecated: [],
    Removed: [],
    Fixed: [],
    Security: [],
  };
  
  const typeMapping: Record<string, string> = {
    feat: 'Added',
    fix: 'Fixed',
    deprecate: 'Deprecated',
    remove: 'Removed',
    security: 'Security',
    refactor: 'Changed',
    perf: 'Changed',
  };
  
  for (const message of commits) {
    const commit = parseConventionalCommit(message);
    if (!commit) continue;
    
    const category = typeMapping[commit.type] || 'Changed';
    const prefix = commit.breaking ? '**BREAKING**: ' : '';
    const scope = commit.scope ? `**${commit.scope}**: ` : '';
    
    changes[category].push(`- ${prefix}${scope}${commit.description}`);
  }
  
  let changelog = '';
  for (const [category, items] of Object.entries(changes)) {
    if (items.length > 0) {
      changelog += `### ${category}\n${items.join('\n')}\n\n`;
    }
  }
  
  return changelog;
}
```

### Changelog Checklist

```
EVERY RELEASE
─────────────────────────────────────────────────────────────
□ Move Unreleased section to new version
□ Add release date in YYYY-MM-DD format
□ Add comparison link to footer
□ Group changes by type
□ Review entries for clarity

ENTRY QUALITY
─────────────────────────────────────────────────────────────
□ Written for end users (not developers)
□ Explains what changed, not how
□ Includes impact of breaking changes
□ Links to migration guide if needed
□ No commit hashes or PR numbers
```

---

## 5.27 PRIVACY BY DESIGN (GDPR Article 25)

Build privacy into systems from the ground up.

### The 7 Foundational Principles

```
PRIVACY BY DESIGN PRINCIPLES
═══════════════════════════════════════════════════════════════

1. PROACTIVE NOT REACTIVE
─────────────────────────────────────────────────────────────
Anticipate and prevent privacy issues before they occur.
Don't wait for incidents to fix privacy problems.

2. PRIVACY AS DEFAULT
─────────────────────────────────────────────────────────────
Default settings should be most privacy-protective.
No action required from user to protect their privacy.

3. PRIVACY EMBEDDED INTO DESIGN
─────────────────────────────────────────────────────────────
Privacy is integral to the system, not bolted on.
Part of core functionality, not an afterthought.

4. FULL FUNCTIONALITY (POSITIVE-SUM)
─────────────────────────────────────────────────────────────
Privacy AND functionality, not privacy OR functionality.
Avoid false dichotomies and unnecessary trade-offs.

5. END-TO-END SECURITY
─────────────────────────────────────────────────────────────
Protect data throughout entire lifecycle.
Secure collection, storage, use, and deletion.

6. VISIBILITY AND TRANSPARENCY
─────────────────────────────────────────────────────────────
Users can verify privacy promises are kept.
Operations remain open to scrutiny.

7. RESPECT FOR USER PRIVACY
─────────────────────────────────────────────────────────────
Keep interests of individuals paramount.
User-centric design in every feature.
```

### Data Minimization Implementation

```typescript
// lib/privacy/data-minimization.ts

// ✓ GOOD: Collect only what's needed
interface CreateUserInput {
  email: string;
  name: string;
  // No phone, DOB, address unless actually needed
}

// ✗ BAD: Collecting "just in case"
interface CreateUserInputBad {
  email: string;
  name: string;
  phone?: string;           // Not needed for core function
  dateOfBirth?: string;     // Not needed for core function
  address?: string;         // Not needed for core function
  socialSecurityNumber?: string; // Definitely not needed!
}

// Data retention policy
interface DataRetentionPolicy {
  dataType: string;
  retentionPeriod: string;
  deletionMethod: 'hard' | 'soft' | 'anonymize';
  legalBasis: string;
}

const retentionPolicies: DataRetentionPolicy[] = [
  {
    dataType: 'User account data',
    retentionPeriod: 'Until account deletion + 30 days',
    deletionMethod: 'hard',
    legalBasis: 'Contract performance',
  },
  {
    dataType: 'Access logs',
    retentionPeriod: '90 days',
    deletionMethod: 'hard',
    legalBasis: 'Legitimate interest (security)',
  },
  {
    dataType: 'Analytics data',
    retentionPeriod: '2 years',
    deletionMethod: 'anonymize',
    legalBasis: 'Consent',
  },
  {
    dataType: 'Marketing preferences',
    retentionPeriod: 'Until consent withdrawn',
    deletionMethod: 'hard',
    legalBasis: 'Consent',
  },
];
```

### Privacy by Default Settings

```typescript
// lib/privacy/defaults.ts

interface UserPrivacySettings {
  marketingEmails: boolean;
  analyticsTracking: boolean;
  thirdPartySharing: boolean;
  profileVisibility: 'public' | 'private' | 'connections';
  activityStatus: boolean;
}

// Privacy-protective defaults
const DEFAULT_PRIVACY_SETTINGS: UserPrivacySettings = {
  marketingEmails: false,        // Opt-in, not opt-out
  analyticsTracking: false,      // Require consent
  thirdPartySharing: false,      // Never by default
  profileVisibility: 'private',  // Most restrictive
  activityStatus: false,         // Don't show by default
};

// Create user with privacy-protective defaults
async function createUser(input: CreateUserInput): Promise<User> {
  return prisma.user.create({
    data: {
      ...input,
      privacySettings: DEFAULT_PRIVACY_SETTINGS,
      // Consent timestamps for audit trail
      createdAt: new Date(),
      privacyPolicyAcceptedAt: new Date(),
    },
  });
}
```

### User Rights Implementation (GDPR)

```typescript
// lib/privacy/user-rights.ts

// Right to Access (Article 15)
async function exportUserData(userId: string): Promise<UserDataExport> {
  const user = await prisma.user.findUnique({
    where: { id: userId },
    include: {
      profile: true,
      orders: true,
      preferences: true,
      activityLogs: {
        take: 1000,
        orderBy: { createdAt: 'desc' },
      },
    },
  });
  
  return {
    exportedAt: new Date().toISOString(),
    format: 'JSON',
    data: {
      account: sanitizeForExport(user),
      profile: user.profile,
      orders: user.orders,
      preferences: user.preferences,
      recentActivity: user.activityLogs,
    },
  };
}

// Right to Erasure (Article 17) - "Right to be Forgotten"
async function deleteUserData(userId: string): Promise<void> {
  // Check for legal holds or retention requirements
  const retentionCheck = await checkRetentionRequirements(userId);
  if (retentionCheck.blocked) {
    throw new Error(`Cannot delete: ${retentionCheck.reason}`);
  }
  
  await prisma.$transaction([
    // Delete related data first
    prisma.activityLog.deleteMany({ where: { userId } }),
    prisma.preference.deleteMany({ where: { userId } }),
    prisma.session.deleteMany({ where: { userId } }),
    
    // Anonymize data that must be retained
    prisma.order.updateMany({
      where: { userId },
      data: { 
        userId: null, 
        customerEmail: 'deleted@anonymized.local',
        customerName: 'Deleted User',
      },
    }),
    
    // Delete user account
    prisma.user.delete({ where: { id: userId } }),
  ]);
  
  // Log deletion for audit
  await auditLog.record({
    action: 'USER_DATA_DELETED',
    subjectId: userId,
    timestamp: new Date(),
  });
}

// Right to Rectification (Article 16)
async function updateUserData(
  userId: string, 
  updates: Partial<UserProfile>
): Promise<User> {
  const user = await prisma.user.update({
    where: { id: userId },
    data: {
      profile: { update: updates },
      updatedAt: new Date(),
    },
  });
  
  await auditLog.record({
    action: 'USER_DATA_UPDATED',
    subjectId: userId,
    changes: Object.keys(updates),
    timestamp: new Date(),
  });
  
  return user;
}

// Right to Data Portability (Article 20)
async function exportPortableData(userId: string): Promise<Buffer> {
  const data = await exportUserData(userId);
  
  // Return in machine-readable format
  return Buffer.from(JSON.stringify(data, null, 2));
}
```

### Consent Management

```typescript
// lib/privacy/consent.ts

interface ConsentRecord {
  userId: string;
  purpose: string;
  granted: boolean;
  timestamp: Date;
  version: string;  // Policy version
  method: 'explicit' | 'implicit';
  ipAddress?: string;
}

async function recordConsent(consent: ConsentRecord): Promise<void> {
  await prisma.consent.create({
    data: {
      ...consent,
      // Store evidence for compliance
      evidenceHash: hashConsent(consent),
    },
  });
}

async function checkConsent(
  userId: string, 
  purpose: string
): Promise<boolean> {
  const consent = await prisma.consent.findFirst({
    where: { 
      userId, 
      purpose,
      granted: true,
    },
    orderBy: { timestamp: 'desc' },
  });
  
  return consent !== null;
}

// Consent-aware data processing
async function processAnalytics(userId: string, event: AnalyticsEvent) {
  const hasConsent = await checkConsent(userId, 'analytics');
  
  if (!hasConsent) {
    // Log without PII or skip entirely
    return;
  }
  
  await analytics.track(event);
}
```

### Privacy Checklist

```
DATA COLLECTION
─────────────────────────────────────────────────────────────
□ Only collect data that's necessary
□ Document purpose for each data field
□ Obtain explicit consent where required
□ Provide clear privacy notice at collection

DATA STORAGE
─────────────────────────────────────────────────────────────
□ Encrypt sensitive data at rest
□ Implement access controls
□ Define retention periods
□ Automatic deletion when retention expires

DATA PROCESSING
─────────────────────────────────────────────────────────────
□ Check consent before processing
□ Log all data access for audit
□ Minimize data in logs (no PII)
□ Anonymize data for analytics

USER RIGHTS
─────────────────────────────────────────────────────────────
□ Data export functionality (portability)
□ Account deletion functionality (erasure)
□ Data correction capability (rectification)
□ Consent withdrawal mechanism

THIRD PARTIES
─────────────────────────────────────────────────────────────
□ Data processing agreements in place
□ No sharing without consent
□ Sub-processor list maintained
□ Transfer mechanisms for international data
```

---

## 5.28 SECRET MANAGEMENT

Prevent secrets from entering version control and manage them securely.

### Prevention with Pre-Commit Hooks

```bash
# .pre-commit-config.yaml

repos:
  # Detect secrets before commit
  - repo: https://github.com/Yelp/detect-secrets
    rev: v1.4.0
    hooks:
      - id: detect-secrets
        args: ['--baseline', '.secrets.baseline']
  
  # AWS-specific secret detection
  - repo: https://github.com/awslabs/git-secrets
    rev: master
    hooks:
      - id: git-secrets

# Install hooks
# pip install pre-commit
# pre-commit install
```

### Git-Secrets Setup

```bash
# Install git-secrets
brew install git-secrets  # macOS
# or
git clone https://github.com/awslabs/git-secrets.git
cd git-secrets && make install

# Initialize in repository
cd your-project
git secrets --install

# Register AWS patterns
git secrets --register-aws

# Add custom patterns
git secrets --add 'PRIVATE_KEY'
git secrets --add 'sk_live_[a-zA-Z0-9]{24}'  # Stripe live key
git secrets --add 'ghp_[a-zA-Z0-9]{36}'      # GitHub PAT

# Add allowed patterns (for example keys in docs)
git secrets --add --allowed 'AKIAIOSFODNN7EXAMPLE'
git secrets --add --allowed 'sk_test_'
```

### Gitleaks Configuration

```yaml
# .gitleaks.toml

title = "Gitleaks Config"

[allowlist]
  description = "Allowlisted patterns"
  paths = [
    '''\.secrets\.baseline''',
    '''package-lock\.json''',
    '''yarn\.lock''',
  ]
  regexes = [
    '''EXAMPLE''',
    '''sk_test_''',
    '''pk_test_''',
  ]

[[rules]]
  id = "aws-access-key-id"
  description = "AWS Access Key ID"
  regex = '''(A3T[A-Z0-9]|AKIA|AGPA|AIDA|AROA|AIPA|ANPA|ANVA|ASIA)[A-Z0-9]{16}'''
  tags = ["aws", "key"]

[[rules]]
  id = "stripe-secret-key"
  description = "Stripe Secret Key"
  regex = '''sk_live_[a-zA-Z0-9]{24,}'''
  tags = ["stripe", "key"]

[[rules]]
  id = "github-pat"
  description = "GitHub Personal Access Token"
  regex = '''ghp_[a-zA-Z0-9]{36}'''
  tags = ["github", "token"]

[[rules]]
  id = "generic-api-key"
  description = "Generic API Key"
  regex = '''(?i)(api[_-]?key|apikey|secret[_-]?key)\s*[:=]\s*['"][a-zA-Z0-9]{20,}['"]'''
  tags = ["generic", "api-key"]
```

### Environment Variable Management

```typescript
// lib/env.ts - Type-safe environment variables

import { z } from 'zod';

const envSchema = z.object({
  // Database
  DATABASE_URL: z.string().url(),
  
  // Authentication
  NEXTAUTH_SECRET: z.string().min(32),
  NEXTAUTH_URL: z.string().url(),
  
  // OAuth Providers
  GOOGLE_CLIENT_ID: z.string(),
  GOOGLE_CLIENT_SECRET: z.string(),
  
  // Stripe
  STRIPE_SECRET_KEY: z.string().startsWith('sk_'),
  STRIPE_WEBHOOK_SECRET: z.string().startsWith('whsec_'),
  
  // External Services
  RESEND_API_KEY: z.string().startsWith('re_'),
  SENTRY_DSN: z.string().url().optional(),
});

// Validate at startup
function validateEnv() {
  const result = envSchema.safeParse(process.env);
  
  if (!result.success) {
    console.error('❌ Invalid environment variables:');
    console.error(result.error.format());
    throw new Error('Invalid environment variables');
  }
  
  return result.data;
}

export const env = validateEnv();
```

### .gitignore for Secrets

```gitignore
# Environment files
.env
.env.local
.env.*.local
.env.development
.env.production

# Secret files
*.pem
*.key
*.p12
*.pfx
secrets/
.secrets/

# IDE with potential secrets
.idea/
.vscode/settings.json

# Cloud credentials
.aws/
.gcp/
.azure/
credentials.json
service-account.json

# SSH keys (should never be in repo)
id_rsa
id_ed25519
*.pub
```

### Secret Rotation

```typescript
// lib/secrets/rotation.ts

interface SecretMetadata {
  key: string;
  createdAt: Date;
  expiresAt: Date;
  rotationDue: Date;
  lastRotated: Date | null;
}

async function checkSecretRotation(): Promise<void> {
  const secrets = await getSecretMetadata();
  const now = new Date();
  
  for (const secret of secrets) {
    if (now > secret.rotationDue) {
      console.warn(`⚠️ Secret ${secret.key} is due for rotation`);
      
      // Send alert
      await alerting.send({
        severity: 'warning',
        title: 'Secret rotation required',
        message: `${secret.key} should be rotated`,
        metadata: {
          lastRotated: secret.lastRotated,
          rotationDue: secret.rotationDue,
        },
      });
    }
    
    if (now > secret.expiresAt) {
      console.error(`🚨 Secret ${secret.key} has expired!`);
      
      await alerting.send({
        severity: 'critical',
        title: 'Secret expired',
        message: `${secret.key} has expired and may cause failures`,
      });
    }
  }
}

// Recommended rotation periods
const ROTATION_POLICIES = {
  'database-password': 90,      // 90 days
  'api-keys': 180,              // 180 days
  'oauth-secrets': 365,         // 1 year
  'encryption-keys': 365,       // 1 year
  'signing-keys': 730,          // 2 years
};
```

### Secret Management Checklist

```
PREVENTION
─────────────────────────────────────────────────────────────
□ Pre-commit hooks installed (git-secrets, detect-secrets)
□ CI/CD runs secret scanning
□ .gitignore includes all secret files
□ Example files use fake/example values

STORAGE
─────────────────────────────────────────────────────────────
□ Secrets in environment variables (not code)
□ Production secrets in secret manager (Vault, AWS SM)
□ Environment validation at startup
□ Different secrets per environment

ROTATION
─────────────────────────────────────────────────────────────
□ Rotation schedule defined
□ Rotation alerts configured
□ Rotation procedure documented
□ Zero-downtime rotation possible

INCIDENT RESPONSE
─────────────────────────────────────────────────────────────
□ Know how to rotate each secret type
□ Have revocation procedure ready
□ Audit log access to secrets
□ Incident playbook documented
```

### If a Secret is Exposed

```bash
# 1. Immediately rotate the secret
# (Do this FIRST, before cleaning history)

# 2. Revoke the old secret with the provider
# - AWS: Deactivate access key
# - Stripe: Roll API key
# - GitHub: Delete token

# 3. Clean git history (if needed)
# Using BFG Repo-Cleaner (recommended)
bfg --replace-text passwords.txt repo.git
git reflog expire --expire=now --all
git gc --prune=now --aggressive

# Or using git filter-repo
git filter-repo --replace-text expressions.txt

# 4. Force push (coordinate with team!)
git push --force --all

# 5. Notify team and audit
# - All team members must re-clone
# - Document incident
# - Review how it happened
```

---

## 5.29 RATE LIMITING

Protect APIs from abuse using appropriate rate limiting algorithms.

### Rate Limiting Algorithms

```
ALGORITHMS COMPARISON
═══════════════════════════════════════════════════════════════

TOKEN BUCKET
─────────────────────────────────────────────────────────────
Behavior:   Allows bursts up to bucket capacity
Use case:   APIs with occasional traffic spikes
Pros:       Flexible, handles bursts well
Cons:       Can allow temporary overload

LEAKY BUCKET
─────────────────────────────────────────────────────────────
Behavior:   Constant rate output regardless of input
Use case:   APIs needing smooth, consistent load
Pros:       Predictable load on backend
Cons:       Drops excess requests immediately

FIXED WINDOW
─────────────────────────────────────────────────────────────
Behavior:   Count requests in fixed time windows
Use case:   Simple implementations
Pros:       Easy to understand and implement
Cons:       Allows 2x burst at window boundaries

SLIDING WINDOW
─────────────────────────────────────────────────────────────
Behavior:   Rolling window for smoother limits
Use case:   Production APIs needing accuracy
Pros:       No boundary burst problem
Cons:       More complex, higher memory
```

### Token Bucket Implementation

```typescript
// lib/rate-limit/token-bucket.ts

interface TokenBucket {
  tokens: number;
  lastRefill: number;
}

interface RateLimitConfig {
  bucketSize: number;      // Max tokens (burst capacity)
  refillRate: number;      // Tokens per second
  keyPrefix: string;
}

class TokenBucketRateLimiter {
  private redis: Redis;
  private config: RateLimitConfig;
  
  constructor(redis: Redis, config: RateLimitConfig) {
    this.redis = redis;
    this.config = config;
  }
  
  async consume(key: string, tokens: number = 1): Promise<{
    allowed: boolean;
    remaining: number;
    retryAfter?: number;
  }> {
    const bucketKey = `${this.config.keyPrefix}:${key}`;
    const now = Date.now();
    
    const result = await this.redis.eval(`
      local bucket_key = KEYS[1]
      local bucket_size = tonumber(ARGV[1])
      local refill_rate = tonumber(ARGV[2])
      local now = tonumber(ARGV[3])
      local requested = tonumber(ARGV[4])
      
      local bucket = redis.call('HMGET', bucket_key, 'tokens', 'last_refill')
      local tokens = tonumber(bucket[1]) or bucket_size
      local last_refill = tonumber(bucket[2]) or now
      
      -- Calculate tokens to add based on time elapsed
      local elapsed = (now - last_refill) / 1000
      local refill = elapsed * refill_rate
      tokens = math.min(bucket_size, tokens + refill)
      
      if tokens >= requested then
        tokens = tokens - requested
        redis.call('HMSET', bucket_key, 'tokens', tokens, 'last_refill', now)
        redis.call('EXPIRE', bucket_key, 3600)
        return {1, tokens}
      else
        redis.call('HMSET', bucket_key, 'tokens', tokens, 'last_refill', now)
        redis.call('EXPIRE', bucket_key, 3600)
        local retry_after = (requested - tokens) / refill_rate
        return {0, tokens, retry_after}
      end
    `, 1, bucketKey, 
       this.config.bucketSize, 
       this.config.refillRate, 
       now, 
       tokens
    );
    
    const [allowed, remaining, retryAfter] = result as [number, number, number?];
    
    return {
      allowed: allowed === 1,
      remaining: Math.floor(remaining),
      retryAfter: retryAfter ? Math.ceil(retryAfter) : undefined,
    };
  }
}
```

### Sliding Window Implementation

```typescript
// lib/rate-limit/sliding-window.ts

class SlidingWindowRateLimiter {
  private redis: Redis;
  private windowMs: number;
  private maxRequests: number;
  
  constructor(redis: Redis, windowMs: number, maxRequests: number) {
    this.redis = redis;
    this.windowMs = windowMs;
    this.maxRequests = maxRequests;
  }
  
  async check(key: string): Promise<{
    allowed: boolean;
    remaining: number;
    resetAt: number;
  }> {
    const now = Date.now();
    const windowStart = now - this.windowMs;
    
    const result = await this.redis.eval(`
      local key = KEYS[1]
      local window_start = tonumber(ARGV[1])
      local now = tonumber(ARGV[2])
      local max_requests = tonumber(ARGV[3])
      local window_ms = tonumber(ARGV[4])
      
      -- Remove old entries
      redis.call('ZREMRANGEBYSCORE', key, '-inf', window_start)
      
      -- Count current requests
      local current = redis.call('ZCARD', key)
      
      if current < max_requests then
        -- Add this request
        redis.call('ZADD', key, now, now .. '-' .. math.random())
        redis.call('PEXPIRE', key, window_ms)
        return {1, max_requests - current - 1, now + window_ms}
      else
        -- Get oldest entry to calculate reset time
        local oldest = redis.call('ZRANGE', key, 0, 0, 'WITHSCORES')
        local reset_at = oldest[2] and (tonumber(oldest[2]) + window_ms) or (now + window_ms)
        return {0, 0, reset_at}
      end
    `, 1, key, windowStart, now, this.maxRequests, this.windowMs);
    
    const [allowed, remaining, resetAt] = result as [number, number, number];
    
    return {
      allowed: allowed === 1,
      remaining,
      resetAt,
    };
  }
}
```

### Rate Limit Middleware

```typescript
// middleware/rate-limit.ts

import { NextRequest, NextResponse } from 'next/server';
import { Ratelimit } from '@upstash/ratelimit';
import { Redis } from '@upstash/redis';

const redis = Redis.fromEnv();

// Different rate limits for different endpoints
const rateLimiters = {
  api: new Ratelimit({
    redis,
    limiter: Ratelimit.slidingWindow(100, '1 m'),  // 100 req/min
    prefix: 'ratelimit:api',
  }),
  auth: new Ratelimit({
    redis,
    limiter: Ratelimit.slidingWindow(5, '15 m'),   // 5 req/15min
    prefix: 'ratelimit:auth',
  }),
  upload: new Ratelimit({
    redis,
    limiter: Ratelimit.tokenBucket(10, '1 h', 5),  // 10/hour, burst 5
    prefix: 'ratelimit:upload',
  }),
};

export async function rateLimitMiddleware(request: NextRequest) {
  const path = request.nextUrl.pathname;
  const ip = request.ip ?? request.headers.get('x-forwarded-for') ?? 'unknown';
  
  // Select rate limiter based on path
  let limiter: Ratelimit;
  let key: string;
  
  if (path.startsWith('/api/auth')) {
    limiter = rateLimiters.auth;
    key = `auth:${ip}`;
  } else if (path.startsWith('/api/upload')) {
    limiter = rateLimiters.upload;
    key = `upload:${ip}`;
  } else if (path.startsWith('/api/')) {
    limiter = rateLimiters.api;
    key = `api:${ip}`;
  } else {
    return NextResponse.next();
  }
  
  const { success, limit, remaining, reset } = await limiter.limit(key);
  
  const response = success 
    ? NextResponse.next()
    : NextResponse.json(
        { 
          error: 'Too Many Requests',
          retryAfter: Math.ceil((reset - Date.now()) / 1000),
        },
        { status: 429 }
      );
  
  // Add rate limit headers (RFC 6585)
  response.headers.set('X-RateLimit-Limit', limit.toString());
  response.headers.set('X-RateLimit-Remaining', remaining.toString());
  response.headers.set('X-RateLimit-Reset', reset.toString());
  
  if (!success) {
    response.headers.set('Retry-After', Math.ceil((reset - Date.now()) / 1000).toString());
  }
  
  return response;
}
```

### Rate Limit Response Headers

```
STANDARD HEADERS
═══════════════════════════════════════════════════════════════

X-RateLimit-Limit        Maximum requests allowed
X-RateLimit-Remaining    Requests remaining in window
X-RateLimit-Reset        Unix timestamp when limit resets
Retry-After              Seconds until retry allowed (on 429)

EXAMPLE RESPONSE (429 Too Many Requests)
─────────────────────────────────────────────────────────────
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1701720000
Retry-After: 60

{
  "type": "https://api.example.com/problems/rate-limited",
  "title": "Too Many Requests",
  "status": 429,
  "detail": "Rate limit exceeded. Please retry after 60 seconds.",
  "retryAfter": 60
}
```

### Tiered Rate Limits

```typescript
// lib/rate-limit/tiered.ts

type UserTier = 'anonymous' | 'free' | 'pro' | 'enterprise';

const tierLimits: Record<UserTier, { requests: number; window: string }> = {
  anonymous: { requests: 10, window: '1 m' },
  free: { requests: 100, window: '1 m' },
  pro: { requests: 1000, window: '1 m' },
  enterprise: { requests: 10000, window: '1 m' },
};

async function getRateLimiterForUser(userId?: string): Promise<{
  limiter: Ratelimit;
  key: string;
  tier: UserTier;
}> {
  let tier: UserTier = 'anonymous';
  let key = `anon:${ip}`;
  
  if (userId) {
    const user = await getUser(userId);
    tier = user.tier;
    key = `user:${userId}`;
  }
  
  const limits = tierLimits[tier];
  const limiter = new Ratelimit({
    redis,
    limiter: Ratelimit.slidingWindow(limits.requests, limits.window),
    prefix: `ratelimit:${tier}`,
  });
  
  return { limiter, key, tier };
}
```

### Rate Limiting Checklist

```
IMPLEMENTATION
─────────────────────────────────────────────────────────────
□ Choose appropriate algorithm for use case
□ Use distributed rate limiting (Redis)
□ Set limits per endpoint type
□ Support different tiers/user types

HEADERS
─────────────────────────────────────────────────────────────
□ X-RateLimit-Limit header present
□ X-RateLimit-Remaining header present
□ X-RateLimit-Reset header present
□ Retry-After on 429 responses

DOCUMENTATION
─────────────────────────────────────────────────────────────
□ Rate limits documented in API docs
□ Different limits by tier explained
□ Error response format documented
□ Retry strategies recommended

MONITORING
─────────────────────────────────────────────────────────────
□ Track 429 response rate
□ Alert on sudden rate limit spikes
□ Identify abusive clients
□ Monitor by tier/endpoint
```

---

# PART VI: POLISH

## 6.0 THE POLISH STANDARD

This is what separates good from great. It's the part most people skip.

---

## 6.1 SCROLL EXPERIENCE

Scroll is the primary interaction. Make it exceptional.

### Smooth Scroll
```tsx
// Use Lenis for global smooth scroll
import { ReactLenis } from '@studio-freight/react-lenis';

interface LenisProviderProps {
  children: React.ReactNode;
}

export function LenisProvider({ children }: LenisProviderProps) {
  return (
    <ReactLenis root options={{ lerp: 0.1, duration: 1.5 }}>
      {children}
    </ReactLenis>
  );
}
```

### Scroll-Triggered Reveals
Content should enter with intention:

```tsx
<motion.div
  initial={{ opacity: 0, y: 40 }}
  whileInView={{ opacity: 1, y: 0 }}
  viewport={{ once: true, margin: "-100px" }}
  transition={{ duration: 0.6, ease: [0.22, 1, 0.36, 1] }}
>
  {children}
</motion.div>
```

### Staggered Children
```tsx
const containerVariants = {
  hidden: { opacity: 0 },
  show: {
    opacity: 1,
    transition: { staggerChildren: 0.1 }
  }
};

const itemVariants = {
  hidden: { opacity: 0, y: 20 },
  show: { opacity: 1, y: 0 }
};

<motion.ul variants={containerVariants} initial="hidden" whileInView="show">
  {items.map((item) => (
    <motion.li key={item.id} variants={itemVariants} />
  ))}
</motion.ul>
```

### Parallax (Subtle)
```tsx
const { scrollYProgress } = useScroll();
const y = useTransform(scrollYProgress, [0, 1], [0, -50]);

<motion.div style={{ y }}>
  {/* Moves slower than scroll */}
</motion.div>
```

Parallax should be subtle. If users notice it, it's too much.

---

## 6.2 MICRO-INTERACTIONS

Every interactive element needs feedback.

### Hover States
```
Buttons:     Subtle background shift, slight lift
Links:       Underline animation, color shift
Cards:       Lift, shadow increase
Icons:       Scale or color shift
```

### Click Feedback
The user should feel the click.
```tsx
<motion.button
  whileTap={{ scale: 0.98 }}
>
```

### Loading Feedback
Never leave users wondering if something is happening.

---

## 6.3 TRANSITIONS

### Between States
State changes should animate:
```tsx
<motion.div layout>
  {/* Content */}
</motion.div>
```

### Between Pages
Page transitions signal navigation:
```tsx
// app/template.tsx
<motion.div
  initial={{ opacity: 0 }}
  animate={{ opacity: 1 }}
  exit={{ opacity: 0 }}
>
  {children}
</motion.div>
```

### The Transition Rule
If something changes, it should animate. Instant changes feel broken.

---

## 6.4 COPY

Words are interface. Write with intention.

### Principles
```
Clear over clever
Concise over comprehensive
Helpful over formal
Active over passive
```

### Button Labels
Use verbs, not nouns:
```
GOOD: "Save changes"
BAD:  "Submit"

GOOD: "Create account"
BAD:  "Sign up"

GOOD: "Delete project"
BAD:  "Remove"
```

### Error Messages
```
GOOD: "Email is already registered. Try signing in instead."
BAD:  "Duplicate entry for field 'email'"
```

### Empty States
```
GOOD: "No projects yet. Create your first project to get started."
BAD:  "No data"
```

---

## 6.5 DETAILS

These tiny things signal quality:

### Cursor
```css
button, a, [role="button"]   → cursor: pointer
disabled elements            → cursor: not-allowed
draggable                   → cursor: grab (grabbing when active)
text                        → cursor: text
loading                     → cursor: wait
```

### Selection
```css
::selection {
  background: hsl(var(--primary) / 0.2);
}
```

### Scrollbar (where appropriate)
```css
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-track {
  background: transparent;
}
::-webkit-scrollbar-thumb {
  background: hsl(var(--border));
  border-radius: 4px;
}
```

### Text Rendering
```css
body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
```

---

## 6.6 THE POLISH CHECKLIST

Before shipping, verify:

```
Typography:
□ Hierarchy is clear (squint test passes)
□ Line lengths are readable (45-75 characters)
□ No orphans on important headlines
□ Proper quotes (" " not " ")

Spacing:
□ Consistent rhythm
□ Related elements grouped
□ Adequate breathing room

Color:
□ Contrast passes WCAG AA
□ Works in both light and dark mode
□ Palette is restrained

Motion:
□ All interactions have feedback
□ Transitions are smooth (60fps)
□ Easing feels physical
□ Reduced motion respected

States:
□ All interactive states defined
□ Loading states exist
□ Error states are helpful
□ Empty states guide users

Details:
□ Cursors are appropriate
□ Focus states are visible
□ Selection color defined
□ Favicon and touch icons exist
```

---

# PART VII: APPROVED REGISTRY

## 7.0 CORE STACK

```
Framework:     Next.js 15+
Language:      TypeScript 5+ (strict)
Styling:       Tailwind CSS 4+
Components:    shadcn/ui
Icons:         Lucide React
```

## 7.1 DATA & STATE

```
Server state:  TanStack Query v5
Client state:  Zustand
Form state:    React Hook Form
Validation:    Zod
URL state:     nuqs
```

## 7.2 SERVICES

```
Auth:          Clerk
Payments:      Stripe
Email:         Resend
File uploads:  Uploadthing
Database:      Supabase / Neon
ORM:           Drizzle
CMS:           Sanity
Errors:        Sentry
Analytics:     PostHog
Rate limiting: Upstash
Background:    Trigger.dev
AI:            Vercel AI SDK
```

## 7.3 UI & FEEDBACK

```
Toasts:        sonner
Modals:        shadcn/ui Dialog
Tooltips:      shadcn/ui Tooltip
Dropdowns:     shadcn/ui DropdownMenu
Date picker:   shadcn/ui Calendar
```

## 7.4 ANIMATION

```
Smooth scroll:       Lenis
Component motion:    Framer Motion
Scroll-triggered:    GSAP ScrollTrigger
Text splitting:      SplitType
3D:                  React Three Fiber
```

## 7.5 TESTING

```
Unit:          Vitest
Component:     Testing Library
E2E:           Playwright
Accessibility: axe-core
```

## 7.6 DEVELOPMENT & WORKFLOW

```
Linting:       ESLint
Formatting:    Prettier
Git hooks:     Husky + lint-staged
Commits:       Conventional Commits 1.0.0
Versioning:    Semantic Versioning 2.0.0
```

### Conventional Commits 1.0.0 (Mandatory)

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

**Types:**
```
feat:     New feature (MINOR version bump)
fix:      Bug fix (PATCH version bump)
docs:     Documentation only
style:    Code style (formatting, semicolons)
refactor: Code change that neither fixes nor adds
perf:     Performance improvement
test:     Adding or correcting tests
build:    Build system or dependencies
ci:       CI configuration
chore:    Other changes (configs, scripts)
revert:   Reverts a previous commit
```

**Breaking Changes:**
```
feat!: remove deprecated API endpoints

BREAKING CHANGE: The /v1/users endpoint has been removed.
Use /v2/users instead.
```

**Examples:**
```
feat(auth): add OAuth2 login support
fix(api): prevent race condition in user creation
docs: update API documentation for v2
refactor(components): extract Button into separate module
perf(images): implement lazy loading for gallery
test(auth): add integration tests for login flow
build(deps): upgrade React to 19.0
ci: add automated accessibility testing
chore: update .gitignore for new IDE
```

**Scope Guidelines:**
```
Use lowercase, hyphen-separated
Keep consistent across project
Examples: auth, api, ui, db, config
```

### Semantic Versioning 2.0.0

```
MAJOR.MINOR.PATCH

MAJOR: Breaking changes (feat! or BREAKING CHANGE)
MINOR: New features (feat)
PATCH: Bug fixes (fix)
```

**Pre-release:**
```
1.0.0-alpha.1
1.0.0-beta.1
1.0.0-rc.1
```

### Git Hooks (Husky + lint-staged)

```json
// package.json
{
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,md}": ["prettier --write"]
  }
}
```

```bash
# .husky/pre-commit
npx lint-staged

# .husky/commit-msg
npx --no -- commitlint --edit $1
```

### Branch Naming
```
feature/   New features
fix/       Bug fixes
docs/      Documentation
refactor/  Code refactoring
test/      Test additions

Examples:
feature/oauth-login
fix/user-creation-race-condition
docs/api-v2-documentation
```

---

# PART VIII: DECISION TREES

## State Management
```
From server/API?                    → TanStack Query
In URL (filters, tabs)?             → nuqs
In forms?                           → React Hook Form + Zod
Shared across distant components?   → Zustand
Local to one component?             → useState
```

## Rendering
```
Needs interactivity?                → Client Component
Needs browser APIs?                 → Client Component
Fetches data?                       → Server Component
Just renders props?                 → Server Component (default)
```

## Animation
```
Smooth scroll?                      → Lenis
Page transition?                    → Framer Motion
Scroll-triggered?                   → GSAP ScrollTrigger
Component enter/exit?               → Framer Motion
Hover/focus feedback?               → CSS or Framer Motion
3D?                                 → React Three Fiber
```

## Image Priority
```
Hero/LCP image?                     → priority={true}
Above fold?                         → priority={true}
Below fold?                         → lazy (default)
```

## Error Handling
```
Form field error?                   → Inline beneath field
Form submission error?              → Toast + inline summary
Page load error?                    → error.tsx boundary
Network error?                      → Toast with retry
Auth error?                         → Redirect to login
Not found?                          → not-found.tsx
```

## Caching
```
Static content (never changes)?     → force-cache (default)
User-specific data?                 → no-store
Shared data (changes rarely)?       → revalidate: 3600
Real-time data?                     → no-store + SWR/polling
After mutation?                     → revalidatePath/revalidateTag
```

## Component Splitting
```
>200 lines?                         → Split into smaller components
Reused 2+ times?                    → Extract to shared component
Has distinct responsibility?        → Own component
Complex internal state?             → Own component
Needs different loading state?      → Own component with Suspense
```

## Loading States
```
Known structure?                    → Skeleton
Unknown duration?                   → Spinner
Full page?                          → loading.tsx
Component-level?                    → Suspense boundary
Button action?                      → Inline spinner + disabled
```

## Feedback
```
Success (quick)?                    → Toast (auto-dismiss)
Success (important)?                → Toast + visual change
Error (recoverable)?                → Toast with action
Error (blocking)?                   → Inline message
Destructive action?                 → Confirmation dialog
Long operation?                     → Progress indicator
```

## When to Use Server Actions vs API Routes
```
Form submission?                    → Server Action
Simple mutation?                    → Server Action
Need streaming response?            → API Route
External webhook?                   → API Route
Third-party integration?            → API Route
Need custom headers/status?         → API Route
```

---

# PART IX: THE FORMULA

```
QUALITY = INTENTION × CRAFT × RESTRAINT
```

Applied through:
- Laws (inviolable rules)
- Standards (how things are built)
- Decision trees (how choices are made)
- Checklists (how quality is verified)

Verified by:
- The Squint Test (is hierarchy clear?)
- The Purpose Test (does everything have a job?)
- The Remove Test (what happens if I delete this?)
- The Best Test (is this the best version?)

---

# APPENDIX A: CHECKLIST

## Before Shipping

### Build
```
□ TypeScript: 0 errors
□ ESLint: 0 errors  
□ Tests: passing
□ Build: successful
```

### Performance
```
□ Lighthouse Performance ≥ 90
□ Lighthouse Accessibility = 100
□ LCP ≤ 2.5s
□ CLS ≤ 0.1
□ INP ≤ 200ms
```

### Accessibility
```
□ Keyboard navigation works
□ Focus states visible
□ Screen reader tested
□ Color contrast passes
□ Reduced motion respected
```

### Polish
```
□ All states complete
□ Transitions smooth
□ Copy clear
□ Details done
```

### Security
```
□ Input validated
□ Auth checked
□ Secrets not exposed
```

---

# APPENDIX B: TEMPLATES

## Page Template
```tsx
import { Metadata } from "next";

export const metadata: Metadata = {
  title: "Page Title | Site Name",
  description: "Compelling description under 160 characters.",
  openGraph: {
    title: "Page Title | Site Name",
    description: "Compelling description.",
    images: ["/og/page-name.jpg"],
  },
};

export default async function Page() {
  return (
    <main className="container py-section">
      {/* Content */}
    </main>
  );
}
```

## Component Template
```tsx
import { type ComponentProps } from "react";
import { cn } from "@/lib/utils";

interface ComponentNameProps extends ComponentProps<"div"> {
  /** Brief description of the prop */
  variant?: "default" | "secondary";
}

export function ComponentName({
  variant = "default",
  className,
  children,
  ...props
}: ComponentNameProps) {
  return (
    <div
      className={cn(
        "base-styles-here",
        variant === "secondary" && "variant-styles",
        className
      )}
      {...props}
    >
      {children}
    </div>
  );
}
```

## Server Action Template
```tsx
"use server";

import { z } from "zod";
import { auth } from "@/lib/auth";
import { revalidatePath } from "next/cache";

const schema = z.object({
  name: z.string().min(1, "Name is required"),
  email: z.string().email("Invalid email"),
});

export async function createItem(data: unknown) {
  // 1. Auth
  const session = await auth();
  if (!session) {
    return { error: "Unauthorized" };
  }

  // 2. Validate
  const result = schema.safeParse(data);
  if (!result.success) {
    return { error: result.error.flatten() };
  }

  // 3. Execute
  try {
    const item = await db.insert(items).values(result.data);
    revalidatePath("/items");
    return { data: item };
  } catch (error) {
    return { error: "Failed to create item" };
  }
}
```

## Form Template
```tsx
"use client";

import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";
import { Button } from "@/components/ui/button";
import { Form, FormField, FormItem, FormLabel, FormControl, FormMessage } from "@/components/ui/form";
import { Input } from "@/components/ui/input";

const schema = z.object({
  email: z.string().email("Invalid email address"),
  message: z.string().min(10, "Message must be at least 10 characters"),
});

type FormData = z.infer<typeof schema>;

export function ContactForm() {
  const form = useForm<FormData>({
    resolver: zodResolver(schema),
    defaultValues: { email: "", message: "" },
  });

  async function onSubmit(data: FormData) {
    const result = await submitForm(data);
    if (result.error) {
      // Handle error
    } else {
      // Handle success
    }
  }

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-6">
        <FormField
          control={form.control}
          name="email"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Email</FormLabel>
              <FormControl>
                <Input type="email" placeholder="you@example.com" {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />
        
        <Button type="submit" disabled={form.formState.isSubmitting}>
          {form.formState.isSubmitting ? "Sending..." : "Send message"}
        </Button>
      </form>
    </Form>
  );
}
```

## Animated Section Template
```tsx
"use client";

import { motion } from "framer-motion";
import { useReducedMotion } from "framer-motion";

interface SectionProps {
  children: React.ReactNode;
  className?: string;
}

export function AnimatedSection({ children, className }: SectionProps) {
  const prefersReducedMotion = useReducedMotion();

  return (
    <motion.section
      initial={prefersReducedMotion ? false : { opacity: 0, y: 40 }}
      whileInView={{ opacity: 1, y: 0 }}
      viewport={{ once: true, margin: "-100px" }}
      transition={{ 
        duration: prefersReducedMotion ? 0 : 0.6, 
        ease: [0.22, 1, 0.36, 1] 
      }}
      className={className}
    >
      {children}
    </motion.section>
  );
}
```

## Error Boundary Template
```tsx
"use client";

import { Button } from "@/components/ui/button";
import Link from "next/link";

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <main className="container flex min-h-[50vh] flex-col items-center justify-center text-center">
      <h1 className="text-2xl font-bold">Something went wrong</h1>
      <p className="mt-2 text-muted-foreground">
        We couldn't load this page. The error has been reported.
      </p>
      <div className="mt-6 flex gap-4">
        <Button onClick={reset}>Try again</Button>
        <Button variant="outline" asChild>
          <Link href="/">Go home</Link>
        </Button>
      </div>
    </main>
  );
}
```

## Loading Template
```tsx
import { Skeleton } from "@/components/ui/skeleton";

export default function Loading() {
  return (
    <main className="container py-section">
      <Skeleton className="h-12 w-1/3" />
      <Skeleton className="mt-4 h-6 w-2/3" />
      <div className="mt-8 grid gap-6 md:grid-cols-3">
        {[...Array(6)].map((_, i) => (
          <Skeleton key={i} className="h-48" />
        ))}
      </div>
    </main>
  );
}
```

---

# APPENDIX C: EASING REFERENCE

## CSS Cubic Beziers
```css
/* Standard easings */
--ease-in:      cubic-bezier(0.4, 0, 1, 1);
--ease-out:     cubic-bezier(0, 0, 0.2, 1);
--ease-in-out:  cubic-bezier(0.4, 0, 0.2, 1);

/* Premium easings */
--ease-smooth:  cubic-bezier(0.22, 1, 0.36, 1);
--ease-bounce:  cubic-bezier(0.34, 1.56, 0.64, 1);
--ease-expo:    cubic-bezier(0.16, 1, 0.3, 1);
```

## Framer Motion Springs
```tsx
// Snappy (buttons, toggles)
transition={{ type: "spring", stiffness: 500, damping: 30 }}

// Smooth (modals, sheets)
transition={{ type: "spring", stiffness: 300, damping: 30 }}

// Bouncy (playful UI)
transition={{ type: "spring", stiffness: 400, damping: 10 }}
```

---

# APPENDIX D: CSS UTILITIES

```css
/* Container */
.container {
  width: min(100% - 2rem, 1200px);
  margin-inline: auto;
}

/* Section padding */
.py-section {
  padding-block: clamp(3rem, 8vw, 8rem);
}

/* Text rendering */
body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Selection */
::selection {
  background: hsl(var(--primary) / 0.2);
}

/* Focus ring */
:focus-visible {
  outline: 2px solid hsl(var(--ring));
  outline-offset: 2px;
}

/* Hide scrollbar but keep functionality */
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
.no-scrollbar::-webkit-scrollbar {
  display: none;
}

/* Custom scrollbar */
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-track {
  background: transparent;
}
::-webkit-scrollbar-thumb {
  background: hsl(var(--border));
  border-radius: 4px;
}
::-webkit-scrollbar-thumb:hover {
  background: hsl(var(--muted-foreground));
}
```

---

# APPENDIX E: STANDARDS REFERENCE

## Incorporated Industry Standards

This framework incorporates and enforces the following battle-tested industry standards:

### Accessibility

| Standard | Version | Authority | Reference |
|----------|---------|-----------|-----------|
| WCAG | 2.2 AA | W3C | https://www.w3.org/WAI/WCAG22/quickref/ |
| ARIA | 1.2 | W3C | https://www.w3.org/TR/wai-aria-1.2/ |

**Key Requirements Enforced:**
- WCAG 1.4.3: Contrast minimum 4.5:1 (normal), 3:1 (large)
- WCAG 1.4.11: Non-text contrast minimum 3:1
- WCAG 2.1.1: Keyboard accessible
- WCAG 2.4.7: Focus visible
- WCAG 2.5.8: Target size minimum 24×24px
- WCAG 1.4.12: Text spacing adjustable
- WCAG 3.3.8: Accessible authentication

### Design System

| Standard | Version | Authority | Reference |
|----------|---------|-----------|-----------|
| Material Design 3 | Latest | Google | https://m3.material.io/ |
| Material Web | Latest | Google | https://material-web.dev/ |
| Material Color Utilities | Latest | Google | https://github.com/material-foundation/material-color-utilities |

**M3 Systems Enforced:**
- **Typography**: 15 tokens (Display, Headline, Title, Body, Label × Large/Medium/Small)
- **Color**: Tonal color roles (Primary, Secondary, Tertiary, Surface, Error)
- **Shape**: Corner radius scale (None, Extra-small, Small, Medium, Large, Extra-large, Full)
- **Motion**: Duration and easing tokens
- **Elevation**: Tonal surface elevation (replaces shadow-based)

**Typography Token Reference:**
| Token | Size | Weight | Line Height |
|-------|------|--------|-------------|
| display-large | 57px | 400 | 64px |
| display-medium | 45px | 400 | 52px |
| display-small | 36px | 400 | 44px |
| headline-large | 32px | 400 | 40px |
| headline-medium | 28px | 400 | 36px |
| headline-small | 24px | 400 | 32px |
| title-large | 22px | 400 | 28px |
| title-medium | 16px | 500 | 24px |
| title-small | 14px | 500 | 20px |
| body-large | 16px | 400 | 24px |
| body-medium | 14px | 400 | 20px |
| body-small | 12px | 400 | 16px |
| label-large | 14px | 500 | 20px |
| label-medium | 12px | 500 | 16px |
| label-small | 11px | 500 | 16px |

**Shape Token Reference:**
| Token | Corner Radius |
|-------|---------------|
| corner-none | 0px |
| corner-extra-small | 4px |
| corner-small | 8px |
| corner-medium | 12px |
| corner-large | 16px |
| corner-extra-large | 28px |
| corner-full | 50% |

**Tools:**
- Material Theme Builder: https://m3.material.io/theme-builder
- Figma Material 3 Design Kit: https://www.figma.com/community/file/1035203688168086460

### Performance

| Standard | Version | Authority | Reference |
|----------|---------|-----------|-----------|
| Core Web Vitals | 2024 | Google | https://web.dev/articles/vitals |

**Thresholds Enforced:**
- LCP (Largest Contentful Paint): ≤2.5s
- INP (Interaction to Next Paint): ≤200ms
- CLS (Cumulative Layout Shift): ≤0.1
- FCP (First Contentful Paint): ≤1.8s (recommended)
- TTFB (Time to First Byte): ≤800ms (recommended)

### Security

| Standard | Version | Authority | Reference |
|----------|---------|-----------|-----------|
| OWASP Top 10 | 2021 | OWASP | https://owasp.org/www-project-top-ten/ |
| OWASP API Security | 2023 | OWASP | https://owasp.org/API-Security/ |

**Key Protections Enforced:**
- A01: Broken Access Control mitigation
- A02: Cryptographic Failures prevention
- A03: Injection prevention (parameterized queries)
- A04: Insecure Design prevention (threat modeling)
- A05: Security Misconfiguration prevention (headers)
- A06: Vulnerable Components detection
- A07: Authentication Failures prevention
- A08: Data Integrity validation
- A09: Logging and Monitoring
- A10: SSRF prevention

### Security Headers

| Header | Directive | Reference |
|--------|-----------|-----------|
| Content-Security-Policy | default-src 'self' | https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP |
| Strict-Transport-Security | max-age=63072000 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security |
| X-Content-Type-Options | nosniff | RFC 7034 |
| X-Frame-Options | DENY | RFC 7034 |
| Referrer-Policy | strict-origin-when-cross-origin | https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy |
| Permissions-Policy | camera=(), microphone=() | https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Permissions-Policy |

### Development Workflow

| Standard | Version | Authority | Reference |
|----------|---------|-----------|-----------|
| Conventional Commits | 1.0.0 | conventionalcommits.org | https://www.conventionalcommits.org/ |
| Semantic Versioning | 2.0.0 | semver.org | https://semver.org/ |

**Commit Types Enforced:**
- `feat`: New feature (MINOR)
- `fix`: Bug fix (PATCH)
- `docs`: Documentation
- `style`: Code style
- `refactor`: Code restructuring
- `perf`: Performance improvement
- `test`: Tests
- `build`: Build system
- `ci`: CI/CD
- `chore`: Maintenance

### HTTP/REST & API

| Standard | Authority | Reference |
|----------|-----------|-----------|
| HTTP Semantics | IETF RFC 9110 | https://httpwg.org/specs/rfc9110.html |
| HTTP Methods | IETF RFC 7231 | https://datatracker.ietf.org/doc/html/rfc7231 |
| HTTP Status Codes | IETF RFC 7231 | https://datatracker.ietf.org/doc/html/rfc7231#section-6 |
| Problem Details (Errors) | IETF RFC 9457 | https://datatracker.ietf.org/doc/html/rfc9457 |
| OpenAPI Specification | OpenAPI Initiative | https://spec.openapis.org/oas/v3.1.0 |
| JSON:API | jsonapi.org | https://jsonapi.org/ |

**RFC 9457 Problem Details Format (Mandatory for errors):**
```json
{
  "type": "https://api.example.com/problems/not-found",
  "title": "Resource Not Found",
  "status": 404,
  "detail": "User with ID '123' does not exist",
  "instance": "/api/users/123"
}
```

### Architecture

| Standard | Version | Authority | Reference |
|----------|---------|-----------|-----------|
| 12-Factor App | 1.0 | Heroku (Adam Wiggins) | https://12factor.net/ |
| ADRs (MADR) | 3.0 | adr.github.io | https://adr.github.io/ |

**12 Factors Enforced:**
1. **Codebase** - One codebase, many deploys
2. **Dependencies** - Explicitly declared (package.json)
3. **Config** - Environment variables
4. **Backing Services** - Attached resources (DB, cache)
5. **Build/Release/Run** - Strictly separated
6. **Processes** - Stateless
7. **Port Binding** - Self-contained
8. **Concurrency** - Scale via process model
9. **Disposability** - Fast startup, graceful shutdown
10. **Dev/Prod Parity** - Keep environments similar
11. **Logs** - Event streams to stdout
12. **Admin Processes** - One-off tasks

**ADR Template (MADR):**
- Status: Proposed | Accepted | Deprecated | Superseded
- Context: What is the issue?
- Decision: What is the change?
- Consequences: What are the trade-offs?

### Documentation

| Standard | Authority | Reference |
|----------|-----------|-----------|
| Diátaxis | Daniele Procida | https://diataxis.fr/ |

**Four Documentation Types:**
- **Tutorials**: Learning-oriented (teach by doing)
- **How-to Guides**: Task-oriented (solve a problem)
- **Reference**: Information-oriented (describe the machinery)
- **Explanation**: Understanding-oriented (discuss concepts)

### Reliability

| Standard | Authority | Reference |
|----------|-----------|-----------|
| SLI/SLO/SLA | Google SRE | https://sre.google/sre-book/service-level-objectives/ |
| Error Budgets | Google SRE | https://sre.google/workbook/implementing-slos/ |

**Golden Signals:**
- Latency: Response time (p50, p95, p99)
- Traffic: Requests per second
- Errors: Error rate percentage
- Saturation: Resource utilization

### API Lifecycle

| Standard | Authority | Reference |
|----------|-----------|-----------|
| Sunset Header | IETF RFC 8594 | https://www.rfc-editor.org/rfc/rfc8594.html |
| Deprecation Header | IETF Draft | https://datatracker.ietf.org/doc/draft-ietf-httpapi-deprecation-header/ |

**Deprecation Headers:**
- `Deprecation: true` - Mark as deprecated
- `Sunset: Sat, 31 Dec 2025 23:59:59 GMT` - Removal date
- `Link: <url>; rel="deprecation"` - Migration guide

### Feature Management

| Standard | Authority | Reference |
|----------|-----------|-----------|
| Feature Flags | Martin Fowler | https://martinfowler.com/articles/feature-toggles.html |

**Flag Categories:**
- Release Toggles: Hide incomplete features
- Experiment Toggles: A/B testing
- Ops Toggles: Operational control
- Permission Toggles: User access control

### Changelog

| Standard | Version | Authority | Reference |
|----------|---------|-----------|-----------|
| Keep a Changelog | 1.1.0 | keepachangelog.com | https://keepachangelog.com/ |

**Change Categories:**
- Added, Changed, Deprecated, Removed, Fixed, Security

### Privacy

| Standard | Authority | Reference |
|----------|-----------|-----------|
| Privacy by Design | EU GDPR Art. 25 | https://gdpr-info.eu/art-25-gdpr/ |
| GDPR | European Union | https://gdpr-info.eu/ |

**7 Principles:**
1. Proactive not Reactive
2. Privacy as Default
3. Privacy Embedded into Design
4. Full Functionality (Positive-Sum)
5. End-to-End Security
6. Visibility and Transparency
7. Respect for User Privacy

### Secret Management

| Standard | Authority | Reference |
|----------|-----------|-----------|
| git-secrets | AWS Labs | https://github.com/awslabs/git-secrets |
| Gitleaks | Gitleaks | https://github.com/gitleaks/gitleaks |
| detect-secrets | Yelp | https://github.com/Yelp/detect-secrets |

### Rate Limiting

| Algorithm | Use Case | Reference |
|-----------|----------|-----------|
| Token Bucket | Burst-tolerant APIs | Industry Standard |
| Sliding Window | Accurate rate control | Industry Standard |
| Leaky Bucket | Smooth traffic | Industry Standard |

**Response Headers:**
- `X-RateLimit-Limit`: Maximum requests
- `X-RateLimit-Remaining`: Requests left
- `X-RateLimit-Reset`: Reset timestamp
- `Retry-After`: Seconds to wait (on 429)

### PWA

| Standard | Authority | Reference |
|----------|-----------|-----------|
| Web App Manifest | W3C | https://www.w3.org/TR/appmanifest/ |
| Service Workers | W3C | https://www.w3.org/TR/service-workers/ |

**Required Manifest Properties:**
- `name` or `short_name`
- `start_url`
- `display`: standalone or fullscreen
- `icons`: 192×192 and 512×512 PNG

### Authentication & Authorization

| Standard | Version | Authority | Reference |
|----------|---------|-----------|-----------|
| OAuth 2.1 | Draft | IETF | https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1 |
| OAuth Security BCP | RFC 9700 | IETF | https://datatracker.ietf.org/doc/html/rfc9700 |
| OpenID Connect | 1.0 | OpenID Foundation | https://openid.net/connect/ |
| PKCE | RFC 7636 | IETF | https://datatracker.ietf.org/doc/html/rfc7636 |

**OAuth 2.1 Key Requirements:**
- PKCE required for all clients (S256 method)
- Implicit grant (response_type=token) removed
- Resource Owner Password Credentials removed
- Bearer tokens in query strings forbidden
- Refresh tokens: one-time use or sender-constrained
- Redirect URIs: exact string matching only

### Content Security

| Standard | Version | Authority | Reference |
|----------|---------|-----------|-----------|
| Content Security Policy | Level 3 | W3C | https://www.w3.org/TR/CSP3/ |
| Subresource Integrity | SRI | W3C | https://www.w3.org/TR/SRI/ |
| CORS | Fetch Standard | WHATWG | https://fetch.spec.whatwg.org/#http-cors-protocol |

**CSP Strict Policy (Recommended):**
```
default-src 'self';
script-src 'self' 'nonce-{random}' 'strict-dynamic';
style-src 'self' 'nonce-{random}';
img-src 'self' blob: data: https:;
font-src 'self';
object-src 'none';
base-uri 'self';
form-action 'self';
frame-ancestors 'none';
upgrade-insecure-requests;
```

**SRI Example:**
```html
<script src="https://cdn.example.com/lib.js"
  integrity="sha384-oqVuAfXRKap7fdgcCY5uykM6+R9GqQ8K..."
  crossorigin="anonymous"></script>
```

### HTTP Caching

| Standard | Authority | Reference |
|----------|-----------|-----------|
| HTTP Caching | IETF RFC 9111 | https://datatracker.ietf.org/doc/html/rfc9111 |
| Conditional Requests | IETF RFC 9110 | https://httpwg.org/specs/rfc9110.html |

**Cache-Control Patterns:**
- Static assets: `public, max-age=31536000, immutable`
- API responses: `private, no-cache` or `public, max-age=3600, stale-while-revalidate=86400`
- Sensitive data: `no-store`
- HTML pages: `no-cache`

### Observability

| Standard | Authority | Reference |
|----------|-----------|-----------|
| OpenTelemetry | CNCF | https://opentelemetry.io/ |
| OTLP | OpenTelemetry | https://opentelemetry.io/docs/specs/otlp/ |
| Semantic Conventions | OpenTelemetry | https://opentelemetry.io/docs/specs/semconv/ |

**Three Pillars:**
- **Traces**: Request flow across services (spans, trace IDs)
- **Metrics**: Counters, gauges, histograms
- **Logs**: Structured JSON, correlated with traces

### Internationalization

| Standard | Authority | Reference |
|----------|-----------|-----------|
| BCP 47 Language Tags | IETF RFC 5646 | https://datatracker.ietf.org/doc/html/rfc5646 |
| ISO 8601 Date/Time | ISO | https://www.iso.org/iso-8601-date-and-time-format.html |
| CLDR | Unicode | https://cldr.unicode.org/ |

**BCP 47 Examples:**
- `en-US` - English (United States)
- `zh-Hans-CN` - Chinese Simplified (China)
- `pt-BR` - Portuguese (Brazil)

**ISO 8601 Formats:**
- Date: `YYYY-MM-DD` (2024-12-04)
- DateTime: `YYYY-MM-DDThh:mm:ssZ` (2024-12-04T14:30:00Z)
- Duration: `P1Y2M3DT4H5M6S`

### SEO & Structured Data

| Standard | Authority | Reference |
|----------|-----------|-----------|
| Schema.org | Google/Microsoft/Yahoo | https://schema.org/ |
| Open Graph | Facebook | https://ogp.me/ |
| Twitter Cards | Twitter | https://developer.twitter.com/en/docs/twitter-for-websites/cards |

### Testing

| Standard | Authority | Reference |
|----------|-----------|-----------|
| Testing Library | Kent C. Dodds | https://testing-library.com/ |
| Testing Principles | testing-library.com | https://testing-library.com/docs/guiding-principles |

**Query Priority Enforced:**
1. `getByRole` (accessibility tree)
2. `getByLabelText` (form fields)
3. `getByText` (non-interactive)
4. `getByTestId` (last resort)

### TypeScript

| Standard | Version | Authority | Reference |
|----------|---------|-----------|-----------|
| TypeScript | 5.0+ Strict | Microsoft | https://www.typescriptlang.org/ |

**Compiler Options Enforced:**
```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

## Verification Tools

| Domain | Tool | Reference |
|--------|------|-----------|
| Accessibility | axe DevTools | https://www.deque.com/axe/ |
| Accessibility | WAVE | https://wave.webaim.org/ |
| Performance | Lighthouse | https://developer.chrome.com/docs/lighthouse |
| Performance | PageSpeed Insights | https://pagespeed.web.dev/ |
| Security | OWASP ZAP | https://www.zaproxy.org/ |
| Security Headers | securityheaders.com | https://securityheaders.com/ |
| CSP Evaluator | Google CSP Evaluator | https://csp-evaluator.withgoogle.com/ |
| SRI | SRI Hash Generator | https://www.srihash.org/ |
| Contrast | WebAIM Contrast Checker | https://webaim.org/resources/contrastchecker/ |
| SEO | Google Rich Results Test | https://search.google.com/test/rich-results |
| HTML Validation | W3C Validator | https://validator.w3.org/ |
| API Documentation | Swagger Editor | https://editor.swagger.io/ |
| API Documentation | Redocly | https://redocly.com/redocly-cli/ |
| PWA | PWA Builder | https://www.pwabuilder.com/ |
| Manifest | Web Manifest Validator | https://manifest-validator.appspot.com/ |
| OpenTelemetry | Jaeger | https://www.jaegertracing.io/ |
| OpenTelemetry | Grafana | https://grafana.com/ |
| Secret Scanning | Gitleaks | https://github.com/gitleaks/gitleaks |
| Secret Scanning | git-secrets | https://github.com/awslabs/git-secrets |
| ADR Management | Log4brains | https://github.com/thomvaill/log4brains |
| ADR Management | adr-tools | https://github.com/npryce/adr-tools |
| Rate Limiting | Upstash Ratelimit | https://github.com/upstash/ratelimit |

---

```
╔═══════════════════════════════════════════════════════════════╗
║                        WATERFALL v2                           ║
║                 Engineering Excellence Standard               ║
║                                                               ║
║                    Release 1.0.0 (Production)                 ║
╚═══════════════════════════════════════════════════════════════╝

Standards Incorporated (32 Total):
├─ DESIGN SYSTEM
│  └─ Material Design 3 (Google) ← PRIMARY DESIGN FRAMEWORK
│     ├─ Typography: 15 tokens (Display/Headline/Title/Body/Label)
│     ├─ Color: Tonal color roles (Primary/Secondary/Tertiary/Surface)
│     ├─ Shape: Corner radius scale (4px/8px/12px/16px/28px)
│     ├─ Motion: Duration and easing tokens
│     └─ Elevation: Tonal surface elevation
├─ ACCESSIBILITY
│  ├─ WCAG 2.2 AA (W3C)
│  └─ ARIA APG (W3C WAI)
├─ PERFORMANCE
│  └─ Core Web Vitals 2024 (Google)
├─ SECURITY
│  ├─ OWASP Top 10 2021
│  ├─ Content Security Policy Level 3 (W3C)
│  ├─ Subresource Integrity (W3C)
│  └─ Secret Management (git-secrets)
├─ PRIVACY
│  └─ Privacy by Design (GDPR Art. 25)
├─ AUTHENTICATION
│  └─ OAuth 2.1 / OIDC (IETF)
├─ ARCHITECTURE
│  ├─ 12-Factor App 1.0 (Heroku)
│  └─ ADRs - MADR 3.0 (adr.github.io)
├─ DOCUMENTATION
│  └─ Diátaxis Framework
├─ API
│  ├─ OpenAPI 3.1 (OpenAPI Initiative)
│  ├─ RFC 9457 Problem Details (IETF)
│  ├─ RFC 8594 Sunset Header (IETF)
│  └─ Rate Limiting (Token Bucket)
├─ RELIABILITY
│  └─ SLI/SLO/SLA (Google SRE)
├─ OBSERVABILITY
│  └─ OpenTelemetry (CNCF)
├─ INTERNATIONALIZATION
│  ├─ ISO 8601 Date/Time (ISO)
│  └─ BCP 47 Language Tags (IETF)
├─ HTTP
│  ├─ HTTP Caching RFC 9111 (IETF)
│  └─ CORS (WHATWG Fetch)
├─ VERSIONING
│  ├─ Semantic Versioning 2.0.0
│  ├─ Conventional Commits 1.0.0
│  └─ Keep a Changelog 1.1.0
├─ DEPLOYMENT
│  └─ Feature Flags (Martin Fowler)
├─ PWA
│  └─ Web App Manifest (W3C)
├─ SEO
│  └─ Schema.org
├─ TESTING
│  └─ Testing Library Principles
└─ CODE
   └─ TypeScript Strict Mode

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

"The traditional Waterfall methodology failed because it optimized
for predictability over adaptability. WATERFALL v2 succeeds because
it optimizes for quality over speed—with the understanding that
quality ultimately produces speed."

"Don't reinvent the wheel. Stand on the shoulders of giants."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```
