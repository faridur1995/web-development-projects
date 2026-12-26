# Land Listing Marketplace

A web marketplace for land with map search and verified listings, for buyers and sellers.

**Status: Concept**

## Problem it solves

Buying land online usually means scrolling through long lists of text adverts with no map, no way to compare plots and no way to know if a seller is genuine. Buyers waste time on plots that do not fit, and sellers wait for buyers who never see their listing. Land Listing Marketplace puts every plot on a map with verified details, so buyers can search by place and sellers can reach the right people.

## Target users

People buying a plot for a home, farm or investment, landowners and sellers, and small agents who list plots for owners.

## Key features

- Map search with listings shown on an interactive map
- Verified badges and seller verification
- Search and filters by district, area, price, size and land type
- Photos, full details, location and seller information
- Favourites, comparison and alerts for new listings
- Messaging between buyers and sellers
- Wanted posts from buyers describing what they need
- Price trends for areas and land types

## Main screens

- Home: featured plots, recent listings and wanted posts
- Map search: interactive map with listings and filters
- Listing detail: photos, size, price, location and seller details
- Post a listing: form with photos, details and location
- Wanted posts: what buyers are looking for
- Messages: conversations with buyers and sellers
- My listings: manage posts and favourite plots

## Tech stack

Frontend: Next.js with React, Leaflet and MapLibre for maps. Backend: Firebase Authentication and Cloud Functions, or Supabase. Database: Cloud Firestore or Supabase Postgres with GeoJSON. Hosting: Vercel or Firebase Hosting. AI/APIs: Google Maps or OpenStreetMap for locations.

## How it works

1. Create an account and choose whether you are buying or selling.
2. Post a land listing or a wanted advert with clear details and photos.
3. Search the map, filter by price, size and area, and compare plots.
4. Save plots, set alerts and contact sellers directly.
5. Arrange a visit to see the land and check its documents.
6. Mark the listing as sold once the deal is complete.

## Data model overview

Users, Listings, WantedPosts, Photos, Messages, Favourites, Alerts, Verifications.

## Roadmap

MVP: map search, listings, filters, photos and messaging. v1: verified badges, wanted posts, alerts and comparison. v2: price trends, document checklists, agent profiles and mobile sync.

My role: Product design, development and AI-assisted build by Faridur Rahman

---

Project page: [Land Listing Marketplace](https://sites.google.com/view/faridur-rahman-web/web-projects/land-listing-marketplace)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
