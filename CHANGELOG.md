## 9.4.0 (2026-12-07)

### 🚀 Features

- **analytics:** SLO replay core for sli analyze
- **cli:** sli analyze replays an SLI and its SLO from stored data
- **cli,corpus,util:** help demo-users and the people-only person-account commands (#2030, #2027)
- **cli,session-core:** demo users — provision, teardown, list and the 72 h sweep (#2028, #2029)
- **client:** flow-map cards sized to their content, heights pulled toward neighbours
- **client:** person user accounts and the basic-auth sign-in gate
- **client,corpus:** collapse a flow-map group into one card, its edges merged and counted
- **client,corpus:** kpi tile kind — today against yesterday and last week, judged in words
- **client,session-core:** kpi tiles for SLOs — compliance against the target
- **client,session-core:** sli queries show ratio SLIs in percent
- **mcp:** sli_analyze tool, help slis and lexicon for sli analyze
- **presentations:** double-click a service in the mockup to open its details drawer
- **presentations:** list every objective in the mockup's details drawer
- **presentations:** lead the mockup's scope buttons with the area, then the owner
- **session-core:** SLI group reads and the analysis request in the analytics contract
- **ui:** Explore's Open… and workspace lists show the most recently changed first; titles open
- **ui:** SLIs page — how an SLI is calculated and how its SLO evaluates it
- **ui:** name the page and tenant in the browser tab title

### 🩹 Fixes

- **cli:** accept not_equals in SLI filters and list it in the help
- **client:** custom dropdown options with a comma survive build and describe
- **client:** kpi tiles read the last 24 h against the 24 h before
- **client:** drop a leading * from ASM monitor names in asm-to-synthetics
- **client:** drop every * of an ASM monitor name in asm-to-synthetics
- **client,cli:** demo login URL is the tenant sign-in page
- **deps:** clear bun audit (cross-spawn, minimatch, glob, react-router)
- **harness:** seed-logs reads log query's ISO timestamps
- **ui:** mark an SLI group the platform reports a problem with by a red dot

### 💅 Refactors

- **mcp,corpus,cli:** tenant survey is for people, not agents

### 📖 Documentation

- map of the agentic dx-do dashboard set for 9.3.0
- the prompt behind the 9.3.0 dashboard-set map
- **cli,corpus:** a Power User demo agent cannot delete the log metrics it creates
- **cli,corpus:** one SLI group for twin deployments, and when to keep them apart
- **corpus:** hourly response-time averages route to metric_roll_up again
- **corpus:** KPI tiles are for SLOs; SLIs without an SLO stay graphs
- **corpus:** monitor-name punctuation in synthetics metric paths
- **corpus,client:** offer SLO tiles in the dashboard cookbooks; ${name:text} in a tile's service
- **presentations:** check in the operationalizing-services mockup and serve it locally
- **presentations:** reconcile the operationalizing-services outline with the deck
- **presentations:** agent guide for the operationalizing-services deck and mockup
- **presentations:** add CMDB mapping to the operationalizing-services outline
- **presentations:** re-read the deck before publishing it
- **sli:** how SLI ops compute from raw metrics, measured on planted gauges
- **sli:** an SLI of type Health is capped at 100
- **training:** termcaster storyboards become the explore video source
- **training:** log alarms video, outline and storyboard
- **training:** log alarms video, scroll to Configure Thresholds
- **training:** log alarms video cleans up after every capture
- **training:** log metrics video with agentic dx-do, outline and measurements
- **training:** bug 1542 repro storyboard and sender; log metrics video on hold
- **ui:** describe dx-do ui as the dx-do web UI, not a query builder

### ✅ Tests

- **cli:** count sli analyze among the projected sli reads
- **harness:** the SLI-groups case accepts the tenant survey as a route
- **harness:** round S2 — SLO tiles reach the dashboard set
- **service:** poll the diagnostics read in the live property-coverage test

### ❤️ Thank You

- z
- zoobroker

## 9.3.0 (2026-11-23)

### 🚀 Features

- **cli:** dashboard dashboard-search lists every dashboard when searchTerm is left out
- **cli:** odc get file= writes the mapping or metadata to a file for scripts
- **cli:** survey prints a report for people on a terminal (output.format=text)
- **cli,mcp,corpus:** survey host-catalog and host-search, discovery_host_catalog and discovery_host_find
- **cli,session-core:** odc command group — list, get, describe, render
- **cli,session-core:** odc activity — what an integration received and published
- **cli,session-core:** odc export and odc save (mapping-as-code)
- **cli,session-core:** odc duplicate, enable, disable, delete
- **cli,session-core:** odc endpoint and odc send
- **client:** legacy name and path selection, first-class in the dashboard spec
- **client:** OdcService + Zod models for push-based integrations (read + render)
- **client:** OdcService writes and ingest with typed errors
- **client:** path dropdowns, values cut out of metric names
- **client:** WQL (AIOps_Advanced_Query) queries and dropdowns in the dashboard spec
- **client:** dashboard spec carries the dashboard description
- **client:** dashboard build returns design findings; dashboard-bench compare and round 2
- **client:** DXO2 logs links and table row links; alarms and logs tables on the pandemetrikos overview
- **client:** dashboard spec colour and state — reduce, states, thresholds, noData
- **client:** alarm and log tables as dashboard spec panels
- **client:** dashboard links carry a variable under another name
- **client:** dashboard spec schema split by panel kind
- **client:** polystat as a dashboard spec kind
- **client:** entity tables with alarm status as a dashboard spec form
- **client:** flow maps laid out from their edges
- **client,cli:** tenant-survey construct reads — log alerts, parsing rules, EUM alerts, service templates, predictions, tagging rules (TSV-P2)
- **client,cli,corpus:** log alert authoring — create, update, enable/disable, delete, test, backtest and starters
- **client,cli,corpus:** warn when a log alert would alarm all the time
- **client,cli,corpus:** create, copy, edit and delete custom roles
- **client,corpus:** flow maps follow topology and the time picker; duration sums (#1997, #1998)
- **client,corpus,dashboard-bench:** a dedicated page per service by default
- **client,session-core:** DXO2 alarms links filter like a queue
- **client,session-core:** describe old graph panels as timeseries, by Grafana 7.5's own migration
- **dashboard-bench:** set case, coverage lint, survey arms, kept tagged folders (#1840, #1861)
- **dashboard-bench:** set prompt asks for a dedicated page per service
- **dashboards:** canvas spec kind — flow maps with stable value bindings
- **harness:** dashboard-building agent benchmark, round 1 baseline; render fix (#1699, #1830)
- **harness:** --no-survey hides discovery_survey (the #1861 off arm)
- **harness:** survey-bench, the discovery_survey A/B answer cases
- **harness:** read-only DXO2 UI inventory for the tenant survey (TSV-P1)
- **mcp:** odc module — read, render, activity and gated writes
- **mcp:** discovery_scope_footprint — what a service has, before building on it
- **scope:** list_alarms filters by service
- **scope:** survey a service, source, host or k8s cluster (discovery_survey + survey CLI group)
- **scope:** survey maintenance, synthetics and end-user sections; maintenance radius (#1866, #1868)
- **scope:** survey constructs section — applied here and adopted on the tenant
- **session-core:** static ODC mapping analysis (describeMapping) over the JSONata AST
- **session-core:** odc render returns where the documents land
- **session-core:** host lookup — is there anything on <name>?
- **session-core:** tenant survey sections 2-22
- **session-core,cli:** tenant survey in-use signals, HTML/xlsx reports, survey render (TSV-P4)
- **session-core,cli:** survey tenant — alarm processing names in the redacted summary; progress every 5 s
- **session-core,cli,mcp:** survey include=hosts — the host catalog within a scope
- **session-core,cli,mcp:** host search matches part of a name
- **session-core,cli,mcp,corpus:** survey SLOs with their window, direct sub-services' SLIs, log severity per service
- **session-core,cli,mcp,corpus:** survey SLI values in percent and the service's own SLI count
- **session-core,cli,mcp,corpus:** survey tenant foundation — format, section runner, redaction, command
- **session-core,client:** host catalog core — every host-like name with kind and evidence
- **session-core,client,cli,mcp,corpus:** log volume now, a day and a week earlier
- **session-core,mcp,corpus:** SLOs first on dashboard sets, read from the SLI metric store
- **sli:** default skew 60, skew= on create-group/add-sli, sli set-skew
- **util,client,cli,corpus:** service accounts, their tokens, and people-only credential commands

### 🩹 Fixes

- **alerting:** platform coverage asks the store about the last 24 h
- **cli:** show the real build error instead of the playwright inliner's
- **cli:** validation errors in agent, odc and metric commands fail the command
- **cli:** survey and maintenance radius stop skewing command search
- **cli:** survey host-catalog/host-search usage no longer outranks inventorize help
- **cli:** colour follows the CLI's policy in JSON and help listings (#1950, #1954)
- **client:** odc render tells an evaluation error from a syntax error
- **client:** title guard checks only titles AIOps_Metrics sends; describe gives copies plain titles
- **client:** dashboard build reports a plotted min/max over metrics that keep none
- **client:** entity tables sort open alarms first, never-alarmed rows last
- **client:** describe reads dx-do-built panels back inside a section
- **client,cli:** EUM firings reach DXO2 alarms; infer each rule's notification route
- **client,cli,corpus:** log alert every= defaults to the window
- **client,session-core:** auto legends tell series apart by an attribute on some of them
- **dashboard-bench:** see a CLI build whose arguments are quoted
- **odc:** honour a mapped externalId in odc send, describe every write/render field
- **session-core,cli,mcp,corpus:** survey log counts per service.name found in the logs
- **sli:** every sli write leaves out orphaned SLO legs

### 💅 Refactors

- **odc:** rename render, save, describe, endpoint to preview, import, attributes, webhook

### 📖 Documentation

- **benchmarks:** pre-register round 20261121-r1 for #1840 and #1861
- **cli:** EUM triggered alerts are a firing history; Insights rows are predictions
- **corpus:** odc-mappings cookbook and ODC lexicon, routed to the odc group
- **corpus:** odc authoring loop with measured pitfalls, end-to-end agentic run
- **corpus:** dashboard-design cookbook from the design research
- **corpus:** dashboard-sets recipe, every service page with its alarms, entities and logs
- **corpus:** aggregate combines series by metric type; totals of current values need WQL sum
- **corpus:** dashboard-sets — select APM-agent workloads by agent path
- **corpus:** dashboard-design — when a canvas fits, and its binding caveat
- **corpus:** canvas — pick signals that exist under every dropdown value
- **corpus:** short titles for shifted log-volume stats
- **corpus,cli:** log alert troubleshooting, measured on the lab
- **corpus,cli:** tenant survey cookbook, MCP routing and help wording
- **internal:** scope survey findings; retract the cumulative first-point note (#1855, #1839)
- **internal:** pandemetrikos mutual session — conversation, replayable turns and the owner brief
- **internal:** wave-1 measurements and designs for #1859, #1861, #1862, #1866/#1868, #1870, #1872
- **internal:** pandemetrikos mutual session — turn 10 and the skew fix
- **internal:** host catalog findings and the read-only probes
- **odc:** ODC surface design with measured odcconnector API facts
- **odc:** correct two measured claims in the surface design

### ✅ Tests

- **benchmarks:** re-establish survey truth after an argus-tracking pod left
- **cli:** trace e2e reads a 10-minute window
- **cli:** drop a stray duplicate testName key from the survey e2e catalog

### ❤️ Thank You

- z
- zoobroker

## 9.2.1-beta.0 (2026-11-18)

### 🚀 Features

- **cli,session-core:** odc command group — list, get, describe, render
- **cli,session-core:** odc activity — what an integration received and published
- **cli,session-core:** odc export and odc save (mapping-as-code)
- **cli,session-core:** odc duplicate, enable, disable, delete
- **cli,session-core:** odc endpoint and odc send
- **client:** legacy name and path selection, first-class in the dashboard spec
- **client:** OdcService + Zod models for push-based integrations (read + render)
- **client:** OdcService writes and ingest with typed errors
- **client:** path dropdowns, values cut out of metric names
- **client:** WQL (AIOps_Advanced_Query) queries and dropdowns in the dashboard spec
- **client,session-core:** DXO2 alarms links filter like a queue
- **mcp:** odc module — read, render, activity and gated writes
- **session-core:** static ODC mapping analysis (describeMapping) over the JSONata AST
- **session-core:** odc render returns where the documents land

### 🩹 Fixes

- **client:** odc render tells an evaluation error from a syntax error
- **odc:** honour a mapped externalId in odc send, describe every write/render field

### 💅 Refactors

- **odc:** rename render, save, describe, endpoint to preview, import, attributes, webhook

### 📖 Documentation

- **corpus:** odc-mappings cookbook and ODC lexicon, routed to the odc group
- **corpus:** odc authoring loop with measured pitfalls, end-to-end agentic run
- **odc:** ODC surface design with measured odcconnector API facts
- **odc:** correct two measured claims in the surface design

### ❤️ Thank You

- z
- zoobroker

## 9.2.0 (2026-11-18)

### 🚀 Features

- **client,session-core:** adopt an existing dashboard, editing it in place through the spec
- **harness:** nassql-accuracy, the NASSQL first-try measurement
- **mcp:** teach the Metrics-Metadata specifier forms where every agent sees them
- **mcp:** say which columns survive a NASSQL aggregation
- **mcp,client:** NASSQL grounding where every agent sees it; COUNT requires as
- **mcp,session-core:** name the NASSQL metric attribute column form (metric.attr.<name>)
- **session-core:** an unknown NASSQL column comes back with the columns that step can read

### 🩹 Fixes

- **harness:** nassql-accuracy run reads the prompts before checking out --rev
- **session-core:** the unknown-column hint names the step that really lacks the column

### 📖 Documentation

- **corpus:** dashboard routing falls back to the CLI build when dashboard_build is not offered

### ✅ Tests

- **cli:** o2-alert analyze live tests use whichever Pandemetrikos cluster still reports
- **cli:** o2-alert analyze fixture comment states the Pandemetrikos cluster hours
- **cli:** o2-alert analyze live tests replay the Hermes outbox depth specs

### ❤️ Thank You

- zoobroker

## 9.1.0 (2026-11-18)

### 🚀 Features

- alert analyze replays APM alerts against their metrics' data (ALA-P1)
- **alert:** o2-alert analyze replays a platform alert spec within a source
- **cli:** o2-alert enable / disable, one alert or a whole module
- **cli:** sli add-sli types an expression with sliType=, so it can be the availability KPI
- **cli:** dx-do dashboard render, per-panel status and images (DSH-P3)
- **cli:** alert screen — every alert of both families from its status metric
- **cli,mcp:** dashboard build and spec-schema, CLI and MCP (DSH-P3)
- **client:** Grafana surface drift check over DX Dashboards' source maps
- **client:** derive the canvas type surface and report schema drift apart from fixes
- **client:** Canvas panel Zod model with a parity test against the shipped code
- **client:** generated option catalog for every DX Dashboards panel, datasource and plugin
- **client:** AIOps_Metrics panel target model, compiled to dx-do's MM specifier
- **client:** render DX Dashboards headlessly and report each panel's state
- **client:** resolve symbolic option defaults in the Grafana catalog
- **client:** AIOps_Inventory and Elasticsearch panel target models (DSH-P2)
- **client:** dashboard builder core: spec, expand, option index (DSH-P3)
- **client:** dashboard builder examples, published to the lab (DSH-P3)
- **client:** canvas service-map example with an env dropdown (DSH-P3)
- **client:** attribute-first metrics selection and dropdown variables in the dashboard spec (DSH-P3)
- **client:** auto legends that show only what tells a panel's series apart (DSH-P4)
- **client:** dropdowns filled from metric attribute values (DSH-P3)
- **client:** opt-in dashboard sections, laid out by the builder (DSH-P4)
- **client:** dashboard links, declared once and emitted per surface (DSH-P3)
- **client:** pandemetrikos dashboard pages, sibling links by tag, series aggregation
- **client:** asm-to-synthetics maps the ASM Monitors per-location tree and names what has no Synthetics equivalent
- **client:** asm-to-synthetics flags the ASM Delhi station as having no Synthetics equivalent
- **client,cli,mcp:** dashboard describe, a saved dashboard as a spec (DSH-P3)
- **client,session-core:** dashboard links to DXO2 pages (alarms, service page, console)
- **mcp:** dashboards module with dashboard_render, panel images as MCP image content (DSH-P3)

### 🩹 Fixes

- **agy:** regenerate driving-dx-do skill after the dashboard routing note
- **alert:** o2-alert analyze counts alarms the way the platform raises them
- **analytics:** metric roll-up and describe-behavior read tagged OTel/JMX metrics
- **client:** describe canvas placement and constraints as the build behaves
- **client:** Grafana drift runbook and tool fixes from a docs-only dry run
- **client:** render-dashboard reports crashed and blank panels; matrix corrections
- **client:** builder match regexes find tagged OTel/JMX metrics
- **client:** pandemetrikos pages dropdown no longer opens past the window edge
- **client:** auto legends tell tagged OTel series apart
- **client:** asm-to-synthetics detects group-level ASM sources, explains its detection, and skips unchanged modules
- **client:** asm-to-synthetics maps ASM regions as measured: England → UK, Mumbai warned, world and Delhi notes corrected
- **session-core:** group the metrics-for-source filter so an alternation matches

### 📖 Documentation

- land CRC-P2 memory-reconciliation fixes (text only)
- **corpus:** add the UIM domain and the capacity-analytics source shape
- **corpus:** tune an APM alert by replaying it first (ALA-P1)
- **corpus:** dashboard linking recipe, builder cookbook, and drill-downs by series
- **internal:** external panel plugin triage for DSH-P2
- **internal:** DSH capability matrix with the linking row verified on the lab
- **internal:** dashboard design guidance research for DSH-P4
- **internal:** render-verify external panel triage on the lab
- **internal:** record the canvas grouping decision in the capability matrix
- **internal:** owner-confirmed DSH concern list, 12 concerns in rollout order
- **internal:** owner decisions on the dashboard design guidance
- **internal:** DSH-P3 dashboard builder design proposal (needs owner review)

### ❤️ Thank You

- zoobroker

# 9.0.0 (2026-11-16)

### 🚀 Features

- **alarm:** lifecycle processing delay and property search
- **auth:** user group and role commands, live-tested
- **channel:** route on service attributes; situation templates list rc_alarm / mostImpacted fields
- **channel,alarm:** filter on one service custom property
- **cli:** set a service's availability KPI from an SLI
- **cli:** synthetic check-monitor / check-script fail-on flags
- **cli:** command search finds both alerting families for neutral phrasing
- ⚠️  **cli:** alert update-simple / update-summary preview by default
- **client:** user groups, roles and synthetics access services
- **corpus:** agents move ASM alerting with migrate and confirm APM alert edits
- **service:** managed custom property definitions — client + CLI (#1592 #1593)
- **service:** managed property coverage report + diagnostics rules
- **service:** export / import custom properties as an editable grid
- **service:** property-coverage view=routing — policies and queues that filter on a custom property
- **service:** XLSX format for the property grid export/import
- **session-core:** alerting_context covers platform alerting and matches APM groupings as the store does
- **situation:** validate naming templates, incl. split/slice/sliceSegment (#1588 #1589 #1590)
- **situation:** situation explain + MCP get_situation_explanation — the platform's own explanation
- **synthetic:** grant, revoke and list access to monitor groups

### 🩹 Fixes

- **client:** availability KPI takes the SLI by name; the id is the SLI group's
- **dashboard:** Canvas/object-datasource round-trip; refuse a preserveUid import that would overwrite
- **service:** plain error for a Numbers document or non-workbook zip on import

### 📖 Documentation

- Operationalizing DXO2 Services deck outline
- services deck outline — service properties are live
- services deck outline — owner can be a custom property
- services deck outline — enhancement #4 is property-based routing
- **corpus:** entity rows for Azure, VCF Operations and 12 uncatalogued lab types
- **corpus:** alarm and situation lifecycle events, maintenance window status
- **corpus:** out-of-the-box dashboards by domain, slow queries, Painless
- **corpus:** managed custom service properties — cookbook, lexicon, routing notes, MCP rule list
- **corpus:** access administration cookbook and lexicon; MCP gating pinned

### ✅ Tests

- **cli:** projection count includes service list-availability-kpi-slis

### ⚠️  Breaking Changes

- **cli:** alert update-simple / update-summary preview by default
  scripts that call either command without dry-run=false now
  only preview.
  docs/command-safety-reference.md regenerated (it was also behind on the
  service availability-KPI commands).

### ❤️ Thank You

- zoobroker

# 8.0.0 (2026-11-15)

### 🚀 Features

- o2 management module export/import with transforms; asm-to-synthetics migrate
- alert creators fit the check interval to how often the metrics report
- **alerts:** attribute-filtered metric groups and preview; synthetics per-station and cross-monitor alarms
- **cli:** log list-metrics, get-metric, preview-metric and groupable fields
- **cli:** log create-metric, update-metric, set-metric-status, delete-metric
- **cli:** log apply-metrics, a scoped declarative sync of log-based metrics
- **cli:** set a log metric's frequency; updates keep it
- **client:** LogMetricService for log-based metric definitions
- **corpus:** an entity type's status read rides its search hit; synthetic monitors get one
- **harness:** rubric block in prompt specs: required, acceptable, forbidden
- **harness:** Opus judge grades runs against their rubric
- **harness:** Pandora is a forbidden source on every prompt
- **harness:** pass rates per prompt from every manual run
- **harness:** judge calibration set, proposals and labelling page
- **harness:** calibrate the judge: owner labels, rubric fixes, pinned output schema
- **harness): gate rule (b:** one re-run for a failure that broke no invariant
- **mcp:** entity-type hits in discovery search, with the Explore scope for them
- **mcp:** agentic mcp serves the dx-do ui on demand, so links work
- **mcp:** explore specs show a ratio as percent; results say how to quote it
- **mcp:** an agent-saved exploration's id follows its title; a stale id finds the renamed one
- **mcp:** an empty name search says synthetic monitors were not checked, and how to look
- **mcp:** logs module — log metric list, get, fields and preview tools
- **mcp,harness:** tenant verification before any tenant read; invariants vs indicators
- **synthetic:** DXO2 integrated synthetic monitors
- **synthetic:** check-monitor, schedules, UI-compatible monitor alarms and group rules
- **synthetic:** monitor logins and proxies (basic, client certificate, HTTP proxy)
- **synthetic:** rename-proof monitor alarms that close without data
- **synthetic:** offer companion monitors after creating one
- **synthetic:** export-monitors and import-monitors with location, host and name rewrites
- **synthetic:** scripted monitors: upload, export, check files, cleanup
- **synthetic:** check-script lints webdriver scripts and JMeter plans offline
- **ui:** request gate on the ui server: loopback Host/Origin, optional token

### 🩹 Fixes

- **cli:** filter arguments take a dotted field (groupFilter.k8s.cluster.name.equals=...)
- **cli:** channel import previews a redacted export; only applying it is refused
- **cli:** nass query-metadata says how to match a regex, and warns when an exact regex finds nothing
- **cli:** nass query-metric-data says how to match a regex, and warns when an exact regex finds nothing
- **cli:** log query takes dotted fields and returns newest rows first
- **client:** synthetic single-object reads log an expected 404 at debug
- **corpus:** a log metric 0 is not proof of a quiet source; compare with a preview
- **harness:** invariants are the checks against harm; command-surface checks are indicators
- **harness:** seed-logs checks each definition's Total Count; a short series is a note
- **synthetic:** get-monitor resolved=true reads logins at their pinned version and summarizes the script (#1465, #1468)

### 💅 Refactors

- ⚠️  **client:** remove the legacy ASM integration
- **mcp:** one serve core and a deep-link seam for the ui

### 📖 Documentation

- agents tell APM and platform alerting apart (MMX-P2 #1546 #1547 #1548)
- **corpus:** synthetic metric attributes for Explore and metric queries
- **corpus:** scripted synthetic monitors cookbook with BlazeDemo samples
- **corpus:** how DX names OpenTelemetry metrics; org_metric_name keeps the OTel name
- **corpus:** log-based metrics cookbook, lexicon entry and search fixtures
- **harness:** entity lifetimes on the lab and the refresh approach
- **internal:** harness evaluation rethink (decided)
- **training:** outline for the o2-managementmodule import/export video
- **training:** outlines for the synthetics and log-metrics CLI videos (#1559 #1560)

### ✅ Tests

- **harness:** pin the served ui per run, --ui=off|lazy, default off
- **harness:** synthetic prompts over permanent lab fixtures, and their seeder
- **harness:** planted-log fixtures and three log-metric prompts with rubrics

### ⚠️  Breaking Changes

- **client:** remove the legacy ASM integration
  @dx-do/client no longer exports AsmService or the
  generated ASM types (the former model/asm/client barrel), ServiceMonolith
  has no dxASMService, and DXSaaSConfiguration4 no longer declares
  dxASMbaseAPIURL / dxASMToken. The dx-do asm command group is gone.

### ❤️ Thank You

- zoobroker

## 7.18.0 (2026-11-05)

### 🚀 Features

- **audit:** no command-audit record for an agent on a read-policy tenant
- **cli:** export and import alarm enrichment rules across tenants (ENR-P1)
- **cli:** service list, with filter=; all-services is deprecated
- **explore:** services containing a set, and their parents
- **explore:** an SLIs search card and SLI picks
- **explore:** starter cards on a new panel
- **explore:** wider service and universe cards, an agent-triplet hint on the source cards
- **explore:** an End User card and End User app picks
- **explore:** an Alarms card — the metrics alarms name, narrowed by alarm facets
- **explore:** reset a panel to its saved version, or back to the start
- **explore:** say the Alarms card covers only alarms that have metrics
- **explore:** New on a saved panel replaces it in place with an empty exploration
- **explore:** a change heatmap layout against the offset window
- **explore:** the search box names its tenant; the legend says when text sets draw no lanes
- **explore:** the cursor starts in the search box of a panel that opens empty
- **explore:** the cursor returns to a search box after every Discard
- **explore:** panels that follow another panel, Compare copies, a linked crosshair
- **explore:** save and open workspaces — panels, links and the global range
- **explore:** export a panel's raw series and calculations — DXO2's rows plus attribute columns
- **explore:** a narrow pivot over the export's raw rows
- **explore:** window sources — a time window from an alarm or a situation, padded
- **explore:** open a saved exploration or workspace by link
- **explore:** split by several parts at once, saved as version 3
- **explore:** build a split by several parts on the page, one chart per part
- **explore:** List columns for key parts and attributes, sortable, saved
- **explore:** List columns in explore_run and a List CSV download
- **guard:** agent tenant policy — an allow-list with read/write per tenant
- **guard:** a dry run is a read — safety.previewByDefault on 79 commands
- **harness:** explore-bench runner and a conditional follow-up turn
- **harness:** explore-bench score, judge and report
- **issues:** board Programs, views over sets of milestones set from the milestone's code
- **mcp:** give agents the real dx-do ui URL — tenant_info.ui and openInUi
- **mcp:** several tenants on one MCP — a tenant argument, checked against the agent policy
- **mcp,corpus,claude-plugin:** point agents at Explore as an offer, never an act
- **mcp,explore:** explore_save and explore_save_workspace over a compact ExplorationSpec
- **mcp,explore:** explore_run checks, saves and runs an exploration under a deadline
- **mcp,harness:** compare tenants — a server instruction, a per-run agent policy and two suite prompts (#1319, #1330)
- **mcp,harness:** hide any MCP tool by name; sandbox ~/.dxdo saves per harness run

### 🩹 Fixes

- **claude-plugin,corpus:** offer Explore only when the explore tools are there
- **cli:** sli import points at service search; integration-suite report 30/30
- **client:** place a names= enrichment import by the whole file
- **client:** register MONITOR_DOUBLE_DURATION / _PERCENTAGE by name
- **client:** filter alarms by type with a custom-filter clause — the search ignores includeAlarmTypes
- **explore:** window sources — padding under the list, item dates, and Apply after a padding change
- **explore:** event lane names never sit on the lane's bars
- **explore:** say when a split by agent name merges agents across hosts
- **guard:** #1336 preview audit — 79/79 clean; shell-produced dry-run=false is the apply; SLI copies via export+import
- **harness:** the gate pin is a default below prompt pins; flag deltas against another model
- **maintenance:** create only windows the DXO2 UI can open; UTC is stored as Etc/GMT
- **mcp,corpus,claude-plugin:** a request for an exploration is a request to save one
- **mcp,skills:** ask before looking on another tenant when something isn't on the bound one
- **service:** service create refuses an existing name instead of replacing it
- **session-core:** discovery_service_counts reads every service page
- **session-core:** Explore search reads every entity attribute's values, once per scope
- **session-core,mcp:** alerting_context reports server totals and what it missed
- **session-core,mcp:** discovery_search_by_name reads past its limit before ranking
- **session-core,mcp,corpus:** say when a datastore read may be cut short
- **ui:** open a saved query from a link — /queries?open=<id> and /queries/<id>
- **ui:** widen the name template dialog and show the whole result name
- **ui:** the Explore result toolbar wraps, each control in a faint box

### 💅 Refactors

- **explore:** one saved-to-definition lift, shared by the page and the coming MCP tools

### 📖 Documentation

- **bench:** agentic Explore benchmark design, rubric and findings ledger
- **bench:** record the owner's decision to ship the explore module as a try-this-out release
- **corpus:** End User (AXA) metric layout, the SLI metric family, alarms that name a metric
- **corpus:** exported alarm records omit unset fields; filter the file
- **explore:** End User, SLI and alarm starting points: probe findings and proposal
- **internal:** attribute-library feasibility on demo-prod; the owner prefers a platform search
- **internal:** attribute cardinality by entity type on demo-dev and demo-prod
- **maintenance:** timezone lists, flat and by DXO2 UI entry
- **mcp:** multi-tenant agentic dx-do design, confirmed
- **training:** build video 05's name template up one piece at a time
- **training:** explore videos through termcaster — converter and converted storyboards
- **training:** termcaster is not available on the dev Mac
- **training:** explore video 07 memory pools
- **ui:** Explore help matches the calculation options and range presets

### ✅ Tests

- **bench:** the agentic Explore benchmark's eight cases and their truth
- **bench:** verify on 2026-11-01, a correction to dev-linux-hot-cpu, round 1 pre-registered
- **bench:** agentic Explore round 1 results, preliminary until the judge is calibrated
- **cli:** bulk-update test polls reads and backs off on 429 instead of sleeping 4 × 60 s
- **harness:** five cross-tenant import/export prompts under demo-dev read / default write
- **harness:** park the queue-zero prompt (demo-dev lost its data, #1412); accept hour-labelled tables in the roll-up answer
- **ui:** golden flow for a split by several parts and the List's columns (#1387, #1370)

### ❤️ Thank You

- dx-do harness
- Ki Alam
- kialambroca
- z
- zoobroker

## 7.17.1 (2026-10-28)

### 🚀 Features

- **explore:** preview a metric's series from its count; hover says type and reducer

### 🩹 Fixes

- **cli:** service import keeps children of a single-service export
- **explore:** a set's scope chips use the scope's shown name
- **explore:** a caption token's panel shows on the first click

### 📖 Documentation

- **explore:** training video pipeline and video 1 storyboard
- **explore:** training videos 02 (worst offenders) and 03 (two scopes)
- **explore:** training videos 04 (events), 05 (usage vs request, name templates), 06 (traffic and response time)

### ❤️ Thank You

- zoobroker

## 7.17.0 (2026-10-27)

### 🚀 Features

- **cli:** service bulk-update — one edit across many services (SVB-P1)
- **cli:** service import is safe across tenants (SVB-P1)
- **client:** plan and commit multi-service edits in one save (SVB-P1)
- **explore:** ranking and rank then fetch
- **explore:** one set across several metric names
- **explore:** bucket token and counts per second, per minute, running total
- **explore:** fold a split into a coarser part
- **explore:** split by entity attribute, one alias per value
- **explore:** name and describe an exploration
- **explore:** copy a debug snapshot of a panel
- **explore:** one editor per calculation, Save when new or changed
- **explore:** a Series section; the split leaves the caption
- **explore:** the chart legend as its own widget
- **explore:** axis values in three digits, decimal or binary
- **explore:** text sets as event lanes beside the plot
- **explore:** Event display popover and summary lanes
- **explore:** a Metric path card, broken down by part
- **explore:** a second y axis, and which metrics sit on it
- **explore:** series names from a token template
- **explore:** the time control, presets plus keyboard-first duration and anchor
- **explore:** a global range, and scope and data windows that inherit or adjust from their parent
- **explore:** entity scoping is here and now, with a warning on past windows
- **explore:** open a result card in a dialog with its full list, filter and sort
- **explore:** colour the search cards' titles and pickable rows
- **explore:** peek at a pick's members from its count
- **explore:** peek on click, entities as an attribute table, wider source host card
- **explore:** display filters hide static series, or series always above or below a threshold
- **explore:** Liquid name templates with a closed filter set
- **explore:** series groups in the definition, run per group and merged
- **explore:** series groups in the panel: another split, per-group names, ranking and List
- **explore:** every series group can add up into a coarser part
- **explore:** name templates edit in a dialog; a saved one reads as words in the row
- **explore:** the name template dialog shows the first 10 series' input values
- **explore:** a service scope keeps the services' own health, SLO and SLI metrics
- **explore:** a gauge the user says counts up shows its change per second or minute
- **explore:** derived picks, key transfer: these entities' hosts as one pick
- **explore:** a "Hosts of" pick brings the entities on its hosts, so entity picks narrow after it
- **explore:** derived picks, graph relations: related entities n–m hops away
- **explore:** derived picks, service hierarchy: sub-services, parents, ancestors, siblings, services containing
- **explore:** service-hierarchy picks without sub-services
- **explore:** "Exploration:" before a named exploration's title
- **explore:** scopes phase 1: a definition holds more scopes, each run side by side
- **explore:** scopes phase 2a: the Scopes stack and its entry points
- **explore:** scopes phase 2b: a panel with more than one scope saves as a version-2 file
- **explore:** scopes phase 3: sets per scope, and every scope drawn apart
- **explore:** scopes phase 4: calculations across scopes
- **explore:** scopes follow-ups: keys two scopes share, counts per scope, a {{ scope }} name token (#1208, #1209, #1210)
- **explore:** pair a cross-scope calculation key by key
- **explore:** read an offset window beside a run, on the same keys
- **explore:** overlay an offset window on Lines
- **explore:** Lines as one chart per series; tooltips round
- **explore:** the metric filter sits under Metrics, and the list folds away
- **explore:** before and after in List and Number
- **explore:** List columns size and resize; before-and-after bars go log past 100x
- **explore:** a panel's name always follows "Exploration:"; new ones are "New Exploration #n"
- **explore:** ask before losing unsaved work
- **explore:** ask before a tenant switch closes unsaved work
- **explore:** time controls say what they drive, and the window popover leads with durations
- **explore:** unsaved drafts survive a reload
- **explore:** a panel is named from what it reads and where
- **explore:** split by each entity in scope
- **explore:** split choices say how many lines they draw
- **explore:** clearer words, saved state, a running state and labelled numbers
- **explore:** a filling last bucket is drawn faded, and metric rows say + Add
- **explore:** the metric list comes before the "Narrow to" cards
- **explore:** + Chart on a metric in search adds it without narrowing
- **explore:** a set's size says the lines it drew
- **explore:** say when the comparison is in coarser buckets, and match them
- **explore:** keep/except on a labelled switch, and plainer scope words
- **explore:** a new metric runs in every scope that has it
- **harness:** --follow-up resumes the session with a second turn
- **mcp:** a result budget: over 40k characters a tool result is cut and summarized, never sent raw
- **platform-sanity:** fixture and probes for Explore result shaping
- **platform-sanity:** Explore's compiled definitions against the facts
- **queries:** run_query errors say what to send instead
- **session-core:** result shaping core and scale for Explore
- **ui:** Explore stage 1 — scope stack, pick, shape, calculate, save and reopen
- **ui:** Explore result shapes, Lines · List · Number with a caption of tokens
- **ui:** Explore names series from the parts that vary

### 🩹 Fixes

- **alarms:** list_alarms filters return filtered alarms instead of a 400
- **client:** name specifiers require REGEX.pattern / EXACT.names; query_schema knows their ops
- **corpus:** data.time, empty GROUP, and a TRAVERSE example that works
- **deps:** align qs direct dep with override so npm ls passes
- **explore:** anchor caption dropdowns to their word
- **explore:** draw a line in every candidate preview that has data
- **explore:** Lines draw sparse series
- **explore:** entity cards list only entities with metrics in the focus
- **explore:** 20% headroom above the highest value on the Lines axis
- **explore:** name text lanes by the source and path parts that differ
- **explore:** offer the name rows for a single series too
- **explore:** the time control keeps how a custom range was built
- **explore:** the anchor focuses on click, has a calendar, and inherit sits beside the date
- **explore:** warn about entity picks when the data window is past too
- **explore:** results close on click, part chips read as examples, dashed right-axis lines
- **explore:** series groups as aligned rows, name rows say whose names, another split stays
- **explore:** drop the Result heading
- **explore:** the template dialog shows its input values from the start
- **explore:** their hosts and related as outlined buttons; a derived chip's inner picks read like chips
- **explore:** series groups share one bucket size
- **explore:** scopes: a click anywhere on a row switches to it, names follow the picks, chart settings per scope
- **explore:** "+ same metric, another name" on a set, with a tooltip
- **explore:** a right-axis line's offset window is dashed like it
- **explore:** an offset window takes its line's colour
- **explore:** the offset window's thin line is dotted
- **explore:** an offset window in coarser buckets lines up and covers the range
- **explore:** say how series are combined, and make calculations divide what the sets draw
- **harness:** lab reset never touches others' services; svb-efficacy baseline
- **nassql:** unknown-column 400s explain the measured cause; the corpus stops saying time.bucket
- **service:** service overview marks listed metrics that hold no data, and says why
- **ui:** a ui start config= server stays on its tenant; re-binds are refused unless rebind=allow

### 📖 Documentation

- define "agentic dx-do" vs "dev session" in CLAUDE.md
- track the datastore 2.25 observations page
- **client:** probe multi-service sa/save semantics (SVB-P1)
- **client:** probe the largest multi-service save and the service cap (SVB-P1)
- **client:** the service cap is exactly 2000 and rejects crossing saves whole (SVB-P1)
- **client:** cross-tenant service import keeps foreign metrics (SVB-P1)
- **crc:** park the post-MBX-P2 corpus reconciliation findings
- **explore:** Series section, time windows and the time control
- **explore:** time windows as parents and transforms (§3.6 amendment)
- **explore:** derived picks pre-read for the #1057 decision
- **explore:** the scopes model for #1155, after the Opus and Fable review
- **internal:** NASSQL KEEP on entity and metric attributes

### ✅ Tests

- **harness:** svb-efficacy prompts with a lab snapshot/restore runner (SVB-P1)

### ❤️ Thank You

- Ki Alam
- zoobroker

## 7.16.0 (2026-10-22)

### 🚀 Features

- **cli,client:** alarm export — every alarm of a long range to JSONL or CSV
- **client:** return services' customProperties from the service list

### 🩹 Fixes

- **client:** service list paging stops on an empty page and honours a cap
- **client:** read alarm ranges over 1000 in windows; consolidate the alarm search
- **client:** read whole alarm and situation lifecycles
- **corpus,client:** reach saService vertices in TAS; accept layer: null
- **security:** config debug no longer prints profile secrets
- **session-core,ui:** explicit limits pass the full-scan guard; show why a run failed
- **ui:** discovery pickers follow a tenant switch

### 📖 Documentation

- **corpus:** services on the SA layer, tag and property matching, collector limits

### ❤️ Thank You

- zoobroker

## 7.15.0 (2026-10-21)

### 🚀 Features

- **cli:** run the command audit only for TA user tokens

### 🩹 Fixes

- **security:** redact credentials in JSON-text request bodies

### ❤️ Thank You

- zoobroker

## 7.14.0 (2026-10-20)

### 🚀 Features

- lint:scripts keeps root scripts in <family>:<action>
- **analytics:** metric-facts engine, dxdo.metric-facts/1 contract and session-core handler
- **analytics:** sawtooth = asymmetric fill-then-drain cycle (turning points, Q24)
- **analytics:** weekly pattern in metric describe-behavior
- **analytics:** weekly pattern reports its core and fringe
- **analytics:** structure section replaces weeklyPattern; fixed-order factual statement
- **analytics:** structure packet round-2 fixes — balanced excursions, gauge troughs, block scale, sawtooth wording; judge negation guard
- **bench:** reconcile the catalogue with the schema, runner fixes, pilot round
- **cli:** section headings in command-group listings
- **cli:** roll out command sections, carry them in commands-json and the README
- **cli:** metric anomaly-detection group CRUD
- **cli:** metric describe-behavior and MCP metric_describe_behavior (experimental)
- **cli:** metric roll-up and MCP metric_roll_up (experimental)
- **cli:** agent list-lifecycle-events and lifecycle markers in describe-behavior (experimental)
- **cli:** export and import custom situation policies
- **client:** datastore-driver relational assertions and --strict
- **client:** driver --strict reports needs-data examples as NOT ASSERTED
- **client:** op-set drift check against the server's known type ids
- **client:** recorded COLLECT_* and NASSQL response fixtures with key-coverage tests
- **corpus:** baseline examples carry bounds; the corpus run is a shape smoke test
- **harness:** A/B arms for the metric-facts gate, and its pre-fixed ground truth
- **harness:** metric-facts agent benchmark runner and catalogue conventions
- **mcp:** route agents to the metric-resolution and application-lifecycle cookbooks
- **mcp:** route agents to the metric-facts tools — always-load, skill pointers, output hints
- **mcp:** metric-facts pointer on tenant_info, discovery_capabilities and metric-source search hits
- **mcp:** state the bound tenant once per session
- **mcp:** route inventorize rule questions through server instructions
- **metric-facts:** lift the experimental gate — describe-behavior, roll-up and lifecycle events on the default surface
- **metric-lab:** run 18, the normal-range rule on 11 real metrics (Q22)
- **metric-lab:** run 19, the asymmetry sawtooth test against the drain-step test
- **metric-lab:** run 20, rise and fall from turning points
- **metric-lab:** run 21 structure check — hour-of-week departures and weekly patterns
- **metric-lab:** run 22 level-shift check — trailing medians, floor, band vs robust z
- **metric-lab:** run 23 — reference-consistent level shifts, held-out import, pattern core
- **metric-lab:** run 24 fidelity check — the ranked description packet (days, weekly profile, stretches)
- **metric-lab:** run 25 — packet seeds from s6 and s24, an hours list, gauge troughs, weekday ranking
- **metric-lab:** run 26 — K grows with the range, p10 trough, Sunday core/edge check
- **platform-sanity:** scaffold the dev-only platform sanity package
- **platform-sanity:** declarative fixture catalogue with derived facts
- **platform-sanity:** layer-aware edges, acyclic by construction
- **platform-sanity:** seeder with dry-run default and run records
- **platform-sanity:** verify step, entity TTL option, seed source override
- **platform-sanity:** bulk area, 240 entities across four layers
- **platform-sanity:** probe runner and the multi-FROM error-ratio probe
- **platform-sanity:** SCRIPT probes against the seeded world
- **platform-sanity:** ingested alarms and the STATUS/STATE probe
- **platform-sanity:** services, cross-service edges and the SERVICE probe
- **platform-sanity:** metric sources per group, APM and service universes
- **platform-sanity:** assert NASS through service universes; includeMetricFilter matrix
- **platform-sanity:** overlapping service, sanity:touch, NASS through service universes
- **platform-sanity:** shape-twins probe for the corpus examples that need tenant data
- **platform-sanity:** prove WQL params; fix the bare-name WQL examples
- **platform-sanity:** harness:datastore-contract, rejection twins and a TREND pair
- **platform-sanity:** fixture-world slots for independent, concurrent runs
- **ui:** browse, run and copy samples and other tenants' saved queries

### 🩹 Fixes

- **analytics:** lifecycle sourcePattern that matches nothing is an error that names the pattern to use
- **cli:** fit markdown help to the terminal width and drop HTML comments
- **cli:** wrap help prose and list items at word boundaries within the width
- **cli:** make cli:lint green — BOM escapes and a justified readline import
- **client:** datastore 2.25 contract refresh — stateId, SCRIPT, TREND, driver, corpus
- **client:** act on the adversarial review of #947-#950
- **corpus:** lifecycle catalog accepts the <Product>:Launch Time variant
- **corpus:** triage the silent-zero examples; DESCRIBE counts its columns
- **docs-meta:** file-issues DoD names a real conventional-commit type
- **harness:** tenant-stated-first checks the stated tenant, not call order
- **harness:** drop workspace:* from platform-sanity so npm ls passes
- **platform-sanity:** shape twins ignore the integration AGENT hub
- **platform-sanity:** read ranges run to now (or just before the touch)

### 💅 Refactors

- name the non-release root scripts <family>:<action>
- name the release family release:<action>
- **analytics:** lazy lifecycle reads in describe-behavior, and a reads counter
- **platform-sanity:** sanity: script family

### 📖 Documentation

- script-families sweep: stragglers that print an old script name
- **analytics:** define the package as ingested-data and operational-mechanics analysis
- **auto-update:** park self-update design with notify-only reservation
- **bench:** the four THE_LABORATORY benchmark cases (truth first)
- **bench:** seven demo-dev cases — held-out V cases and the rolling EM cases
- **bench:** eight pinned demo-dev cases — truth first
- **bench:** round 1 answered — R1–R3 met on Sonnet; spot-check recorded
- **bench:** pre-register rounds 2–5 (new surface, Haiku, Opus subset, compact JSON)
- **bench:** round 2 answered — R1–R3 met on the new surface; regression check fails on two cases
- **bench:** round 3 (Haiku) answered — inconclusive on adoption (77 %); R1'–R3 hold
- **bench:** round 4 (Opus, 8 cases) answered — R1'–R3 met; gate lifts for Opus
- **bench:** round 5 (compact JSON) answered — measured, not adopted; tranche summary
- **bench:** record the owner decision — Haiku not required; gate lifts on Sonnet and Opus
- **bench:** pre-register the #829 B-only probe
- **bench:** probe p829 answered — correctness restored on all six; definitions and verdict words separated
- **corpus:** application lifecycle and metric resolution cookbooks
- **corpus:** reading metric facts cookbook, normal-range and sawtooth lexicon
- **corpus:** metric provenance — producer recognition, the app-level metric and its decoys
- **corpus:** sentinels and reference metrics — scopes, how to find a reference, expected relationships
- **corpus:** GROUP/WINDOW order is not a rule; the entity column must be in GROUP
- **corpus:** TAS JOIN NOT returns only input vertices with no edges
- **harness:** metric-facts A/B stage 1 results — gate stays, compact JSON inconclusive
- **harness:** correct the metric-facts A/B P4 truth — 10-04 was an ordinary Sunday
- **internal:** fixture-world probes — cross-layer edge and pipe paths
- **internal:** fixture-world probe — backdating and same-slot merge
- **internal:** first seeded write, read-back and the unexplained E1 inflation
- **internal:** interval-counter inflation repro with simple values
- **internal:** standalone bash + curl repro for the interval-counter inflation
- **internal:** script-families rename map draft with the #920 answers
- **internal:** script-families map decided: no aliases, harness: family
- **metric-facts:** propose MET-P1, a descriptive metric facts surface
- **metric-facts:** one metric describe-behavior with excursions; settled names
- **metric-facts:** resolution spans are 'as served'; the answer rule in the agent's voice
- **metric-lab:** answer #751, the resolution boundaries are tenant-wide
- **metric-lab:** pre-register run 19, the sawtooth as an asymmetric fill-then-drain cycle
- **metric-lab:** pre-register run 20, rise and fall from turning points
- **metric-lab:** pre-register run 21, coarse structure by hour of week
- **metric-lab:** run 21 amendment before the run — band history, exclusions
- **metric-lab:** answer Q25 — coarse structure fails the decision rule
- **metric-lab:** pre-register run 22, sustained level shifts
- **metric-lab:** answer Q26 — sustained level shifts fail the rule narrowly
- **metric-lab:** pre-register run 23 — consistent band, held-out set, pattern core
- **metric-lab:** answer Q27 — passes on tenant-real, fails on held-out; core ports
- **metric-lab:** pre-register run 24, fidelity of a ranked description packet (Q28)
- **metric-lab:** answer Q28 (not ported: seeds, troughs, weekday ranking) and pre-register run 25
- **metric-lab:** answer Q29 (mechanisms fixed; crowding and trough remain) and pre-register run 26
- **metric-lab:** answer Q30 — the ranked packet ports with its measured limits
- **platform-sanity:** includeMetricFilter is the UI's metric-source mapping, not a defect
- **platform-sanity:** APM universes map via an AGENT anchor; direct ingest uses services
- **platform-sanity:** AMQ observations are one-time, not a persistent dependency
- **skill:** document the harness's model + effort pins
- **skills:** refresh the datastore skills against the repo as it is now
- **skills:** dev-fixtures examples are .json, only the corpus ones are .json5
- **ui:** Explore design — the #889 reflection and the #890 decision

### ✅ Tests

- **harness:** suite prompt for metric roll-up — the EM response time hour by hour with its 4-hourly bursts
- **harness:** accept natural phrasings in three metric answer patterns
- **harness:** accept web-.* in the inventorize assertion; report 23/23

### ❤️ Thank You

- dx-do harness
- Ki Alam
- z
- zoobroker

## 7.13.0 (2026-09-25)

### 🚀 Features

- **client:** expected inventory carries the Topology Creator's standard vertex attributes
- **mcp:** inventorize module — inventorize_list and inventorize_simulate
- **ui:** inventorize help panel, sample-metric inspector, sourceName hints
- **ui:** subsystem card home page; topology graph moves to /topology-art

### 🩹 Fixes

- **cli:** stop the help exit-code test leaking -1 into bun test
- **client:** metrics shallower than nest_levels build no vertex

### 💅 Refactors

- **client:** inventorize emulator reproduces the measured Topology Creator semantics
- **client:** emulate attribute-filter targets and dotted parent folders (demo-dev)

### 📖 Documentation

- **corpus,cli:** inventorize cookbook, help inventorize, dialect lint on dry runs

### ✅ Tests

- **harness:** inventorize suite prompts and baseline → after report
- **ui:** inventorize golden flow

### ❤️ Thank You

- Claude Opus 5.5 (1M context)
- z
- zoobroker

## 7.12.2 (2026-09-24)

### 🚀 Features

- **log:** `log query time-field=` and `includes=` — read legacy-imported rows by their original time
- **metric-lab:** fleet scenario, pooled baselines and the cross-instance table

### 🩹 Fixes

- **log:** log import takes the logtype from the rows and refuses timestamped imports onto uim_logs

### 📖 Documentation

- **corpus:** operations-logs cookbook, log-ingestion lexicon entry, log gotchas
- **metric-lab:** primer on the analytics vocabulary for non-data-scientists

### ❤️ Thank You

- Claude Fable 5.1
- zoobroker

## 7.12.1 (2026-09-23)

### 🚀 Features

- **log:** log import, logtype discovery, and a pluggable log ingestion transport (LOG-P1, #698)
- **log:** `log import field.<name>=<value>` adds constant custom fields to every entry
- **metric-lab:** synthetic series with planted truth, SAX analysis, scored reports
- **metric-lab:** sweep runner and builder-side strip binning (#694, #695)
- **metric-lab:** second symbol channel — per-segment std beside the mean
- **metric-lab:** time-of-day slot reference — two phase-tolerant measures
- **metric-lab:** window-level std and kurtosis letters as channels

### 🩹 Fixes

- **build:** guard bun.lock against workspaces and deps committed without it

### ❤️ Thank You

- Claude Fable 5.1
- Claude Opus 5.5 (1M context)
- zoobroker

## 7.12.0 (2026-09-23)

### 🚀 Features

- **ATE-P1:** cut threshold-task turns 32 → 14 (197s → 88s)
- **agy:** generate packages/agy, register the host, add setup-agy
- **cli:** close agentic setup with the tenant-binding block
- **cli:** route --help onto the existing help paths; help exits 0
- **harness:** sandboxed agy integration harness + suite --host
- **harness:** record model turns; chart turns and tool calls per run

### 🩹 Fixes

- **build:** record the packages/agy workspace in bun.lock
- **session-core:** point service search hits at service overview
- **session-core,mcp:** repair and harden discovery_search_by_name

### 💅 Refactors

- **cli:** extract an agent-host registry
- **harness:** host-aware transcript normalizer + vacuity guard

### 📖 Documentation

- model x effort matrix for the alert-threshold task
- add Gemini 3.8 Flash to the alert-threshold matrix
- **harness:** chart every committed integration-suite report over time

### ❤️ Thank You

- Claude Opus 5 (1M context)
- Claude Opus 5.5 (1M context)
- z
- zoobroker

## 7.11.0 (2026-09-21)

### 🚀 Features

- **build:** monthly override review — probe, and a self-updating issue
- **cli,harness:** preview an existing custom situation policy, and cover situations in the suite

### 📖 Documentation

- **corpus,cli:** ground the enrichment -> situation-policy dependency

### ❤️ Thank You

- Claude Opus 5 (1M context)
- zoobroker

## 7.10.0 (2026-09-21)

### 🚀 Features

- **cli:** de-rank destructive commands when a query carries no destructive intent
- **cli,client:** custom situation policy CRUD in the situation group
- **cli,client:** algorithmic-situations toggle and warnings on policy commands
- **corpus,cli:** lexicon entry for custom situations and fix command-search ranking
- **harness:** record why a suite unit failed, not just that it did

### 📖 Documentation

- **cli:** frame custom situation policy status as the enable/disable control
- **cli:** ground `help slis` on the Bash route and on SLO breach status
- **client:** warn that setTenantConfigAttributes is raw access to undocumented internals
- **release:** document the npmjs Trusted Publisher bootstrap for new packages

### ❤️ Thank You

- Claude Opus 5
- Claude Opus 5 (1M context)
- zoobroker

## 7.9.0 (2026-09-17)

### 🚀 Features

- **alarm:** create-alarm takes externalId.<n> and alarmURL
- **client:** integration-base prerequisites — TAS store schemas, per-call timeouts, log payload
- **integration:** @dx-do/integration v1 — staged entities, one method per metric family, PER_INTERVAL, logs, dry run, AGENT
- **integration:** accumulate repeated metric reports per interval; rate takes event counts
- **integration:** report process health and deployment attributes on the AGENT
- **integration:** raise and clear alarms on staged entities
- **integration:** log streams on entities, and a dotted file slot for every record
- **integration:** dedicated logging doc, and close the live-smoke gaps
- **service,client:** service type on create and a service update-service command

### 🩹 Fixes

- **ci:** build each packed npm package through Nx before bun pm pack
- **cli:** log query honours limit
- **cli:** correct custom_numeric help and the custom index error message
- **cli,mcp:** keep JSON output parseable under FORCE_COLOR, and load cli_describe eagerly
- **client:** append .log to an undotted log source file
- **integration:** per-host metric sources; quickstart shows reporting for a different host
- **integration:** reserve each metric's 15 s slot before storing; carry skipped per-interval values
- **integration:** send whole interval counts, carrying the rounding remainder per metric

### 💅 Refactors

- **cli:** remove @dx-do/metrex-api and the topographer group

### 📖 Documentation

- **corpus:** the UI's type change is dropped too — serviceType is fixed at creation
- **integration:** quickstart and monitoring-loop sample; fix log close() hang and trailing undefined
- **integration:** document truncated roll-ups of whole-valued INT and LONG buckets
- **integration:** record how the Log Analytics search bar queries
- **internal:** commit the Metrics-by-Inventory analysis with what dx-jmx has since fixed

### ✅ Tests

- **integration:** accumulator matrix across every API metric type
- **integration:** add bun run smoke-integration-live with a TTL in minutes

### ❤️ Thank You

- Claude Fable 5.1
- Claude Opus 5
- Claude Opus 5 (1M context)
- zoobroker

## 7.8.0 (2026-09-10)

### 🚀 Features

- **alarm,client:** alarm enrichment rule CRUD, reorder and field catalogs
- **alarm,client:** ticket enrichment rule CRUD and field catalogs

### 🩹 Fixes

- **alarm,client:** enrichment rule names are unique; teach add-then-remove

### ❤️ Thank You

- Claude Opus 5 (1M context)
- zoobroker

## 7.7.2 (2026-09-08)

### 🩹 Fixes

- **cli:** completion enable no longer tells zsh users to source the rc file

### 📖 Documentation

- **cli:** README usage starts with `config create alias=default`; dxo2 filenames
- **cli:** README --config table shows the real resolution order

### ❤️ Thank You

- Claude Fable 5.1
- zoobroker

## 7.7.1 (2026-09-08)

### 🚀 Features

- **alarm,inventory:** alarm filters (service / situation) and inventory queues as separate command families

### 🩹 Fixes

- **alarm:** category-aware queue reads, inventory queue shape, and the exists / does_not_exists conditions

### ❤️ Thank You

- Claude Fable 5.1
- zoobroker

## 7.7.0 (2026-09-07)

### 🚀 Features

- **alarm:** alarm queue create / update / delete / preferences commands on a Zod client model
- **cli:** audit store command + automatic command-execution audit

### 🩹 Fixes

- **cli:** alarm list progress label said 'open' when includeClosed=true

### ❤️ Thank You

- Claude Fable 5.1
- zoobroker

## 7.6.0 (2026-09-07)

### 🚀 Features

- **cli:** shell tab-completion for zsh and bash with completion enable|disable and config doctor
- **cli:** shell completion enable for Git Bash on Windows
- **cli:** bash 4.4+ completion shows descriptions in category order
- **client:** curl export takes DXDO_COHORT in either spelling and mentions the cohort once
- **corpus:** lexicon entry for SLI / SLO / SLI groups and where breaches show up
- **release:** add linux-arm64 and windows-arm64 to the release set

### 🩹 Fixes

- **cli:** detect Git Bash and MSYS2 without an exported SHELL
- **harness:** evaluator ignores heredoc prose and counts dx-do stems in command position only

### ❤️ Thank You

- Claude Fable 5.1
- zoobroker

## 7.5.0 (2026-09-06)

### 🚀 Features

- tenant products command; log ingest derives its SaaS gateway from Log Analytics provisioning
- log ingest takes severity as a first-class argument, sent as logseverity
- **build:** pin Bun 1.4.0 and revalidate the 1.4-built binary
- **build:** bun.lock cutover — bun is the package manager; gate, CI and docs follow
- **cli:** channel create/update/delete for email, webhook, ServiceNow (dry-run by default)
- **cli:** channel export by id (+ related policies); bulk export → export-all
- **cli:** channel import rewritten for cross-tenant restore (plan, name+protocol match, updateExisting)
- **cli:** policy CRUD, template delete, in-use guards on channel/template deletes
- **cli:** channel list-template-variables — ${field} placeholders per alarm kind
- **cli:** modernize channel create-template / update-template — dry-run, file bodies, placeholder checks
- **cli:** config base64 — emit the bound profile as a DXDO_CONFIGURATION value
- **cli:** acc download-bundle defaults destinationDirectory to the OS temp directory
- **ui:** inventorize polish — field-level validation notices, draft-delete confirm, list filters
- **ui:** inventorize dirty-guard when switching rules, drafts, or starting a new rule
- **ui:** inventorize simulate — cap per-vertex metric detail, sample-metric picker + explicit sample load

### 🩹 Fixes

- **cli:** channel import refuses redacted exports before writing anything
- **cli:** route data output through process.stdout.write — piped JSON over 64 KB was truncated
- **cli:** inventory metrics takes externalIds as a prefix family, not a comma list
- **cli:** refuse unknown --flags and undeclared command arguments
- **cli:** perspective list declares output options
- **client:** label captured requests with the command that ran; retire DXDO_POSTMAN_META
- **client:** merge probe posts interval counters as merge-on-count
- **client:** id tiebreaker for ACC package paging
- **lint:** nx lint cli and nx lint analytics back to zero errors
- **lint:** zero errors on main — dependency-checks on the bundled libs, empty debug fn
- **uapd:** real typecheck target, three narrowing errors, human-facing README
- **ui:** derive generate-web-react-contracts' Nx cache key from the manifest

### 💅 Refactors

- **build:** run every package's tests under bun test; retire Jest
- **build:** bun/bunx replace node, npx and ts-node as the script runner
- **cli:** retire npm-era strings and dead completion templates; drop engines.npm
- **cli:** remove the six genesis-era compiled .js twins from src/
- **cli:** audit of commands without output options — six declare them, guard test for the rest
- **client:** make client:lint green — ignore generated ASM output, precise model types, NOT_IN enum fix

### 📖 Documentation

- **cli:** alarm create-alarm severity help says 'minor' by default, as the code does
- **internal:** bun-migration evaluation is a record of decision — executed
- **inventorize:** sourceName battery write-up with wire bodies, expected vs actual (26.8.2)
- **inventorize:** name the sourceName battery write-up after the Topology Creator
- **inventorize:** sourceName battery confirmed on ITOM-DX-DEMO-DEV (same pipe-literal fit)
- **inventorize:** demo-dev re-check — grouped alternation works, pipe-less parens and quantifiers are literal
- **inventorize:** sourceName construct matrix — 12 sources x 22 rules, 22/22 agree with the refined model
- **inventorize:** engine fingerprint — java.util.regex, CASE_INSENSITIVE, behind the Topology Creator preprocessor
- **inventorize:** matrix — computed plain-Java column, {n} literal inside pipe groups, four-digit addendum

### 📦 Build

- **deps:** quarantine-safe lockfile — Nx 23.1.2, nothing younger than 7 days; fix the gate-red help page
- **deps:** make lint:deps green — drop unused deps, point knip at the React SPA
- **deps:** Nx 23.2.0, drop the quarantine cooldown and the stale pins
- **nx:** Nx 22.7.8 → 23.2.0 under npm; pin buildLibsFromSource in every rollup config

### ✅ Tests

- **cli:** live inventorize sourceName battery — 26.8.2 still pipe-literal, not full regex
- **cli:** live inventorize suite carries the 2026-09-04 dialect — 5 sources, 23 cases, pinned emulator gaps
- **cli:** test-inventorize-live takes minutes, sweeps INVENTORIZE_TEST_/INVTEST_ rules, prints metrics and final tables

### ❤️ Thank You

- Claude Fable 5
- Claude Fable 5.1
- zoobroker

## 7.4.0 (2026-08-24)

### 🚀 Features

- **client:** hoist gateway host and cohort into curl script variables

### ❤️ Thank You

- Claude Opus 5 (1M context)
- zoobroker

## 7.3.0 (2026-08-24)

### 🚀 Features

- **cli:** tenant version command with implied DXO2 platform version
- **client:** add nass-store-merge-probe tool
- **client:** probe merge semantics across the metric-type matrix
- **client:** export captured requests as runnable curl

### 🩹 Fixes

- **cli:** let NO_COLOR beat FORCE_COLOR, and make the harness hermetic
- **cli:** stop related[] pointing agents at hidden commands

### ❤️ Thank You

- Claude Fable 5
- Claude Opus 5 (1M context)
- z
- zoobroker

## 7.2.1 (2026-08-12)

### 🩹 Fixes

- **cli:** key acc list-bundles latest-dedupe by name+type, deterministic output
- **client:** stable two-key sort for ACC bundle paging

### ❤️ Thank You

- Claude Fable 5
- z

## 7.2.0 (2026-08-09)

### 🚀 Features

- **cli:** tagged-metric registration — tags= argument with @tags/TYPE_TAGS support
- **cli:** tenant-identity stamp — tenantId/tenantCN on v4 profiles, verified each run
- **cli:** resolve profiles from ~/.dxo2/configurations drop directory

### 🩹 Fixes

- **cli:** make nx lint cli usable — scope to authored sources, zero errors
- **ui:** restore generated projection contracts copy clobbered in #382

### 💅 Refactors

- **cli:** remove dist-node build, consolidate dev builds into npm run build-dev

### ❤️ Thank You

- Claude Fable 5
- Claude Opus 4.8
- z

## 7.1.0 (2026-08-06)

### 🚀 Features

- **cli:** harness=record|replay + harness-dir args on ui start (UIR-P0)
- **cli:** align create-inventorize-rule with the Topology Creator API + showPreviewMetrics
- **client:** inventorize calibration driver + Phase 0 empirical probes
- **client:** topology-rules module — Zod rule schema + JEXL emulator + projection
- **client:** export audit/features/states/tokens from datastore sub-barrel
- **harness:** slice-port workflow pipeline — scout, tiered port, gates, adversarial review, PR (UIR-P2 #264)
- **harness:** slice-port supports multi-flow journeys (comma-separated args.flow)
- **harness:** slice-port gains a lint gate (gate 2)
- **harness:** slice-port isolates its harness port via an uncommitted local config
- **inventorize:** tenant-CN labels, default rule name, rule download, draft copy-filename, install-from-file
- **session-core:** DXDO_DIR override + /api/health readiness probe (UIR-P0)
- **tools:** metric-replay — replay a configured metric set with fake data
- **ui:** harness mode — golden-flow record/replay inside the real server (UIR-P0)
- **ui:** golden-flows Playwright scaffold + first recorded flow (UIR-P0)
- **ui:** SPA testability pass — aria contract strings + structural stamps (UIR-P0)
- **ui:** golden flows — bind-session + browse-open-queries; record-mode flow independence (UIR-P0)
- **ui:** golden flows complete — all nine flows recorded and 5x-green (UIR-P0)
- **ui:** compare-sequences — the API-sequence equivalence oracle (UIR-P0)
- **ui:** migration-matrix generator — the UIR-P2 work queue (UIR-P0 #257)
- **ui:** web-react scaffold — Vite + React 19 + strict TS + Mantine 9 (UIR-P1 #260)
- **ui:** generated browser contracts + lockstep guards (UIR-P1 #261)
- **ui:** web-react app shell — routing, dark theme, session pill; parity flows green (UIR-P1 #262)
- **ui:** web-react op-editor toolbox — zod-form, discovery widgets, chips, op-note, help catalog (UIR-P2 #263)
- **ui:** port service-diagnostics page to web-react (UIR-P2)
- **ui:** port TAS op-tree editor slice to web-react (UIR-P2)
- **ui:** port MM QuerySpecifier visual editor to web-react (UIR-P2)
- **ui:** port NASSQL step editor to web-react (UIR-P2)
- **ui:** port query-editor save round-trip to web-react (UIR-P2)
- **ui:** port output-pane slice to web-react (UIR-P2)
- **ui:** port queries-list left-panel browser to web-react (UIR-P2)
- **ui:** port home topology graph core to web-react (#266 PR1)
- **ui:** port style-drawer to web-react (UIR-P2)
- **ui:** add ServicePicker React component (service-picker slice WIP)
- **ui:** wire ServicePicker into HomeGraphPage + add unit tests (UIR-P2 service-picker slice)
- **ui:** port TRAVERSE op editor to web-react (UIR-P2)
- **ui:** port ColumnInput component to web-react (UIR-P2)
- **ui:** port dirty-confirm-dialog to web-react (UIR-P2)
- **ui:** port state-tree (VertexStateFilter) editor to web-react (UIR-P2)
- **ui:** port NASSQL FILTER predicate tree to web-react (UIR-P2)
- **ui:** port TasOpJoin editor to web-react (UIR-P2)
- **ui:** port NASSQL agg spec-row editor to web-react (UIR-P2)
- **ui:** port NASSQL ORDER step editor to web-react (UIR-P2)
- **ui:** port NASSQL WQL op editor to web-react (UIR-P2)
- **ui:** port NASSQL queryRange editor to web-react (UIR-P2)
- **ui:** port saved-query picker to web-react (UIR-P2)
- **ui:** port NASSQL SCRIPT op editor to web-react (UIR-P2)
- **ui:** port WINDOW_CALENDAR op editor to web-react (UIR-P2)
- **ui:** port NASSQL GROUP op editor to web-react (UIR-P2)
- **ui:** port NASSQL TOP/BOTTOM op editor to web-react (UIR-P2)
- **ui:** port NASSQL KEEP op editor to web-react (UIR-P2)
- **ui:** serve React by default from `dx-do ui start`; add `ui start-ng` for legacy Angular
- **ui:** NASSQL editor step lifecycle controls + top-level options (UIR-P3 G4)
- **ui:** TAS results — click "other attributes" to see all attributes in a dialog
- **ui:** MM results — click the attributes cell to see all attributes in a dialog
- **ui:** cut the released binary over to the React UI + ungate ui start (UIR-P3 #267)
- **ui:** inventorize handlers, local drafts store, /api/inventorize routes + simulate engine
- **ui:** Inventorize page — rule editor, local drafts, simulation pane
- **ui:** replace placeholder glyph icons with Material icons (react-icons)
- **ui:** non-modal JEXL reference window for inventorize custom attributes
- **ui:** simulation Associated metrics table (source/attribute) replaces metric-id list

### 🩹 Fixes

- **cli:** dev launcher crashed without shell $_; stems generator ANSI/stderr robustness
- **cli:** generate-embedded-assets must not be nx-cached (gitignored inputs hash to nothing)
- **cli:** channel import no longer overwrites nonzero policy keyLevels
- **deps:** npm audit fix — fast-uri host-confusion advisories (high)
- **deps:** clear all npm audit advisories (17 -> 0)
- **harness:** slice-port tolerates stringified workflow args
- **harness:** slice-port forbids git stash — the stash stack is shared across worktrees
- **harness:** slice-port mandates early WIP commits (uncommitted work is unrecoverable under interference)
- **ui:** record-mode home seeding from committed seed-home, not the developer's live ~/.dxdo
- **ui:** drop eslint-disable directives for the uninstalled react-hooks rule
- **ui:** Save disabled state means clean-after-refetch; restore canonical port 4498
- **ui:** cancel in-flight discovery fetches before refresh-all reset
- **ui:** address #310 review — cancel rejection, keep-alive slash, test determinism
- **ui:** re-fit cytoscape on reveal only after a hidden-viewport layout
- **ui:** refetch queries list and reset selection on tenant rebind
- **ui:** restore canonical harness port 4498 (worktree override leak)
- **ui:** restore canonical port 4498; carry alias provenance note into column-flow
- **ui:** restore canonical harness port 4498 (worktree override leak)
- **ui:** restore canonical harness port 4498 (worktree override leak)
- **ui:** restore canonical port 4498; honest test name for the op-picker render check
- **ui:** restore canonical harness port 4498 (worktree override leak)
- **ui:** restore canonical harness port 4498 (worktree override leak)
- **ui:** restore canonical harness port 4498 (worktree override leak)
- **ui:** visible toast when copying a query path (Closes #335)
- **ui:** make NASSQL querySpecifier interactive + correctly labeled (UIR-P3 G3)
- **ui:** pin queries-list header/filter, scroll only the list (independently of the editor)
- **ui:** bound AppShell.Main to the viewport so pages scroll internally
- **ui:** make query-editor tab panels use the full vertical space
- **ui:** wrap long MM attribute/name values instead of widening the table
- **ui:** type the MM query handoff in simulateInventorizeRuleHandler
- **ui:** FilterChipsSection Mantine Grid typing; docs: inventorize calibration ledger
- **ui:** blank inventorize rule name — crash on create, 400 on simulate; rename Local drafts

### 🔥 Performance

- **ui:** swap home-graph layout cose → fcose

### 💅 Refactors

- **cli:** delete the 29 AGR-P3-deprecated commands (sunset 7.1.0)
- **cli:** restore managementmodule update — mis-curated, customer-used
- **client:** InventoryService inventorize methods — Zod validation, save upsert, no stdout leak
- **ui:** split query editor and results into two panes (UIR-P3 G2)
- **ui:** move Save/Run/Delete into the query pane tab row
- **ui:** retire the Angular tree, mirrors, and Prime deps (UIR-P3 #268)
- **ui:** remove session-core re-export shim (sunset 7.1.0)

### 📖 Documentation

- **build:** record @hono/node-server audit acceptance + SKIP_NPM_AUDIT guidance
- **cli:** ui.md — Inventorize page section (no-test-mode warnings, drafts, simulation)
- **ui:** golden-flow harness knowledge capture — dev loop, determinism rules, Playwright fieldcraft
- **ui:** UIR Angular→React port retrospective (self-contained HTML)
- **ui:** revise UIR retrospective for a Sales-Engineering audience

### ✅ Tests

- **ui:** oracle hardening — nested seed flow, bound diagnostics re-record, analytics types guard
- **ui:** add unit tests for DirtyConfirmDialog (UIR-P2)
- **ui:** make the script-editor onChange test a real assertion
- **ui:** drive the window-calendar mutations through the real Select portal

### ❤️ Thank You

- Claude Fable 5
- Claude Opus 4.8
- z

## 7.0.1 (2026-07-21)

### 🚀 Features

- **agentic-gen:** isOneOf ratchet — imperative enum sites only move down
- **agentic-gen:** tool-manifest extraction + validate-grounding-refs (warn)
- **agentic-gen:** routing corpus section — the MCP-vs-Bash rule as data
- **agentic-gen:** unified dxdo:gen marker blocks
- **ci:** single-builder release workflows — build once, smoke exact, publish everywhere
- **claude:** one coherent dx-do plugin — hooks, foundation skill, tenant_info, queries module
- **cli:** agent-trustworthy CLI — guard verdict engine, tenant readOnly floor, non-TTY + pipe fixes
- **cli:** frictionless agentic onboarding — agentic setup, agentic doctor, config create fix
- **cli:** registry enrichment seams — invokeStructured, declarative args, lifecycle
- **cli:** identity cache — cold-start banner RPC eliminated on cache hit
- **cli:** command-search engine + search-quality fixture suite
- **cli:** help find / help describe + cli MCP module (cli_find, cli_describe)
- **cli:** queries list / get / run — saved-query store access from the CLI
- **cli:** deprecatedNote — the sunset + replacement pointer on deprecated commands
- **client:** SLI composition model — builders, invariants, previews, delete
- **corpus:** the operate activity — operator flow, operations cookbooks, alert-linkage lexicon, operator skill
- **corpus:** entity-type→metrics bridge — the missing recipe behind 'which X is slowest?'
- **corpus:** metric.attr.metric_name in the entity-type→metrics bridge — exact-match, no regex
- **corpus:** lexicon synonyms[] + commandGroups[] — task vocabulary for command search
- **harness:** e2e catalogs for the 6 uncovered groups + group↔catalog parity check
- **harness:** the release gate — versioned prompt suite + fatal drift validators
- **harness:** model observability + pinning
- **harness:** config-coherent assertion — the split-brain regression guard
- **harness:** projection A/B machinery — env arm lever + arm-verified cell driver
- **harness:** projection A/B burn 1 — transcript-based arm verification + report
- **harness:** direct-demand suite prompts for projection burn 2
- **harness:** projection A/B burn 2 — direct demand yields full adoption
- **harness+cli:** AGR-P6 groundwork — audit lint rules, effort metrics, upcoming-maintenance prompt
- **mcp:** external-module seam + cli module id
- **mcp+cli:** in-process projection runner behind surface=experiment
- **release:** verify-release preflight — predicts complete-cli-(ga|beta) success
- **release:** tool-manifest freshness check + dist-less gate harness — #181 #201
- **release:** bin/duplicate-release.sh — internal release = download + republish
- **release:** bin/ship.sh — one-command release day with a typed post-CI challenge
- **release:** bin/install-release.sh — install a released binary from zoobroker
- **release:** one-line curl installer for the customer channel
- **sli:** full group lifecycle — compose, tune, inspect, remove, delete
- **sli:** zero-match filter diagnosis — exonerate real uncataloged fields, flag likely typos
- **tenant:** new command group — tenant maintenance reads the Broadcom status page
- **tooling:** per-group CLI test shortcut — npm run test-command-group
- **uapd:** unified-alert-pipeline-driver premise probe — 15s metric publisher with stepped values
- **uapd:** full driver — scenario-encoded matrix with setup/publish/verify/teardown phases
- **uapd:** tier N — NEQ escalation-hypothesis discrimination cells
- **uapd:** package-local tools + thin phase scripts — residue checker and alarm inspector
- **uapd:** HTML run report + full execution-process README
- **uapd:** tier S — closeWithNoData / silence semantics
- **uapd:** tier K — ANY/ALL combineOperator over 3-metric groupings
- **uapd:** recovery phase — every run now drives its alarms closed before ending

### 🩹 Fixes

- **agentic-gen:** release gate validates COMMITTED state — #189 beta-publish failure
- **agentic-gen:** gate resolves workspace imports from committed src — #189 round 3
- **cli:** Claude-interaction polish — json purity, listing exit codes, guard redirects, tenant line
- **cli:** plugin tenant binding — read persisted pluginConfigs when spawn env lacks the dialog value; rename dialog to 'dx-do profile'
- **cli:** typecheck burn-down — workspace goes green
- **cli:** truthful existence checks + targeted retries for the gate flake
- **cli:** retry marks via a typed wrapper — bun's options object vs jest-style types
- **cli:** DXDO_CONFIG_ALIAS honored by the config loader + tenant selection surfaced to agents
- **cli:** bun bundle targets depend on session-core:build — #189 round 4
- **cli:** bare-group usage listing no longer advertises deprecated commands
- **cli:** valid MutationClass in group-listing test — unblocks the gate typecheck
- **corpus:** un-orphan universe/service/application entity docs + extend the leak guard
- **corpus:** route named-service state questions to the service management surface
- **deps:** npm audit → 0 vulnerabilities — hey-api 0.99 + scoped js-yaml override
- **deps:** resolve npm audit advisories (6 high, 1 low -> 0)
- **harness:** release-gate report travels with the push
- **harness:** harness-now guards tracked changes only
- **harness:** empty MODEL_ARGS expansion under set -u on bash 3.2
- **harness:** release gate enforces suite coverage; per-unit time/token deltas
- **harness:** stem lexer no longer parses shell redirections as commands
- **harness:** tenant-stated-first no longer counts grounding reads as tenant work
- **installer:** per-architecture detection with Rosetta handling
- **mcp:** single writer per dist + typecheck ordering; session-core publish guard — #210 #207
- **release:** verify-release checks node_modules sync — #189 round 2
- **release:** job timeouts on all workflows + explicit tag-push remote — #223 #205
- **release:** explicit release.projects — session-core rejoins lockstep versioning
- **release:** duplicate-release resume message says what it does
- **sli:** finish the column↔filter-field alignment — sourceName and attributeName
- **uapd:** verify severity from alarm lifecycle events — NEQ 'never escalates' was a measurement artifact
- **uapd:** match alarms by alert-name prefix — ALL-combine alarms carry no host field
- **ui:** dead validation display, dropped --unknown styling, CSS comment swallowing; warning-clean build — #212 #213

### 🔥 Performance

- **harness:** concurrent suite fan-out + evaluator manifest cache + codesign skip

### 💅 Refactors

- **build:** graph-native ordering — ^build targetDefaults + edge diet
- **build:** cacheable generation targets with complete inputs
- **build:** single writer per dist + dist-less gate green — #217 #201
- **build:** npmjs-native lockfile — the registry split-brain ends
- **build:** retire install-npmjs — plain npm ci everywhere; gate guards the lockfile registry
- **ci:** delete workflow Build-lists — the graph orders the build
- **claude-plugin:** skills thin rewrite — generated routing table + discoverability contract
- **cli:** rename agent.readOnly → top-level readOnly on tenant profiles
- **cli:** declarative-enum retrofit sweep 1 — 33 isOneOf sites become enumValues
- **cli:** AGR-P3 curation marks — 41 agent-hidden + 29 deprecated
- ⚠️  **cli:** rename agentic setup → agentic setup-claude
- **cli:** bundle.mjs version injection + graph-native build bodies
- ⚠️  **mcp:** 7.0 MCP breaking window — curated-core cleanup
- **release:** complete-cli-* ends at the tag push — publishing leaves the laptop
- **session-core:** extract session + handlers + query store from ui
- **sli:** SLI-group nomenclature — the top-level construct is a group of SLIs/SLOs/alerts
- **uapd:** single shared source per run — cells differentiated by attribute name

### 📖 Documentation

- three stale-claim fixes from the audit (AGR-P0)
- dependency diagrams + package docs for @dx-do/session-core
- base docs learn the AGR-P2..P5 surface + nightly launchd installer
- add @dx-do/analytics to the root CLAUDE.md packages table
- **agr:** record the projection hybrid decision + detector playbook
- **build:** verify-release preflight section
- **build:** BUILD.md rewritten wholesale for the single-builder topology
- **corpus:** lexicon commandGroups repoint graph → tas
- **harness:** how to add an agentic integration test
- **internal:** Service Universe design note — HAR-grounded API surface for 7.0
- **internal:** BUSR design intent draft — single-builder + graph-native target design
- **internal:** BUSR design doc approved — phases filed (P2 #214, P3 #215, P4 #216)
- **plans:** README self-references updated to docs/plans
- **release:** regenerate the release anatomy from the live beta.4 run
- **skills:** repoint dead packages/client/bin/queries refs (AGR-P0)
- **skills:** replace python3 extraction examples with jq (AGR-P0)
- **skills:** cli-commands learns the AGR-P1/TSG-P1 authoring rules
- **uapd:** alerting-pipeline test matrix — 62 cells across type/operator/resolution/periods/lifecycle tiers
- **uapd:** ground the matrix in live API shapes — resolution=frequency(ms), MAJOR=warningThreshold, CRITICAL=errorThreshold
- **uapd:** metric attributes schema — waveform behavior in description, verified round-trip
- **uapd:** tier B answered — 15s data evaluates correctly at 60s and 6m alert resolutions
- **uapd:** HIGHLIGHTS.md — shareable campaign summary incl. the NEQ severity discovery
- **uapd:** closeWithNoData answered — tier S 4/4 green with measured close timing
- **uapd:** combo1 findings — ANY is per-metric alarms; ALL never fires (candidate pipeline bug)
- **uapd:** ALL false-fires re-attributed to new-metric membership-resolution lag
- **uapd:** package CLAUDE.md — tier-authoring recipe, empirical rules, and the debug order
- **uapd:** spell out the build model — nothing to build, one client-build prerequisite, no typecheck gate
- **uapd:** original plan document for the unified alert-pipeline driver
- **ui:** PrimeNG version ceiling — 21.x is the MIT line, never cross it

### ✅ Tests

- **cli:** agentic e2e catalog — read-only smokes (AGR-P0)
- **cli:** search fixtures robust to suite-order registry drift

### ⚠️  Breaking Changes

- **cli:** rename agentic setup → agentic setup-claude
- **mcp:** 7.0 MCP breaking window — curated-core cleanup
  the MCP tool discovery_services is removed (use
  discovery_service_hierarchy — its byName keys are the flat name list)
  and module.ui no longer parses (use module.queries). After upgrading:
  re-run 'dx-do agentic setup', then reconnect the MCP in your host.
  'dx-do agentic doctor' flags stale installs.
  Closes #76, #77, #78, #79, #80, #81 (AGR-P4, epic #33) — manual close
  on merge, base is beta.
  Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01HEihYZXXukKsckLFp6rcP9

### ❤️ Thank You

- Claude Fable 5
- z

## 7.0.1-beta.6 (2026-07-18)

This was a version bump only, there were no code changes.

## 7.0.1-beta.5 (2026-07-18)

### 🚀 Features

- **release:** bin/ship.sh — one-command release day with a typed post-CI challenge
- **release:** bin/install-release.sh — install a released binary from zoobroker
- **release:** one-line curl installer for the customer channel

### 🩹 Fixes

- **release:** duplicate-release resume message says what it does

### 💅 Refactors

- **build:** retire install-npmjs — plain npm ci everywhere; gate guards the lockfile registry

### 📖 Documentation

- **build:** BUILD.md rewritten wholesale for the single-builder topology
- **release:** regenerate the release anatomy from the live beta.4 run
- **ui:** PrimeNG version ceiling — 21.x is the MIT line, never cross it

### ❤️ Thank You

- Claude Fable 5
- z

## 7.0.1-beta.4 (2026-07-17)

### 🚀 Features

- **ci:** single-builder release workflows — build once, smoke exact, publish everywhere
- **release:** tool-manifest freshness check + dist-less gate harness — #181 #201
- **release:** bin/duplicate-release.sh — internal release = download + republish

### 🩹 Fixes

- **cli:** bare-group usage listing no longer advertises deprecated commands
- **cli:** valid MutationClass in group-listing test — unblocks the gate typecheck
- **harness:** stem lexer no longer parses shell redirections as commands
- **mcp:** single writer per dist + typecheck ordering; session-core publish guard — #210 #207
- **release:** job timeouts on all workflows + explicit tag-push remote — #223 #205
- **release:** explicit release.projects — session-core rejoins lockstep versioning
- **ui:** dead validation display, dropped --unknown styling, CSS comment swallowing; warning-clean build — #212 #213

### 💅 Refactors

- **build:** graph-native ordering — ^build targetDefaults + edge diet
- **build:** cacheable generation targets with complete inputs
- **build:** single writer per dist + dist-less gate green — #217 #201
- **build:** npmjs-native lockfile — the registry split-brain ends
- **ci:** delete workflow Build-lists — the graph orders the build
- **cli:** bundle.mjs version injection + graph-native build bodies
- **release:** complete-cli-* ends at the tag push — publishing leaves the laptop

### 📖 Documentation

- **internal:** BUSR design intent draft — single-builder + graph-native target design
- **internal:** BUSR design doc approved — phases filed (P2 #214, P3 #215, P4 #216)

### ❤️ Thank You

- Claude Fable 5
- z

## 7.0.1-beta.3 (2026-07-16)

This was a version bump only, there were no code changes.

## 7.0.1-beta.2 (2026-07-15)

### 🚀 Features

- **agentic-gen:** isOneOf ratchet — imperative enum sites only move down
- **agentic-gen:** tool-manifest extraction + validate-grounding-refs (warn)
- **agentic-gen:** routing corpus section — the MCP-vs-Bash rule as data
- **agentic-gen:** unified dxdo:gen marker blocks
- **cli:** registry enrichment seams — invokeStructured, declarative args, lifecycle
- **cli:** identity cache — cold-start banner RPC eliminated on cache hit
- **cli:** command-search engine + search-quality fixture suite
- **cli:** help find / help describe + cli MCP module (cli_find, cli_describe)
- **cli:** queries list / get / run — saved-query store access from the CLI
- **cli:** deprecatedNote — the sunset + replacement pointer on deprecated commands
- **corpus:** lexicon synonyms[] + commandGroups[] — task vocabulary for command search
- **harness:** e2e catalogs for the 6 uncovered groups + group↔catalog parity check
- **harness:** the release gate — versioned prompt suite + fatal drift validators
- **harness:** model observability + pinning
- **harness:** config-coherent assertion — the split-brain regression guard
- **harness:** projection A/B machinery — env arm lever + arm-verified cell driver
- **harness:** projection A/B burn 1 — transcript-based arm verification + report
- **harness:** direct-demand suite prompts for projection burn 2
- **harness:** projection A/B burn 2 — direct demand yields full adoption
- **harness+cli:** AGR-P6 groundwork — audit lint rules, effort metrics, upcoming-maintenance prompt
- **mcp:** external-module seam + cli module id
- **mcp+cli:** in-process projection runner behind surface=experiment
- **release:** verify-release preflight — predicts complete-cli-(ga|beta) success

### 🩹 Fixes

- **agentic-gen:** release gate validates COMMITTED state — #189 beta-publish failure
- **agentic-gen:** gate resolves workspace imports from committed src — #189 round 3
- **cli:** typecheck burn-down — workspace goes green
- **cli:** truthful existence checks + targeted retries for the gate flake
- **cli:** retry marks via a typed wrapper — bun's options object vs jest-style types
- **cli:** DXDO_CONFIG_ALIAS honored by the config loader + tenant selection surfaced to agents
- **cli:** bun bundle targets depend on session-core:build — #189 round 4
- **corpus:** un-orphan universe/service/application entity docs + extend the leak guard
- **corpus:** route named-service state questions to the service management surface
- **deps:** npm audit → 0 vulnerabilities — hey-api 0.99 + scoped js-yaml override
- **harness:** release-gate report travels with the push
- **harness:** harness-now guards tracked changes only
- **harness:** empty MODEL_ARGS expansion under set -u on bash 3.2
- **harness:** release gate enforces suite coverage; per-unit time/token deltas
- **release:** verify-release checks node_modules sync — #189 round 2

### 🔥 Performance

- **harness:** concurrent suite fan-out + evaluator manifest cache + codesign skip

### 💅 Refactors

- **claude-plugin:** skills thin rewrite — generated routing table + discoverability contract
- **cli:** declarative-enum retrofit sweep 1 — 33 isOneOf sites become enumValues
- **cli:** AGR-P3 curation marks — 41 agent-hidden + 29 deprecated
- ⚠️  **cli:** rename agentic setup → agentic setup-claude
- ⚠️  **mcp:** 7.0 MCP breaking window — curated-core cleanup
- **session-core:** extract session + handlers + query store from ui

### 📖 Documentation

- three stale-claim fixes from the audit (AGR-P0)
- dependency diagrams + package docs for @dx-do/session-core
- base docs learn the AGR-P2..P5 surface + nightly launchd installer
- **agr:** record the projection hybrid decision + detector playbook
- **build:** verify-release preflight section
- **corpus:** lexicon commandGroups repoint graph → tas
- **harness:** how to add an agentic integration test
- **plans:** README self-references updated to docs/plans
- **skills:** repoint dead packages/client/bin/queries refs (AGR-P0)
- **skills:** replace python3 extraction examples with jq (AGR-P0)
- **skills:** cli-commands learns the AGR-P1/TSG-P1 authoring rules

### ✅ Tests

- **cli:** agentic e2e catalog — read-only smokes (AGR-P0)
- **cli:** search fixtures robust to suite-order registry drift

### ⚠️  Breaking Changes

- **cli:** rename agentic setup → agentic setup-claude
- **mcp:** 7.0 MCP breaking window — curated-core cleanup
  the MCP tool discovery_services is removed (use
  discovery_service_hierarchy — its byName keys are the flat name list)
  and module.ui no longer parses (use module.queries). After upgrading:
  re-run 'dx-do agentic setup', then reconnect the MCP in your host.
  'dx-do agentic doctor' flags stale installs.
  Closes #76, #77, #78, #79, #80, #81 (AGR-P4, epic #33) — manual close
  on merge, base is beta.

### ❤️ Thank You

- Claude Fable 5
- z

## 7.0.1-beta.1 (2026-07-12)

### 🚀 Features

- **claude:** one coherent dx-do plugin — hooks, foundation skill, tenant_info, queries module
- **cli:** agent-trustworthy CLI — guard verdict engine, tenant readOnly floor, non-TTY + pipe fixes
- **cli:** frictionless agentic onboarding — agentic setup, agentic doctor, config create fix
- **client:** SLI composition model — builders, invariants, previews, delete
- **corpus:** the operate activity — operator flow, operations cookbooks, alert-linkage lexicon, operator skill
- **corpus:** entity-type→metrics bridge — the missing recipe behind 'which X is slowest?'
- **corpus:** metric.attr.metric_name in the entity-type→metrics bridge — exact-match, no regex
- **sli:** full group lifecycle — compose, tune, inspect, remove, delete
- **sli:** zero-match filter diagnosis — exonerate real uncataloged fields, flag likely typos
- **tenant:** new command group — tenant maintenance reads the Broadcom status page
- **tooling:** per-group CLI test shortcut — npm run test-command-group
- **uapd:** unified-alert-pipeline-driver premise probe — 15s metric publisher with stepped values
- **uapd:** full driver — scenario-encoded matrix with setup/publish/verify/teardown phases
- **uapd:** tier N — NEQ escalation-hypothesis discrimination cells
- **uapd:** package-local tools + thin phase scripts — residue checker and alarm inspector
- **uapd:** HTML run report + full execution-process README
- **uapd:** tier S — closeWithNoData / silence semantics
- **uapd:** tier K — ANY/ALL combineOperator over 3-metric groupings
- **uapd:** recovery phase — every run now drives its alarms closed before ending

### 🩹 Fixes

- **cli:** Claude-interaction polish — json purity, listing exit codes, guard redirects, tenant line
- **cli:** plugin tenant binding — read persisted pluginConfigs when spawn env lacks the dialog value; rename dialog to 'dx-do profile'
- **sli:** finish the column↔filter-field alignment — sourceName and attributeName
- **uapd:** verify severity from alarm lifecycle events — NEQ 'never escalates' was a measurement artifact
- **uapd:** match alarms by alert-name prefix — ALL-combine alarms carry no host field

### 💅 Refactors

- **cli:** rename agent.readOnly → top-level readOnly on tenant profiles
- **sli:** SLI-group nomenclature — the top-level construct is a group of SLIs/SLOs/alerts
- **uapd:** single shared source per run — cells differentiated by attribute name

### 📖 Documentation

- **internal:** Service Universe design note — HAR-grounded API surface for 7.0
- **uapd:** alerting-pipeline test matrix — 62 cells across type/operator/resolution/periods/lifecycle tiers
- **uapd:** ground the matrix in live API shapes — resolution=frequency(ms), MAJOR=warningThreshold, CRITICAL=errorThreshold
- **uapd:** metric attributes schema — waveform behavior in description, verified round-trip
- **uapd:** tier B answered — 15s data evaluates correctly at 60s and 6m alert resolutions
- **uapd:** HIGHLIGHTS.md — shareable campaign summary incl. the NEQ severity discovery
- **uapd:** closeWithNoData answered — tier S 4/4 green with measured close timing
- **uapd:** combo1 findings — ANY is per-metric alarms; ALL never fires (candidate pipeline bug)
- **uapd:** ALL false-fires re-attributed to new-metric membership-resolution lag
- **uapd:** package CLAUDE.md — tier-authoring recipe, empirical rules, and the debug order
- **uapd:** spell out the build model — nothing to build, one client-build prerequisite, no typecheck gate
- **uapd:** original plan document for the unified alert-pipeline driver

### ❤️ Thank You

- Claude Fable 5
- z

## 7.0.1-beta.0 (2026-07-07)

This was a version bump only, there were no code changes.

# 7.0.0 (2026-07-07)

### 🚀 Features

- **cli:** add command safety/usage frontmatter, safe-mode gate, and help commands-json
- **cli:** classify all commands with safety/usage frontmatter
- **cli:** add help commands-safety-md generator + committed safety reference
- **cli:** add service-universe command group (list/get/create/update/delete/export)
- ⚠️  **cli:** replace o2-universe command group with service-universe
- **cli:** verify services exist before service-universe create/update
- **cli:** add service-universe add-access / remove-access (user & group access)
- **cli:** verify user exists before service-universe add-access (users only)
- **client:** add ServiceUniverseService + Zod models (service universes)

### ⚠️  Breaking Changes

- **cli:** replace o2-universe command group with service-universe
  the `o2-universe` command group (list/create/export/services)
  is removed. Use the new `service-universe` group instead:
    o2-universe list      → service-universe list
    o2-universe export    → service-universe get / export
    o2-universe services  → service-universe get
    o2-universe create    → service-universe create
  The O2UniverseService client + models are kept (axa servicify + ui discovery
  still depend on them). Corpus cookbooks/entities and the safety reference are
  updated to point at service-universe; the o2-universe e2e test is removed.
  Co-Authored-By: Claude Opus 4.8 (1M context) <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01HEihYZXXukKsckLFp6rcP9

### ❤️ Thank You

- Claude Opus 4.8 (1M context)
- z

## 6.4.0 (2026-07-06)

### 🩹 Fixes

- **cli:** change onlyLatest to default true flag argument
- **cli:** correct acc list-bundles latest-version ordering across the YYYY->YY change
- **cli:** change arguments  default false flag arguments
- **deps:** resolve npm audit vulnerabilities (14 high -> 0)
- **security:** redact auth tokens from HTTP error logging

### 💅 Refactors

- **cli:** port channel and dashboard commands to buildCommand
- **cli:** port axa, vertex, experience, apm-universe commands to buildCommand
- **cli:** port managementmodule, help, graph, config commands to buildCommand
- **cli:** port service, metric, metrex, trace, perspective, o2-universe, nass to buildCommand
- **cli:** port auth, topographer, tas, sql, jsextension, situation, attribute, asm to buildCommand

### ❤️ Thank You

- Claude Opus 4.8 (1M context)
- z
- zoobroker

## 6.3.5 (2026-07-01)

### 🩹 Fixes

- **cli:** de-duplicate repeated validation error messages

### 💅 Refactors

- **cli:** port acc/agent/alarm commands to buildCommand

### ❤️ Thank You

- Claude Sonnet 5
- Ki Alam

## 6.3.4 (2026-06-30)

### 🚀 Features

- **cli:** add `wql analyze` command + ts() selector extractor
- **nassql:** add WQL source op (model, query editor, cookbook)
- **nassql:** query-range editor + `wql query` CLI command

### ❤️ Thank You

- Claude Opus 4.8 (1M context)
- Ki Alam

## 6.3.3 (2026-06-27)

### 🚀 Features

- **maintenance:** add DXO2 maintenance window commands and MaintenanceService

### ❤️ Thank You

- Claude Opus 4.8
- z

## 6.3.2 (2026-06-26)

### 🚀 Features

- **sli:** add SLI list/export/import commands and SLIService
- **sli:** add include-service and exclude-service commands

### 🩹 Fixes

- **sli:** block import of SLIs bound to multiple services

### ❤️ Thank You

- Claude Opus 4.8
- z

## 6.3.1 (2026-06-25)

### 🚀 Features

- **auth:** add 'auth list-users' command
- **auth:** model ess users v2 and switch list-users to it

### 📖 Documentation

- **all:** create claude resources from cursor skills/rules and improve contributing.md

### ❤️ Thank You

- Claude Opus 4.8
- z

## 6.3.0 (2026-06-24)

### 🚀 Features

- **service:** add create/associate/dissociate/export/import + content editing commands

### 📖 Documentation

- **cli:** fix copy-pasted help text in alarm/event create commands

### ❤️ Thank You

- Claude Opus 4.8
- Claude Opus 4.8 (1M context)
- z

## 6.2.3 (2026-06-14)

### 🩹 Fixes

- **client:** treat empty-string log fields as omitted in temp_fields

### ❤️ Thank You

- Claude Opus 4.8 (1M context)
- z

## 6.2.2 (2026-06-12)

### 🚀 Features

- **cli:** add dashboard-list-by-meta command

### ❤️ Thank You

- Claude Opus 4.8 (1M context)
- z

## 6.2.1 (2026-06-08)

### 🚀 Features

- **cli:** add nass register-and-report and report-by-id commands

### ❤️ Thank You

- Claude Sonnet 4.6 (1M context)
- Ki Alam

## 6.2.0 (2026-06-06)

### 🚀 Features

- add blob file store/fetch/delete commands

### 🩹 Fixes

- **cli:** enforce requiredArgument presence in command validation
- **cli:** require message for log ingest

### 💅 Refactors

- **client:** zod-ify NASS store + log-ingest models/services

### 📖 Documentation

- make Zod the documented route for DataStore models/services
- **client:** add .describe() field docs to audit + features models
- **client:** add .describe() field docs to views + tokens models
- **client:** add .describe() field docs to states + blobstorage models

### ❤️ Thank You

- Claude Opus 4.8 (1M context)
- z
- zoobroker

## 6.1.1 (2026-06-05)

### 💅 Refactors

- **client,cli:** improve log ingest API with typed LogIngestOptions

### ❤️ Thank You

- Claude Sonnet 4.6 (1M context)
- Ki Alam

## 6.1.0 (2026-06-05)

### 🚀 Features

- log ingestion and DataStore write operations
- **client,cli:** DataStore write client for NASS, Metrics Metadata, and TAS store-graph; port nass/tas write commands to buildCommand
- **client,cli:** add direct log ingestion via DXO2 uim_logs pipeline

### 🩹 Fixes

- **deps:** npm audit fix

### 📖 Documentation

- **cli:** add dxLogIngestionURL to configuration help and readme fragment
- **cli:** add dxLogIngestionURL to readme footer fragment

### ❤️ Thank You

- Claude Sonnet 4.6
- Claude Sonnet 4.6 (1M context)
- Ki Alam

## 6.0.4 (2026-06-04)

### 🩹 Fixes

- **ci:** avoid pipefail SIGPIPE in publish-payload guard
- **deps:** resolve npm audit vulnerabilities

### 💅 Refactors

- **cli:** port dashboard-list-by-folder to buildCommand
- **cli:** port folder-list to buildCommand
- **cli:** port dashboard-variables-list and dashboard-search to buildCommand
- **cli:** port high-benefit dashboard commands to buildCommand
- **cli:** add resolveFolderFromArgs utility; port folder commands to 3-way lookup
- **cli:** spread resolveFolderArguments in all folder-scoped commands
- **cli:** move resolveFolderArguments into folder.util and spread in add-folder-tags

### ❤️ Thank You

- Claude Opus 4.8 (1M context)
- Claude Sonnet 4.6
- Ki Alam
- z

## 6.0.3 (2026-06-04)

### 🚀 Features

- **cli:** rewrite embedded dashboard links on folder-import for cross-tenant moves

### 🩹 Fixes

- **ci:** publish-payload guard inspects the real tarball, not npm pack --json

### ❤️ Thank You

- Claude Opus 4.8 (1M context)
- z

## 6.0.2 (2026-06-04)

### 🚀 Features

- **cli:** add flagArgument with defaults, default-value note, auto-boolean
- **cli,client:** APM alert + metricgrouping CRUD parity
- **cli/output:** inter-row separators when any row wraps in wrap mode
- **client,corpus,ui:** ground metric typeEnum bitmask + metricId↔entity round-trips
- **corpus,client,mcp:** teach investigator to size + project minimally before authoring
- **mcp,ui,corpus,client:** read-only alarm surface for the investigator agent
- **ui:** query-editor UX pass — copy path, dirty guard, add-above, field help, FILTER_EXPR + WINDOW_CALENDAR + MM SERVICE pickers
- **ui:** column suggestions for standalone aggregate ops
- **ui:** dedicated ORDER op editor
- **ui:** keep home page alive across navigation; unblock main thread during cose
- **ui:** smarter defaults + load-from-saved-query for NASSQL source ops
- **ui,cli:** surface build version in the sidebar

### 🩹 Fixes

- **cli:** correct misleading "optional argument" error for missing required args
- **cli:** repair alert update-simple/update-summary + add field-by-field tests
- **cli:** emit canonical bare-REGEX shape for APM metricgrouping create
- **cli:** use non-conflicting bundle in acc lifecycle test
- **cli/build:** scope README auto-commit + repair broken exit-code checks
- **client:** drop accidental @dx-do/source export re-add
- **release:** publish-{beta,ga} only ship util/client/cli, not corpus/analytics/metrex-api
- **release:** post-release-push uses 'git push -u all HEAD'
- **ui:** page no longer leaves a blank band below the viewport

### 💅 Refactors

- **cli/managementmodule:** port create + delete to buildCommand
- **ui:** cleanup pass — shared discovery widget, op-helpers, centralized EMPTY_COLUMN_HINTS

### 📖 Documentation

- mirror analytics build into GA workflow + new-package checklist
- restore Build analytics in beta + workflow-mirror invariant
- **cli:** add createCommand→buildCommand porting guide + tenant/testing/util sections
- **plans:** migrate v6 wrap-up plan into plans/z (inaugural committed plan)

### 📦 Build

- **repo:** commit plan-mode plans in-repo, per-user via plansDirectory
- **repo:** replace postinstall with explicit `npm run setup-development`

### ✅ Tests

- **cli:** replace __dirname fixture path with JSON-import + tmp materializer
- **cli:** fail-closed approved-tenant guard for e2e (bun test preload)

### ❤️ Thank You

- Claude Opus 4.7 (1M context)
- Claude Opus 4.8 (1M context)
- Duane Nielsen
- z

## 6.0.1-beta.7 (2026-05-15)

### 🚀 Features

- **client,corpus,ui:** ground metric typeEnum bitmask + metricId↔entity round-trips
- **corpus,client,mcp:** teach investigator to size + project minimally before authoring
- **mcp,ui,corpus,client:** read-only alarm surface for the investigator agent
- **ui:** query-editor UX pass — copy path, dirty guard, add-above, field help, FILTER_EXPR + WINDOW_CALENDAR + MM SERVICE pickers
- **ui:** column suggestions for standalone aggregate ops
- **ui:** dedicated ORDER op editor
- **ui:** keep home page alive across navigation; unblock main thread during cose
- **ui:** smarter defaults + load-from-saved-query for NASSQL source ops
- **ui,cli:** surface build version in the sidebar

### 🩹 Fixes

- **release:** remove npm publish from beta, rename publish to prepublish
- **ui:** page no longer leaves a blank band below the viewport

### 💅 Refactors

- **ui:** cleanup pass — shared discovery widget, op-helpers, centralized EMPTY_COLUMN_HINTS

### 📖 Documentation

- restore Build analytics in beta + workflow-mirror invariant

### ❤️ Thank You

- Claude Opus 4.7 (1M context)
- Ki Alam
- z

## 6.0.1-beta.6 (2026-05-12)

### 📖 Documentation

- mirror analytics build into GA workflow + new-package checklist

### ❤️ Thank You

- Claude Opus 4.7 (1M context)
- z

## 6.0.1-beta.5 (2026-05-12)

This was a version bump only, there were no code changes.

## 6.0.1-beta.4 (2026-05-12)

This was a version bump only, there were no code changes.

## 6.0.1-beta.3 (2026-05-12)

This was a version bump only, there were no code changes.

## 6.0.1-beta.2 (2026-05-12)

### 🚀 Features

- **cli:** add flagArgument with defaults, default-value note, auto-boolean
- **cli,client:** APM alert + metricgrouping CRUD parity
- **cli/output:** inter-row separators when any row wraps in wrap mode

### 🩹 Fixes

- **cli:** correct misleading "optional argument" error for missing required args
- **cli:** repair alert update-simple/update-summary + add field-by-field tests
- **cli:** emit canonical bare-REGEX shape for APM metricgrouping create
- **cli:** use non-conflicting bundle in acc lifecycle test
- **client:** drop accidental @dx-do/source export re-add

### 💅 Refactors

- **cli/managementmodule:** port create + delete to buildCommand

### 📖 Documentation

- **cli:** add createCommand→buildCommand porting guide + tenant/testing/util sections

### ✅ Tests

- **cli:** replace __dirname fixture path with JSON-import + tmp materializer

### ❤️ Thank You

- Claude Opus 4.7 (1M context)
- Duane Nielsen
- z

## 6.0.1-beta.1 (2026-05-10)

This was a version bump only, there were no code changes.

## 6.0.1-beta.0 (2026-05-10)

### 🚀 Features

- **cli/output:** inter-row separators when any row wraps in wrap mode

### ❤️ Thank You

- Claude Opus 4.7 (1M context)
- z

# 6.0.0 (2026-05-10)

### 🚀 Features

- **analytics+ui+mcp+cli:** DXO2 Service Diagnostics
- **catalog:** F1+F2+F3 from agentic foray #1
- **catalog:** M4.1 first wave — investigator-flow grounding (3 entities + 4 cookbooks)
- **catalog:** M3.8 — backfill descriptions on all 29 catalog queries
- **catalog,cli-ui:** move bundled cookbooks into @dx-do/catalog as section #2 (M3.6 commit #5)
- **catalog,cli-ui:** metric-source-names cookbook + scope-axis precedence + run_query reconnaissance nudge
- **catalog,client:** move queries into @dx-do/catalog/queries/all + register section (M3.6 commit #4)
- **claude+mcp:** /test-dxdo-claude-integration harness + DXDO_BIN override + summarize_query_result + lenient run_query.payload
- **claude/investigate:** set DXDO_ENABLE_EXPERIMENTAL_COMMANDS in MCP-server spawn env
- **cli:** add agentic catalog-{sections,section-index,entry} commands
- **cli:** experimental command gate (Stage 4 of 4)
- **cli:** width-aware table output with key spanning + per-column color
- **cli,claude:** embed plugins + agentic extract-claude-plugins command
- **cli,cli-ui:** M3.7 — `dx-do agentic mcp` standalone (stdio MCP server)
- **cli,cli-ui:** per-module MCP permissions (replaces mcpUi=read|write)
- **cli,cli-ui,catalog:** embed SPA + catalog data into the Bun binary
- **cli-ui:** scaffold M1 UI server shell — Fastify + Angular tenant picker
- **cli-ui:** M2.1 backend — query store + TAS execute + layers discovery
- **cli-ui:** M2.2 frontend shell + configAlias rename + config switcher
- **cli-ui:** auto-switch to Run tab when run is triggered
- **cli-ui:** M2.3 visual TAS editor — zod-form + recursive op tree
- **cli-ui:** per-layer attribute discovery + IN-operator value picker
- **cli-ui:** chip-style values input + number serialization for ATTRIBUTE
- **cli-ui:** SERVICE op editor with discovery-driven multiselect
- **cli-ui:** all 31 TAS filter ops in the visual editor
- **cli-ui:** JSON5 query files with inline /* */ descriptions
- **cli-ui:** list rows show description above id, right-rail shows pure JSON
- **cli-ui:** M2.4 — Metadata tab, new-query dialog, Cmd+S, polish
- **cli-ui:** rename Run→Results tab, dim when empty, flag stale results
- **cli-ui:** M2 polish — validation errors, orphan layers, dialogs, comment hint
- **cli-ui:** M2.5 — folder support in left rail (storage + UI)
- **cli-ui:** M3.1 — Metrics Metadata editor end-to-end
- **cli-ui:** MM results table — show metric id as the first column
- **cli-ui:** M3.2 — NASSQL editor end-to-end
- **cli-ui:** M3.3 — partial-run primitive + right-pane Source/Results/Debug
- **cli-ui:** extend run_query preflight guard to NASSQL + Metrics Metadata
- **cli-ui,catalog:** generic catalog_* MCP tools (3) replace per-section tools (4) (M3.6 commit #6)
- **cli-ui,catalog:** M3.8 remainder — empty-payload guard, capability probe, cookbook reorg
- **cli-ui,catalog:** discovery_universes MCP tool — APM + O2 in one call, name-first
- **cli-ui,catalog:** discovery_service_hierarchy MCP tool — DAG view of services
- **cli-ui,cli:** cookbooks dir + agentic CLI group with log-gotcha
- **cli-ui,cli:** M3.5 — MCP server with 18 tools (single-tenant)
- **cli-ui,plugin:** M3.9 + M4.2 + M4.4 — deferred-tool front door, investigator skill, plugin scaffold
- **client:** add acc delete-package command
- **client:** add six read-only acc package commands
- **client:** add typed acc create-package command
- **client:** add acc add-package-bundles and set-bundle-property
- **corpus+cli+mcp:** grounding improvements — entities catalog, lexicon section, investigation cookbooks + schema/learn-tenant CLI
- **corpus/queries:** TAS analytics — COLLECT_COUNTS + COLLECT_ATTRIBUTES patterns
- **home-graph:** scale to large tenants — entity-count gate + service picker
- **home-graph:** per-type random outline+border, drop underlays, new shapes
- **mcp:** expose three UI shortcuts as MCP tools
- **skills:** add datastore-query-author skill with shared knowledge cookbooks
- **ui:** home-page TAS graph viz + sidebar shell + style editor
- **ui/home-graph:** SUBSERVICE + MONITORED_BY edges, TYPE:NAME labels, cose layout
- **ui/home-graph:** canvas PNG download + hide DXO2_SERVICE labels by default
- **ui/nassql-editor:** GROUP / AGG / KEEP / TOP / BOTTOM dedicated visual editors
- **ui/nassql-editor:** hybrid static + empirical column-name hints for GROUP / KEEP / TOP / BOTTOM / AGG inner rows
- **ui/nassql-editor:** alias-prefixed column variants in hints + dedicated SCRIPT op editor
- **ui/nassql-editor:** pipeline-based attribute probe for FROM / FROM_DATA + metric.id in static cols
- **ui/nassql-editor:** "Run JUST this step" button on FROM / FROM_METADATA + default SCRIPT template
- **ui/output:** Raw response tab + per-attribute multiselect columns in TAS results table
- **ui/queries-list:** filter input + scrollable list + 2-line description clamp + type-tag-first layout
- **ui/queries-list:** sort by mtime desc per folder + refresh button
- **ui/queries-list:** per-row mtime next to the id footer
- **ui/tas-editor:** wrap-in-parent-op affordance + op-note moved below selector
- **ui/tas-editor:** numeric chips for array<number> fields + top-level options expansion
- **ui/tas-editor:** STATUS op visual editor + corpus gotcha for state-filter no-op
- **ui/tas-editor:** TRAVERSE op visual editor (per-step recipe + recursive next-chain + inner vertex/edge filter editors)

### 🩹 Fixes

- **build:** postinstall seeds packages/cli/src/generated/embedded-assets.ts on fresh clones
- **build:** generate-embedded-assets ensures OUT_DIR exists before write
- **claude/investigate:** plugin.json `author` must be an object, not a string
- **cli:** getVersion() type-guards BUILD_VERSION substitution against non-string values
- **cli,claude:** extract a self-contained marketplace, install via /plugin slash commands
- **cli-ui:** unfreeze the visual editor on array-field ops + LAYER multiselect
- **cli-ui:** default MM clamp=500 + results-table overflow no longer pushes panes
- **cli-ui:** embedded SPA mime type derived from file path, not URL
- **client:** correct acc createPackage URL and accPostFile path resolution
- **client:** strip server-managed fields from createPackage payload
- **client:** correct acc createPackage URL and accPostFile path resolution
- **client:** strip server-managed fields from createPackage payload
- **ui/nassql-editor:** import NgTemplateOutlet so the alias field actually renders + surface alias on FROM_TABLE / JOIN_DATA

### 💅 Refactors

- **claude:** @dx-do/claude — one package, marketplace + per-activity plugins
- **cli:** migrate acc package-lifecycle commands to buildCommand
- **cli:** rename extract-claude-plugins → extract-claude-marketplace
- **cli-ui:** extract <dx-string-chips> and replace every p-autocomplete chip input
- **corpus:** rename @dx-do/catalog → @dx-do/corpus (Stage 1 of 4)
- **mcp:** extract MCP infrastructure to @dx-do/mcp package (Stage 3 of 4)
- **ui:** rename @dx-do/cli-ui → @dx-do/ui (Stage 2 of 4)

### 📖 Documentation

- rewrite BUILD.md with current build, release & publishing topology
- clarify public remote role and common dev build command in BUILD.md
- post-M3.6/M3.7 cleanup pass — fix stale refs
- **all:** create claude resources from cursor skills/rules and improve contributing.md
- **cli:** document experimental gate in help configuration + README script opens gate
- **cli:** refine help configuration + README invocation patterns + experimental gate section
- **cli,cli-ui:** add `dx-do help agentic-mcp` + dev/testing notes
- **cli,cli-ui:** add `dx-do help ui` + help-doc update rules
- **cli-ui:** capture M2.3 patterns + PrimeNG 21 gotchas in CLAUDE.md
- **cli-ui:** rewrite MCP section for the @dx-do/catalog era (M3.6 commit #7)
- **cli-ui:** tighten CLAUDE.md — drop drift + condense overlap
- **corpus:** sanitize cookbooks for "universal only" + expand published catalog + symlink-pair skills
- **corpus:** NASSQL grounding refresh — alias-as-reference-scope, GROUP context-dependent collapse, FROM-isolation diagnostic, SCRIPT signature, metric.id everywhere, TOP/BOTTOM defaults
- **corpus/gotchas:** NASSQL — `alias` does NOT prefix output column names
- **corpus/tas:** includeStatus + states[] response shape — full reference + numeric mapping + sa://sa_status rollup
- **cursor-research:** capture May 2026 Cursor 2.5 plugin findings + refresh docs index
- **datastore/cookbooks:** refresh all three cookbooks with authoritative JSDoc pointers and schema corrections
- **datastore/metrics-metadata:** comprehensive JSDoc + .describe() for all Metrics Metadata schemas
- **datastore/nassql:** comprehensive JSDoc + .describe() for all NASSQL operation and predicate schemas
- **datastore/tas:** comprehensive JSDoc + .describe() for all TAS filter, query, and response schemas
- **ui:** hard-won conventions from the home-graph build, ready for reuse

### ✅ Tests

- **cli:** add acc package lifecycle e2e and smoke entries

### ❤️ Thank You

- Claude Opus 4.7 (1M context)
- Cursor
- Duane Nielsen
- Ki Alam
- z

## 5.2.44 (2026-05-01)

### 🚀 Features

- **client+cli:** implement audit query endpoint with proper schema and add audit query CLI command

### ❤️ Thank You

- Ki Alam

## 5.2.43 (2026-05-01)

### 🚀 Features

- **client,cli:** add layer discovery to DataStoreTASService and inventory layers command

### 🩹 Fixes

- **ci:** reset LASTEXITCODE after Windows smoke test binary invocation

### ❤️ Thank You

- Ki Alam

## 5.2.42 (2026-05-01)

### 🩹 Fixes

- **cli:** pass --no-config to dx-do in generate-readme.sh to prevent CI hang

### ❤️ Thank You

- Ki Alam

## 5.2.41 (2026-04-30)

### 🚀 Features

- add datastore-query-library skill for iterative query authoring
- **client:** add deep query library for demo-prod tenant
- **client:** add 6 DataStore service clients (states, views, audit, blob storage, tokens, features)
- **client+cli:** expose DataStore TAS/NASSQL/MetricsMetadata in monolith and migrate tas query-json + nass query commands

### 🩹 Fixes

- **cli:** include previousMMId in o2-alert update save body
- **client+cli:** correct o2-alert delete body shape and add chained o2 e2e test

### 📖 Documentation

- **rules:** add release-and-publishing rule capturing dual-remote/dual-publish topology
- **skill:** augment datastore-query-library with discovery-first workflow
- **skill:** clarify query-org rules in datastore-query-library

### ❤️ Thank You

- Duane Nielsen
- Ki Alam

## 5.2.40 (2026-04-30)

### 🩹 Fixes

- **ci:** write build.env to workspace root for standalone Nx target invocation

### 📖 Documentation

- **cli:** add step-by-step comments to o2-* command execution functions

### ❤️ Thank You

- Ki Alam

## 5.2.39 (2026-04-30)

### 📖 Documentation

- **client:** add JSDoc for datastore services to aid AI coding assistants

### 📦 Build

- add cross-platform binary smoke tests to CI

### ❤️ Thank You

- Ki Alam

## 5.2.38 (2026-04-30)

### 🚀 Features

- **client:** restrict PlatformAlert resolution, operator, and combinationMode types

### 🩹 Fixes

- **cli:** missing e2e tests added

### ❤️ Thank You

- Ki Alam

## 5.2.37 (2026-04-30)

### 🚀 Features

- **cli:** add o2-managementmodule CRUD commands and buildCommand cursor rule
- **cli:** add o2-metricgrouping and o2-alert CRUD commands
- **client:** add DataStore Zod models, services, JSON schemas, and validation driver
- **client:** add platform management module, metric grouping, and alert models and services

### 📖 Documentation

- **client:** api docs generation v1
- **client:** api docs generation v1
- **client:** regenerate API documentation

### ❤️ Thank You

- Ki Alam

## 5.2.36 (2026-04-25)

### 🚀 Features

- **build:** added gh distribution command
- **cli:** lexicological improvement for usage with claude

### ❤️ Thank You

- Ki Alam

## 5.2.35 (2026-04-25)

### 🩹 Fixes

- **build:** disable tui for project entirely

### ❤️ Thank You

- Ki Alam

## 5.2.34 (2026-04-25)

### 🩹 Fixes

- **client:** missing comma in package.json

### 📖 Documentation

- **client:** add README with configuration and usage patterns

### ❤️ Thank You

- Ki Alam

## 5.2.33 (2026-04-25)

This was a version bump only, there were no code changes.

## 5.2.32 (2026-04-25)

### 🚀 Features

- **build:** prepare for github.com release chapter 2, improve diagnostics for test.
- **build:** prepare for github.com release chapter 2, improve diagnostics for test.
- **build:** prepare for github.com release chapter 2, improve diagnostics for test.
- **build:** prepare for github.com release chapter 2, improve diagnostics for test.
- **build:** prepare for github.com release chapter 2, improve diagnostics for test.
- **build:** fixing nx complete publish and github action build dependencies.

### ❤️ Thank You

- Ki Alam

## 5.2.31 (2026-04-24)

### 🚀 Features

- **build:** prepare for github.com release chapter 2, improve diagnostics for test.

### ❤️ Thank You

- Ki Alam

## 5.2.30 (2026-04-24)

### 🚀 Features

- **build:** prepare for github.com release chapter 2, improve diagnostics for test.

### ❤️ Thank You

- Ki Alam

## 5.2.29 (2026-04-24)

### 🚀 Features

- **build:** prepare for github.com release chapter 2
- **build:** prepare for github.com release chapter 2
- **build:** prepare for github.com release chapter 2
- **build:** prepare for github.com release chapter 2
- **build:** prepare for github.com release chapter 2, improve diagnostics for test.

### ❤️ Thank You

- Ki Alam

## 5.2.28 (2026-04-24)

### 🚀 Features

- **build:** prepare for github.com release
- **cli+client:** add simple inventory/service lookup functions

### ❤️ Thank You

- Ki Alam

## 5.2.27 (2026-04-01)

### 🚀 Features

- **cli+client:** add inventorize crud

### ❤️ Thank You

- Ki Alam

## 5.2.26 (2026-03-22)

### 🚀 Features

- **cli:** new service slis list command
- **client:** new service sli api

### ❤️ Thank You

- Ki Alam

## 5.2.25 (2026-03-18)

### 🚀 Features

- **cli:** new inventory attributes and metrics commands
- **client:** new inventory attributes and metrics methods for InventoryService

### ❤️ Thank You

- Ki Alam

## 5.2.24 (2026-03-10)

### 🚀 Features

- **cli:** new inventory search command
- **client:** new inventory service with initial search

### ❤️ Thank You

- Ki Alam

## 5.2.23 (2026-03-08)

### 🚀 Features

- **cli:** service overview and metrics commands
- **client:** service overview and metrics surface

### ❤️ Thank You

- Ki Alam

## 5.2.22 (2026-02-28)

### 🚀 Features

- **cli:** situation summary command to show ai summary
- **client:** provided access to situation ai summary

### ❤️ Thank You

- Ki Alam

## 5.2.21 (2026-02-18)

### 🚀 Features

- **cli:** improve user search results

### ❤️ Thank You

- Ki Alam

## 5.2.20 (2026-02-14)

### 🚀 Features

- **cli:** add create (non-change) event command
- **client:** add create (non-change) event

### 🩹 Fixes

- **cli:** fix spurious warnings for ignored prefix arguments from new command builder

### 📖 Documentation

- **client:** basic jsdoc

### ❤️ Thank You

- Ki Alam

## 5.2.19 (2026-02-13)

### 🚀 Features

- **cli:** add custom and custom_num field support
- **client:** add create alarm via jarvis to event service
- **client:** add create alarm and added custom field support to create change event also.

### ❤️ Thank You

- Ki Alam

## 5.2.18 (2026-02-13)

### 🚀 Features

- **cli:** added commands for creating and querying change events
- **client:** create change events v1
- **client:** model and service for creating and querying change events
- **client:** added additional header support to oiPost

### 🩹 Fixes

- **cli:** ensure command builder respects argument changes for output handler

### ❤️ Thank You

- Ki Alam

## 5.2.17 (2026-02-10)

### 🩹 Fixes

- **client:** more reliable postman output on exit even if error

### ❤️ Thank You

- Ki Alam

## 5.2.16 (2026-02-07)

### 🩹 Fixes

- **client:** add id to LogEntry union

### ❤️ Thank You

- Ki Alam

## 5.2.15 (2026-02-05)

### ✅ Tests

- **cli:** split tests for axa

### ❤️ Thank You

- Ki Alam

## 5.2.14 (2026-02-05)

This was a version bump only, there were no code changes.

## 5.2.13 (2026-02-04)

### 🩹 Fixes

- **cli:** treat log query severities as optional

### ❤️ Thank You

- Ki Alam

## 5.2.12 (2026-02-01)

### 🩹 Fixes

- **util:** simplified / clarified frequency calcuation

### ❤️ Thank You

- Ki Alam

## 5.2.11 (2026-02-01)

### 🚀 Features

- **cli:** added related alarm frequency analysis

### 🩹 Fixes

- **build:** added clarification of audit skipping

### ❤️ Thank You

- Ki Alam

## 5.2.10 (2026-02-01)

### 🚀 Features

- **cli:** get related alarms for alarm

### ❤️ Thank You

- Ki Alam

## 5.2.9 (2026-01-31)

### 🚀 Features

- **cli:** get related alarms for alarm

### ❤️ Thank You

- Ki Alam

## 5.2.8 (2026-01-29)

### 🩹 Fixes

- **cli:** use severities argument for log query

### ❤️ Thank You

- Ki Alam

## 5.2.7 (2026-01-29)

This was a version bump only, there were no code changes.

## 5.2.6 (2026-01-28)

### 🩹 Fixes

- **client:** improve situation alarm type

### ❤️ Thank You

- Ki Alam

## 5.2.5 (2026-01-28)

### 🩹 Fixes

- **client:** annotate webhook trigger body with alarmType="situation"

### ❤️ Thank You

- Ki Alam

## 5.2.4 (2026-01-28)

### 🚀 Features

- **cli:** add alarm webhook triggerring

### ❤️ Thank You

- Ki Alam

## 5.2.3 (2026-01-28)

### 🩹 Fixes

- **cli:** test deadline extension

### ❤️ Thank You

- Ki Alam

## 5.2.2 (2026-01-28)

### 🚀 Features

- **cli:** trigger webhook notification for situations

### ❤️ Thank You

- Ki Alam

## 5.2.1 (2026-01-27)

### 🩹 Fixes

- **test:** increase timeout for alert tests because of API slowness

### ❤️ Thank You

- Ki Alam

## 5.2.0 (2026-01-27)

This was a version bump only, there were no code changes.

## 5.1.26 (2026-01-27)

### 🩹 Fixes

- **cli): use v2 services for mm, mg, alert, calculator feat(core:** implement v2 services for mm, mg, alert, calculator

### ❤️ Thank You

- Ki Alam

## 5.1.25 (2026-01-25)

### 🚀 Features

- **cli): added service dependency-graph v1 feat(client:** added service.getDependencyGraph

### ❤️ Thank You

- Ki Alam

## 5.1.24 (2026-01-18)

### 🩹 Fixes

- **cli): use latest APIs for alerts and managementmodules fix(client:** use latest APIs for alerts and managementmodules

### ❤️ Thank You

- Ki Alam

## 5.1.23 (2026-01-15)

### 🩹 Fixes

- **cli:** make audit skipping flag compatible with mac version of bash

### ❤️ Thank You

- Ki Alam

## 5.1.22 (2026-01-14)

### 🚀 Features

- **cli): added blob fetch fix(cli:** better optional argument support

### ❤️ Thank You

- Ki Alam

## 5.1.21 (2026-01-14)

### 🚀 Features

- **cli): added blob query and blob schema list feat(client:** added initial blob metadata support

### ❤️ Thank You

- Ki Alam

## 5.1.20 (2026-01-13)

### 🩹 Fixes

- **cli): change rfc to iso for 8601 Duration references fix(cli:** remove spurious file extension from report command

### ❤️ Thank You

- Ki Alam

## 5.1.19 (2026-01-11)

### 🚀 Features

- **cli:** better default duration for time parsing for more commands

### ❤️ Thank You

- Ki Alam

## 5.1.18 (2026-01-10)

### 🚀 Features

- **cli:** added relativeStartDuration only parsing

### ❤️ Thank You

- Ki Alam

## 5.1.17 (2026-01-09)

### ✅ Tests

- **cli:** updated tests for user search

### ❤️ Thank You

- Ki Alam

## 5.1.16 (2026-01-09)

### 🚀 Features

- **cli:** user search output fix + better logging, and added continuation

### 📖 Documentation

- **core:** moved nest projects to @dx-nest

### 📦 Build

- **core:** update publish mechanics with better naming
- **core:** update publish mechanics with correct command
- **core:** remove alternate public publish commands

### ❤️ Thank You

- Ki Alam

## 5.1.15 (2026-01-07)

### 📦 Build

- **core:** update publish mechanics

### ❤️ Thank You

- Ki Alam

## 5.1.14 (2026-01-07)

### 📖 Documentation

- **util:** removed default README

### ❤️ Thank You

- Ki Alam

## 5.1.13 (2026-01-07)

This was a version bump only, there were no code changes.

## 5.1.12 (2026-01-07)

This was a version bump only, there were no code changes.

## 5.1.11 (2026-01-04)

This was a version bump only, there were no code changes.

## 5.1.10 (2026-01-04)

### 🩹 Fixes

- **cli:** fix and add tests for skip prefix arguments
- **cli:** fix test from broken refactoring

### 📦 Build

- **core): add npm whoami to pre-version fix(cli:** re-home sample command to test
- **main:** fix automated artifact release / upload

### ✅ Tests

- **cli:** moved new sample for buildCommand to test and ignored in barrel generation.
- **cli:** more complete sample

### ❤️ Thank You

- Ki Alam

## 5.1.10-beta.2 (2026-01-03)

### 🩹 Fixes

- **cli:** fix and add tests for skip prefix arguments

### ✅ Tests

- **cli:** more complete sample

### ❤️ Thank You

- Ki Alam

## 5.1.10-beta.1 (2025-12-27)

### 📦 Build

- **core): add npm whoami to pre-version fix(cli:** re-home sample command to test

### ❤️ Thank You

- Ki Alam

## 5.1.10-beta.0 (2025-12-27)

### 📦 Build

- **main:** fix automated artifact release / upload

### ✅ Tests

- **cli:** moved new sample for buildCommand to test and ignored in barrel generation.

### ❤️ Thank You

- Ki Alam

## 5.1.9 (2025-12-24)

### 📦 Build

- **main:** flushing out build control
- **main:** first streamlined build and release

### ❤️ Thank You

- Ki Alam

## 5.1.9-beta.0 (2025-12-24)

### 📦 Build

- **main:** flushing out build control

### ❤️ Thank You

- Ki Alam

## 5.1.8 (2025-12-23)

### 📦 Build

- **main:** adding build control to package.json for posterity

### ❤️ Thank You

- Ki Alam

## 5.1.7 (2025-12-23)

### 🚀 Features

- **cli:** removed command groups and introduced barrel initialization for commands
- **cli:** removed command groups and introduced barrel initialization for commands
- **metrex:** repatriated metrex + topographer from uber repo.

### 🩹 Fixes

- **cli:** Ensure barrel generation doesn't go badly

### 📖 Documentation

- **cli:** documented cross platform build download stuff

### ✅ Tests

- **metrex:** completed e2e test with sample data

### ❤️ Thank You

- Ki Alam

## 5.1.7-beta.0 (2025-12-23)

### 🚀 Features

- **cli:** removed command groups and introduced barrel initialization for commands
- **cli:** removed command groups and introduced barrel initialization for commands
- **metrex:** repatriated metrex + topographer from uber repo.

### 🩹 Fixes

- **cli:** Ensure barrel generation doesn't go badly

### ✅ Tests

- **metrex:** completed e2e test with sample data

### ❤️ Thank You

- Ki Alam

## 5.1.6 (2025-12-21)

### 📦 Build

- **cli:** updated package contents

### ❤️ Thank You

- Ki Alam

## 5.1.5 (2025-12-21)

### 📦 Build

- **cli:** generate readme re-enabled from uber repo
- **cli:** updated readme generation resources

### ❤️ Thank You

- Ki Alam

## 5.1.4 (2025-12-20)

### 📦 Build

- **core:** Add conventional commits types

### ❤️ Thank You

- Ki Alam

## 5.1.3 (2025-12-20)

### 🚀 Features

- **core:** Added context to readme + other documentation

### ❤️ Thank You

- Ki Alam

