---
name: witness-captcha
description: Detect anti-bot, including an open reCAPTCHA image challenge (bframe / rc-imageselect), and resolve it only by the strategy order of the environment policy: test keys, an authorized solver service, a human, or block (/witness:captcha).
---

<skill name="witness-captcha">
  <purpose>Captcha Awareness Engine: tell checkbox from an open image challenge, then resolveCaptcha by the environment policy without touching the puzzle. Write captcha-state evidence.</purpose>
  <read>
    <ref path="../witness/references/docs.md"/>
    <ref path="../witness/references/captcha.md"/>
    <ref path="../witness/references/sessions.md"/>
    <doc-ref id="turnstile-testing"/>
    <doc-ref id="turnstile-server-validation"/>
    <doc-ref id="recaptcha-test-keys"/>
    <doc-ref id="hcaptcha-test-keys"/>
    <schema path="templates/schemas/captcha-state.schema.json"/>
  </read>
  <inputs>
    <input name="runId">Current run under .witness/runs/{runId}/</input>
    <input name="pageId">Page key from flow JSON</input>
    <input name="environment">witness.config.json environment.default or override</input>
    <input name="forceHuman">Optional; narrows the policy list to human, then block, for this invocation</input>
  </inputs>
  <steps>
    <step n="1">Read the strategy list of the environment policy: the host policy when there is one, otherwise witness.config.json captcha.environments for the active environment. No entry means human, then block. Read sessions for the active environment.</step>
    <step n="2">browser_snapshot and browser_network_requests. Classify with captcha.md before any click. For reCAPTCHA, separate the anchor checkbox iframe from an open bframe image challenge.</step>
    <step n="3">Score confidence; write or update .witness/runs/{runId}/captcha-state.json. Quote the visible instruction when the snapshot has it. Never store token values.</step>
    <step n="4">If no captcha signals and step not stuck, return continue without gate. A bframe iframe with no visible size is dormant, not a gate. A stored session that holds a valid login is not a strategy; when the gate does not appear there is nothing to resolve.</step>
    <step n="5">If challenge is imageselect or audio, test_keys does not apply and that grid does not pass by itself. Do not wait for it. Take the next strategy of the list.</step>
    <step n="6">Otherwise branch resolveCaptcha: run the first strategy of the list that applies (test_keys, solver_service, human, block). When one does not apply or fails, take the next. When the list ends, block.</step>
    <step n="7">solver_service runs only when the policy lists the page domain, the key is a vault reference, the cost fits the limit, and an audit event will be written. If any of the four is missing, skip it.</step>
    <step n="8">waitForResolution on the parent response field length only, until solved failed expired or the timeout of the strategy. Do not read the token inside the challenge frame.</step>
    <step n="9">Snapshot evidence; optional screenshot when captureEvidence true per media.md. The screenshot proves the gate; it is not a puzzle to solve.</step>
    <step n="10">Write the resolution event witness.captcha.resolved into captcha-state.json: environment, domain, strategy, provider, cost when solver_service, result.</step>
    <step n="11">Emit outcome CAPTCHA_SOLVED CAPTCHA_REQUIRED or BLOCKED_BY_CAPTCHA for parent run skill.</step>
    <step n="12">If oracle.captcha on current step evaluate security matrix; security_regression when server accepts without validation.</step>
  </steps>
  <rules>
    <rule id="policy-decides">The environment policy sets the strategy order. Never choose, add, reorder, or widen a strategy, a domain, or a limit, and never write solver_service into witness.config.json.</rule>
    <rule id="no-puzzle-solving">Never use vision cap, tile clicks, coordinates, audio, reload, or Verificar on an image or audio challenge.</rule>
    <rule id="solver-by-policy">A solver service runs only through the host driver, under all four conditions of captcha.md: domain listed, key as a vault reference, cost within the limit, one audit event per resolution.</rule>
    <rule id="token-delivery">Token injection is the last step of test_keys or of an authorized solver_service. It is never a strategy and never carries a token from another source.</rule>
    <rule id="no-inner-token">Poll the parent response field length. Never copy #recaptcha-token, bft, or payload query values into captcha-state, flow, or feature.</rule>
    <rule id="no-secrets">Never write a solver key or a captcha token into flow JSON, feature files, config, a report, a log, or a prompt.</rule>
    <rule id="readonly">On readonly production, do not purchase, delete, or publish.</rule>
    <rule id="evidence">Parent step pass still requires snapshot evidence in result.json.</rule>
  </rules>
  <done>captcha-state.json updated with the resolution event; outcome code stated to caller.</done>
</skill>
