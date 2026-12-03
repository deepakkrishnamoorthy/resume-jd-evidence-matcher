# Resume JD Evidence Matcher

Resume JD Evidence Matcher compares a job description with a cohort of resumes and produces requirement-by-requirement evidence instead of presenting a single opaque match percentage.

The repository contains two complementary implementations:

- A static browser application designed for Cloudflare Workers Free. It performs document parsing, requirement extraction, evidence review, ranking, grounded Q&A, and JSON export in the browser.
- A local Python application that uses Sentence Transformers and FAISS for semantic ranking through a command-line interface or Streamlit.

The application is a review aid. It does not make automatic hiring or rejection decisions, and a missing resume statement is treated as missing evidence rather than proof that a candidate lacks a qualification.

## Main Features

- Upload one JD and 5 to 30 TXT, text-based PDF, or DOCX resumes.
- Extract mandatory, preferred, responsibility, and contextual requirements.
- Classify evidence as Verified, Mentioned, Partial, Not Found, Contradicted, Requires Verification, or Context.
- Review experience scope, dated tenure, qualifications, technical skills, responsibilities, industry, seniority, achievements, and recency.
- Keep every readable candidate in one ranked cohort.
- Ask report-grounded questions about candidates or groups.
- Export the complete review as JSON and download the original uploaded resumes.
- Run without an API key or hosted language model.

## Repository Layout

```text
public/                 Browser application source
dist/                   Generated Cloudflare static assets
src/                    Local Python parsing, embeddings, FAISS, and ranking
tests/                  JavaScript and Python test suites
scripts/build-static.mjs
app.py                  Streamlit application
run.py                  Python CLI entry point
wrangler.jsonc          Cloudflare Workers static-assets configuration
requirements-local.txt Local Python dependencies
docs/REVIEW_ENGINE.md   Evidence schema and known limitations
```

## Browser Application Quick Start

### Requirements

- Node.js 24
- npm

### Install and test

```bash
npm ci
npm test
npm run build
```

The build writes the deployable static site to `dist/`.

### Run locally with Wrangler

```bash
npm run dev
```

Wrangler prints the local URL. Paste a JD, upload synthetic resumes, and run the comparison.

PDF.js and Mammoth are loaded from pinned public CDN URLs for PDF and DOCX parsing. TXT files work without those libraries. Vendor these dependencies under `public/vendor/` before handling sensitive documents in a production environment that must not depend on third-party CDNs.

## Local Python Quick Start

### Requirements

- Python 3.14
- Enough disk space for PyTorch, Sentence Transformers, and the embedding model

### Cross-platform setup

```bash
python -m venv .venv
```

Activate the environment:

```bash
# Windows PowerShell
.\.venv\Scripts\Activate.ps1

# macOS or Linux
source .venv/bin/activate
```

Install dependencies and run the sample:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements-local.txt
python run.py --resumes examples/resumes --jd examples/software_engineer.txt
```

The first run downloads the MiniLM embedding model. Later runs can use the `--offline` option when the model is already cached.

### Windows helper scripts

```powershell
powershell -ExecutionPolicy Bypass -File .\setup.ps1
powershell -ExecutionPolicy Bypass -File .\start.ps1
```

`setup.ps1` creates the virtual environment and installs dependencies. `start.ps1` launches Streamlit.

### Use your own documents

```bash
mkdir -p data/resumes data/job_descriptions
```

On Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force data/resumes, data/job_descriptions
```

Copy PDF, DOCX, or TXT resumes into `data/resumes` and save the JD as `data/job_descriptions/job.txt`, then run:

```bash
python run.py --resumes data/resumes --jd data/job_descriptions/job.txt
```

Results are written to `output/ranking.json`. Candidate documents, generated reports, vector stores, caches, environments, and secrets are excluded by `.gitignore`.

### Reuse a local FAISS index

```bash
python run.py ingest --resumes data/resumes
python run.py match --jd data/job_descriptions/job.txt --top 10 --offline
```

Re-ingest resumes after changing the embedding model.

## Tests

Run the browser application suite:

```bash
npm test
```

Run the Python suite after installing `requirements-local.txt`:

```bash
python -m pytest -q
```

The JavaScript suite covers the 30-resume workflow, requirement extraction, evidence classification, scoped experience, PhD groups, cohort retention, grounded answers, selection, downloads, reset behavior, and Cloudflare configuration.

## Cloudflare Deployment

The hosted application uses Workers Static Assets and does not require Containers, Durable Objects, Python, PyTorch, FAISS, or a server-side model.

Recommended Cloudflare build settings:

| Setting | Value |
| --- | --- |
| Production branch | `main` |
| Root directory | `/` or blank |
| Build command | `npm test && npm run build` |
| Deploy command | `npx wrangler deploy` |
| Node version | `24` |
| Static output directory | Leave blank; `wrangler.jsonc` supplies `./dist` |

See [CLOUDFLARE.md](CLOUDFLARE.md) for troubleshooting and deployment verification.

## Data Handling

- The browser version keeps documents and review state in the active tab's memory.
- Refreshing or closing the tab clears the active review.
- Exported JSON includes extracted resume text, evidence, decisions, and chat history; treat it as candidate data.
- The local Python version stores extracted text and vectors without application-level encryption.
- Real resumes, outputs, vector stores, environments, caches, and secrets must not be committed.
- Scanned PDFs require OCR before upload.

## Scoring and Limitations

The hosted and local modes use different ranking methods:

- Browser mode ranks verified requirement count, direct evidence coverage, and TF-IDF relevance.
- Python mode ranks normalized MiniLM embeddings with FAISS cosine similarity.

Neither score is a probability of job performance or a calibrated hiring recommendation. The evidence engine uses deterministic heuristics and can miss paraphrases, complex tables, unusual dates, acronyms, and nuanced equivalence. External claims such as journal rankings, credential validity, and work authorization require independent verification.

See [docs/REVIEW_ENGINE.md](docs/REVIEW_ENGINE.md) for the complete schema and limitations.

## Docker

The Dockerfile packages the local Streamlit workflow and bakes the embedding model into the image:

```bash
docker build -t resume-jd-evidence-matcher .
docker run --rm -p 8501:8501 resume-jd-evidence-matcher
```

Open `http://localhost:8501` after the health check becomes ready.

## Contributing

1. Create a branch from `main`.
2. Add or update tests for behavioral changes.
3. Run `npm test`, `npm run build`, and `python -m pytest -q` when the Python dependencies are available.
4. Do not commit real candidate documents or generated review data.
5. Open a pull request describing the behavior change and its test coverage.

No software license has been selected yet. Contact the repository owner before redistributing or reusing the code outside the intended peer-review context.
