# Course Platform

An online learning platform where instructors publish courses and learners study, take quizzes and track their progress in one place.

**Status: Concept**

## Problem it solves

Many teachers and training centers share lessons through messaging groups, video links and separate files. Learners lose track of what to study next, instructors cannot see who has finished, and payments and certificates are handled by hand. Course Platform puts lessons, quizzes, progress and enrolment in one organised place.

## Target users

Independent instructors, coaching and training centers, small education businesses, and learners who want to study at their own pace.

## Key features

- Course catalog with categories, search and filters
- Course pages with outline, instructor details and preview lessons
- Video, text and file lessons arranged in modules
- Quizzes with instant results and explanations
- Progress tracking and resume from the last lesson
- Enrolment and payment records
- Completion certificates
- Role-based access for admin, instructor and learner

## Main screens

- Home: featured courses and categories
- Catalog: searchable list of courses
- Course page: outline, instructor and enrolment
- Lesson player: video, notes and next lesson
- Quiz: questions, results and explanations
- My learning: enrolled courses and progress
- Instructor dashboard: courses, learners and results

## Tech stack

Frontend: Next.js with React. Backend: Firebase Authentication and Cloud Functions, or Supabase. Database: Cloud Firestore or Supabase Postgres. Hosting: Vercel or Firebase Hosting. AI/APIs: video hosting service, payment gateway, email service for enrolment and certificates.

## How it works

1. An instructor creates a course with modules, lessons and quizzes.
2. The admin reviews and publishes the course.
3. Learners browse the catalog and enrol.
4. They study lessons in order and take quizzes.
5. Progress is saved after every lesson.
6. A certificate is issued when the course is complete.

## Data model overview

Users, Courses, Modules, Lessons, Quizzes, Questions, Enrolments, Progress, Payments, Certificates.

## Roadmap

MVP: course catalog, lessons, enrolment and progress tracking. v1: quizzes, certificates, payments and instructor dashboard. v2: discussion boards, live classes, coupons and a mobile app.

**My role:** Product design, development and AI-assisted build by Faridur Rahman

---

Project page: [Course Platform](https://sites.google.com/view/faridur-rahman-web/web-projects/course-platform)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
