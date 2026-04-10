
# AI-Powered Lead Qualification with Zoho CRM, People Data Labs & Google Gemini

This n8n workflow automatically qualifies inbound leads by enriching Zoho CRM data with **People Data Labs**, evaluating lead quality using **Google Gemini (LLM)**, updating lead status in Zoho CRM, and sending **Gmail notifications** for high-quality leads — enabling real-time, AI-driven sales prioritization without manual review.

---

## ⚡ Quick Start – Implementation Steps

1. Add **Zoho CRM OAuth2 credentials** in n8n.
2. Add your **People Data Labs (PDL) API key**.
3. Add **Google Gemini API credentials**.
4. Add **Gmail OAuth2 credentials** and configure notification recipients.
5. Activate the workflow.
6. Create a test lead in Zoho CRM and observe enrichment, scoring, status update, and email notification.

---

## 📌 What It Does

This workflow acts as an **automated AI lead qualification engine** by:

* Fetching newly created leads from **Zoho CRM** on a scheduled basis.
* Extracting core lead attributes (company, website, email).
* Enriching company data via **People Data Labs**.
* Using **Google Gemini** to:

  * Score lead quality
  * Generate reasoning and summary
* Updating **Lead Status** in Zoho CRM to:

  * `Qualified`
  * `Not Qualified`
* Sending **Gmail alerts** only for qualified leads.

---

## 👥 Who’s It For

Ideal for:

* Sales teams using **Zoho CRM**
* SDR and marketing automation teams
* Agencies qualifying leads at scale
* Businesses with high inbound lead volume
* Teams adopting **AI-assisted CRM workflows**

---

## 🛠 Requirements

You’ll need:

* An **[n8n account](https://n8n.partnerlinks.io/om1efg2qgvwi)** (cloud or self-hosted)
* **Zoho CRM OAuth2 credentials**
* **People Data Labs API key**
* **Google Gemini API credentials**
* **Gmail OAuth2 credentials**
* Zoho CRM lead fields such as:

  * `First_Name`
  * `Last_Name`
  * `Email`
  * `Company`
  * `Website`
  * `Created_Time`
  * `Lead_Status`

---

## ⚙️ How It Works

### 1. Schedule Trigger

* Runs every few minutes (default: 5).
* Calculates a rolling “last run” window to process only new leads.

### 2. Fetch Leads

* Retrieves recent leads from Zoho CRM sorted by creation time.

### 3. Filter New Leads

* Filters leads created since the previous run.

### 4. Website Extraction

* Extracts the lead’s website to enrich company data.

### 5. People Data Labs Enrichment

* Fetches company metadata:

  * Industry
  * Employee count
  * Founded year
  * Company size

### 6. AI Scoring with Google Gemini

* Gemini evaluates the enriched lead and returns:

  * Numerical score
  * Qualification decision
  * Reasoning summary

### 7. Update Zoho CRM

* Updates `Lead_Status` based on score threshold:

  * Qualified
  * Not Qualified

### 8. Gmail Notification

* Sends email alerts only for **Qualified** leads with context.

---

## 🛠 Customization Options

### Score Threshold

* Adjust the IF condition (e.g., `score ≥ 75`) to control qualification sensitivity.

### AI Prompt

* Modify the Gemini prompt to:

  * Change scoring logic
  * Add ICP rules
  * Include firmographic weighting

### Enrichment Logic

* Add filters for:

  * Country
  * Employee range
  * Industry exclusions

### CRM Field Mapping

* Update which Zoho fields are read or written.
* Add AI summaries into CRM notes or custom fields.

### Email Formatting

* Customize subject lines, body content, CC/BCC.
* Include links directly to the Zoho lead record.

---

## ➕ Optional Enhancements

Extend the workflow with:

* **Slack or Microsoft Teams alerts**
* **Google Sheets logging** for audit trails
* **Auto-create Deals** for high-intent leads
* **Lead owner reassignment** based on score
* **CRM tagging** for segmentation
* **Weekly AI lead quality reports**

---

## 📈 Use Case Examples

1. Automated B2B lead qualification
2. Real-time alerts for sales-ready prospects
3. Reduced SDR workload via AI filtering
4. Enriched marketing analytics dashboards
5. Faster follow-ups on high-intent leads

---

## 🧪 Troubleshooting Guide

| Issue                 | Possible Cause                     | Solution                    |
| --------------------- | ---------------------------------- | --------------------------- |
| No new leads detected | Timestamp window mismatch          | Verify last-run logic       |
| No enrichment data    | Missing website or invalid API key | Check PDL credentials       |
| AI output invalid     | Prompt or LLM error                | Test Gemini node output     |
| CRM update fails      | Incorrect Lead ID mapping          | Confirm Zoho ID field       |
| Gmail errors          | OAuth expired                      | Reconnect Gmail credentials |
| No leads qualified    | Threshold too strict               | Lower score cutoff          |

---

## 💬 Need Help?

If you need help with setup, AI prompt tuning, enrichment logic, or scaling this workflow across pipelines, the **WeblineIndia n8n automation team** can assist with:

* AI-powered CRM automations
* Zoho ecosystem integrations
* Lead scoring strategy design
* Production-ready n8n workflows

🚀 Build smarter sales pipelines with AI automation.

