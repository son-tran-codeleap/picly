# Build Plan — SnapFrame (picly)

---

## Overview

| Item | Detail |
|------|--------|
| Phases | 7 phases, delivered sequentially |
| Approach | Complete and verify each phase on a real device before moving on |
| Platforms | Mobile web — optimised for iPhone and Android |

---

## Development Principles

- **One phase at a time.** Each phase has a clear scope and is fully finished before the next begins.
- **Always test on a real phone.** Every phase is verified on a physical device before sign-off.
- **Mobile-first.** All screens are designed for phone use. Desktop is supported but not the priority.

---

## Phase 1 — Backend & Admin Panel

**Goal:** The server is running, the admin panel is accessible, and the API is ready for the front end to connect to.

### Server setup
- [ ] Set up the project structure with separate backend and frontend folders
- [ ] Connect the app to a database
- [ ] Set up file storage so uploaded images are saved and accessible

### Data setup
- [ ] Create the **Frame** record type with: name, image, slot layout, canvas dimensions, display order, and active/inactive toggle
- [ ] Create the **Order** record type with: auto-generated order code (e.g. ORD-00001), submitted image, status (New / Printing / Done), and submission date

### API (the bridge between app and server)
- [ ] Endpoint to fetch the list of active frames (used by the frame picker screen)
- [ ] Endpoint to submit a completed order image (used by the submit button)

### Admin panel
- [ ] Frame management: upload frames, set names, define slot positions, set display order, activate or deactivate
- [ ] Order management: view incoming orders, preview submitted images, download files for printing, update order status
- [ ] Order list shows: order code, status, image thumbnail, submission date
- [ ] One-click image download per order

### Phase 1 sign-off
- [ ] Admin panel is accessible and secure
- [ ] A test frame can be uploaded and appears in the frame list
- [ ] The frame list API returns correct data including slot layout and canvas size

---

## Phase 2 — App Shell + Photo Upload Screen

**Goal:** The web app loads on a phone and a user can select photos from their gallery.

### App shell
- [ ] Multi-step flow controller managing state across all 5 screens
- [ ] Shared state: uploaded photos, selected frame, slot assignments, composed image, order code

### Upload screen (Step 1)
- [ ] Large tap area prompting the user to select photos — opens the phone's photo gallery
- [ ] Works correctly on iPhone (Safari) and Android (Chrome) — does not force the camera, allows gallery selection
- [ ] Selected photos appear as a scrollable row of thumbnails
- [ ] Warning shown if a photo is too large (over 10 MB)
- [ ] "Next" button appears once at least one photo is selected

### Phase 2 sign-off
- [ ] App loads correctly on a real phone
- [ ] Tapping the upload area opens the gallery
- [ ] Selected photos are previewed and the Next button works

---

## Phase 3 — Frame Picker Screen

**Goal:** User can browse and pick a frame from the available designs.

### Frame picker (Step 2)
- [ ] Loads the list of frames from the server when the screen opens
- [ ] Shows a loading indicator while frames are being fetched
- [ ] Displays frames in a 2-column grid, each showing the frame image and its name
- [ ] Tapping a frame selects it — highlighted with a visible border and checkmark
- [ ] Only one frame can be selected at a time
- [ ] Shows a friendly message if no frames are available yet
- [ ] "Next" button appears once a frame is selected and carries the selection to the next step

### Phase 3 sign-off
- [ ] All active frames from the admin appear in the grid
- [ ] Selection is visually clear
- [ ] The selected frame (including its slot layout and canvas size) is correctly passed to the next step

---

## Phase 4 — Canvas Editor (Photo Placement)

**Goal:** User can assign their photos to each slot in the frame and adjust positioning.

### Canvas editor (Step 3)
- [ ] The frame is displayed on screen with each slot shown as a placeable area
- [ ] The canvas is scaled to fit the phone screen while preserving the frame's proportions
- [ ] Touch scrolling is disabled on the canvas so touch gestures work correctly
- [ ] Progress indicator shows how many slots have been filled (e.g. "2 of 3 slots filled")

