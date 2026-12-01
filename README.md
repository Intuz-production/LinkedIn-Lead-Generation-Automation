# Automate LinkedIn profile research & email outreach with Apify, Gemini & Sheets

Enrich LinkedIn leads with Apify career data, then draft Gemini-personalized outreach emails into Google Sheets. Research to campaign-ready drafts, automatically.

**Import this workflow:** [n8n.io template](https://n8n.io/workflows/8012-automate-linkedin-profile-research-and-email-outreach-with-apify-gemini-and-sheets/) · [workflow.json](workflow.json)  
**Built by [Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)**, n8n Creator. Need it customized? [Talk to us](https://www.intuz.com/get-started/).

![Automate LinkedIn profile research & email outreach with Apify, Gemini & Sheets workflow in the n8n editor](workflow-canvas.png)

This n8n template from Intuz provides a complete and automated solution for deep-dive lead research and hyper-personalized email generation.

It transforms a basic list of LinkedIn profiles into a campaign-ready database by first enriching contacts with detailed career data and then using AI to craft unique, context-aware emails based on each individual’s professional journey.

## Who’s this workflow for?

- Sales Development Representatives (SDRs)
- Account Executives (AEs)
- B2B Marketers & Growth Hackers
- Recruiters & Talent Acquisition Specialists
- Startup Founders

## How it works

1. **Scheduled Data Fetch:** The workflow runs automatically on a schedule, fetching a list of leads (containing LinkedIn URLs) from a Google Sheet.

2. **Enrich Profiles with Apify:** For each lead that hasn’t been processed, it uses an Apify actor to scrape their LinkedIn profile, extracting key information like their “About” section and detailed work experience.

3. **Update Central Database:** The scraped career history is saved back into a “Profile Data” column in the original Google Sheet, creating a rich, centralized lead profile.

4. **AI Email Personalization:** The workflow sends the complete, enriched profile data to a Google Gemini AI model via LangChain, using a sophisticated prompt that instructs it to act as an expert B2B copywriter.

5. **Craft a Unique Hook:** The AI analyzes the lead’s entire career journey to find unique “nuggets”—like long tenure, specific achievements, or unusual career paths—and uses them to write a compelling opening line.

6. **Save the Final Email Draft:** The AI-generated subject line and personalized email body are saved back into the Google Sheet, leaving you with a ready-to-send, hyper-personalized outreach campaign.

## Setup Instructions

### 1. Google Sheets Setup

- Connect your Google Sheets account to n8n.
- In all three Google Sheets nodes, select your credentials and update the Document ID and Sheet Name to match your lead list.
- Populate your sheet with initial lead data, including at least their LinkedIn URL.

### 2. Apify Connection

- Connect your Apify account in the **Runs Profile Extraction Actor** node.

### 3. Google Gemini AI Connection

- Connect your Google Gemini (PaLM) API account in the **Google Gemini Chat Model** node.

### 4. Configure the Schedule

- In the **Schedule Trigger** node, set the interval for how often you want the workflow to run and process new leads.

### 5. Activate Workflow

- Save the workflow and toggle the **Active** switch to ON. Your automated research and personalization engine is now active.

## Key Requirements to Use This Template

- **n8n Instance:** An active n8n account (Cloud or self-hosted).
- **Google Account & Sheet:** A pre-made Google Sheet with columns for First Name, Last Name, LinkedIn, Profile Data, Subject, and Email Body.
- **Apify Account:** An active Apify account with a plan that supports the LinkedIn Profile Scraper actor.
- **Google Gemini AI Account:** A Google Cloud account with the Vertex AI API (for Gemini models) enabled and an associated API Key.

## FAQ

**Is this template free to use?**
Yes. It's an open-source n8n workflow published by Intuz — copy the workflow JSON from this repo and import it into your own n8n instance at no cost.

**Do I need a paid n8n plan to run this?**
No. It runs on n8n's free self-hosted Community Edition or on n8n Cloud. You'll need your own credentials for Apify, Google Gemini, and Google Sheets, not a specific n8n pricing tier.

**Does it send the emails automatically?**
No. It scrapes LinkedIn profiles with Apify, drafts a Gemini-personalized subject and body, and writes them back to Google Sheets for you to review and send.

## Related n8n templates from Intuz

- [Automate lead gen & email outreach with Apify, Apollo.io, GPT-4 & Google Sheets](https://github.com/Intuz-production/AI-Lead-Generation-Automation)
- [Automate AI Upwork proposal generation with Apify, Google Gemini & Sheets](https://github.com/Intuz-production/Upwork-proposal-generation-automation)
- [Automate cold outreach with email personalization using Gemini and Google Sheets](https://github.com/Intuz-production/Personalized-Sales-Outreach-Automation-with-AI)

[See all of Intuz's free n8n templates](https://www.intuz.com/n8n-workflow-automation-templates/)

## About Intuz

<p align="center">
  <img alt="Intuz: your automation partner, one workflow at a time" src="https://github.com/user-attachments/assets/210f97fc-0fce-404a-b647-7dfe1302cd37" />
</p>

Intuz is a USA-based AI & workflow automation company with 16+ years of experience building custom AI-enabled workflow automations for SMBs and Enterprises, specializing in agentic AI, LLM integrations, and CRM/ERP sync across Healthcare, FinTech, eCommerce, Manufacturing, and Real Estate.

- [Free n8n workflow templates from Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)
- [Intuz on n8n.io](https://n8n.io/creators/intuz/)
- [Workflow automation services](https://www.intuz.com/workflow-automation-services/)
- [AI consulting company](https://www.intuz.com/ai-transformation-services/)
- [Try n8n Cloud](https://n8n.partnerlinks.io/intuz)
- Email: [getstarted@intuz.com](mailto:getstarted@intuz.com)
- LinkedIn: [linkedin.com/company/intuz](https://www.linkedin.com/company/intuz/)

## Need a custom workflow?

[Talk to Intuz about a custom n8n or AI workflow](https://www.intuz.com/get-started/)
