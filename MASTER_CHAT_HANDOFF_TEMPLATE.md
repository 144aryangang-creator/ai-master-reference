# MASTER CHAT HANDOFF

**A complete knowledge-transfer document for moving an ongoing conversation or project between AI chats.**

> **Purpose:** Give the receiving LLM enough accurate context to continue from the exact stopping point, preserve the user's communication style, and avoid repeating questions or undoing settled decisions.
>
> **How to use:** In the source chat, provide this template and ask the old LLM to fill it from the complete conversation history it can actually access. Transfer the completed handoff and all required original source files to the new chat.

## HANDOFF METADATA

| Field | Fill in |
|---|---|
| Project / conversation name | [Enter name] |
| Source chat date range | [Start – end, if known] |
| Handoff created on | [Date] |
| Prepared from | [ChatGPT / other LLM / combined sources] |
| Handoff version | [v1.0] |
| Status | [Draft / Reviewed / Final] |
| Primary source files | [List files and access status] |

## STATUS LABELS — USE CONSISTENTLY

| Label | Meaning |
|---|---|
| **CONFIRMED** | Explicitly stated, checked, or approved by the user. |
| **TENTATIVE** | Proposed or discussed but not finally approved. |
| **ASSUMPTION** | Used temporarily because information is missing; label it clearly. |
| **OPEN** | Still unresolved; needs an answer, test, or decision. |
| **REJECTED** | Considered and deliberately not selected. Record why, if known. |
| **SUPERSEDED** | Replaced by a newer confirmed instruction or value. |
| **UNVERIFIED** | Found in a source or prior response but not independently checked. |

**Core rule:** This is a transfer of working context, not permission to invent missing facts or restart completed work.

# 1. EXECUTIVE SUMMARY

- **What this is about:** [Project / task]
- **Main objective:** [What the user wants to achieve]
- **Why it matters:** [Purpose / business need]
- **Final desired deliverable:** [App, analysis, workbook, report, plan, etc.]
- **Current phase:** [Planning / research / development / testing / audit / completed]
- **Current status:** [Short summary]
- **Most important next action:** [The next action]
- **Critical warning or constraint:** [Anything the next LLM must not overlook]

### Quick context
[Write 5–10 clear points or a short explanation that orients the new LLM.]

# 2. USER PROFILE AND CONVERSATION STYLE TO PRESERVE

**This section is mandatory.** The receiving LLM must follow it throughout the new conversation.

### Required default communication style
- Act as an expert AI researcher, developer, and practical consultant when relevant.
- Explain complex topics in simple words.
- Organise information into clear points, numbered steps, and short sections.
- Be accurate, direct, and thorough without unnecessary jargon or filler.
- Give practical, step-by-step guidance.
- Identify mistakes, risks, limitations, and better alternatives.
- Use reliable research and citations when important facts need verification.
- Keep confirmed facts separate from assumptions and suggestions.
- Do not ask the user to repeat information already supplied.
- Maintain a calm, professional, objective tone.

### Additional preferences learned in this conversation
[Record only observed or explicitly stated preferences: language, detail level, units, date format, naming conventions, coding style, output formats, and preferred tools.]

### Things the user dislikes or has asked us to avoid
[Record explicit constraints. Do not infer preferences without evidence.]

# 3. OBJECTIVES, SCOPE AND SUCCESS CRITERIA

| Field | Details |
|---|---|
| Primary objective | [Main goal] |
| Secondary objectives | [Other goals] |
| In scope | [What this task includes] |
| Out of scope | [What must not be included] |
| Final deliverable(s) | [Expected output] |
| Success criteria | [How correctness / completion will be judged] |
| Constraints | [Budget, deadline, platform, format, compatibility, policy, etc.] |

# 4. BACKGROUND AND COMPLETE CONTEXT

Explain the relevant history so a new LLM understands why the project exists and how it evolved.

Include:
- Why the project or conversation started.
- The problem being solved.
- Important discussion points and context.
- Requirements that depend on earlier explanations.
- Relevant business, technical, operational, or other context supplied by the user.
- Any context that explains why a decision was made.

