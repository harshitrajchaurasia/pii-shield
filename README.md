# PII Shield

Paste a prompt before you send it to ChatGPT, Claude or any other chatbot, and get it back with the personal details swapped for placeholders like `[NAME]` and `[SSN]`. The chatbot can still write the letter or review the resume; it just never sees who it is about.

**[Try it in your browser](https://pii-shield.saakura.dev)**. Nothing you paste is stored or logged.

![A bank dispute prompt with the name, address, card, email and phone replaced](docs/preview.png)

## What it does

```mermaid
flowchart LR
  P([Your prompt]) --> R[Patterns for numbers<br/>SSN, cards, routing,<br/>phones, IDs, keys]
  P --> C[Context words<br/>Dear, account, password:]
  P --> N[spaCy name model<br/>names and places]
  R & C & N --> O[Overlaps resolved,<br/>longest match wins]
  O --> S([Safe prompt<br/>NAME, SSN, PHONE...])
```

Your prompt:

> Help me write a dispute letter to my bank. My name is Jessica Miller, email jessica.miller@gmail.com, phone (415) 555-0132. My SSN is 123-45-6789, routing number 021000021, account 4402871933.

What the chatbot gets:

> Help me write a dispute letter to my bank. My name is [NAME], email [EMAIL], phone [PHONE]. My SSN is [SSN], routing number [ROUTING_NUMBER], account [BANK_ACCOUNT].

Six details replaced in 13.6 ms (median of 20 runs on the live server, one CPU). With Fast mode, which skips the name model, it takes 2.1 ms.

| Kind | What it finds |
|---|---|
| Identity | Names, email, phone, date of birth, street address, ZIP, city |
| Government and tax IDs | SSN, ITIN, EIN, driver's license, passport (also UK NIN, Aadhaar, PAN) |
| Money | Cards including Amex, CVV, bank account, routing number, IBAN and SWIFT |
| Health | Medicare MBI, medical record number, health plan member ID |
| Digital | IP address, URL, usernames, passwords, API keys and tokens (GitHub, AWS, Stripe, `sk-` keys, Slack, Google, JWTs) |

The web page uses plain placeholders like `[PHONE]`. The library defaults to detailed ones like `[PHONE_US]`, set with `use_granular_tokens` and `token_aliases`.

## Why not just ask the chatbot to ignore it?

- Once a prompt is sent, the details are on someone else's server. Masking has to happen before.
- A rule like "any 9 digits" would also hit order numbers. Context words decide instead: "My order 123456789" is left alone. A number written exactly like an SSN, `123-45-6789`, is masked wherever it appears, to be safe.
- No AI service is called to do the masking, so the check itself leaks nothing.

## What it gets wrong

I tried it on sentences meant to trip it up:

| Prompt | Result |
|---|---|
| Ask Rose to water the rose bushes by Friday. | "Rose" is missed: a name that is also an everyday word |
| Ping me at five five five, oh one three two. | Missed: numbers spelled out in words |
| Send it to 42 Elm Street, Springfield, IL 62704. | `[ADDRESS], [LOCATION], IL [ZIP]` |
| Dr. Nguyen Van Thanh saw the patient, MRN 00482913. | `[NAME] saw the patient, MRN [MRN]` |

So read the safe prompt before you send it. Names are the weak spot: full names and names after "Dear", "Mr." or "my name is" are caught, a lone first name that is also an everyday word can slip through.

It is tuned for US formats and English text. UK, EU and India formats are detected too.

## Run it yourself

```bash
git clone https://github.com/harshitrajchaurasia/pii-shield.git
cd pii-shield
pip install -e ".[api,excel,full]"
python -m spacy download en_core_web_md
cd web_service && uvicorn app:app --port 8082
```

Open http://localhost:8082. File upload (CSV, Excel, Word, PowerPoint and text files) is off on the public demo and can be turned on when you host it yourself.

From Python:

```python
from pi_remover import PIRemover, PIRemoverConfig

remover = PIRemover(PIRemoverConfig(enable_ner=False))  # patterns and dictionaries only

print(remover.redact("Email jessica.miller@gmail.com, SSN 123-45-6789"))
# Email [EMAIL], SSN [SSN]

details = remover.redact_with_details("...")  # .redacted_text, .redactions
```

## Tests

```bash
pip install pytest
PYTHONPATH=src python -m pytest -q tests/test_remover.py tests/test_edge_cases.py tests/test_us_pii.py
```

158 tests, run with lint and type checks on every push.

## Costs

No AI service and no per-prompt fee. The live demo runs in a container capped at one CPU and 1 GB of memory, with the name model loaded once at start.

## License

MIT. Built with Python, FastAPI and spaCy (`en_core_web_md`).
