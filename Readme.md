# AI‑Powered Lead Qualification with Zoho CRM, People Data Labs and Google Gemini

This workflow automatically checks Zoho CRM for new leads every few minutes, enriches them with People Data Labs data, uses **Google Gemini (LLM)** to evaluate lead quality, updates the lead status in Zoho CRM as _Qualified_ or _Not Qualified_, and sends Gmail notifications for qualified leads — giving sales teams real‑time, AI‑driven lead qualification without manual review. :contentReference[oaicite:1]{index=1}

---

## ⚡ Quick Start – Implementation Steps

1. Add **Zoho CRM OAuth2** credentials in n8n. :contentReference[oaicite:2]{index=2}
2. Add your **People Data Labs API key**. :contentReference[oaicite:3]{index=3}
3. Add your **Google Gemini API credentials** (PaLM or equivalent). :contentReference[oaicite:4]{index=4}
4. Add **Gmail OAuth2 credentials** and set the recipient email for notifications. :contentReference[oaicite:5]{index=5}
5. Activate the workflow. :contentReference[oaicite:6]{index=6}
6. Create a test lead in Zoho CRM → watch enrichment → scoring → status update → email notification flow. :contentReference[oaicite:7]{index=7}

---

## 📌 What It Does

This workflow serves as an **automated, AI‑powered lead qualification engine** by:

- Periodically fetching newly created leads from **Zoho CRM**. :contentReference[oaicite:8]{index=8}
- Extracting key fields and enriching the lead using **People Data Labs** (company size, industry, etc.). :contentReference[oaicite:9]{index=9}
- Using **Google Gemini** to generate an AI score and reasoning. :contentReference[oaicite:10]{index=10}
- Updating the lead’s **Lead_Status** in Zoho CRM to _Qualified_ or _Not Qualified_ based on a threshold. :contentReference[oaicite:11]{index=11}
- Sending out **Gmail notifications** only for qualified leads to alert the sales team. :contentReference[oaicite:12]{index=12}

---

## 👥 Who’s It For

This workflow is ideal for:

- Sales teams using **Zoho CRM** who want automated lead scoring. :contentReference[oaicite:13]{index=13}
- SDR and marketing automation teams. :contentReference[oaicite:14]{index=14}
- Agencies performing lead pre‑qualification at scale. :contentReference[oaicite:15]{index=15}
- Businesses with high inbound lead volume requiring AI assistance. :contentReference[oaicite:16]{index=16}
- Anyone wanting to integrate AI‑driven qualification into CRM workflows. :contentReference[oaicite:17]{index=17}

---

## 🛠 Requirements

To use this workflow, you’ll need:

- An **n8n instance** (cloud or self‑hosted). :contentReference[oaicite:18]{index=18}
- **Zoho CRM OAuth2 credentials**. :contentReference[oaicite:19]{index=19}
- **People Data Labs API key**. :contentReference[oaicite:20]{index=20}
- **Google Gemini API credentials**. :contentReference[oaicite:21]{index=21}
- **Gmail OAuth2 credentials**. :contentReference[oaicite:22]{index=22}
- Zoho custom fields such as `Company`, `Email`, `First_Name`, `Last_Name`, `Created_Time`, `Lead_Status`. :contentReference[oaicite:23]{index=23}

---

## ⚙️ How It Works & Setup Steps

### 1. Schedule Trigger

A **Schedule Trigger** node runs the workflow every 5 minutes (adjustable). It computes a _last run_ timestamp window to process only new leads. :contentReference[oaicite:24]{index=24}

### 2. Fetch Leads from Zoho CRM

All leads are retrieved from Zoho CRM, typically sorted by creation time. :contentReference[oaicite:25]{index=25}

### 3. Filter Newly Created Leads

Leads created since the last run are selected for processing. :contentReference[oaicite:26]{index=26}

### 4. Extract Website Field

The workflow extracts the `website` field to use as a parameter for enrichment via People Data Labs. :contentReference[oaicite:27]{index=27}

