# Pre-flight Checklist — SnapFrame (picly)

**Date:** 2026-05-29
**Purpose:** Confirm all decisions needed before coding begins. Covers infrastructure, auth, frame format, and outstanding client items.

---

## 1. Confirmed Decisions

### Infrastructure & Deployment
| Area | Decision |
|------|----------|
| Hosting | AWS EC2 |
| Container build & registry | Docker Compose + ECR |
| Database | PostgreSQL |
| Media storage | Local EC2 filesystem (no S3) |
| Domain routing | Single domain — nginx routes `/api/` → Django, `/` → React |
| Local dev | Docker Compose runs PostgreSQL only; Django and React run on host directly |

### Application
| Area | Decision |
|------|----------|
| Admin authentication | Django built-in `/admin/` login (no 2FA required) |
| Slot shapes supported | `rect` and `circle` |
| Print size model | Custom per frame — Frame model stores `canvas_width` and `canvas_height` (integer, pixels) |
| Canvas sizing | Frontend reads `canvas_width` / `canvas_height` from frame API response; Konva Stage matches exactly |
| Export | `stage.toDataURL({ mimeType: 'image/png' })` at pixelRatio: 1 — canvas is already full print resolution |

---

## 2. Pending — Needs Client Confirmation

### User-Side Authentication
**Status:** ⚠️ Blocked — must confirm with client before Session 1

Options under consideration:
- **Fully anonymous** — anyone with the link/QR code can submit (recommended for simplicity)
- **Name or phone required** — stored with the order, helps staff identify the customer

**Impact on backend:**
- Anonymous → Order model needs no user fields
- Name/phone → Order model needs `customer_name` or `customer_phone` field; UploadStep or ConfirmationStep gains an input form

**Rate limiting:** Decision deferred until auth approach is confirmed. If anonymous, consider IP-based submission throttling to prevent QR code abuse.

---

## 3. Still Needed Before Coding

### Document A — UI/UX Screen Descriptions
**Status:** ❌ Missing — blocks Session 2
**Owner:** You (or design team)

The Build Plan session prompts contain rough descriptions. These need to be formalised into a signed-off spec for each of the 5 screens so Claude Code does not make arbitrary UI decisions.

Screens to describe:
1. Upload Screen (empty state, tap area, photo previews, Next button)
2. Frame Picker (grid layout, selection state, Next button)
3. Canvas Editor (canvas area, instruction text, Done/Back buttons)
4. Preview & Submit (full-screen preview, Submit button, Back button)
5. Order Confirmation (order code display, Show to staff message, Start Over button)

---

## 4. Frame Model Change — canvas_width & canvas_height

The original spec had no explicit canvas dimensions on the Frame model. This has been updated.

**New Frame model fields:**
```
canvas_width   IntegerField — pixel width of the print canvas (e.g. 1200)
canvas_height  IntegerField — pixel height of the print canvas (e.g. 1800)
```

**Frame API response now includes:**
```json
{
  "id": 1,
  "name": "Portrait 10x15",
  "image": "/media/frames/portrait.png",
  "display_order": 1,
  "canvas_width": 1200,
  "canvas_height": 1800,
  "slots": [...]
}
```

**Frontend consequence:** Konva Stage `width` and `height` are set from the selected frame object, not hardcoded. The frame PNG is scaled to fill the stage exactly.

**Export consequence:** pixelRatio: 1 is correct — the stage is already sized to the full print resolution. No ×4 scaling needed.

---

## 5. What Unblocks Each Session

| Session | Blocker |
|---------|---------|
| Session 1 — Django backend | ⚠️ Confirm user-side auth with client first |
| Session 2 — React + Upload | ❌ Write Document A (UI/UX descriptions) |
| Session 3 — Frame Picker | Unblocked once Session 1 + 2 are done |
| Session 4 — Canvas Editor | Unblocked once Frame model is built (canvas_width/height available) |
| Session 5 — Submit + Confirmation | Unblocked once auth decision is confirmed (order model shape) |
| Sessions 6–7 — Polish | Unblocked after Session 5 |
