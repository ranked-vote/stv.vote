# stv.vote

A static site for publishing Single Transferable Vote (STV) election reports.

- Web UI: SvelteKit (Svelte 5) app in `src/` that renders published reports
- Data: SQLite database (`data.sqlite3`) stores election data

## Prerequisites

- [Bun](https://bun.sh/) (latest version)
- [mise](https://mise.jdx.dev/) for environment management (optional)

## Quick Start

```bash
# Install dependencies
bun install

# Initialize the database (creates empty tables)
bun run init-db

# Start dev server
bun run dev

# Open http://localhost:5173
```

## Scripts

### Web Development

- `bun run dev`: start SvelteKit dev server
- `bun run build`: build static site to `build/` directory
- `bun run preview`: preview the built site locally
- `bun run check`: run Svelte type checking

### Database

- `bun run init-db`: initialize empty SQLite database with schema
- `bun run load-scotland`: load Scotland 2022, 2024 and 2026 council election data
- `bun run load-portland`: load Portland OR November 2024 election data
- `bun run load-albany`: load Albany CA November 2024 and November 2026 election data

### Card Image Generation

- `bun run generate-images`: generate share images (automatically starts/stops dev server if needed)
  - Processes images in parallel (default: 5 concurrent, set `CONCURRENCY` env var to adjust)
  - Skips unchanged images

## Build

```bash
bun install
bun run build
# output: build/
```

## Database Schema

The `data.sqlite3` database contains these tables:

- **reports**: Election contest metadata (jurisdiction, date, office, winner, etc.)
- **candidates**: Candidates for each contest with vote totals
- **rounds**: Tabulation rounds for each contest
- **allocations**: Vote allocations within each round
- **transfers**: Vote transfers between eliminated candidates

## Adding Election Data

You can add election data using SQL or by creating a load script similar to `scripts/load-report.js` in the approval-vote project:

```javascript
import { Database } from "bun:sqlite";

const db = new Database("data.sqlite3");

// Insert a report
const result = db
  .prepare(
    `
  INSERT INTO reports (name, date, jurisdictionPath, electionPath, office, ...)
  VALUES (?, ?, ?, ?, ?, ...)
`,
  )
  .run(...values);

const reportId = result.lastInsertRowid;

// Insert candidates
db.prepare(
  `
  INSERT INTO candidates (report_id, candidate_index, name, firstRoundVotes, ...)
  VALUES (?, ?, ?, ?, ...)
`,
).run(reportId, ...candidateValues);

// Insert rounds, allocations, transfers...
```

## Project Structure

- `src/`: SvelteKit app (Svelte 5 components, routes, API endpoints)
  - `src/lib/`: Shared library code
    - `src/lib/server/`: Server-only code (database access)
    - `src/lib/report_types.ts`: TypeScript type definitions
  - `src/routes/`: SvelteKit routes
  - `src/components/`: Svelte components
- `static/`: static assets copied to build
  - `static/share/`: Generated card images for social media sharing
- `scripts/`: Utility scripts
- `data.sqlite3`: SQLite database with election data
- `build/`: static site build output (gitignored)

## Deployment

Deploys are handled by GitHub Pages via `.github/workflows/deploy.yml`:

- On push to `main`/`master`, CI installs dependencies, builds, and publishes `build/` to Pages

## Data Sources

### Scotland 2022 Council Elections

Scotland council election data (`raw-data/scotland/2022/`) is made available under the **CC-BY-SA 4.0** license. Attribution: [@gerrymulvenna](https://github.com/gerrymulvenna), containing candidate data provided by [Democracy Club](https://democracyclub.org.uk/).

### Scotland 2024 Council By-Elections

The official [National Results Reporting Portal](https://stv-results.prorep.org.uk/by_elections.html) provides the 2024 preference profiles in `raw-data/uk/scotland/2024/`.

### Scotland 2026 Council By-Election

East Ayrshire Council [published the results](https://www.east-ayrshire.gov.uk/CouncilAndGovernment/ElectionsAndVoting/ElectionResults/ResultsforEastAyrshireCouncilLocalElections.aspx) on 11 December for the 10 December Cumnock and New Cumnock by-election. The text in `raw-data/uk/scotland/2026/east-ayrshire/` was extracted from the [preference profile PDF](https://www.east-ayrshire.gov.uk/Resources/PDF/E/elections2026/ward-8-preference-profile-report.pdf) with `pdftotext -layout` and page breaks removed. The council supplied the profile as a PDF. Any BLT reconstructed from it is derivative.

The 445 weighted rankings cover 2,742 valid ballots without ballot-box identifiers. The [declaration](https://www.east-ayrshire.gov.uk/Resources/PDF/E/elections2026/ward-8-declaration-of-results.pdf) lists 35 additional rejected ballots. The [detailed results](https://www.east-ayrshire.gov.uk/Resources/PDF/E/elections2026/ward-8-detailed-results.pdf) give transfers and cumulative non-transferable votes for all nine stages.

### Portland OR November 2024 Elections

Portland, OR election data (`raw-data/us/us-portland-or/`) consists of Cast Vote Records (CVR) from the November 2024 General Election. Data source: [Multnomah County Elections Division](https://multco.us/info/turnout-and-statistics-november-2024-general-election). Includes contests for Mayor, Auditor, and four Councilor districts.

### Albany CA November 2024 and 2026 Elections

Albany election data (`raw-data/us/albany-ca/<year>/`) contains contest-scoped NIST SP 1500-103 JSON cast-vote records from the Alameda County Registrar of Voters ([2024](https://alamedacountyca.gov/rovresults/rcv/252), [2026](https://alamedacountyca.gov/rovresults/rcv/260)). 2024 has the three-seat City Council and two-seat Board of Education contests; 2026 has the two-seat City Council and four-seat Board of Education contests. The 2026 data is the county's preliminary CVR release of November 16, 2026, before certification.

### Minneapolis MN November 2025 Elections

Minneapolis election data (`raw-data/us/minneapolis-mn/2025/`) contains official cast-vote records from the [City of Minneapolis Elections & Voter Services](https://vote.minneapolismn.gov/results-data/election-results/2025/). It includes the three-seat Park & Recreation Commissioner At Large contest and the two-seat Board of Estimate and Taxation contest.

## License

Website content and generated reports may be freely distributed with attribution under CC-BY.
