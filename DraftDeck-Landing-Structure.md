# DraftDeck Landing Page — Structured Layout

## Page Hierarchy

```
┌─────────────────────────────────────┐
│  NAVIGATION                         │
│  Logo | Features | How it works     │
│                    [Get early access]│
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│  1. HERO SECTION                    │
│  Badge + Headline + Subheadline     │
│  [CTA: Upload your sketch]         │
│  Visual: Sketch → Slides           │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│  2. PROBLEM SECTION                 │
│  3 Pain Point Cards                │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│  3. HOW IT WORKS                    │
│  3 Step Cards (connected by line)  │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│  4. FEATURES SECTION               │
│  2x2 Feature Grid                 │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│  5. PRODUCT PREVIEW                │
│  3 Screen Mockups                  │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│  6. BENEFITS (accent background)    │
│  3 Benefit Cards                   │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│  7. CTA SECTION                    │
│  Headline + Subtext + [CTA]        │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│  FOOTER                            │
└─────────────────────────────────────┘
```

---

## Component Breakdown

### 1. Navigation Bar
```html
<nav>
  <logo> DraftDeck </logo>
  <links> Features | How it works </links>
  <cta> Get early access </cta>
</nav>
```
- Fixed position with blur backdrop
- Logo + nav links + CTA button

---

### 2. Hero Section
```html
<section.hero>
  <badge> AI-powered presentation creation </badge>

  <h1>
    Turn rough ideas into presentation-ready slides
  </h1>

  <p>
    Sketch your ideas on paper or iPad, upload,
    and get professional slides in minutes.
    No more manual redrawing.
  </p>

  <cta> Upload your sketch </cta>

  <visual>
    [Rough Sketch Card] → [Arrow] → [Structured Slides Card]
  </visual>
</section>
```

**Headline:** "Turn rough ideas into presentation-ready slides"
**Subheadline:** "Sketch your ideas on paper or iPad, upload, and get professional slides in minutes. No more manual redrawing."
**Primary CTA:** "Upload your sketch"
**Visual:** Sketch → Arrow → Slides transformation

---

### 3. Problem Section
```html
<section.problem>
  <label> The Problem </label>
  <h2> Why creative work gets stuck </h2>
  <p> The gap between thinking and presenting...

  <grid>
    <card>
      <icon> Messy Face </icon>
      <h3> Messy ideas </h3>
      <p> Ideas start rough and scattered... </p>
    </card>

    <card>
      <icon> Clock </icon>
      <h3> Time-consuming formatting </h3>
      <p> Formatting takes longer than thinking... </p>
    </card>

    <card>
      <icon> Broken Circle </icon>
      <h3> Broken workflow </h3>
      <p> Creative flow gets interrupted... </p>
    </card>
  </grid>
</section>
```

**Section Label:** "The Problem"
**Title:** "Why creative work gets stuck"
**Pain Points:**
1. Messy ideas — Ideas start rough and scattered. Turning them into structured content requires reorganizing everything from scratch.
2. Time-consuming formatting — Formatting takes longer than the actual thinking. Hours spent on PowerPoint instead of refining the idea itself.
3. Broken workflow — Creative flow gets interrupted. By the time slides are done, the original energy and thinking is lost.

---

### 4. How It Works
```html
<section.how-it-works>
  <label> How It Works </label>
  <h2> Three steps to structured slides </h2>
  <p> No learning curve. Just upload and get results.

  <steps-grid>
    <step>
      <number> 1 </number>
      <h3> Upload or capture </h3>
      <p> Take a photo of your sketch or upload... </p>
    </step>

    <step>
      <number> 2 </number>
      <h3> AI understands </h3>
      <p> Our AI reads your handwriting... </p>
    </step>

    <step>
      <number> 3 </number>
      <h3> Get structured slides </h3>
      <p> Instantly receive clean, professional slides... </p>
    </step>
  </steps-grid>
</section>
```

**Steps:**
1. Upload or capture — Take a photo of your sketch or upload an image. Works from desktop or mobile.
2. AI understands — Our AI reads your handwriting, recognizes shapes, and understands the structure of your content.
3. Get structured slides — Instantly receive clean, professional slides ready to present or export.

---

### 5. Features Section
```html
<section.features>
  <label> Key Features </label>
  <h2> Built for real creative workflow </h2>

  <grid>
    <feature-card>
      <icon> Camera </icon>
      <h3> Instant Sketch Capture </h3>
      <p> Capture sketches directly from your mobile...
    </feature-card>

    <feature-card>
      <icon> Lightbulb </icon>
      <h3> AI-Powered Structuring </h3>
      <p> Recognizes handwriting, detects shapes...
    </feature-card>

    <feature-card>
      <icon> Layout </icon>
      <h3> Auto Slide Generation </h3>
      <p> Automatically creates structured slides...
    </feature-card>

    <feature-card>
      <icon> Pencil </icon>
      <h3> Easy Editing </h3>
      <p> Refine text, adjust layouts...
    </feature-card>
  </grid>
</section>
```

**Features:**
1. Instant Sketch Capture — Capture sketches directly from your mobile device camera or upload from gallery. Works anywhere.
2. AI-Powered Structuring — Recognizes handwriting, detects shapes and diagrams, understands content hierarchy. Extract what's important.
3. Auto Slide Generation — Automatically creates structured slides from your content. Headings, bullets, and layouts applied instantly.
4. Easy Editing — Refine text, adjust layouts, and customize styling before exporting. Simple editor, no learning curve.

---

