# drone-news-agent-

A small project that prepares and publishes drone-related news posts using an n8n workflow.

## What this repo contains

- `n8n_workflow.json` — placeholder for the exported n8n workflow (paste your export here).
- `samples/` — example posts you can use for testing or as templates.
- `screenshots/` — store screenshots required for the README or release notes.

## Usage

1. Import the n8n workflow: paste your exported workflow JSON into `n8n_workflow.json` or replace that file with the n8n export.
2. Review example posts in `samples/` to see formatting expectations (Markdown frontmatter and body).
3. Add screenshots to `screenshots/` and reference them in this README.

## Example sample post format

Each sample in `samples/` is a Markdown file that includes a YAML frontmatter block with metadata. Example frontmatter keys:

- title
- date
- author
- tags
- summary

Then include the body content in Markdown.

## Contributing

Contributions are welcome. Please open issues or pull requests describing the change.

## License

Add a license file or statement here.
