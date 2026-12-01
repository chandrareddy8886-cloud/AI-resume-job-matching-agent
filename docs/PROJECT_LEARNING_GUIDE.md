# NextRole Project Learning Guide

This guide explains the code that is actually in this repository. It is designed to help you understand, debug, extend, and defend the project in interviews.

## 1. What the application does

NextRole accepts a resume and a job description. It extracts resume text, identifies skills in both documents, calculates a match score, retrieves relevant resume sentences, asks an LLM to draft a tailored resume, validates the draft against the original evidence, and exports the result as DOCX, PDF, and TXT.

The key engineering idea is that the LLM is not trusted as the source of candidate facts. The original resume is the source of truth. If the AI provider fails or the generated draft fails validation, the app uses a deterministic local fallback.

## 2. Architecture and request flow

```text
Browser (app/static/index.html)
          |
          | multipart upload + job description
          v
FastAPI (app/main.py)
          |
          +--> parser.py: PDF / DOCX / TXT / MD -> text
          |
          +--> matcher.py: skills + TF-IDF similarity + evidence sentences
          |
          +--> ai_client.py / llm.py: provider request and AI analysis
          |
          +--> local_tailor.py: evidence-preserving fallback
          |
          +--> resume_quality.py: validate AI draft against source
          |
          +--> resume_document.py: DOCX + PDF exports
          |
          v
JSON response -> browser renders results and downloads
```

Main endpoints:
- `GET /`: serves the web interface.
- `GET /health`: deployment health check.
- `POST /match`: matches text supplied as JSON.
- `POST /match-file`: parses an uploaded resume and matches it.
- `POST /tailor-file`: generates or falls back to a tailored resume and returns downloadable files.

## 3. Python and backend fundamentals

### FastAPI and HTTP
Learn routes, HTTP methods, request bodies, multipart forms, file uploads, response JSON, status codes, and dependency-free validation.
- `@app.get` and `@app.post` register endpoints.
- `UploadFile` handles uploaded files.
- `Form` reads the job description from multipart form data.
- `HTTPException` returns a deliberate HTTP error.
- `run_in_threadpool` moves blocking parsing, matching, and provider calls off the async event loop.

### Pydantic
`JobMatchRequest(BaseModel)` defines and validates the JSON shape for `/match`. Understand model fields, type validation, and why a request model is safer than manually reading arbitrary dictionaries.

### Python modules and separation of concerns
Each file owns a responsibility:
- `main.py`: API orchestration.
- `parser.py`: file-to-text conversion.
- `matcher.py`: deterministic matching.
- `ai_client.py`: external model-provider HTTP calls.
- `llm.py`: prompt and JSON response handling.
- `local_tailor.py`: deterministic resume restructuring.
- `resume_quality.py`: factuality checks.
- `resume_document.py`: document generation.

Be ready to explain imports, functions, exceptions, dictionaries, sets, comprehensions, regular expressions, type hints, and dataclasses.

## 4. Resume parsing

File: `app/services/parser.py`

The parser selects a strategy based on the filename extension:
- TXT and Markdown: decode UTF-8 text.
- PDF: use pypdf to extract page text.
- DOCX: use python-docx to read paragraphs and tables.

It then normalizes whitespace while retaining section boundaries.

Important limitation: extracting text is not OCR. A scanned PDF that contains only page images needs an OCR engine, which is not currently bundled. Also understand malformed files, password-protected PDFs, unsupported extensions, encoding errors, and upload size limits.

Practice:
1. Explain why the file extension is used.
2. Explain why PDF extraction can produce imperfect reading order.
3. Add a test for an empty upload and an unsupported file type.
4. Design an OCR extension without mixing OCR code into the API route.

## 5. Matching engine: skills, regex, TF-IDF, cosine similarity

File: `app/services/matcher.py`

### Skill aliases
`SKILL_ALIASES` maps variations to canonical skills. For example, PostgreSQL and MySQL map to SQL; GitHub maps to Git. `extract_skills` normalizes text and uses regular expressions with word boundaries to avoid matching a skill as part of an unrelated word.

### Skill match score
The code calculates:

```text
skill_match = matched_job_skills / detected_job_skills * 100
```

If no job skills are detected, the current implementation returns 0 for this component.

### TF-IDF
TF-IDF represents documents using weighted word features:
- Term Frequency: how often a term appears in a document.
- Inverse Document Frequency: how distinctive the term is across the documents.

The code uses scikit-learn's `TfidfVectorizer` with English stop words removed.

### Cosine similarity
Cosine similarity compares the direction of two TF-IDF vectors. It returns a value from 0 to 1, which the app converts to a percentage.

### Overall score
The current formula is:

```text
overall = (skill_match * 0.70) + (text_similarity * 0.30)
```

