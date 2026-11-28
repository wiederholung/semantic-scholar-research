# Semantic Scholar Research

An unofficial, local-first plugin for researching scientific papers with Semantic Scholar in Codex and Claude Code. It sends your API key only to Semantic Scholar.

## Features

- **Find and identify papers.** Search by topic and filter by year, venue, field of study, or open-access status. Look up a paper by DOI or compare candidate records when you only have a title.
- **Discover related work.** Get recommendations based on papers you select. Follow a paper’s references to the works it cites, or look up later papers that cite it.
- **Find relevant passages.** Search indexed snippets for text matching your query and see which paper each passage comes from.
- **Export BibTeX.** Save the entries Semantic Scholar supplies for your selected papers to a `.bib` file. The plugin flags missing entries and duplicate citation keys.

> [!WARNING]
> **Before publication, review each BibTeX entry yourself.**
>
> Semantic Scholar records can have missing fields or inconsistent formatting. Check the author list, title capitalization, venue, year, and DOI against the publisher’s record, and adjust the entry to meet your target venue’s requirements.

## Install

Prerequisites: [uv](https://docs.astral.sh/uv/) and Python 3.11 or newer. A Semantic Scholar API key is recommended but not required for most endpoints.

### Codex

```shell
codex plugin marketplace add wiederholung/semantic-scholar-research && codex plugin add semantic-scholar-research@wiederholung-semantic-scholar
```

Start a new Codex task after installation so the bundled skill is loaded.

### Claude Code

```shell
claude plugin marketplace add wiederholung/semantic-scholar-research && claude plugin install semantic-scholar-research@wiederholung-semantic-scholar
```

Run `/reload-plugins` if Claude Code asks you to activate the installed plugin.

The chained commands work in Bash, zsh, and PowerShell 7+. In Windows PowerShell 5.1, run the two commands separately.

## Authentication

Set the key in the process environment or in the active project's `.env`:

```text
SEMANTIC_SCHOLAR_API_KEY=
SEMANTIC_SCHOLAR_REQUESTS_PER_SECOND=1
```

Never pass the key on a command line or commit `.env`. The CLI sends it only in the `x-api-key` header and excludes it from output.

## Use

Ask Codex or Claude Code to use the Semantic Scholar Research skill. Typical requests include:

- “Find recent papers on multi-agent theory of mind and disambiguate duplicate records.”
- “Trace direct descendants and foundations of DOI:10.1000/example.”
- “Export exact Semantic Scholar BibTeX for these confirmed paper IDs.”

The bundled CLI is also available from a checkout:

```shell
uv run --project plugins/semantic-scholar-research s2-agent search --query "multi-agent theory of mind" --limit 10
```

Normal output is one JSON object. See the [output contract](plugins/semantic-scholar-research/skills/semantic-scholar-research/references/output-contract.md) for result paths and exit codes.

## Evidence limits

Semantic Scholar metadata, abstracts, TLDRs, citation contexts, and snippets are discovery evidence, not proof that the full paper was read or validated. Citation counts and influential-citation flags are signals, not quality judgments. Free-text title matches always require explicit selection before downstream citation or BibTeX work.

## Development

```shell
cd plugins/semantic-scholar-research
uv sync --all-groups
uv run ruff check .
uv run pytest
uv build
```

This project is not affiliated with or endorsed by Semantic Scholar or Ai2. API use and returned data remain subject to the [Semantic Scholar API License Agreement](https://www.semanticscholar.org/product/api/license).

## License

The original code in this repository is available under the [MIT License](LICENSE). Third-party services and dependencies retain their own terms; see [THIRD_PARTY.md](THIRD_PARTY.md).
