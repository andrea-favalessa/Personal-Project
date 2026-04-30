# Newsletter Automation Workflow

## Overview
This n8n workflow automates the process of monitoring RSS feeds for relevant startup articles, extracting key information, and generating AI-powered VC analysis reports.

**Polling Interval**: Every 4 hours (`0 */4 * * *`)

## RSS Feed Sources
1. **tech.eu** - European tech news
2. **techfundingnews.com** - Tech funding announcements
3. **siliconcanals.com** - European startup coverage

## Workflow Steps

### 1. **RSS Feed Triggers** (Multiple sources)
- Polls 3 RSS feeds every 4 hours
- Extracts: title, link, publish date, content snippet

### 2. **Data Normalization**
Each feed is processed through a Code node to standardize the data format:
- `title` - Article title
- `link` - Article URL
- `pubDate` - Publication date
- `text` - Article content/snippet
- `source` - Feed source identifier

### 3. **Content Filter**
Filters articles by keywords (OR logic - matches any):
- `manufacturing`
- `industrial`
- `predictive maintenance`
- `factory`
- `robot`
- `MES` (Manufacturing Execution System)
- `deep tech`
- `digital twin`

### 4. **Duplicate Check**
Checks Google Sheets to prevent duplicate processing:
- Looks up article link in the spreadsheet
- Only proceeds if article is new

### 5. **AI Data Extraction** (Groq API - LLaMA 3.3 70B)
Extracts structured data from article content:
- **round** - Funding round (e.g., "Series A")
- **capital_raised** - Amount raised (e.g., "€15M")
- **investors** - List of investors
- **sector** - Industry/sector
- **country** - Startup location
- **market_summary** - 1-sentence market overview
- **traction_signals** - Key growth indicators
- **startup_name** - Company name
- **team_notes** - Founder/team information

### 6. **Data Storage**
**Google Sheets**: Appends a new row with:
- `startup_name`
- `link` (article URL)
- `data_aggiunta` (timestamp)

### 7. **Email Notification**
Sends an email alert with:
- Startup name
- Article link
- Publication date
- Links to research resources (Crunchbase, LinkedIn)

### 8. **Notion Database Integration**
Creates a new database page with extracted data:
- Article link
- Status: "to analyze"
- Round, capital raised, investors
- Market and traction notes
- Team information
- Sector and country

### 9. **AI-Powered Article Generation** (Groq API)
Generates a comprehensive VC analysis article with sections:
1. **Snapshot** - Quick overview
2. **Problem** - Market pain point addressed
3. **Team** - Founder/team analysis
4. **Market** - Market size and opportunity
5. **Product & Differentiation** - What makes them unique
6. **Traction** - Growth signals and KPIs
7. **Macro & Geopolitical Context** - Broader implications
8. **VC Verdict** - Investment perspective

### 10. **Notion Article Publishing**
Splits the generated article into sections and appends blocks to the Notion page.

## Credentials Required

### Google Sheets OAuth2
- Create a Google Cloud project with Sheets API enabled
- Set up OAuth2 credentials
- Authorize n8n to access your Google Sheets

### Gmail OAuth2
- Enable Gmail API in Google Cloud
- Set up OAuth2 credentials
- Authorize n8n to send emails

### Notion API
- Create a Notion integration
- Share the newsletter database with the integration
- Add database ID to the workflow

### Groq API
- Sign up at https://console.groq.com
- Generate API key
- Insert into HTTP request headers

## Setup Instructions

1. **Open n8n**: http://localhost:5678
2. **Import Workflow**: 
   - Click Import
   - Select `workflows/newsletter-automation.json`
3. **Configure Credentials**:
   - Update Google Sheets OAuth2 credentials
   - Update Gmail OAuth2 credentials
   - Update Notion API token
   - Update Groq API key
4. **Update IDs**:
   - Replace Google Sheets document ID
   - Replace Notion database ID
   - Update email recipient address
5. **Test**: Execute the workflow manually before enabling scheduling

## Data Flow Diagram
```
RSS Feeds (3 sources)
    ↓
Normalize Data
    ↓
Filter by Keywords
    ↓
Duplicate Check (Google Sheets)
    ↓ [If New]
Extract Data (Groq LLaMA 3.3)
    ↓
Parallel Actions:
├→ Append to Google Sheets
├→ Send Email Notification
└→ Create Notion Page
    ↓
    Generate VC Analysis (Groq LLaMA 3.3)
    ↓
    Publish to Notion
```

## Error Handling
- **No duplicate**: Flow continues through extraction and publishing
- **Duplicate found**: Stops at duplicate check (No Operation node)
- **Groq API errors**: Check API key and rate limits
- **Notion errors**: Verify database ID and sharing permissions

## Performance Notes
- Typical execution time: 30-60 seconds per new article
- Groq API calls are rate-limited; monitor usage
- Google Sheets has standard rate limits
- Consider staggering multiple feeds if needed

## Future Enhancements
- [ ] Add more RSS feed sources
- [ ] Customize keywords per project
- [ ] Add Slack notifications
- [ ] Store sentiment analysis scores
- [ ] Generate custom PDF reports
- [ ] Add webhook for manual triggering
