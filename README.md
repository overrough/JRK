# JRK Auto Parts

A mobile-style web app for an Indian auto-parts shop. Customers browse a parts catalogue, add items to a cart and send "request any part" inquiries. The shop owner has a PIN-gated admin mode for managing stock and reading inquiries.

Live demo: https://jrkstore.vercel.app

## What it does

**Customer mode**

- Browse parts by category (brakes, suspension, lighting, engine) and search by part or brand
- See which Indian models each part fits (for example Maruti Swift, Tata Nexon, Mahindra Thar, Royal Enfield 350)
- Wishlist and shopping cart
- "Parts Request" form: name your vehicle and the part you need, and the owner follows up on WhatsApp

**Owner mode** (unlocked from the Account tab)

- Add new parts with name, brand, compatible vehicles, category, price and an optional photo
- See current stock and restore the default catalogue
- Read incoming customer inquiries and reply on WhatsApp in one tap

## Tech

Plain HTML, CSS and vanilla JavaScript. No framework, no build step and no backend.

- `app.html`: the main mobile app shell
- `js/app.js`: all app logic (views, cart, owner mode, inquiries)
- `js/products-data.js`: product data
- `styles/app.css`: styling
- `index.html`, `products.html`, `admin.html`: the earlier multi-page storefront

## Run it locally

```
git clone https://github.com/overrough/JRK.git
cd JRK
```

Open `app.html` in a browser, or serve the folder with any static server.

## Current limitations

This is a working prototype for a small shop, not a finished production store. Please read these before reusing it:

- **Data lives in the browser.** Inventory, cart, wishlist and inquiries are stored in `localStorage`, so they are per device and are not shared between the owner and customers.
- **Owner mode is not real security.** The PIN is checked in client-side JavaScript, so it only hides the admin screen from casual users. Do not use it to protect real data.
- **Checkout is a demo.** It clears the cart and shows a confirmation. There is no payment or order processing.

## Roadmap

- Replace `localStorage` with a real backend and proper owner login
- Real order and payment flow
- Tests and a cleaner project structure

## License

MIT. See [LICENSE](LICENSE).

Built by Saksham Sanjmalani.
