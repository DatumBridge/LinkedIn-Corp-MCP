## 2026-12-05

### Changed

- **FastMCP 3.2.0.** Runtime pin is `fastmcp>=3.2.0,<4`. That closes the Windows `fastmcp install` command injection and the OAuth proxy consent gap, and drops `diskcache` (pickle cache, no patched release). Rebuild the image.

## 2026-07-20

### Added

- New `linkedin-corp-mcp` MCP server for LinkedIn Company Page tools
- Tools: `list_my_organizations`, `get_organization`, `create_organization_post`, `create_organization_image_post`, `get_organization_post`, `delete_organization_post`, `get_me`
- Kubernetes manifests and deploy scripts for `mcp-tools` namespace
- ADR-0001 documenting split from personal `linkedin-mcp`
