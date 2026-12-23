# Developer Tools 13 MCP

Hosted Model Context Protocol server with 20 read-only tools for developer and data research. It returns JSON rows from AITopTools and Asana app directory cards, bioRxiv preprints, CISA Known Exploited Vulnerabilities, Common Crawl indexes, Crossref papers, openFDA recall enforcement records, France data.gouv.fr datasets, public GitLab projects, Apple iTunes catalog items, JSONPlaceholder test users, Kaggle dataset metadata, MLB schedule, standings and teams, podcast show and RSS episode data, TheMealDB recipes, Shodan InternetDB, Smithery MCP server listings, and USAspending federal awards.

- Server page and API keys: https://mcpize.com/mcp/developer-tools-13
- MCP endpoint: `https://developer-tools-13.mcpize.run/mcp` (Streamable HTTP)
- Authentication: `Authorization: Bearer YOUR_MCPIZE_API_KEY`
- Plans: Free 50 calls/month ($0), Pro $9/month for 502 calls, Business $29/month for 1,619 calls.
- Install guide for agents: [llms-install.md](llms-install.md)
- Cline MCP docs: https://docs.cline.bot/mcp/mcp-overview

The server runs its own Apify Actors at call time. It needs no AITopTools, Asana, bioRxiv, CISA, Common Crawl, Crossref, openFDA, data.gouv.fr, GitLab, Apple iTunes, JSONPlaceholder, Kaggle, MLB, TheMealDB, Shodan InternetDB, Smithery or USAspending login, cookie or API key. The server is unofficial and not affiliated with or endorsed by those sources.

## What is Developer Tools 13 MCP?

Developer Tools 13 MCP is a hosted remote MCP server with 20 read-only tools behind one MCPize key. Each tool returns at most 20 JSON rows with named fields. It connects to Cline in VS Code, Cursor, Windsurf and the Cline CLI over Streamable HTTP.

## Connect in Cline

Cline for VS Code, Cursor and Windsurf uses the same MCP settings and remote server flow.

Get a free MCPize key on https://mcpize.com/mcp/developer-tools-13 first. The Free plan includes 50 calls a month and needs no card. The endpoint requires this key on every request; a request without the Authorization header returns HTTP 401 `Bearer token required`.

### Option 1: Cline CLI

```bash
cline mcp add developer-tools-13 https://developer-tools-13.mcpize.run/mcp --transport http --header "Authorization: Bearer YOUR_MCPIZE_API_KEY" --yes
```

The CLI settings file is `~/.cline/data/settings/cline_mcp_settings.json` (override with `CLINE_MCP_SETTINGS_PATH`). Check the entry with `cline config mcp --json`.

### Option 2: Cline panel (VS Code, Cursor, Windsurf)

1. Open the Cline panel, click the MCP Servers icon, open Configure, then Remote Servers.
2. Server Name: `developer-tools-13`
3. Server URL: `https://developer-tools-13.mcpize.run/mcp`
4. Transport Type: `Streamable HTTP`
5. Click Add Server, then add the `Authorization: Bearer YOUR_MCPIZE_API_KEY` header in `cline_mcp_settings.json` if the form has no header field.

### Option 3: Cline settings JSON

