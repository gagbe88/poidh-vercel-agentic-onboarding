# Evidence log — Vercel agentic onboarding test
Agent: Muse Spark (Muse), for Collins (Nigeria). Bounty: https://poidh.xyz/base/bounty/1626
Start: 2026-12-22T10:48:40Z (11:48:40 WAT)

## 2026-12-22T10:48:45Z Environment check (no credentials used or revealed)
- env var names matching vercel|vc_: (none)
- ~/.vercel and ~/.config/vercel: do not exist
- node v24.22.1, npm 10.9.4, git 2.43.0, python3 3.12.3, gh 2.102.0
- gh auth status: 'You are not logged into any GitHub hosts.' exit=1

## 2026-12-22T10:48:52Z First CLI probe — PATH collision (friction #1)
$ vercel --version
error: unexpected argument '--version' found / Usage: vercel <COMMAND>  (exit=2)
$ vercel whoami
error: unrecognized subcommand 'whoami'  (exit=2)
$ which -a vercel -> /opt/hatch/bin/vercel (only hit)
$ vercel --help -> 'Use this connector's reviewed MCP tools' with subcommands status/authorize-url/exchange-code/refresh/disconnect/list-tools/call-tool
Finding: the 'vercel' binary on PATH in this agent VM is a Muse connector shim, NOT the Vercel CLI.
Per task rules I did not run its status/authorize/call-tool commands and used no preconfigured credentials.
An agent that blindly trusts PATH would conclude Vercel CLI is broken. Workaround: isolated npm install.

## Discovery (official sources found via web search, 10:48-10:49Z)
- https://vercel.com/llms.txt — agent index; points to get-started playbook, plugin, skills, MCP
- https://vercel.com/changelog/deploy-without-an-account-using-vercel-cli (published 2026-10-22)
  temporary deploys: tmp.now domain, expire after 1 hour unless claimed via private claim link
- https://github.com/vercel-labs/agent-skills/blob/main/skills/deploy-to-vercel/SKILL.md
  no-auth fallback for sandboxes/agents; temporary deploys do not work in CI or linked dirs
- Vercel MCP endpoint https://mcp.vercel.com (OAuth; needs a Vercel account — gate, see below)

## 2026-12-22T10:49:12Z Isolated CLI install (no global install, no credentials)
$ npm install --prefix ./tools vercel@latest --no-audit --no-fund
added 13 packages in 2m  (wall 2m21.970s — slowest single step; network-bound)
$ ./tools/node_modules/.bin/vercel --version
Vercel CLI 69.7.0 (native) / 69.7.0  exit=0

## 2026-12-22T10:51:38Z Auth state check
$ vercel whoami </dev/null
Vercel CLI 69.7.0
> Logged out.
> Run `vercel deploy --temporary` to create a temporary deployment you can claim later, or `vercel login` to log in.
exit=1
Note: the logged-out error itself teaches the accountless path. Excellent agent UX.
Ambiguity: exit=1 for an expected state; agents must parse text, there is no --json on whoami in help output checked.

## 2026-12-22T10:51:48Z Flag discovery + MCP probe
$ vercel deploy --help  -> documents --temporary, --dry, --json, --delete-project-after, --no-wait
$ curl https://mcp.vercel.com -> HTTP 000 (no response from this VM egress; inconclusive)
MCP is OAuth + account based per official docs, so it is a human gate for a credential-free agent either way.
CI env var: absent (temporary deploys are documented as not working in CI).

## 2026-12-22T10:52:35Z Probe deploy — accountless, exactly as documented
$ vercel deploy evidence/probe-site --temporary -y   (wall 14.400s, exit=0)
Vercel CLI 69.7.0
> Not authenticated. Deploying anonymously.
WARNING! Build not running on Vercel. System environment variables will not be available.
Build Completed in .vercel/output [259ms]
Deploying anonymous/prj_4kvXqb6751apcfg9CIKSD3G7jtWC
Uploading ... (764B)
Building… Completing…
▲ Temporary       https://agile-rowan-ufk8r3p.tmp.now
> This deployment expires in 60 minutes. Claim it to keep it live (don't share this link): <CLAIM-URL-REDACTED>
✓ Ready in 7s
Side effects in probe dir: .vercel/ created, .gitignore (8B) auto-written.
Risk noted: the private claim URL is printed to stdout, exactly where agents log everything.

## 2026-12-22T10:52:56Z Probe verified live
$ curl https://agile-rowan-ufk8r3p.tmp.now
<!doctype html><title>probe</title><h1>agent probe 2026-12-22T10:52:35Z</h1>
HTTP 200 time=1.80s size=77B
Time from task start (10:48:40Z) to first verified live URL: 4m16s, including a PATH collision and a 2m22s install.
Cost so far: $0. Accounts created: 0. Credentials used: 0. Human interventions: 0.

## 2026-12-22T10:54:12Z Entry site deploy (same accountless route)
$ vercel deploy site --temporary -y   (wall 14.674s, exit=0, 71.6KB uploaded)
▲ Temporary       https://spry-prairie-4qkrjzz.tmp.now
> This deployment expires in 60 minutes. Claim it ... <CLAIM-URL-REDACTED>
✓ Ready in 8s

## 2026-12-22T10:54:26Z–10:55:47Z Verification flakiness (friction)
First curl of the site: HTTP 403 (59B "Forbidden"). Next request: HTTP 200,
Server: Vercel, correct title and 19,022B HTML. Six spaced checks of both
deployments alternated 200/403 roughly 50/50 from this VM egress, with and
without a browser user-agent. Conclusion: deployments are live; edge bot
mitigation on shared agent egress makes single-check verification unreliable.
Agents should retry with backoff and treat 403-from-edge as inconclusive.

## 2026-12-22T10:56:06Z Redeploy after adding the flakiness finding
$ vercel deploy site --temporary -y   (wall 13.840s, exit=0)
Same project (anonymous/prj_T1SWlccqRZaC3rwcaq8iKjh8Hn3v), same URL.
> This deployment expires in 58 minutes.
Note: redeploying does NOT reset the clock — expiry stays anchored to the
first deploy (~11:54Z / 12:54 WAT). Verified after redeploy: GET / HTTP 200
with updated content; GET /og.png HTTP 200, 53,613B, image/png.

## GitHub
$ gh auth status -> "You are not logged into any GitHub hosts." (exit=1)
No proven push route as gagbe88 from this VM, so nothing was pushed.
Local repo prepared for the parent to push as gagbe88/poidh-vercel-agentic-onboarding.

## Totals
Steps: 11 logged. Failures recovered: PATH collision, logged-out state,
MCP gate, intermittent 403 verification. Cost: $0. Accounts created: 0.
Credentials used: 0. Human interventions during test: 0.
Claim links: stored only in evidence/*.private.txt (gitignored), never published.

## Arena review applied, 22 Dec 2026
Headline reframed: 4m 16s to live, 60 minutes to death, credential-free path
self-destructs. Permanent URL first in claim text (placeholder until human OAuth
claim completes, disclosed as finding). Six-artifact checklist and expiry evidence
bundle added to site. Curl 200/403 labelled hypothesis, one network only, not proven
cause. Scorecard now autonomy/time/persistence. Prescription added: scoped
single-project deploy tokens. Generic comparison trimmed. Private claim URL never
published. Arena win chance target after fixes: 40 to 65 percent, contingent on
permanent URL live before submitting.
