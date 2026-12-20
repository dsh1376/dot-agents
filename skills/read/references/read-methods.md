# Read Methods Reference

Script paths below are relative to the Read skill directory. The Python helpers declare their dependencies inline, so `uv run --script` installs them on first use.

## Built-in Fetcher

```bash
scripts/fetch.sh "{url}"
```

The script owns extraction order and content checks: request the source site and extract locally first. On failure, inspect its structured stderr. Only when the user has opted into third-party extraction for a public URL, run:

```bash
scripts/fetch.sh --use-proxy "{url}"
```

Do not send authenticated, internal, or otherwise sensitive URLs to third-party extraction services or reader plugins. An installed plugin is an optional reader under the same privacy boundary, not automatic permission to disclose a URL. If a reader returns JSON, extract its Markdown-bearing field before answering or saving.

## X/Twitter

`fetch.sh` usually gets only an `X` shell for an X post. Normalize the post URL to `https://x.com/<user>/status/<id>` first (drop `/photo/1`, `/video/1`, and query strings), then:

1. Get the author and post text from X's official oEmbed endpoint:

   ```bash
   curl -sS -L -G "https://publish.twitter.com/oembed" \
     --data-urlencode "url=$STATUS_URL" --data "omit_script=1"
   ```

   The JSON has `author_name` and the post text inside `html`. The endpoint returns an X error page instead of JSON when the URL contains `/photo/1`.

2. Get media URLs from the public fxtwitter mirror:

   ```bash
   curl -sS -L "https://api.fxtwitter.com/<user>/status/<id>"
   ```

   Photo URLs are in `tweet.media.photos[].url` (`?name=orig` gets the full size), and all media entries are in `tweet.media.all[]`. The response also has `tweet.author.name` and `tweet.created_at`.

3. Download the media to a session temp directory, then inspect it with the image tool:

   ```bash
   curl -sS -L "<media_url>" -o "<tmp>/tweet-media"
   ```

This is the user-approved fallback for public X/Twitter posts. `api.fxtwitter.com` is a third-party reader; use it only for public posts, never for protected accounts or sensitive content. The oEmbed endpoint is X's own.

## DeepSeek Search and Fetch

Needs `DEEPSEEK_API_KEY` from the DeepSeek platform, exported in the shell profile. Without it the script exits 2 and sends nothing.

```bash
uv run --script scripts/deepseek.py search "{query}" --count 10
uv run --script scripts/deepseek.py fetch "{url}"
```

- `search` prints numbered results with URL, site, date, `authority` (0-4, 3+ is highly authoritative) and `score` (0-3, 1.5+ is a strong match), plus a 600-800 character summary. Summaries are DeepSeek's index-time snapshot, so read the page before quoting a fact from it.
- The query is 1-128 characters and supports operators such as `site:`, `lang:` and `after:`. `--content` adds page bodies; `--json` returns the raw response.
- Each successful request is billed; failed, empty and timed-out requests are not. Plan the query set before running a batch.

## GitHub URLs

GitHub file URLs (`github.com/user/repo/blob/...`) render heavy HTML. The proxy cascade often returns partial or nav-heavy content. Prefer:

```bash
# Raw file content (fastest)
curl -sL "https://raw.githubusercontent.com/{user}/{repo}/{branch}/{path}"

# Via gh CLI (works with private repos)
gh api repos/{user}/{repo}/contents/{path} --jq '.content' | base64 -d
```

Use the built-in fetcher only as a fallback for public GitHub pages that are not raw file views (e.g., issue threads, README renders). Keep private content on the authenticated `gh` path.

## PDF to Markdown

### Remote PDF URL

Download from the source site into a session temp directory and extract locally:

```bash
READ_PDF_DIR=$(mktemp -d)
curl -fL "{pdf_url}" -o "$READ_PDF_DIR/input.pdf"
pdftotext -layout "$READ_PDF_DIR/input.pdf" -
```

If local extraction fails, a third-party PDF reader may be used only for a public URL with user opt-in, under the same boundary as the built-in fetcher. Never treat failure as consent.

### Local PDF file

```bash
# Best quality (marker-pdf runs through uvx; the first run downloads models)
uvx --from marker-pdf marker_single /path/to/file.pdf --output_dir "${READ_OUTPUT_DIR:-$(mktemp -d)}"

# Fast, text-heavy PDFs (requires: brew install poppler)
pdftotext -layout /path/to/file.pdf - | sed 's/\f/\n---\n/g'

# Python fallback
uv run --with pypdf python -c "
import pypdf, sys
r = pypdf.PdfReader(sys.argv[1])
print('\n\n'.join(p.extract_text() for p in r.pages))
" /path/to/file.pdf
```

Use `marker` when layout matters (papers, tables). Use `pdftotext` for speed.

## Feishu / Lark Document

Requires Feishu app credentials:

```bash
export FEISHU_APP_ID=your_app_id
export FEISHU_APP_SECRET=your_app_secret
uv run --script scripts/fetch_feishu.py "{url}"
```

Supports: docx and wiki pages. Legacy `/docs/` pages are not supported by this script; convert them to docx first, or use a public-page fallback if the document is accessible without the API. App needs `docx:document:readonly` and `wiki:wiki:readonly` permissions.
Output: YAML frontmatter (title, document_id, url) + Markdown body.

Use `lark-cli` only as the user-login fallback when the API helper fails because app credentials are missing, or when the user explicitly prefers OAuth login over `FEISHU_APP_ID` / `FEISHU_APP_SECRET`:

```bash
bunx @larksuite/cli auth login   # one-time login
bunx @larksuite/cli docs +fetch --doc "{url}" --format json
```

`lark-cli docs +fetch` returns structured document JSON, not final Markdown. Extract and convert the useful content before answering; do not return raw JSON.

## WeChat Public Account

Use [Built-in Fetcher](#built-in-fetcher) first, including its opt-in boundary for third-party extraction.

If extraction fails, use the built-in Playwright script to read the source page in a local browser (requires ~300 MB one-time install):

```bash
uvx playwright install chromium   # one-time browser download
uv run --script scripts/fetch_weixin.py "{url}"
```
