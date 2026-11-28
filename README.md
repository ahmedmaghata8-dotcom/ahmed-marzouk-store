# Ahmed Marzouk — Fashion Store

A multi-page React + Vite storefront with hanger-style product photography, hover interactions, product pages, size selection, a shopping bag, and a customer delivery checkout form.

## Run locally (Windows PowerShell)
1. Extract the ZIP.
2. Open the `ahmed-marzouk-store` folder in VS Code (the folder containing `package.json`).
3. Open Terminal and run:
   ```powershell
   npm.cmd install
   npm.cmd run dev
   ```
4. Open the local URL printed by Vite (usually `http://localhost:5173/`).

## Pages
- `/` Home
- `/shop` Collection with category filters
- `/product/<slug>` Individual product pages
- `/bag` Shopping bag and checkout form
- `/about` Our story
- `/contact` Contact

## Checkout flow
- Customer selects products, sizes and quantities.
- Customer enters name, mobile, governorate, city/area, street, building number, floor, apartment and optional notes.
- Delivery is a fixed EGP 65 for all governorates; payment is cash on delivery.
- On Confirm Order, the site prepares a WhatsApp order message addressed to the store number in `src/config.js`.
- The customer must press **Send** in WhatsApp. The store receives the order details in that WhatsApp chat only after the customer sends the message.

## Important limitation
This starter is a front-end website. It does not yet have a server/database or a private admin dashboard, and it cannot silently send a WhatsApp message or confirm that a customer pressed Send. For orders to be saved automatically and trigger a notification without the customer opening WhatsApp, connect a backend/database and a notification service (additional setup required).

## Customize
- Product names, categories, sample prices, descriptions and photos are in `src/main.jsx`.
- Replace `src/assets` images with your own product photography whenever ready.
- WhatsApp number is set in `src/config.js` in international format (Egypt: 20 + mobile number without the leading 0).

The six clothing images are AI-generated visual mockups for the website concept. Confirm real product availability, sizes, materials and prices before accepting customer orders.
