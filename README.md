
# GMPlus Google Maps Scraper MCP

A hosted Google Maps Scraper MCP server that enables AI agents to search local businesses and retrieve structured business data through the Model Context Protocol (MCP).

GMPlus connects Google Maps business research with Claude Code, Cursor, Codex, VS Code, and other compatible MCP clients.

- Official Website: https://gmplus.io/
- MCP Documentation: https://gmplus.io/google-maps-scraper-mcp
- MCP Endpoint: https://gmplus.io/mcp
- Official MCP Registry: [GMPlus MCP Registry Listing](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.gmplus/google-maps-scraper-mcp)

## Features

- Remote MCP server with no local scraper installation.
- Business discovery by keyword, category, and location.
- Structured business and contact information.
- Search-and-fetch workflow for AI agents.
- Free daily usage for testing business searches.
- Support for multiple MCP-compatible clients.

## Server Information

| Property | Value |
| --- | --- |
| Server Name | io.gmplus/google-maps-scraper-mcp |
| Server Type | Hosted Remote MCP |
| Transport | Streamable HTTP |
| Endpoint | https://gmplus.io/mcp |
| Authentication | Bearer API Key |
| Data Source | Google Maps |
| Provider | GMPlus |

## Available Business Data

Depending on listing availability, GMPlus MCP can return:

| Category | Supported Data |
| --- | --- |
| Business | Name, category, Google Maps URL |
| Contact | Phone, available email, website, public social links |
| Location | Address, opening hours |
| Reputation | Rating, review count |
| Identifiers | Google Place ID, CID |
| Media | Featured image, photo count |

Individual Google Maps review content is not currently included in MCP responses.

## Getting Started

1. Create a GMPlus account at https://gmplus.io/.
2. Obtain your GMPlus API key.
3. Add the remote MCP server to your preferred AI client.
4. Ask your AI agent to search for businesses.
5. Retrieve and work with the returned records.

## MCP Client Configuration

Replace `YOUR_API_KEY` with your own GMPlus API key.

### Claude Code

```bash
claude mcp add --transport http gmplus-gmaps https://gmplus.io/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

### Cursor

Add the following configuration to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "gmplus-gmaps": {
      "url": "https://gmplus.io/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### Codex

Add the following configuration to `~/.codex/config.toml`:

```toml
[mcp_servers.gmplus-gmaps]
type = "http"
url = "https://gmplus.io/mcp"

