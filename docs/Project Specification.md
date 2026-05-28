# Doc 1 — Project Specification
# Web-based Photo Print Customization System

---

## 1. System Objective

Build a responsive web application that allows users to:

- Upload photos from their mobile phones
- Select pre-designed frames/templates
- Place photos into the chosen frame
- Preview the final result
- Submit the completed file to an admin for printing

The system must be optimized for mobile web, with fast and simple interactions.

---

## 2. User Flow

1. User accesses the website via a link or QR code
2. User uploads one or more photos from their phone
3. User selects a frame/template from the available library
4. User drags, zooms, and repositions their photo within the frame using touch gestures
5. User previews the final composed result in real time
6. User taps **"Submit"**
7. The final high-resolution file is sent to the backend and appears in the admin dashboard for printing

---

## 3. User-Facing Features

### 3.1 Photo Upload
- Support uploading multiple photos
- Compatible with both iPhone (Safari) and Android (Chrome)
- Use `<input type="file" accept="image/*">` optimized for mobile
- Show upload progress feedback

### 3.2 Frames & Templates
- Display a gallery of pre-designed frames (PNG files with transparent cutout areas, provided by the design team)
- Support multiple layouts and template styles
- Allow the user to:
  - Drag to reposition their photo inside the frame
  - Pinch-to-zoom to resize the photo
  - Real-time canvas preview as they adjust
- Frame PNG is always rendered as the top layer; user photo sits beneath it

### 3.3 Submission
- On submit, export the canvas as a high-resolution flat image (minimum 300 DPI equivalent)
- Upload the exported file to the backend
- Auto-generate a unique order ID / sequence number
- Show a confirmation screen with the order ID

---

## 4. Admin Dashboard

### 4.1 Order Management
- View list of incoming orders (sorted by newest first)
- Preview the submitted final image
- Download the file for printing
- Update order status:
  - `New` (default on submission)
  - `Printing`
  - `Done`

### 4.2 Frame Management
- Upload new frame PNG files
- Set display name and display order for each frame
- Toggle visibility (hide/show) of frames
- Delete frames
