# Less obvious checks

Read only the rows for what the app uses. Each says what to look for in the code and what a good answer looks like.

| Uses | Look for | Good answer |
|---|---|---|
| JWTs | The token's own header choosing the algorithm; tokens decoded but not verified | Fixed list of algorithms; signature, issuer, audience and expiry all checked |
| Single sign-on with OAuth or OpenID | Accounts matched by email alone | Match on issuer and subject. Trust an email only if verified by a provider entitled to vouch for it |
| SAML | A signature checked on one part and data read from another; home-made parsing | A maintained, up-to-date library, reading only the signed part |
| Two-factor codes | The same code accepted twice; no limit on guesses | Each code works once; attempts limited by account |
| bcrypt | Input over 72 bytes. Many versions ignore the rest, so joining a long name to a password can hide the password | Hash the password alone, and refuse or handle long input on purpose |
| Row-level security with views or functions | Views and definer functions that run with their owner's rights | Views run as the caller (in PostgreSQL 15 and later, `security_invoker`); definer functions fix their `search_path` |
| GraphQL | Many aliases in one request getting round a per-request limit; deep nesting | Limits on cost, depth and aliases; permission checked per field or object |
| WebSockets | A connection accepted from any site using the visitor's cookies | Origin checked on connecting; permission checked on each message |
| A cache or CDN | Pages varying by a header that is not in the cache key, such as `X-Forwarded-Host`; private pages cached | Links built from a configured address; private answers marked `no-store` |
| A proxy in front | Client address read from a header anyone can send; proxy and server disagreeing about where a request ends | Header trusted only from the known proxy; both kept up to date; HTTP/2 to the server where possible |
| HTTP/2 | Servers without the fix for rapid stream resets | Current server version, or a host that handles it |
| Regular expressions on user text | Nested repeats such as `(a+)+` | A length limit first; a linear-time engine or simpler pattern |
| Merging objects from requests | `__proto__`, `constructor` or `prototype` as keys | Validate against a schema before merging |
| Comparing secrets or signatures | `===` on a token or signature | A constant-time comparison from the standard library |
| Encryption written by hand | CBC mode with errors that reveal bad padding | An authenticated mode such as AES-GCM through a well-known library, with a nonce never reused under the same key |
| Templates | User text used as the template itself | User text passed only as data |
| XML, or Office files (zipped XML) | External entities allowed; no limit on unpacked size | External entities off; limits on size and number of files |
| Names people can see | Look-alike letters or invisible characters copying another user or an admin | Normalise, restrict mixed scripts, and compare the normalised form |
