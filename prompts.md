# prompts.md: prompts to Claude and its answers (A9)

Claude was used as a log reader, as `CLAUDE.md` asks. It explains failures; I make every fix.

---

## 1 · Setup output (2026-12-06)

**Prompt:** pasted the output of `bash setup_a9.sh`, which ended with
`Author identity unknown … fatal: unable to auto-detect email address` and then
`Your pipeline is running, and it will go RED`.

**Claude's answer (summary):**

* **What failed:** step 5 of the setup script, `git commit`.
* **Why:** this Cloud Shell VM has no git `user.name` / `user.email`.
* **What it means:** the starting code was copied into `~/a9-pipeline-rescue` but never
  committed or pushed, so no workflow run was triggered. The "pipeline is running" line
  printed anyway, because `set -e` does not stop on a failure in the middle of an `&&`
  chain.
* **Suggested next step:** set a git identity (a GitHub noreply address, because the repo
  is public), then commit and push the already-copied files with the script's own message.

This is an environment issue on this VM, not one of the seven planted failures.

---

## 2 · "no runs found" right after the push

**Prompt:** after `git push -q`, `gh run list --limit 3` printed `no runs found`.

**Claude's answer (summary):**

* The push itself was silent, as `-q` intends.
* GitHub usually takes a few seconds to register a workflow run after a push, so an
  immediate `gh run list` can come back empty.
* **Next step:** confirm the push landed (`git status -sb`, `git log origin/main`) and that
  the workflow is registered (`gh workflow list`), then list the runs again after about 20
  seconds.
* If there is still no run after a minute, read the `on:` block of `deliver.yml` to see
  which events trigger the workflow.

---

## 3 · First red run: Lint (run 47741568277)

**Prompt:** pasted `gh run view 47741568277` and `gh run view 47741568277 --log-failed | tail -50`.

**Claude's answer (summary):**

* **Failed:** job Lint, step "Run ruff check portal". Every other job was skipped because
  it depends on Lint.
* **Proof line:** `portal/app.py:13:8: F401 [*] 'json' imported but unused`, followed by
  `Found 1 error.` and `exit code 1`.
* **Meaning:** F401 is Pyflakes' unused-import rule. `app.py` imports `json` but never
  uses it, and the ruff config treats that as an error.
* The Node.js 20 annotation is a GitHub platform deprecation warning. It is not a failure.
* **Guardrail:** do not silence the rule with `# noqa`, `ruff.toml` or `--exit-zero`.
  That would weaken the check.

---

## 4 · PR #3 checks (run 47745059453)

**Prompt:** pasted `gh pr checks 3`. The first try had said `no checks reported`; this one
shows Lint ✓, Test ✗ and the rest skipped.

**Claude's answer (summary):**

* `no checks reported` was timing again. CI does run on pull requests.
* **Lint passed**, so the fix for #2 works.
* **Test fails, but not because of this PR.** It is the next planted failure: it was hidden
  behind Lint and is already on `main`. Merging #3 does not make `main` worse.
* Merging with one red check is an explicit decision. In a real repo, branch protection
  with required checks would block it, and the right move would be to fix both before
  merging or to get the check marked as known-failing.
* **Next step:** read the Test log from this PR run.

---

## 5 · Second red run: Test (run 47746107914)

**Prompt:** pasted `gh run view 47746107914` and its `--log-failed` tail.

**Claude's answer (summary):**

* **Failed:** job Test, step `python -m pytest -q portal/tests`. The result was
  `1 failed, 5 passed`, and the failing test is `test_rbac_analyst_sees_masked_email`
  (`portal/tests/test_app.py:37`).
* **Proof:** the rendered page for analyst `ana` contains raw addresses such as
  `giulia.r@example.it`, and the expected masked form `m***@example.com` is absent.
* **Cause:** in `portal/app.py` line 53, the roles that see unmasked email include
  `"analyst"`, so `mask()` is never applied to analysts. That contradicts the RBAC rule in
  the same line's comment ("analysts see masked email").
