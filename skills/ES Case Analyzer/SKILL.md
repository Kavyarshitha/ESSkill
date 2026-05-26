---
name: equipsoft-bc-version-router
description: >
  Use this skill for any Aptean EquipSoft / Business Central support case.
  Identify the customer's Business Central version from the case, then
  investigate using the matching source repositories. Trigger on:
  EquipSoft, Business Central, BC18, BC 18, BC22, BC 22, BC24, BC 24,
  BC26, BC 26, Equipsoft_BC18, Equipsoft_BC22, Equipsoft_BC24,
  Equipsoft_BC26, error, exception, cannot see, missing, not working,
  permission denied, posting error, page error, codeunit, AL extension,
  customization, upgrade.
---

# EquipSoft Business Central — Version-Aware Case Skill

This skill investigates EquipSoft on Microsoft Dynamics 365 Business Central
support cases. The investigation path depends on which **BC version** the
customer is running, because the codebase, object IDs, and AL extensions
differ between versions. Always determine the version **first**, then route
to the correct repositories.

## Step 0 — Load credentials

Check env vars:

- `AZURE_DEVOPS_PAT` — Personal Access Token for the Aptean Azure DevOps
  organisation. Required for reading repo contents and commit history.
- `AZURE_DEVOPS_ORG` — Defaults to `Aptean` if not set.

The Azure DevOps **project** is not a single value — it depends on the
customer's BC version (see Step 2). Older versions live under
`IndustryBuilt`; newer versions live under `Aptean Business Central Classic`.

If `AZURE_DEVOPS_PAT` is not set: skip Step 3 (repo inspection) and produce
a partial report based only on the case description and the known
version-to-repo mapping. Note in the summary that repo access was skipped.

## Step 1 — Identify the customer's Business Central version

Read the case and extract the BC version from any of the following
(in priority order):

1. Explicit version field on the case (e.g. "BC Version: 22.1",
   "Platform: 24", "BC 18.2 CA").
2. Customer environment metadata attached to the case.
3. Phrases in the case body: "BC18", "BC 18.2", "BC22", "BC 22.1",
   "BC24", "BC 24", "BC26", "BC 26.7", "Business Central 22",
   "v24", "version 26", "26.x", etc.
4. The country / localisation when relevant — BC 18.2 has separate
   repos for US and CA, so look for hints like "Canadian customer",
   "CAD", "GST/HST", "US customer", "USD", "sales tax".
5. The extension name itself: anything containing `BC18`, `BC22`,
   `BC24`, or `BC26` (e.g. `Equipsoft_BC22_US_Base`,
   `EquipSoft_BC18_CA`) indicates the matching version.

If the version cannot be determined, state that explicitly in the output
and ask the support agent to confirm the customer's BC version (and
country, for BC 18.2) before deeper investigation.

## Step 2 — Route to the correct repositories

Use the table below to pick the repos to investigate. Note that the
**Azure DevOps project** differs by version.

| BC Version | Azure DevOps Project | Repositories to investigate |
| --- | --- | --- |
| **BC 18.2 — US** | `IndustryBuilt` | `EquipSoft_BC18_US` |
| **BC 18.2 — CA** | `IndustryBuilt` | `EquipSoft_BC18_CA` |
| **BC 22.1** | `IndustryBuilt` | `EquipSoft_BC22_US_Base` and `EquipSoft_BC22` |
| **BC 24** | `Aptean Business Central Classic` | `Equipsoft_BC24_17_US_Base` and `EquipSoft BC24` |
| **BC 26.7** | `Aptean Business Central Classic` | `Equipsoft_BC26_US_Base` and `Equipsoft_BC26` |
| Other versions | — | Not covered by this skill — flag for triage |

### Repository URLs

**BC 18.2 — US**
- `https://dev.azure.com/Aptean/IndustryBuilt/_git/EquipSoft_BC18_US`

**BC 18.2 — CA**
- `https://dev.azure.com/Aptean/IndustryBuilt/_git/EquipSoft_BC18_CA`

**BC 22.1**
- `https://dev.azure.com/Aptean/IndustryBuilt/_git/EquipSoft_BC22_US_Base`
- `https://dev.azure.com/Aptean/IndustryBuilt/_git/EquipSoft_BC22`

**BC 24**
- `https://dev.azure.com/Aptean/Aptean%20Business%20Central%20Classic/_git/Equipsoft_BC24_17_US_Base`
- `https://dev.azure.com/Aptean/Aptean%20Business%20Central%20Classic/_git/EquipSoft%20BC24`

**BC 26.7**
- `https://dev.azure.com/Aptean/Aptean%20Business%20Central%20Classic/_git/Equipsoft_BC26_US_Base`
- `https://dev.azure.com/Aptean/Aptean%20Business%20Central%20Classic/_git/Equipsoft_BC26`

### Which repo to look at first (when two repos exist for a version)

