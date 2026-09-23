<html>
<body>
<!--StartFragment--><h1 data-section-id="p981z" dir="auto" data-start="0" data-end="66" class="PDq2pG_selectionAnchorContainer">Welcome to the DENR-EMB-7 Central Visayas AQMS Live Tracker Wiki<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h1>
<blockquote data-start="68" data-end="217">
<p dir="auto" data-start="70" data-end="217"><strong data-start="70" data-end="217">Technical documentation and engineering reference for the DENR-EMB-7 Central Visayas Ambient Air Quality Monitoring System (AQMS) Live Tracker.</strong></p>
</blockquote>
<hr data-start="219" data-end="222">
<h2 data-section-id="v7scl5" dir="auto" data-start="224" data-end="238">1. Overview</h2>
<p dir="auto" data-start="240" data-end="434">The <strong data-start="244" data-end="292">DENR-EMB-7 Central Visayas AQMS Live Tracker</strong> is a web-based air quality monitoring and visualization system developed for the <strong data-start="374" data-end="433">Environmental Management Bureau – Region 7 (DENR-EMB-7)</strong>.</p>
<p dir="auto" data-start="436" data-end="563">The system brings together authorized ambient air-quality monitoring records and presents them through a unified interface for:</p>
<ul data-start="565" data-end="799">
<li data-section-id="1yqxox8" data-start="565" data-end="609">
monitoring current air-quality conditions;
</li>
<li data-section-id="1crl2uc" data-start="610" data-end="646">
reviewing historical observations;
</li>
<li data-section-id="90tt8r" data-start="647" data-end="678">
visualizing pollutant trends;
</li>
<li data-section-id="1dme4vn" data-start="679" data-end="712">
comparing monitoring locations;
</li>
<li data-section-id="15yz9an" data-start="713" data-end="750">
presenting AQI classifications; and
</li>
<li data-section-id="td36l" data-start="751" data-end="799">
managing controlled AQMS data-access requests.
</li>
</ul>
<p dir="auto" data-start="801" data-end="968">The application is designed around <strong data-start="836" data-end="896">actual monitoring records and existing data integrations</strong>. It does not replace source data with generated or sample measurements.</p>
<hr data-start="970" data-end="973">
<h1 data-section-id="jgdtg5" dir="auto" data-start="975" data-end="992">2. System Scope</h1>
<p dir="auto" data-start="994" data-end="1060">The application is organized into two distinct monitoring domains.</p>
<h3 data-section-id="samicn" dir="auto" data-start="1062" data-end="1087">Continuous Monitoring</h3>
<p dir="auto" data-start="1089" data-end="1195">Continuous monitoring represents data originating from continuous ambient air-quality monitoring stations.</p>
<p dir="auto" data-start="1197" data-end="1226">Primary measurements include:</p>
<ul data-start="1228" data-end="1327">
<li data-section-id="175tzuk" data-start="1228" data-end="1235">
PM2.5
</li>
<li data-section-id="1j4aitw" data-start="1236" data-end="1242">
PM10
</li>
<li data-section-id="1kxc2u1" data-start="1243" data-end="1266">
monitoring timestamps
</li>
<li data-section-id="1for6ir" data-start="1267" data-end="1306">
station-based historical observations
</li>
<li data-section-id="8hone0" data-start="1307" data-end="1327">
air-quality trends
</li>
</ul>
<h3 data-section-id="vm1k0e" dir="auto" data-start="1329" data-end="1354">Manual LGU Monitoring</h3>
<p dir="auto" data-start="1356" data-end="1452">Manual LGU Monitoring represents records submitted through participating Local Government Units.</p>
<p dir="auto" data-start="1454" data-end="1483">Supported parameters include:</p>
<ul data-start="1485" data-end="1606">
<li data-section-id="1j4aitw" data-start="1485" data-end="1491">
PM10
</li>
<li data-section-id="1o4rq7" data-start="1492" data-end="1497">
TSP
</li>
<li data-section-id="dv9blv" data-start="1498" data-end="1516">
monitoring dates
</li>
<li data-section-id="ej0z7s" data-start="1517" data-end="1543">
LGU/location information
</li>
<li data-section-id="ht12bf" data-start="1544" data-end="1606">
corresponding AQI classifications and remarks where provided
</li>
</ul>
<p dir="auto" data-start="1608" data-end="1758">The two domains remain <strong data-start="1631" data-end="1653">logically separate</strong>. Similar user-interface patterns may be shared, but records are not substituted between the two systems.</p>
<hr data-start="1760" data-end="1763">
<h1 data-section-id="p1fjdg" dir="auto" data-start="1765" data-end="1794">3. Application Architecture</h1>
<p dir="auto" data-start="1796" data-end="1877">At a high level, the application can be understood as the following architecture:</p>
<pre class="overflow-visible! px-0!" data-start="1879" data-end="3092"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>┌──────────────────────────────────────────────┐
│                 Presentation                 │
│                                              │
│ Dashboard • Charts • Tables • Maps • Forms  │
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│              Application Logic               │
│                                              │
│ Monitoring • Trends • AQI • Comparison       │
│ Ranking • History • Data Access              │
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│             Data Integration Layer           │
│                                              │
│ Google Sheets • Google Apps Script           │
│ ArcGIS / Mapping Services                    │
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│             Authorized Data Sources           │
│                                              │
│ Continuous Monitoring Records                │
│ Manual LGU Monitoring Records                │
└──────────────────────────────────────────────┘</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="3094" data-end="3258">The architecture is intentionally integration-oriented: the dashboard consumes existing authorized sources rather than maintaining an independent duplicate dataset.</p>
<hr data-start="3260" data-end="3263">
<h1 data-section-id="7ivozy" dir="auto" data-start="3265" data-end="3282">4. Core Modules</h1>
<h2 data-section-id="1io45s1" dir="auto" data-start="3284" data-end="3296">Dashboard</h2>
<p dir="auto" data-start="3298" data-end="3444">Provides the primary user-facing AQMS interface, including monitoring summaries, air-quality indicators, trends, maps, and historical information.</p>
<h2 data-section-id="7pu99g" dir="auto" data-start="3446" data-end="3470">Continuous Monitoring</h2>
<p dir="auto" data-start="3472" data-end="3533">Handles continuous station measurements and pollutant trends.</p>
<h2 data-section-id="18xb959" dir="auto" data-start="3535" data-end="3559">Manual LGU Monitoring</h2>
<p dir="auto" data-start="3561" data-end="3648">Handles manually submitted LGU observations independently from continuous station data.</p>
<h2 data-section-id="opj1d2" dir="auto" data-start="3650" data-end="3670">AQI Visualization</h2>
<p dir="auto" data-start="3672" data-end="3740">Provides consistent AQI category presentation throughout the system.</p>
<p dir="auto" data-start="3742" data-end="3763">Supported categories:</p>
<div dir="auto" class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
Category | AQI Range
-- | --
😊 GOOD | 1–50
😐 FAIR | 51–100
😟 UNHEALTHY FOR SENSITIVE GROUPS | 101–150
☹️ VERY UNHEALTHY | 151–200
😨 ACUTELY UNHEALTHY | 201–300
😡 EMERGENCY | 301–500