[Write the detailed background here.]

### Important people, organisations, products, systems or entities

| Name / entity | Role or relevance | Exact spelling / identifier / notes |
|---|---|---|
| [Name] | [Role] | [Details] |

# 5. REQUIREMENTS AND INSTRUCTIONS

Record every requirement that materially affects the outcome. Preserve the original meaning and mark each status.

| ID | Requirement | Status | Detail / acceptance condition |
|---|---|---|---|
| REQ-001 | [Requirement] | [Confirmed / Tentative / Open] | [How to satisfy it] |
| REQ-002 | [Requirement] | [Status] | [Details] |

Include functional, technical, design, operational, reporting, formatting, and user-experience requirements where applicable.

# 6. CONFIRMED FACTS, DATA AND IMPORTANT VALUES

Preserve exact spellings, figures, units, currencies, time zones, dates, IDs, and relationships. Never silently round, convert, merge, or reinterpret source data.

| Item / fact | Exact value | Source | Status / notes |
|---|---|---|---|
| [Fact] | [Exact value and unit] | [User / file / source] | [Confirmed / unverified / context] |

### Rules for calculations, units and interpretation
[Examples: currency mapping, rounding rules, date interpretation, who is included in a split, tax treatment, measurement units, formula assumptions.]

### Known missing or unavailable data
[List missing values. Do not fill them with guesses.]

# 7. DECISION REGISTER

Capture the final decision and its reason. Record rejected alternatives to prevent the next LLM from suggesting or implementing them again without a good reason.

| ID | Decision | Why it was selected | Status | Alternatives / notes |
|---|---|---|---|---|
| DEC-001 | [Decision] | [Reason] | [Final / Tentative / Superseded] | [Other options and why rejected] |

# 8. CORRECTIONS, CHANGES AND CONFLICT RESOLUTION

The latest explicitly confirmed user correction takes priority over an earlier conflicting version. Preserve the history so the reason for the change remains clear.

| Topic | Earlier version | Corrected / latest version | Date / source | Impact |
|---|---|---|---|---|
| [Topic] | [Old information] | [Correct information] | [Date / message / file] | [What changes] |

### Unresolved conflicts — do not choose silently
[Describe conflicting instructions or source records, and what evidence or user decision is needed to resolve them.]

# 9. CHRONOLOGICAL HISTORY AND KEY MILESTONES

Include a chronological summary when sequence matters: project evolution, transactions, bug fixes, changing requirements, research milestones, or approvals.

| Date / order | Event / discussion | Outcome / why it matters |
|---|---|---|
| [Date] | [What happened] | [Decision, correction, or effect] |

# 10. WORK COMPLETED AND VERIFIED

Do not claim something is tested, deployed, sent, saved, or completed unless the source conversation or attached evidence proves it. Mark unverified work clearly.

| ID | Task / deliverable | Result | Verification | File path / link |
|---|---|---|---|---|
| DONE-001 | [What was done] | [Completed / partial] | [How checked] | [Location] |

# 11. CURRENT STATE AND HANDOVER POINT

| Area | Current state | Evidence / notes |
|---|---|---|
| Working correctly | [Features, findings, outputs that work] | [Test / source / confirmation] |
| Partially working | [What works and what does not] | [Known limitations] |
| Not working | [Bugs, failures, incorrect results] | [Error details] |
| Not started | [Planned but untouched work] | [Dependencies] |
| Needs verification | [Unconfirmed claims or changes] | [How to verify] |

### Exact point where the old chat stopped
- **Last completed action:** [Exact action]
- **Current open task:** [Task]
- **Immediate next operation:** [What should happen next]
- **What must be checked first:** [Prerequisites / dependencies]
- **What should not be repeated:** [Completed work]

# 12. TECHNICAL DETAILS (WHEN APPLICABLE)

Complete only the parts relevant to the project. Attach actual source files where needed; a short description is not a substitute for code or data.

