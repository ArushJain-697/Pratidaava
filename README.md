# Pratidaava

It drafts an appeal letter for a rejected health-insurance claim, then checks every line. A line stays only if I can trace it to the policy text, a coverage rule or a court precedent. Everything else is removed. The checker uses no model and gives no probability.

It's an early prototype. It handles one case: a pre-existing disease denial after 36 months of continuous cover, with one policy, one made-up denial letter and two precedents. It runs offline with no AWS account or API keys. The AI and cloud parts are stubs for now, each marked `SEAM`.

I used Python, FastAPI, Pydantic, Cedar rules (`policies/coverage.cedar`) and a plain HTML page.

## Run it

```bash
pip install pydantic
python demo.py
```

With the web page:

```bash
./run.sh              # or: pip install -r requirements.txt && uvicorn backend.app:app --port 8000
# open http://localhost:8000 and click "Run sample appeal"
```

Tests:

```bash
python tests/test_invariants.py       # or: python -m pytest -q
```

## What works

- The checker (`verify.py`) combines the policy text, Cedar rules and precedent into a corroboration tier. A test makes sure no model call sneaks into it.
- I planted a fake citation in the draft (policy clause §7.9, which doesn't exist). The checker removes it.
- The sample denial is flagged as not allowed under the IRDAI rule, moved to the top of the letter, with *Manmohan Nanda* attached.
- The final letter only has claims with citations.

## What's still a stub

| File | Ticket | To be replaced with |
|---|---|---|
| `backend/pipeline/draft.py` | #8 | Bedrock draft (Strands agent loop) |
| `backend/pipeline/decompose.py` | #14 | entity-pair decomposition |
| `backend/pipeline/cedar.py` | #12 | real Cedar (open-source engine / AgentCore Policy / AVP) |
| `backend/pipeline/grounding.py` | #13 → #29 | NLI model on SageMaker |
| `backend/pipeline/precedent.py` | #19 | InLegalBERT search over Indian Kanoon |
| `backend/pipeline/ingest.py` | #9 → #31 | S3 + OpenSearch search |
| `backend/app.py` | #11 → #30 | AgentCore Runtime + Gateway |

`policies/coverage.cedar` is the real rule file. `cedar.py` is a Python stand-in that has to behave the same way.

## Folders

```
backend/
  schema.py            # #7 claim schema (no probability field, on purpose)
  app.py               # #11 FastAPI: /appeal, /health, serves the page
  pipeline/
    ingest.py          # #9   load documents
    draft.py           # #8   write the draft (plants the fake citation)
    decompose.py       # #14  split into claims
    grounding.py       # #13  check against policy text
    cedar.py           # #12  check against rules
    precedent.py       # #19  check against precedent
    verify.py          # #15  the checker
    assemble.py        # #16/#20  strip and order the letter
    run.py             # #11  runs it all
  data/                # #4   sample policy, denial letter, precedents
policies/coverage.cedar# #12  rules
frontend/index.html    # #10  page
tests/test_invariants.py
demo.py
```

The `#N` numbers are tickets from [`docs/buildmap.md`](docs/buildmap.md). How the pieces fit is in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).
