# Display temporary HTML in a Web Board

Render visual explanations, diagrams, or comparisons as a temporary HTML file and open it in a Den Web Board.

## Procedure

1. Generate a single self-contained temporary HTML file at `/tmp/<unique>.html` and HTML-escape any embedded text.
2. Render Mermaid diagrams inside the HTML (load Mermaid from an available CDN or local asset with a pinned version) instead of leaving them only as raw code blocks. Keep the Mermaid source readable as a fallback if rendering fails.
3. Open the file with `den board web new file:///tmp/<unique>.html --json`.
4. Leave the Board open and do not immediately delete the temporary HTML file. Report the Board ID.
