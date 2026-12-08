# Graphic Affairs: A floor-to-wall affair.

An online shop and studio for hand-tufted rugs, original paintings and custom commissions. Visitors can buy
ready-made pieces, or upload their own artwork, choose a size and shape, and see a live price for a rug or a
painting made from it.

**Live site:** [graphicaffairs.me](https://www.graphicaffairs.me) · **Source code:** private (see [below](#source-code))

![The Graphic Affairs home page](media/home.jpg)

## What it does

| Area | What a visitor can do |
| --- | --- |
| **Shop** | Browse ready-made rugs sorted by colour, filter the range, and see sale prices against the original price. |
| **Custom rug builder** | Upload a design, pick a size, quantity and shape, describe the piece and get a price that updates as they go, in five steps. |
| **Custom painting builder** | Upload a photo, choose a canvas size and orientation, and get a live price for a painting of it. |
| **Gallery** | Original paintings and tufted rug concepts, with a full-screen viewer and category filters. |
| **Checkout** | Pay with Stripe Checkout (cards, Apple Pay, Google Pay, and Klarna or PayPal where eligible). |
| **Studio admin** | Manage products, orders, custom requests, enquiries, newsletter subscribers and pricing. |

| | |
| --- | --- |
| ![The shop, sorted by colour](media/shop.jpg) | ![A product page](media/product.jpg) |
| ![The custom rug builder](media/custom-rug.jpg) | ![The custom painting builder](media/custom-painting.jpg) |

| | |
| --- | --- |
| ![Original paintings and tufted rug concepts on the home page](media/gallery.jpg) | ![The home page on a phone](media/home-phone.jpg) |

## How it is made

- **One price, calculated once.** The same pricing code runs in the browser for the live quote and on the server
  at checkout, so the price a customer sees is the price they pay.
- **Payments confirmed by the server.** An order is only marked as paid when Stripe's signed confirmation
  arrives, never because a browser says so.
- **Private by default.** Customers' uploaded artwork is stored privately and checked on upload, and the database
  cannot be reached from the browser at all.
- **Made for phones too.** Layouts are designed for, and checked at, desktop, tablet and phone sizes.
- **Tested.** Unit tests cover pricing, shipping, the builders' validation rules, catalogue filters and the
  safety checks on uploaded files.

**Built with:** Next.js 16, React 19, TypeScript, Tailwind CSS 4, Supabase (database and private file storage),
Stripe Checkout and Resend for email. Hosted on Vercel.

## Source code

The source code is private. If you would like to see it, for example for a job application or a collaboration,
open an issue on this repository or contact [@Banditohp](https://github.com/Banditohp) and I can share read access.

## Rights and credits

© 2026 Banditohp. All rights reserved. The text, screenshots and website design in this folder may not be
copied, modified or redistributed without permission. See [LICENSE](LICENSE).

The rugs, paintings, rug concepts and product photographs shown in the screenshots are the work of Graphic
Affairs and remain its property.
