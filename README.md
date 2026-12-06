<p align="center">
  <img src="assets/banner.png" alt="Zeina Ismail – Business Administration (MOIS) student at AUC" width="100%">
</p>

<p align="center">
  <a href="mailto:zeinakarim@aucegypt.edu"><img src="https://img.shields.io/badge/Email-zeinakarim%40aucegypt.edu-1F3864?style=flat-square&logo=maildotru&logoColor=white" alt="Email"></a>
  <a href="https://www.linkedin.com/in/zeina-karim-741276318"><img src="https://img.shields.io/badge/LinkedIn-Zeina%20Karim-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="Zeina_Ismail_CV.pdf"><img src="https://img.shields.io/badge/CV-PDF-B8792E?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="CV (PDF)"></a>
  <a href="Zeina_Ismail_Project_Portfolio.pdf"><img src="https://img.shields.io/badge/Project%20portfolio-PDF-1F3864?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="Project portfolio (PDF)"></a>
</p>

## About me

I'm a Business Administration student at the American University in Cairo, majoring in **Management of Information and Communication Technology**. I like the space where business problems meet technology. I've reviewed financial statements as an Assurance intern at **PwC Egypt**, built automations with **n8n**, and worked on products end to end, from requirements and UX design to a working app, a database and dashboards.

**What I work with:** product requirements and UX design · SQL and PostgreSQL · Power BI and Excel · Flutter · prompt engineering and AI tools (Lovable, v0, n8n) · Agile/Scrum with Jira and GitHub.

---

## Featured projects

### 1. StudySpot: find a good place to study, right now
*Software Engineering, AUC · Fall 2026 · 6-person Scrum team*

<table>
<tr>
<td width="38%" valign="top">
<img src="assets/studyspot-demo.gif" alt="StudySpot demo: noise check and StudyMatch AI" width="100%">
</td>
<td valign="top">

A mobile app that helps Cairo students find study places with **live crowd, noise and Wi-Fi conditions**. Every condition says how fresh it is: current, "2 hours ago", or an estimate from historical data.

**What I did**
- **Led most of the app's UI design** alongside my teammates: map-first navigation, layouts that adapt from phone to laptop, and place photos.
- **Built the rewards system end to end:** points with a daily cap and anti-abuse rules, coupon redemption, coupon e-mails, and a live 5-minute activation timer at the counter.
- **Tested features** with a range of test cases and techniques, such as boundary value analysis. We managed the work through Jira, GitHub pull requests and CI.

**Highlights:** a 7-second noise check that keeps only the noise level, never the audio · surveys verified by a one-time receipt QR · *StudyMatch*, an AI assistant that answers in English or Arabic using real data only · a staff console for moderation and settings.

**Tech:** Flutter · NestJS (a modular monolith with 14 modules) · PostgreSQL / Supabase · Render

▶ **[Watch the 75-second demo](assets/studyspot-demo.mp4)**

</td>
</tr>
</table>

<img src="assets/studyspot-screens.png" alt="StudySpot screens: Explore, noise check, StudyMatch AI, coupons" width="100%">

<details>
<summary><b>The same app on a laptop</b></summary>
<br>
<img src="assets/studyspot-laptop.jpg" alt="StudySpot on a laptop: side rail, list and map" width="100%">
</details>

---

