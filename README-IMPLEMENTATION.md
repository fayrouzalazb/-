# Lupuscope — combined research prototype

## What this version does
- Keeps the existing curated starter library and its original/candidate distinction.
- Adds live PubMed search through the Node backend (NCBI E-utilities).
- Retrieves bibliographic metadata and abstracts when PubMed provides them.
- Offers an optional AI-assisted preliminary abstract screen with suggested relevance, study type, domains, and missing information.
- Lets the user add a PubMed result to a local candidate review queue and export that queue as CSV.
- Never automatically promotes a search result into the curated library. Human screening and full-text verification remain required.
- Adds a source-linked table of quantitative findings extracted from real cSLE publications, with sample sizes, reported measures, and extraction-level labels.
- Adds a 2×2 count calculator for study-level odds ratios (OR), risk ratios (RR), and 95% confidence intervals. The calculated OR can be transferred into the meta-analysis input list.
- Starts the meta-analysis input rows blank so invented example values are never mistaken for published results.
- Keeps the AI key on the backend only.

## Run locally (Windows)
1. Install Node.js 18 or newer.
2. Extract this ZIP into a folder.
3. Open Command Prompt or PowerShell in that folder.
4. Copy `.env.example` to `.env`.
5. In `.env`, set `OPENAI_API_KEY` to a key supplied and managed by the project's supervising adult/team owner. API usage is billed separately from ChatGPT and is not guaranteed free.
6. Keep `ALLOWED_ORIGIN` blank for same-origin local testing, or set it to the exact frontend origin if you serve the frontend elsewhere.
7. Run `npm start` (or `node server.js`).
8. Open `http://localhost:8000`.

The site can load without an AI key. PubMed search can still work; AI chat and AI candidate screening will show a clear configuration message until a key is configured. The chat sends greetings and normal questions through the same AI endpoint. The selected website language (Arabic / English) controls the reply language, and the suggested-question buttons submit their prompt directly to the chat.

## Deploy with GitHub Pages + separate Node backend
GitHub Pages hosts only static files; it does not execute `server.js`.
1. Deploy the project frontend files to GitHub Pages.
2. Deploy this folder as a Node web service on a host that supports Node.js 18+ and HTTPS. Set the start command to `npm start`.
3. In the backend host's environment settings, add `OPENAI_API_KEY`, `OPENAI_MODEL`, `ALLOWED_ORIGIN`, and optionally `NCBI_EMAIL` / `NCBI_API_KEY`. Do not upload `.env` to a public repository.
4. Set `ALLOWED_ORIGIN` to the exact published website origin, including scheme and hostname, with no trailing slash. For a GitHub project page this is usually `https://USERNAME.github.io` (the browser origin does not include the repository path).
5. Edit `config.example.js` in the frontend and set `backendBaseUrl` to the backend's HTTPS origin, for example `https://your-service.example.com`. Keep `assistantEndpoint` as `'/api/lupuscope-assistant'`; the frontend combines it with `backendBaseUrl` automatically.
6. Publish the updated frontend and test `/api/health`, PubMed search, AI chat, and AI preliminary screening.

## AI connection explained
Browser -> Node backend -> OpenAI Responses API -> answer back to browser.
The browser sends the question and a small set of relevant curated records. The backend sends that context to the model using `OPENAI_API_KEY`. The key is never sent to the browser. The AI candidate-screening endpoint separately receives a PubMed citation and abstract and returns a preliminary screening suggestion.

## PubMed search
The backend uses NCBI E-utilities `esearch` and `efetch`. Results are candidates only. The local review queue is saved in the current browser's local storage and can be exported as CSV; it is not a shared team database. NCBI recommends identifying the application with an email/tool and limiting request rates. This prototype rate-limits API actions and requests at most 10 records per search.

## Research screening rules
Use `RESEARCH-SELECTION-PROTOCOL.md` as the draft screening protocol. The team must approve and pilot it before describing the process as a systematic review. Abstract-only records must remain clearly labelled. The AI suggestion is not a screening decision and cannot replace a human reviewer or full-text check.

## Quantitative extraction and calculations
The initial extracted findings are taken from the linked PubMed/PMC abstracts or indexed full-text snippets and are explicitly labelled by extraction level. They are not a substitute for checking the article tables, supplementary files, outcome definitions, group denominators, and follow-up periods. Do not treat HR, OR, RR, incidence rates, and proportions as interchangeable. The 2×2 calculator computes estimates from counts that a reviewer enters; it does not automatically extract counts from a PDF or infer missing values. Before pooling, check population, outcome, time point, design, and effect-measure compatibility.

## Limitations and safety
- AI retrieval over the curated library is keyword-based, not vector/semantic RAG.
- AI preliminary screening uses the abstract only; full-text verification is required.
- Search results and local queue records are not shared between teammates unless exported and exchanged.
- The current starter records still require independent bibliographic and scientific verification.
- The statistical calculator does not decide whether studies are suitable to pool.
- Do not enter patient-identifying information or personal medical records.
- Lupuscope is a research/education prototype, not a diagnostic or treatment tool.
- The default model name is based on the current API quickstart; verify model access in the API project if the provider returns a model-access error.