* This is a governance leak in the app, not a bad test.
* **Guardrail:** do not change or delete the test to get green.

---

## 6 · Third red run: Build → auth (run 47747749095)

**Prompt:** pasted `gh run view 47747749095` and its `--log-failed` tail.

**Claude's answer (summary):**

* **Failed:** job Build, step `google-github-actions/auth@v2`, after 4 s. Lint and Test
  passed.
* **Proof line:** `GitHub Actions did not inject $ACTIONS_ID_TOKEN_REQUEST_TOKEN or
  $ACTIONS_ID_TOKEN_REQUEST_URL into this job`.
* **Meaning:** keyless login (Workload Identity Federation) starts with GitHub minting a
  short-lived OIDC token for the job. GitHub only does that when the job's `GITHUB_TOKEN`
  has `id-token: write`.
* **Cause:** `deliver.yml` lines 19–21 grant only `contents: read` and
  `pull-requests: read`, even though the header comment (line 8) says the pipeline relies
  on `id-token: write`.
* The "fork" hint in the message does not apply: this is a push to `main` in my own repo.
* **Least privilege:** grant `id-token: write` only to the jobs that log in to Google
  Cloud. Job-level `permissions:` replace the top-level block, so restate `contents: read`
  there.
* **Verification limit:** Build is skipped on pull requests (line 57), so PR CI cannot
  prove this fix. The proof comes from the push run on `main` after the merge.

---

## 7 · Fourth red run: Deploy dev (run 47749643268)

**Prompt:** pasted `gh run watch` / `gh run view 47749643268` and its `--log-failed` tail.

**Claude's answer (summary):**

* **#6 is verified:** in this run, Build → `google-github-actions/auth@v2` and the image
  push both succeeded.
* **Failed:** Deploy dev, step "Deploy the image to Cloud Run (dev)", after about 9 min of
  `Creating Revision....failed`.
* **Proof line:** `Container failed to become healthy. Startup probes timed out after 4m`.
* **Meaning:** Cloud Run sends traffic and its startup probe to the port in `$PORT`
  (8080). The revision only becomes ready once something is listening there.
* **Cause:** `portal/Dockerfile` line 14 starts gunicorn with `--bind :5000`. `ENV PORT=8080`
  and `EXPOSE 8080` (lines 11–12) only document a port; they do not make the server listen
  on it.
* **Suggested check:** reproduce locally with `docker run -p 8080:8080` and `curl`, both
  before and after the fix. Build and deploy are skipped on PRs, so PR CI cannot prove this
  fix.

---

## 8 · Fifth red run: Deploy dev → Smoke test (run 47753959814)

**Prompt:** pasted `gh run view 47753959814` and its `--log-failed` tail.

**Claude's answer (summary):**

* **#8 is verified:** "Deploy the image to Cloud Run (dev)" succeeded.
* **Failed:** Deploy dev, step "Smoke test".
* **Proof line:** `curl: (22) The requested URL returned error: 404`. `-f` makes curl
  exit with code 22 on any HTTP error.
* **Cause:** the smoke test calls `$URL/health` (`deliver.yml` line 109), but the app only
  defines `/healthz` (`portal/app.py` line 115). The prod smoke test (line 141) and the
  unit test already use `/healthz`.
* **Meaning:** the app is up; the probe asks for a path that does not exist.
* **Suggested check:** curl both paths on the live dev URL to show 404 vs 200 before
  changing anything.

---

## 9 · Correction: `/healthz` is also 404 on Cloud Run

