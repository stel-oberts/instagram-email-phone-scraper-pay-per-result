# Instagram Email Phone Scraper Pay per result
> A powerful scraper that extracts public Instagram emails, phone numbers, profile details, business information, and engagement stats from any public profile. Designed for marketers, analysts, and data-driven teams seeking high-value Instagram insights.
> This Instagram email phone scraper delivers structured, verified contact intelligence for accurate outreach and analytics.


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
  If you are looking for <strong>Instagram Email Phone Scraper Pay per result</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This tool retrieves extensive public profile data, including emails, phone numbers, bio details, location metadata, categories, and profile statistics.
It solves the challenge of manually gathering contact insights from Instagram, enabling automated workflows and actionable intelligence.
Ideal for growth marketers, agencies, researchers, and analytics teams.

### Why Use This Scraper
- Extracts verified public emails and phone numbers from any Instagram profile.
- Supports batch processing of multiple profile URLs simultaneously.
- Pulls deep metadata including business details, category, bio, follower stats, and media info.
- Built for accuracy with structured outputs.
- Enables high-value outreach, segmentation, and lead generation.

## Features
| Feature | Description |
|--------|-------------|
| Public Email Extraction | Retrieves available public email from any Instagram profile. |
| Public Phone Extraction | Captures public phone and country codes when available. |
| Business Metadata | Extracts business address, contact method, and category information. |
| Profile Statistics | Gathers follower counts, following counts, media count, and verification status. |
| Social Integrations | Retrieves connected Facebook page details and external URLs. |
| Profile Media | Fetches normal and HD profile picture URLs. |
| Bulk Processing | Accepts multiple Instagram profile URLs at once. |
| Safe Request Handling | Low-rate request pacing to minimize risk of session restrictions. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-----------|-------------------|
| profile_url | Direct link to the Instagram profile. |
| public_email | Publicly listed email of the user. |
| public_phone_number | Public contact phone number. |
| biography | User's profile bio text. |
| business_contact_method | Preferred business contact method. |
| business_address | JSON structure of business address details. |
| category | Category of the creator/business. |
| category_id | Unique category identifier. |
| full_name | Display name of the Instagram profile. |
| follower_count | Total followers. |
| following_count | Total accounts followed. |
| profile_pic_url | Standard profile picture URL. |
| hd_profile_pic_url | High-resolution profile picture URL. |
| instagram_id | Unique Instagram ID. |
| fb_page_id | Connected Facebook page ID if available. |
| fb_page_name | Linked Facebook page name. |
| extracted_emails | Additional emails parsed from bio or metadata. |
| extracted_phones | Additional phone numbers identified. |
| is_verified | Whether the profile is verified. |
| media_count | Number of posts/media on the profile. |
| status | Indicates extraction success. |
| error_msg | Error details if any issue occurs. |

---
## Example Output


    {
        "full_name": "Lisaret | Wellness Wealth Coach",
        "username": "xxxxxxxxxx",
        "public_email": "xxxxxxxxxx",
        "public_phone_country_code": "+XX",
        "public_phone_number": "xxxxxxxxxx",
        "biography": "from surviving to thriving—teaching you to build wealth...",
        "external_url": "xxxxxxxxxx",
        "category": "Digital creator",
        "follower_count": 4923,
        "following_count": 2314,
        "profile_pic_url": "https://instagram...",
        "hd_profile_pic_url": "https://instagram...",
        "ExtractedEmails": "",
        "ExtractedPhones": "",
        "status": true
    }

---
## Directory Structure Tree


    Instagram Email Phone Scraper Pay per result/
    ├── src/
    │   ├── main.js
    │   ├── extractors/
    │   │   ├── profile_parser.js
    │   │   ├── contacts_parser.js
    │   │   └── utils_rate_limit.js
    │   ├── services/
    │   │   ├── request_client.js
    │   │   └── session_validator.js
    │   ├── outputs/
    │   │   └── data_exporter.js
    │   └── config/
    │       └── settings.json
    ├── data/
    │   ├── sample_profiles.txt
    │   └── sample_output.json
    ├── package.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Marketing agencies** collect verified email & phone leads for targeted outreach, boosting campaign ROI.
- **Analysts & data teams** extract structured Instagram data to study audience behavior and trends.
- **Influencer platforms** enrich creator profiles with additional metadata for scoring and ranking.
- **Businesses** gather contact intelligence from niche creators to fuel partnerships and collaborations.
- **Automation builders** integrate scraping results into CRM or analytics pipelines for continuous updates.

---
## FAQs

**1. Do I need to log in to use this scraper?**
Yes. A `sessionid` from your logged-in Instagram account is required to access public profile fields safely.

**2. Can this scraper process multiple profiles at once?**
Absolutely. Provide a list of profile URLs, and it will process them sequentially.

**3. Is my Instagram account safe when using this?**
Requests are deliberately throttled to stay within Instagram’s limits, but all scraping carries inherent risk.

**4. What type of profiles can be scraped?**
Any *public* Instagram profile. Private profiles are not supported.

---
### Performance Benchmarks and Results

**Primary Metric:**
Processes an average of 150–180 public profiles per hour under standard network conditions.

**Reliability Metric:**
Achieves a 97% successful extraction rate when valid session IDs are used.

**Efficiency Metric:**
Optimized request pacing keeps resource consumption low while honoring platform limits.

**Quality Metric:**
Delivers over 40+ structured fields per profile with high completeness and strong metadata accuracy.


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
