# Doc 5 — Missing Documents Checklist

These documents do NOT exist yet. You must create them before handing the project to Claude Code.

---

## ✅ Already Done

- [x] Doc 1 — Project Specification
- [x] Doc 2 — Tech Stack & Architecture
- [x] Doc 3 — API Endpoints & Data Models
- [x] Doc 4 — Technical Considerations
- [x] Doc 6 — Build Plan & Claude Code Prompts

---

## ❌ Still Missing

---

### Document A — UI/UX Screen Descriptions
**Priority: HIGH — needed before Session 2**

Claude Code will make arbitrary UI decisions without this. Describe what each screen looks like:

**Screens to describe:**

**Screen 1 — Upload Screen**
- What does the empty state look like? (before photo selected)
- Where is the upload button / tap area?
- How are selected photos previewed?
- Where is the Next button?

**Screen 2 — Frame Picker**
- Grid layout? List layout? How many columns?
- How does a selected frame look? (border highlight, checkmark?)
- Is there a frame name shown below each thumbnail?
- Where is the Next button?

**Screen 3 — Canvas Editor**
- How much of the screen does the canvas take up?
- Where are the action buttons? (Done, Reset, Back)
- Any instruction text shown to the user? (e.g. "Drag to reposition")

**Screen 4 — Preview & Submit**
- Full screen preview of the final image?
- Where is the Submit Order button?
- Is there a Back button to go back and re-edit?

**Screen 5 — Order Confirmation**
- How is the order code displayed? (large text, centered?)
- Any next steps shown to the user? (e.g. "Show this to staff")
- Start Over button location

**How to deliver:** Written descriptions, hand-drawn sketches (photographed), or Figma mockups all work.

---

### Document B — Frame Format Specification
**Priority: HIGH — needed before design team starts + before Session 4**

Your design team needs this to create frames correctly. Claude Code also needs it for the canvas editor.

Answer these questions:

1. **Output print size:** What physical size will photos be printed at?
   - Common options: 10×15cm (4×6"), 13×18cm (5×7"), A4, custom
   
2. **Canvas pixel dimensions:** What pixel size should the exported image be?
   - For 10×15cm at 300 DPI → 1181×1772px
   - For 4×6" at 300 DPI → 1200×1800px

3. **Frame file format:** PNG with alpha transparency ✓ (already decided)

4. **Aspect ratio:** Do all frames share the same aspect ratio? (recommended: yes)

5. **Photo zone:** Where does the user's photo appear within the frame?
   - Centered? Offset to one side? Full bleed behind frame?
   - Is the photo zone always rectangular, or can it be irregular shapes?

6. **Frame dimensions:** What pixel dimensions should frame PNG files be?
   - Recommendation: match the canvas export dimensions exactly

---

### Document C — Environment & Deployment Config
**Priority: MEDIUM — needed before Session 1**

Answer these questions so Claude Code sets up the project correctly from day one:

1. **Hosting platform:**
   - [ ] Railway
   - [ ] Render
   - [ ] VPS (specify provider)
   - [ ] Other: ___

2. **Local development setup:**
   - [ ] Plain Python venv + Node (simpler)
   - [ ] Docker Compose (more consistent)

3. **Frontend / backend domains:**
   - [ ] Same domain, nginx routes `/api/` to Django and `/` to React
   - [ ] Separate subdomains (e.g. `api.yourdomain.com` and `app.yourdomain.com`)

4. **Media file storage:**
   - [ ] Local filesystem (simpler, fine for small scale)
   - [ ] AWS S3 or compatible (needed if hosting on stateless platforms like Railway/Render)

---

### Document D — Authentication Plan
**Priority: MEDIUM — needed before Session 1**

1. **Admin dashboard login:**
   - Use Django's built-in `/admin/` login? (recommended: yes)
   - Any additional security needed (2FA, IP whitelist)?

2. **User side:**
   - Fully anonymous — no login required? (recommended: yes, for simplicity)
   - Or require any form of identification (phone number, name)?

3. **Order submission rate limiting:**
   - Any limit on how many orders one user/IP can submit?
   - Needed to prevent spam if the URL is shared publicly via QR code
