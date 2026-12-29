---
name: defuddle
description: Extract the main content from a web page as clean HTML or Markdown, with metadata (title, author, published date, description, domain, image, schema.org data). Use when a page needs to be read, saved, quoted, or fed to another tool without its nav bars, ads, sidebars, footers, and other clutter — e.g. cleaning an article for research, archiving, or summarising. CLI via npx (defuddle 0.19.7, MIT, by kepano); no API key needed. Works on a URL, a local HTML file, or HTML piped over stdin.
---

# Defuddle — Clean Web Pages to Markdown / HTML

Extracts the main content from web pages — removes comments, sidebars, headers, footers, ads, and other non-essential elements, leaving only the primary content. Created for the [Obsidian Web Clipper](https://github.com/obsidianmd/obsidian-clipper); a more forgiving alternative to Mozilla Readability (removes fewer uncertain elements, consistent footnotes/math/code blocks, uses mobile styles to guess clutter, extracts more metadata incl. schema.org). Source: https://github.com/kepano/defuddle (MIT, v0.19.7). Full README at `~/workspace/research/defuddle/README.md`.

## When to use

- Clean an article/page for reading, quoting, saving, or summarising (research, bounty recon, make.fun reference material).
- Feed clean Markdown into another tool/skill instead of raw HTML.
- Extract metadata (title, author, date, description, main image, schema.org) from a page.
- Do NOT use as a scraper for paywalled content, for bypassing access controls, or for bulk-harvesting a site against its terms/robots rules. Respect the site's terms; one page at a time for a legitimate reading/research purpose.

## Prerequisite

- **No API key. No install needed.** Requires Node.js + `npx` (verified: Node v24.22.1, npm 10.9.4 on this machine). The CLI is run via `npx` so nothing is installed globally:
  ```bash
  npx --yes defuddle@0.19.7 --help
  ```
- For library use in Node.js code: `npm install defuddle` (+ a DOM implementation: `npm install linkedom` or `npm install jsdom`); `package.json` must have `{ "type": "module" }` for `defuddle/node`. No global install, no `sudo`, no setup script.

## CLI usage (working dir: anywhere; output goes to stdout unless `-o` is given)

```bash
# Parse a URL
npx --yes defuddle@0.19.7 parse https://example.com/article

# Parse a local HTML file
npx --yes defuddle@0.19.7 parse page.html

# Parse HTML from stdin
cat page.html | npx --yes defuddle@0.19.7 parse
curl -L https://example.com/article | npx --yes defuddle@0.19.7 parse --markdown

# Output as Markdown (most common)
npx --yes defuddle@0.19.7 parse https://example.com/article --markdown

# Output as JSON with metadata + content
npx --yes defuddle@0.19.7 parse https://example.com/article --json

# Extract a single property (title, description, domain, author, published, ...)
npx --yes defuddle@0.19.7 parse https://example.com/article --property title

# Save to a file, with YAML frontmatter
npx --yes defuddle@0.19.7 parse https://example.com/article --markdown --frontmatter --output result.md

# Debug mode / custom User-Agent (helps when a site returns 403 to the default UA)
npx --yes defuddle@0.19.7 parse https://example.com/article --debug
npx --yes defuddle@0.19.7 parse https://example.com/article \
  --user-agent "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.0 Safari/605.1.15"
```

When no `<source>` argument is given, `parse` reads HTML from stdin (pass `-` explicitly to force stdin).

### CLI options

| Option | Alias | Description |
|---|---|---|
| `--output <file>` | `-o` | Write output to a file instead of stdout |
| `--markdown` | `-m` / `--md` | Convert content to Markdown |
| `--json` | `-j` | Output as JSON with metadata and content |
| `--frontmatter` | `-f` | Prepend YAML frontmatter (title, author, source, etc.) |
| `--property <name>` | `-p` | Extract a specific property (e.g. `title`, `description`, `domain`) |
| `--debug` | | Enable debug mode |
| `--lang <code>` | `-l` | Preferred language (BCP 47, e.g. `en`, `fr`, `ja`) |
| `--user-agent <string>` | `-u` | Custom User-Agent header for HTTP requests |

## Library usage (Node.js)

```javascript
import { parseHTML } from 'linkedom';
import { Defuddle } from 'defuddle/node';

const { document } = parseHTML(html);
const result = await Defuddle(document, 'https://example.com/article', { markdown: true });
console.log(result.content, result.title, result.author);
```

Or with JSDOM: `const dom = new JSDOM(html, { url: 'https://example.com/article' }); const result = await Defuddle(dom.window.document, 'https://example.com/article');`

Browser: `import Defuddle from 'defuddle'; const result = new Defuddle(document).parse();`

Bundles: core (`defuddle`, browser, no deps), full (`defuddle/full`, adds math MathML↔LaTeX via `mathml-to-latex`/`temml`), Node (`defuddle/node`, any DOM implementation, full capabilities).

## Input / output

- **Input:** a URL, a local `.html` file path, or HTML on stdin. Optional: `--markdown` / `--json` / `--property`.
- **Output fields:** `content` (cleaned HTML, or Markdown with `--markdown`), `title`, `author`, `description`, `domain`, `favicon`, `image`, `language` (BCP 47), `metaTags`, `parseTime` (ms), `published`, `site`, `schemaOrgData`, `wordCount`, `debug` (only with debug on). With `--json`, all fields are returned as one JSON object; with `--frontmatter`, title/author/source are prepended as YAML.

## Verification (done 2026-11-19)

- `npx --yes defuddle@0.19.7 --help` → exit 0, lists `parse` command. `--version` → `0.19.7`.
- Test parse of a local HTML file (article with nav header + footer junk) with `--markdown --json` → exit 0, returned `title: "Test Article"`, `author: "Yukka"`, `content: "## Hello World\n\nThis is the main content paragraph..."`, `wordCount: 12` — header/footer correctly stripped.

## Limitations

- **Work in progress** (upstream's own warning): extraction quality varies by site; JS-heavy / paywalled / bot-protected pages may return little or nothing — if output is empty or wrong, try `--user-agent` with a browser UA, or fetch the HTML first and pipe it in.
- Removes small images (icons, tracking pixels) by default; use the library options (`removeImages`, `removeSmallImages`, `contentSelector`, etc. — see README "Options") to tune.
- `useAsync: true` (default in library) may fetch from third-party APIs when no local content is available — set `useAsync: false` if the page must be processed strictly offline/locally.
- Output is only as good as the fetched HTML: it does not log in, solve CAPTCHAs, or render JS the way a browser does.
