# Doc 3 — API Endpoints & Data Models

---

## 1. API Endpoints (Django REST Framework)

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/frames/` | Public | List all active frames |
| POST | `/api/orders/` | Public | Submit a new order with final image |
| GET | `/api/orders/` | Admin only | List all orders |
| GET | `/api/orders/:id/` | Admin only | Get single order detail |
| PATCH | `/api/orders/:id/` | Admin only | Update order status |

---

## 2. Data Models

### Frame
```
id             - integer, primary key
name           - string
image          - file field (PNG with transparency, upload_to='frames/')
slots          - JSONField — array of slot objects (see Slot Format below)
canvas_width   - integer (pixels — print canvas width, e.g. 1200)
canvas_height  - integer (pixels — print canvas height, e.g. 1800)
display_order  - integer (default: 0)
is_active      - boolean (default: True)
created_at     - datetime
```

### Slot Format (inside Frame.slots JSONField)
```json
[
  { "id": 1, "shape": "rect",   "x": 50,  "y": 50,  "width": 400, "height": 400 },
  { "id": 2, "shape": "circle", "cx": 700, "cy": 250, "radius": 200 },
  { "id": 3, "shape": "rect",   "x": 50,  "y": 500, "width": 850, "height": 300 }
]
```

- `shape`: `"rect"` or `"circle"` only
- **rect** fields: `x`, `y`, `width`, `height` — pixels, relative to frame canvas size
- **circle** fields: `cx`, `cy`, `radius` — pixels, relative to frame canvas size

### Order
```
id            - integer, primary key
order_code    - string, unique (auto-generated, e.g. "ORD-00042")
final_image   - file field (exported high-res PNG)
status        - choice field: new / printing / done (default: new)
created_at    - datetime
```

---

## 3. API Request / Response Examples

### GET /api/frames/
Response:
```json
[
  {
    "id": 1,
    "name": "Collage 3-Photo",
    "image": "/media/frames/collage3.png",
    "display_order": 1,
    "canvas_width": 1200,
    "canvas_height": 1800,
    "slots": [
      { "id": 1, "shape": "rect", "x": 50, "y": 50, "width": 400, "height": 400 },
      { "id": 2, "shape": "circle", "cx": 700, "cy": 250, "radius": 200 }
    ]
  }
]
```

### POST /api/orders/
Request: `multipart/form-data`
```
final_image: <PNG file blob>
```

Response:
```json
{
  "id": 42,
  "order_code": "ORD-00042",
  "status": "new",
  "created_at": "2026-05-28T10:30:00Z"
}
```

### PATCH /api/orders/:id/
Request:
```json
{ "status": "printing" }
```

---

## 4. Django Admin Configuration

### Order Admin
- `list_display`: order_code, status, image thumbnail, created_at
- `list_filter`: status
- `readonly_fields`: order_code, created_at, image preview (inline)
- Add direct download link for final_image

### Frame Admin
- `list_display`: name, image thumbnail, slot_count, display_order, is_active
- `list_editable`: display_order, is_active
- `slots` field: JSONField with a textarea in admin (designer pastes JSON)
- Drag-and-drop or numeric ordering for display_order
