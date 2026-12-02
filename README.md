# ReturnShield BD (DokanAI)

> **AI-Powered E-Commerce Storefront, Courier Dispatch & Fake Order Shield** — Showcase & Architecture Overview

## Project Overview

**ReturnShield BD (DokanAI)** is an all-in-one commerce and fraud-prevention platform built for Bangladeshi F-commerce and D2C merchants, combining branded storefronts, a Banglish/Bengali AI sales agent, and 1-click courier dispatch with fake-order risk mitigation.

## Problem Solved

Cash-on-Delivery (COD) merchants in Bangladesh face high return-to-origin (RTO) rates from unverified or fraudulent orders, alongside slow manual chat-to-order processing. ReturnShield BD automates conversational sales, validates customer risk signals, and streamlines courier booking.

## Key Features

- **Branded Storefronts & COD Checkout**: Store pages with delivery zone pricing (Inside/Outside Dhaka), BDT currency, and COD + MFS checkout.
- **Banglish/Bengali AI Sales Agent**: Conversational assistant powered by Google Gemini that searches products, checks variant stock, and places orders.
- **1-Click Courier Dispatch**: Integrated Steadfast Courier parcel booking with automated stock recovery on parcel return.
- **Fake Order Shield**: Risk-scoring and order verification workflow to reduce fraudulent COD dispatches.

## Tech Stack

- **Framework**: Next.js (App Router), React, TypeScript
- **AI**: Google Gemini (`@google/genai`)
- **Database & Auth**: Supabase (`@supabase/ssr`, `@supabase/supabase-js`), PostgreSQL
- **Validation & Email**: Zod, Resend
- **Hosting**: Vercel

## Live Demo

- **Live URL**: [https://dokanai-omega.vercel.app](https://dokanai-omega.vercel.app)

## Screenshots

> Add UI screenshots inside the `assets/` directory and link them below:

- `assets/storefront-checkout.png` *(placeholder)*
- `assets/seller-dashboard.png` *(placeholder)*

---

*Note: This is a code-free portfolio showcase repository. Source code is maintained privately.*
