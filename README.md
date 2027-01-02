# MyKIFRS MCP

Full-text search over Korean accounting standards and the official Q&A that interprets them, served as a remote [MCP](https://modelcontextprotocol.io) server for accounting professionals.

The corpus covers K-IFRS, K-GAAP (일반기업회계기준), interpretations, the Conceptual Framework, Korean auditing standards, ICFR (내부회계관리제도) standards, SME and non-profit accounting standards, the authoritative Q&A (회계기준원·금융감독원·신속처리질의·IFRS IC agenda decisions), KASB implementation task force (정착지원TF) discussions and audit-firm quality control meetings (품질관리실장 회의), KICPA quality control, review, assurance, ethics and valuation standards (latest editions), regulator-issued standards such as the non-profit (공익법인) and condominium (집합건물) accounting standards, and supporting material: Q&A maintenance lists (질의회신 정비목록), exposure drafts, amendment announcements, standard-setting projects (제정개정과제, each with its stage history, the IASB exposure drafts and discussion papers, and KASB comment letters), KICPA auditor-disagreement council cases, and valuation material. Standards are stored paragraph by paragraph, and each paragraph carries the Q&A that cite it. Q&A and material that lost force after a standard changed are flagged (`validity`), together with the source that says so.

Sources are ranked in two tiers, and tier 1 is served by the two core search tools: `search_standards` returns standard paragraphs together with the KICPA- and regulator-issued standards, and `search_qnas` returns Q&A together with 정착지원TF and quality control meeting material. `search_materials` covers tier 2 — supporting material.

- Endpoint: `https://mykifrs.eocpa.kr/mcp` (Streamable HTTP, stateless)
- Protocol: MCP revision `2026-07-28` (per-request metadata, `server/discover`, no handshake) and `2025-11-25` and earlier (`initialize`) are both served on that one endpoint
- Sign-in: your email at [eocpa.kr](https://eocpa.kr) when the client connects — the same account works for MyDART and MyFSS
- Nothing to install: register the URL in claude.ai, Claude Desktop, Claude Code, Cursor, or any Streamable HTTP client
- Landing page (Korean): [eocpa.kr/mykifrs](https://eocpa.kr/mykifrs)

## Why

A language model can paraphrase an accounting standard; a practitioner has to cite it. The paragraph number, the exact wording, the conditions in the neighboring paragraphs, and the regulator's answer to the same question are what go into a memo. This server returns them verbatim: search hits point at a `unique_key` such as `1116-33`, `get_paragraph` returns that paragraph with its surrounding context, and `related_qnas` lists the Q&A documents that were issued about it.

## Tools

| Tool | Input | Returns |
|---|---|---|
| `search_standards` | `query`, `category?`, `std_num?`, `limit?`, `offset?` | One relevance-ranked list of standard paragraphs (`kind: "paragraph"` — `unique_key`, standard title, category, source `url`, snippet) and KICPA quality control/review/assurance/ethics standards and regulator-issued standards (`kind: "assure"`·`"ext_std"` — `material_key` for `get_material`); `category` narrows to one family (K-IFRS, K-GAAP, auditing, SME, …) |
| `search_qnas` | `query`, `limit?`, `offset?` | One relevance-ranked list of Q&A (`kind: "qna"` — `qna_key`, document number, source `url`, date, issuing body, related standards as text (`rel_stds`) and as paragraph keys for `get_paragraph` (`rel_keys`); withdrawn or amended Q&A carry `validity`) and 정착지원TF / quality control meeting material (`kind: "tf"`·`"qc"` — `material_key` for `get_material`) |
| `get_paragraph` | `unique_key`, `context?` | The paragraph text with `context` neighbors on each side, standard metadata, and `related_qnas` |
| `get_qna` | `doc_number` or `qna_key` | Full text of a Q&A document (an array — a number can appear more than once or be empty; `qna_key` = `{source}:{id}` pins one row) |
| `list_standards` | `category?` | Catalog of standards in the corpus with their `std_num` |
| `search_materials` | `query`, `board?`, `limit?`, `offset?` | Supporting material: Q&A maintenance lists, exposure drafts, amendment announcements, standard-setting projects (stage history, IASB exposure drafts and discussion papers, KASB comment letters), KICPA council cases, valuation material (`material_key`, board, category, date, snippet); material that lost force carries `validity` |
| `get_material` | `material_key`, `max_chars?`, `offset_chars?` | Full text of one material, including the parsed text of its attachments; long texts continue with `offset_chars` |

Every tool is read-only and idempotent. No external call is made while serving a request.

### Search behavior

- Every query token must appear (AND, matched as a substring, so two-character terms like 리스 work). A paragraph also matches when a token is in its section heading. Look-alike words are not counted as a match: 리스 does not match inside 리스크 (risk) or 체크리스트 (checklist), 감사 not inside 감사합니다, 공시 not inside 공시지가. When no paragraph (or Q&A, or supporting material in `search_materials`) contains every token, the search adds partial matches, ranked higher the more of the query they cover; TF, meeting and issued-standard material that does contain every token stays in the list: `relaxed` lists the words searched (`used`) and the words left out (`dropped`: absent from the paragraphs, Q&A or material it searched, or after the twelfth word), and `missing` on a result lists the words that result does not contain.
- Results come in pages: `total` is the number of matches and `next_offset` is the `offset` of the next page (`null` on the last one). Keep `limit` unchanged while paging.
- Results are ranked by a BM25-style relevance over all tokens: section-heading hits and adjacent phrases (리스변경 / 리스 변경) rank higher, and requirement paragraphs rank above Basis for Conclusions and illustrative examples.
- Every hit carries a source `url`: the section page of the KASB standards viewer for paragraphs, the viewer's Q&A page for current Q&A (`null` for the legacy Q&A series, which the viewer does not show), and the original page for KASB/KICPA material.
- Search hits return a snippet with matched terms wrapped in `⟦…⟧`. A snippet is a fragment; quote `get_paragraph`'s `content_text`, never the snippet.
- `unique_key` is `{standard number}-{paragraph number}` and paragraph numbers are not digits-only (`B58`, `AG12`, `6.1.1`). Pass the value verbatim.

## Using the server

### 1. Connect

Register the endpoint without a key. The client opens the eocpa.kr sign-in page, where you enter your email, type the verification code sent to it, and allow the connection. If you are new, you sign up on the same page. The server answers `401` until you sign in, so a client that supports OAuth detects the sign-in on its own.

**claude.ai and Claude Desktop** — open [Connectors](https://claude.ai/customize/connectors), choose Add → Add custom connector, enter the URL, then connect. On Team and Enterprise plans an Owner adds it first in the organization settings.

```
https://mykifrs.eocpa.kr/mcp
```

**Claude Code**

```bash
claude mcp add --scope user --transport http mykifrs https://mykifrs.eocpa.kr/mcp
claude mcp login mykifrs
```

**Other clients that support OAuth** — register the same URL and sign in when asked.

A Claude Code plugin manifest is included at [.claude-plugin/plugin.json](.claude-plugin/plugin.json), and [server.json](server.json) is the manifest for the official MCP Registry.

You can review and remove connections at [eocpa.kr/account](https://eocpa.kr/account).

### 2. If you already have an eocpa token

New eocpa tokens are no longer issued. A token you received earlier keeps working in any of these slots:

| Slot | Example |
|---|---|
| Custom header | `x-eocpa-token: <token>` (also accepted: `x-api-key`) |
| Bearer | `Authorization: Bearer <token>` |
| Query string | `https://mykifrs.eocpa.kr/mcp?key=<token>` |

### 3. Check

```bash
curl https://mykifrs.eocpa.kr/health

# Without a credential: 401 and a WWW-Authenticate header
curl -i -X POST https://mykifrs.eocpa.kr/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

On this endpoint every request without a credential, `initialize` and `tools/list` included, returns `401` with a `WWW-Authenticate` header that points to the sign-in service. An eocpa token that is not valid returns `403` with a message that says so, and an expired sign-in returns `401` so that the client can sign in again.

### PlayMCP channel

`https://mykifrs.eocpa.kr/mcp/playmcp` is the same server behind the same authentication, with the response contract the PlayMCP platform requires: every tool result stays within 24,000 characters. Results that would exceed it are structurally truncated (array tails and the longest strings are shortened) and flagged with `playmcp_truncated: true`, a `playmcp_truncation_note`, and `playmcp_text_truncated` on any object whose text was cut. The standard `/mcp` endpoint never truncates.

## Data and terms of use

The corpus is **not** part of this repository. Standards text is the work of the Korea Accounting Standards Board and, for K-IFRS, the IFRS Foundation; the Q&A are publications of KASB and the Financial Supervisory Service. The hosted server is offered for personal reference by accounting practitioners. Redistribution of the full text or turning the corpus into a public service requires the rights holders' permission.

## Links

- Service page (Korean): [eocpa.kr/mykifrs](https://eocpa.kr/mykifrs)
- Companion MCP services — one eocpa.kr account works for all three:
  - [MyDART MCP](https://github.com/taesueocpa/mydart-mcp) — Korean OpenDART disclosures, financial statements and audit reports (KAM, going concern, ICFR)
  - [MyFSS MCP](https://github.com/taesueocpa/myfss-mcp) — FSS/FSC accounting and disclosure supervision documents
- [eocpa.kr](https://eocpa.kr) — hub and sign-in
