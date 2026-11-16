# Operating playbook
## First session
The candidate opens the folder in their AI coding agent and either pastes a job posting ("Help me apply for this job", which routes to create-targeted-resume and chains back through setup) or says "Use start-job-search". Setup installs uv if needed (with consent), initializes the workspace, and asks for preferred name, contact details for applications, desired roles, geography, and any existing resumes or CVs. Accept incomplete inputs and keep missing facts in open_questions. Collect career inventory and writing samples independently so one does not block the other.

## Skills chain
Every skill starts by running `status`, which lists the prerequisites still missing in order: contact details, then the career inventory (ending with `cv-reviewed`), then the voice or a candidate-chosen neutral draft. A skill that finds one missing follows the prerequisite skill to completion and then resumes. So a candidate can begin with a job posting on a fresh install: the posting is saved, setup and the career interview and voice learning happen as needed, and drafting continues afterwards.

## Build once, improve continuously
Select writings → retain authored excerpts and provenance → learn a draft voice → calibrate → generate the candidate voice skill. Import old resumes and CVs as sources and extract their entries as proposed claims → ingest transcripts and certificates into education entries with exact degree status and course lists → interview to confirm and expand, every question optional → for thin roles, fetch a matching job description, or propose typical duties for that title and organization when none is found, and offer a checklist to tick → ask what the documents miss and reconstruct each named project from candidate-selected materials with capture-project → inventory anything else → render the exhaustive CV. Fetched postings are memory aids kept as unregistered reference snapshots; only ticked duties become claims. Keep older detail even when it is not currently useful. Resolve discrepancies by recording both accounts and asking a targeted question; never silently choose the more impressive claim.

## Per job
Capture posting text, URL, company, role, date, and application instructions. Decompose requirements, map confirmed claims, identify real gaps, choose examples, draft resume.yml and build it, draft letter with voice skill, audit, export, and visually inspect. Save original posting even if its link later expires. Revisions stay in the same job folder, with candidate feedback in review.md. A filename is not evidence of approval. Job statuses can be draft, reviewed, ready, submitted, interviewing, closed; update submitted only when the user reports or explicitly performs submission. `uv run -q scripts/hunt.py status` lists every packet. When the profile changes after a packet was drafted, validate flags the active packet; recheck its evidence, then `refresh-snapshot` it.

## Useful prompts
- “Here are three selected professional emails and a project writeup. Build my corpus, excluding quoted messages.”
- “Interview me one role at a time to assemble an exhaustive CV. Ask about transferable skills and unpaid projects too.”
- “A few years ago I project-managed a relative's cross-country move. Read my emails with the movers from that spring and my inventory spreadsheet, and write it up.”
- “Make a two-page resume for this posting. List requirements I cannot currently evidence.”
- “Write a 250-word cover letter using my approved voice; avoid claiming interest I haven't expressed.”
- “I rewrote the opening. Use my edit as feedback, not permission to add unrelated facts.”

