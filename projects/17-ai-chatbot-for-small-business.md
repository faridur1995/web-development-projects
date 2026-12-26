# AI Chatbot for Small Business

An embeddable website chatbot for small businesses, with answers, lead capture and a simple dashboard.

**Status: Prototype**

## Problem it solves

Small businesses lose customers when visitors cannot get a quick answer about products, prices or opening hours, and owners cannot be online all day to reply. Hiring staff to answer messages is expensive. An AI chatbot on the website answers common questions at any hour and collects contact details from interested visitors, so no enquiry is lost.

## Target users

Owners of small shops, services and restaurants, freelancers with a website, and small agencies that build sites for clients.

## Key features

- Embeddable chat widget added with one code snippet
- Answers about products, prices and opening hours
- Lead capture with name, contact and enquiry type
- Human handover when the chatbot cannot answer
- Editable knowledge base for the business
- Conversation history and a lead list
- Email alerts when a new lead arrives
- Custom greeting, colours and language

## Main screens

- Dashboard: new leads, conversations and activity
- Chat widget: the visitor's view of the chatbot
- Knowledge base: questions and answers the chatbot uses
- Leads: list of captured leads with contact details
- Conversations: full history of chats
- Settings: greeting, colours, language and email alerts

## Tech stack

Frontend: Next.js with React for the dashboard and an embeddable widget. Backend: Node.js with Cloud Functions. Database: Cloud Firestore or Supabase Postgres. Hosting: Vercel or Firebase Hosting. AI/APIs: large language model API, email service for lead alerts.

## How it works

1. The business adds its details, products and common questions.
2. The chatbot is trained on the knowledge base.
3. The owner copies one snippet of code into the website.
4. Visitors ask questions and the chatbot answers instantly.
5. When a visitor is interested, the chatbot captures their details.
6. The owner is alerted by email and follows up from the dashboard.

## Data model overview

Users, Businesses, Chatbots, KnowledgeBase, Conversations, Messages, Leads, Settings.

## Roadmap

MVP: embeddable widget, knowledge base, lead capture and dashboard. v1: human handover, email alerts, conversation history and custom design. v2: multiple languages, booking and payment links, and analytics.

My role: Product design, development and AI-assisted build by Faridur Rahman

---

Project page: [AI Chatbot for Small Business](https://sites.google.com/view/faridur-rahman-web/web-projects/ai-chatbot-for-small-business)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