### Slot assignment
- [ ] Tapping an empty slot opens the photo picker for that slot
- [ ] Each slot can hold a different photo from the uploaded set
- [ ] Tapping a filled slot selects it for adjustment

### Photo adjustment (per slot, independently)
- [ ] Drag with one finger to reposition the photo within the slot
- [ ] Pinch with two fingers to resize the photo within the slot
- [ ] Photo starts centred and sized to fill the slot
- [ ] Adjusting one slot does not affect any other slot

### Layer order (visual structure — must not change)
- [ ] Bottom layer: user's photos, each clipped to their slot shape
- [ ] Top layer: the frame image, always on top and not interactive

### Compose and export
- [ ] "Done" button is only active when every slot has a photo assigned
- [ ] Tapping Done produces a full-resolution composed image and advances to the preview screen

### Phase 4 sign-off
- [ ] Each slot can be independently filled and adjusted on a real phone
- [ ] Drag and pinch work correctly within each slot
- [ ] The frame always appears on top of the photos
- [ ] The Done button only becomes active when all slots are filled
- [ ] Tapping Done produces a correct composed image and moves to the next step

---

## Phase 5 — Preview, Submit & Order Confirmation

**Goal:** The full user flow is complete — the order reaches the admin with the correct image and a unique order code.

### Preview screen (Step 4)
- [ ] Displays the final composed image full-screen for the user to review
- [ ] "Edit" button to go back and make adjustments
- [ ] "Submit Order" button fixed at the bottom
- [ ] While submitting: button is disabled and a loading indicator is shown (prevents accidental double-submission)
- [ ] On success: navigates to the confirmation screen
- [ ] On failure: shows a clear error message with an option to try again

### Confirmation screen (Step 5)
- [ ] Success icon displayed at the top
- [ ] Heading: "Order Submitted!"
- [ ] Order code displayed prominently (e.g. ORD-00042)
- [ ] Instruction: "Show this number to our staff"
- [ ] "Start Over" button resets the app to the beginning

### Phase 5 sign-off
- [ ] Full flow works on a real phone from photo upload to order confirmation
- [ ] Order appears in the admin panel with the correct composed image
- [ ] Order code on screen matches the record in admin

---

## Phase 6 — Admin Refinements & Full Device Testing

**Goal:** The admin panel is fully ready for daily print operations, tested on real iPhone and Android devices.

### Admin refinements
- [ ] Order list shows a thumbnail of the submitted image inline
- [ ] One-click download link for each order's image file
- [ ] Orders filterable by status (New / Printing / Done)
- [ ] Orders browsable by date
- [ ] Status can be updated directly from the order list without opening each order
- [ ] Frame list shows how many slots each frame has
- [ ] A test frame can be seeded into the system for QA purposes

### Full device testing
- [ ] iPhone Safari — complete user flow confirmed working
- [ ] Android Chrome — complete user flow confirmed working
- [ ] Admin order list loads with thumbnails visible
- [ ] Order status updates correctly from admin
- [ ] Image file downloads successfully from admin

---

## Phase 7 — Polish & Edge Cases

**Goal:** The app feels complete, handles unexpected situations gracefully, and is ready for real users.

### Loading & errors
- [ ] Loading indicators on all actions that contact the server
- [ ] Clear error message if the server is unreachable
- [ ] Friendly empty state on the frame picker if no frames are available

### Performance
- [ ] Frame images load progressively — page does not feel slow on mobile connections

### Robustness
- [ ] Submit button cannot be tapped twice — no duplicate orders
- [ ] Large photo warning shown before the user reaches the editing step
- [ ] Network loss during submission shows an error rather than a silent failure

### Final sign-off checklist
- [ ] All 5 steps work end-to-end on iPhone Safari
- [ ] All 5 steps work end-to-end on Android Chrome
- [ ] Admin can receive, preview, download, and manage orders
- [ ] No errors appear during normal use
