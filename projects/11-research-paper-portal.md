# Research Paper Portal

A searchable library of research papers with citation export for students and researchers.

**Status: Concept**

## Problem it solves

Research papers are scattered across journals, university sites and databases, and finding the right paper takes too long. Even after finding one, copying its details and formatting a citation by hand is slow and easy to get wrong. Research Paper Portal brings papers together in one searchable library where details and citations are ready to copy.

## Target users

Students writing essays and theses, researchers keeping up with their field, and teachers who collect reading lists for their classes.

## Key features

- Search by title, author, keyword, topic and year
- Paper details with abstract, authors, journal and date
- Citation export in APA, MLA and Chicago styles
- Collections and reading lists for projects and courses
- Notes and highlights saved on each paper
- Filters by subject, year, journal and access type
- Related papers suggested for each paper viewed
- Personal uploads of papers to a private library

## Main screens

- Home: search, featured papers and popular topics
- Search: results with filters and sorting
- Paper detail: abstract, authors, citation and related papers
- Collections: reading lists and saved papers
- Topics: browse papers by subject area
- My library: personal uploads, notes and highlights
- Settings: citation style, alerts and account preferences

## Tech stack

Frontend: Next.js with React. Backend: Firebase Authentication and Cloud Functions, or Supabase. Database: Cloud Firestore or Supabase Postgres with full-text search. Hosting: Vercel or Firebase Hosting. AI/APIs: Crossref or OpenAlex for paper metadata, citation formatting library.

## How it works

1. Search for a paper by title, author, keyword or topic.
2. Open the paper detail to read the abstract and details.
3. Save the paper to a collection and add notes or highlights.
4. Choose a citation style and copy or export the citation.
5. Paste the citation into a document or reference manager.
6. Follow related papers to discover more on the same topic.

## Data model overview

Users, Papers, Authors, Collections, Notes, Highlights, Citations, Topics.

## Roadmap

MVP: search, paper details, collections and citation export. v1: personal uploads, notes, highlights and related papers. v2: recommendations, shared collections, reference-manager integration and topic alerts.

My role: Product design, development and AI-assisted build by Faridur Rahman

---

Project page: [Research Paper Portal](https://sites.google.com/view/faridur-rahman-web/web-projects/research-paper-portal)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
