# clodhost-keepalive

GitHub Actions pinger that keeps the ClodHost Free server at
`https://aiapi.clodhost.com` awake.

ClodHost Free servers nap after 30 minutes with no web traffic and no chat
activity. While napping, every process on the server stops, so Docker services
such as the FreeLLMAPI container are unreachable (API clients get HTTP 503 with
`Retry-After`). This workflow requests `/api/ping` every 5 minutes, which counts
as web traffic and prevents the nap.

## Caveats

- A ping **prevents** a nap; it does not **wake** a server that is already
  napping. Only a human visit (Cloudflare Turnstile) or chat activity wakes it.
  If the workflow fails with HTTP 503, open <https://aiapi.clodhost.com> once.
- GitHub may delay scheduled runs by a few minutes under load. The 5-minute
  schedule leaves enough margin under the 30-minute idle timeout.
- Scheduled workflows are disabled after 60 days without repository activity;
  the `Record activity` step commits a heartbeat every 14 days to prevent that.
- This is a workaround for the Free plan. An API that must be reachable at all
  times should run on ClodHost Pro, where servers never sleep:
  <https://clodhost.com/account>.

## Manual test

Actions -> keep-alive -> Run workflow.
