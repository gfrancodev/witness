<manual id="witness-captcha">
  <docs-catalog ref="./docs.md"/>
  <principle>Detect and understand anti-bot protection, then resolve it only by the strategy order of the environment policy. The policy decides, never the agent. Witness does not solve a puzzle: vision, coordinates, and audio are not strategies, and token injection is a delivery step, not a strategy.</principle>
  <contract>
    <schema path="templates/schemas/captcha-state.schema.json"/>
    <artifact path=".witness/runs/{runId}/captcha-state.json"/>
  </contract>

  <captcha-state>
    <field name="provider" enum="recaptcha|hcaptcha|turnstile|custom|unknown"/>
    <field name="mode" enum="checkbox|invisible|interactive|passive|unknown"/>
    <field name="status" enum="detected|pending|solving|solved|failed|expired"/>
    <field name="siteKey" optional="true">Public identifier. It may be stored.</field>
    <field name="iframe" optional="true"/>
    <field name="responseField" optional="true">The field name, never its value.</field>
    <field name="challenge" optional="true" enum="none|checkbox|imageselect|audio|unknown">What the page shows. Detection only; it is not a strategy.</field>
    <field name="signals" optional="true">Short quotes from the snapshot. Never a token or a payload value.</field>
    <field name="outcome" optional="true" enum="continue|CAPTCHA_SOLVED|CAPTCHA_REQUIRED|BLOCKED_BY_CAPTCHA"/>
    <field name="confidence" type="number" min="0" max="1"/>
    <field name="resolution" optional="true">One audit event witness.captcha.resolved per resolution: environment, domain, strategy, provider, solverService (only for solver_service), cost (only for solver_service, in USD), result, durationMs. The run is the runId of the file.</field>
  </captcha-state>

  <policy>
    <principle>The strategy order comes from the environment policy. The agent executes it and never edits it.</principle>
    <source>
      <carrier>The host runtime policy, when the host supplies one.</carrier>
      <carrier>Otherwise witness.config.json captcha.environments.{environment}, written by a person.</carrier>
    </source>
    <agent-limits>
      <rule>The agent never adds a strategy, reorders the list, adds a domain, or raises a limit.</rule>
      <rule>/witness:init copies the template defaults. It never writes solver_service.</rule>
      <rule>forceHuman may narrow the list to human, then block. Nothing may widen it.</rule>
    </agent-limits>
    <strategies order="declared by the policy">
      <strategy id="test_keys">
        <meaning>The provider test keys, or the application's own documented test bypass such as a stubbed verify endpoint (oracle.network or testing.md mock), already configured by the site or the environment. Witness does not swap keys on a site it does not own.</meaning>
        <applies>The page runs test keys, or the app exposes its bypass. A challenge grid (imageselect or audio) means the page is not on test keys, so this strategy does not apply.</applies>
        <action>Click the anchor checkbox when the widget needs it, then wait for the parent response field length to become non-zero.</action>
        <outcome>CAPTCHA_SOLVED</outcome>
      </strategy>
      <strategy id="solver_service">
        <meaning>A third-party solving service named by the policy: 2captcha, anticaptcha, or capsolver. It runs through a host driver that holds the credential. With no such driver, the strategy does not apply.</meaning>
        <applies>All four hold. Otherwise take the next strategy.</applies>
        <condition id="domain">The page domain is in solverService.domains of the policy for this environment. On a site the team does not own, a person listed that domain after reading its terms of use.</condition>
        <condition id="vault">The service key is a vault reference (vault://...). The driver resolves it at call time. The value never reaches a file, a prompt, a log, captcha-state, or the model context.</condition>
        <condition id="cost">The cost of this resolution fits costLimit.perResolution and the day total fits costLimit.perDay. Check before sending. Record the cost charged, even when the solve fails.</condition>
        <condition id="audit">One witness.captcha.resolved event is written for the resolution, solved or not, into captcha-state.json resolution.</condition>
        <action>Send only the public siteKey, the page URL, and the provider method to the service. Never cookies, credentials, or storage state. Poll within solverService.timeoutSeconds and solverService.maxAttempts. Deliver the token per token-delivery.</action>
        <outcome>CAPTCHA_SOLVED on a token the server accepts; otherwise the next strategy.</outcome>
      </strategy>
      <strategy id="human">
        <outcome>CAPTCHA_REQUIRED</outcome>
        <status>pending</status>
        <message>Name the provider and quote the instruction text so the user knows which dialog is open. Ask them to finish it in the live browser.</message>
        <solved>Parent response field length goes from 0 to non-zero.</solved>
        <timeout>captcha.behavior.timeoutSeconds, then status expired or failed and the next strategy.</timeout>
      </strategy>
      <strategy id="block">
        <meaning>Stop and report. The agent does nothing more on the gate.</meaning>
        <outcome>BLOCKED_BY_CAPTCHA: run status blocked, classification captcha_unresolved.</outcome>
      </strategy>
    </strategies>
    <walk>
      <rule>Take the list for the active environment. Run the first strategy that applies. When it does not apply or fails, take the next. When the list ends, the result is block.</rule>
      <rule>An environment with no entry gets human, then block.</rule>
      <rule>A legacy captcha.environments.{env}.strategy is read as a list: test and mock mean test_keys, then block; human means human, then block.</rule>
      <rule>A stored session is not a strategy. Load it first per sessions.md; when it holds a valid login the gate does not appear and there is nothing to resolve.</rule>
    </walk>
    <token-delivery>
      <meaning>Setting the provider response field (textarea[name=g-recaptcha-response], h-captcha-response, cf-turnstile-response) on the parent page and dispatching input and change.</meaning>
      <rule>It is the last step of test_keys or of an authorized solver_service. It is never a strategy and never appears in the policy.</rule>
      <rule>It never delivers a token from another source: a session, an earlier run, or a pasted value.</rule>
      <rule>The token value is never written to captcha-state, flow JSON, a feature, a report, or a log.</rule>
    </token-delivery>
  </policy>

  <detector>
    <instruction>Run checks in parallel on browser_snapshot and browser_network_requests. Prefer classifying captcha before reporting missing control.</instruction>
    <signal kind="iframe">src contains recaptcha/api2/anchor, recaptcha/api2/bframe, recaptcha/enterprise/bframe, hcaptcha, or challenges.cloudflare.com. A recaptcha src alone is not enough: apply recaptcha-frames.</signal>
    <signal kind="script">google.com/recaptcha, hcaptcha.com, challenges.cloudflare.com/turnstile</signal>
    <signal kind="dom">.g-recaptcha, .h-captcha, .cf-turnstile, data-sitekey</signal>
    <signal kind="hidden-field">g-recaptcha-response, h-captcha-response, cf-turnstile-response</signal>
    <signal kind="network">POST to siteverify, recaptcha/api/siteverify, hcaptcha.com/siteverify</signal>
    <signal kind="stuck">after submit: no navigation, submit disabled, captcha iframe visible, validation error mentioning captcha</signal>
    <output>Write captcha-state.json; set confidence from count of matching signals.</output>
  </detector>

  <providers>
    <provider id="turnstile">
      <detect>cf-turnstile widget or challenges.cloudflare.com iframe</detect>
      <supportsTestMode>true</supportsTestMode>
      <doc-ref id="turnstile-testing"/>
      <test-keys>Visible pass 1x00000000000000000000AA; fail 2x00000000000000000000AB; interactive 3x00000000000000000000FF</test-keys>
      <automation>Test keys only. The interactive key shows the checkbox widget; under test_keys the agent clicks that checkbox and nothing more. Any other interactive challenge follows the policy order.</automation>
    </provider>
    <provider id="recaptcha">
      <detect>Parent page. Two iframes are normal; classify each one. See recaptcha-frames.</detect>
      <supportsTestMode>true</supportsTestMode>
      <doc-ref id="recaptcha-test-keys"/>
      <response-field>textarea[name=g-recaptcha-response] on the parent page. Poll its value length. Never read or copy its value.</response-field>
    </provider>
    <provider id="hcaptcha">
      <detect>h-captcha, js.hcaptcha.com</detect>
      <supportsTestMode>true</supportsTestMode>
      <doc-ref id="hcaptcha-test-keys"/>
      <automation>Test keys only. An image challenge follows the policy order.</automation>
    </provider>
    <provider id="custom">
      <detect>unknown widget with challenge iframe and response token field</detect>
      <supportsTestMode>false</supportsTestMode>
      <automation>Classify and follow the policy order. captcha.behavior.unknownCaptcha.action pause means human, block means block.</automation>
    </provider>
  </providers>

  <recaptcha-frames>
    <note>Playwright often cannot read a cross-origin frame. Classify from the parent snapshot first: iframe title, src, and rendered size. Use inner DOM only when that frame document is actually in the snapshot.</note>

    <frame id="anchor">
      <src>/recaptcha/api2/anchor or /recaptcha/enterprise/anchor</src>
      <size>about 304 by 78 when the checkbox is on screen</size>
      <challenge>checkbox</challenge>
      <meaning>The "I'm not a robot" widget.</meaning>
    </frame>

    <frame id="bframe-dormant">
      <src>/recaptcha/api2/bframe or /recaptcha/enterprise/bframe</src>
      <size>missing, 0 by 0, or hidden</size>
      <challenge>none</challenge>
      <meaning>reCAPTCHA injects this iframe before a puzzle exists. It is not a gate.</meaning>
    </frame>

    <frame id="bframe-open">
      <src>same bframe path, and the iframe is visible at about 400 by 580</src>
      <title>Live challenge title, including pt-BR "o desafio reCAPTCHA expira em dois minutos". The word expira here is the live frame, not an expired widget.</title>
      <inner when="frame document is in the snapshot">
        <signal>#rc-imageselect role=dialog</signal>
        <signal>instruction "Selecione todas as imagens com" or "Select all images with" or "Select all squares with", plus the object name in strong text</signal>
        <signal>table.rc-imageselect-table-33 or rc-imageselect-table-44 and .rc-imageselect-tile</signal>
        <signal>#recaptcha-verify-button labeled Verificar or Verify</signal>
      </inner>
      <challenge>imageselect</challenge>
      <mode>interactive</mode>
      <confidence>0.95 from a visible sized bframe; 1.0 when the title or #rc-imageselect is also present</confidence>
    </frame>

    <expired>
      <is>Past-tense copy on the anchor, such as "A verificação expirou" or "Verification expired".</is>
      <is-not>The live bframe title that says the challenge expires in two minutes.</is-not>
      <status>expired</status>
    </expired>

    <audio>
      <signal>#recaptcha-audio-button or an audio challenge in the same bframe</signal>
      <challenge>audio</challenge>
      <same-action-as>imageselect</same-action-as>
    </audio>

    <action challenge="imageselect|audio">
      <not-allowed>Clicking .rc-imageselect-tile or a coordinate on the grid, #recaptcha-verify-button, #recaptcha-audio-button, and #recaptcha-reload-button. Reading #recaptcha-token or a payload query. Vision on the grid. Audio transcription. The screenshot proves the gate; it is not an input to a solver.</not-allowed>
      <sitekey>The k= query on the iframe src is public and may be copied into siteKey. bft and image payload query values are not copied.</sitekey>
      <route>test_keys does not apply to a grid. Continue with the next listed strategy: solver_service, human, or block. Never wait for the grid to pass by itself.</route>
      <human>
        <message>Name the provider and quote the visible instruction. Ask the person to finish it in the live browser.</message>
        <solved>Parent g-recaptcha-response value length goes from 0 to non-zero.</solved>
      </human>
    </action>

    <action challenge="checkbox">
      <test_keys>Click the anchor checkbox directly, then wait for the parent response field length to become non-zero. If a sized bframe then appears, the page is not on test keys: take the next strategy.</test_keys>
      <solver_service>The service returns a token for the siteKey. The agent does not click the anchor. Delivery follows token-delivery.</solver_service>
      <human>The person completes the checkbox in the browser. The agent does not click the anchor.</human>
    </action>
  </recaptcha-frames>

  <resolveCaptcha>
    <instruction>Walk the policy order as described in policy/walk. State which strategy ran in captcha-state.json resolution.strategy.</instruction>
    <outcomes>
      <outcome id="CAPTCHA_SOLVED">status solved; continue flow step</outcome>
      <outcome id="CAPTCHA_REQUIRED">status pending; wait for the person</outcome>
      <outcome id="BLOCKED_BY_CAPTCHA">timeout, failure, or the end of the list; run status blocked; classification captcha_unresolved</outcome>
    </outcomes>
  </resolveCaptcha>

  <human-gate>
    <message>Human verification required: complete the anti-bot challenge in the browser, then confirm here.</message>
    <evidence>Snapshot quote before and after; optional screenshot per media.md</evidence>
    <poll>Parent response field length non-zero. For reCAPTCHA that field is textarea[name=g-recaptcha-response]. Do not poll #recaptcha-token inside the bframe.</poll>
    <timeout>witness.config.json captcha.behavior.timeoutSeconds</timeout>
  </human-gate>

  <security-oracle>
    <doc-ref id="turnstile-server-validation"/>
    <scenario token="valid" expect="operation allowed when server validates token"/>
    <scenario token="missing" expect="operation refused"/>
    <scenario token="invalid" expect="operation refused"/>
    <scenario token="expired" expect="operation refused"/>
    <scenario token="reuse" expect="operation refused"/>
    <rule>The oracle tests the server. The valid token comes from the policy order, in practice test_keys. The other scenarios send a deliberately missing, invalid, expired, or reused token to the app's own endpoint. None of them resolves a gate, and none keeps a token value.</rule>
    <regression>Widget displayed but API accepts request without valid server-side verification: classification security_regression</regression>
    <flow-oracle>steps.*.oracle.captcha expectProtection tokenScenario serverMustValidate</flow-oracle>
  </security-oracle>

  <rules>
    <rule id="policy-decides">The environment policy sets the strategy order. The agent never chooses, adds, or widens one.</rule>
    <rule id="no-puzzle-solving">No vision, tile click, coordinate, audio, reload, or Verify press on a challenge.</rule>
    <rule id="no-secrets">No solver key and no token value in captcha-state, flow JSON, a feature, config, a report, a log, or a prompt.</rule>
    <rule id="readonly">On readonly production, do not purchase, delete, or publish.</rule>
    <rule id="evidence">A pass in result.json still requires snapshot evidence.</rule>
  </rules>

  <config-keys>
    <key name="captcha.environments.{env}.strategies" enum="test_keys|solver_service|human|block" type="ordered list"/>
    <key name="captcha.environments.{env}.solverService.domains" type="list of domains"/>
    <key name="captcha.environments.{env}.solverService.vaultRef" type="vault://... reference, never a key"/>
    <key name="captcha.environments.{env}.solverService.costLimit.perResolution" type="number, USD"/>
    <key name="captcha.environments.{env}.solverService.costLimit.perDay" type="number, USD"/>
    <key name="captcha.environments.{env}.solverService.maxAttempts" type="integer"/>
    <key name="captcha.environments.{env}.solverService.timeoutSeconds" type="integer"/>
    <key name="captcha.behavior.timeoutSeconds" type="integer" default="120">Human gate wait.</key>
    <removed>captcha.solver.provider, captcha.solver.apiKey, captcha.solver.silentBypass, captcha.behavior.maxSolveAttempts, captcha.behavior.storeTokens. If a config still carries them, ignore them and tell the person.</removed>
  </config-keys>
</manual>
