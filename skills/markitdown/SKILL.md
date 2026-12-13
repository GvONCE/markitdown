---
name: markitdown
description: Convert documents (PDF, Word, PowerPoint, Excel, HTML, CSV, JSON, XML, EPUB, ZIP, images, audio) to Markdown using Microsoft MarkItDown. Use when the user wants to read, summarize or extract text from a document, or asks to convert a file to Markdown.
---

# MarkItDown

1. Check it is installed: `markitdown --help`. If it isn't, run
   `pip install 'markitdown[all]'` (add `--break-system-packages` if pip refuses).
2. Convert the file: `markitdown "<input-file>" -o "<name>.md"`
3. Read the Markdown file and do what the user asked (summary, notes, Q&A).
   For very long output, read it in parts.
4. Tell the user where the Markdown file was saved.
