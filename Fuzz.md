# Fuzz

The **Fuzz** tab sends parameterized HTTP requests using wordlists. You mark the parts of a raw request you want to vary, point it at one or more wordlists, pick an attack mode, and launch a campaign. Results stream back into the UI in real time.

## Defining positions

Write or paste a raw HTTP request into the editor and mark each insertion point with a `FUZZ` keyword:

- Use a single `FUZZ` for one position.
- Use `FUZZ1`, `FUZZ2`, `FUZZ3`, and so on for multiple positions.

Numbered positions are substituted longest-label first so that `FUZZ10` never collides with `FUZZ1`.

## Attack modes

Single-position campaigns just iterate the wordlist. Multi-position campaigns offer three modes:

| Mode | Behavior |
|------|----------|
| **Spray** | The same payload is substituted into every position on each request. One wordlist, N positions. |
| **Split** | Parallel iteration. Row N of each wordlist fills its corresponding position. Requires one wordlist per position, same length. |
| **Yolo** | Cartesian product of every wordlist. Capped at 10 million requests. |

## Configuration

- **Threads**: 1 to 100 concurrent workers.
- **Rate limit**: optional requests-per-second cap.
- **Content-Length**: recalculated automatically after substitution; toggleable if you want the original value preserved.
- **Follow redirects**: optionally follow HTTP redirects.

## Matchers and filters

Results can be whittled down two ways:

- **Matchers** whitelist results to display.
- **Filters** blacklist results to hide.

Both support criteria on status code, response size, word count, line count, and response body regex. You can combine multiple criteria.

## Wordlists

Upload a wordlist file from the UI or paste lines directly into the text area. For Split and Yolo modes, assign a separate wordlist to each numbered position.

## Results

As the campaign runs, results stream in over WebSocket. Each row shows the payload, status, size, word count, line count, and duration. Click any row to inspect the full request and response. Response bodies are only fetched on demand to keep memory under control across large campaigns.

A campaign can be stopped mid-flight. Completed campaigns remain in the campaign list so you can return to them later. The most recent 50 campaigns are retained; older completed campaigns are evicted automatically.
