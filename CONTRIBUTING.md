# Contributing

Thank you for your interest in contributing to **n8n Sales Data Pipeline**!

## Making Changes

1. Fork the repository and create a feature branch:
   ```bash
   git checkout -b feat/your-change
   ```
2. Start n8n locally using Docker:
   ```bash
   cp .env.example .env
   docker compose up -d
   ```
3. Import `sales-data-pipeline.json`, make your changes in the n8n editor, and export the updated workflow back to `sales-data-pipeline.json`.
4. **Never commit secrets or real credentials.** Ensure all HTTP/API nodes reference n8n credentials by name/ID only and do not contain hardcoded tokens.
5. Validate your JSON locally before opening a pull request:
   ```bash
   python -m json.tool sales-data-pipeline.json > /dev/null
   ```
6. Update `README.md` and `CHANGELOG.md` if you add or rename nodes.