### 2. Tables ERP: event management system
*Management of Information Systems, AUC · Fall 2026 · [code on GitHub](https://github.com/zeinakarim/MOIS4)*

A **fully working ERP**, launched on **Lovable**, for an Egyptian event-planning company that runs 8–30 events a month. It covers the whole business: sales pipeline, approvals, quotations, design, production, warehouse check-out, logistics, finance, payroll and analytics. There's also a **customer booking website** where clients browse packages and check dates.

<img src="assets/tables-dashboard.jpg" alt="Tables ERP founder dashboard: money in, pipeline value, margin, customer rating" width="100%">

**What I did**
- **Built and launched the app on Lovable, connected to PostgreSQL:** 43 tables and 37 foreign keys, with row-level security and secure sign-in (hashed passwords, 12-hour sessions). Every change goes through database functions that check role permissions and write an audit log.
- **Designed the Operations Manager's experience**, including a 7-screen prototype and a user journey map.
- **Wrote the Product Requirements Document:** 18 screens, permissions for 6 user roles, the event lifecycle, the data model and business rules.
- **Turned professor and stakeholder feedback** into prioritized requirements and a build checklist.

<table>
<tr>
<td width="50%"><img src="assets/tables-operations.jpg" alt="Operations Manager dashboard: next 7 days, dispatches, warehouse activity"><br><sub>Each role sees its own dashboard: this is the Operations Manager's.</sub></td>
<td width="50%"><img src="assets/tables-booking-site.jpg" alt="Customer booking website: browse packages by event type and theme"><br><sub>The customer booking website, connected to the same database.</sub></td>
</tr>
</table>

**Tech:** Lovable · PostgreSQL (Lovable Cloud / Supabase) · TypeScript REST API · English and Arabic interface

---

### 3. Henkel Persil decision support system
*Group project with Henkel, AUC · Fall 2026*

Worked with Henkel mentors on the Egyptian launch of **Persil Power Gel**, to get the right product on the right shelf at the right time.

- Analyzed **78 weeks** of sales, stock and promotion data across **3 channels and 4 regions**. This showed **EGP 2.47M in lost revenue from stock-outs**, **16% of shipments written off** as expired stock, and promotions that lost money.
- Built a **demand forecast in Excel** and **Power BI dashboards** with stock alerts and what-if controls.
- Used **generative AI to analyze 300 customer reviews**.

**Tools:** Excel (forecasting, Power Query) · Power BI · generative AI

---

### 4. Masr Eats: F&B events calendar
*Digital Transformation, AUC · Spring 2026 · Product Owner · [**live MVP**](https://sponsored-events-analytics.vercel.app/)*

A digital platform that brings **food and beverage events in Egypt into one calendar**: food festivals, pop-up dinners, masterclasses and seasonal events in 8 cities. Consumers discover and book events, organizers promote theirs, and sponsors reach the right audience.

<img src="assets/masreats-home.jpg" alt="Masr Eats home page: Discover Culinary Experiences, active events, cities, selling-fast events" width="100%">

**What I did**
- **Designed the Power BI dashboards**: one view for each user group, each with its own KPI targets.
  - **Calendar owner:** a financial overview of platform revenue split by commission, featured listings, subscriptions and sponsorships, plus revenue per sponsor and customer acquisition cost (target under EGP 30 per user).
  - **Event organizers:** separate Gold and Silver tier views of fill rate (target ≥ 80%), ratings (≥ 85%), revenue (≥ EGP 40,000) and fill rate by event type.
  - **Customers:** events attended, trending event types and events across Egypt by city.
- **Built part of the MVP in v0**: the events calendar, with filters by type, city, price and rating, event pages, and live "spots left" booking status.
- As **Product Owner**, set priorities across four sprints: the as-is and to-be processes, the business model and value proposition canvases, personas, the solution architecture, and the TCO and ROI analysis.

<table>
<tr>
<td width="50%"><img src="assets/masreats-events.jpg" alt="Masr Eats events grid with filters by event type and location"><br><sub>Browse and filter events, with live booking levels.</sub></td>
<td width="50%"><img src="assets/masreats-event-page.jpg" alt="Masr Eats event page: Cairo Food Week day pass, 76 spots left, Book Now"><br><sub>Each event page shows price, spots left and a booking button.</sub></td>
</tr>
</table>

**Data model:** a star schema with fact tables for bookings, revenue streams and sessions, and dimension tables for events, organizers, sponsors and users · [download the Power BI file](assets/fb-events-dashboard.pbix)

**Tools:** v0 · Vercel · Power BI (DAX measures, KPI cards, role-based pages) · Business Model Canvas · swimlane process mapping

---

### 5. DRAPE: fashion retail prototype
*Course assignment, AUC · Spring 2026 · built on my own with v0*

A clickable MVP for a fashion retailer that links the **online store with its physical branches**. Shoppers and staff use the same app, and each of the 4 roles gets its own view.

<table>
<tr>
<td width="50%"><img src="assets/drape-shop.jpg" alt="DRAPE shop: product grid with category chips, sale prices and filters"><br><sub><b>Shopper:</b> browse by category, filter and sort, sale prices.</sub></td>
<td width="50%"><img src="assets/drape-product.jpg" alt="DRAPE product page: colour and size options, stock left, add to cart"><br><sub>Product page with colour and size options and low-stock warnings.</sub></td>
</tr>
<tr>
<td width="50%"><img src="assets/drape-roles.jpg" alt="DRAPE role picker: Shopper, Store Associate, Inventory Manager, Store Admin"><br><sub>One sign-in and four roles.</sub></td>
<td width="50%"><img src="assets/drape-associate.jpg" alt="DRAPE store associate view: tasks completed, pending tasks, priority tasks"><br><sub><b>Store associate:</b> priority tasks and product lookup across branches.</sub></td>
</tr>
<tr>
<td width="50%"><img src="assets/drape-inventory.jpg" alt="DRAPE inventory receiving: pending shipments, expected vs received quantities"><br><sub><b>Inventory manager:</b> receive shipments and track low stock.</sub></td>
<td width="50%"><img src="assets/drape-admin.jpg" alt="DRAPE store admin dashboard: revenue, orders, average order value, revenue trend, sales by category"><br><sub><b>Store admin:</b> sales KPIs, promotions, staff and settings.</sub></td>
</tr>
</table>

**What it covers:** a full shopping journey (cart, checkout with cash on delivery or card, order tracking from "placed" to "delivered") · stock levels for each branch · shipment receiving · promo codes with usage limits · revenue, order and conversion dashboards.

**Tools:** v0 · prompt engineering · UX design for 4 user roles

---

## Experience

| Role | Organization | When |
|---|---|---|
| **Assurance Intern**, Energy & Utilities | PwC Egypt | 2026 – July 2026 |
| **AI Automation Intern** | n8n workflow automation | Jan – Feb 2026 |
| Ticket Sales Team | Student Union, AUC | 2025 |
| Operations Committee Member | Business Association Club, AUC | 2024 |
| Delegate | Model United Nations (HIAMUN & CACMUN) | 2022 – 2024 |

**At PwC** I reviewed client financial statements on audit engagements, joined client meetings in the energy sector, checked documentation against regulatory and engagement requirements, and organized working papers with senior auditors.
**At the n8n internship** I built and tested automated workflows that connect data sources and AI tools.

## Skills

| | |
|---|---|
| **Data & analytics** | SQL · Excel (forecasting, Power Query) · Python (data cleaning) · generative AI · prompt engineering |
| **Software & product** | Flutter (Dart) · TypeScript · PostgreSQL · product requirements (PRD) · UX prototyping · software testing |
| **Tools & methods** | Power BI · Lovable · v0 · n8n · Agile/Scrum · Jira · Git/GitHub · MS Office · Google Workspace |
| **Audit & assurance** | Financial statement review · compliance checks · client communication · working papers |
| **Languages** | Arabic (native) · English (fluent) |

## Education

**The American University in Cairo**: BBA, Management of Information and Communication Technology · 2024 – present · GPA 3.48
**Hayah International Academy**: IB Diploma · 32/45 · 2024
**Certification**: IBM Introduction to Artificial Intelligence

---

<p align="center">
  <b>Let's talk:</b> <a href="mailto:zeinakarim@aucegypt.edu">zeinakarim@aucegypt.edu</a> · <a href="https://www.linkedin.com/in/zeina-karim-741276318">LinkedIn</a> · <a href="Zeina_Ismail_CV.pdf">Download my CV</a> · <a href="Zeina_Ismail_Project_Portfolio.pdf">Project portfolio (PDF)</a>
</p>
