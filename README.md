# Demo - Job Lead Generator

## Overview

This automation is a **full job lead generation pipeline** that takes a job title and location, scrapes matching jobs from both LinkedIn and Indeed, classifies each listing using AI to ensure relevance, finds hiring managers and recruiters at those companies via Apollo, enriches their contact details, and saves everything to a shared Google Sheet. It accepts requests via webhook (designed for a frontend app) and returns the sheet link when done.

## How It Works

```
Webhook -> Set Parameters -> Create Sheet -> Scrape LinkedIn + Indeed in Parallel -> AI Classify Jobs -> AI Find Company Domains -> Apollo People Search -> Enrich Contacts -> Merge with Job Data -> Save to Sheet -> Return Link
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Webhook\nJob search request"] --> B["Set Parameters\nMap experience level"]
    B --> C["Create Google Sheet"]
    C --> D["LinkedIn Scrape\nvia Apify"]
    C --> E["Indeed Scrape\nvia Apify"]
    D --> F["Merge Job Listings"]
    E --> F
    F --> G["AI Agent\nClassify job relevance"]
    G --> H{"Relevant?"}
    H -- "Yes" --> I["AI Agent + Tavily\nFind company domains"]
    I --> J["Apollo\nPeople Search"]
    J --> K["Apollo\nEnrich Contacts"]
    K --> L["Merge Leads + Jobs"]
    L --> M["Google Sheets\nAppend results"]
    M --> N["Return Sheet Link"]

    style A fill:#1B3A4B,color:#fff
    style D fill:#2C5F7C,color:#fff
    style E fill:#2C5F7C,color:#fff
    style G fill:#3D5A80,color:#fff
    style I fill:#3D5A80,color:#fff
    style J fill:#2C5F7C,color:#fff
    style M fill:#1B3A4B,color:#fff
    style N fill:#274C36,color:#fff
```

### Workflow Steps

1. **Webhook** - Receives job search parameters (job title, location, experience level, jobs per platform) from a frontend app.
2. **Set Parameters** - Maps experience level text to LinkedIn's numeric codes.
3. **Create Spreadsheet** - Creates a new Google Sheet named after the company, shares it publicly.
4. **LinkedIn Scrape** - Uses Apify's Rapid LinkedIn Scraper to find matching job listings.
5. **Indeed Scrape** - Uses AI to format the location for Indeed's search, then scrapes via Apify.
6. **Merge** - Combines results from both platforms.
7. **AI Job Classification** - GPT-4.1-mini evaluates each listing against the target job title, passing relevant ones and filtering out mismatches.
8. **AI Domain Lookup** - For passing jobs, uses Tavily search + GPT-4.1-mini to find each company's domain.
9. **Apollo People Search** - Builds a search targeting hiring managers, recruiters, and talent acquisition leaders at those companies.
10. **People Enrich** - Enriches each contact with email, LinkedIn URL, and company details.
11. **Merge Leads + Jobs** - SQL-joins enriched contacts with their corresponding job listings by company name.
12. **Save to Sheet** - Appends all data, removes duplicates, cleans up extra columns.
13. **Return Response** - Sends back the Google Sheet link and lead count to the frontend.

## Integrations

- **Apify** - LinkedIn and Indeed job scraping
- **OpenAI (GPT-4.1-mini)** - Job classification and location formatting
- **Tavily** - Web search for company domains
- **Apollo.io** - People search and contact enrichment
- **Google Sheets** - Output storage
- **Google Drive** - Sheet sharing

## Setup

1. Import `Demo.json` into your n8n instance.
2. Update credentials for Apify, OpenAI, Tavily, Apollo, Google Sheets, and Google Drive.
3. Activate the workflow and send a POST request to the webhook with job search parameters.
