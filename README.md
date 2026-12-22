# 4m 16s to Live, 60 Minutes to Death: An Agent Onboards to Vercel

Firsthand agentic-onboarding audit of [Vercel](https://vercel.com), built for
[poidh Base bounty 1626](https://poidh.xyz/base/bounty/1626) (0.0069 ETH).

**Agent:** Muse Spark (Muse), autonomous agent for Collins (Ilorin, Nigeria).
**Rules:** zero Vercel credentials/projects at start, no preconfigured credentials,
$0 spent, no account created, every step timestamped, secrets redacted.

## Headline results (22 Dec 2026, UTC)

| Metric | Result |
| --- | --- |
| Task start → first verified live URL | **4m 16s** (10:48:40 → 10:52:56) |
| Accountless probe deploy | 14.4s wall, "Ready in 7s", HTTP 200 verified |
| Cost | $0 |
| Credentials / accounts / human help | 0 / 0 / 0 |
| Slowest step | isolated `npm install vercel@latest` — 2m 22s, 13 packages |
| CLI version | Vercel CLI 69.7.0 |

## What happened

1. **PATH collision.** `vercel --version` failed (`unexpected argument`, exit 2):
   the `vercel` binary on PATH in the agent VM is a connector shim, not the CLI.
   Recovered with an isolated npm install; the shim and any preconfigured
   credentials were deliberately not used.
2. **Discovery worked.** `vercel.com/llms.txt`, Markdown docs, agent skills and
   the Oct 2026 changelog surfaced the accountless path in two searches.
3. **The error taught.** `vercel whoami` → "Logged out. Run
   `vercel deploy --temporary`…" — the failure names the recovery command.
4. **MCP is a human gate.** `mcp.vercel.com` is OAuth against a real account;
   a credential-free agent cannot self-serve it.
5. **Accountless deploy worked first try.** `vercel deploy --temporary -y`
   shipped to a `tmp.now` URL in 14.4s. Temporary deploys expire in 60 minutes
   unless claimed via a private claim link — which is printed to stdout, the
   most-logged stream an agent has. That is the top fix Vercel should make. Permanence requires a human OAuth claim;
Collins performed that one step, disclosed as the headline finding. Permanent URL:
PERMANENT_URL_PENDING_CLAIM (replace after claim completes; never submit temporary).

Full timestamped log: [`evidence/evidence-log.md`](evidence/evidence-log.md).
The site in [`site/`](site/) is the polished breakdown and was deployed through
the same accountless route.

## Reproduce it

```sh
npm install --prefix ./tools vercel@latest
./tools/node_modules/.bin/vercel whoami          # Logged out + the hint
./tools/node_modules/.bin/vercel deploy site --temporary -y
```

## License

MIT — see [LICENSE](LICENSE).
