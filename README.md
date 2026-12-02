# Repair Bench: Prove the Fix

Repair Bench checks whether a proposed accessibility fix actually works, not whether it looks right. A headless Chromium run watches real pointer, keyboard and focus behavior. Cosmetic ARIA changes are rejected and functional repairs pass.

- Run it: see [Run local demo](#run-local-demo).
- Test it: see [Tests](#tests).
- Limits, AI assistance and project status: read the notes below before relying on it.

**Status:** public MIT-licensed repository and hackathon entry under preparation; no final submission receipt has been verified. AI-assisted code and tests.

Repair Bench is a local, sealed behavioral verification demonstration. A proposed fix is not accepted because it looks convincing; Chromium must observe actual pointer/keyboard/focus behavior. Two synthetic accessibility challenges (menu and dialog) offer three trusted declarative options each. Unchanged and cosmetic-ARIA repairs are rejected; functional repairs are accepted. A separate original sealed game-world benchmark rejects rule-bypassing cheats.

**Current limitations and Meta evidence:** The public source tree includes a dry-run Meta API adapter, a bounded three-option accessibility-repair experiment, and two recorded live direct trials: on November 3, 2026 two frozen requests were sent to `muse-spark-1.3` (attempt 01: 6,791 tokens, response `chatcmpl-01a1a2a2-…`, clean stop; attempt 02 with tightened diff-format instructions: 7,962 tokens, response `chatcmpl-01a1a34b-…`, clean stop), and both returned patches were **rejected at scope review** — their diff hunk headers did not apply to the frozen excerpts — so neither was executed. The same sandbox run accepted the operator-supplied candidate 9/9. Both attempts replay with receipts in the local `/source-repair` demo. A separately held operator record reports an earlier in-CLI proposal choosing the trusted `native_button` transform; its provider identity has not been independently authenticated in this public repository. Do not treat the dry-run, operator record, oracle replay, or failed live attempt as evidence of a successful model repair, arbitrary model-generated code, or broad model performance. This is NOT a general autonomous source-code repair system, WCAG certification, benchmark of model quality, real-user accessibility study, or production deployment. The menu and dialog use predetermined trusted transforms.

## Run local demo

Requires Python 3, Node for tests, and Playwright Chromium. From project root:

```sh
python3 -m pip install -r submission/requirements.txt
python3 -m playwright install chromium
PYTHONPATH=submission python3 submission/server.py --port 8765
# Open http://127.0.0.1:8765/
```

If Playwright's bundled Chromium fails to launch on your machine, point the oracle at a system browser instead: `export RB_CHROMIUM="/path/to/chrome-or-chromium"` before starting the server. The suites and the demo server honor it.

The browser UI and server **do not invoke Meta or read API keys**. A separately authorized one-shot model experiment can be prepared with `python3 a11y-lab/meta_trial.py --dry-run` (no network). It requires operator-controlled `MODEL_API_KEY`, independently reviewed billing/credits, explicit approval and a durable one-shot journal to run live. The CLI's `--credits-confirmed` flag is NOT an enforced spend cap. Never publish credentials or an unredacted provider receipt.

## Tests

```sh
node tests/run_tests.js
node --test tests/evaluate_mapping.test.js
python3 -m unittest discover -s a11y-lab -p 'test_*.py' -v
PYTHONPATH=submission python3 -m unittest discover -s submission -p 'test_*.py' -v
node --check submission/app.js
```

The browser world test may report `CHROMIUM_HTTP_ASSET_REPLAY_CSP_CONTRACT_ONLY` if localhost navigation is blocked; that is NOT equivalent to a real HTTP browser/CSP test. See [world regression test limitations](docs/WORLD_BROWSER_REGRESSION.md).

## Source provenance and licensing

Original project sources are AI-assisted with the project owner's direction. This public source tree contains no private Taniti accessibility scan evidence, model account data, or other private workflow attachments. The repository was publicly released under its root [MIT LICENSE](LICENSE) on October 31, 2026. The pinned Inspect AI excerpts retain the [upstream MIT notice](source-repair/upstream/LICENSE). Submission eligibility and originality representations remain the entrant's responsibility.

Meta Global AI Developer Hackathon deadline: November 4, 2026 at 9:00 PM ET, per [official event page](https://dev.meta.ai/events/global-hackathon). The public repository requirement is met. The signed-in eligibility and waiver review, an authentic three-minute YouTube demo, and final signed-in form submission remain owner-controlled. The organizers judge whether the recorded bounded Meta usage meaningfully meets their model-use requirement.

## Experimental real-source safety repair (private review only)

The local judge now has an additional read-only `/source-repair` experience for Inspect AI's publicly reported filtered-response/tool-call bug. It compares the actual pinned function behavior, a locally generated reference patch, and three negative controls through **frozen source-derived tests**, and replays the recorded live direct trial (transport observations, sandbox outcomes, rejected model patch) from sanitized local evidence. Details and licensing: [source-repair/README.md](source-repair/README.md). This is not a successful Meta generation, a hidden benchmark, or a full upstream integration. No untrusted code execution is exposed via HTTP.
