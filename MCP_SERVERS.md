# Installed Codex MCP Servers

These MCP servers are installed in the active Codex user configuration for this environment (`$CODEX_HOME/config.toml`) and the normal user-level Codex path (`~/.codex/config.toml`). Restart Codex after changing MCP configuration so the running session reloads these servers.

## Shopify AI Toolkit

```toml
[mcp_servers.shopify-dev-mcp]
command = "npx"
args = ["-y", "@shopify/dev-mcp@latest"]
```

## Google Search Console

```toml
[mcp_servers.google-search-console-mcp]
command = "npx"
args = ["-y", "mcp-server-gsc@latest"]
```

Google Search Console requires a Google Cloud project with the Search Console API enabled and service account credentials that have access to the Search Console property.

## Google Merchant Center

```toml
[mcp_servers.google-merchant-mcp]
command = "pipx"
args = ["run", "gmc-mcp", "run"]
```

Google Merchant Center requires Merchant Center OAuth or service account setup before tools can access account data.

## Google Analytics

```toml
[mcp_servers.google-analytics-mcp]
command = "pipx"
args = ["run", "analytics-mcp"]
```

Google Analytics uses Google's official Analytics MCP server. It requires Google Analytics Admin API and Data API access plus Application Default Credentials with the `https://www.googleapis.com/auth/analytics.readonly` scope.

## Google Ads

```toml
[mcp_servers.google-ads-mcp]
command = "pipx"
args = ["run", "--spec", "git+https://github.com/googleads/google-ads-mcp.git", "google-ads-mcp"]
```

Google Ads uses Google's official Google Ads API MCP server. It requires Google Ads API access, a developer token, and Google credentials with the `https://www.googleapis.com/auth/adwords` scope.
