# DraftDeck — Product Brief & Case Study

---

## 1. Introduction

### What is DraftDeck?

**DraftDeck** — *Capture ideas instantly from anywhere*

**DraftDeck** is a web-based tool that converts rough sketches, doodles, and hand-drawn notes into structured, professional presentation slides.

Users draw their ideas on paper or an iPad, upload a photo, and DraftDeck transforms the rough content into clean, structured slides — ready for presentation.

---

## 2. Problem Statement

People often think and ideate visually using sketches, notes, or rough structures, but converting these ideas into structured presentations requires **repetitive manual effort**. This **breaks their flow**, **delays execution**, and creates **friction between thinking and presenting**.

---

## 3. Target Users

- **Designers** — Need to present concepts quickly
- **Students** — Class projects, pitch competitions
- **Founders** — Pitch to investors, internal teams

---

## 4. Pain Points

1. **Repetitive manual effort** — Same work drawn twice (rough + clean)
2. **Flow is broken** — Creative energy lost during recreation
3. **Execution delayed** — Formatting takes longer than thinking
4. **Friction between thinking and presenting** — Gap between idea and output

---

## 5. Solution

**Sketch → Structured Slides**

1. User uploads a rough sketch (photo of paper or iPad drawing)
2. AI reads and understands the content
3. System structures it into headings, bullet points, and slide layouts
4. Clean slides are generated — ready to present or export

---

## 6. User Flow

```
Upload Sketch (Desktop)
      OR
Capture via Mobile
      ↓
System Processes Image
      ↓
Ask User Intent → [Pitch Deck | Notes | Report]
      ↓
Generate Structured Slides
      ↓
Preview + Edit
      ↓
Export / Download
```

**UX Thinking:** Many users think and sketch ideas away from their desks. Enabling mobile capture reduces friction and allows users to convert ideas into presentations instantly without waiting to transfer files.

---

## 7. Key Features

### 1. Instant Capture Mode *(CORE FEATURE)*
Users can capture their handwritten notes or sketches directly from their mobile device and instantly convert them into structured presentation slides.

- Camera button for instant capture
- Upload from gallery option
- Real-world usage without needing a laptop

### 2. Sketch Upload
- User uploads a doodle or image of a rough sketch
- Supports drag-and-drop from desktop
- Accepts PNG, JPG formats

### 3. AI Structuring
- System reads and interprets rough content
- Converts into:
  - Headings
  - Bullet points
  - Shape alignments
  - Clean lines

### 4. Slide Generation
- Auto-creates structured slides from parsed content
- Multiple layout templates available
- Outputs professional, clean visuals

### 5. Editable Output
- User can refine text, layout, and styling
- Simple editor before final export
- Download as PowerPoint or image

---

## 8. Key Screens

### Screen 1: Landing / Upload
- Clean hero section
- Tagline: "Capture ideas instantly from anywhere"
- Single CTA: "Upload your sketch"
- Drag-and-drop or file picker
- Mobile: Camera button prominent
- Minimal copy explaining value

### Screen 2: Mobile Upload / Capture
- Simple mobile-optimized screen
- Camera button for instant capture
- "Upload from gallery" option
- Preview captured image
- Confirm / Retake options

*This screen shows real-world thinking — users can sketch on paper, capture instantly, convert without needing a laptop.*

### Screen 3: Upload Preview
- Shows uploaded image
- Confirms successful upload
- Button to proceed to next step

### Screen 4: Intent Selection
- Simple prompt: "What will you use this for?"
- Three clear options as cards:
  - Pitch Deck
  - Notes
  - Report
- One-tap selection

### Screen 5: Generated Slides Preview
- Shows 3–4 generated slides in grid
- Each slide is a preview card
- "Edit" or "Regenerate" options

### Screen 6: Edit Screen
- Simple editor interface
- Editable text fields per slide
- Clean formatting tools
- Export button

---

## 9. Design Principles

| Principle | How It Applies |
|-----------|----------------|
| **Reduce cognitive load** | One action per screen |
| **Guide step-by-step** | Linear flow, no overwhelming options |
| **Don't show everything at once** | Progressive disclosure |
| **Clarity > creativity** | Clean, functional, not flashy |
| **Not Dribbble-style** | Not aesthetic-over substance |

**Reference brands:** Notion, Google, Linear — minimal, functional, fast

---

## 10. Before vs After

### Before:
```
Sketch → Manual redraw → Formatting → Final slides
(Time-consuming, loses creative energy)
```

### After:
```
Sketch → Upload → AI processes → Professional slides
(Instant, preserves original thinking)
```

---

## 11. Impact

- **Saves time** — No manual redrawing
- **Maintains creative flow** — Idea stays fresh
- **Reduces effort** — One upload, instant structure

---

## 12. MVP Scope (Tonight's Target)

- [x] 6 screens designed
- [x] Clean case study
- [x] Clear problem → solution flow
- [x] Instant Capture Mode as CORE feature
- [ ] No fake data
- [ ] No fake metrics
- [ ] No overdesign
- [ ] No extra features

---

## 13. Tech Stack (MVP)

| Layer | Option |
|-------|--------|
| Frontend | React / Next.js or no-code (Bubble) |
| Image Processing | Azure Computer Vision / Google Vision API |
| Slide Generation | PptxGenJS (PowerPoint export) |
| Hosting | Vercel, Netlify |

---

## 14. Next Steps

1. **Design screens** in Figma (reference Linear/Notion style)
2. **Build prototype** — Landing → Upload → Preview flow
3. **Integrate AI** — Connect vision API for sketch reading
4. **Add export** — PowerPoint generation
5. **Test with users** — Get feedback, iterate

---

*Last updated: 2026-04-26*
