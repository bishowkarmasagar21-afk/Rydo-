# Rryd Google Maps migration — Stage 2

Status: preparation only. This file is on `backup/pre-google-maps-2026-12-02`; production `main` is not changed.

## Current architecture found in the repository

- `passenger.html` renders the booking map with Leaflet and OpenStreetMap.
- Passenger place search and reverse geocoding use public Nominatim. Search is already restricted with `countrycodes=np`.
- Passenger route preview uses the existing Rryd OSRM endpoint.
- `driver.html` renders the driver and passenger-tracking maps with Leaflet; its route-to-pickup preview also uses the existing Rryd OSRM endpoint.
- Supabase handles authentication, rides, driver location updates, fare quotes and meter-sample uploads.
- `passenger-live.js` contains older Google Maps code, but the main `passenger.html` page does not load it. It is not a safe drop-in replacement.

## Target hybrid design

1. Google Maps JavaScript API: map display in passenger and driver portals.
2. Google Places API: Nepal-restricted place autocomplete/search. Validate selected place country as Nepal before accepting it.
3. Google Routes API: optional visual route/ETA preview only.
4. Existing OSRM: retain the Rryd-hosted `/match` GPS matching and verified road-distance pipeline. Keep existing OSRM routing available during migration and fallback only to a clearly marked preview, never to straight-line distance.
5. Supabase: no changes to ride RPCs, meter evidence, fare rules, worker verification, inter-district logic, RLS or admin permissions as part of map migration.

## Non-negotiable fare/security boundary

Google Maps/Places/Routes results are not verified meter evidence and must never be used to finalize a fare. Final fare continues to come only from the existing secure Supabase verification flow and OSRM-backed GPS evidence. If verification fails, preserve the current review-required behavior; do not guess a distance or weaken validation.

## Required Google Cloud setup before enabling the new map

- A Google Cloud project controlled by the Rryd owner.
- Billing enabled by the owner after reviewing current Google pricing and budget alerts.
- Enable only the APIs actually used: Maps JavaScript API, Places API, and Routes API (if route previews are wanted).
- Create a browser API key restricted to the exact production website referrers and restrict its API permissions. Do not use a service-account credential or unrestricted key in browser code.
- Do not paste the key into chat. Add it only to the intended client-side configuration after domain restrictions are set.

## Implementation sequence

1. Add a small isolated map-provider loader/configuration with Google disabled until an owner-supplied restricted browser key is configured.
2. Integrate the passenger map behind a feature flag, preserving the current Leaflet map as the safe default until Google initialization and Nepal place validation pass.
3. Integrate the driver map and passenger live-tracking map separately; preserve GPS watch, 10-second driver location updates, 5-second request polling, and existing ride-scoped Supabase permissions.
4. Test on this backup branch with no real bookings first: map load, Nepal-only search, pin selection, route preview, driver marker updates, mobile layout, and failure behavior.
5. Compare the branch with `main`; merge only after owner review and successful tests.

## Current blocker

No Google Cloud project/API key or billing approval has been supplied/configured in this repository. Therefore Google Maps cannot yet be initialized or tested. No application runtime files have been changed in this preparation step.
