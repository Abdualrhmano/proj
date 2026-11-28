# News-to-Social n8n Workflow

This repository contains a single n8n workflow export (`my_workflow.json`) rather than a standalone application codebase. The workflow automates a news-to-content pipeline.

## Workflow stages

1. A scheduled trigger starts the workflow.
2. An HTTP Request node retrieves news through NewsAPI.
3. Switch/IF nodes route and filter items by priority and availability of useful media/source information.
4. Separate AI nodes prepare platform-specific text for Telegram, Twitter/X, Facebook, and Instagram.
5. HTTP/Telegram nodes publish content to the configured channels.
6. A Google Sheets node records output for tracking.

## Import and configure

1. Run an n8n instance that is compatible with the node versions recorded in the workflow export.
2. Import `my_workflow.json` through the n8n UI or CLI.
3. Recreate all required credentials in n8n's credential manager (news provider, AI provider, Telegram, social networks, and Google Sheets).
4. Select your own destination accounts and spreadsheet; do not reuse identifiers copied from an exported workflow.
5. Keep the workflow inactive until credentials, permissions, destination accounts, and content review are verified.
6. Execute a manual test with a private test destination before enabling the schedule.

Example CLI import:

```bash
n8n import:workflow --input=my_workflow.json
n8n start
```

## Security and publishing safeguards

Workflow exports can contain account IDs, chat IDs, URLs, and credential references even when API secrets are managed separately. Review the JSON before sharing it publicly. Store credentials in n8n, rotate any credential that has been exposed, and restrict who can edit or activate the workflow.

Automated social posting can publish inaccurate or unauthorized content. Add a human-approval step, source attribution, duplicate checks, platform-specific rate limits, and a rollback process before production use.

## Project status

This repository is a workflow export only. It does not include a hosted n8n instance, provider credentials, a backend service, automated tests, or proof that every connected provider is currently authorized and operational.

## License

No license file is currently present.