</div></div>
<h2 data-section-id="155h711" dir="auto" data-start="3984" data-end="4008">Historical Monitoring</h2>
<p dir="auto" data-start="4010" data-end="4135">Provides historical observation and trend views using the actual timestamps and measurements contained in the source records.</p>
<h2 data-section-id="14686cf" dir="auto" data-start="4137" data-end="4166">LGU Comparison and Ranking</h2>
<p dir="auto" data-start="4168" data-end="4302">Provides parameter-specific comparisons between actual LGU observations without substituting values from unrelated monitoring sources.</p>
<h2 data-section-id="rh9beq" dir="auto" data-start="4304" data-end="4329">Data Access Management</h2>
<p dir="auto" data-start="4331" data-end="4482">Provides a controlled workflow for requesting AQMS data exports, including request-letter submission, review, approval, and authorized export handling.</p>
<h2 data-section-id="1mkxmq3" dir="auto" data-start="4484" data-end="4501">Administration</h2>
<p dir="auto" data-start="4503" data-end="4596">Provides administrative request management and controlled access to data-request information.</p>
<hr data-start="4598" data-end="4601">
<h1 data-section-id="12cvoov" dir="auto" data-start="4603" data-end="4617">5. Data Flow</h1>
<p dir="auto" data-start="4619" data-end="4644">The general data flow is:</p>
<pre class="overflow-visible! px-0!" data-start="4646" data-end="5326"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                AUTHORIZED SOURCES
                       │
          ┌────────────┴────────────┐
          │                         │
          ▼                         ▼
 Continuous Monitoring       Manual LGU Monitoring
          │                         │
          └────────────┬────────────┘
                       │
                       ▼
                Application Logic
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
      Tables         Charts          Maps
        │              │              │
        └──────────────┼──────────────┘
                       ▼
                 AQMS Dashboard</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="5328" data-end="5483">Data transformations are performed only where required for presentation, classification, filtering, or visualization. Source measurements remain unchanged.</p>
