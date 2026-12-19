# Green Pack Ghana

Website for Green Pack Ghana Ltd, which makes food-safe paper bags for small food vendors in Ghana. Live at https://carbondale-nu.vercel.app/

It is one static page, `index.html`, with no build step.

## Brand files (`brand/`)

| File | Use |
| --- | --- |
| `logo.svg`, `logo.png` | Full logo for light backgrounds |
| `logo-white.svg`, `logo-white.png` | Full logo for dark backgrounds |
| `mark.svg`, `mark.png` | The bag-and-leaf mark on its own |
| `icon.svg`, `icon.png` | App icon and favicon |
| `qr.svg`, `qr.png` | QR code that opens the website, with the mark in the centre |
| `qr-card.svg`, `qr-card.png` | Printable card: logo, QR code and web address |

Use the SVG files for print, since they stay sharp at any size. If the website address changes, the QR codes must be made again.

## Prices and orders

The Prices section shows three photographed sample bags (`img/`): flat kraft bag ₵5, kraft carry bag ₵10, white rope-handle bag ₵15.

The order form emails each order to dorisowusuansaharthur@gmail.com through [FormSubmit](https://formsubmit.co), a free form-to-email service; no account or key is needed. To change the address, edit `ORDER_TO` in `index.html`.

The first order sent from the live site makes FormSubmit email that inbox an activation link. Orders are only delivered after someone clicks it. Send a test order first, then check the inbox (and spam) for the FormSubmit email.

Still to add before launch: contact details.