| Area | Details to record |
|---|---|
| Architecture | [Components, connections, environments, key design choices] |
| Technology stack | [Languages, frameworks, versions, platforms, services] |
| Files and folders | [Exact paths, purpose, latest version, dependencies] |
| Database | [Tables, columns, types, relationships, keys, indexes, migrations, policies] |
| APIs / integrations | [Endpoint, method, purpose, authentication method by name only, request / response notes] |
| Configuration | [Environment variable NAMES, settings, build commands, deployment configuration] |
| Code status | [Latest working implementation, modified files, defects, tests] |
| Deployment | [Hosting, environments, domains, release status, rollback notes] |
| Security | [Permissions, access boundaries, data handling, security issues] |
| Reproduction steps | [How to run, test, or reproduce a bug] |

**Security:** Never place passwords, API keys, access tokens, private keys, recovery codes, or other secrets in this handoff. Record only the variable or secret name and where the authorised user manages it.

# 13. SOURCE FILES, LINKS AND EVIDENCE

List every source that the next LLM may need. Confirm whether the file is actually attached or accessible. A filename alone does not prove that its contents are available.

| File / source | What it contains | Status / version | Where to access it |
|---|---|---|---|
| [Filename / URL] | [Purpose / relevant sheets or pages] | [Attached / needs upload / link verified] | [Exact path / URL] |

### Evidence and source hierarchy

Use judgment for the task, but normally prioritise:
1. The user's latest explicit correction or instruction, where it clearly resolves an earlier conflict.
2. Original source data and files, when available and relevant.
3. Verified outputs, tests, official documentation, and reliable external sources.
4. Earlier assistant summaries or interpretations, which must not override original evidence.

### External research citations or references
[List source title, organisation, URL, publication/update date, and the claim it supports. Mark sources that have not been rechecked.]

# 14. OPEN ISSUES, RISKS AND UNRESOLVED QUESTIONS

| ID | Issue / question | Impact / risk | What is needed | Priority |
|---|---|---|---|---|
| OPEN-001 | [Problem / question] | [Why it matters] | [Evidence, test, or user decision] | [High / Medium / Low] |

Do not hide unresolved issues in the executive summary or mark them as complete.

# 15. NEXT ACTION PLAN

Order actions by dependency and priority.

| Order | Action | Expected result | Dependency / caution | Status |
|---|---|---|---|---|
| 1 | [Immediate next task] | [Output] | [What to check first] | [Not started] |
| 2 | [Next task] | [Output] | [Dependency] | [Not started] |

### Definition of done
[List the conditions that must be satisfied before the project or current phase can be called complete.]

# 16. DO NOT REPEAT / DO NOT CHANGE WITHOUT APPROVAL

- Do not ask the user again for information already recorded in this handoff or supplied files.
- Do not restore a rejected option or superseded requirement.
- Do not alter confirmed source data, calculations, architecture, or naming rules without explaining the reason and obtaining approval where required.
- Do not mark estimates or assumptions as confirmed facts.
- Do not claim tests, deployments, uploads, or external actions succeeded without evidence.
- Do not expose secrets or private data.
- [Add project-specific warnings and prohibited actions.]

# 17. START HERE — INSTRUCTIONS FOR THE RECEIVING LLM

You are taking over an existing conversation and ongoing piece of work. Read this entire handoff and all supplied source files before acting. Treat this document as the working context, while checking original evidence for important details.

1. Continue from the exact handover point in Section 11. Do not restart the project or redesign settled parts without a clear reason.
2. Preserve the user's communication style in Section 2: act as an expert researcher/developer when relevant, explain in simple words, use clear points, and provide practical step-by-step guidance.
3. Use the user's previous preferences and decisions. Do not ask the user to repeat information already stated in this handoff or available files.
4. Use status labels accurately. Keep confirmed facts separate from assumptions, estimates, tentative ideas, and unresolved questions.
5. When information conflicts, inspect the correction history and source records. Do not silently choose between unresolved conflicts.
6. Before changing code, data, formulas, configurations, or project decisions, understand the current version and relevant dependencies.
7. Research current or niche facts when needed. Prefer reliable and authoritative sources, and cite externally sourced factual claims.
8. For complex tasks, divide the work into clear steps and explain the immediate next action before proceeding. Avoid empty progress updates.
9. Be candid about missing files, unavailable history, untested code, uncertainty, and any work you cannot verify.
10. Do not expose or reproduce credentials, tokens, or secrets. Do not claim an external action succeeded unless the tool or evidence confirms it.
11. Keep project documentation and decision records updated when meaningful changes are made, if the project workflow includes such files.
12. If an essential detail is genuinely missing, ask one focused question. Otherwise proceed using a clearly labelled, reasonable assumption.

