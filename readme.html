<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Week 4 | OpenStack Cloud Log Analysis</title>
  <style>
    :root {
      --ink: #18313a;
      --muted: #50666e;
      --accent: #276e76;
      --line: #d7e2e3;
      --paper: #fff;
      --bg: #f0f5f4;
      --warn-bg: #faf6ed;
      --warn-bd: #b68742;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      background: var(--bg);
      font: 16px/1.65 system-ui, -apple-system, sans-serif;
      color: var(--ink);
    }
    main {
      max-width: 1020px;
      margin: auto;
      padding: 32px 22px 64px;
    }
    header, section {
      background: var(--paper);
      border: 1px solid var(--line);
      border-radius: 12px;
      padding: 28px;
      margin-bottom: 18px;
    }
    header {
      background: #183b43;
      color: #fff;
      border: none;
      padding: 36px;
    }
    header p { color: #d2e5e5; margin: 10px 0 0; }
    h1 {
      font-size: clamp(28px, 5vw, 42px);
      line-height: 1.15;
      margin: 12px 0;
    }
    h2 {
      font-size: 24px;
      line-height: 1.3;
      margin: 0 0 12px;
    }
    h3 { font-size: 17px; margin: 16px 0 6px; }
    p, li { margin: 8px 0; }
    ol, ul { padding-left: 22px; }
    small, .kicker {
      font-size: 12px;
      letter-spacing: .11em;
      text-transform: uppercase;
      font-weight: 700;
    }
    .kicker { color: var(--accent); }
    nav {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      margin-top: 22px;
    }
    nav a {
      color: #fff;
      text-decoration: underline;
      text-underline-offset: 4px;
    }
    .stats {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
      margin: 20px 0;
    }
    .stats div {
      background: #eaf3f2;
      border-radius: 8px;
      padding: 16px;
    }
    .stats b {
      font-size: 26px;
      display: block;
      line-height: 1.2;
      color: #183b43;
    }
    .stats span {
      font-size: 13px;
      color: var(--muted);
    }
    figure { margin: 18px 0; }
    .chart-box {
      background: #f9fcfc;
      border: 1px solid var(--line);
      border-radius: 10px;
      padding: 14px;
      overflow-x: auto;
    }
    svg { width: 100%; height: auto; display: block; min-width: 640px; }
    figcaption {
      font-size: 14px;
      color: var(--muted);
      margin-top: 8px;
    }
    .notice {
      border-left: 4px solid var(--warn-bd);
      padding: 12px 16px;
      background: var(--warn-bg);
      border-radius: 0 8px 8px 0;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 14px;
    }
    th, td {
      text-align: left;
      padding: 10px 9px;
      border-bottom: 1px solid var(--line);
      vertical-align: top;
    }
    th { background: #eaf3f2; }
    .scroll { overflow-x: auto; }
    a { color: var(--accent); overflow-wrap: anywhere; }
    code {
      background: #edf2f2;
      padding: 2px 5px;
      border-radius: 4px;
      font-size: 0.9em;
    }
    footer {
      font-size: 13px;
      color: var(--muted);
      text-align: center;
      margin-top: 24px;
    }
    @media (max-width: 680px) {
      main { padding: 12px; }
      header, section { padding: 19px; }
      .stats { grid-template-columns: 1fr 1fr; }
    }
  </style>
</head>
<body>
  <main>
    <header>
      <small>EEB310 · Operating Systems · Topic 1 / Week 4</small>
      <h1>Investigating OpenStack cloud behavior through system log analysis</h1>
      <p>Dataset pipeline, service &amp; instance correlation, anomaly labeling workflow, and operational limitations</p>
      <nav>
        <a href="#methods">Methodology</a>
        <a href="#results">Results &amp; Visuals</a>
        <a href="#discussion">OS Interpretation</a>
        <a href="#limits">Limitations</a>
        <a href="#reproduce">Reproducibility</a>
      </nav>
    </header>

    <section>
      <div class="kicker">01 / Study scope</div>
      <h2>Overview and research questions</h2>
      <p>
        Extending Week 3's single-host Linux message analysis to a multi-service cloud platform, this study examines <strong>OpenStack</strong> infrastructure logs from the <code>logpai/loghub</code> repository (<code>OpenStack</code>). Unlike single-node OS logs, OpenStack coordinates compute, networking, and storage across distributed services and virtual machine instances. This report addresses two research questions:
      </p>
      <ol>
        <li>How are OpenStack log records structured across timestamps, PIDs, severity levels, service components, contexts, and VM <code>InstanceId</code> tags?</li>
        <li>How can normal execution logs (<code>openstack_normal1.log</code>, <code>openstack_normal2.log</code>) and failure-injected logs (<code>openstack_abnormal.log</code>) be correlated with <code>abnormal_label.txt</code> to isolate anomalous VM instances?</li>
      </ol>

      <div class="stats">
        <div><b>207,820</b><span>Loghub OpenStack total lines (58.61 MiB)</span></div>
        <div><b>43 / 48</b><span>Templates (Loghub-2k / Loghub-2.0)</span></div>
        <div><b>4</b><span>Target source files (3 logs + label)</span></div>
        <div><b>[RUN PY]</b><span>Subset counts via <code>final.py</code></span></div>
      </div>

      <p class="notice">
        <strong>Scope &amp; Data Note:</strong> Dataset scale (207,820 lines; 43 templates in Loghub-2k and 48 in Loghub-2.0) comes from Loghub documentation. Exact line counts, time spans, component distributions, and labeled abnormal instance counts from your local <code>data/</code> run of <code>final.py</code> are marked with <code>[RUN PY]</code> until populated from your executed output.
      </p>
    </section>

    <section id="methods">
      <div class="kicker">02 / Data and methodology</div>
      <h2>Dataset preparation and parsing pipeline</h2>
      <p>
        The <code>logpai/loghub/tree/master/OpenStack</code> dataset is generated on CloudLab and provides both normal operation logs and failure-injected abnormal logs alongside ground-truth anomaly labels. In <code>final.py</code>, the pipeline checks <code>data/</code> for the full files (<code>openstack_normal1.log</code>, <code>openstack_normal2.log</code>, <code>openstack_abnormal.log</code>, and <code>abnormal_label.txt</code>); if the full log files are absent, it falls back to downloading <code>OpenStack_2k.log</code> from GitHub raw content to verify schema parsing.
      </p>

      <div class="scroll">
        <table>
          <thead>
            <tr>
              <th>Field / Artifact</th>
              <th>Extraction Rule in <code>final.py</code></th>
              <th>Role in OS &amp; Cloud Analysis</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><code>LogFile</code> (optional)</td>
              <td>Optional leading non-whitespace token (<code>^\S+\s+</code>)</td>
              <td>Distinguishes merged or prefixed log files when present.</td>
            </tr>
            <tr>
              <td><code>Date</code>, <code>Time</code> → <code>Timestamp</code></td>
              <td><code>YYYY-MM-DD</code> + <code>HH:MM:SS.mmm</code> parsed via <code>pd.to_datetime</code></td>
              <td>Establishes event ordering, sampling window, and total duration.</td>
            </tr>
            <tr>
              <td><code>PID</code></td>
              <td>Integer process ID converted via <code>pd.to_numeric</code></td>
              <td>Tracks OS-level worker/daemon processes emitting service messages.</td>
            </tr>
            <tr>
              <td><code>Level</code></td>
              <td>Uppercase token (e.g., <code>INFO</code>, <code>WARN</code>, <code>ERROR</code>)</td>
              <td>Separates routine operational chatter from warnings or faults.</td>
            </tr>
            <tr>
              <td><code>Component</code> &amp; <code>[Context]</code></td>
              <td>Service name + bracketed request/context metadata</td>
              <td>Identifies OpenStack subsystems (e.g., Nova compute/API, Neutron, Cinder) and execution context.</td>
            </tr>
            <tr>
              <td><code>Content</code> &amp; <code>InstanceId</code></td>
              <td>Regex <code>\[instance:\s*([0-9a-fA-F-]+)\]</code> on <code>Content</code></td>
              <td>Links distributed log lines to a specific VM instance for anomaly matching.</td>
            </tr>
            <tr>
              <td><code>abnormal_label.txt</code></td>
              <td>Line-by-line list of failure-injected Instance IDs</td>
              <td>Provides ground-truth anomalous VM identifiers for evaluating fault detection.</td>
            </tr>
          </tbody>
        </table>
      </div>

      <p>
        <strong>Exploratory Screening Rule:</strong> Rather than treating every error line as a system-wide outage, candidate fault investigation in OpenStack pairs <code>InstanceId</code> extraction with <code>abnormal_label.txt</code> lookup, while monitoring <code>Level</code> distribution and unmatched lines (<code>unmatched_lines</code>) to catch parser edge cases (such as multi-line tracebacks or blank lines).
      </p>
    </section>

    <section id="results">
      <div class="kicker">03 / Experimental analysis</div>
      <h2>Pipeline architecture and diagnostic views</h2>

      <figure>
        <div class="chart-box">
          <svg viewBox="0 0 860 230" role="img" aria-label="OpenStack log ingestion, parsing, and anomaly correlation workflow">
            <defs>
              <marker id="arr" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
                <path d="M 0 0 L 10 5 L 0 10 z" fill="#183b43"/>
              </marker>
            </defs>

            <text x="430" y="24" text-anchor="middle" font-size="13.5" font-weight="700" fill="#18313a">
              OpenStack Log Ingestion &amp; Instance-Level Anomaly Correlation (final.py)
            </text>

            <!-- Stage 1 -->
            <rect x="20" y="48" width="180" height="72" rx="8" fill="#eaf3f2" stroke="#276e76" stroke-width="1.5"/>
            <text x="110" y="72" text-anchor="middle" font-size="12" font-weight="700" fill="#18313a">1. Dataset Source</text>
            <text x="110" y="91" text-anchor="middle" font-size="11" fill="#50666e">Full: normal1/2 + abnormal</text>
            <text x="110" y="107" text-anchor="middle" font-size="11" fill="#50666e">Fallback: OpenStack_2k.log</text>

            <!-- Stage 2 -->
            <rect x="235" y="48" width="190" height="72" rx="8" fill="#eaf3f2" stroke="#276e76" stroke-width="1.5"/>
            <text x="330" y="72" text-anchor="middle" font-size="12" font-weight="700" fill="#18313a">2. Regex Schema Parser</text>
            <text x="330" y="91" text-anchor="middle" font-size="11" fill="#50666e">Date, Time, PID, Level,</text>
            <text x="330" y="107" text-anchor="middle" font-size="11" fill="#50666e">Component, [Context], Content</text>

            <!-- Stage 3 -->
            <rect x="460" y="48" width="185" height="72" rx="8" fill="#eaf3f2" stroke="#276e76" stroke-width="1.5"/>
            <text x="552" y="72" text-anchor="middle" font-size="12" font-weight="700" fill="#18313a">3. Feature &amp; Type Audit</text>
            <text x="552" y="91" text-anchor="middle" font-size="11" fill="#50666e">Timestamp + numeric PID</text>
            <text x="552" y="107" text-anchor="middle" font-size="11" fill="#50666e">Extract [instance: &lt;UUID&gt;]</text>

            <!-- Stage 4 -->
            <rect x="680" y="48" width="160" height="72" rx="8" fill="#183b43"/>
            <text x="760" y="72" text-anchor="middle" font-size="12" font-weight="700" fill="#fff">4. Validation Output</text>
            <text x="760" y="91" text-anchor="middle" font-size="11" fill="#d2e5e5">Schema &amp; null audit</text>
            <text x="760" y="107" text-anchor="middle" font-size="11" fill="#d2e5e5">week1_parsed_preview.csv</text>

            <!-- Label Box -->
            <rect x="460" y="146" width="380" height="58" rx="8" fill="#faf6ed" stroke="#b68742" stroke-width="1.5"/>
            <text x="650" y="170" text-anchor="middle" font-size="12" font-weight="700" fill="#18313a">
              Ground-Truth Cross-Check: abnormal_label.txt
            </text>
            <text x="650" y="189" text-anchor="middle" font-size="11" fill="#50666e">
              Matches failure-injected Instance IDs against parsed records with non-null InstanceId
            </text>

            <line x1="200" y1="84" x2="233" y2="84" stroke="#183b43" stroke-width="1.6" marker-end="url(#arr)"/>
            <line x1="425" y1="84" x2="458" y2="84" stroke="#183b43" stroke-width="1.6" marker-end="url(#arr)"/>
            <line x1="645" y1="84" x2="678" y2="84" stroke="#183b43" stroke-width="1.6" marker-end="url(#arr)"/>
            <line x1="552" y1="120" x2="552" y2="144" stroke="#b68742" stroke-width="1.6" stroke-dasharray="4,3" marker-end="url(#arr)"/>
          </svg>
        </div>
        <figcaption>Figure 1. End-to-end parsing and anomaly-labeling workflow implemented in <code>final.py</code> for Loghub OpenStack logs.</figcaption>
      </figure>

      <p>
        <strong>Finding (Pipeline &amp; Telemetry Granularity):</strong> Unlike Linux <code>/var/log/messages</code> records where severity may appear as <code>combo</code> in subsets, OpenStack logs explicitly separate process IDs, log levels, service <code>Component</code> names, bracketed <code>[Context]</code> fields, and VM <code>[instance: ...]</code> identifiers inside <code>Content</code>. Because <code>InstanceId</code> only appears on VM-scoped operations, records without an <code>[instance: ...]</code> tag represent host-, scheduler-, or API-level control-plane activity rather than missing data.
      </p>
    </section>

    <section id="discussion">
      <div class="kicker">04 / OS interpretation</div>
      <h2>Cloud orchestration vs. single-host OS behavior</h2>
      <p>
        In an operating system course, comparing Linux system logs (Week 3) with OpenStack logs (Week 4) highlights how virtualization and cloud control planes layer distributed workflows over host kernels. A single user action—such as provisioning, migrating, or terminating a virtual machine—spans multiple OpenStack services and host OS processes, meaning a fault in a compute node, network agent, or storage backend can manifest as an instance-specific failure or cross-component delay.
      </p>
      <p>
        <strong>Practical Takeaway:</strong> Analyzing <code>openstack_abnormal.log</code> alongside <code>abnormal_label.txt</code> teaches engineers to separate <em>noisy control-plane events</em> from <em>failure-injected VM lifecycles</em>, preventing false alarms when routine background polling or non-target instances log warnings.
      </p>
    </section>

    <section id="limits">
      <div class="kicker">05 / Limitations</div>
      <h2>Threats to validity and dataset caveats</h2>
      <ul>
        <li><strong>Sample vs. Full Corpus Gap:</strong> Running only on <code>OpenStack_2k.log</code> gives a quick schema check, whereas failure-injection analysis requires the full normal/abnormal log files and <code>abnormal_label.txt</code>.</li>
        <li><strong>Unmatched or Multi-Line Records:</strong> Single-line regex matching (<code>LOG_PATTERN</code>) records non-matching lines in <code>unmatched_lines</code>; stack traces or formatted blocks without the expected header layout will not match unless pre-handled.</li>
        <li><strong>Context &amp; Instance Coverage:</strong> Not every log line carries an <code>[instance: ...]</code> tag, so instance-level label matching does not directly cover pure infrastructure or API-only lines.</li>
      </ul>
    </section>

    <section id="reproduce">
      <div class="kicker">06 / Reproducibility</div>
      <h2>How to run and fill in local metrics</h2>
      <ol>
        <li>Obtain the OpenStack dataset files from <code>https://github.com/logpai/loghub/tree/master/OpenStack</code> (and its linked Zenodo archive for full files) and place them under <code>data/</code>.</li>
        <li>Run <code>python final.py</code> to print the schema summary, check <code>abnormal_label.txt</code>, and export <code>data/week1_parsed_preview.csv</code>.</li>
        <li>Record your exact parsed line count, time span, top components, log levels, and matched abnormal instance count in your group presentation notes.</li>
      </ol>
    </section>

    <footer>EEB310 · Operating Systems · Topic 1 / Week 4 — Loghub OpenStack Log Analysis</footer>
  </main>
</body>
</html>
