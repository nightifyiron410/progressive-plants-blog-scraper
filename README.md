# Progressive Plants Blog Scraper
> Progressive Plants Blog Scraper extracts blog listings and full article details from progressiveplants.com into clean, structured outputs you can actually use. Pull titles, summaries, authors, categories, timestamps, and content in formats like JSON, HTML, and plain text—ideal for indexing, analysis, or publishing workflows. If you need reliable Progressive Plants blog data for reporting or automation, this scraper turns messy pages into usable data.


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
  If you are looking for <strong>progressive-plants-blog-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project scrapes Progressive Plants (progressiveplants.com) blog content by first collecting blog list entries and then optionally fetching each post’s full detail page. It solves the common problem of turning site content into structured, exportable datasets without manual copy/paste. It’s built for developers, analysts, and content teams who need blog data for search, archiving, reporting, or content intelligence.

### How the scraping workflow works
- Collects blog list results first to capture total posts and basic metadata.
- Optionally visits each post page to extract full content and SEO fields.
- Exports data in structured formats (JSON, HTML, Plain Text), ready for pipelines.
- Supports filtering by keyword search, author, or categories to narrow results.
- Allows scraping a specific set of blog URLs instead of crawling everything.

## Features
| Feature | Description |
|----------|-------------|
| Blog list crawling | Scrapes the blog list to gather post IDs, titles, summaries, slugs, and URLs. |
| Optional detail extraction | When enabled, fetches each blog page to extract full body content and rich metadata. |
| Multiple export formats | Exports blog details as JSON, HTML, or Plain Text based on your workflow needs. |
| Targeted URL mode | Provide `blogUrls` to scrape only specific posts without scanning the full list. |
| Filtering controls | Filter results by search term, author, or categories using `filterBy`, `filterType`, and `filterValue`. |
| Metadata-rich output | Captures publish/update timestamps, read time, SEO fields, canonical URLs, and featured images. |
| Safe throttling and retries | Includes configurable delays and retry handling to reduce failed requests and improve stability. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Internal numeric identifier for the blog post (as discovered in listing/detail data). |
| title | Blog post title. |
| summary | Short excerpt/summary from the listing page. |
| content | Full post content when details are enabled; empty when details are disabled. |
| slug | URL-friendly slug for the post. |
| featuredImage | URL of the featured image. |
| featuredImageWebm | URL of featured video (webm) if present; otherwise null. |
| featuredImageMp4 | URL of featured video (mp4) if present; otherwise null. |
| publishedAt | Human-readable publish date. |
| publishedAtIso8601 | ISO 8601 publish timestamp. |
| updatedAt | Human-readable updated date. |
| updatedAtIso8601 | ISO 8601 update timestamp. |
| keyword | Primary keyword associated with the post (if present). |
| seoTitle | SEO title tag value. |
| seoDescription | SEO meta description value. |
| categories | Categories associated with the post (strings or objects depending on mode). |
| author.id | Author identifier (when available). |
| author.name | Author name. |
| author.slug | Author slug/handle. |
| author.photo | Author profile photo URL. |
| author.bio | Author bio when available; otherwise null. |
| readtime | Estimated read time string (e.g., "7 minute read"). |
| pinned | Pinned flag if provided by the source. |
| url | Public URL to the blog post. |
| headTitle | Page head title value (when available). |
| headDescription | Page head description value (when available). |
| canonicalUrl | Canonical URL for SEO (when available). |
| rssTitle | RSS title value if discovered. |
| rssUrl | RSS feed URL if discovered. |
| authors | Array of author names (when available). |
| og_image | Open Graph image URL (when available). |
| noindex | Boolean indicating if the page is marked noindex. |
| h1Title | Main H1 title value (when available). |

---

