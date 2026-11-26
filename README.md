# Varekurven

Norwegian storefront for a premium dog cooling mat, with Google sign-in, Stripe Checkout, and a simple admin order list.

The GitHub repository is named `varekurven`. The on-page brand and HTML title are **Kjølematte.** (metadata also uses “Kjølemate kjæledyr”). The storefront UI is Norwegian.

## What it does

A single-product landing page: product gallery, feature copy, testimonials, and a checkout button. Paying customers are sent to Stripe Checkout (card, and the button is labelled “Kjøp med kort eller Vipps”). After a successful payment the app verifies the Stripe session, stores the order in Cloud Firestore, and can send a confirmation email.

Signed-in users (Google) can open `/admin` to review paid orders.

## Why it exists

A small e-commerce prototype for selling one product (a pressure-activated cooling mat for dogs) in Norway, originally scaffolded as a Google AI Studio app and deployed via Firebase Hosting / Cloud Run.

## Features

- Marketing landing page with a rotating product image carousel.
- Listed price **kr 399,-** (Stripe `unit_amount` is `39900` øre, currency `nok`).
- Stripe Checkout with shipping address collection limited to Norway, phone number collection, and Stripe invoice creation.
- Success modal after a verified paid session; order written to the Firestore `orders` collection.
- Optional confirmation email (`POST /api/send-email`) when `RESEND_API_KEY` is set.
- Google Authentication (Firebase Auth) for the storefront header and the admin screen.
- Admin view at `/admin`: list orders (amount, customer, shipping, status) after Google sign-in.
- Firestore rules: anyone may **create** an order document; read/update/delete require authentication. The rules file itself notes this is a prototype (ideal fulfilment would be a webhook, not a client write).

The `@google/genai` dependency and `GEMINI_API_KEY` are listed in `package.json` / `.env.example` and in the previous AI Studio README. This draft could not find any Gemini API calls in `src/` or `server.ts`; treat that key as unused unless you add AI features later.

Testimonials in `src/App.tsx` are hardcoded in the source.

## Architecture and stack

React 19 + Vite + TypeScript on the client. An Express server (`server.ts`) serves the Vite dev middleware in development and the built static files in production, and exposes the checkout/email APIs.

```mermaid
flowchart LR
  Browser["Browser"] --> Express["Express (server.ts)"]
  Express --> Stripe["Stripe Checkout"]
  Express --> Resend["Resend email (optional)"]
  Browser --> Firebase["Firebase Auth + Firestore"]
  Stripe -->|success_url| Browser
  Browser -->|verify-session + setDoc| Express
  Browser --> Firestore["orders collection"]
```

- **Client:** React, Tailwind CSS, Motion, Lucide, Firebase JS SDK.
- **Server:** Express, Stripe, Resend, `dotenv`.
- **Hosting (as configured in the repo):** Firebase Hosting rewrite to a Cloud Run service; GitHub Actions workflow `.github/workflows/firebase-hosting.yml` builds and deploys Hosting on push to `main` (the workflow name also mentions Cloud Run, but the committed steps only run the Firebase Hosting deploy action). Node 18 is used in CI.

## Project structure

```
src/App.tsx                 # Landing page, checkout, Google auth, admin panel
src/firebase.ts             # Firebase app, Auth, Firestore
src/assets/images/          # Product photographs
server.ts                   # Express app, Stripe and email routes
firebase.json               # Hosting + Firestore rules
firestore.rules
firebase-applet-config.json # Firebase web config (client)
.firebaserc
.github/workflows/firebase-hosting.yml
.env.example
index.html
package.json
vite.config.ts
```

## Installation

Prerequisites: Node.js (CI uses 18; a current LTS should work).

```sh
git clone https://github.com/mar1uz/varekurven.git
cd varekurven
cp .env.example .env.local   # then fill in values locally — do not commit them
npm install
npm run dev                  # tsx server.ts — http://localhost:3000
```

Other scripts:

```sh
npm run build     # Vite client build + esbuild of server.ts → dist/server.cjs
npm start         # node dist/server.cjs
npm run preview   # vite preview
npm run lint      # tsc --noEmit
```

The server listens on port **3000**.

## Configuration

Names from `.env.example` only (never commit real values):

| Variable | Purpose |
| --- | --- |
| `GEMINI_API_KEY` | Documented in the example as required for Gemini; not referenced in the current app/server code. |
| `APP_URL` | Public origin used in Stripe `success_url` / `cancel_url`. Falls back to `http://localhost:3000` if unset. |
| `STRIPE_SECRET_KEY` | Stripe secret key for Checkout sessions. The server rejects a missing or malformed key (must start with `sk_` or `rk_`). |
| `RESEND_API_KEY` | Optional. When set, the server uses Resend to send order emails. |

## Usage

1. Open the landing page, optionally sign in with Google.
2. Click **Kjøp nå** / **Kjøp med kort eller Vipps** to start a Stripe Checkout session.
3. After payment, Stripe redirects to `/?success=true&session_id=...`. The client calls `/api/verify-session`, writes the order to Firestore, and requests `/api/send-email`.
4. Open `/admin` and sign in to list orders.

If Checkout is opened inside an iframe (AI Studio preview), the app tries to open the Stripe URL in a new tab.

## Screenshots and assets

Product images in the repository:

- `src/assets/images/blue_cooling_mat_xl_1782768048236.jpg`
- `src/assets/images/mat_material_detail_1782768061973.jpg`
- `src/assets/images/dog_on_mat_sofa_1782768073896.jpg`
- `src/assets/images/mat_large_dog_dimensions_1782806512669.jpg`
- `src/assets/images/cooling_mat_features_1782809077134.jpg`

Also present but not referenced by the current gallery in `App.tsx`:

- `src/assets/images/mat_dimensions_clear_1782805180774.jpg`
- `src/assets/images/mat_size_100x70_1782805053875.jpg`

## Roadmap

No `TODO` comments or roadmap file were found in the repository. Planned improvements implied by comments in the code (not implemented here):

- Fulfil orders through a Stripe webhook instead of a client-side Firestore write after redirect (`firestore.rules` calls this out as a prototype limitation).

## License

This project is licensed under the [MIT License](LICENSE).

The SPDX header in `src/App.tsx` was left unchanged.