### 5. Enrich via People Data Labs

A **HTTP Request** node or dedicated PDL node enriches the lead with company metadata (size, industry, year founded, etc.). :contentReference[oaicite:28]{index=28}

### 6. Score Using Google Gemini

The enriched record is passed to **Google Gemini** (LLM Chain) which outputs structured JSON containing a score, summary, and rationale. :contentReference[oaicite:29]{index=29}

### 7. Update Lead Status

An **IF node** evaluates the AI score (e.g., >80 → _Qualified_, else _Not Qualified_) and updates the lead status back in Zoho CRM. :contentReference[oaicite:30]{index=30}

### 8. Notify via Gmail

For _Qualified_ leads, a **Gmail node** sends a notification email to your configured address with lead context. :contentReference[oaicite:31]{index=31}

---

## 🛠 How to Customize

### Score Threshold

- Update the IF node condition to adjust the qualification threshold (e.g., score ≥ 75). :contentReference[oaicite:32]{index=32}

### Email Settings

- Change recipients, subject lines, and body content in the **Gmail** node. :contentReference[oaicite:33]{index=33}

### AI Prompt Customization

- Edit the prompt within the **Google Gemini node** to refine scoring logic or include extra fields. :contentReference[oaicite:34]{index=34}

### Enrichment Parameters

- Modify People Data Labs parameters (e.g., add filters for HQ country or employee count). :contentReference[oaicite:35]{index=35}

### CRM Field Mapping

- Change which Zoho fields are extracted, updated, or mapped back to CRM. :contentReference[oaicite:36]{index=36}

---

## ➕ Add‑Ons

You can enhance this workflow with:

- **Slack notifications** for qualified leads. :contentReference[oaicite:37]{index=37}
- **Google Sheets logging** for audit trails. :contentReference[oaicite:38]{index=38}
- **Auto‑create Deals in Zoho** for higher‑intent prospects. :contentReference[oaicite:39]{index=39}
- **Add CRM notes with enrichment summary**. :contentReference[oaicite:40]{index=40}
- **Reassign lead owners based on score**. :contentReference[oaicite:41]{index=41}
- **CRM tagging** for segmented pipelines. :contentReference[oaicite:42]{index=42}

---

## 📈 Use Case Examples

1. Automated B2B lead scoring to prioritize follow‑up. :contentReference[oaicite:43]{index=43}
2. Real‑time notifications for high‑intent leads. :contentReference[oaicite:44]{index=44}
3. CRM hygiene automation to reduce manual qualification. :contentReference[oaicite:45]{index=45}
4. Enriched lead analytics for marketing dashboards. :contentReference[oaicite:46]{index=46}
5. SDR productivity boost by focusing only on _Qualified_ leads. :contentReference[oaicite:47]{index=47}

---

## 🧪 Troubleshooting Guide

| **Issue**             | **Possible Cause**                 | **Solution**                          |
| --------------------- | ---------------------------------- | ------------------------------------- | --------------------------------------- |
| No new leads detected | Timestamp filter mismatch          | Validate last run time calculation    |
| No enrichment data    | Missing website / invalid API key  | Check PDL credentials & website field |
| AI output invalid     | Prompt overwritten / LLM error     | Restore original prompt & test LLM    |
| CRM update fails      | Incorrect lead ID mapping          | Confirm Zoho lead ID field            |
| Gmail errors          | OAuth expired / wrong email config | Reconnect Gmail credentials           |
| No qualified leads    | Score threshold too strict         | Lower IF threshold in score condition | :contentReference[oaicite:48]{index=48} |

---

## 💬 Need Help?

If you need assistance with workflow setup, advanced customization, AI prompt tuning, or automations integrated into your Zoho CRM ecosystem, **WeblineIndia** can help with professional n8n support and tailored solutions. :contentReference[oaicite:49]{index=49}

---

📥 _Want this as a downloadable `README.md` file? Just say “generate file.”_
::contentReference[oaicite:50]{index=50}
