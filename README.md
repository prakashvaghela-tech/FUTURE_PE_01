# FUTURE_PE_01 – AI Website Copy Generator for Local Businesses

## Project Overview
A reusable prompt‑engineering framework that instantly produces high‑converting, SEO‑friendly website copy for any local business. The demo uses **Bright Smile Dental Clinic**, a modern dental practice in Ahmedabad, Gujarat, India.

## Objective
- Build a **single master prompt** that accepts business‑specific variables.
- Generate ready‑to‑publish copy for the homepage, services page, CTAs, testimonials, FAQs, and SEO meta data.
- Deliver a complete GitHub‑ready repository that showcases the approach and results.

## Business Selected
| Attribute            | Value                                 |
|----------------------|---------------------------------------|
| **Business Name**    | Bright Smile Dental Clinic            |
| **Industry**         | Dental Clinic                         |
| **Location**         | Ahmedabad, Gujarat, India             |
| **Target Audience**  | Families, professionals, children, seniors |
| **Brand Tone**       | Professional, trustworthy, friendly, modern |
| **Primary Goal**     | Increase appointment bookings & build trust |

## AI Tool Used
All copy is generated with **Gemini‑Flash** (or any comparable LLM). The master prompt can be run with ChatGPT, Claude, Gemini, etc.

## Prompt Engineering Strategy
- **Template‑driven**: A single master prompt with clear placeholders (`[[Business Name]]`, `[[Location]]`, …) makes the system reusable.
- **Structure‑first**: The prompt forces the model to output markdown sections in a fixed order, guaranteeing consistency across services.
- **Conversion focus**: Each section ends with a strong CTA, includes benefits‑first language, and avoids generic AI phrasing.
- **SEO layer**: Dedicated instructions generate title, meta description, keywords, and a clean URL slug.

## Folder Structure
```
FUTURE_PE_01/
│── README.md
│── generate_report_pdf.py
│── prompts/
│   └── master_prompt.md
│── outputs/
│   ├── homepage_copy.md
│   ├── services.md
│   ├── cta_sections.md
│   ├── testimonials.md
│   ├── faq.md
│   └── seo_content.md
│── report/
│   ├── project_report.md
│   └── project_report.pdf
```

## Key Features
- **One‑stop master prompt** – generate an entire website copy set with a single call.
- **Industry‑agnostic** – swap out variables to target any local service (plumbers, cafés, gyms, etc.).
- **Conversion‑optimized** – every piece ends with an action‑oriented CTA.
- **SEO‑ready** – meta title, description, keywords, and URL slug are produced automatically.
- **Portfolio‑grade** – ready for a client presentation, a GitHub showcase, or an internship evaluation.

## Results Achieved
- Fully fleshed homepage, services, CTA, testimonial, FAQ, and SEO sections for Bright Smile Dental Clinic.
- Consistent brand voice and tone across all pages.
- All copy is human‑like, benefits‑focused, and ready for immediate publishing.

## Future Improvements
1. **Parameter validation** – add JSON schema to ensure correct variable formats.
2. **Multi‑language support** – generate copy in Gujarati, Hindi, or English.
3. **Dynamic pricing table** – extend the prompt to output a price‑listing section.
4. **Automated deployment** – integrate with a static‑site generator (e.g., Hugo) for one‑click site builds.

---
*Feel free to clone the repository, adjust the placeholders in `prompts/master_prompt.md`, and run the prompt with your preferred LLM to generate copy for any local business.*