<hr data-start="5485" data-end="5488">
<h1 data-section-id="1bpc53e" dir="auto" data-start="5490" data-end="5520">6. AQI Presentation Standard</h1>
<p dir="auto" data-start="5522" data-end="5592">AQI classifications are presented consistently across the application.</p>
<pre class="overflow-visible! px-0!" data-start="5594" data-end="5738"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>GOOD
1–50

FAIR
51–100

UNHEALTHY FOR SENSITIVE GROUPS
101–150

VERY UNHEALTHY
151–200

ACUTELY UNHEALTHY
201–300

EMERGENCY
301–500</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="5740" data-end="5824">The same classification scheme is used across relevant dashboard components such as:</p>
<ul data-start="5826" data-end="5939">
<li data-section-id="12ny15e" data-start="5826" data-end="5843">
latest results;
</li>
<li data-section-id="jbktr9" data-start="5844" data-end="5864">
monitoring trends;
</li>
<li data-section-id="1uaelas" data-start="5865" data-end="5884">
comparison views;
</li>
<li data-section-id="ynkfcr" data-start="5885" data-end="5901">
ranking views;
</li>
<li data-section-id="18rt4ug" data-start="5902" data-end="5919">
AQI guides; and
</li>
<li data-section-id="s3rkqv" data-start="5920" data-end="5939">
advisory outputs.
</li>
</ul>
<hr data-start="5941" data-end="5944">
<h1 data-section-id="fhel3d" dir="auto" data-start="5946" data-end="5973">7. Development Principles</h1>
<p dir="auto" data-start="5975" data-end="6029">The project follows several implementation principles.</p>
<h3 data-section-id="aw9rx8" dir="auto" data-start="6031" data-end="6051">Source Integrity</h3>
<p dir="auto" data-start="6053" data-end="6106">Actual monitoring records remain the source of truth.</p>
<h3 data-section-id="dhty90" dir="auto" data-start="6108" data-end="6138">Separation of Data Domains</h3>
<p dir="auto" data-start="6140" data-end="6270">Continuous Monitoring and Manual LGU Monitoring are independent data domains and must not be silently substituted for one another.</p>
<h3 data-section-id="5vfoif" dir="auto" data-start="6272" data-end="6302">No Fabricated Measurements</h3>
<p dir="auto" data-start="6304" data-end="6445">The application must not generate measurements, artificial historical points, or fallback records that appear to be actual AQMS observations.</p>
<h3 data-section-id="iuj4aw" dir="auto" data-start="6447" data-end="6481">Preserve Existing Integrations</h3>
<p dir="auto" data-start="6483" data-end="6623">Existing Google Sheets, Apps Script, mapping, and application integrations should be modified surgically rather than replaced unnecessarily.</p>
<h3 data-section-id="2gjt5v" dir="auto" data-start="6625" data-end="6651">Security by Separation</h3>
<p dir="auto" data-start="6653" data-end="6782">Administrative operations, data-access requests, and protected files must remain behind the appropriate authorization mechanisms.</p>
<hr data-start="6784" data-end="6787">
<h1 data-section-id="1qaa4ru" dir="auto" data-start="6789" data-end="6815">8. Technology Components</h1>
<p dir="auto" data-start="6817" data-end="6880">The project is composed of several interoperating technologies:</p>
<pre class="overflow-visible! px-0!" data-start="6882" data-end="7117"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Frontend
├── HTML
├── CSS
└── JavaScript

