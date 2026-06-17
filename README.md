# claude-job-lists

Daily PM job recommendations for Bhavya Bansal (Senior Product Manager, Austin TX).

## Structure

- `suggested/` — Daily job recommendation reports (one file per date)
- `tracking/suggested_jobs.csv` — Master CSV of all jobs ever suggested (used to de-duplicate future runs)

## How it works

Each daily run:
1. Reads the applied jobs tracker from Google Drive (file ID: `163jdbsaFr9Q2BQGbktMOn74vvpUx4B5B`)
2. Searches Indeed, LinkedIn, and company career pages for new Senior PM roles
3. Filters out already-applied and already-suggested jobs
4. Returns 20 diversified recommendations (Tier 1/2/3 companies, Austin/SF/NYC)
5. Saves the suggestions here so future runs don't repeat them

## Profile

- **Target:** Senior Product Manager roles
- **Strengths:** GenAI · RAG · Agentic AI · Consumer Product · Marketplace · 0-to-1 · Subscriptions
- **Location:** Austin TX (preferred), open to SF or NYC
- **Minimum comp:** $180k/year
- **Status:** H1B

## Latest suggestions

See `suggested/2026-06-17.md` for today's 20 recommendations.
