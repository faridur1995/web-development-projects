# School Management System

A web system for schools that keeps student records, attendance, results and fee tracking in one place.

**Status: Concept**

## Problem it solves

Many small schools still manage students, attendance, marks and fees in paper registers and separate spreadsheets. Records get lost, reports take hours to prepare, and parents have no clear view of their child's progress or fees. A single school management system replaces scattered records with one organised, searchable place for the whole school.

## Target users

School owners and administrators, teachers, students and parents, especially in small and medium schools.

## Key features

- Student records with class, section and contact details
- Daily attendance with present, absent, late and leave
- Results entry with subjects, marks, grades and report cards
- Fee tracking with amounts due, payments and receipts
- Class and timetable management
- Parent view of attendance, results and fees
- Search and filters across students, classes and fees
- Printable reports and role-based access for admin, teacher, student and parent

## Main screens

- Dashboard: student numbers, attendance today and fees due
- Students: student list and individual records
- Attendance: daily register by class
- Results: marks entry, grades and report cards
- Fees: fee records, payments and receipts
- Classes: class lists, subjects and timetables
- Reports: printable summaries for the school

## Tech stack

Frontend: Next.js with React. Backend: Firebase Authentication and Cloud Functions, or Supabase. Database: Cloud Firestore or Supabase Postgres. Hosting: Vercel or Firebase Hosting. AI/APIs: email service for reports and receipts, PDF generation for report cards.

## How it works

1. The admin creates classes, subjects and student records.
2. Teachers mark attendance daily for their classes.
3. Teachers enter marks and grades, and report cards are prepared.
4. Fees are recorded with payments and receipts.
5. Parents view attendance, results and fees for their child.
6. The admin prints reports for the school and for parents.

## Data model overview

Users, Students, Classes, Subjects, Attendance, Results, Fees, Payments, Timetables.

## Roadmap

MVP: student records, attendance, results and fee tracking. v1: parent view, report cards, receipts and printable reports. v2: timetables, notices, exam scheduling and SMS alerts.

My role: Product design, development and AI-assisted build by Faridur Rahman

---

Project page: [School Management System](https://sites.google.com/view/faridur-rahman-web/web-projects/school-management-system)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
