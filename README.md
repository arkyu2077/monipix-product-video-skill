# Monipix Product Video (`monipix-product-video`)

Turn one product image into a polished short product video with Monipix.

Powered by **Monipix** Remote MCP (`https://product-video.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works out of the box across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/arkyu2077/monipix-product-video-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/arkyu2077/monipix-product-video-skill
```

### Direct Remote MCP (Any MCP Client)
```json
{
  "mcpServers": {
    "monipix-product-video": {
      "url": "https://product-video.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Turn this product image into a polished 5-second studio video`
- `Make a vertical social product video from this image`
- `Create a luxury hero-reveal video for this product`

## Links
- Product page: https://monipix.com/
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