Backend / Services
└── Google Apps Script

Data
└── Google Sheets / Authorized AQMS Sources

Mapping
└── ArcGIS-based services

Administration
└── Google Apps Script Admin Interface</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="7119" data-end="7122">
<h1 data-section-id="4k6nwm" dir="auto" data-start="7124" data-end="7149">9. Repository Structure</h1>
<p dir="auto" data-start="7151" data-end="7185">A simplified project structure is:</p>
<pre class="overflow-visible! px-0!" data-start="7187" data-end="7421"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>DENR-EMB-7-Central-Visayas-AQMS-Live-Tracker/
│
├── index.html
├── admin.html
├── Code.gs
│
├── assets/
│   ├── logos
│   ├── backgrounds
│   └── interface resources
│
└── documentation/
    └── wiki / technical references</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="7423" data-end="7491">The exact repository contents may evolve as the system is developed.</p>
<hr data-start="7493" data-end="7496">
<h1 data-section-id="snf9yz" dir="auto" data-start="7498" data-end="7517">10. Documentation</h1>
<p dir="auto" data-start="7519" data-end="7591">This wiki is intended to become the technical reference for the project.</p>
<p dir="auto" data-start="7593" data-end="7628">Recommended documentation sections:</p>
<pre class="overflow-visible! px-0!" data-start="7630" data-end="7945"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Wiki
├── Home
├── System Architecture
├── Data Sources
├── Continuous Monitoring
├── Manual LGU Monitoring
├── AQI Classification
├── Dashboard Components
├── Data Access Workflow
├── Administration
├── Configuration
├── Development Guide
├── Troubleshooting
├── Security
├── Changelog
└── Release Notes</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="7947" data-end="7950">
<h1 data-section-id="bvtlma" dir="auto" data-start="7952" data-end="7976">11. Release Management</h1>
<p dir="auto" data-start="7978" data-end="8037">Changes to the application should be documented by version.</p>
<p dir="auto" data-start="8039" data-end="8068">Each release should identify:</p>
<pre class="overflow-visible! px-0!" data-start="8070" data-end="8136"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Version
Date
Added
Changed
Fixed
Security
Known Issues</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="8138" data-end="8230">This makes it possible to trace changes between deployed versions and development revisions.</p>
<hr data-start="8232" data-end="8235">
<h1 data-section-id="1ctji3u" dir="auto" data-start="8237" data-end="8257">12. Project Status</h1>
<p dir="auto" data-start="8259" data-end="8462">The AQMS Live Tracker is an actively maintained application. The wiki should be treated as the technical documentation layer for developers, administrators, maintainers, and authorized project personnel.</p>
<p dir="auto" data-start="8464" data-end="8613">For implementation-specific information, refer to the relevant wiki section rather than modifying production behavior without documenting the change.</p>
<hr data-start="8615" data-end="8618">
<h2 data-section-id="1id6cow" dir="auto" data-start="8620" data-end="8649">DENR-EMB-7 Central Visayas</h2>
<p dir="auto" data-start="8651" data-end="8757"><strong data-start="8651" data-end="8697">Environmental Management Bureau – Region 7</strong><br data-start="8697" data-end="8700">
<strong data-start="8700" data-end="8757">Central Visayas Ambient Air Quality Monitoring System</strong></p>
<blockquote data-start="8759" data-end="8827" data-is-only-node="">
<p dir="auto" data-start="8761" data-end="8827"><strong data-start="8761" data-end="8827">AQMS Live Tracker — Technical Documentation &amp; Engineering Wiki</strong></p></blockquote><!--EndFragment-->
</body>
</html>