## Export
The resume is drafted as resume.yml and rendered by [YAMLResume](https://github.com/yamlresume/yamlresume), an open-source resume compiler: `build-resume` writes resume.docx and resume.pdf into the job folder. It uses a `yamlresume` already on PATH; otherwise, with the candidate's consent, `--fetch` downloads one pinned release from npm, which needs Node.js 22 or later. The PDF is typeset by Typst, LaTeX, or LibreOffice, whichever is available in that order. Typst needs no install: `--fetch` lets uv download the pinned `typst` package from PyPI, compiler and fonts included, on macOS, Linux, and Windows, and later builds reuse uv's cache. LaTeX is used when Tectonic or xelatex is already installed (`brew install tectonic`; Tectonic also publishes Linux and Windows builds); Tectonic downloads the TeX files it needs on its first build. Everything runs on this machine and uploads nothing. YAMLResume's `ai` commands do upload, and are never used: the agent running the kit does that work itself, drafting from confirmed claims and translating into `resume.LANG.yml` on request. Without it, the agent produces the files from resume.yml with its own document tools.

The cover letter is drafted in Markdown. Optional `export` uses an existing Pandoc installation; it does not download dependencies. PDF output also requires a configured Pandoc PDF engine. When Pandoc is absent, which is the default on a fresh Mac, the agent produces the DOCX or PDF with its own document tools from the final Markdown and saves it beside it in the job folder. Inspect final pages with the relevant document/PDF tools; check page breaks, margins, bullet wrapping, links, and extracted reading order. If export tools are unavailable, deliver Markdown and say what remains. No layout approval is implied by successful export.

## Repository layout
- `.agents/skills/`: the workflow skills. `.claude/skills/` holds symbolic links to the same folders so Claude Code lists them as slash commands and triggers them by description; on Windows those links may check out as plain text files, and routing through `AGENTS.md` still works. `AGENTS.md` routes requests; `CLAUDE.md` points Claude at it.
- `templates/`: empty JSON data contracts, the resume.yml starting point, and Markdown output templates.
- `workspace/`: ignored personal data, source excerpts, full CV, generated voice skill, and job packets. Create it on each machine with `init`, or restore the candidate's own backup zip so `workspace/` sits at the top of the folder; never copy another person's.
- `scripts/hunt.py`: bookkeeping only. It initializes, registers writing samples, renders the full CV, scaffolds applications, validates references, backs up, builds resumes with YAMLResume, and exports with Pandoc. The agent does all synthesis and writing.

JSON is the canonical editable data; Markdown is the review format. The master CV keeps every detail and short resumes are generated as separate views. IDs connect sources to claims to resume and letter evidence, so every sentence in a draft can be traced back to its evidence.

## Commands
The agent runs these; the candidate never needs to.
```bash
uv run -q scripts/hunt.py init
uv run -q scripts/hunt.py status
uv run -q scripts/hunt.py add-sample path/to/authored-excerpt.txt --id sample-001 --genre email --locator 'selected email, authored body' --authorship candidate
uv run -q scripts/hunt.py add-source path/to/old-resume.pdf --id resume-2021 --kind document
uv run -q scripts/hunt.py add-interview
uv run -q scripts/hunt.py cv-reviewed
uv run -q scripts/hunt.py render-cv
uv run -q scripts/hunt.py new-job acme coordinator --url https://example.com/job --description path/to/job.txt
uv run -q scripts/hunt.py validate
uv run -q scripts/hunt.py refresh-snapshot acme-coordinator
uv run -q scripts/hunt.py backup --dest /path/to/private/folder   # default ~/Documents/job-hunt-kit-backups, which may be cloud-synced
uv run -q scripts/hunt.py build-resume acme-coordinator   # --paper a4; --pdf typst|latex|docx; --lang fr; --fetch to download YAMLResume and Typst, with consent
uv run -q scripts/hunt.py export workspace/applications/acme-coordinator/cover-letter.md --format docx
uv run -q python -m unittest discover -s tests -v
```
- `add-sample` takes UTF-8 `.txt` or `.md` excerpts. For PDF, DOCX, or mailbox formats, have the agent extract and review the text first; OCR errors, quoted replies, signatures, and other authors must be removed or attributed.
- `add-source` copies an old resume or other career document into `workspace/sources/` and registers it in profile.json as evidence. Claims extracted from it start as proposed.
- `add-interview` starts or reopens a dated transcript registered as a source; the agent writes answers there as A1, A2, ... and claims cite them. `cv-reviewed` records that the inventory has had a full pass.
- `validate` ignores the profile snapshot until a packet has requirements or evidence, then flags draft, reviewed, and ready applications whose profile changed. After the agent rechecks that packet's evidence, `refresh-snapshot` re-pins it. Submitted, interviewing, and closed applications are not checked. A packet with `voice_mode: neutral` may reach reviewed and ready without an approved voice.
- `backup` zips `workspace/` with a timestamp. To restore on another machine, unzip it at the top of a fresh copy of this folder so `workspace/` is created there, then run `status`.
- `build-resume` checks resume.yml for placeholders and for dates the renderer would misprint, renders it, and replaces the built files in the job folder. It passes YAMLResume's warnings through; a packet drafted earlier as resume.md still goes through `export`.
- `export` needs Pandoc. If it is not installed, the agent produces the DOCX or PDF with its own document tools instead, before calling a packet ready.
- The CLI never fetches URLs or accesses accounts. If a posting cannot be read, paste its description.
