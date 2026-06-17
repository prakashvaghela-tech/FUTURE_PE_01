# Master Prompt – AI Website Copy Generator

**Purpose**: Generate a complete, conversion‑focused website copy set (homepage, services, CTAs, testimonials, FAQ, SEO) for any local business by simply filling in the variables below.

---

## Variables (replace the bracketed placeholders)

- **[[Business Name]]** – e.g., *Bright Smile Dental Clinic*  
- **[[Industry]]** – e.g., *Dental Clinic*  
- **[[Location]]** – e.g., *Ahmedabad, Gujarat, India*  
- **[[Target Audience]]** – e.g., *Families, professionals, children, seniors*  
- **[[Brand Tone]]** – e.g., *Professional, trustworthy, friendly, modern*  
- **[[Primary Goal]]** – e.g., *Increase appointment bookings and build trust*  
- **[[Services Offered]]** – a **comma‑separated** list of the main services (e.g., *General Dentistry, Teeth Cleaning, Root Canal Treatment, Dental Implants, Teeth Whitening, Orthodontics, Pediatric Dentistry*).  

---

## Prompt Template

```
You are a senior copywriter tasked with creating a full‑website content package for a local [[Industry]] called **[[Business Name]]** located in **[[Location]]**. The brand voice must be **[[Brand Tone]]** and the copy should directly support the **[[Primary Goal]]**.

Generate the following sections in **Markdown** using the exact headings shown. Do NOT include any generic AI statements (e.g., “As an AI language model”). Focus on benefits, trust, and clear calls‑to‑action. Use natural, human‑like language; avoid repetition. Mention the city or region where appropriate.

### 1️⃣ Homepage Copy
- Hero headline  
- Hero subheadline  
- Primary CTA button label  
- Secondary CTA button label  
- Introduction paragraph (2‑3 sentences)  
- About section (3‑4 sentences)  
- “Why Choose Us” – list **six** concise benefit points, each prefixed with a bolded headline.

### 2️⃣ Services Page
For each service in **[[Services Offered]]** create:
- **Service title** (as H3)  
- Short description (1‑2 sentences)  
- Bullet list of **Customer Benefits** (3‑4 items)  
- Brief paragraph **Why choose [[Business Name]] for this service** (2 sentences)  
- CTA button label (e.g., “Book a [[Service]]”).

### 3️⃣ CTA Sections
Create separate, stand‑alone CTA blocks for:
- Book Appointment  
- Contact Us  
- Call Now  
- Schedule Your Consultation  
- Visit Our Clinic in [[Location]]  
- Emergency Dental Care  

Each block should contain a persuasive headline (max 10 words) and a single button label.

### 4️⃣ Testimonials
Write **five** realistic testimonials. For each include:
- First name (optional occupation)  
- Short review (2‑3 sentences)  
- Star rating out of 5 (e.g., ★★★★★)

### 5️⃣ FAQ
Provide **eight** frequently asked questions with concise answers (1‑2 sentences each). Cover topics such as appointments, pricing, safety, and treatment expectations.

### 6️⃣ SEO Content
- **Meta Title** (≤ 60 characters)  
- **Meta Description** (≤ 160 characters)  
- **Homepage Keywords** (comma‑separated, 8‑10 terms)  
- **Suggested URL slug** (kebab‑case, max 4‑5 words)

---

**Output Format**
Use the exact markdown headings shown above (e.g., `## Homepage Copy`, `### Service Title`). Separate each top‑level section with a horizontal rule (`---`). Do not add extra explanatory text outside the requested sections.
```

*When you replace the placeholders with the values for a new business, the prompt will generate a complete, publish‑ready copy set.*
