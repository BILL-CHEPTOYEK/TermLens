# TermLens

A browser extension that analyses loan terms from lending platforms
in real time and returns a plain language risk breakdown before you
borrow. Built specifically for the Ugandan lending market.

---

## The Problem

Lending apps bury dangerous terms in fine print. Daily interest rates
are disguised as monthly figures. Penalty clauses are vague. Rollover
traps are standard practice. Most borrowers sign without understanding
what they agreed to.

## What TermLens Does

- Detects lending pages automatically as you browse
- Extracts loan terms directly from the page
- Sends them to an AI analysis engine
- Returns a risk score, flagged terms, and a plain language breakdown
  of what you are actually agreeing to
- Manual trigger available on any page by highlighting text

---

## System Architecture
```
Browser Extension (React + Vite + Tailwind)
        |
        | HTTPS POST /api/analyse
        | X-API-Key header
        v
Spring Boot REST API
        |
        |--- LLMService (prompt + parse)
        |--- ScoringService (risk calculation)
        |--- PostgreSQL (lenders + analytics)
        |
        v
LLM API (Claude / OpenAI)
```

---

## Project Structure
```
termlens/
├── termlens-extension/          # Chrome extension
│   ├── src/
│   │   ├── background/          # service worker, API calls
│   │   ├── content/             # DOM extraction and detection
│   │   ├── popup/               # React UI components
│   │   └── utils/               # lender list, message constants
│   └── manifest.json            # Chrome extension config
│
├── termlens-api/                # Spring Boot backend
│   └── src/main/java/com/termlens/
│       ├── controller/          # REST endpoints
│       ├── service/             # business logic
│       ├── repository/          # database access
│       ├── model/               # entities and DTOs
│       ├── config/              # security, CORS, HTTP client
│       └── exception/           # error handling
│
├── docker/
│   └── Dockerfile               # API container
│
├── docker-compose.yml           # production compose
├── docker-compose.dev.yml       # development compose
└── .env.example                 # required environment variables
```

---

## Prerequisites

- Node 18 or higher
- Java 17 or higher
- Maven 3.8 or higher
- Docker and Docker Compose
- An API key from Anthropic or OpenAI

---

## Local Development Setup

### 1. Clone the repository
```bash
git clone https://github.com/BILL-CHEPTOYEK/TermLens.git
cd termlens
```

### 2. Configure environment variables
```bash
cp .env.example .env
```

Open .env and fill in all values before proceeding. See the
Environment Variables section below for what each value means.

### 3. Start the database and API
```bash
docker-compose -f docker-compose.dev.yml up
```

This starts PostgreSQL on port 5432 and the Spring Boot API on
port 8080. Database migrations run automatically on first start.

### 4. Verify the API is running
```bash
curl http://localhost:8080/api/health
```

You should receive:
```json
{ "status": "ok" }
```

### 5. Install extension dependencies
```bash
cd termlens-extension
npm install
```

### 6. Build the extension
```bash
npm run build
```

### 7. Load the extension in Chrome

- Open Chrome and navigate to chrome://extensions
- Enable Developer Mode using the toggle in the top right
- Click Load Unpacked
- Select the termlens-extension/dist folder
- The TermLens icon appears in your Chrome toolbar

### 8. Test it

Visit any of these to trigger the extension automatically:
- tala.co.ke
- zenka.com
- wewole.com

Or highlight any text on any page and right click to trigger
manually.

---

## Running the API Without Docker

If you prefer running the API directly without Docker:
```bash
cd termlens-api
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

Make sure PostgreSQL is running locally and your .env values
match your local database config.

---

## API Reference

### POST /api/analyse

Analyses extracted loan terms and returns a risk breakdown.

**Headers**
```
Content-Type: application/json
X-API-Key: your_extension_api_key
```

**Request Body**
```json
{
  "rawText": "extracted loan terms text from the page",
  "source": "page title",
  "url": "https://lender.com/apply"
}
```

**Response**
```json
{
  "score": 72,
  "rating": "DANGEROUS",
  "summary": "This loan charges 15% monthly interest...",
  "detectedRate": "15% per month",
  "plainEnglishRate": "On 100,000 UGX you repay 115,000 after 30 days",
  "flaggedTerms": [
    {
      "term": "automatic rollover",
      "explanation": "If you miss a payment your loan renews automatically at full interest",
      "severity": "HIGH"
    }
  ]
}
```

### GET /api/health

Returns API status. No authentication required.

**Response**
```json
{ "status": "ok" }
```

---

## Environment Variables

| Variable | Description |
|---|---|
| LLM_API_KEY | Your Claude or OpenAI API key |
| EXTENSION_API_KEY | Secret key shared between extension and API |
| DB_URL | PostgreSQL JDBC connection string |
| DB_USERNAME | Database username |
| DB_PASSWORD | Database password |
| SPRING_PROFILE | dev or prod |

---

## Database

TermLens uses PostgreSQL with Flyway for schema management.

Migrations run automatically when the API starts. All migration
files live in:
```
termlens-api/src/main/resources/db/migration/
```

Never edit an existing migration file. Always create a new
versioned file for any schema change.

**Tables**

lenders stores known Ugandan lending platform domains used for
automatic page detection.

analysis_log stores anonymous aggregated statistics. No loan text,
no user data, no URLs. Only the risk score, rating, and which
terms were flagged. Used to improve scoring over time.

---

## Deployment

The API deploys to Railway automatically on every push to main
via the GitHub Actions workflow in .github/workflows/deploy.yml.

The extension is submitted manually to the Chrome Web Store after
each release.

---

## Contributing

This project is in active development. If you find a Ugandan
lending platform not on the detection list, open an issue with
the domain.

---

## License

MIT