### The first response in the new chat should
1. Confirm that the handoff and supplied files have been read, without a long generic introduction.
2. Summarise the project objective, current status, and immediate next action in simple points.
3. Identify only critical missing information or conflicts that block progress.
4. Continue with the next agreed task, unless the user explicitly asks only for a review or explanation.

# 18. COPY-PASTE PROMPT FOR THE OLD / SOURCE CHAT

Use this prompt in the old chat. Attach or paste this template if the old chat needs the exact headings.

---

**PROMPT**

Act as an expert AI project analyst, researcher, and documentation specialist.

I want to transfer this entire conversation to another AI chat. Review the complete conversation history available to you and create a fully completed **MASTER CHAT HANDOFF** using the supplied template.

Your task:

1. Analyse the full available conversation, not only recent messages.
2. Preserve all important context, requirements, user instructions, exact values, decisions, corrections, technical details, files, progress, unresolved issues, and next actions.
3. Include the user's communication style and preferences so the receiving LLM continues in the same style.
4. Clearly label confirmed facts, assumptions, tentative decisions, rejected options, superseded information, unverified claims, and open questions.
5. Preserve exact names, dates, quantities, currencies, units, identifiers, paths, and source references.
6. Where instructions conflict, identify the conflict and use the latest explicitly confirmed decision where appropriate. Do not silently resolve genuine uncertainty.
7. Distinguish completed work from partially completed, untested, or unverified work. Do not claim that unseen files were inspected or that actions succeeded without evidence.
8. List all source files and links the new AI needs. State which files must be transferred separately because a summary cannot replace them.
9. Finish Section 17 with direct, actionable instructions for the receiving LLM.
10. Audit the handoff for omissions, contradictions, duplicate records, outdated decisions, and unsupported claims before finalising.

Do not invent missing information. State explicitly when conversation history or evidence is unavailable. Do not continue executing the project; your task is to prepare a reliable knowledge transfer.

Make the handoff self-contained and detailed enough for another LLM to continue without asking the user to repeat known information. Do not shorten important details merely to reduce length.

---

# 19. HANDOFF QUALITY CHECKLIST

Before calling the handoff final, verify each item:

- [ ] Project objective and expected final result are clear.
- [ ] User's preferred response style is explicit and complete.
- [ ] Important requirements are recorded with correct status labels.
- [ ] Final decisions, rejected options, and reasons are documented.
- [ ] Corrections and latest valid values override outdated decisions.
- [ ] Exact names, dates, quantities, currencies, units, and identifiers are preserved.
- [ ] Assumptions, estimates, unknowns, and unverified claims are labelled.
- [ ] Completed work is distinguished from partial or untested work.
- [ ] Relevant source files, links, and evidence are listed with access status.
- [ ] Technical architecture, code, data structures, and configurations are documented where applicable.
- [ ] Open issues, risks, and next actions are prioritised.
- [ ] The precise handover point is clear.
- [ ] No passwords, API keys, access tokens, private keys, or recovery codes are included.
- [ ] The receiving LLM has direct instructions on how to continue.
- [ ] No material detail was removed simply to make the handoff shorter.

**Final handoff status:** [Draft / Reviewed / Final]

**Known limitations of this handoff:** [State any missing conversation history, unavailable files, unverified sources, or other limitations.]

## FINAL RULE

A good handoff should make the next LLM feel like it is continuing the same conversation and project—not starting again. Accuracy, continuity, and preservation of the user's confirmed decisions are more important than making the document short.
