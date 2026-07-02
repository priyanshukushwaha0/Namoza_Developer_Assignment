# Namoza Developer Assignment - OrthoNow

This repository contains the deliverables for the Developer - Position 1 (Client Web + Martech) assignment for Namoza.

## Repository Contents

- **Task 1:** `Task_1_GTM_Schema.md` (Contains the GTM event table and JSON snippets)
- **Task 2:** `Task_2_Landing_Page.html` (Contains the vanilla HTML/CSS/JS landing page and the PageSpeed Insights Mobile 90+ screenshot)
- **Task 3:** `Task_3_Integration_design` 

---

## Task 03: End-to-End Integration Design

To build a robust, real-time pipeline between the landing page, HubSpot, and Karix, I recommend an architecture utilizing Google Tag Manager (GTM) for client-side routing and Make.com as the backend middleware. Make.com is chosen over Zapier for its superior error handling and native iterative branching capabilities.

When the form is submitted, the frontend JavaScript pushes the `consultation_form_submitted` event to the dataLayer. GTM immediately intercepts this and fires the Google Ads conversion tag directly in the browser, ensuring zero attribution delay for campaign optimization. Simultaneously, the frontend sends the payload (Name, Phone, Clinic Preference) via an asynchronous POST request to a custom Make.com Webhook.

**The HubSpot Deduplication Challenge**
The critical challenge in this workflow is the CRM data model. HubSpot natively deduplicates records based on email addresses. Because this healthcare lead generation form strictly collects Name and Phone numbers to maximize conversion rates, a standard direct API injection will create massive duplicate records for returning patients.

To solve this, the Make.com scenario first executes a "Search CRM Contacts" API call using the patient's phone number as the query. If a match exists, Make.com routes to an "Update Contact" module, refreshing their Lead Status to 'New Enquiry'. If no match exists, it routes to a "Create Contact" module, mapping the Name, Phone, Clinic Preference, Source ('Google Ads - Consultation Landing Page'), and Lead Status ('New Enquiry').

**WhatsApp SLA, Failures, and Monitoring**
Once the CRM is updated, Make.com triggers an HTTP POST request to the Karix WhatsApp Business API to dispatch the confirmation message.

The single biggest failure point in this web-to-webhook setup is the webhook dropping payloads due to transient server outages or users closing the browser mid-request. My fallback strategy is implementing a `localStorage` queuing script on the frontend. If the initial webhook `fetch` fails, the lead is stored locally, and the browser silently retries the submission in the background until a 200 OK response is received.

Finally, the 2-minute WhatsApp SLA is most likely to break due to Karix API rate limits or invalid phone formats. To monitor and mitigate this, strict 10-digit Regex validation is enforced on the frontend. Additionally, Make.com "Error Handler" modules are attached to the Karix step; if a timeout or API error occurs, it instantly triggers a Slack alert to the Namoza performance team for immediate intervention.
