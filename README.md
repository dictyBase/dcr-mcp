# dcr-mcp

`dcr-mcp` connects your AI assistant to the dictyBase Dicty Stock Center. Ask about *Dictyostelium* strains, plasmids, genes, phenotypes, and publications in plain language.

## Table of Contents

- [What dcr-mcp Does](#what-dcr-mcp-does)
- [Start Here: From a Broad Question to a Specific Stock](#start-here-from-a-broad-question-to-a-specific-stock)
- [Ask Questions in Plain Language](#ask-questions-in-plain-language)
  - [Search the Catalog](#search-the-catalog)
  - [Find a Name or an ID](#find-a-name-or-an-id)
  - [Find Strains and Plasmids for a Gene](#find-strains-and-plasmids-for-a-gene)
  - [Find Strains by Phenotype](#find-strains-by-phenotype)
  - [Read More Pages of Phenotype Results](#read-more-pages-of-phenotype-results)
  - [Read a Strain Record](#read-a-strain-record)
  - [Read a Plasmid Record](#read-a-plasmid-record)
  - [Read a Cited Publication](#read-a-cited-publication)
  - [Check Stock Availability](#check-stock-availability)
  - [Run a Multi-Step Research Workflow](#run-a-multi-step-research-workflow)
- [Read the Literature in Plain Language](#read-the-literature-in-plain-language)
- [Do Deep Research](#do-deep-research)
  - [Use ChatGPT Deep Research Mode](#use-chatgpt-deep-research-mode)
  - [Run a Long Investigation in Any Client](#run-a-long-investigation-in-any-client)
- [Ready-Made Research Prompts](#ready-made-research-prompts)
- [Tips for Better Answers](#tips-for-better-answers)
- [Connect Your AI Assistant](#connect-your-ai-assistant)
  - [Claude.ai and Claude Desktop](#claudeai-and-claude-desktop)
  - [ChatGPT](#chatgpt)
  - [Claude Code](#claude-code)
  - [OpenAI Codex CLI](#openai-codex-cli)
  - [Cursor](#cursor)
  - [Windsurf](#windsurf)
  - [VS Code with GitHub Copilot](#vs-code-with-github-copilot)
  - [Any Other MCP Client](#any-other-mcp-client)
  - [Confirm the Connection](#confirm-the-connection)
- [Install and Run the Server](#install-and-run-the-server)
  - [Build from Source](#build-from-source)
  - [Server Options](#server-options)
  - [Deploy for Web Clients](#deploy-for-web-clients)
- [CI](#ci)
  - [ChatGPT Plugin Releases](#chatgpt-plugin-releases)

## What dcr-mcp Does

The Dicty Stock Center keeps *Dictyostelium* strains and plasmids. Each record has an ID, a genotype, phenotypes, a depositor, publications, and a stock page URL.

`dcr-mcp` makes this catalog available to AI assistants that use the Model Context Protocol (MCP). Type a question in your chat window. The assistant selects the correct lookup and answers with links.

`dcr-mcp` gives your assistant 12 tools:

| Ability | Tool name | Use it for |
| :--- | :--- | :--- |
| Name suggestions | `autocomplete_stocks` | Fast suggestions from 3 or more letters of a stock name or ID. |
| Catalog search | `search_stocks` | Broad search of names, genotypes, summaries, and phenotypes. |
| Stocks for a gene | `find_stocks_by_gene` | The gene product and synonyms, every strain for the gene, and plasmids with the gene name in their name. Accepts a gene name or a `DDB_G` ID. |
| Strain record | `get_strain` | One `DBS...` record. |
| Plasmid record | `get_plasmid` | One `DBP...` record. |
| Plasmid sequence | `get_plasmid_sequence` | The DNA sequence of one `DBP...` plasmid as FASTA. |
| Strains by phenotype statement | `search_phenotypes` | Up to 50 strains that match free words in a phenotype, an environment, or an assay. |
| Strains by phenotype term | `list_strains_with_phenotype` | Strains that have one exact phenotype term (`phenotype_term`), in pages. |
| Availability check | `check_availability` | Stock status of up to 25 IDs. |
| Publication | `get_publication` | Title, authors, journal, abstract, and links of one paper that you select by PubMed ID. |
| Document search | `search` | Up to 20 strains and plasmids (ID, title, URL) for ChatGPT deep research. |
| Document fetch | `fetch` | One full strain or plasmid record for an ID that `search` returns. |

You do not call these tools yourself. The names help you find them in the tool log of your assistant.

The tools are read-only. `dcr-mcp` cannot change a stock center record.

## Start Here: From a Broad Question to a Specific Stock

You do not need a stock ID to start. Start with your research topic. Each answer gives you names and IDs. Your assistant uses them in the next step.

This example follows one researcher who studies cAMP signaling, chemotaxis, and aggregation. The researcher never types an ID. The assistant finds every ID.

1. **Start with your topic.**

   > I study chemotaxis in Dictyostelium. What does the stock center have?

   **What you get:** A ranked list of strains and plasmids with "chemotaxis" in their names, genotypes, summaries, or phenotypes. The list includes folate chemotaxis mutants such as HG5013 and HG5125. (`search_stocks`)

2. **Narrow the list to a phenotype.**

   > Which strains have a defect during aggregation?

   **What you get:** Strains with a phenotype statement that matches "aggregation". One result is regA- (DBS0236257), a regA null mutant. (`search_phenotypes`)

3. **Focus on one gene.**

   > Tell me about the gene regA and the stocks for it.

   **What you get:** The gene product (cAMP phosphodiesterase RegA), the gene ID (DDB_G0284331), and the synonyms. You also get every strain for regA with its stock status and the plasmids with regA in their name. (`find_stocks_by_gene`)

   The gene name must be the dictyBase gene name. For example, `carA` finds no gene, but `carA-1` (cAMP receptor 1) works. If your assistant cannot find a gene, ask it to search for the name first:

   > The gene carA was not found. Search the stock center for carA and tell me the correct dictyBase gene name.

4. **Read one record.**

   > Show the regA null strain from that list.

   **What you get:** The genotype, depositor, stock status, phenotypes, and publications of the strain. The phenotypes include "aberrant oscillatory cAMP signaling" and "increased cAMP level". Each phenotype shows the PubMed ID of the paper that reports it. (`get_strain`)

5. **Read the paper behind the record.**

   > What does the paper behind that strain report?

   **What you get:** The title, authors, journal, abstract, and PubMed and DOI links. For this strain, the paper is "An intersection of the cAMP/PKA and two-component signal transduction systems in Dictyostelium" (PubMed 9582277). (`get_publication`)

6. **Check the stock before you order.**

   > Is it in stock? Suggest in-stock alternatives if not.

   **What you get:** The stock status and the stock page link. If the strain is not in stock, the assistant suggests in-stock strains from the regA list. (`check_availability`)

Words such as "that list", "that strain", and "the second one" refer to an earlier answer in the same chat. Use them to move from one step to the next. You can also put all steps in one instruction. See [Run a Long Investigation in Any Client](#run-a-long-investigation-in-any-client).

## Ask Questions in Plain Language

This section is a reference for each type of question. The sections go from broad to specific. Write a normal question. Your assistant selects the lookup and answers with links to the stock center and PubMed.

### Search the Catalog

Use a research topic, a construct name, a depositor, or a phrase from a description. Enter at least 2 characters.

**Type one of these:**

> What does the stock center have for chemotaxis?

> Search the stock center for strains with GFP in the genotype.

> Search for act15, but only plasmids.

> Show stocks that mention Knecht.

**Behind the scenes:** `search_stocks`, or `search` in ChatGPT deep research.

The search returns 15 results by default. Ask for more results (up to 100) if the list is too short.

### Find a Name or an ID

Use the first letters of a stock name or an ID. Enter at least 3 characters.

**Type one of these:**

> Autocomplete Dicty stocks that start with act15.

> Give me 10 quick suggestions for pDGB.

**Behind the scenes:** `autocomplete_stocks`.

### Find Strains and Plasmids for a Gene

Use a gene name (for example `pkaC`) or a `DDB_G...` gene ID. The gene name must be the dictyBase gene name. For example, use `carA-1`, not `carA`.

**Type one of these:**

> What strains and plasmids are available for the gene pkaC?

> Find every strain linked to DDB_G0283907.

> Which stocks exist for pkaC, and which stocks are in stock?

> What are the synonyms and the gene product for pkaC?

**Behind the scenes:** `find_stocks_by_gene`.

Plasmid matches are text matches on the plasmid name. Ask your assistant to read the plasmid record before you order it.

### Find Strains by Phenotype

A phenotype statement on a strain has three parts: a phenotype (for example
"abolished vegetative growth"), an environment (for example "in suspension"),
and an assay (for example "motility assay"). Use plain words for any part.

**Type one of these:**

> Which strains have an aggregation defect?

> Find strains with a phenotype measured in suspension.

> List every strain with the phenotype term abolished vegetative growth.

**Behind the scenes:** `search_phenotypes`, then `get_strain`. For a complete
list of one phenotype term, the assistant then calls
`list_strains_with_phenotype`.

`search_phenotypes` returns at most 50 strains and has no more pages.
`list_strains_with_phenotype` accepts only the exact, case-sensitive phenotype
term from a strain record (`phenotype_term`). It does not accept an environment,
an assay, or free words. It reports the strains on each page, not a catalog
total.

### Read More Pages of Phenotype Results

`list_strains_with_phenotype` returns strains in pages of 10 by default (up to
100). Ask for the next page:

> Show the next page of strains with that phenotype term.

The output reports `has_more` and `page_count`. `has_more=false` (`next_cursor`
0) means the last page. `page_count` counts the strains on the current page, not
the catalog.

### Read a Strain Record

Use a strain ID (`DBS...`), or refer to a strain from an earlier answer.

**Type one of these:**

> Show the record for DBS0350840.

> What is the genotype of DBS0350840?

> Show every phenotype and publication for strain DBS0350707 in full detail.

> Who deposited DBS0350840?

**Behind the scenes:** `get_strain`, or `fetch` in ChatGPT deep research.

By default, the record shows at most 10 phenotypes and 5 publications. The record also shows the totals. Ask for "full detail" to see every annotation.

### Read a Plasmid Record

Use a plasmid ID (`DBP...`), or refer to a plasmid from an earlier answer.

**Type one of these:**

> Show the record for plasmid DBP0391806.

> Which genes are linked to plasmid DBP0391557?

> Who deposited plasmid DBP0391806?

> Which publications cite plasmid DBP0391806?

> Give me the DNA sequence of plasmid DBP0391806 as FASTA.

**Behind the scenes:** `get_plasmid`, or `fetch` in ChatGPT deep research. The sequence request uses `get_plasmid_sequence`.

The plasmid record shows the sequence length, but not the sequence. Ask for the sequence only when you need it. A sequence can have several thousand bases.

### Read a Cited Publication

Strain and plasmid records list publications by PubMed ID. Use the ID to read the paper details.

**Type one of these:**

> What does publication 17177856 report?

> Read the abstract of the paper cited on strain DBS0350840.

**Behind the scenes:** `get_publication`.

To ask about papers without an ID, see [Read the Literature in Plain Language](#read-the-literature-in-plain-language).

### Check Stock Availability

Check availability before you order from the Dicty Stock Center website. You can check up to 25 IDs at the same time.

**Type one of these:**

> Check if DBS0350840, DBS0236783, and DBP0391806 are in stock.

> Is strain DBS0350840 available to order?

> Which strains in that list are in stock?

**Behind the scenes:** `check_availability`.

### Run a Multi-Step Research Workflow

Combine several questions in one instruction. Your assistant chains the tools automatically.

**Type one of these:**

> Find every stock for the gene pkaC. Check which strains are in stock. Give me a table with the ID, label, and stock center link.

> Compare DBS0350840 and DBS0349965 side by side: genotype, depositor, and availability.

> Check availability for DBS0350840, DBS0236783, and DBP0391806. Suggest in-stock alternatives for each unavailable stock.

> Find strains for triA, read the abstract of the primary publication, and summarize it.

For larger surveys, see [Do Deep Research](#do-deep-research).

## Read the Literature in Plain Language

`get_publication` reads one paper by its PubMed ID. `dcr-mcp` has no topic search for literature. The assistant finds the PubMed IDs on strain and plasmid records, and then reads each paper.

Thus, ask about papers through a gene, a strain, a plasmid, or a phenotype. The assistant follows this path:

1. It finds the stocks for your gene, phenotype, or topic.
2. It reads each strain or plasmid record. The record lists its publications. Each phenotype statement on a strain also shows the PubMed ID of the paper that reports it.
3. It reads each paper with `get_publication`.

**Type one of these:**

> What do the papers behind the regA strains say?

> Summarize the evidence for the aggregation defect in the regA null strain.

> Read the abstract of the primary paper for pkaC stocks.

> List the publications for every strain of the gene regA with journal and year, and link PubMed.

**What you get for each paper:**

| Field | Note |
| :--- | :--- |
| Title, authors, journal, publication date, volume, and pages | From the dictyBase publication record. |
| Abstract | The abstract only. `dcr-mcp` does not read the full text. |
| Links | The dictyBase publication page, PubMed, and the DOI (if the paper has a DOI). |

A paper that no strain or plasmid cites is not in the path above. To read it, give its PubMed ID directly.

## Do Deep Research

Deep research means a long investigation over many stocks and papers. The method depends on your client.

### Use ChatGPT Deep Research Mode

In deep research mode, ChatGPT uses only 2 `dcr-mcp` tools:

- `search` takes text and returns up to 20 strains and plasmids. Each result has an ID, a title, and a stock page URL.
- `fetch` reads one record for an ID that `search` returns. A strain document has every phenotype and every publication citation (authors, title, journal, year, PubMed and DOI links). A plasmid document has the summary record and up to 5 publications. The metadata of each document shows if the stock is in stock.

Deep research mode has these limits:

| Not available in deep research mode | What to do |
| :--- | :--- |
| Gene lookup with the gene product and synonyms | `search` finds stocks that mention the gene name. For gene details, use normal chat. |
| Phenotype statement search and complete lists for one phenotype term | `search` matches phenotype text, but it does not list all strains for a term. Use normal chat. |
| Availability check for a list of IDs | Each fetched record shows its stock status. For a list, use normal chat. |
| Publication abstracts | `fetch` gives citations and links, but no abstracts. Ask for abstracts in normal chat. |
| Plasmid DNA sequences | Use normal chat. |

**Type one of these in deep research mode:**

> Research Dicty Stock Center strains for cAMP signaling during aggregation. For each strain, report the genotype, the phenotypes, the stock status, and the cited papers with PubMed links.

> Compare the regA and pkaC stocks in the Dicty Stock Center. Group the strains by gene and list the phenotypes of each strain.

> Find Dicty Stock Center plasmids for GFP fusions to chemotaxis proteins. Give the stock page link and the cited papers for each plasmid.

### Run a Long Investigation in Any Client

In normal chat in Claude.ai, Claude Desktop, Claude Code, Cursor, Codex, and other MCP clients, your assistant can use all 12 tools. Thus it can find phenotype terms, read abstracts, and check availability for many stocks in one investigation.

**Type one of these:**

> Survey all strains with an aggregation phenotype. Group them by gene. Summarize the key paper for each gene, and mark which strains are in stock.

> Find every strain and plasmid for the cAMP signaling genes regA, pkaC, and carA-1. Read the primary paper for each gene. Give me a table with the gene, strain, main phenotype, paper title, year, and stock status.

> Show the phenotype terms on the regA null strain. For each term, list the other strains with the same term, and check which strains are in stock.

> I study chemotaxis. Find chemotaxis mutant strains, find plasmids for the same genes, and check availability for all of them. Recommend which stocks to order first.

For a long investigation, these instructions help:

- Ask for a table and for the stock page, PubMed, and DOI links. Then you can check each claim.
- Ask the assistant to list the IDs that it read. Then you can see what it skipped.
- Ask for "full detail" on strain records when the phenotype or publication counts are more than the summary shows.
- For a complete phenotype survey, ask for the exact phenotype term and all pages. `search_phenotypes` stops at 50 strains.

## Ready-Made Research Prompts

Some clients, such as Claude.ai, Claude Desktop, and code agents, show four built-in prompt templates. Open them from the `+` menu or the slash-command picker.

| Prompt name | Required argument | Purpose |
| :--- | :--- | :--- |
| `find_stocks_for_gene` | `gene` (for example `pkaC`) | Finds the strains and plasmids for a gene and recommends which to order first. |
| `compare_strains` | `ids` (for example `DBS0350840, DBS0236783`) | Compares strains in a side-by-side table. |
| `phenotype_survey` | `phenotype` (for example `aberrant chemotaxis`) | Finds the exact phenotype term and groups the strains that match by gene. |
| `order_checklist` | `ids` (comma-separated IDs) | Checks availability and suggests in-stock alternatives. |

## Tips for Better Answers

| Situation | Action |
| :--- | :--- |
| You do not know an ID | Start with a topic, a phenotype, or a gene name. See [Start Here](#start-here-from-a-broad-question-to-a-specific-stock). |
| You know a gene symbol or `DDB_G` ID | Name the gene. Your assistant calls `find_stocks_by_gene`. |
| The assistant cannot find a gene | Use the dictyBase gene name (for example `carA-1`, not `carA`). Ask your assistant to search the catalog for the name first. |
| Your search word has 2 letters | Ask for a full search (`search_stocks`) or a gene lookup (`find_stocks_by_gene`). Autocomplete needs 3 or more letters. |
| You have `DBS...` or `DBP...` IDs | Give the IDs. Use `check_availability` for a list of IDs. Use `get_strain` or `get_plasmid` for one record. |
| A phenotype phrase is approximate | Ask your assistant to suggest exact phenotype terms first. Then list the strains for the selected term. |
| You want papers on a topic | Ask about the papers behind the stocks for that topic. `dcr-mcp` has no topic search for literature. |
| You want clickable sources | Ask your assistant to include the stock page URL, the PubMed link, and the DOI link. |

## Connect Your AI Assistant

Point your client at the MCP endpoint `<SERVER_URL>/mcp`. For web clients, use your hosted HTTPS endpoint. For a local server, use a local address.

*Note: Menu paths for web clients reflect the Claude.ai and ChatGPT interfaces as of October 2026. Check [Anthropic's MCP connector guide](https://support.anthropic.com) and [OpenAI's MCP documentation](https://platform.openai.com/docs/mcp) if a menu label changes.*

### Claude.ai and Claude Desktop

1. Open **Settings → Connectors → Add custom connector**.
2. Set the name to `Dicty Stock Center` and the URL to `<SERVER_URL>/mcp`. Authentication is not necessary.
3. Enable the connector in a chat from the tools menu. The built-in prompts show in the **+** menu.

### ChatGPT

1. Open **Settings → Apps & Connectors → Advanced** and enable **Developer mode**.
2. Click **Create**. Set the MCP server URL to `<SERVER_URL>/mcp` and set authentication to **None**.
3. `dcr-mcp` includes the `search` and `fetch` pair that ChatGPT deep research needs.

### Claude Code

```bash
claude mcp add --transport http --scope user dcr-mcp <SERVER_URL>/mcp
```

Or add `.mcp.json` in a project root:

```json
{
  "mcpServers": {
    "dcr-mcp": {
      "type": "http",
      "url": "<SERVER_URL>/mcp"
    }
  }
}
```

### OpenAI Codex CLI

Add this to `~/.codex/config.toml`:

```toml
[mcp_servers.dcr-mcp]
url = "<SERVER_URL>/mcp"
```

Or run:

```bash
codex mcp add dcr-mcp --url <SERVER_URL>/mcp
```

### Cursor

Add this to `.cursor/mcp.json` or `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "dcr-mcp": {
      "url": "<SERVER_URL>/mcp"
    }
  }
}
```

### Windsurf

Add this to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "dcr-mcp": {
      "serverUrl": "<SERVER_URL>/mcp"
    }
  }
}
```

### VS Code with GitHub Copilot

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "dcr-mcp": {
      "type": "http",
      "url": "<SERVER_URL>/mcp"
    }
  }
}
```

### Any Other MCP Client

Use any client that supports remote MCP over Streamable HTTP:

```json
{
  "mcpServers": {
    "dcr-mcp": {
      "type": "http",
      "url": "<SERVER_URL>/mcp"
    }
  }
}
```

### Confirm the Connection

Restart the client after you edit its configuration file. Then ask your assistant:

> List the tools you have from dcr-mcp.

Your assistant lists the `dcr-mcp` tools. Confirm that `<SERVER_URL>/healthz` returns `{"status":"ok"}`.

## Install and Run the Server

Skip this section if you use a shared or public `dcr-mcp` server. Use it only to run or host the server yourself.

### Build from Source

Go 1.26 or later is necessary.

```bash
go build -o dcr-mcp .
./dcr-mcp start-server
```

The `serve` and `start` subcommands are aliases for `start-server`. Open `/healthz` to confirm that the server is healthy (`{"status":"ok"}`).

### Server Options

| Flag | Environment variable | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `--graphql-endpoint`, `--endpoint` | `GRAPHQL_ENDPOINT` | *(none)* | Upstream dictyBase GraphQL endpoint (necessary unless you set `--graphql-host`). |
| `--graphql-host` | `GRAPHQL_API_SERVICE_HOST`, `GRAPHQL_API_PORT_8080_TCP_ADDR` | *(none)* | Kubernetes GraphQL service host (dcr-mcp uses this option when you do not set `--graphql-endpoint`). |
| `--graphql-port` | `GRAPHQL_API_SERVICE_PORT`, `GRAPHQL_API_PORT_8080_TCP_PORT` | `8080` | Kubernetes GraphQL service port. |
| `--host` | `MCP_HOST` | `0.0.0.0` | Bind address for the HTTP server. |
| `--port` | `MCP_PORT` | `8080` | TCP port (`0`–`65535`). |
| `--stateless` | `MCP_STATELESS` | `true` | Stateless Streamable HTTP mode. Any replica can serve any request. |
| `--allowed-origins` | `ALLOWED_ORIGINS` | `*` | Allowed CORS origins for browser-based MCP clients. |
| `--rate-limit` | `MCP_RATE_LIMIT` | `120` | Maximum `/mcp` requests for each client IP each minute (`>= 1`). |
| `--linkout-base-url` | *(none)* | `https://dictybase.dev` | Public website for gene, strain, plasmid, and publication links. |
| `--openai-apps-challenge` | `OPENAI_APPS_CHALLENGE_TOKEN` | *(none)* | OpenAI Apps domain verification token. The server returns it as plain text at `/.well-known/openai-apps-challenge`. Empty disables the route. |

The public website uses `/gene/{id}`, `/stockcenter/strains/{id}`, `/stockcenter/plasmids/{id}`, and `/publication/{id}`.
The `--linkout-base-url` option changes these website links.
It does not change the GraphQL endpoint or HTTP bind address.
PubMed and DOI links remain external.

```bash
go run . start-server \
  --graphql-endpoint https://graphql.dictycr.dev/graphql \
  --linkout-base-url https://catalog.example.org
```

### Deploy for Web Clients

1. **Use public HTTPS for cloud chat clients.** Claude.ai and ChatGPT connect from their own cloud servers. They cannot reach a private machine. Put `dcr-mcp` behind a reverse proxy that ends TLS, an ingress, or a managed container platform. Expose `<SERVER_URL>/mcp` over HTTPS.
2. **Use the container image.** Build the distroless image with `docker build -f build/package/Dockerfile -t dcr-mcp .`. Run it with `docker run -p 8080:8080 dcr-mcp start-server`.
3. **Scale horizontally.** Keep `--stateless` set to `true`. Then any replica can handle any request without sticky sessions.
4. **Limit the request rate.** `--rate-limit` sets the maximum number of `/mcp` requests for each client IP each minute. The default is 120. `/healthz` is exempt. The middleware reads `X-Forwarded-For` from trusted private and loopback proxy hops. It uses the peer address when the client connects directly.
5. **Set CORS only for browsers.** Only browser-based MCP clients need CORS. Server-to-server connectors, such as Claude.ai, ChatGPT, and developer CLIs, ignore CORS headers. Set `--allowed-origins` to known web origins when necessary.
6. **Use the in-memory cache.** The server caches single-record `get_strain` and `get_plasmid` lookups for 10 minutes (up to 1,024 entries each) for each replica. The server does not cache failed lookups.
7. **Read the structured logs.** The server writes JSON log lines to `stderr` with `method`, `tool`, `duration_ms`, `tool_error`, and `error`. The server does not log tool arguments or results.

## CI

GitHub Actions runs the unit tests on each push to `develop`. It runs lint and test coverage on pull requests. Dependabot opens dependency upgrade pull requests, and Kodiak automatically merges the minor and patch upgrades.

### ChatGPT Plugin Releases

Push a semantic version tag such as `v0.1.4` on a commit that has the plugin
workflow. GitHub Actions packages the files in `plugin/`, sets the manifest
version to `0.1.4`, and attaches `dicty-community-resource-v0.1.4.zip` to
that tag's GitHub release. It creates the GitHub release if the release does not exist. Tags
with prerelease versions create prereleases.

To build the same ZIP locally when you do not push a tag or start a deployment:

```bash
python3 plugin/build_zip.py v0.1.4 dist
```

To publish the ZIP in the public ChatGPT directory, submit the GitHub release
asset separately through the [OpenAI Platform Plugins dashboard](https://platform.openai.com/plugins).
