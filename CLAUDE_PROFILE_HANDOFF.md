# Brijesh: Profile and Cross-Chat Handoff

_Last compiled 6 November 2026 from the available Codex and ChatGPT history, current workspace instructions, and the canonical resume library. This is a practical transfer profile, not a verbatim export of every conversation._

## How to use this handoff

Treat this file as a starting memory for future conversations. Details marked **confirmed** came from direct user confirmation or authoritative documents; **uncertain** means a chat title, context, old note, or inference is the only evidence. For current status, recheck the relevant app, inbox, or project. Do not treat old application status as current.

The available chat connector exposes conversation titles and summaries and allows reading selected threads; it does not provide a one-click full archive export here. Accordingly, this file summarizes recurring facts and topics and points to the canonical source files. It does not reproduce every message or every unrelated one-off question.

## Identity and context

- Name: Brijesh Kumar Kushwaha (resume header often uses “Brijesh Kushwaha”).
- Base: Bengaluru, India. Timezone: Asia/Kolkata (Asia/Calcutta).
- Confirmed professional contacts: +91 8050578803; bkushwaha.dev@gmail.com; brijeshkushwaha.2025@gmail.com; brijeshkushwaha6636@gmail.com.
- Public profiles recorded in job-search files: GitHub `github.com/bsingh6636`, LinkedIn `linkedin.com/in/bsingh6636`, portfolio `brijeshhq.com` (the handoff noted open issues; check live before relying on it).
- A job-search handoff says Ayush prepared material for his friend Brijesh and that both may use the job-search project. Therefore, do not assume every first-person “I” in older job-search chats refers to Brijesh. Ask or infer from context when attribution matters.
- Some ChatGPT activity is clearly about medical/ENT/OB-GYN study and exam questions, translations, diagrams, and other general queries. The account-level history alone does not establish whether these are Brijesh's studies, another person's study support, or questions asked on someone else's behalf.

## Current professional profile (latest known)

Brijesh is a full-stack / MERN-oriented software developer with about two years of professional experience. Official Vedak employment: **Full Stack Developer**, November 2024–September 2026. His role ended in September 2026; he has described himself as an immediate joiner, with notice served. Current job-search preferences and salary were updated through early November 2026.

- Location: Bengaluru; Bengaluru roles are convenient, and he is open to relocation after selection. Do not promise in-person interviews in another city; request virtual interviews. Onboarding or laptop collection is a separate logistics decision.
- Target: full-stack, MERN, Node/backend, frontend, Python backend and AI/RAG roles when supported by the job description. Job-search history often targets SDE-1/SDE-2 and values startups. Judge each role by real fit; do not reject solely for non-Bengaluru location or lower published pay.
- Availability: immediate joiner.
- Last drawn compensation: INR 7.2 LPA (not current compensation; fixed/variable split unknown).
- Expected compensation: default INR 10 LPA, negotiable. INR 9.5 LPA or even INR 8 LPA may be acceptable depending on role/company, but do not volunteer the floor in initial outreach.
- Academic eligibility: no active academic backlogs, confirmed 3 November 2026; this does not confirm no historical backlogs.
- Willing to consider a Wipro full-time employment transition if selected, subject to reviewing offer terms. This is not unconditional acceptance of an unseen offer, C2C rate, staffing agreement, or submission contract.

### Short professional introduction

“I'm Brijesh, a Bengaluru-based Full Stack Developer with about two years of experience building production web applications using React, Node.js, Express, and MySQL. At Vedak I worked across customer-facing portals, backend services and integrations, including a Zoom meeting and recording workflow. I also have production experience with Python-based retrieval and LLM integrations. I'm available immediately and open to relocation after selection.”

Adjust emphasis to each role. Do not include Python/AI for plain MERN/frontend/Node applications unless requested by the JD.

## Verified work and technical experience

### Vedak (expert-network platform), November 2024–September 2026

