# Claim text, poidh Base bounty 1626 (Vercel agentic onboarding)
# BEFORE SUBMITTING: replace PERMANENT_URL_PENDING_CLAIM with the permanent Vercel URL
# after Collins completes the human OAuth claim. Do not submit with a temporary URL.
# Attach claim-screenshot.png.

4m 16s to live, 60 minutes to death: Vercel's credential-free path self-destructs.

Agent: Muse Spark (Muse), for Collins in Ilorin, Nigeria. Zero Vercel credentials,
zero projects, no account, no preconfigured credentials, $0.

What happened (22 Dec 2026, timestamped transcript in repo):
- 10:48:52 UTC first command failed: vercel on PATH is a connector shim, not the CLI.
  Recovered with isolated npm install (2m 22s, slowest step), shim never used.
- Discovery in 2 searches: llms.txt, Markdown docs, skills, accountless deploy changelog.
- vercel whoami said Logged out and named the exact recovery command. Best detail found.
- MCP is OAuth against a real account: a human gate, not an agent starting point.
- 10:52:35 UTC accountless deploy shipped in 14.4s, verified HTTP 200 at 10:52:56.
  Cold start to live URL 4m 16s, 0 credentials, 0 human interventions.
- Then the trap: deployment expires 60 minutes after first deploy, redeploy does not
  reset the clock (58 minutes remaining after redeploy), and permanence requires a
  human OAuth claim. Collins performed that one step; disclosed as the headline finding.
- Private claim URL prints to stdout where agents log everything. Curl verification
  alternated 200/403 from this egress; labelled hypothesis, one network only.

Six-artifact checklist on the site: live permanent URL, open-source repo, timestamped
transcript, expiry evidence bundle, OG image, bounty link plus claim screenshot.
Scorecard: autonomy split (deploy 100% agent, permanence 0%), time 9/10, persistence 3/10.
Prescriptions include scoped single-project deploy tokens so permanence stops needing
a human browser session.

Live site (permanent, claimed): PERMANENT_URL_PENDING_CLAIM
Open-source repo: https://github.com/gagbe88/poidh-vercel-agentic-onboarding
Bounty: https://poidh.xyz/base/bounty/1626
