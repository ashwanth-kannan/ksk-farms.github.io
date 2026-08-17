# KSK Farms

Website for KSK Farms — original country chicken and farm fresh eggs,
Saravanampatti, Coimbatore.

**Live:** https://ashwanth-kannan.github.io/ksk-farms/

## What it does
- Bilingual (English / Tamil) with a language toggle
- WhatsApp order builder — customers pick quantities and the message is
  written for them, then sent to +91 98422 22323
- Orders are also emailed as a record (Web3Forms)
- Tap-to-call and WhatsApp buttons throughout, sticky on mobile
- Google Maps embed and directions

## Editing
Everything lives in `index.html` — markup, styles and script in one file.
Images are in `assets/`.

To change the order-record email, set `ORDER_FORM_KEY` near the bottom
of `index.html` to a key from https://web3forms.com
