# Planner (text model) endpoints for `--plan`

The planner is one small text-model call that turns a spoken-style command into steps. Jev still
grounds every on-screen target; only this call moves between endpoints.

## Decision order on this Mac

1. **ChatGPT/Codex subscription** (no per-token bill, counts against the plan's Codex limits):
   `TEXT_MODEL_BASE_URL=https://chatgpt.com/backend-api/codex`, `JEV_PLAN_MODEL=gpt-6-luna`,
   `JEV_PLAN_EFFORT=none` (or `low`), token as below. ~1.3–2.3 s per plan.
2. **Vercel AI Gateway** fallback when no Codex token: `https://ai-gateway.vercel.sh/v1`,
   `openai/gpt-4.1-mini`, key `AI_GATEWAY_API_KEY`. ~1 s.
3. OpenRouter default only if it has credits — a `credits_exhausted` fallback reason means switch.

`jev-do.sh` implements this order (`JEV_PLANNER=gateway` forces 2).

## Codex backend rules

- It accepts only the Responses API, `stream: true`, `store: false`; jevkit's `plan.py` converts the
  chat body (`codex_request`), adds the account headers from the JWT (`ChatGPT-Account-ID`), and
  reshapes the SSE reply (`codex_to_chat`). `response.incomplete` maps to `truncated`.
- ChatGPT accounts reject `gpt-5.4-mini` and `gpt-5.3-codex-spark` there (HTTP 400 "not supported
  when using Codex with a ChatGPT account"); `gpt-6-luna` works. Probe a model before switching.
- **Token**: get it only through `~/.hermes/scripts/codex_access_token.sh`, which calls Hermes's
  `hermes_cli.auth_codex.resolve_codex_runtime_credentials()` with the Hermes install venv
  (`~/.hermes/installs/*/environments/*/venv/bin/python3`, `PYTHONPATH=~/.hermes/hermes-agent`; the
  `hermes-agent/venv` python lacks deps). Capture into a variable, export as `TEXT_MODEL_API_KEY`,
  `unset` the temp; never print it. Never read or refresh `~/.codex/auth.json` yourself: refresh
  tokens rotate, and spending one logs the person's Codex CLI out.
- Identify honestly: `originator: hermes-agent`, never the Codex CLI's `codex_cli_rs` identity.

## After changing `jevkit/plan.py`

The installed runner imports the **vendored** jevkit at `~/.hermes/plugins/hermes-jev/jevkit/`,
not the checkout. Confirm the vendored file equals `git show HEAD:jevkit/plan.py` (`cmp`), then copy
the new file over after `python3 -m unittest tests.test_plan` and the full suite pass. Check which
copy is live with `python3 -c "import sys; sys.path.insert(0,'<installed scripts dir>'); import
jev_gui_agent, jevkit.plan as p; print(p.__file__)"`.