- Production full-stack work with React, Node.js/Express and MySQL. The role title on employment records is Full Stack Developer. “Full Stack Engineer (MERN)” may be used as a headline, while the employer role line should match the record.
- Built/maintained customer-facing client and expert portals integrated with an internal team portal. Client portal features include scheduling/rescheduling/cancellation, availability, expert status, and recordings. Expert portal supports profile/opportunity viewing and GST detail upload. Team versus individual ownership and portal-specific stacks are not fully established.
- Integrated Zoom Meeting SDK into the platform and worked on the recording lifecycle: webhook-driven recording ingestion to AWS S3, idempotency/retries, transcript/recording delivery, and authenticated/authorized playback. Use “signed tokens for host and attendee roles”; whether Brijesh generated the signature himself is unconfirmed.
- Composite dedup key confirmed as Zoom meeting ID + session ID + recording file ID.
- Boolean search over expert profiles and an expert rating/filtering feature; exact implementation and relationship between the features are unknown.
- Activity events handled through AWS SQS and a separate consumer service, with batching, retries and dead-letter handling.
- MySQL/Redis-backed job scheduler replacing host crontab, with execution history, Datadog failure alerts and schedule changes without redeployment. Redis is a lock, not cache. Planned/led cutover; exact deployment story is not fully confirmed.
- Two-way enterprise client integration: data/API sync in both directions, including new experts and call schedules; client name is confidential.
- Internal npm package centralizes Sequelize models and migrations, consumed by multiple backend repositories. Each change publishes a new package version; backends install the required version. Do not claim semantic-versioning policy or tooling unless verified.
- Frontend work is substantial: first three months included Material UI to Shadcn/ui migration; React, Redux/Redux Toolkit, Context API, Webpack and Babel; AWS CloudFront confirmed.
- Socket.IO notifications supported 500+ concurrent users (confirmed in prior handoff); client reconnect/replay details need care.
- CRM reporting module from requirements through React UI to production.
- Bundle-size reduction of 35%, and load time from 3.2s to 2.4s were recorded in the handoff; exact sizes and measurement method remain open.
- A production incident story: JWT secret mismatch after partial service restart, diagnosed and fixed; team then adopted advance notice for secret rotations.
- Python production experience at Vedak: internal-document retrieval chatbot using embeddings, PostgreSQL/pgvector and backend LLM integration; an OpenAI Assistants API classification service is also recorded. Exact embedding model, chunking, volumes, evaluation, usage and some architecture details remain open.

### Other confirmed work / projects

- FastAPI webhook service for a Confluencr take-home was built by Brijesh himself. Do not attribute his authorship to Claude Code. It is not evidence of two years of Python/FastAPI experience.
- A separate RAG learning sprint uses FastAPI, PostgreSQL/pgvector, Claude through an API gateway for generation and Gemini embeddings (historical choices); Brijesh's hard rule for that repo was to type code himself and use AI for review/learning only. Check whether this project is still active before giving next steps.
- A Python profile scraper exists but Brijesh explicitly excluded it from resumes and spoken introductions.
- Supabase use is confirmed, but scope and duration are unspecified. It does not establish Next.js experience.
- MongoDB is personal-project work only, not production/Vedak experience. MySQL is the production database.
- No hands-on LangGraph; no model training/fine-tuning. Do not claim PyTorch/Hugging Face model training, LoRA/QLoRA/PEFT, mobile production experience, or Next.js/NestJS expertise without new evidence.
- Do not claim React Native experience. A direct application-specific confirmation allowed saying he can code/debug without AI tools for one role; this does not establish framework experience.
- Do not rewrite Vedak's work to match a JD's stack. Do not claim two years specifically of Python, FastAPI, AI, TypeScript or DevOps.

### Metrics / details to verify before interview claims

The full handoff lists unresolved measurement/implementation details: chatbot usage/latency/cost and retrieval configuration; portal stack/team/user counts and scheduling edge cases; Zoom signature origin; queue identity and post-third-failure behavior; exact bundle sizes and metric; how 45% MTTR was measured; scheduler lock-expiry behavior; CORS proxy SSRF controls; Boolean search parser/operator details; number of repositories using npm package; and exact scale of integrations/events. Do not invent numbers or architecture.

