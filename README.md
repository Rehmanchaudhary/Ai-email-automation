# AI Email Automation

An autonomous AI-powered email assistant that reads, classifies, and responds to real emails automatically. It is live and cloud-deployed — anyone can test it by sending an email.

## Test the live project

**Send an email to the agent's test address: abdulrehmanrauf5551@gmail.com**

- Send it from a *different* account than the test inbox.
- Do not open/read the message in the test inbox first — the agent looks for unread mail.
- Wait about 1–2 minutes for the automatic reply (typical response time is around 60 seconds).

This address is for testing the agent only.

## How it works

```text
Incoming Gmail message (unread)
        |
        v
Gmail API (OAuth)  ->  classify category  ->  detect urgency
        |                                            |
        +--------------------+-----------------------+
                             v
              Groq LLM (openai/gpt-oss-20b)
              generates a professional reply
                             |
                             v
              Gmail API sends the reply
```

- `app.py` runs a small Flask health endpoint and starts the automation loop in a background thread.
- `src/email_automation.py` contains the polling loop, sender filters (automated/no-reply and self-sent mail are skipped), classification, urgency detection, and reply generation.
- Deployed on **Render** (see `Procfile`), with **UptimeRobot** pinging the service so the free instance stays awake.

## Setup

```bash
pip install -r requirements.txt
python app.py
```

Required environment variables (names only — never commit values):

- `GROQ_API_KEY`
- `TOKEN_JSON`
- `CREDENTIALS_JSON`

The Gmail OAuth app must be published to Production so refresh tokens do not expire after 7 days as they do in Testing mode. On the host, set the variables above in the service environment settings, then redeploy.

## Update (Dec 2026)

Groq shut down `llama-3.1-8b-instant` on 16 Aug 2026, so the model was switched to `openai/gpt-oss-20b` (Groq's official replacement) and the service was redeployed on Render.

## Licence

MIT — see [LICENSE](LICENSE).
