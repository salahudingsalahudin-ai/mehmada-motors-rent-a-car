# Mehmada Motors & Rent a Car — Website

Car rental website for Mehmada Motors & Rent a Car, Gujrat (H3WM+M72, Mamada, Gujrat).
Phone: 0313 4859526 — open 24 hours.

Live site (on Sid's Vercel): https://mehmada-motors-rent-a-car.vercel.app

## What this is

A static website — one `index.html` plus photos in `assets/`. There is no
server backend. The booking form opens WhatsApp (`wa.me/923134859526`) with
the booking details filled in.

- Fleet: white Prado (ACJ 654), black Prado (LZY 49), black Hilux Revo.
- Prices are NOT on the site — every car shows "Call for rate".
- Hero is pinned + scroll-driven; booking customizer (car, driver, dates,
  location, name, phone, notes) with a live summary.

## How to use it yourself

1. Clone this repo.
2. Edit `index.html` (business details, WhatsApp number, cars, text).
3. Deploy as a static site — e.g. import the repo into Vercel (no build
   step, output is the repo root). Or open `index.html` directly in a
   browser to preview.

## Notes

- `.vercel/` and `.env*` are gitignored — they hold the previous Vercel
  project linkage, not part of this handover. Deploy your own copy.
- Car photos live in `assets/` (hilux-revo.jpg, prado-black.jpg,
  prado-white.jpg).