### 6. Product Preview Section
```html
<section.preview>
  <label> Product Preview </label>
  <h2> See it in action </h2>

  <screens>
    <screen.mock>
      <window-header> [dots] </window-header>
      <content> Upload icon + text </content>
      <label> Upload </label>
    </screen.mock>

    <screen.mock>
      <window-header> [dots] </window-header>
      <content> Spinner + processing text </content>
      <label> Processing </label>
    </screen.mock>

    <screen.mock>
      <window-header> [dots] </window-header>
      <content> Grid of 4 slide cards </content>
      <label> Generated Slides </label>
    </screen.mock>
  </screens>
</section>
```

**Screens:**
1. Upload Screen — Drag-and-drop zone with upload icon
2. Processing State — Loading spinner with "AI is analyzing..." text
3. Generated Slides — Grid of 4 slide preview cards

---

### 7. Benefits Section
```html
<section.benefits>
  <label> Why DraftDeck </label>
  <h2> Built around your creative flow </h2>
  <p> Everything designed to keep your ideas moving forward.

  <grid>
    <benefit-card>
      <h3> Saves hours </h3>
      <p> No more manual redrawing...
    </benefit-card>

    <benefit-card>
      <h3> Keeps flow intact </h3>
      <p> Your creative energy stays...
    </benefit-card>

    <benefit-card>
      <h3> Zero effort formatting </h3>
      <p> Professional results without...
    </benefit-card>
  </grid>
</section>
```

**Benefits:**
1. Saves hours — No more manual redrawing. Convert rough sketches to polished slides in minutes, not hours.
2. Keeps flow intact — Your creative energy stays in the idea. Go from sketch to slide without breaking your thinking.
3. Zero effort formatting — Professional results without the tedious formatting work. Focus on what matters — your ideas.

---

### 8. Final CTA Section
```html
<section.cta>
  <box>
    <h2> Turn your ideas into presentations instantly </h2>
    <p> Join designers, students, and founders who skip
         the formatting and get to presenting faster.
    <cta> Upload your first sketch </cta>
  </box>
</section>
```

**Headline:** "Turn your ideas into presentations instantly"
**Subtext:** "Join designers, students, and founders who skip the formatting and get to presenting faster."
**CTA:** "Upload your first sketch"

---

## Design Tokens

```css
/* Colors */
--bg-primary: #ffffff
--bg-secondary: #f8f9fb
--bg-tertiary: #f1f3f7
--text-primary: #111827
--text-secondary: #4b5563
--accent: #6366f1 (indigo)
--accent-hover: #4f46e5

/* Spacing */
--radius-sm: 8px
--radius-md: 12px
--radius-lg: 16px
--radius-xl: 24px

/* Shadows */
--shadow-sm: 0 1px 2px rgba(0,0,0,0.05)
--shadow-md: 0 4px 6px rgba(0,0,0,0.07)
--shadow-lg: 0 10px 15px rgba(0,0,0,0.08)

/* Typography */
--font: Inter, system-ui, sans-serif
--h1: 56px / 800 weight
--h2: 36px / 700 weight
--h3: 17-18px / 600 weight
--body: 14-18px / 400-500 weight
```

---

## Tailwind-Style Classes (Reference)

```html
<!-- Hero -->
<div class="max-w-5xl mx-auto px-6 py-24 text-center">
  <div class="inline-flex items-center gap-2 bg-indigo-50 text-indigo-600 px-4 py-2 rounded-full text-sm font-medium">
    AI-powered presentation creation
  </div>
  <h1 class="text-5xl font-extrabold tracking-tight mt-6 mb-5">
    Turn rough ideas into <span class="text-indigo-600">presentation-ready</span> slides
  </h1>
  <p class="text-xl text-gray-500 max-w-xl mx-auto mb-10">
    Sketch your ideas on paper or iPad, upload, and get professional slides in minutes.
  </p>
  <button class="inline-flex items-center gap-2 bg-indigo-600 text-white px-6 py-3 rounded-xl font-semibold">
    Upload your sketch
  </button>
</div>

<!-- Problem Cards -->
<div class="grid grid-cols-1 md:grid-cols-3 gap-6">
  <div class="bg-white p-7 rounded-2xl border border-gray-200 shadow-sm">
    <div class="w-12 h-12 bg-indigo-50 rounded-xl flex items-center justify-center mb-4">
      <!-- icon -->
    </div>
    <h3 class="text-lg font-semibold mb-2">Messy ideas</h3>
    <p class="text-gray-500">Ideas start rough and scattered...</p>
  </div>
</div>

<!-- Steps with connecting line -->
<div class="grid grid-cols-3 gap-8 relative">
  <div class="text-center relative z-10">
    <div class="w-11 h-11 bg-indigo-600 text-white rounded-full flex items-center justify-center mx-auto mb-5 font-bold">
      1
    </div>
    <h3>Upload or capture</h3>
    <p class="text-gray-500 mt-2">Take a photo of your sketch...</p>
  </div>
</div>
```

---

## UX Principles Applied

| Principle | Implementation |
|-----------|----------------|
| **Reduce cognitive load** | One action per section, clear hierarchy |
| **Primary action obvious** | Large CTA buttons, high contrast |
| **Guide step-by-step** | Numbered steps, linear flow |
| **Avoid clutter** | Generous whitespace, minimal decorative elements |
| **Clarity > creativity** | Clean typography, card-based layout |

---

## Files Created

1. [draftdeck-landing.html](draftdeck-landing.html) — Full production-ready HTML page
2. [DraftDeck-Product-Brief.md](DraftDeck-Product-Brief.md) — Product brief & case study
3. [SketchToDeck-Product-Brief.md](SketchToDeck-Product-Brief.md) — Renamed version with microeconomics
4. [DraftDeck-Landing-Structure.md](DraftDeck-Landing-Structure.md) — This structured breakdown