This is a heuristic ranking score, not a hiring probability and not a scientifically calibrated ATS score. Explain that distinction in interviews.

### Evidence retrieval
`retrieve_relevant_resume_sentences` splits the resume into sentences/lines, vectorizes them with the job description, ranks by cosine similarity, and returns the top five snippets. This is lightweight retrieval, not a full RAG pipeline.

Practice:
1. Calculate a skill score for 3 matched skills out of 5 job skills.
2. Explain why common words receive lower IDF weight.
3. Explain cosine similarity without saying it understands meaning.
4. Add a skill alias and a unit test.
5. Identify false positives caused by a keyword-only skill matcher.

## 6. LLM integration and provider failover

Files: `app/services/ai_client.py` and `app/services/llm.py`

The client sends an HTTP POST request to an OpenAI-compatible `/chat/completions` endpoint. Provider settings and credentials are read from environment variables, not hardcoded into source code.

Configured provider options:
- Groq
- OpenRouter
- Gemini using its OpenAI-compatible endpoint

The client builds a provider order, sends the same messages to each configured provider in sequence, applies a bounded timeout, parses the JSON response, and records safe error details if a provider fails. Never print or commit API keys.

`llm.py` builds an analysis prompt, requests JSON output, parses it, and supplies deterministic fallback fields if the AI response cannot be used.

Know these concepts:
- REST API and HTTP POST
- JSON serialization/deserialization
- environment variables and secrets
- API keys and bearer authentication
- timeouts, HTTP errors, network errors, retry/failover
- prompt design and structured output
- hallucination and why model output needs validation

Important distinction: provider failover is not the same as retrying the same provider. The client moves to another configured provider after a failure. The tailoring route also has a separate one-time corrective generation when a draft fails the quality gate.

## 7. Prompt engineering and factuality protection

File: `app/main.py`

The tailoring prompt tells the model to:
- Return a complete ATS-friendly resume.
- Use the job match report to prioritize evidence.
- Preserve source facts and contact details.
- Never invent skills, employers, dates, qualifications, or metrics.
- Avoid tables, columns, icons, and decorative formatting.

The source resume is explicitly treated as the only source of candidate facts. The match report is prioritization guidance, not permission to claim missing skills.

After generation, the route calls `validate_tailored_resume`. If it fails, the latest branch sends one corrective prompt with the validation issues and original resume. It validates the second draft again. If the second draft still fails, it uses the local fallback.

This is a bounded correction loop: at most one correction attempt, so provider calls cannot loop forever.

## 8. Deterministic quality gate

File: `app/services/resume_quality.py`

The quality gate checks:
- Minimum draft length.
- Skills introduced in the draft but not detected in the source.
- Dates omitted from the source.
- Numeric facts omitted from the source.
- Source email addresses.
- Source URLs.

It uses regular expressions and sets. Set subtraction identifies missing or unsupported items.

Limitations to understand:
- Keyword extraction cannot prove that every sentence is true.
- Regex can mistake a number for a material metric.
- A model can paraphrase a fact in a way that is semantically equivalent but not textually identical.
- Passing the gate is not a guarantee of factual correctness.

Never weaken a factuality check merely to make a test pass. Improve the rule and add regression tests for both valid and invalid examples.

## 9. Evidence-based local fallback

File: `app/services/local_tailor.py`

The fallback does not call an LLM. It:
1. Splits the original resume into a header and recognized sections.
2. Normalizes and deduplicates lines.
3. Identifies skills matched to the target job.
4. Reorders existing skill lines and project groups to put relevant evidence first.
5. Builds a conservative summary based on available sections.
6. Retains source content rather than inventing achievements.

This is deterministic: the same inputs should produce the same output. Understand why this is valuable when a paid API is unavailable or unreliable.

## 10. DOCX and PDF generation

File: `app/services/resume_document.py`

DOCX is created with python-docx. PDF is created with ReportLab Platypus. Both use a simple single-column layout and preserve visible contact details. Contact links are converted to hyperlinks where possible.

Learn:
- paragraphs, runs, styles, margins, and bullet lists in DOCX
- flowables, paragraphs, page sizes, styles, and escaping in ReportLab
- why user-provided text must be escaped before inserting it into ReportLab markup
- why output format tests should verify that the bytes are a real DOCX/PDF, not just that the endpoint returned 200

## 11. Frontend and browser fundamentals

File: `app/static/index.html`

The frontend is a single HTML document with CSS and JavaScript. Study:
- semantic HTML and forms
- CSS layout, grid, responsive media queries, and custom properties
- JavaScript event listeners and DOM updates
- `fetch()` for sending requests to FastAPI
- `FormData` for uploading the resume and job description
- parsing JSON responses
- displaying loading, success, and error states
- converting base64 download data into downloadable files

