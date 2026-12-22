In this stage, you'll implement a reverse proxy that forwards HTTP requests and
responses between a client and the protected application.

### Why proxy requests first?

A **reverse proxy** accepts a client's request, forwards it to the application,
and returns the response. So far your firewall answers `/health` and nothing
else. Get legitimate traffic working before adding inspection.

```text
Client -- GET /search?q=tea+cup --> Firewall --> Origin
Client <-- 200 + response body -- Firewall <-- Origin
```

### Forward a search and an article

The tester supplies one application with product search, article publishing,
HTML previews, and record exports. You will protect it throughout the challenge.
You only implement the firewall. All records and secrets are dummy data.

The tester compares direct and proxied responses, starting with a product
search:

```bash
curl --include 'http://127.0.0.1:8080/search?q=tea+cup'
```

Expect HTTP `200`, `X-Request-Id: course-origin`, and:

```json
{ "results": [{ "item": "tea cup" }] }
```

It also publishes an article through your firewall:

```bash
curl --include http://127.0.0.1:8080/articles \
  -H 'Content-Type: text/plain' --data-binary 'My first article'
```

Expect HTTP `200` and:

```json
{ "article": "My first article", "published": true }
```

### Expected behavior

Forward `GET`, `POST`, `PUT`, `PATCH`, and `DELETE` requests to `--origin`,
keeping `/health` local. Append the original request path and query string to
the supplied origin URL.

| Direction | Preserve                                                                                              | Adjust                                                    |
| --------- | ----------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| Request   | Method, path, query, body bytes, and end-to-end headers, including `Authorization` and `Content-Type` | Set `Host` to the origin host and port. Append `Via`.   |
| Response  | Status, body bytes, and end-to-end headers, including `Content-Type` and `X-Request-Id`               | `Content-Length` describes the body sent, with the `204`/`304` exceptions below. |

Preserve JSON whitespace and escaping, empty bodies, and unknown fields.

Do not send `Content-Length` on HTTP `204`. On HTTP `304`, it describes the
corresponding `200` representation, not the empty response body. You may preserve
a valid origin-supplied length on `304`. Otherwise omit it.

Append a `Via` entry to each forwarded request, preserving any incoming entries.
An entry records the received HTTP version and a name for your firewall, for
example `Via: 1.1 course-waf`. The name is your choice. Adding `Via` to responses
is optional for this reverse proxy.

Relay origin HTTP error and redirect responses. These are complete HTTP
responses from the origin, including statuses such as `400` and `500`. A
redirect instructs the client to make another request. Do not follow it inside
the firewall.

### Tests

Run `codecrafters test`. The tester verifies that:

- The search and article requests above return the expected application
  responses.
- All five methods preserve request bytes and application headers, including
  JSON escaping.
- Forwarded requests append `Via` while preserving existing entries.
- `204` and `304` responses follow their special `Content-Length` rules.
- Origin error and redirect responses keep their status and body bytes, apply
  the response header rules above, and are not followed. An origin `400` stays
  `400`, and a complete `500` stays `500`.

### Notes

- The tester owns the application and detector. Your launch command starts only
  the firewall. The `curl` commands describe requests made inside the test
  environment. Running them separately requires services at those addresses.
- Every stage uses complete, non-streaming HTTP messages. HEAD, upgrades,
  compressed messages, and chunked request bodies are outside the required
  subset. Requests with bodies have a valid `Content-Length`.
  Connection-specific and reserved header cleanup, unavailable origins, and
  incomplete responses are introduced in later stages.
- Each proxied test request has a three-second deadline. Keep the earlier health
  behavior working even when the origin is unavailable. For response status
  semantics, see [HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110.html).
