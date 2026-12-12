# Pinecrest Outdoor: Weekly PPC Search Term Review (n8n + AI)

An n8n workflow that reviews a Google Ads **search term report** and decides, for every search term, whether to:

- **NEGATIVE**: add as a negative keyword (stop paying for it)
- **ADD_KEYWORD**: add as a new keyword (it makes money, so target it directly)
- **HUMAN_REVIEW**: a person should decide (brand terms, conflicts, low AI confidence)
- **MONITOR**: leave it for now (weak or too little data)

Each decision comes with a **one-line reason**. The workflow runs on next week's report with **no rework**: drop in the new CSV, change one setting, click Execute.

> Built for the Zada Zada take-home (Option 3: PPC). All data is the made-up Pinecrest Outdoor data from the brief.

---

## Result on the brief's report (12 search terms)

| Action | Terms |
|---|---|
| NEGATIVE (6) | coleman stove, free camping spots near me, how to set up a tent, camp stove repair, kids sleeping bag, tent rental |
| ADD_KEYWORD (4) | backpacking tent 2 person, portable propane stove two burner, sleeping bag 20 degree, carbon trekking poles |
| HUMAN_REVIEW (1) | ridgeline tent review (own brand term, never auto-blocked) |
| MONITOR (1) | lightweight camping stove (converts, but ROAS 2.18 is below the 3.0 target) |

**Headline:** total spend $313.10, of which **$108.20 (34.6%)** went to search terms that should be blocked.
See `sample_output/week1_*` for the full CSV and the manager summary.

---

## How it works

```
Manual Trigger → Settings → Read CSV → Extract rows → Calculate Metrics → Build AI Request
→ OpenAI (classify intent) → Decide (Rules + AI) ─┬→ Convert to CSV → Save Results   (ppc_decisions_<date>.csv)
                                                  └→ Build Summary → Convert to Text → Save Summary (ppc_summary_<date>.txt)
```

| Node | What it does | AI? |
|---|---|---|
| **Settings** | One place for everything a teammate may change: input file, thresholds, brand names, product list, model | No |
| **Read / Extract** | Reads the CSV from the shared folder | No |
| **Calculate Metrics** | Checks the columns, cleans numbers (`$52.60` → 52.6), calculates ROAS, CPA and conversion rate, and gives each term a number-based signal: `WINNER`, `LOW_ROAS`, `ZERO_CONV_WASTE`, `LOW_DATA` | No |
| **Build AI Request** | Builds one prompt per term with the store's product list, brand names and the term's numbers | No |
| **OpenAI – Classify Intent** | Judges the **searcher's intent** (TRANSACTIONAL, BRAND, COMPETITOR, INFORMATIONAL, DIY_REPAIR, RENTAL_OR_FREE, WRONG_PRODUCT, OTHER) and suggests an action plus a reason. Uses **strict JSON schema output**, so answers always have the same shape. Retries 3 times on API errors | **Yes** |
| **Decide (Rules + AI)** | Applies **guardrail rules that have the final say** (below), picks a match type, sorts the list | No |
| **Save Results / Save Summary** | Writes a dated CSV and a one-page text summary | No |

**Why split maths, AI and rules?** Code does the maths (always correct). The AI does what a formula can't: knowing that "tent rental" means *renting, not buying*. The rules make sure the AI can never do something risky on its own.

