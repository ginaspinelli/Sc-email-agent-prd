# Sailing Collective Email Prep Agent — Product Requirements Document (PRD)

**Version:** 1.0  
**Owner:** Gina Spinelli, Operations Manager  
**Last Updated:** April 2026

---

## 1. Purpose & Problem Statement

Sailing Collective runs ~65 sailing charter trips per year. For each trip, three separate emails must be drafted and eventually sent to guests and crew at different timing intervals:

1. **Welcome Email** — sent to guests ~2 months before departure
2. **Crew Info Email** — sent to captain and chef ~1 month before departure
3. **Crew Introduction Email** — sent to guests (with crew cc'd) ~2 weeks before departure, in the same thread as the welcome email

Currently these are drafted manually, one trip at a time, by the Operations Manager. This is time-consuming and repetitive, as most email content is templated and marina details are already centralized in Google Sheets. The goal is to automate the drafting of all three email types across all upcoming trips in a single batch operation, reducing prep time significantly during the summer season.

---

## 2. Agent Overview

**Name:** SC Email Prep Agent  
**Trigger:** Manual command — "run the email prep"  
**Mode:** Fully autonomous batch operation  
**Output:** Three Google Doc drafts (Welcome Emails appended to existing doc; Crew Info Emails in a new doc; Crew Intro Emails in a new doc)

---

## 3. Data Sources

| Source | What It Provides | Access |
|---|---|---|
| Master Index Google Sheet | Full trip list, dates, client names, crew assignments | Google Drive MCP / Chrome MCP |
| Per-trip Marina Details tab | Marina name, boat, charter company, meeting time, embark/disembark dates | Google Drive MCP / Chrome MCP |
| Welcome Email Archive Doc | Past welcome emails, organized by trip/marina — used as copy source | Google Drive MCP / Chrome MCP |
| Crew Info Template | Standard template (embedded in SC Ops Skill) | Notion MCP (SOP) |
| Crew Intro Template | Standard template (embedded in SC Ops Skill) | Notion MCP (SOP) |
| Master Index — Crew Columns | Captain and chef name, phone, email per trip | Google Drive MCP / Chrome MCP |

### Critical URLs
- **Master Index:** `https://docs.google.com/spreadsheets/d/19_y9yaMUfxn8qm49bxVc4y0Da1S8XrxDAkR1L2a4yBY/edit?gid=1730158933#gid=1730158933`
- **Welcome Email Archive Doc:** `https://docs.google.com/document/d/1vlIG82Qvlv9vnti3w_lBZCfM4Wd-Pqu7no8q_haLlpA/edit?tab=t.0`
- **Crew templates:** Notion — Welcome Email SOP section

---

## 4. Workflow

### 4.1 Trigger
User types: `"run the email prep"`

### 4.2 Step-by-Step Execution

**Step 1 — Load the trip list**
- Open the Master Index sheet
- Read all rows from the main index tab
- Extract per trip: client name, destination, departure date, crew (captain + chef names + contact info)

**Step 2 — For each trip (process sequentially):**

#### 2a. Draft Welcome Email
1. Read the marina details for this trip (per-trip tab or linked marina details sheet)
2. Search the Welcome Email Archive Doc for a past email matching the same marina or destination
3. If a match is found: copy that email and update all variable fields with current trip data (client name, dates, marina, boat, charter company, journey page URL, meeting time, etc.)
4. If no match is found: flag this trip in the end-of-run report; skip the welcome email draft for this trip
5. Append the completed draft to the existing Welcome Email Archive Doc, clearly labeled with the trip name and departure date

#### 2b. Draft Crew Info Email
1. Using the same marina details already loaded, fill in the Crew Info Email template (from Notion SOP / SC Ops Skill)
2. Key fields to populate: trip name, destination, dates, charter company, marina name, boat model, journey page URL, guest names, any booking notes or special requests, alcohol plan status, crew WhatsApp reminder, expense submission deadline
3. Append to the **Crew Info Emails Google Doc** (new doc created at run start)

#### 2c. Draft Crew Introduction Email
1. Pull captain and chef details (name, phone, email) from the master index crew columns
2. Fill in the Crew Intro Email template (from Notion SOP / SC Ops Skill)
3. Key fields: location name, captain full name, chef full name, boat model, captain phone + email, chef phone + email, journey page URL
4. Append to the **Crew Intro Emails Google Doc** (new doc created at run start)

**Step 3 — Move to next trip; repeat until all trips processed**

**Step 4 — End-of-run report**
- Report back to Gina with:
  - Total trips processed
  - List of trips where no past welcome email was found (needs manual drafting)
  - List of trips where crew info was missing or incomplete (captain/chef not assigned, phone/email missing)
  - Links to all three output docs

---

## 5. Output Documents

| Document | Type | Description |
|---|---|---|
| Welcome Email Archive Doc | Existing Google Doc | New drafts appended to the bottom of the existing doc, separated by a labeled header per trip |
| Crew Info Emails 2026 | New Google Doc | One crew info email per trip, separated by labeled headers |
| Crew Intro Emails 2026 | New Google Doc | One crew intro email per trip, separated by labeled headers |

### Document Format for Each Email Section

```
---
[TRIP NAME] — [DESTINATION] — [DEPARTURE DATE]
STATUS: DRAFT
---

[Email body here]

```

---

## 6. Field Mapping

### Welcome Email — Variable Fields to Replace

| Field | Source |
|---|---|
| Client name(s) | Master Index — client name column |
| Destination | Master Index — destination column |
| Departure / arrival dates | Marina Details sheet |
| Marina name + Google Maps link | Marina Details sheet |
| Meeting time | Marina Details sheet |
| Charter company | Marina Details sheet |
| Boat model | Marina Details sheet |
| Boat name | Marina Details sheet |
| Journey page URL | Per-trip index tab |
| Guest form deadline | Calculate: 4 weeks before departure |
| Crew intro timing language | Match language from source email (e.g., "two weeks prior" or "one month prior") |

### Crew Info Email — Variable Fields to Populate

| Field | Source |
|---|---|
| Trip description / type | Destination + private vs. group flag from Master Index |
| Embark/disembark dates and times | Marina Details sheet |
| Charter company | Marina Details sheet |
| Marina name | Marina Details sheet |
| Boat model | Marina Details sheet |
| Journey page URL | Per-trip index tab |
| Client/guest names | Master Index |
| Special requests / booking notes | Marina Details sheet notes field |
| Alcohol plan status | Marina Details sheet |
| Expense submission deadline | Day after trip ends (calculate from disembark date) |

### Crew Intro Email — Variable Fields to Populate

| Field | Source |
|---|---|
| Location name | Master Index — destination |
| Captain full name | Master Index — crew column |
| Chef full name | Master Index — crew column |
| Boat model | Marina Details sheet |
| Captain phone | Master Index — crew contact column |
| Captain email | Master Index — crew contact column |
| Chef phone | Master Index — crew contact column |
| Chef email | Master Index — crew contact column |
| Journey page URL | Per-trip index tab |
| Captain bio | Airtable crew database (if available) |
| Chef bio | Airtable crew database (if available) |

---

## 7. Error Handling & Edge Cases

| Scenario | Behavior |
|---|---|
| No past welcome email found for marina/destination | Skip welcome email draft; log trip in end-of-run flag report |
| Captain or chef not yet assigned to trip | Draft crew info and crew intro with `[TBD]` placeholders; flag in report |
| Captain or chef contact info missing | Use name only; flag missing fields in report |
| Marina details sheet empty or not linked | Log trip as "marina details missing"; skip all three drafts for that trip |
| Journey page URL missing | Use `[JOURNEY PAGE URL - TBD]` as placeholder |
| Duplicate trip detected (same client, same dates) | Log for Gina's review; process only the first instance |

---

## 8. Hard Constraints — What the Agent Must NEVER Do

- **Never send any email** — all outputs are drafts only
- **Never delete or overwrite** existing content in the Welcome Email Archive Doc — only append
- **Never modify** the Master Index sheet
- **Never modify** any marina details sheet
- **Never create a trip** that doesn't exist on the Master Index
- **Never fabricate** contact details, marina information, or journey page URLs — if data is missing, use a placeholder and flag it
- **Never share or publish** any Google Doc — output is drafts for Gina's internal review only

---

## 9. Success Criteria

- All trips on the Master Index with complete marina details have at least a Crew Info and Crew Intro draft produced
- All trips with a matching past welcome email have a populated Welcome Email draft appended to the archive doc
- End-of-run report clearly identifies any gaps requiring manual follow-up
- Zero errors from fabricated or hallucinated data fields
- All three output docs are accessible via Google Drive links in the end-of-run report

---

## 10. Out of Scope (v1)

- Actually sending any emails
- Scheduling emails in Gmail
- Automatically matching crew bios from Airtable (flag as enhancement for v2)
- Generating journey page content or URLs
- Handling trips outside the Master Index
- Multi-language email support