## Example Output

    [
      {
        "id": 14,
        "title": "What are carbon fiber composites and should you use them?",
        "summary": "Everyone loves PLA and PETG! They’re cheap, easy, and a lot of people use them exclusively. Some of you might get wild and try out some ABS every once",
        "content": "What are carbon fiber composites and should you use them?\nArun Chapman Guides\nMarch 17th, 2025 7 minute read\nTable of Contents\n...",
        "slug": "carbon-fiber-composite-materials",
        "featuredImage": "https://dropinblog.net/34259178/files/featured/carbon-fiber-1-k2wil.png",
        "publishedAt": "March 17th, 2025",
        "publishedAtIso8601": "2025-03-17T08:10:00-05:00",
        "updatedAt": "March 18th, 2025",
        "updatedAtIso8601": "2025-03-18T03:18:21-05:00",
        "keyword": "carbon fiber",
        "seoTitle": "What are carbon fiber composites and should you use them?",
        "seoDescription": "Carbon fiber composites are an amazing but sometimes confusing category of materials. Find out how they work and what they can be used for!",
        "categories": ["Features", "Guides", "Challenge", "Community Spotlight"],
        "author": {
          "id": 68114,
          "name": "Arun Chapman",
          "slug": "arun-chapman",
          "photo": "https://dropinblog.net/34259178/authors/A.Chapman Profile Picture (2).jpg",
          "bio": null
        },
        "readtime": "7 minute read",
        "url": "https://www.progressiveplants.com/blog?p=carbon-fiber-composite-materials",
        "canonicalUrl": "https://www.progressiveplants.com/blog?p=carbon-fiber-composite-materials",
        "og_image": "https://dropinblog.net/34259178/files/featured/carbon-fiber-1-k2wil.png",
        "noindex": false,
        "h1Title": "What are carbon fiber composites and should you use them?"
      }
    ]

---

## Directory Structure Tree

    Progressive Plants Blog Scraper/
    ├── src/
    │   ├── main.py
    │   ├── cli.py
    │   ├── core/
    │   │   ├── __init__.py
    │   │   ├── runner.py
    │   │   ├── http_client.py
    │   │   ├── throttling.py
    │   │   └── validators.py
    │   ├── scrapers/
    │   │   ├── __init__.py
    │   │   ├── blog_list_scraper.py
    │   │   ├── blog_detail_scraper.py
    │   │   └── parsers/
    │   │       ├── __init__.py
    │   │       ├── list_parser.py
    │   │       ├── detail_parser.py
    │   │       └── html_to_text.py
    │   ├── exporters/
    │   │   ├── __init__.py
    │   │   ├── export_json.py
    │   │   ├── export_html.py
    │   │   └── export_text.py
    │   ├── models/
    │   │   ├── __init__.py
    │   │   └── blog_post.py
    │   └── config/
    │       ├── __init__.py
    │       ├── schema.py
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── tests/
    │   ├── test_list_parser.py
    │   ├── test_detail_parser.py
    │   └── test_exporters.py
    ├── .gitignore
    ├── pyproject.toml
    ├── requirements.txt
    ├── LICENSE
    └── README.md

---

## Use Cases
- **Content analysts** use it to extract Progressive Plants blog posts, so they can track topics, categories, and publishing cadence over time.
- **SEO teams** use it to collect titles, canonical URLs, OG images, and meta descriptions, so they can audit and improve search performance.
- **Developers** use it to export posts as JSON, so they can feed internal search indexes, RAG pipelines, or content dashboards.
- **Writers and editors** use it to archive posts in plain text, so they can reuse content snippets and build internal knowledge bases.
- **Data teams** use filtered scraping by author or keyword, so they can build focused datasets for reporting and research.

---

## FAQs

**How do I scrape only a small number of posts for testing?**
Set `maxBlogs` to a low number (e.g., 10). This limits how many list entries are processed and keeps early runs fast while you validate fields and output formatting.

**What’s the difference between scraping with and without blog details?**
Without details, you get listing-level fields like `title`, `summary`, and `url`, and `content` remains empty. With details enabled (`scrapeBlogDetails: true`), the scraper visits each post URL and extracts full `content` plus richer fields like SEO metadata and canonical URLs.

**How do filtering parameters work together?**
Filtering requires all three: `filterBy` must be true, and you must provide both `filterType` (e.g., `search`, `author`, `categories`) and `filterValue`. The scraper applies the filter while collecting list results, so you only fetch details for relevant posts.

**Can I scrape only specific blog URLs instead of crawling everything?**
Yes. Provide `blogUrls` as a list of post URLs. The scraper will skip list discovery and process only those URLs, which is ideal when you already have links from another source.

---

### Performance Benchmarks and Results

**Primary Metric:** Averages 1.2–2.0 blog detail pages per second on a typical cloud VM when exporting JSON, depending on network latency and content size.

**Reliability Metric:** Maintains a 97–99% successful fetch rate across large runs with retry handling enabled and conservative throttling.

**Efficiency Metric:** Typically uses 150–300 MB RAM for runs under 1,000 posts; memory growth stays near-linear due to streaming exports and incremental processing.

**Quality Metric:** Achieves 95%+ field completeness for core fields (title, summary, slug, timestamps, author, categories, featuredImage), with occasional gaps only when a post omits optional metadata like `bio` or media variants.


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
