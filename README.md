# News-to-Social n8n Workflow

This repository contains one n8n workflow export (`my_workflow.json`) rather than a standalone application. It is a compact automation definition for transforming scheduled news items into channel-specific content.

## Workflow stages

1. A schedule trigger starts an ingestion run.
2. An HTTP Request node retrieves news from a configured provider.
3. Switch/IF nodes route and filter items.
4. AI nodes generate copy for Telegram, Twitter/X, Facebook, and Instagram.
5. Publishing nodes send to configured channels.
6. Google Sheets records workflow output.

## Import and configure

1. Start an n8n instance compatible with the exported node versions.
2. Import `my_workflow.json`.
3. Configure provider credentials privately in n8n.
4. Replace the workflow's placeholder values for the NewsAPI key, Telegram destination, and Google Sheets destination using your own private configuration.
5. Verify channel permissions and review the complete publishing path.
6. Test manually with private destinations before enabling the schedule.

```bash
n8n import:workflow --input=my_workflow.json
n8n start
```

## Security and publishing safeguards

- Embedded NewsAPI credentials and destination IDs have been replaced with placeholders in the committed export.
- If the previously embedded NewsAPI key was real, revoke it and create a replacement. Replacing it in the current file does not remove it from older Git history.
- Store API keys and OAuth tokens in n8n credentials or a secret manager, never in exported JSON.
- Add a human-approval step, source attribution, duplicate checks, platform-specific rate limits, and a rollback process before autonomous publication.

## Repository relationship

This workflow export is also present in `Autonomous-Multi-Platform-Content-Broadcaster`, which is the more descriptive canonical repository for the multi-channel broadcaster. This `proj` repository is retained as a legacy copy; new development should be made in the canonical repository to avoid drift.

## Project status

Workflow definition only. No hosted n8n instance, provider credentials, backend service, automated tests, or verified live integrations are included.

## License

No license file is currently present.
