# Multi-Model SDR Outreach Agent

A Gradio prototype for comparing three sales email drafts, choosing one and editing it before sending. The part I wanted to test was orchestration: multiple model outputs, a separate selection step and a human decision before any email is sent.

## Try it without an API key or email account

Install [uv](https://docs.astral.sh/uv/) and use Python 3.12 or 3.13. From the repository root:

```bash
uv sync
uv run pytest
uv run python app.py
```

Use a fictional prospect, generate drafts and edit the selected draft. By default, `DEMO_MODE=true` and `ALLOW_EMAIL_SEND=false`: generation uses local templates and sending is a dry run. No `.env` is required for that walkthrough.

## What happens behind the UI

| Stage | Demo | Live |
| --- | --- | --- |
| Draft | Three template-based approaches | Professional and Creative run on Gemini; Consultative runs on Groq. |
| Select | The Consultative draft is selected | A Groq manager selects a candidate. Unrecognized selections fall back to the first draft. |
| Review | Inspect and edit the selected text | Same manual review before the separate send action. |
| Deliver | Dry run by default | SMTP only when explicitly enabled and configured. |

## Optional live setup

Copy [`.env.example`](.env.example) to `.env`. Set `DEMO_MODE=false` with both `GEMINI_API_KEY` and `GROQ_API_KEY`; model IDs are configurable. Leave `ALLOW_EMAIL_SEND=false` to check live generation without sending mail. Live delivery can send a real message and requires `ALLOW_EMAIL_SEND=true`, `SMTP_USER`, and `SMTP_PASSWORD`. Use an address you control for any delivery test, and never commit credentials.

## Code and verification

- [app.py](app.py): Gradio prospect form, side-by-side draft review and manual send action.
- [src/pipeline.py](src/pipeline.py): parallel live generation, draft selection and the deterministic demo path.
- [src/settings.py](src/settings.py), [src/email_sender.py](src/email_sender.py): provider setup and SMTP gating.
- [tests/test_pipeline.py](tests/test_pipeline.py): candidate output, demo labeling, dry-run behavior and rejection of missing live credentials.

This is a text-only proof of concept, not a campaign platform. Offline tests do not establish live model access, SMTP delivery or better reply rates.

See [LICENSE](LICENSE) for rights and reuse terms.