## Job-search preferences and workflow

The authoritative detailed guide is `C:\Users\bsing\Downloads\resume\00_Master_Index\Job_Search_Lessons_And_Preferences.md`. Read it before job-search work; it contains newer corrections than older handoffs.

- Canonical resume library is `C:\Users\bsing\Downloads\resume`; do not create a parallel library. Read its `AGENTS.md`, `00_Master_Index\Resume_Import_2026-10-27_AI.md`, and current handoff as needed.
- Current authoritative detailed handoff: `C:\Users\bsing\Downloads\resume\04_Source_Files\Profile_Handoffs\Brijesh_Kushwaha_Complete_Job_Search_Handoff_2026-10-27.md` (long, with project stories, gaps, interview prep, learning tracks and historical chat index).
- Latest known non-AI full-stack PDF: `01_Active_Resumes\02_Full_Stack\Brijesh_FullStack_React_Node_2026-11-03.pdf`.
- GenAI/RAG resume only for JDs wanting Python/AI; plain full-stack/MERN/frontend/Node resumes must not include Python chatbot, LLM classifier, RAG or AI skill lines.
- Never use a resume whose positioning mismatches the role, even as a stopgap. Inspect actual PDF text and hyperlink annotations, not only its filename. Review full JD, including project-link, location, interview, experience, subject and channel requirements.
- A general GitHub profile or portfolio URL does not satisfy a recruiter requirement for direct project links in the resume. Verify project URLs; never guess or expose private portals/credentials/client confidential work.
- Reuse existing suitable PDFs. If none fits, explain gaps and prepare a `.tex` source for the established Overleaf workflow; user compiles, reviews the exported PDF, then it is audited before use. Preserve originals and distinct versions.
- New company-specific resumes go under `02_Company_Tailored/<Company>` and editable sources under `04_Source_Files`. Exclude Sahayog Crowdfunding from newly tailored resumes; do not alter historical originals.
- For outreach, tailor emphasis to the actual JD and supported experience. Keep emails natural, clean, accurate and concise. Never use em dashes, stray angle markers, placeholders, or unfinished notes.
- Recruiter replies belong in the original thread and original Gmail account. Inspect saved drafts and remove malformed quote history while preserving thread headers.
- Three known Gmail accounts: primary `bkushwaha.dev@gmail.com`; second `brijeshkushwaha.2025@gmail.com`; third `brijeshkushwaha6636@gmail.com`. Latest standing preference (1 Nov 2026): use the second account for new applications; follow up from the original sender. Confirm connected-account metadata before action.
- Check all three Sent folders/threads before applying to reposts or a different recruiter address. Do not duplicate verified sends. A new address/repost is not automatically a new application.
- Before a send, present exact subject, sender, recipients, body, attachment/path and status. Approval authorizes only the reviewed version; material changes require review. Verify the sent message after sending. A sent state does not prove delivery.
- Drafting a WhatsApp/LinkedIn message is not authorization to send. Use only the requested channel and do not imply a referrer knows a recipient unless confirmed.
- Follow-up checks are after two working days. Check replies, rejection, bounce and previous follow-ups first; prepare exact follow-up for review. Daily mailbox monitoring was requested as read-only, reporting only meaningful recruiter replies, interviews, deadlines, rejections, delivery/access issues; no repeated no-news updates or automatic sends.
- Salary default INR 10 LPA negotiable. Relocation open after selection; virtual interviews requested.
- Recent contacts saved for future email drafts (5 Nov 2026): Varun Kondagadapa, `varun.kondagadapa@simbian.ai` (Simbian AI); Lalit Mishra, `gamewithlalit@gmail.com`, LinkedIn `linkedin.com/in/lalit-mishra-a588321b/`. They were queued for outreach, not confirmed as sent.

## Known job-search history and status caveat

