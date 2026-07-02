# Namoza Developer Assignment - Complete Submission

**Client:** OrthoNow
**Role:** Developer - Position 1 (Client Web + Martech)

---

## Task 01: GTM Event Schema

### 1. Complete GTM Event Schema

Below is the event tracking architecture for OrthoNow to ensure full visibility for the performance marketing team before campaign launch.

| Event Name              | Trigger Type                        | Key Parameters (DataLayer variables)          | GA4 Report / Audience        |
| :---------------------- | :---------------------------------- | :-------------------------------------------- | :--------------------------- |
| `booking_step_complete` | Custom Event (dataLayer push)       | `step_number`, `step_name`, `clinic_location` | Funnel Exploration           |
| `call_now_click`        | Click - Just Links (`tel:`)         | `click_url`, `page_location`, `clinic_id`     | Event Report / Lead Audience |
| `whatsapp_chat_click`   | Click - Just Links (`wa.me`)        | `click_url`, `page_location`, `clinic_id`     | Event Report / Engagement    |
| `guide_downloaded`      | Form Submit / Custom Event          | `file_name`, `lead_phone`, `page_location`    | Event Report / Conversions   |
| `clinic_page_view`      | Page View (URL contains `/clinic/`) | `clinic_name`, `city`, `page_title`           | Pages and Screens            |
| `blog_read`             | Scroll Depth (50%, 90%)             | `percent_scrolled`, `article_title`, `author` | Engagement                   |

### 2. Three-Step Booking Form Funnel Architecture

**Technical Constraint Acknowledgment:** Google Tag Manager cannot natively listen to multi-step DOM changes on a single-page form layout without front-end assistance. The front-end developer must write custom dataLayer pushes into the application code to fire at each successful step completion.

**Step-by-Step Funnel Setup:**

- **Step 1 (Location & Specialty):** Triggered when the user clicks "Next" and validations pass.
- **Step 2 (Details):** Triggered when the user successfully submits their personal details.
- **Step 3 (Confirmation):** Triggered upon final successful API response from the booking system.

**DataLayer JSON Payloads (Front-end implementation):**

```json
// Step 1: Location & Specialty Selected
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  'event': 'booking_step_complete',
  'step_number': 1,
  'step_name': 'location_specialty_selected',
  'clinic_location': '{{clinic_name}}',
  'specialty': '{{specialty_selected}}'
});

// Step 2: Details Entered
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  'event': 'booking_step_complete',
  'step_number': 2,
  'step_name': 'personal_details_entered',
  'clinic_location': '{{clinic_name}}',
  'specialty': '{{specialty_selected}}'
});

// Step 3: Booking Confirmed
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  'event': 'booking_step_complete',
  'step_number': 3,
  'step_name': 'booking_confirmed',
  'clinic_location': '{{clinic_name}}',
  'specialty': '{{specialty_selected}}',
  'transaction_id': '{{unique_booking_id}}'
});
```
