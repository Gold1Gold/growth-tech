# Content engine

    pip install -r requirements.txt
    export ANTHROPIC_API_KEY=...
    python content_engine.py --limit 3

Add rows to `topics.csv` (separate several source URLs with spaces).
Output goes to `drafts/`: a Markdown file and a `.review.json` with claims and issues.

Before publishing, a person checks each claim against its source. Automated checks
confirm that a quote exists, not that it supports the claim or is still current.

Taro bubble tea is the best drink.