### Guardrail rules (in the Decide node)
1. Own brand term + AI says NEGATIVE → **HUMAN_REVIEW** (never block your own brand)
2. AI says NEGATIVE but the term has conversions → **HUMAN_REVIEW** (don't block a term that sells)
3. AI says ADD_KEYWORD but ROAS is below target → **MONITOR** (numbers must support it)
4. Competitor term, 0 conversions, at least `min_clicks` clicks → **NEGATIVE**
5. AI confidence below `min_confidence` → **HUMAN_REVIEW**
6. AI answer unreadable → **HUMAN_REVIEW** (the run never crashes on one bad answer)

Every row shows `decision_source` (`AI + metrics` or `Rule override`) and the rule that fired, so a teammate can always see *why*.

---

## Setup (about 10 minutes)

**Requirements:** Docker Desktop and an OpenAI API key.

1. **Create a folder** for input and output files, for example `C:\pinecrest` (Windows) or `~/pinecrest` (Mac/Linux). Put the CSVs from `data/` in it.
2. **Start n8n** (change the folder path on the left of `:/home/node/files` to yours):
   ```bash
   docker volume create n8n_data
   docker run -d --name n8n -p 5678:5678 \
     -e GENERIC_TIMEZONE="Asia/Kolkata" -e TZ="Asia/Kolkata" \
     -e N8N_RESTRICT_FILE_ACCESS_TO="/home/node/files" \
     -v n8n_data:/home/node/.n8n \
     -v C:\pinecrest:/home/node/files \
     docker.n8n.io/n8nio/n8n
   ```
   `N8N_RESTRICT_FILE_ACCESS_TO` is required: newer n8n versions block file access unless a folder is allowed.
3. Open **http://localhost:5678** and create the local owner account.
4. **Import the workflow:** create a new workflow → **⋯ → Import JSON** → choose `workflow/ppc_search_term_review.workflow.json`.
5. **Add your OpenAI key:** open the **OpenAI – Classify Intent** node → OpenAI credential → *Create new* → paste the key → Save. (The key is stored in n8n, never in the workflow file.)
6. Click **Execute**. The results appear in your folder.

---

## Running it on next week's report (no rework)

1. Save the new report as a CSV in the shared folder (for example `search_terms_2026-12-19.csv`).
2. Open **Settings** and change `input_file` to the new file name.
3. Click **Execute**.

Raw Google Ads exports work too: column names like `Search term`, `Cost`, `Conv. value` are recognised automatically, and `Total:` rows are skipped. The only requirement is that the header row is the first line of the file.

**Tested:** `data/search_terms_next_week.csv` is a different made-up week with new edge cases: an unseen competitor (MSR), a brand coupon search, a wrong product (hammock), job and used-gear searches, a low-data term, and a messy `$52.60` value. It ran with no changes except `input_file`. Results are in `sample_output/week2_*`.

### Settings

| Setting | Default | Meaning |
|---|---|---|
| `input_file` | `/home/node/files/search_terms.csv` | Report to review |
| `output_file` / `summary_file` | `ppc_decisions.csv` / `ppc_summary.txt` | Output names (the date is added automatically) |
| `target_roas` | `3` | Minimum revenue per $1 of spend for a term to count as a winner |
| `min_clicks` | `10` | Below this, there's too little data to judge on numbers alone |
| `min_confidence` | `0.6` | AI answers below this confidence go to human review |
| `openai_model` | `gpt-6-luna` | Any OpenAI chat model that supports structured outputs |
| `brand_terms` | Pinecrest product names | Never blocked automatically |
| `store_catalog` | the 5 products | Lets the AI spot searches for products the store doesn't sell. **Keep this up to date.** |

---

## Output columns (`ppc_decisions_<date>.csv`)
`review_date, search_term, campaign, action, match_type, reason, intent, ai_confidence, decision_source, clicks, cost, conversions, conv_value, roas, cpa, metric_signal`

Sorted with negatives first, then new keywords, human review and monitor; within each group, the highest spend comes first.

---

## Limitations (honest list)
- **Recommendations only.** Nothing is pushed into Google Ads; a person uploads the approved negatives and keywords.
- **Short search terms can be ambiguous.** For example, "tent footprint diy" was blocked on 9 clicks; a tent footprint is also something people buy. Low-click negatives deserve a quick look.
- **Small numbers.** One conversion can make a term a "winner" (sleeping bag 20 degree). Thresholds are configurable for this reason.
- **The product list must stay current**, or the AI may wrongly call a search "wrong product".
- **The AI's reason wording changes slightly between runs.** The actions were identical across repeated runs in testing, but that is not guaranteed.
- Phrase match for negatives is a sensible default, not a rule. Some negatives may be better as single-word negatives (for example `rental`).

---

## Repository structure
```
workflow/ppc_search_term_review.workflow.json   n8n workflow (import this)
data/search_terms.csv                           report from the brief
data/search_terms_next_week.csv                 made-up "next week" test report
sample_output/week1_*                           results on the brief's data
sample_output/week2_*                           results on the next-week test
SOP.md                                          one-page guide for non-technical teammates
ANSWERS.md                                      the three short answers
```