[mcp_servers.gmplus-gmaps.http_headers]
Authorization = "Bearer YOUR_API_KEY"
```

### VS Code

Add the following configuration to `.vscode/mcp.json`:

```json
{
  "servers": {
    "gmplus-gmaps": {
      "type": "http",
      "url": "https://gmplus.io/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

Never commit your actual API key to a public repository.

## MCP Tools and Workflow

GMPlus provides two MCP tools for searching Google Maps businesses and retrieving task results.

### Available MCP Tools

| Tool | Description |
| --- | --- |
| `gmplus-google-maps-scraper` | Search Google Maps using keyword and location combinations. |
| `gmplus-google-scraper-detail` | Check a search task and retrieve its status and result information. |

For the complete tool definitions, including supported parameters, required fields, and validation rules, see [tools.json](./tools.json).

### Search Parameters

The search tool supports:

- `search` — Required list of keyword/location searches.
- `limit_per_query` — Maximum results per keyword/location pair.
- `count` — Optional total number of results.
- `language` — Search language.
- `device` — Device type.
- `export_email` — Enable email collection.
- `only_email` — Request email-only results.
- `only_website` — Filter by website availability.
- `review_rate` — Rating filter.
- `task_name` — Optional task name.

Each search entry requires a keyword and one location method: `location_names`, `location_codes`, or `location_coordinates`.

Refer to the tool schema for limits and parameter combinations.

### Example: Search Coffee Shops in Seattle

This example searches for five coffee shops in Seattle, Washington.

```json
{
  "search": [
    {
      "keyword": "Coffee shop",
      "location_names": [
        "Seattle,Washington,United States"
      ]
    }
  ],
  "limit_per_query": 5
}
```

See the complete [Search request and response](./examples/search-example.json).

### Retrieve Search Results

Use `gmplus-google-scraper-detail` with the task ID returned by the search tool.

The response includes task status, processing information, and a result file URL when available.

The business records are stored in the JSON result file. Clients can retrieve that file and process the records for the user's requested analysis.

See the [Fetch request and response](./examples/fetch-example.json).

### Example Business Data

The sample dataset contains five coffee shop records from a Seattle search.

Fields include business names, addresses, categories, websites, phone numbers, ratings, review counts, Google Maps identifiers, and location details.

View the [sample business results](./examples/results-example.json).

Some fields may be unavailable for individual businesses. Results reflect the data returned at the time of collection.

### Workflow

1. The user requests business information.
2. The AI client calls `gmplus-google-maps-scraper`.
3. GMPlus returns the search task status and task ID.
4. The client calls `gmplus-google-scraper-detail` as needed.
5. Once completed, the client retrieves the JSON result file.
6. The AI client processes and presents the business records.

Example files use redacted task identifiers and are intended for documentation rather than direct replay.

## Example Prompts

### B2B Lead Research

```text
Find 30 commercial cleaning companies in Dallas, Texas.

Return their business names, websites, phone numbers,
ratings, and available email addresses.

Flag records with missing contact information.
```

### Local Market Research

```text
Search for independent coffee shops in Portland, Oregon.

Group the returned businesses by neighborhood and compare
their ratings and review counts.
```

### Competitor Research

```text
Find digital marketing agencies in Austin, Texas.

Compare their websites, ratings, review counts,
and available business information.
```

### Business Data Filtering

```text
Find dental clinics in San Diego, California.

Keep businesses with a rating of at least 4.3
and 100 or more reviews.

Organize the qualifying records into a table.
```

### Website Opportunity Research

```text
Find plumbing companies in Tampa, Florida.

Identify listings without a website in the returned data.
Include their business names, phone numbers, and ratings.

Flag missing websites for manual verification.
```

These prompts are illustrative examples. Actual results depend on the search parameters, available records, and account usage limits.

## Google Maps Scraper MCP vs Web Scraper

| Capability | Web Extractor | GMPlus MCP |
| --- | --- | --- |
| Search Input | Web interface | Natural-language prompts |
| Execution | User initiated | AI agent initiated |
| Results | Web dashboard and exports | Structured MCP responses |
| Primary Use | Direct data extraction | AI-assisted business research |

For direct business data extraction, visit the [GMPlus Google Maps Extractor](https://gmplus.io/).

## Limitations and Responsible Use

- Business information may change over time.
- Contact information may be incomplete or unavailable.
- Search results may not represent every business in a market.
- Individual review text is not currently supported.
- Important business and contact information should be independently verified.
- Users are responsible for complying with applicable privacy, data protection, and outreach requirements.

## Frequently Asked Questions

### Do I need a Google Maps API key?

No. GMPlus MCP uses a GMPlus API key for authentication.

### Do I need to install a local MCP server?

No. GMPlus provides a hosted remote MCP endpoint.

### Can I use GMPlus MCP for lead generation?

Yes. It can help discover businesses and retrieve available business information for lead research and qualification.

### Is GMPlus MCP free to try?

GMPlus provides free daily usage. Check your account for current usage limits.

### Does this repository contain the MCP server source code?

No. This repository provides documentation, client configuration examples, and usage guidance for the GMPlus hosted MCP service.

## Resources

- [Google Maps Scraper MCP](https://gmplus.io/google-maps-scraper-mcp)
- [Google Maps Extractor](https://gmplus.io/)
- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.gmplus/google-maps-scraper-mcp)
- [Model Context Protocol](https://modelcontextprotocol.io/)

## About GMPlus

GMPlus is a business data extraction platform focused on Google Maps and local business research.

Its tools support business discovery, data extraction, contact research, and structured data workflows for businesses and AI agents.

Official website: https://gmplus.io/
