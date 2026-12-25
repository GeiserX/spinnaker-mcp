---
title: "Test spinnaker-mcp with Go race tests and MCP Inspector"
description: "Run race-enabled Go tests, verify tool behavior with MCP Inspector, and follow contribution and code of conduct guidelines for spinnaker-mcp."
---

# Development

## Testing

```sh
go test -v -race ./...
```

Tested with [Inspector](https://modelcontextprotocol.io/docs/tools/inspector). Before making a PR, make sure this MCP server behaves well via that tool.

## Contributing

Feel free to dive in! [Open an issue](https://github.com/GeiserX/spinnaker-mcp/issues/new) or submit PRs.

Spinnaker-MCP follows the [Contributor Covenant](http://contributor-covenant.org/version/2/1/) Code of Conduct.

## Maintainers

[@GeiserX](https://github.com/GeiserX).

## Credits

[Spinnaker](https://spinnaker.io/) -- open-source continuous delivery platform

[MCP-GO](https://github.com/mark3labs/mcp-go) -- Go MCP implementation

[GoReleaser](https://goreleaser.com/) -- painless multi-arch releases
