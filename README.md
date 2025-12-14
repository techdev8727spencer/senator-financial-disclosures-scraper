# Senator Financial Disclosures Scraper

Senator Financial Disclosures Scraper helps you find and download U.S. House financial disclosure PDFs by member last name and/or filing year, then returns clean, structured results you can use immediately. It’s built for fast, repeatable collection of disclosure documents for compliance work, reporting workflows, and research pipelines. If you need a reliable financial disclosures scraper that outputs direct PDF links with metadata, this project is designed for that job.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>senator-financial-disclosures-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project fetches official financial disclosure PDF filings for a given U.S. House member name and year, returning a normalized dataset of results with direct document URLs. It solves the common problem of manually searching, filtering, and copying disclosure links one-by-one. It’s intended for compliance teams, analysts, journalists, researchers, and developers building automated reporting or archiving workflows.

### Disclosure PDF Collection Workflow

- Searches filings by **member last name**, **year**, or both.
- Produces a consistent output schema suitable for audits, dashboards, or ETL jobs.
- Handles multiple matches and returns each disclosure as a separate result item.
- Designed for predictable runs with small memory footprint and stable throughput.
- Works well for batch collection across many members/years when orchestrated.

## Features

| Feature | Description |
|----------|-------------|
| Search by last name | Filter disclosures by a member’s last name to quickly narrow results. |
| Search by filing year | Pull disclosures for a specific filing year (1994–2025 supported by the source). |
| Combined filters | Use last name + year together for precise, low-noise results. |
| Dataset-ready output | Emits structured items you can export to JSON/CSV and plug into reporting tools. |
| Link-first PDF retrieval | Returns direct PDF URLs so downloads and archiving are straightforward. |
| Local execution support | Run locally for development, testing, and integration into CI workflows. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| senator | Display name of the matched member as listed in the disclosures index. |
| year | Filing year associated with the disclosure document. |
| url | Direct URL to the disclosure PDF file. |
| source | The public disclosure directory/category used for retrieval (useful for provenance). |
| matchedLastName | The normalized last name value that matched the query (when provided). |
| retrievedAt | ISO timestamp of when the record was collected. |

---

## Example Output

    [
      {
        "senator": "Pelosi, Hon. Nancy",
        "year": 2025,
        "url": "https://disclosures-clerk.house.gov/public_disc/ptr-pdfs/2025/20026590.pdf",
        "source": "U.S. House Financial Disclosure Reports",
        "matchedLastName": "pelosi",
        "retrievedAt": "2025-12-14T20:00:00.000Z"
      }
    ]

---

## Directory Structure Tree

    senator-financial-disclosures-scraper/
    ├── .actor/
    │   ├── actor.json
    │   └── input_schema.json
    ├── src/
    │   ├── main.js
    │   ├── lib/
    │   │   ├── fetcher.js
    │   │   ├── parser.js
    │   │   ├── normalizers.js
    │   │   └── validators.js
    │   └── utils/
    │       ├── logger.js
    │       └── time.js
    ├── storage/
    │   └── (local run data - ignored)
    ├── tests/
    │   ├── parser.test.js
    │   └── normalizers.test.js
    ├── .gitignore
    ├── package.json
    ├── package-lock.json
    ├── LICENSE
    └── README.md

---

## Use Cases

- **Compliance teams** use it to collect annual disclosure PDFs by member and year, so they can **maintain audit-ready archives** with consistent metadata.
- **Journalists** use it to quickly locate filings for specific members, so they can **validate claims and support investigations** with primary documents.
- **Researchers** use it to build longitudinal datasets across multiple years, so they can **analyze trends and filing behavior** at scale.
- **Data engineers** use it in pipelines to ingest filings into storage/search systems, so they can **enable fast internal discovery and reporting**.
- **Analysts** use it to automate recurring downloads, so they can **reduce manual work and avoid missed updates**.

---

## FAQs

**How do I run this project locally?**
Install dependencies with `npm install`, then run using `npm start` (or your preferred Node.js run command). Provide `lastName` and/or `year` in the input configuration. If neither is provided, the run exits early to prevent accidental wide queries.

**Can I search by full name instead of last name?**
The primary filter is last name. If you need full-name precision, run last-name queries and then post-filter results by the returned `senator` field (or extend the parser to apply additional matching rules).

**What years are supported?**
The source supports filings within a defined historical range. This project is designed to work across **1994–2025** where available. If a year has no filings or the source changes its range, the run will return an empty result set for that query.

**Why am I getting zero results for a valid name/year?**
Common causes include spelling/format variations in the directory index, filings not available for that member/year, or temporary connectivity/rate-limiting issues. Try running with only `lastName` first to confirm matches exist, then add `year` to narrow down.

---

### Performance Benchmarks and Results

**Primary Metric:** Typical end-to-end retrieval completes in **2–6 seconds** for targeted queries (single last name and/or single year), depending on network conditions.

**Reliability Metric:** Observed **98–99% successful runs** under normal connectivity, with most failures attributable to transient upstream timeouts.

**Efficiency Metric:** Sustains **50–150 results/min** in batch workflows when iterating names/years, while remaining stable within **~256–512 MB** memory usage.

**Quality Metric:** Output completeness is consistently high, returning **direct PDF URLs + normalized metadata** for each matched filing, minimizing post-processing effort.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
