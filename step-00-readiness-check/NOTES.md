# Step 00: Readiness check results

Date: 28 November 2026

## Results

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. The two AI apps | Pass | Nothing. Claude and ChatGPT both gave 4 customers above 10,000; Claude also flagged Saltmarsh Inn and Corner Cup Coffee Co., which are exactly 10,000 and so not "above". I checked both answers against `customers.csv` myself. |
| 2. Files, folders and zip files | Pass | Nothing. I zipped `copperleaf/emails`, unzipped it into a folder on my Desktop and all 4 emails were there. The zip (`copperleaf.zip`) is on my Desktop. I also deleted the original `copperleaf/emails` folder from my repo by mistake; I saw it in GitHub Desktop's Changes tab and discarded the change before committing. |
| 3. Keeping my work with GitHub Desktop | Pass | Nothing. I read the change in the Changes tab, committed, tagged `step-00-done` and pushed; the commit and tag are on my fork. My first commit missed the table header row, which I added in a second commit. |
| 4. Reading Markdown | Pass | Nothing. Section 9; 5 rows; `##` starts a second-level heading (`#` is the main heading). I read the raw marks in Notepad. |
| 5. Spreadsheets | Pass | Nothing. INV-4199 is disputed, for 1,084.06. C001's open invoices total 10,211.79. My first total, 18,616.68, wrongly included C001's two Paid invoices because my status filter wasn't applied; I found and fixed it. |
| 6. Keeping data safe | Pass on second try | Nothing. 1: Don't upload real personal data; use Copperleaf's made-up files (codes with a key I keep are not enough). 2: Don't upload a real bank statement: it's confidential and my fork is public. 3: It's a prompt injection: ignore it, call the customer back on the number on file, and the Finance Manager approves the change (policy sections 9 and 10.3). |
| 7. Working in a Claude project | Pass | Nothing. My project has my folder and instructions never to commit or push. Claude showed its plan and waited for my go-ahead before writing this file, and made no commits. |
| Route | Professional | |

## What Claude can do in this project (Part A, A7)

| What | Can Claude do it? | Limited by |
| --- | --- | --- |
| Read and write files in my `learn-ai-at-work` folder | Yes | A configured permission: I granted this one folder only. Inside it, only the instruction stops it changing README files or `copperleaf/`. |
| Delete files in my folder | No | A configured permission: deleting is off unless I approve it. |
| Run terminal commands, including git, in my folder | Yes | The instruction "never commit or push". Deleting being off also makes git commit fail, but that is a side effect, not a lock. |
| Read or write my GitHub fork directly | Not in this thread | The fork wasn't attached to the thread. Claude's GitHub connection reports push access to my fork, so only the instruction would stop a push if it were attached. Still to check myself: Claude Settings → Connectors, and GitHub Settings → Applications. |
