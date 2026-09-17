# PageLyft MCP images

`pagelyft-mcp.mmd` is the editable Mermaid source for
`src/images/pagelyft-mcp-architecture.png`. Render it from the repository root:

```sh
pnpm dlx @mermaid-js/mermaid-cli@11.17.0 \
  -i docs/diagrams/pagelyft-mcp.mmd \
  -o src/images/pagelyft-mcp-architecture.png \
  -b '#f5f5ef' -w 1200 -s 2
```

If Chromium is not available to the CLI, supply `-p /path/to/puppeteer.json`
with an `executablePath` pointing to a local Chrome installation.

`src/images/pagelyft-mcp-railway.jpg` is a cropped screenshot of the actual
Railway production service, captured September 17, 2026. It shows the service
name, active deployment, and recent deployment history. No variables or
credentials are shown.

Both images appear in the project and companion article. The existing
`pagelyft-seo-agent` project slug is retained to preserve links and the
homepage's project reference; the displayed project name is PageLyft MCP.
