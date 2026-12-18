# Brave Wellness and Excellency Center Demo

Static demo for Brave Wellness and Excellency Center, built around its
three main services: The Gym (training), Mind Wellness (yoga, meditation,
breathwork, recovery) and The Brave Kitchen (healthy meals and meal prep
with a dynamic QR menu and admin panel). No top demo ribbon, sample note
lives in the footer only, to keep it less cluttered.
This deploy is Design Set A only, Volt Dark Performance. The dedicated QR
menu deploy is a separate project.

Live demo target: https://mc-solo.github.io/gym-website-demo/

QR menu URL encoded in `qr-menu.svg`:

```text
https://mc-solo.github.io/gym-website-demo/#/menu
```

## Important

All brand names, prices, trainers, schedule entries and meals are sample content.
Replace them with real gym content, real contact details and licensed or client
photos before launch. Demo contact buttons do not use a real phone number.

## Design

Set A, Volt Dark Performance with Liquid Glass: near-black, volt lime as
the single accent, warm white text. Following Apple HIG Materials, glass
(translucent blur plus saturate, bright edge highlight, soft shadow) sits
only on floating controls: header, sticky menu bar, mobile bottom bar,
modal sheet and toast. Content cards stay solid-ish for smooth scrolling.
Short transitions only, transform and opacity, 160 to 280ms, with
prefers-reduced-motion and prefers-reduced-transparency fallbacks.
Lucide icons throughout, no emoji icons.

## Pages and functionality

- Home: short hero naming the three services, elegant 3 services section
  (The Gym, Mind Wellness, The Brave Kitchen), popular programs including
  Mind Wellness, featured Brave Kitchen meals, membership, visit CTA.
- Programs: The Gym and Mind Wellness programs, filter includes Mind
  Wellness (Yoga Flow, Meditation and Breathwork, Recovery and Stretch).
- Schedule: day tabs with today first, program and trainer filters.
- Trainers: specialty filter and personal training enquiry links.
- Membership: three sample plans across gym, Mind Wellness and Brave
  Kitchen, comparison table and FAQ.
- The Brave Kitchen (route `#/meal-prep`): how QR ordering works and
  featured dishes.
- QR Menu: search, sticky category chips, meal detail sheet with
  ingredients, allergens and macros.
- About and Gallery: sample story and filterable photo gallery.
- Contact and Visit: sample location, hours and demo contact buttons.
- Join or Trial: short form with demo success state.
- FAQ and Privacy: sample answers and privacy text.
- Admin Demo: dashboard counts, menu item toggles for Available and Featured
  that update the public menu in demo state, add and edit meal form, category
  management, settings with menu banner, QR download page and login screen.
- QR Poster: printable poster with the real QR code, download and print buttons.

## How it works

```mermaid
flowchart LR
    Visitor[Visitor] --> Home[Home and Programs]
    Home --> Join[Join or Trial]
    Customer[QR Customer] -->|Scans printed QR| Menu[QR Menu]
    Menu --> Detail[Meal Detail]
    Detail --> Message[Prefilled Message in Final Version]
    Admin[Admin Demo] --> Items[Menu Items and Toggles]
    Items --> Menu
    Admin --> QR[QR Code and Poster]
    QR --> Customer
```

## Files

- `index.html` page shell, header, footer, mobile quick bar.
- `styles.css` Volt Dark design, Lucide icon sizing and responsive layout.
- `app.js` sample data, hash routing, menu logic and admin demo state.
- `qr-menu.svg` scannable QR code for the menu URL above.
- `.nojekyll` tells GitHub Pages to serve files as they are.

Photos are remote sample images. They must be replaced or licensed before
client launch.

## Run locally

```sh
cd gym-website-demo
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

## Final build notes

The production version should move menu data and admin login to a server,
add image upload with compression, use the real gym domain for the printed QR,
and connect order and join buttons to the gym Telegram or WhatsApp number.
Online payment, delivery tracking, class booking and member accounts are
phase 2 unless agreed separately.
