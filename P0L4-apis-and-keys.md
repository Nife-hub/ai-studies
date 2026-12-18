# Notes: P0L4 (Phase 0, Lesson 4): APIs & Keys

Date: 2026-12-16

**Goal:** know how LLM APIs work, how to keep API keys safe, and compare raw HTTP calls vs using an SDK.

### How every AI API works
Your code sends an **HTTP Request** to a server, and the server sends back an **HTTP Response** (JSON — looks like a Python dictionary).

Every API call has 4 parts:
1. **Endpoint (URL):** web address to send the request to (e.g. `https://api.anthropic.com/v1/messages`).
2. **API Key:** secret string that proves who you are and links billing to your account.
3. **Request Body:** what you want (model name, prompt/messages, `max_tokens`).
4. **Response Body:** what you get back (the AI's reply + metadata like token counts).

### Storing API keys safely
- **Never** hardcode an API key in your code — if pushed to a public GitHub repo, bots scrape it within seconds and rack up bills on your account.
- Use an **environment variable** in the terminal:
  ```bash
  export ANTHROPIC_API_KEY="sk-ant-..."
  ```
- Or put it in a `.env` file and add `.env` to `.gitignore` so Git never tracks or pushes it.

### Reading environment variables in Python
- `os.environ["ANTHROPIC_API_KEY"]` — crashes with a `KeyError` if missing (good: you want it to fail fast if there is no key).
- `os.environ.get("LLM_MODEL", "claude-sonnet-5")` — does not crash if missing; falls back to the default value.

### Reading nested JSON responses (dictionaries vs lists)
- `{ ... }` = **dictionary** (look up by key name, e.g. `result["usage"]`).
- `[ ... ]` = **list** (look up by position starting at `0`, e.g. `[0]` is the first item).
- Example response:
  ```python
  result = {
      "content": [{"type": "text", "text": "A neural network is..."}],
      "usage": {"input_tokens": 17, "output_tokens": 14}
  }
  ```
- `result["content"][0]["text"]` → grabs the `"content"` list, takes item `0`, then grabs `"text"`.
- `result["usage"]["output_tokens"]` → grabs `"usage"` dict, then `"output_tokens"` (`14`).

### Raw HTTP vs SDK
- **Raw HTTP (`urllib.request`):** you manually set the `url`, `headers` (`Content-Type`, `x-api-key`, `anthropic-version`), JSON-encode the `body` to bytes, send a `POST` request, and `json.loads()` the response.
- **SDK (`anthropic.Anthropic()`):** shorter, cleaner production library that wraps the raw HTTP call and returns an object (`response.content[0].text`).

### Common API errors & key terms
- **401 Unauthorized:** API key is missing, expired, or wrong.
- **429 Too Many Requests (Rate Limit):** too many requests too fast — wait and retry.
- **Token:** billing unit (input and output tokens are counted separately).
- **Streaming:** receiving the response word by word in real time instead of waiting for the full reply.

### What the SDK handles automatically (vs raw HTTP)
- Endpoint URL (`https://api.anthropic.com/v1/messages`)
- Converting the request body to JSON bytes (`json.dumps(...).encode()`)
- Reading `ANTHROPIC_API_KEY` from environment variables and setting required headers (`x-api-key`, `anthropic-version`, `Content-Type`)
- Sending the HTTP `POST` request and parsing the JSON response into a Python object (`response.content[0].text`)

### What `response.content[0].text` means (peeling it open)
- `response` → the full package returned by the API (reply + token counts, model name, etc.).
- `response.content` → a **list** of reply blocks (an AI can return multiple blocks, e.g., text + tool call).
- `response.content[0]` → the **first block** in that list, which is an object like `TextBlock(type='text', text='A neural network is...')`.
- `.text` → **dot notation** to pull out just the plain string inside the `text` field, stripping away the `TextBlock(...)` wrapper.
- Same lookup as raw HTTP, just different syntax:
  - Raw HTTP (dictionary): `result["content"][0]["text"]`
  - SDK (object): `response.content[0].text`

### Status: Completed (2026-12-18) — Quiz: 3/3
