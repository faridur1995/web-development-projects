# Flood and Waterlogging Map

A web GIS map that shows waterlogging risk in Chattogram, with layers, area search and reports from residents.

**Status: Prototype**

## Problem it solves

Heavy rain regularly floods streets and homes in Chattogram, but there is no simple public map showing which areas are at risk. Residents, drivers and planners rely on memory and news reports, and cannot easily check a road or neighbourhood before travelling or building. This map puts waterlogging risk, rainfall and past reports together in one clear, interactive view.

## Target users

Residents and drivers in Chattogram, city planners and engineers, researchers studying urban flooding, and schools and community groups preparing for the rainy season.

## Key features

- Interactive risk map of Chattogram with clear colour zones
- Map layers for rainfall, drainage, elevation and past floods
- Search by area or road name
- Click any area to see its risk level and past reports
- Resident reports of waterlogging with photos and location
- Rainfall and weather information for the area
- Printable maps for meetings and planning
- Plain-language legend that anyone can understand

## Main screens

- Map: the interactive risk map with layers and search
- Risk areas: list of the most affected areas and roads
- Reports: waterlogging reports from residents with photos
- Rainfall: recent and forecast rainfall for the city
- About the data: where the risk data comes from and its limits
- How to prepare: simple steps for homes and travel in heavy rain
- Settings: layers, units and display preferences

## Tech stack

Frontend: Next.js with React, Leaflet and MapLibre for maps. Backend: Firebase Authentication and Cloud Functions, or Supabase. Database: Cloud Firestore or Supabase Postgres with GeoJSON. Hosting: Vercel or Firebase Hosting. AI/APIs: OpenStreetMap, weather API for rainfall.

## How it works

1. Search for an area or road in Chattogram.
2. Turn map layers on and off to compare rainfall, drainage and past floods.
3. Click an area to see its risk level and past reports.
4. Report new waterlogging with a photo and location.
5. Check rainfall and risk before travelling in heavy rain.
6. Download or print the map for planning and meetings.

## Data model overview

Users, RiskAreas, Reports, RainfallRecords, MapLayers, Locations, Photos.

## Roadmap

MVP: interactive map, area search and basic risk layers. v1: resident reports, rainfall information and printable maps. v2: risk alerts, historical analysis, planning tools and wider coverage.

My role: Product design, development and AI-assisted build by Faridur Rahman

---

Project page: [Flood and Waterlogging Map](https://sites.google.com/view/faridur-rahman-web/web-projects/flood-and-waterlogging-map)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
