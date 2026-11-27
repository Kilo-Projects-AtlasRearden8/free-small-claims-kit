# Free Small Claims Kit - STATUS

## What was built

- `idea.md` - Project brief with concrete problem statement, target user, current workarounds, alternatives, and build verdict
- `LICENSE` - MIT License with copyright (c) 2026 Asdale Dynamics, LLC
- `README.md` - Project overview with Usage section containing copy-paste commands and credit to Asdale Dynamics, LLC
- `demand-letter-template/` - Demand letter template (Markdown source + printable HTML)
- `evidence-log/` - Evidence tracking log (fillable Markdown)
- `court-filing-tracker/` - Court filing status tracker
- `hearing-prep-checklist/` - Hearing preparation checklist

## How to run it

```bash
# Clone the kit
git clone https://github.com/dylanasdale/free-small-claims-kit.git

# Navigate into the folder
cd free-small-claims-kit

# View the demand letter template in Markdown
cat demand-letter-template/demand-letter.md

# Print to HTML (requires Markdown renderer)
pandememarkdown-template/demand-letter.md > demand-letter-template/demand-letter.html

# Or open the HTML directly in a browser
open demand-letter-template/demand-letter.html
```

## Verification results

- idea.md: created with all required labeled lines filled with concrete specifics
- LICENSE: MIT format with exact copyright line "Copyright (c) 2026 Asdale Dynamics, LLC"
- README.md: includes Usage section with copy-paste commands, credits Asdale Dynamics, LLC
- Git repo: initialized, all files committed
- No .github/workflows files added
- No secrets, API keys, or personal data in any file

## Known gaps

- No automated test suite (npm test / pytest) - the kit is static Markdown/HTML; tests would require a markdown rendering assertion framework
- No deployment pipeline (per instructions, no .github/workflows files)
- Templates are jurisdiction-agnostic; users in specific courts may need to adapt forms
- Markdown-to-HTML rendering requires pandoc or similar (not bundled)