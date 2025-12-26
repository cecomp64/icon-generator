---
name: icon-generator
description: Generate emojis and icons using the nano banana MCP server. Creates square images (500x500 by default) with solid white backgrounds and black outlines in PNG format.
allowed-tools: Write, Bash
---

# Icon Generator Command

This skill uses the nano banana MCP server to generate emoji and icon images with the following specifications:

## Default Image Specifications

- **Aspect Ratio**: Square (1:1)
- **Default Size**: 500x500 pixels (overridable)
- **Background**: Solid white (not transparent)
- **Style**: Single, outlined shape (NOT a boxed-in scene)
- **Outline**: Black outline around the emoji/icon
- **Edges**: Clean edges with no color gradients bleeding outside the outline (for easy background removal)
- **Shadow**: None
- **Format**: PNG

## Usage

When the user requests an icon or emoji generation:

1. **Check MCP Server Availability**: Verify the nano banana MCP server is available by looking for `mcp__nano-banana__*` tools.

2. **Prepare the Image Generation Prompt**: Include these specifications in your prompt to the image generation tool:
   - "square aspect ratio"
   - "500x500 pixels" (or custom size if specified by user)
   - "solid white background" (NOT transparent)
   - "single outlined shape" - NOT a boxed-in scene or multiple objects
   - "black outline around the emoji/icon"
   - "clean edges with no color gradients bleeding outside the outline" - important for easy background removal
   - "fill the entire canvas" - the icon should be large and take up the full space
   - "no shadow"
   - "clean, simple icon style"
   - The user's description of the emoji/icon

3. **Call the MCP Tool**: Use the appropriate nano banana MCP server tool (likely `mcp__nano-banana__generate-image` or similar) with:
   - The enhanced prompt including all specifications
   - Size parameters (width: 500, height: 500, or as overridden)
   - Format: PNG

4. **Handle the Response**: The MCP server will likely return:
   - A base64-encoded PNG image, OR
   - A URL to the generated image, OR
   - Binary image data

5. **Save the Image**:
   - Create the `output` directory at the project root if it doesn't exist
   - If base64-encoded: Decode and save as PNG file in `output/`
   - If URL: Download and save as PNG file in `output/`
   - If binary: Save directly as PNG file in `output/`
   - Use a meaningful filename based on the user's description (e.g., `output/rocket-emoji.png`)

6. **Confirm Success**: Report to the user:
   - The saved file path
   - The dimensions used
   - A brief description of the generated icon

## Command Syntax Examples

Users can invoke this skill with:
- `/icon-generator a smiling cat`
- `/icon-generator --size 1024x1024 a rocket ship`
- `/icon-generator coffee cup emoji`

## Size Override Format

If the user specifies `--size WIDTHxHEIGHT`, parse and use those dimensions instead of the 500x500 default. For example:
- `--size 256x256` → 256x256 pixels
- `--size 1024x1024` → 1024x1024 pixels

Always maintain square aspect ratio unless explicitly told otherwise.

## Error Handling

- If the nano banana MCP server is not available, inform the user and provide instructions for setting it up
- If image generation fails, report the error clearly
- If the response format is unexpected, attempt to handle it gracefully and inform the user

## Base64 Decoding (if needed)

If the response contains base64-encoded image data, use this approach to decode and save:

```bash
# The base64 string will be in a variable or response
echo "<base64-string>" | base64 --decode > output-filename.png
```

Or use a Node.js/Python script if more complex processing is needed.

## Examples

### Example 1: Simple Icon Generation
```
User: /icon-generator a lightning bolt
Assistant:
- Checks for nano banana MCP server
- Creates output directory if needed
- Generates prompt: "lightning bolt icon, square aspect ratio, 500x500 pixels, solid white background, single outlined shape, black outline, clean edges with no color gradients bleeding outside the outline, fill the entire canvas, no shadow, clean simple icon style"
- Calls MCP tool with size 500x500, format PNG
- Decodes response and saves to output/lightning-bolt.png
- Reports: "Generated lightning bolt icon saved to output/lightning-bolt.png (500x500 pixels)"
```

### Example 2: Custom Size
```
User: /icon-generator --size 1024x1024 a smiling sun
Assistant:
- Parses size override: 1024x1024
- Creates output directory if needed
- Generates prompt: "smiling sun icon, square aspect ratio, 1024x1024 pixels, solid white background, single outlined shape, black outline, clean edges with no color gradients bleeding outside the outline, fill the entire canvas, no shadow, clean simple icon style"
- Calls MCP tool with size 1024x1024, format PNG
- Saves to output/smiling-sun.png
- Reports: "Generated smiling sun icon saved to output/smiling-sun.png (1024x1024 pixels)"
```

## Notes

- The nano banana MCP server must be configured in `.mcp.json`
- Appropriate permissions must be set in `.claude/settings.local.json`
- Generated images are saved to the `output/` directory at the project root
- The `output/` directory will be created automatically if it doesn't exist
- All icons are optimized for use as app icons, emojis, or web graphics