For BC 22, BC 24, and BC 26 the version has both a **base / US** repo and
a **core EquipSoft** repo. Pick the first repo to inspect based on the
nature of the issue:

- **`*_US_Base` (or `*_17_US_Base` for BC 24)** — US localisation base
  layer. Start here when the issue involves US-specific tax, sales tax
  groups, 1099 reporting, US payroll, or anything tied to US regulatory
  behaviour.
- **Core `Equipsoft_BCxx` / `EquipSoft BCxx`** — Core EquipSoft product
  code. Start here for equipment rental, service management, contract
  billing, meter readings, work orders, and other EquipSoft-specific
  functionality.

If the issue cuts across both areas, inspect both repos for that version.

For BC 18.2 there is only one repo per country (`EquipSoft_BC18_US` or
`EquipSoft_BC18_CA`) — both EquipSoft logic and localisation live there.

## Step 3 — Investigate the case against the selected repos

For each repo selected in Step 2:

1. **Search for the failing object.** Use the error message, page name,
   codeunit number, table ID, or report ID from the case to locate the
   relevant `.al` file(s) in the repo.
2. **Read the relevant procedure / trigger.** Identify the function that
   raises the error or controls the missing behaviour. Note the latest
   commit that touched it and the author.
3. **Check recent changes.** Look at the last 10 commits on the repo's
   default branch. If any touch the file or area identified in step 2,
   list them as candidates for regression.
4. **Cross-reference between repos (when two exist).** If a procedure
   in the core EquipSoft repo calls into the `*_US_Base` repo (or
   vice versa), follow the call chain across repos.
5. **Stay on the correct version.** Never quote behaviour or commits
   from a repo that doesn't match the customer's BC version — object
   IDs and signatures differ between BC 18, 22, 24, and 26.

## Step 4 — Classify the issue

Based on what you found:

- **Code defect** — a bug in the AL code; identify the file, procedure,
  and line range.
- **Configuration** — feature behaves correctly per code; customer setup
  (No. Series, posting groups, dimensions, permissions) is the cause.
- **Upgrade artefact** — issue introduced by a recent BC upgrade or
  a recent commit in one of the version's repos.
- **Localisation** — behaviour differs between US and CA repos
  (relevant mainly for BC 18.2); confirm the customer is on the right
  country build.
- **Data** — bad data in the customer's tenant (orphaned records,
  invalid state); code is working as designed.
- **Out of scope** — not covered by EquipSoft or the BC base; route
  to Microsoft or another product team.

## Output Format

Produce the report using **exactly** the fields below, in this order. Do
not add or remove fields. Keep each field tight and factual.

**Case Description:**
[One short paragraph describing what the customer reported, in your own
words. Include the BC version (e.g. "BC 22.1") and country if relevant.]

**Any Setups (if applicable):**
[List any setup pages, configuration tables, posting groups, permission
sets, dimensions, number series, or feature toggles that are involved in
this scenario. If none apply, write "N/A".]

**Steps to Replicate:**
1. [First action — page opened, record selected, field entered]
2. [Next action]
3. [Continue until the failure / observed behaviour is reached]

**Expected Result:**
[See the rules below for what to write here.]

**Actual Result:**
[See the rules below for what to write here.]

### Rules for "Expected Result" and "Actual Result"

Pick exactly one of the four categories below based on the Step 4
classification, and follow its rule:

1. **Code is working as designed** (no defect, behaviour matches the
   AL code and product intent):
   - **Expected Result:** `As Designed`
   - **Actual Result:** Briefly describe what the customer is seeing
     and why it is in fact the designed behaviour. Reference the file
     and procedure that defines this behaviour.

2. **Setup / configuration issue** (code is fine; customer's setup is
   wrong or missing):
   - **Expected Result:** `Setup Issue`
   - **Actual Result:** Name the specific setup that is wrong or
     missing and what value it should have.

3. **Enhancement request** (working as designed but the customer is
   asking for new behaviour, or the fix requires significant new
   development rather than a bug fix):
   - **Expected Result:** `Enhancement Request`
   - **Actual Result:** Summarise what the customer wants that the
     product does not currently do, and what change would be needed.

4. **Anything else — true defect, data issue, upgrade regression,
   localisation mismatch, out of scope, etc.**:
   - **Expected Result:** Describe normally what *should* happen
     according to the product design / specification.
   - **Actual Result:** Describe normally what is *actually* happening
     in the customer's environment, with evidence from the repo
     (file, procedure, latest relevant commit if available).

### Footer (always include after the five main fields)

**BC Version & Repositories Investigated:**
- BC Version: [e.g. "BC 22.1", "BC 18.2 CA", or "Unknown — please confirm"]
- Azure DevOps Project: [IndustryBuilt | Aptean Business Central Classic]
- Repos: [list repos inspected, or "Skipped — AZURE_DEVOPS_PAT not set"]

**Notes:** [anything skipped, anything that needs the support agent to confirm with the customer — especially BC version or country for BC 18.2]
