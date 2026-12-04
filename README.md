# SecretScan

**A privacy-first web app that scans public GitHub repositories for leaked credentials and insecure configuration, built for beginners and for people shipping projects made with AI tools.**

Paste a repo link, get a security score, and see exactly what to fix before you release.

[Live Demo](#) · [Demo Video](#) · [Report a Bug](../../issues)

![SecretScan dashboard](docs/screenshot-dashboard.png)

---

## Why this exists

Bots scan GitHub around the clock for accidentally committed passwords, API keys, and tokens. One leaked key can mean stolen data or a huge cloud bill.

More people now build projects with AI coding tools, and generated code often hardcodes keys, commits `.env` files, or exposes secrets to the browser. Many of these builders have never used a command-line security scanner.

SecretScan is a zero-setup check you can run in ten seconds before you publish.

## Features

- **Paste-a-link scanning** of any public GitHub repository, with nothing to install
- **Known-pattern detection** for AWS keys, Google API keys, GitHub tokens, Stripe keys, private key headers, JWTs, and database URLs with embedded passwords
- **Entropy analysis** to catch random-looking secrets that fixed patterns miss
- **AI-project checks** for committed `.env` files, secrets in browser-exposed variables (`VITE_`, `NEXT_PUBLIC_`, `REACT_APP_`), hardcoded keys in frontend code, and missing `.gitignore` rules
- **False-positive filtering** that ignores placeholders like `YOUR_API_KEY`, test fixtures, and lockfiles
- **Severity scoring** with a 0 to 100 security score and High, Medium, and Low findings
- **Plain-language fixes** that tell you what to do, not just what was found
- **Exportable report** as JSON or PDF

## Privacy by design

SecretScan is **stateless**.

- Repositories are downloaded into memory, scanned, and discarded immediately
- No database, and no code or findings are ever written to disk or logs
- Secrets are **masked on the server** before the response is sent (for example `AKIA****MPLE`), so the full secret never leaves the backend
- No code is sent to any third-party or AI service
- Found keys are never tested against the real services

## How it works

```
GitHub URL
    |
    v
Validate URL (github.com only)
    |
    v
Download repo zip into memory
    |
    v
Filter files (skip node_modules, lockfiles, binaries, large files)
    |
    v
Scan line by line:  rule engine + entropy detector + AI-project checks
    |
    v
Remove false positives -> mask secrets -> calculate score
    |
    v
JSON response -> React dashboard
```

| Module | Responsibility |
| --- | --- |
| `fetcher` | URL validation, in-memory zip download, size and zip-bomb limits |
| `file_filter` | Decides which files are worth scanning |
| `rules` | Regex rules loaded from `rules.json` |
| `entropy` | Shannon entropy check for high-randomness strings |
| `false_positives` | Placeholder, test-file, and docs filtering |
| `ai_checks` | Checks specific to AI-generated projects |
| `masker` | Hides secrets before they leave the server |
| `scorer` | Turns findings into a 0 to 100 score |

## Tech stack

- **Backend:** Python, FastAPI
- **Frontend:** React, Vite, Tailwind CSS
- **Testing:** pytest
- **Deployment:** Render (backend), Vercel (frontend)

## Getting started

### Prerequisites

- Python 3.10+
- Node.js 18+

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

The API runs at `http://localhost:8000`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The app runs at `http://localhost:5173`.

### Run the tests

```bash
cd backend
pytest
```

## API

### `POST /scan`

Request:

```json
{ "repoUrl": "https://github.com/owner/repo" }
```

Response:

```json
{
  "score": 62,
  "summary": { "high": 3, "medium": 5, "low": 2 },
  "filesScanned": 142,
  "findings": [
    {
      "file": "src/config.js",
      "line": 12,
      "type": "AWS Access Key",
      "severity": "high",
      "preview": "AKIA****MPLE",
      "fix": "Rotate this key and move it to an environment variable."
    }
  ]
}
```

### `GET /health`

Returns `{ "status": "ok" }`.

## Security of the tool itself

- **SSRF protection:** only `github.com` repository URLs are accepted
- **Zip bomb protection:** limits on download size, file count, and total uncompressed size
- **Timeouts** on all network requests
- **Rate limiting** per IP on the scan endpoint
- **No sensitive logging:** only counts and error types are logged

## Accuracy

Tested against a fixture repository containing planted fake secrets and harmless random strings.

| Metric | Result |
| --- | --- |
| Planted secrets | `[N]` |
| Detected | `[N]` |
| Missed | `[N]` |
| False positives | `[N]` |

No scanner is perfect. SecretScan favors catching real secrets while keeping noise low, and entropy-based findings are always rated lower severity than known-pattern matches.

## How it compares

Tools like [Gitleaks](https://github.com/gitleaks/gitleaks), [TruffleHog](https://github.com/trufflesecurity/trufflehog), and GitHub's built-in secret scanning are excellent and more complete. SecretScan targets a different audience: people who want a quick, no-install, plain-language check before releasing a project, with extra checks for common mistakes in AI-generated code.

## Limitations and future work

- [ ] Public repositories only (private repos would need access tokens)
- [ ] Current files only; git history scanning is not included yet
- [ ] Optional fully in-browser scanning so code never reaches a server
- [ ] More rule coverage and custom user-defined rules
- [ ] GitHub Action for scanning on every push

## Contributing

Contributions are welcome, especially new detection rules. Rules live in `backend/app/rules/rules.json`. Open an issue to discuss larger changes first.

## License

MIT. See [LICENSE](LICENSE).

## Author

**Aneena OT** · [GitHub](#) · [LinkedIn](#)