The 27 Oct handoff reports a search spanning Naukri, Wellfound, LinkedIn, Instahyre, Cutshort, Hirist, TalBoss and Kula; referrals and applying soon after a post performed best. Historical processes included a Mentblue introduction, Confluencr take-home, Netcore process that went silent, and ClearFeed outreach; these outcomes are stale/unknown unless rechecked.

The 6 Nov chat titles show continued screening and applications across roles/companies including ITProfound, MicroGenesis, FledgeHealth, Adiras Technologies, Mantra Labs, Numino Labs, Malvern Tech, Trueigtech, Codersbrain, Dicetek, Qubryx and others. Treat these as topics discussed, not proof of application or current status. Check live email/application receipts. Recent verified send receipts and non-duplicate rules are in the preference file and `pending_applications.md`.

## Learning and interview style

- User has asked for interview-focused help around JavaScript/Node/React fundamentals, backend system design, FastAPI, RAG/LLM applications, and application/interview communication.
- Historical learning preferences: beginner-friendly, concise, practical, interview oriented; explain a concept with a small example, let the learner attempt first, give hints before full solutions, and review correctness, edge cases and complexity.
- A past DSA plan used JavaScript, six weeks, with arrays/hashing, strings/two pointers, sliding window/stack, binary search/linked lists, recursion/trees, heaps/graphs/intro DP. Old handoff says only W1D1 progress at that time; this is not necessarily current.
- A RAG sprint plan prioritized learning by building and being able to explain decisions unaided. Check current repo and user preference before writing code for it.
- Job search is important and has caused frustration/low morale at times. Prefer concrete, truthful next steps and avoid unsupported reassurance or inflated claims.

## Broader topics seen in ChatGPT history (account-level, attribution may be uncertain)

Available titles/summaries include:

- Medical/ENT and obstetrics/gynecology learning: ENT teaching, middle-ear topics, Waldeyer ring, SOM, and obstetric/gynecologic concepts (molar pregnancy, breech, postpartum hemorrhage, eclampsia, placenta problems, cerclage, PID, HSG, HRT, IUI/IVF, pap smear, pregnancy nutrition). Many requests asked for easy diagrams, photogenic/pictorial explanations, concise subjectwise answers, translations, and exam date/time conversions. This is evidence of recurring study-support use, not a confirmed medical qualification or personal health history.
- Career and job-search support: resume matching, recruiter emails, recent email checks, application follow-ups, job trustworthiness, recruiter consultancies, interview prep, and remote coding setup.
- Software/AI learning and product research: Claude/API offerings, SaaS, AI/LLM and RAG topics, machine-learning types, AWS Bedrock, API alternatives, FastAPI, Codex CLI, remote laptop coding setup.
- Personal/general questions: translations (English/Nepali/Hepne), Nepal-related location/date questions, coffee/liver effects, burping, supplements/probiotics, electronics/Apple notes and MacBook accessories, motorcycle parts/pricing, presentations/PDF creation, financial reports, privacy, MetaMask warnings, refunds/billing complaints, visa SOP wording and sports/current-events queries.
- These topics should not be turned into personal facts. For example, asking about a disease does not mean the user has it; asking about a country, product, exam or refund does not establish residence, ownership or status.

## Coding and project history visible in Codex

Chat/project titles indicate recurring hands-on work on:

- Personal portfolio (`myPortfolio`).
- Sahayog crowdfunding application, including API/UI fixes and production-readiness review. User instruction: exclude this project from newly created/tailored resumes, while preserving old documents.
- RAG service and `ai_learning_2`, including evaluation cases and baseline work.
- Walnut Folks assessment/API: Python/FastAPI, setup, Docker/AWS/Nginx deployment, website reachability and port conflicts.
- Municipal admin web/backend work: Brevo email flows, password reset, invited-admin email, rate limits.
- Other web projects with Node/React/TypeScript, SEO/sitemap, auth and deployment work; details should be retrieved from the relevant project/chat rather than inferred from titles.
- Cloud/learning topics include AWS Bedrock, RAG, Docker, Nginx and CI/CD.

