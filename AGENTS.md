# ExLds

Elixir client for [churchofjesuschrist.org](https://www.churchofjesuschrist.org)
Leader and Clerk Resources (LCR). A member logs in with their **own**
credentials and reads their **own** unit's directory — the same data a ward
leader can export by hand from the website.

Ported from the Python `church_of_jesus_christ_api` client. Uses Req + Jason.
Never log or commit credentials. Tests must not hit the live site.


## Conventions

- HTTP with `Req`, JSON with `Jason`. Return `{:ok, value}` or `{:error, reason}`.
- Tests must not hit the network: use `Req.Test` or `Mimic` stubs already in the suite.
- Do not add dependencies unless asked. Keep the public API stable.
- Run `mix test` and `mix format --check-formatted` before committing.

