# The checks

Contents: 1 Secrets, 2 Access, 3 Money and quantities, 4 Untrusted input, 5 Uploads, 6 Sign-in and sessions,
7 AI features, 8 Limits and running costs, 9 Settings and dependencies

## 1. Secrets
- No keys, passwords or connection strings in the code, in Git history, in logs or in example files.
- Nothing secret in what the browser receives. Build tools put variables with a public prefix (`NEXT_PUBLIC_`,
  `VITE_` and the like) into the page. Search the built output too.
- `.env` files are ignored by Git, and were never committed earlier.
- Keys have the least power they need, and test and live keys are separate.
- A scanner finds what reading misses. Use the one the project or its Git host already has. If there is none, scan once before a launch or
  before making a repository public, not on every change. [Betterleaks](https://github.com/betterleaks/betterleaks) (MIT) scans a
  folder or a Git history. GitHub offers [secret scanning](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning).
  Ask before installing anything, use version 2.0.3 or later from that address, and keep found secrets out of the chat and
  the report. A plain scan of a folder stays on the computer. The `--validate` (`-v`) and `--analyze` (`-a`) options can send
  each key found to its provider, and `revoke` cancels one: do not use them.

## 2. Access
The most common serious fault. ([OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html))
- **Every** route and action checks sign-in and permission on the server. Hiding a button is not a check.
- **Change the ID.** For each route that takes a record's ID, what stops one customer asking for another's? The
  query should include the owner, taken from the session and never from the request.
- **Extra fields.** Can a request set `role`, `ownerId`, `price` or `isPaid` because the whole body is saved? Allow
  named fields only. Look hardest at sign-up and profile updates.
- **Row-level security**, where used: on for every table with customer data, with policies for reading and for
  writing. Find out which database user the app connects as, since owners and service keys can bypass it.
- **Answers carry only what is needed.** Look for whole records sent to the browser with fields the page never shows.
- Admin pages, exports, file downloads and background jobs have the same checks as everything else.

## 3. Money and quantities
- Prices, totals, discounts and stock are worked out on the server from its own data.
- Quantities have limits: negative, zero, fractional, enormous.
- A payment counts only when the provider says so, by a webhook whose signature is verified. Reaching the "thank
  you" page proves nothing.
- Anything that can be used once (voucher, refund, invitation) still works once when twenty requests arrive together.
  Look for a database constraint or lock, not a check followed by a separate update.
- The same webhook delivered twice has one effect.

## 4. Untrusted input
- Database queries use parameters. No SQL built by joining strings, including column names and sort orders, which
  need an allowed list. ([OWASP](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html))
- Input is validated on the server for type, length, range and allowed values.
- Text from people is escaped when shown. Look for the escape hatches: `dangerouslySetInnerHTML`, `innerHTML`,
  `v-html`, raw template output, and links that accept `javascript:`.
- No user text in shell commands, file paths or templates. Prefer calling programs with a list of arguments.
- When the server fetches an address a person supplied, it can be pointed at internal services. Allow known hosts,
  refuse private addresses, and check again after redirects.
  ([OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html))
- Spreadsheet exports: a cell from a person that starts with `=`, `+`, `-` or `@` can run as a formula.

## 5. Uploads
([OWASP](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html))
- Size is limited on the server, before the file is read into memory. With direct-to-storage uploads, the limit is in
  the signed request.
- Type is decided by the content, from an allowed list. The name and the browser's stated type can be faked. SVG and HTML
  can carry scripts.
- Files get a new random name, sit outside the web root or in private storage, and are served with the right type and
  `nosniff`, as a download where possible.
- Reading a file needs the same permission as the record it belongs to. Storage is not public by default.
- Each customer has a total storage limit. Otherwise strangers can use the app as free hosting at the owner's cost.
- Files others will open are scanned or held back first. Deleting a record deletes its files if that is what was promised.

## 6. Sign-in and sessions
([Sessions](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html),
[passwords](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html))
- Prefer a maintained sign-in library or service to home-made code.
- Passwords are hashed with Argon2id, scrypt or bcrypt. Never plain, never a fast hash.
- Session cookies are `HttpOnly`, `Secure` and `SameSite`. Sessions end on sign-out and after a password change.
- Requests that change something and rely on cookies are protected against cross-site requests.
- Sign-in, reset and code entry are limited by account as well as by address.
- Reset links and codes are random (from a cryptographic source, not `Math.random`), short-lived and used once.
- Messages do not reveal whether an address has an account.

## 7. AI features
- Text a model reads (documents, web pages, messages) can contain instructions. Treat the model's output as untrusted
  input: escape it, validate it, and never run it directly.
- The model's tools check the permission of the person asking, not of the app.
- Anything that sends, deletes, pays or publishes needs a person's confirmation.
- Nothing secret in the prompt, and usage is limited per person.

## 8. Limits and running costs
- Limits on sign-in, sign-up, search, exports, uploads, email or text sending, and paid services.
- Limits are kept somewhere shared when there is more than one server. An address taken from a header can be faked unless
  it is set by a proxy you trust.
- Lists have a maximum page size. Slow work has a timeout.
- Spending alerts are set at the host, storage, email and AI providers. A hard cap where offered.

## 9. Settings and dependencies
- HTTPS everywhere. Security headers: a content security policy, `nosniff`, frame protection, HSTS once ready.
  ([OWASP](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html))
- Cross-origin access lists exact origins. Never echo the caller's origin while allowing credentials.
- Errors shown to people carry no stack trace, query or path. Debug pages are off in production.
- Dependencies are checked for known faults with the package manager's audit, and the lock file is committed. Judge each
  finding by whether the app reaches that code.
- Sensitive events are logged without passwords, tokens or personal data.
- Backups exist and a restore has been tried.

For a formal standard, use the [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/).
