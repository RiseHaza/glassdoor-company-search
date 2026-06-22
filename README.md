[Glassdoor Company Search](https://apify.com/burbn/glassdoor-company-search?fpr=data)

# Glassdoor Company Search Scraper | Glassdoor Company Data API

Search Glassdoor companies by keyword. Extract Glassdoor company data including company ratings, employee reviews, salaries, CEO info, industry, headquarters location, competitors, office locations, company size, revenue, and more. The best Glassdoor company scraper for employer research, competitive analysis, and company intelligence.

## ❓ What is Glassdoor Company Search Scraper?

**Glassdoor Company Search Scraper** is a powerful Apify actor that lets you search and extract company data from **Glassdoor** by keyword. Whether you want to research employers, compare companies, monitor competitor ratings, or collect company data for HR research — this Glassdoor company scraper does it all automatically.

With this Glassdoor company search tool, you can:

- 🔍 **Search Glassdoor companies by keyword** — Enter any company name or keyword to find matching companies
- 🌍 **Search across 20+ Glassdoor domains** — Target companies on region-specific Glassdoor domains (US, UK, India, Germany, etc.)
- ⭐ **Extract comprehensive ratings** — Get overall rating, CEO rating, work-life balance, culture, career opportunities, compensation, management ratings
- 🏢 **Get company details** — Extract industry, headquarters, company size, revenue, founding year, CEO name, office locations
- 📊 **Export structured data** — Download results in JSON, CSV, Excel, XML, and RSS formats

## 🎯 What Data Can You Extract from Glassdoor Companies?

This Glassdoor company scraper extracts the following data for each company:

| Field | Description |
| --- | --- |
| `companyId` | Unique Glassdoor company identifier |
| `name` | Company name |
| `companyLink` | Direct link to Glassdoor company page |
| `rating` | Overall company rating (1-5) |
| `reviewCount` | Total number of employee reviews |
| `salaryCount` | Total number of salary reports |
| `jobCount` | Number of active job listings |
| `headquartersLocation` | Company headquarters location |
| `logo` | Company logo image URL |
| `companySize` | Company size (e.g., 1-50, 201-500, 10000+) |
| `industry` | Industry category |
| `website` | Company website URL |
| `companyType` | Type (Private, Public, Government) |
| `revenue` | Revenue range |
| `yearFounded` | Year the company was founded |
| `ceo` | CEO name |
| `ceoRating` | CEO approval rating |
| `workLifeBalanceRating` | Work-life balance rating |
| `cultureAndValuesRating` | Culture & values rating |
| `careerOpportunitiesRating` | Career opportunities rating |
| `compensationAndBenefitsRating` | Compensation & benefits rating |
| `seniorManagementRating` | Senior management rating |
| `competitors` | List of competitor companies |
| `officeLocations` | List of office locations worldwide |

## 🚀 How to Use Glassdoor Company Search Scraper

### Step 1: Configure Your Search

Enter the company name or keyword you want to search on Glassdoor. For example: `Google`, `Amazon`, `Microsoft`, `Tesla`.

### Step 2: Set Filters (Optional)

| Input | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `query` | String | ✅ Yes | `Google` | Company name or keyword to search |
| `limit` | Integer | ❌ No | `10` | Maximum results to return (1-100) |
| `domain` | String | ❌ No | `www.glassdoor.com` | Glassdoor domain for region-specific results |

### Step 3: Run and Download Results

Click **Start** to run the Glassdoor company scraper. Results are available in JSON, CSV, Excel, XML, and RSS formats.

## 📋 Example Input

```
{
  "query": "Google",
  "limit": 10,
  "domain": "www.glassdoor.com"
}
```

## 📋 Example Output

```
{
  "companyId": 9079,
  "name": "Google",
  "companyLink": "https://www.glassdoor.com/Overview/Working-at-Google-EI_IE9079.11,17.htm",
  "rating": 4.4,
  "reviewCount": 54723,
  "salaryCount": 85000,
  "jobCount": 1200,
  "headquartersLocation": "Mountain View, CA",
  "logo": "https://media.glassdoor.com/sql/9079/google-squarelogo.png",
  "companySize": "10000+ Employees",
  "industry": "Internet & Web Services",
  "website": "https://www.google.com",
  "companyType": "Company - Public",
  "revenue": "$10+ billion (USD)",
  "yearFounded": 1998,
  "ceo": "Sundar Pichai",
  "ceoRating": 0.92,
  "workLifeBalanceRating": 4.2,
  "cultureAndValuesRating": 4.1,
  "careerOpportunitiesRating": 4.0,
  "compensationAndBenefitsRating": 4.5,
  "seniorManagementRating": 3.8,
  "competitors": [
    { "id": 40772, "name": "Facebook" },
    { "id": 1138, "name": "Apple" }
  ],
  "officeLocations": [
    { "city": "Mountain View, CA", "country": "United States" },
    { "city": "New York, NY", "country": "United States" }
  ]
}
```

## 🎨 Dataset Views

The Glassdoor company scraper provides 3 organized dataset views for easy analysis:

| View | Description |
| --- | --- |
| 📊 **Companies Overview** | Company name, rating, industry, headquarters, size, type, review count |
| ⭐ **Ratings Breakdown** | Overall rating, CEO rating, work-life balance, culture, career, compensation |
| 📋 **Company Details** | Website, revenue, founding year, CEO, job count, salary count, logo |

## 💡 Use Cases for Glassdoor Company Search Scraper

- **Employer Research** — Research companies before applying, compare employer ratings and benefits
- **Competitive Analysis** — Compare your company against competitors on Glassdoor ratings and reviews
- **HR & Talent Intelligence** — Monitor employer brand reputation and employee satisfaction across industries
- **Market Research** — Study industry trends, company sizes, revenues, and growth patterns
- **Investment Research** — Analyze company ratings, CEO approval, and employee sentiment for investment decisions
- **Recruitment Intelligence** — Find companies in specific industries and locations for talent sourcing

## 🔧 Tips for Best Results

1. **Use partial names** — The API supports partial matching (e.g., "goo" finds Google, Goo Technologies, etc.)
2. **Increase limit** — Set limit to 100 for comprehensive search results
3. **Use regional domains** — Switch to country-specific Glassdoor domains for localized results
4. **Export in your preferred format** — Download company data in JSON, CSV, or Excel

## 🏷️ Tags

`glassdoor` `glassdoor scraper` `glassdoor company search` `glassdoor api` `glassdoor company data` `glassdoor ratings` `company reviews` `employer research` `company search` `glassdoor crawler` `glassdoor extractor` `company ratings` `ceo ratings` `work life balance` `company intelligence` `employer brand` `hr research` `talent intelligence` `competitive analysis` `company data scraper`

## 🎁 Get $5 Free Apify Credits

New to Apify? [Sign up using this link](https://apify.com/?fpr=free-credits) and get **$5 free credits** to start scraping Glassdoor right away! No credit card required.

## 📞 Support

For questions, feedback, or issues with this Glassdoor company scraper, please contact us through Apify or open an issue.

---

**Happy scraping Glassdoor! 🏢✨**