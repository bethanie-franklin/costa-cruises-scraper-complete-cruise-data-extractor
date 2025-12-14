# Costa Cruises Scraper – Complete Cruise Data Extractor
> A production-ready tool for collecting structured Costa Cruises itinerary, pricing, and ship data across multiple regions.
> It helps travel analysts, agencies, and data teams turn fragmented cruise listings into clean, searchable datasets for analysis and decision-making.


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
  If you are looking for <strong>costa-cruises-scraper-complete-cruise-data-extractor</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts comprehensive cruise information from Costa Cruises regional websites and normalizes it into a single, consistent data structure.
It solves the problem of scattered cruise data across countries and currencies, making it easier to compare, analyze, and track cruise offerings at scale.

### Multi-Region Cruise Intelligence
- Supports multiple international Costa Cruises regions with localized currencies
- Captures full itinerary, ship, port, and pricing details
- Allows destination-based filtering for targeted datasets
- Designed for large result sets with configurable performance controls

## Features
| Feature | Description |
|----------|-------------|
| Multi-region support | Collects cruise data from Italy, USA, Germany, Austria, and the UK. |
| Complete cruise profiles | Extracts itineraries, ships, ports, dates, and availability status. |
| Pricing intelligence | Captures prices with correct regional currencies and charges. |
| Destination filtering | Limits results by predefined destination codes. |
| Configurable performance | Adjustable concurrency, retries, batch sizes, and limits. |
| Structured output | Produces normalized, analysis-ready cruise datasets. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| cruiseId | Unique identifier of the cruise. |
| itineraryId | Identifier for the cruise itinerary. |
| title | Public cruise title. |
| description | Detailed cruise description text. |
| shipName | Name of the cruise ship. |
| shipId | Internal identifier for the ship. |
| departurePort | Port of departure with name and code. |
| arrivalPort | Final arrival port with name and code. |
| departureDate | Cruise start date in ISO format. |
| arrivalDate | Cruise end date in ISO format. |
| duration | Duration of the cruise in days or nights. |
| price | Price object including amount and currency. |
| portsOfCall | Ordered list of ports visited during the cruise. |
| availabilityStatus | Current booking availability status. |
| destinationNames | Human-readable destination names. |
| destinationIds | Destination identifiers. |
| serviceCharges | Adult and child service charge details. |
| portCharges | Port charge breakdown by passenger type. |
| mediaAssets | Images related to itinerary, ports, and tiles. |

---
## Example Output

    [
        {
            "cruiseId": "CRZ-98231",
            "itineraryId": "ITN-44590",
            "title": "Mediterranean Escape",
            "shipName": "Costa Toscana",
            "departurePort": {
                "name": "Barcelona",
                "code": "BCN"
            },
            "arrivalPort": {
                "name": "Barcelona",
                "code": "BCN"
            },
            "departureDate": "2025-06-14",
            "arrivalDate": "2025-06-21",
            "duration": "7 nights",
            "price": {
                "amount": "899",
                "currency": "EUR"
            },
            "availabilityStatus": "Available",
            "destinationNames": ["Mediterranean"],
            "portsOfCall": [
                { "name": "Marseille", "day": "2" },
                { "name": "Genoa", "day": "4" }
            ]
        }
    ]

---
## Directory Structure Tree

    costa-cruises-scraper-complete-cruise-data-extractor/
    ├── src/
    │   ├── index.ts
    │   ├── routes/
    │   │   └── cruises.ts
    │   ├── services/
    │   │   ├── cruiseFetcher.ts
    │   │   └── pagination.ts
    │   ├── parsers/
    │   │   ├── itineraryParser.ts
    │   │   └── pricingParser.ts
    │   ├── utils/
    │   │   ├── concurrency.ts
    │   │   └── validators.ts
    │   └── config/
    │       └── defaults.json
    ├── data/
    │   ├── sample-input.json
    │   └── sample-output.json
    ├── package.json
    ├── tsconfig.json
    └── README.md

---
## Use Cases
- **Travel agencies** use it to compare cruise prices and itineraries across regions, so they can offer better packages to clients.
- **Market analysts** use it to track destination trends and seasonal pricing, enabling data-driven strategy planning.
- **Tour operators** rely on it to monitor cruise availability and schedules, reducing manual research time.
- **Developers** integrate the dataset into dashboards or booking tools to power cruise discovery features.

---
## FAQs
**Can I limit the data to specific destinations only?**
Yes, destination codes can be provided as input to return cruises only for selected regions or routes.

**Does it support large result sets?**
It is designed to handle hundreds or thousands of cruise records using batching, retries, and concurrency controls.

**Are prices returned in local currencies?**
Yes, pricing data includes the correct currency for each regional source.

**Is the output suitable for analytics tools?**
The data is normalized and structured, making it easy to load into databases, spreadsheets, or BI platforms.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes up to 500 cruise records per run with stable response times under typical configurations.

**Reliability Metric:** Maintains a high success rate through automatic retries and controlled concurrency.

**Efficiency Metric:** Batch-based dataset writes reduce overhead and improve throughput on large collections.

**Quality Metric:** Delivers consistent, complete cruise profiles with itinerary, pricing, and port data aligned across regions.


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
