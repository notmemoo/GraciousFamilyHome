# Gracious Adult Family Home Website Redesign

Complete visual rebrand based on business card styling: burgundy/maroon primary, navy blue accents, with silver/white highlights for a clean, professional look.

## Reference Images

````carousel
![Current Website - Sage Green Theme](file:///C:/Users/memom/.gemini/antigravity/brain/89d8fa0f-2db4-4883-9398-c604d3e7bafb/uploaded_media_0_1769192166191.png)
<!-- slide -->
![Business Card - Target Branding](file:///C:/Users/memom/.gemini/antigravity/brain/89d8fa0f-2db4-4883-9398-c604d3e7bafb/uploaded_media_1_1769192166191.png)
````

---

## Color Palette

| Role | Current (Sage) | New (Business Card) |
|------|----------------|---------------------|
| **Primary** | `#7C9A82` | `#7B1E3C` (Deep Burgundy/Maroon) |
| **Primary Dark** | `#5C7A62` | `#5A1530` |
| **Primary Light** | `#A8C4AE` | `#A03050` |
| **Secondary (Accent)** | `#C4907C` | `#1E3A5F` (Navy Blue) |
| **Secondary Dark** | `#A47060` | `#152C4A` |
| **Accent Highlight** | `#D4A84B` | `#C0C0C0` (Silver) with shimmer |
| **Background** | `#FAF7F2` | `#FAFAFA` (Clean White) |

---

## Proposed Changes

### Core Branding

#### [NEW] [logo.svg](file:///c:/Users/memom/Projects/Adult%20Home/images/logo.svg)
Custom SVG logo matching business card design:
- House with caring person icon
- "Gracious Adult Family Home" text
- "Personalized Care Offered With Love" tagline
- Burgundy/navy color scheme

---

### CSS Overhaul

#### [MODIFY] [styles.css](file:///c:/Users/memom/Projects/Adult%20Home/styles.css)

**Color Variables (lines 14-40):**
- Replace sage green palette with burgundy/navy
- Add silver/shimmer accent colors
- Update semantic color mappings

**Typography Updates:**
- Keep Playfair Display + Inter fonts (professional, works well with new palette)
- Update link colors to burgundy

**Button Styles:**
- Primary buttons: Burgundy background with white text
- Secondary buttons: Navy blue
- Outline buttons: Burgundy border
- Add subtle hover animations

**Component Updates:**
- Header: White background with burgundy logo accent
- Hero section: Clean white/light gray background with burgundy headline accents
- Trust badges: Navy icon backgrounds
- Service cards: Subtle burgundy-to-navy gradients on icons
- CTA section: Navy or burgundy background
- Footer: Dark burgundy or navy background

**Metallic/Shimmer Effects:**
- Subtle gradient overlays on accent elements
- CSS `linear-gradient` for silver shimmer on decorative borders
- Keep effects minimal for professionalism

---

### HTML Updates

#### [MODIFY] [index.html](file:///c:/Users/memom/Projects/Adult%20Home/index.html)
- Replace inline SVG logo with new branded version
- Update hero tagline styling
- No structural changes needed

#### [MODIFY] [about.html](file:///c:/Users/memom/Projects/Adult%20Home/about.html)
- Update header logo
- Style updates via CSS

#### [MODIFY] [services.html](file:///c:/Users/memom/Projects/Adult%20Home/services.html)
- Update header logo
- Style updates via CSS

#### [MODIFY] [activities.html](file:///c:/Users/memom/Projects/Adult%20Home/activities.html)
- Update header logo
- Style updates via CSS

#### [MODIFY] [gallery.html](file:///c:/Users/memom/Projects/Adult%20Home/gallery.html)
- Update header logo
- Style updates via CSS

#### [MODIFY] [contact.html](file:///c:/Users/memom/Projects/Adult%20Home/contact.html)
- Update header logo
- Style updates via CSS

---

## Design Philosophy

> [!NOTE]
> **Clean & Modern Approach**
> Following your guidance, I'll keep the layout minimal and professional while applying the bold burgundy/navy color scheme. Decorative flourishes will be subtle (accent lines, smooth gradients) rather than the ornate ribbons from the business card.

**Key Principles:**
1. **Bold but Elegant** - Burgundy creates immediate visual impact
2. **High Contrast** - Navy + white ensures readability
3. **Professional Trust** - Medical/care industry appropriate
4. **Subtle Polish** - Silver accents add premium feel without being flashy
5. **Mobile-First** - All changes will maintain responsive design

---

## Verification Plan

### Visual Testing
1. **Preview in browser**: Run local server and check all 6 pages
   ```bash
   cd "c:\Users\memom\Projects\Adult Home"
   npx serve .
   ```
2. **Check color consistency** across header, buttons, cards, footer
3. **Verify mobile responsiveness** at 768px and 480px breakpoints

### Manual Review (User)
- Review each page for brand alignment with business card
- Confirm color scheme feels professional and alluring
- Verify logo matches expectations

---

## Summary

| Item | Count |
|------|-------|
| New files | 1 (logo.svg) |
| Modified files | 7 (styles.css + 6 HTML pages) |
| Estimated time | ~45 minutes |

The redesign will give you a **bold, professional website** that matches your business card branding while maintaining a clean, modern aesthetic suitable for the healthcare industry.