Project titles are pointers, not complete implementation records. Inspect repositories and chat transcripts before stating a specific implementation as current.

## Recent visible conversation index

This compact index summarizes titles exposed by the chat-history connector around 6 Nov 2026. It is not an exhaustive transcript export.

### Codex chats (recent)

- Summarize profile and memories (this transfer task).
- Check emails for urgent items.
- Review Full Stack Developer role (ITProfound, React/Angular/Node/NestJS).
- Review resume management prompt.
- Salvage unique pendrive files.
- Prepare for MicroGenesis VP interview.
- Review FapHouse billing complaint.
- Draft LinkedIn open-to-work post.
- Find FledgeHealth backend role.
- Draft interview follow-up emails.
- Rate resume against job description.
- Check Python role and connect (Adiras Technologies).
- Review developer job opportunities (Mantra Labs, Numino Labs, Malvern Tech).
- Prepare job applications (Trueigtech, Codersbrain, Dicetek).
- Review MERN interview invite (MicroGenesis).
- Build a UK wind forecast app.
- Plan job-ready full-stack path; research in-demand AI skills; apply to Red Road Healthcare.
- Earlier Codex projects include Sahyog crowdfunding, Walnut Folks assessments/deployment, municipal admin web, Python/TypeScript issues, SEO/sitemap, and coding environment troubleshooting.

### ChatGPT history patterns (recent titles)

Many short general-knowledge/study chats have no accessible summary, so their titles are the evidence available. Recent titles include Remote laptop coding setup; PrepLadder ENT Teacher; Compare Job Opportunities; Check Sent Email; VM Architecture Differences; Business Management Characteristics; Create Chinese Medical Law PDF; English Translation; Bifilac Uses Explained; Job Application Emails; Frontend Application Email; Claude Ideas for ASUS Monitor; Check Recruiter Emails; World Toughest Exams List; SaaS Product Explained; Finalize video prompt; Nepali Date Conversion; Waldeyer Ring diagram; INI CET exam date; Molar pregnancy overview; Amazon Claude Financial Report; Compare API Alternatives; recent recruiter emails; medical diagrams and definitions; Resume comparison; FastAPI assessment; Claude API offer explained; Connect Gmail to CLI; visa SOP rewriting; Bitcoin/MetaMask warning; and general translation, refunds and product questions.

## Privacy and transfer notes

This file includes personal contact details because the user asked for a complete profile handoff. Share it only with the intended assistant/account. Avoid placing passwords, access tokens, private client data, or confidential portal content in a prompt. The source handoff and job-search preference file may contain more detail and history; upload those separately to Claude when detailed job-search continuity is needed.

## Primary source files to carry over

1. `C:\Users\bsing\Downloads\resume\00_Master_Index\Job_Search_Lessons_And_Preferences.md` — latest job-search rules and corrections.
2. `C:\Users\bsing\Downloads\resume\04_Source_Files\Profile_Handoffs\Brijesh_Kushwaha_Complete_Job_Search_Handoff_2026-10-27.md` — extensive background, projects, interview stories, gaps and historical chat index.
3. `C:\Users\bsing\Downloads\resume\AGENTS.md` — canonical resume-library workflow and historical guidance.
4. `C:\Users\bsing\OneDrive\Documents\ChatGPT\job apply\pending_applications.md` — application tracker; check latest entries and live receipts before acting.
5. `C:\Users\bsing\OneDrive\Desktop\projects\rag-service\PROJECT_SUMMARY.md` and repository README/eval records — current RAG project state; inspect latest before continuing.

---

## Prompt to give Claude

Use the attached “Brijesh: Profile and Cross-Chat Handoff” as background memory, not as unquestionable truth. Treat confirmed facts as reusable, preserve the listed exclusions and job-search workflow, and distinguish the account user's identity from material that may have been asked on behalf of another person. For current applications, inbox state, project status, compensation or dates, verify the latest source before acting. Ask a concise question only when a missing fact materially affects the result. Do not invent experience, metrics, project URLs or send status.
