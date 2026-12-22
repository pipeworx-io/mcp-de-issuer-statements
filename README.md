# @pipeworx/de-issuer-statements

Revenue, net income, total assets and the full primary statements of German listed issuers, read live from the consolidated-statements workbook each issuer publishes with its annual report. Not XBRL-tagged; every answer says so.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 5960+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `de_issuer_figures(issuer, concepts?)` — revenue, net income and total assets for one issuer. Returns every line that fits each concept (none is chosen), each with the label verbatim, sheet and row, the values as printed, the scale as stated and the cell stating it, the period as the column header prints it, workbook date and sha256, and what the sheet says of itself (audited, IFRS, consolidated, or `not_stated`).
- `de_issuer_statement(issuer, statement, offset?, limit?)` — one whole statement (`income`, `balance`, `cash_flow`) as the workbook prints it, paged with `offset` / `next_offset`.
- `de_issuers_list()` — covered issuers and the ones that are not covered, with the reason.

## Output shape (`de_issuer_figures`)

`status`: `ok` | `not_covered` | `ambiguous_issuer` | `workbook_unreadable` | `invalid_input`.

- `ok`: `basis`, `issuer {id,name,match{kind,input}}` (`match.kind`: `exact_id` | `exact_name` | `alias` | `normalised` | `prefix`), `source`, `workbook {url, report, sha256, recorded_sha256, sha256_matches_recorded, bytes, retrieved_at, publication_date{value,basis}, http_last_modified, file_properties_modified}` (`publication_date.basis`: `http_last_modified` | `file_properties_modified` | `not_available`), `concepts_complete`, `concepts[]`.
- Each concept: `concept` (`revenue` | `net_income` | `total_assets`), `statement`, `status` (`candidates` | `line_not_in_workbook` | `line_present_value_blank`), `selected` (always null), `rule`, `candidate_count`, `candidates_complete`, `candidates[]`, `sheets_read[]`; a `line_not_in_workbook` answer also carries `unlabelled_numeric_rows[]` (numbers the sheet prints with no label, listed as printed and not mapped).
- Each candidate: `label`, `sheet`, `row`, `label_cell`, `match_kind` (`exact` | `prefix` | `contains` | `attributable_to_shareholders`), `how_matched`, `parent_label`, `all_values_blank`, `scale {as_stated, cell, status}`, `note_cell`, `values[]` with `cell`, `period_as_printed`, `period_year`, `period_qualifier`, `footnote_marker`, `header_cell`, `value`, `value_raw`, `blank`.
- `workbook_unreadable`: `reason` (`fetch_failed` | `http_404`-style (the HTTP status the issuer answered) | `too_large` | `not_a_workbook` | `parse_failed` | `sheet_missing` | `no_period_header`), `detail`, `retry_hint`. It says nothing about whether a line exists.

## Auth

Keyless.

## Data sources

- Each issuer's own annual-report financial-statements workbook, for Deutsche Telekom, BASF, Volkswagen, Fresenius, Merck KGaA, RWE, adidas, Beiersdorf and Deutsche Börse (Annual Report 2025). The workbook is fetched from the issuer on every call.
- Siemens is not covered: it publishes its audited statements only as PDF.

Notes for the next person:

- The workbooks carry no XBRL tags and no audit or IFRS statement of their own beyond what a title or footnote happens to say; those are quoted, never inferred.
- Scale is whatever the sheet prints (`€ million`, `Million €`, `millions of €`, `€ in millions`, `in €m`); Beiersdorf prints none. The reader never multiplies.
- Header quirks handled and stated in the row: a footnote digit fused into a year (`Dec. 31, 20241`), a footnote letter after a word (`2024 restateda`), restated and previous columns side by side (Fresenius), columns in ascending year order (Beiersdorf).
- RWE and Beiersdorf print their balance-sheet totals with no label, so total assets is `line_not_in_workbook` for them and the unlabelled rows are shown.
- Adding an issuer means opening its workbook, recording sheet names, header rows and scale cell, and adding a fixture and a test. The sha256 of each opened workbook is recorded in `src/issuers.ts`.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "de-issuer-statements": {
      "url": "https://gateway.pipeworx.io/de-issuer-statements/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/de-issuer-statements/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/de-issuer-statements/mcp?meta=1` lists this pack's tools plus **up to 49 shared Pipeworx tools** (49 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/de-issuer-statements/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 5960+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/de_issuer_figures \
  -H 'Content-Type: application/json' \
  -d '{"issuer":"deutsche-telekom"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/de_issuer_figures`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-de-issuer-statements` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/de-issuer-statements/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "de-issuer-statements": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-de-issuer-statements"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about De Issuer Statements data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