The loading spinner is presentation only. The important behavior is disabling duplicate submissions, showing progress, handling HTTP errors, and restoring the interface after the request.

## 12. Testing and quality assurance

Folder: `tests/`

The repository has tests for the AI client, frontend, local fallback, matcher, parser, document generation, exports, quality gate, and tailoring fallback.

Understand:
- pytest test functions and assertions
- fixtures and monkeypatching
- mocking an external AI provider so tests do not depend on network access
- FastAPI TestClient
- testing response codes and JSON payloads
- decoding base64 and checking generated DOCX/PDF files
- regression testing: reproduce a bug first, then make the fix

Commands:

```powershell
python -m compileall -q app tests
python -m pytest -q
git diff --check
```

A passing unit test suite does not replace a live provider test. A live endpoint returning HTTP 200 does not prove the AI-generated resume passed validation. Check `generation_mode` and `note` as well as the status code.

## 13. Git, GitHub Actions, Docker, and Render

### Git and GitHub
Know working trees, branches, commits, pushes, pull requests, reviews, merge conflicts, and why changes should be isolated on a feature branch.

### GitHub Actions
`.github/workflows/ci.yml` runs on pushes and pull requests. It checks out the repository, sets up Python 3.12, installs requirements, and runs pytest.

### Docker
The Dockerfile packages the Python application and its dependencies into a reproducible container. Understand images, containers, ports, build context, dependency installation, and why `.dockerignore` matters.

### Render
The Render Blueprint describes service configuration. Render builds and runs the application from the connected repository. `/health` is the health-check endpoint. Environment variables hold provider settings and secrets.

Deployment checklist:
1. Confirm the intended commit is on the deployment branch.
2. Confirm CI checks passed.
3. Trigger or wait for the deployment.
4. Confirm Render reports the deployment as live.
5. Check `/health`.
6. Test matching and tailoring with synthetic data.
7. Confirm AI mode versus fallback mode.
8. Verify DOCX, PDF, and TXT downloads.
9. Inspect output facts manually before using it.

## 14. Security, privacy, and production gaps

The README documents important limitations:
- No user authentication or persistent resume history.
- No rate limiting or abuse protection.
- No OCR for scanned PDFs.
- No persistent application tracking.
- Skill matching is alias/keyword plus TF-IDF, not a full semantic assessment.
- Quality checks cannot prove every generated statement is true.

Resume files contain personal data. Before adding storage, analytics, logging, or user accounts, define retention, access control, deletion, encryption, and data-isolation rules. Avoid logging full resumes or provider secrets.

## 15. Interview defense: questions you should be able to answer

1. Why did you choose FastAPI for this project?
2. What happens from the moment a user uploads a PDF until the result appears?
3. How does the parser handle PDF, DOCX, and TXT differently?
4. What is TF-IDF, and why is it useful here?
5. What is cosine similarity? What are its limitations?
6. How does the skill alias dictionary work?
7. How is the overall match score calculated?
8. Why is the match score not a hiring probability?
9. How does the application call an LLM?
10. How are API keys stored and loaded?
11. What happens if Groq or OpenRouter is unavailable?
12. Why do we validate AI output?
13. How does the corrective generation attempt work?
14. Why is the fallback deterministic?
15. How are DOCX and PDF files generated?
16. How do you test an API endpoint without calling a real AI provider?
17. What does GitHub Actions do?
18. How does Docker help deployment?
19. How do you know a Render deployment is healthy?
20. What would you improve before allowing real users to upload resumes?

## 16. Learning sequence

Study in this order. Do not memorize the answers before you can trace the code.

1. Python foundations: functions, classes, modules, exceptions, collections, regex, file handling.
2. HTTP and FastAPI: routes, request/response, uploads, Pydantic, async and thread pools.
3. Parsing: PDF, DOCX, text normalization, error handling.
4. Matching: dictionaries, aliases, regex, TF-IDF, cosine similarity, ranking.
5. LLMs: REST calls, JSON, prompts, tokens, timeouts, provider failover.
6. AI reliability: factuality checks, bounded correction, deterministic fallback.
7. Document generation: python-docx, ReportLab, file formats.
8. Frontend: HTML, CSS, JavaScript, fetch, FormData, downloads.
9. Testing: pytest, TestClient, mocks, fixtures, regression tests.
10. Delivery: Git, GitHub PRs, CI, Docker, Render, environment variables.
11. Production engineering: authentication, rate limiting, privacy, OCR, monitoring, semantic retrieval, evaluation datasets.

For every topic: read the relevant function, explain it in your own words, modify one small behavior, add a test, run the test suite, and commit the change. That is how you turn a project you built with assistance into a project you can genuinely defend.
