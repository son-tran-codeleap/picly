# Doc 4 — Technical Considerations

These are non-obvious implementation details must follow.

---

## 1. High-Resolution Export

- Each frame has explicit `canvas_width` and `canvas_height` fields (pixels) set by the admin
- The Konva Stage is sized to match these dimensions exactly — it already IS the full print resolution
- Export using `stage.toDataURL({ mimeType: 'image/png' })` at pixelRatio: 1 (no upscaling needed)
- Export format: **PNG** (lossless, required for print quality)
- Do NOT export as JPEG for the final print file

---

## 2. Canvas Layer Order (Critical)

The Konva stage must always have exactly this layer order:

```
Layer 1 (bottom): User's uploaded photo — draggable, zoomable
Layer 2 (top):    Frame PNG with transparency — static, locked
```

The frame sits on top. The photo moves underneath it. Never swap these layers.

---

## 3. Mobile Touch Events

The canvas editor must support both:
- **Touch events** (mobile): drag with one finger, pinch-to-zoom with two fingers
- **Mouse events** (desktop): drag with mouse, scroll-to-zoom or handle resize

Use Konva's built-in transformer or implement touch handlers manually. Test on real devices — simulators do not accurately reflect touch behavior on iOS Safari.

---

## 4. Mobile Safari Compatibility

Safari on iOS has specific quirks — handle all of these:

| Issue | Fix |
|-------|-----|
| File input disabling gallery | Use `accept="image/*"` only, do NOT add `capture="camera"` |
| Virtual keyboard pushing layout | Avoid `position: fixed` on elements near bottom of screen |
| Canvas touch events not firing | Ensure `touch-action: none` CSS on the canvas element |
| File download not working | Open blob URL in new tab instead of triggering download link |
| Canvas rendering blurry | Set canvas pixel ratio to `window.devicePixelRatio` |

---

## 5. CORS Configuration

Django must allow requests from the React dev server:
- Whitelist `http://localhost:5173` during development
- Use `django-cors-headers` package
- In production, whitelist the actual frontend domain

---

## 6. File Upload Handling

- Accept `multipart/form-data` on the POST /api/orders/ endpoint
- The final image field name in the form data must be `final_image`
- Store uploaded files in `MEDIA_ROOT/orders/`
- Store frame files in `MEDIA_ROOT/frames/`
- Serve media files via Django in development (`MEDIA_URL = '/media/'`)

---

## 7. Order Code Generation

Auto-generate `order_code` on Order creation using a zero-padded sequence:
- Format: `ORD-00001`, `ORD-00002`, etc.
- Generate in the model's `save()` method or a DRF serializer
- Must be unique — use `get_or_create` pattern or database sequence