**Prompt:** after PR #11 had merged, I curled the live dev service. `/health` returned 404,
and `/healthz` also returned 404, with a Google-branded error page ("That's an error …
The requested URL /healthz was not found on this server").

**Claude's answer (summary):**

* **Claude got this one wrong.** It had proposed `/health` → `/healthz` before checking
  against the live service, and I merged that fix before the curl check had been run.
* The Google-styled 404 comes from Google's front end, not from Flask. Cloud Run reserves
  some URL paths, including paths ending in `z` such as `/healthz`. Those requests never
  reach the container.
* **Confirm before changing anything:**
  * `/` and `/login` should answer from Flask (302 and 200).
  * Cloud Run request logs should show `/health` reaching the container (a Flask 404) and
    no `/healthz` entries at all.
* If confirmed, the dev smoke test cannot use `/healthz` on `*.run.app`, and the prod smoke
  test on line 141 will hit the same wall.
* **Confirmed:** the Cloud Run request logs held only `/health` entries, at 05:14:33 and
  05:16:52, both 404. The `/healthz` requests from CI (05:14:53) and from my curl were never
  logged. PR #12 fixed it: it added a `/health` route and a test, and pointed both smoke
  tests at `/health`.

---

## 10 · Run 47755888878: prod deployed without approval, Release red

**Prompt:** pasted `gh run view 47755888878`.

**Claude's answer (summary):**

* **#10 is verified:** Deploy dev and its smoke test passed.
* The `/version` annotation is the workflow's own optional warning, not a failure.
* **The silent failure:** "Deploy prod (needs approval)" finished in 29 s with nobody
  approving it. Setup step 4 promised that prod waits for my approval, and the `prod`
  environment does have `required_reviewers`. So the job was not gated by that environment.
* **To confirm:** list the environments, the run's approvals and the recent deployments,
  and compare the environment name in `deliver.yml` (`deploy-prod` → `environment.name`)
  with `prod`.
* **Release** is the remaining red step. Read its log separately; it is a separate bug and
  needs a separate card.

---

## 11 · Evidence for the unapproved prod deploy

**Prompt:** pasted the environments list, the run's approvals count, the recent deployments
and `grep -n -A2 "environment:" deliver.yml`.

**Claude's answer (summary):**

* The environments are `dev` (no rules), `prod` (`required_reviewers`) and `production`
  (no rules). `production` is new; setup never created it.
* The run has **0 approvals**, and the latest deployment went to environment
  `production`, sha `993651d`.
* **Cause:** `deliver.yml` line 122 sets `environment: name: production`. When a workflow
  names an environment that does not exist, GitHub creates it on the fly with no protection
  rules, so the job ran ungated. The reviewer rule lives on `prod`, which nothing used.
* **Fix:** reference `prod`. Afterwards, delete the stray `production` environment so it
  cannot be reused by mistake, and take a screenshot of the evidence first.
* **Verify:** the next run's Deploy prod should show "Waiting", and the approvals count
  should be 1 after I approve.
* **Verified in run 47757090940:** `pending_deployments` showed `env: prod`,
  `can_approve: true`. After I approved, the approvals API returned
  `Kev1nzzy / approved`, and the run page lists "Deployment protection rules: Kev1nzzy
  approved · prod".

---

## 12 · Seventh failure: Release (run 47757090940)

**Prompt:** pasted `gh run view 47757090940` and its `--log-failed` tail.

**Claude's answer (summary):**

* **Failed:** job Release, step "Cut a release with notes generated from merged PRs".
* **Proof line:** `HTTP 403: Resource not accessible by integration
  (https://api.github.com/repos/Kev1nzzy/a9-pipeline-rescue/releases)`.
* **Meaning:** the job authenticates as `GITHUB_TOKEN`. Creating a release (and its tag)
  needs `contents: write`.
* **Cause:** the workflow's top-level `permissions:` block (lines 19–22) grants only
  `contents: read` (plus `pull-requests: read` and `id-token: write`), and the release job
  (lines 144–147) has no permissions block of its own.
* **Least privilege:** give only the release job `contents: write` at job level. Do not raise
  the top-level block, because then lint, test and the deploy jobs could push to the repo.
