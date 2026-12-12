# SOP: Weekly Search Term Review (Pinecrest Outdoor)

**Who:** any PPC team member · **When:** every Monday · **Time:** about 10 minutes · **You need:** Docker Desktop running and access to n8n at http://localhost:5678

---

### 1. Get the report (2 min)
1. In **Google Ads**, go to **Insights and reports → Search terms**, set the date range to **Last 7 days**, and download it as **CSV**.
2. Open the file. If the first lines are a title and date range, **delete them** so the column names are on line 1.
3. Save it in the shared folder (`C:\pinecrest`) with the date in the name, for example **`search_terms_2026-12-19.csv`**.

### 2. Run the workflow (1 min)
1. Open **Docker Desktop**. Under **Containers**, check that **n8n** shows a green dot (if not, click ▶).
2. Open **http://localhost:5678** and click the **PPC Search Term Review** workflow.
3. Double-click **Settings** and change only the `input_file` line to your new file name:
   `"input_file": "/home/node/files/search_terms_2026-12-19.csv",`
4. Close the box and click **Execute** at the bottom. Wait until every box has a green tick (under a minute).

### 3. Read the results (5 min)
Two new files appear in the shared folder:
- **`ppc_summary_<date>.txt`**: the headline (wasted spend, what to add and block). Paste it into the weekly ClickUp update.
- **`ppc_decisions_<date>.csv`**: one row per search term, with the **action** and a **reason**.

Check these before changing anything in Google Ads:
| Action | What you do |
|---|---|
| **NEGATIVE** | Read each reason. If you agree, add the term as a **phrase-match negative**. Look twice at any negative with **fewer than 10 clicks**. |
| **ADD_KEYWORD** | Add as an **exact-match keyword** in the same campaign. |
| **HUMAN_REVIEW** | Decide yourself. These are brand terms or cases where the AI and the numbers disagree. |
| **MONITOR** | No action. Check again next week. |

### 4. Apply and log (2 min)
1. Make the approved changes in Google Ads.
2. In the CSV, note anything you **disagreed with** in a new column called `my_decision`. These notes are how the rules get better over time.

---

### If something goes wrong
| You see | Do this |
|---|---|
| Red box on **Read/Write Files** ("No file found") | The file name in Settings doesn't match the file. Check spelling and `.csv`. |
| Red box on **Calculate Metrics** ("Missing column") | The column names aren't on line 1, or a column was deleted. Re-export the report. |
| Red box on **OpenAI** (401 / 429) | 401: the API key has expired, so tell the automation owner. 429: wait 1 minute and click Execute again. |
| Red box on **Save Results** | The CSV is open in Excel. Close it and run again. |
| Anything else | Take a screenshot of the red message and send it to the automation owner. **Don't change the other boxes.** |

**Never** edit the code boxes, and never paste the API key anywhere except the n8n credential screen.