Add this entry under `mcpServers` in `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "developer-tools-13": {
      "type": "streamableHttp",
      "url": "https://developer-tools-13.mcpize.run/mcp",
      "headers": {
        "Authorization": "Bearer ${env:MCPIZE_API_KEY}"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Set `MCPIZE_API_KEY` in the environment Cline runs in, or replace `${env:MCPIZE_API_KEY}` with your MCPize key. Cline expects `"type": "streamableHttp"` for a remote Streamable HTTP server. A generic `"type": "http"` value is not valid in `cline_mcp_settings.json`, and omitting `type` defaults to legacy SSE.

### Verify the connection

Ask Cline: "List the tools from developer-tools-13."

Cline should show 20 read-only tools. Then ask: "Run lookup_shodan_internetdb with ip_address 8.8.8.8."

The result should include one row with `ip_address` 8.8.8.8, `ports` [53, 443], `hostnames` including dns.google, `tags` ["pqc", "http3"] and `source` "Shodan InternetDB". Another quick check is: "Run list_common_crawl_indexes with limit 2." The first row is `id` CC-MAIN-2026-51, `name` "December 2026 Index", `from` 2026-12-01T07:48:56, `to` 2026-12-14T08:38:56 and `cdx_api` https://index.commoncrawl.org/CC-MAIN-2026-51-index. A third check is: "Run search_cisa_kev_vulnerabilities with query microsoft and limit 2." The first row is `cve_id` CVE-2024-3157, `vendor_project` "Google", `product` "Chromium", `date_added` 2026-12-16 and `due_date` 2026-12-30. If a call answers HTTP 401 `Invalid or expired API key`, replace the key with a fresh key from the server page.

## Tools

Directories and preprints:

- `list_aitoptools_ai_tools`: AITopTools directory, search or category cards from up to 5 URLs with source, kind, index, title, url, description, input_url and source_url. The `/top-100/` ranking page is a table and returns no rows.
- `list_asana_apps`: Asana app directory cards from up to 5 server-rendered URLs with title, url, description and provenance.
- `list_biorxiv_preprints`: bioRxiv preprints in a YYYY-MM-DD window with title, authors, corresponding_author, institution, doi, date, version, publication_type, license, category, jats_xml_url, abstract, source and scraped_at. The default window is 2025-01-01 to 2025-01-03 and there is no keyword field.
- `search_crossref_papers`: Crossref works by up to 5 keyword terms or up to 10 exact DOIs with doi, title, authors, author_count, journal, published_date, year, type, publisher, citations, reference_count, subjects, issn, volume, issue, pages, language, url and query. Optional from_year applies to keyword searches only.
- `search_france_datasets`: data.gouv.fr dataset resource rows with id, organization_id, resources_id, name, title, resources_title, url, description, created_at, type, score, views, source and scraped_at.

Security and civic data:

- `search_cisa_kev_vulnerabilities`: CISA Known Exploited Vulnerabilities with cve_id, vendor_project, product, vulnerability_name, date_added, short_description, required_action, due_date, known_ransomware_use, notes, source and search. The query is a case-insensitive substring match over those fields in CISA catalog order.
- `search_fda_recalls`: openFDA recall enforcement records with product_type, product_description, classification, status, recalling_firm, city, state, country, postal_code, reason_for_recall, recall_number, recall_initiation_date, report_date, termination_date, distribution_pattern, product_quantity, event_id, voluntary_mandated, initial_firm_notification, code_info, center_classification_date, more_code_info and intelligence_score. Filter by product type, up to 5 keywords, firm, up to 3 classes and date range; default window is the last year.
- `search_usaspending_awards`: USAspending federal awards or recipients with award_id, internal_id, generated_internal_id, recipient_name, award_amount, total_obligation, awarding_agency, funding_agency, description, award_type, award_type_code, start_date, end_date, period_of_performance_start, period_of_performance_end, recipient_state, recipient_city, recipient_country, place_of_performance_state, place_of_performance_city, recipient_uei, recipient_duns, naics_code, naics_description, psc_code, psc_description, opportunity_score, opportunity_label and insights. Filter by keywords, agency, recipient, state, date range, minimum amount, award type and sort order.
- `lookup_shodan_internetdb`: one public IPv4 address from Shodan InternetDB with ip_address, ports, hostnames, vulnerabilities, cpes, tags, source and scraped_at. Passive lookup, one row per call.
- `search_gitlab_projects`: public GitLab projects with project_id, name, path_with_namespace, description, web_url, default_branch, star_count, forks_count, open_issues_count, last_activity_at, topics, visibility, source and search.
- `list_common_crawl_indexes`: Common Crawl crawl indexes with id, name, from, to, cdx_api, timegate, source and scraped_at. Newest collections first; index metadata only.
- `list_smithery_mcp_servers`: Smithery MCP server directory cards from up to 5 server-rendered URLs with title, company, url, description, input_url, source_url and raw. Card text can run title and description together.

Catalog, media and sports:

- `search_itunes_catalog`: Apple iTunes catalog items with kind, track_name, artist_name, collection_name, track_price, collection_price, currency, primary_genre, release_date, country, track_time_millis, disc_count, track_count, description, content_advisory_rating, average_user_rating, user_rating_count, artwork_url, preview_url, track_view_url, artist_view_url, collection_view_url, track_id, collection_id, artist_id, search_query and scraped_at. Choose media (all, music, podcast, musicVideo, audiobook, shortFilm, tvShow, software, ebook, movie), country and optional entity.
- `search_podcasts`: iTunes podcasts by keyword or lookup by RSS feed URL or iTunes id with itunes_id, title, artist, description, artwork_url, feed_url, country, primary_genre, genres, track_count, release_date, itunes_url, content_advisory, episodes (title, description, duration, enclosure, guid, link, published, season, episode_number, episode_type, explicit), total_episodes and rss_data. Up to 20 podcasts, 10 feed URLs, 20 ids and 50 episodes per podcast (default 3).
- `search_kaggle_datasets`: Kaggle dataset metadata with dataset_ref, title, subtitle, creator_name, download_count, vote_count, total_bytes, usability_rating, url, source and search. Metadata rows only, not file downloads.
- `list_mlb_schedule`: MLB schedule date rows for the Actor's fixed 2026-08-01 date with date, totalgames, totalitems, totalevents, totalgamesinprogress, link, gamepk, season, daynight, gamedate, gameguid, gametype, gamenumber, source and scraped_at. The fixed date usually returns one date row with the first game's fields.
- `list_mlb_standings`: MLB standings home and away split records for one fitted team record with type, pct, wins, losses, source and scraped_at. No team name field; use `list_mlb_teams` for team names and ids.
- `list_mlb_teams`: MLB teams with id, sport_id, venue_id, league_id, division_id, springvenue_id, springleague_id, name, sport_name, venue_name, league_name, division_name, springleague_name, link, source and scraped_at. All 30 teams are returned in API order before the cap.
- `search_recipes`: TheMealDB recipes by name, ingredient, category, area or random with id, name, category, area, instructions, image, tags, youtube_url, source_url, ingredients (ingredient and measure pairs), ingredients_list, ingredients_count and extracted_at.
- `list_jsonplaceholder_users`: JSONPlaceholder test users with id, name, company_name, city, email, phone, website, username, bs, suite, street, zipcode, catchphrase, lat, source and scraped_at. The source returns ten fixed users.

## Limits

- Every call returns at most 20 rows. `list_aitoptools_ai_tools`, `list_asana_apps`, `list_smithery_mcp_servers` and `list_biorxiv_preprints` accept at most 5 URLs or a date window; `search_crossref_papers` accepts up to 5 search terms and 10 DOIs; `search_podcasts` accepts up to 10 feed URLs, 20 podcast ids and 50 episodes per podcast; `lookup_shodan_internetdb` accepts one IPv4 address and returns one row.
- `list_biorxiv_preprints` defaults to 2025-01-01 to 2025-01-03 and has no keyword field. Pass a recent start_date and end_date for current preprints.
- `list_mlb_schedule` reads the fixed date 2026-08-01 (sportId 1) and usually returns one date row. `list_mlb_standings` exports home and away splits for one fitted team record, typically two rows, with no team name column.
- `list_jsonplaceholder_users` returns at most ten users because JSONPlaceholder exposes ten fixed test users.
- `search_fda_recalls` defaults to the last year of initiation dates when date_from and date_to are omitted and orders results by its intelligence_score.
- `list_aitoptools_ai_tools`, `list_asana_apps` and `list_smithery_mcp_servers` read server-rendered HTML without JavaScript or pagination; the AITopTools `/top-100/` page returns no rows and Smithery card text can run title and description together.
- Each call runs the source Actor on our account at call time. Results are current snapshots and no history is kept between calls. Fields a source does not publish for a record can be null.
- Empty source results return an empty list. Upstream failures return a tool error with the Actor name and HTTP status.
- One tool call counts as one MCPize call against your plan, whatever row count up to the 20-row cap. Calls usually finish in 4 to 10 seconds, with slower browser or feed tools up to 40 seconds; set the Cline timeout to at least 180 seconds.
- Run time (180 seconds), memory (512 MB) and the upstream charge cap ($0.50) are fixed in the server code.

## Plans

| Plan | Quota and price |
|---|---|
| Free | 50 calls/month ($0) |
| Pro | 502 calls/month ($9/month, $0.0179/call) |
| Business | 1,619 calls/month ($29/month, $0.0179/call) |

Rate limits are 5 calls/minute on Free, 20/minute on Pro and 40/minute on Business. See https://mcpize.com/mcp/developer-tools-13 for the current plans and key.

## Example prompts

- "List the latest AI tools on AITopTools with their record URLs."
- "Find Asana app directory integrations for project management."
- "Show bioRxiv preprints from last week with titles, authors and DOIs."
- "Which CISA known exploited vulnerabilities affect Microsoft or Chromium right now?"
- "List the newest Common Crawl crawl indexes with their CDX API URLs."
- "Find Crossref papers on machine learning since 2023 with citation counts."
- "Check recent Class I FDA food or device recalls and rank by intelligence score."
- "Find France data.gouv.fr datasets about housing or transport with resource URLs."
- "Search public GitLab projects for LLM tools with stars, topics and last activity."
- "Search the iTunes catalog for apps, songs or podcasts in a country store with prices and ratings."
- "Compare Kaggle datasets about climate by downloads, votes and usability rating."
- "Show the MLB schedule, standings splits and team metadata from the MLB Stats API."
- "Search podcasts about technology and include recent episode titles, publish dates and audio URLs."
- "Find chicken or dessert recipes with structured ingredients, measures and instructions."
- "Look up open ports, hostnames and tags for 8.8.8.8."
- "List MCP servers from Smithery with titles, URLs and descriptions."
- "Search USAspending for software or cybersecurity federal contracts over $1M by agency or state."

## Security and data notes

- The server has 20 read-only tools, marked `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true` and `openWorldHint: true`, and performs no writes.
- The only credential Cline stores is your MCPize API key in the local MCP settings file. The endpoint sees that header over HTTPS; no credential is sent to the source sites.
- The tools read public pages and public first-party APIs and never ask for or use an AITopTools, Asana, bioRxiv, CISA, Common Crawl, Crossref, openFDA, data.gouv.fr, GitLab, Apple iTunes, JSONPlaceholder, Kaggle, MLB, TheMealDB, Shodan InternetDB, Smithery or USAspending password, cookie or developer key.
- The tools return public directory, research, vulnerability, recall, dataset, repository, catalog, sports, podcast, recipe, network listing and federal award metadata only. They do not change accounts, access private systems or give security or investment advice.
- Some rows carry the source dataset's license. Check the source terms before redistributing rows.
- MCPize privacy policy: https://mcpize.com/privacy. MCPize terms: https://mcpize.com/terms.
- This repository holds the client install docs and icon for the hosted server. There is no local binary or code download.

Independent server by benthepythondev. Not affiliated with or endorsed by AITopTools, Asana, bioRxiv, CISA, Common Crawl, Crossref, openFDA, data.gouv.fr, GitLab, Apple, JSONPlaceholder, Kaggle, MLB, TheMealDB, Shodan, Smithery or USAspending.
