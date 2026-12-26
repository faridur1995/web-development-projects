# Job Board Aggregator

A web tool that collects remote-job listings from many sources into one searchable place, with filters and saved searches.

**Status: Concept**

## Problem it solves

Remote jobs are posted on many different boards and company sites, so a job seeker has to check each one separately and often sees the same job twice. Good roles are missed because they appear on a board that was not checked that day. Job Board Aggregator collects listings from many sources, removes duplicates and puts them in one searchable list.

## Target users

People looking for remote work in any field, freelancers seeking contracts, and career changers who want to compare remote roles across many sources.

## Key features

- Collects remote listings from multiple job boards and company sites
- Search by role, skill, company, salary and time zone
- Filters for full-time, part-time, contract and freelance work
- Saved searches with email alerts when a match appears
- Saved jobs and personal lists
- Duplicate removal, with a link to the original source
- Salary and skill trends across the collected listings
- Application notes for each job

## Main screens

- Home: search, featured roles and popular skills
- Search results: jobs with filters and sorting
- Job detail: full description, company and source link
- Saved jobs: jobs saved for later
- Saved searches: searches with their alert settings
- Trends: salary and skill trends from the listings
- Settings: alerts, time zone and account preferences

## Tech stack

Frontend: Next.js with React. Backend: Node.js with Cloud Functions for collection. Database: Cloud Firestore or Supabase Postgres. Hosting: Vercel or Firebase Hosting. AI/APIs: job board APIs and RSS feeds, email service for alerts.

## How it works

1. The system collects new listings, cleans them and removes duplicates.
2. Each listing is tagged by role, skills, salary and time zone.
3. Search and filter the listings for the roles that fit.
4. Save jobs and searches for later.
5. Receive an email alert when a new listing matches a saved search.
6. Open the source link to apply, and keep notes on each application.

## Data model overview

Users, Jobs, Companies, Sources, SavedSearches, SavedJobs, Alerts, Notes.

## Roadmap

MVP: collection, search, filters and saved jobs. v1: saved searches, email alerts, duplicate removal and trends. v2: application tracking, salary insights, company profiles and more sources.

My role: Product design, development and AI-assisted build by Faridur Rahman

---

Project page: [Job Board Aggregator](https://sites.google.com/view/faridur-rahman-web/web-projects/job-board-aggregator)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
