# Troubleshooting

| What you see | What to check |
| --- | --- |
| The example cannot connect | Check DNS and outbound HTTPS to `census.daybreakgames.com`. Confirm that the selected runtime has working certificate validation. |
| Census reports a missing or invalid service ID | Pass the value without `s:`. The client adds the prefix as part of the URL. |
| Requests work once and then start failing | Reduce request rate. Daybreak's shared `example` ID is limited to 10 requests per minute per IP. For application traffic, use a registered ID and honor upstream limits. |
| HTTP succeeds but there is no result list | Check the JSON for `error` or `errorMessage`. Check that the query matches the collection's required fields and that your namespace is correct. |
| The returned list is empty | Confirm the filters against current upstream data. The collection may suppress private records or have no matching data. |
| A count returns a negative value | Treat the count as unavailable. Some collections do not offer a usable count. |
| Results change after changing namespace | Discover collections again. Product and platform inventories and data can differ. |

## Reporting a problem

Include the SDK, runtime version, namespace, collection, and the smallest query
that reproduces the problem. Share the status and a redacted response shape.
Remove your service ID and any personal data before posting. If the same
request fails when you send it directly to Census, consult the
[Daybreak developer documentation](https://census.daybreakgames.com/).
For client behavior, use the
[Blackclaw issue tracker](https://github.com/mozrin/blackclaw/issues).

by-dolly
