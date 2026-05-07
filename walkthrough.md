# Gifthub Platform Migration Walkthrough

The Birthday Gift Reveal application has been successfully transformed into **Gifthub**, a multi-tenant platform where users can sign up, create personalized experiences, and share them via unique links.

## 🎨 Warm Redesign
The platform pages (landing, login, signup, dashboard, and editor) have been completely redesigned with a warm, premium color palette:
- **Backgrounds:** Warm cream (`#FFF8F0`) with subtle gold and rose radial gradients.
- **Typography:** Fraunces for expressive headings and Plus Jakarta Sans for clean body text.
- **Accents:** Gold gradients, soft rose backgrounds for badges, and interactive pill-buttons.

## 🔐 Authentication System
- **`flask-bcrypt`** is now integrated to securely hash user passwords.
- **Login/Signup** pages feature the new warm aesthetic with a subtle, oversized 🎂 emoji watermark background.
- New users are instantly provisioned with an initial "My First Gift Experience".
- Flask sessions handle user persistence, and the `@login_required` decorator secures the API and dashboard routes.

## 📊 User Dashboard
- **Grid Layout:** Displays active experiences as cards showing the `share_code`, total gifts, and the number of gifts opened by the celebrant.
- **Empty State:** Shows a warm decorative SVG if no experiences exist.
- **Floating Action Button (FAB):** Added for mobile users to quickly create a new experience.

## ✏️ Experience Editor
- **Left Sidebar:** Users configure the experience title, the celebrant's name, and the custom `/g/...` share code.
- **Gift Types:** The type selector was redesigned into a horizontal row of interactive pill buttons.
- **Live Preview:** Users can click `👁 Preview` to see exactly what the recipient's reveal card will look like (which retains the deep-space birthday theme).
- **Security:** All `/api/experiences/...` routes verify that `session['user_id']` matches `experience.owner_id` before performing CRUD operations.

## 🔗 The "Send to Anyone" Share Flow
The core sharing mechanism has been implemented as a bottom sheet/modal overlay:
- **Trigger:** Accessible from the Dashboard, the Editor header, and the post-save toast notification.
- **Link Box:** A dedicated block to copy the `gifthub.app/g/<share_code>` URL with a 2-second "✓ Copied!" green flash.
- **Quick Share Buttons:** Integrated one-tap sharing to WhatsApp, Email, SMS, and Instagram Story.
- **Custom Message:** Users can click "✏️ Customise message" to edit the pre-filled template before sharing.
- **QR Code:** Generated entirely client-side using `qrcode.js` with an option to download the PNG.

## 🎁 The Birthday Experience
- **Public URL (`/g/<share_code>`):** The single-page app now parses the URL and fetches the specific experience.
- **Metadata Fetching:** `main.js` automatically fetches the `celebrant_name` from the server to bypass asking the recipient for their name. The name input screen now only asks "Who's giving these gifts?".
- **Data Stripping:** The `public_gift()` function securely deep-copies and strips financial/administrative fields (like `budget_inr` and `upi_id`) before sending data to the public client.

## 👑 Superadmin Panel
- **Endpoint:** `/superadmin` (Protected by HTTP Basic Auth as configured in `admin_config.py`).
- **Functionality:** Displays top-level metrics, registered users, all active experiences, and a complete system-wide log of opened gifts.

## Verification
- **Demo Access:** The `/g/demo` route is pre-seeded with 4 diverse gift types.
- **Data Stores:** All user and experience states are safely persisted in `data/users.json` and `data/gift_experiences.json`.
