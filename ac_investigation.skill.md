---
name: ac_investigation
description: Investigate Azure Monitor Agentic Correlation (AC) behavior end-to-end. Use this skill when investigating why an AC rule did or didn't create/update an issue, diagnosing eval score drops, tracing agent execution (BackgroundExtractor, CorrelationOrchestrator, AlertToIssueCorrelator, AlertToAlertCorrelator, Planner), analyzing AOAI/Draft/AMP dependency failures, or producing a per-rule investigation report from Kusto traces and App Insights eval metrics.
---

# Agentic Correlation Investigation

Portable skill for investigating the Azure Monitor **Agentic Correlation (AC)** service — an AI-driven alert correlation system that uses Azure OpenAI + Semantic Kernel to group related alerts into Issues under an Azure Monitor Workspace (AMW).

This skill covers two complementary telemetry sources:

1. **Kusto** (`LogSearchRule` database) — per-rule run-level traces, dependencies, exceptions, requests
2. **App Insights** (`agenticCorrelationEvalReports` component, canadacentral) — eval framework scores, validation/consistency metrics

---

## When To Use This Skill

Trigger this skill when the user asks anything like:

- "Why didn't rule X create an issue?" / "Why did rule X create a new issue instead of updating?"
- "Investigate Agentic Correlation rule `<armId>`"
- "AC eval scores dropped — what happened?"
- "Show me the built plan / user instructions for rule X"
- "Trace the AC planner / BackgroundExtractor / correlator agent"
- "Why is the AC AOAI dependency failing?"
- "Summarize AC issue create/update activity for the last N days"
- "What's the issue background / correlation background for issue Y?"

---

## Overview — What AC Does

The Agentic Correlation service is a Service Fabric application that:

1. **Receives a scheduling tick** per rule via `SchedulerToAgenticCorrelationStateMachinesProcessor`.
2. **Retrieves the agent configuration** (`AgenticAlertsCorrelationResource`) — scope, `UserInstructions`, `IncludeAlertsFromGlobalRules`, etc.
3. **Initialization** (`AgenticAlertsCorrelationInitializationLogic`) — pulls alerts in the scope from Draft.
4. **Background extraction** (`BackgroundExtractor`) — per-alert context (resource, links, prior issues).
5. **Planner agent** — builds/loads `CorrelationStrategyPlan` (Plan-Act-Review mode logs the plan).
6. **Correlation agents** — `AlertToIssueCorrelator` (extend existing issues via `add_alert_to_issue`) → `AlertToAlertCorrelator` (group new alerts via `create_issue`).
7. **Issue management** (`AgenticCorrelationIssueManagementLogic`) — PUT to AMP / update IssuesStore.

All flows tag traces with `businessFlow == "Alerts Agentic Correlation"`. The run identifier is `operation_ParentId`.

> **Mode note:** AC is currently *advisory* — it recommends Issues but may not always create them in production. Verify rollout state when interpreting absence of writes.

---

## Telemetry Sources

### Kusto (per-run traces, dependencies, exceptions)

| Database | Cluster (prod) | Cluster (int) |
|---|---|---|
| `LogSearchRule` | `https://azalertsprodweu.westeurope.kusto.windows.net` | `https://azalertsintweu.westeurope.kusto.windows.net` |

Useful functions / tables (all live in `LogSearchRule`):

| Object | Purpose |
|---|---|
| `traces` | Primary trace stream. Filter on `businessFlow == "Alerts Agentic Correlation"` and `customDimensions.AlertRuleArmId`. |
| `dependencies` | Outgoing calls to Draft (alert retrieval), AMP (issue PUT), AOAI (model invocations). |
| `exceptions` | Thrown exceptions, parented by `operation_ParentId`. |
| `requests` | Top-level operation entries (`AgenticAlertsCorrelationInitializationLogic`, `AgenticAlertsCorrelationLogic`, `AgenticCorrelationIssueManagementLogic`, `SchedulerToAgenticCorrelationStateMachinesProcessor`). |

If a repo exposes `ac_traces` / `ac_dependencies` / `ac_exceptions` / `ac_requests` helper functions, prefer those — they pre-filter to the AC business flow. Otherwise use the raw tables with the filters in the queries below.

### App Insights (eval framework metrics)

| Component | Region | Instrumentation Key |
|---|---|---|
| `agenticCorrelationEvalReports` | canadacentral | `a49a8f8f-6c6b-4462-ae9b-faad4273c7e2` |
| Ingestion | `https://canadacentral-1.in.applicationinsights.azure.com/` | — |

Custom metrics emitted by the eval framework (`TelemetryService.cs`):

| Metric | Meaning |
|---|---|
| `ValidationScorePercent` | Per-scenario validation score (0–100). |
| `IssueCountPassRate` | 100 if expected issue count matched, else 0. |
| `GroupMatchPassRate` | % of expected groups whose alert sets exactly matched. |
| `ExecutionDurationSeconds` | Scenario execution time. |
| `ConsistencyPercent` | Run-to-run consistency over N iterations (only when iterations ≥ 2). |
| `MeanScore`, `StandardDeviation` | Across iterations. |

Standard dimensions: `RunMode` (`Official`/`Development`), `ScenarioName`, `SystemName`, `AlertDeliveryMode` (`Burst`/`Gradual`/`RandomGradual`), `HeroScenarioId`, `HeroScenarioName`, `BuildId`, `BuildNumber`, `SourceBranch`, `SourceVersion`.

---

## Investigation Workflow A — Per-Rule (Kusto)

Use when investigating why a specific AC rule did or did not produce expected issue activity. Inputs:

- **Rule ARM ID** (Action Processing Rule resource ID)
- **Time range** (default: last 7 days)
- **Environment**: `prod` (default) or `int`

> Run-centric rule: `operation_ParentId` is the run ID. Start with runs that touched issues, then broaden.

### A1. Discover recently active AC rules (optional, when no rule ID is given)

```kusto
traces
| where timestamp > ago(7d)
| where businessFlow == "Alerts Agentic Correlation"
| extend rule = tostring(customDimensions.AlertRuleArmId)
| where isnotempty(rule)
| summarize firstSeen=min(timestamp), lastSeen=max(timestamp), runs=dcount(operation_ParentId) by rule
| order by lastSeen desc
```

Show the user the candidate list and let them pick a rule.

### A2. Find runs that created or updated issues

```kusto
let startTime = ago(7d);
let endTime = now();
let ruleId = "<ARM_ID>";
traces
| where timestamp between (startTime .. endTime)
| where businessFlow == "Alerts Agentic Correlation"
| extend rule = tostring(customDimensions.AlertRuleArmId)
| where rule == ruleId
| where operation_Name == "AgenticCorrelationIssueManagementLogic"
| extend outcome = case(
    message contains "ARM API Request: PUT",       "CreateOrUpsertIssue",
    message contains "related alerts to issue",    "UpdateExistingIssue",
    "Other")
| where outcome != "Other"
| summarize firstSeen=min(timestamp), lastSeen=max(timestamp),
            outcomes=make_set(outcome), evidence=make_set(message, 5)
  by operation_ParentId
| order by lastSeen desc
```

Interpretation:
- `ARM API Request: PUT` → a new/upserted issue.
- `related alerts to issue` → alerts added to an existing issue.

### A3. Drill into created-issue payloads

For each `operation_ParentId` from A2, pull the exact tool-call payloads. **Do not substitute `correlationResult.summary` for these** — they are the authoritative record.

```kusto
let startTime = ago(7d);
let endTime = now();
let parentId = "<operation_ParentId>";
traces
| where timestamp between (startTime .. endTime)
| where operation_ParentId == parentId
| where message has_any (
    "Function AlertToAlertCorrelatorPlugin-create_issue arguments:",
    "Function AlertToIssueCorrelatorPlugin-add_alert_to_issue arguments:",
    "[IssuesStoreHandler] Grouping ",
    "[IssuesStoreHandler] Adding alert at index")
| project timestamp, operation_Name, message
| order by timestamp asc
```

Extract from `create_issue arguments`: `issueTitle`, `issueBackground`, `correlationBackground`, `alertIndexes`.
Extract from `add_alert_to_issue arguments`: `updatedCorrelationBackground`.

### A4. Alert retrieval (separate "no alerts" from "real failure")

Before classifying a no-write run as a failure, quantify alert retrieval:

```kusto
let ruleId = "<ARM_ID>";
traces
| where timestamp > ago(7d)
| where businessFlow == "Alerts Agentic Correlation"
| extend rule = tostring(customDimensions.AlertRuleArmId)
| where rule == ruleId
| where operation_Name == "AgenticAlertsCorrelationInitializationLogic"
| where message startswith "Successfully retrieved " and message contains " alerts for correlation."
| extend alertCount = toint(extract(@"Successfully retrieved ([0-9]+) alerts for correlation\.", 1, message))
| summarize runsWithRetrieval=count(), totalAlerts=sum(alertCount),
            maxAlerts=max(alertCount),
            zeroAlertRuns=countif(alertCount == 0),
            nonZeroAlertRuns=countif(alertCount > 0)
```

If `zeroAlertRuns == runsWithRetrieval`, "no issue created" is **expected**, not a bug.

### A5. Built plan + user instructions

**Built plan** — best trace (full plan inline):

```kusto
let ruleId = "<ARM_ID>";
traces
| where timestamp > ago(7d)
| extend rule = tostring(customDimensions.AlertRuleArmId)
| where rule == ruleId
| where operation_Name == "AgenticAlertsCorrelationLogic"
| where message startswith "Build correlation prompt with scope, time range, AMW ARM ID, and CorrelationStrategyPlan:"
| project timestamp, operation_ParentId, message
| order by timestamp desc
```

If absent, fall back to planner traces (`Planner agent Plan phase output:`, `Trained instructions preview:`, `Planner completed successfully.`). The full plan is logged only in **Plan-Act-Review** mode.

**Raw `UserInstructions`** — only logged on the scheduler side, and `customDimensions.AlertRuleArmId` may be empty, so filter on message payload:

```kusto
let ruleId = "<ARM_ID>";
traces
| where timestamp > ago(7d)
| where operation_Name == "SchedulerToAgenticCorrelationStateMachinesProcessor"
| where message startswith "Retrieved agent configuration for"
| where message contains ruleId
| project timestamp, operation_Id, operation_ParentId, message
| order by timestamp desc
| take 1
```

The message embeds `AgenticAlertsCorrelationResource` JSON — extract `UserInstructions` verbatim. The authoritative source outside Kusto is the persisted agent config entity / action rule configuration.

### A6. Planner / BGX / Correlator timeline

Key trace messages by agent:

| Agent / Stage | Trace marker (`message has` / `startswith`) |
|---|---|
| **Scheduler** | `Retrieved agent configuration for`, `Scheduling Agentic Correlation run for` |
| **Initialization** | `Successfully retrieved <N> alerts for correlation.`, `Skipping correlation: 0 alerts` |
| **BackgroundExtractor (BGX)** | `[BackgroundExtractor] Extracting background for alert`, `[BackgroundExtractor] Completed`, `BGX failed for alert` |
| **Planner (training)** | `Starting training agent invocation for Resource:`, `Invoking training agent with SystemKnowledge ..., UserInstructions ...`, `Trained instructions preview:`, `Trained instructions length:` |
| **Planner (Plan-Act-Review)** | `Starting planner agent.`, `Using Plan-Act-Review pattern for planner agent.`, `Planner agent Plan phase output:`, `Planner completed successfully.` |
| **CorrelationOrchestrator** | `[CorrelationOrchestrator] Beginning correlation`, `Build correlation prompt with scope, time range, AMW ARM ID, and CorrelationStrategyPlan:` |
| **AlertToIssueCorrelator** | `[AlertToIssueCorrelatorPlugin] add_alert_to_issue called.`, `Function AlertToIssueCorrelatorPlugin-add_alert_to_issue arguments:`, `hasUpdatedCorrelation=True` |
| **AlertToAlertCorrelator** | `Function AlertToAlertCorrelatorPlugin-create_issue arguments:`, `[IssuesStoreHandler] Grouping`, `[IssuesStoreHandler] Adding alert at index ... updatedCorrelationBackground:` |
| **Issue management** | `ARM API Request: PUT`, `related alerts to issue`, `Skipped issue write: advisory mode` |

Broad timeline:

```kusto
let ruleId = "<ARM_ID>";
traces
| where timestamp > ago(7d)
| where businessFlow == "Alerts Agentic Correlation"
| extend rule = tostring(customDimensions.AlertRuleArmId)
| where rule == ruleId
| project timestamp, operation_ParentId, operation_Name, severityLevel, message
| order by timestamp asc
```

### A7. Failures / errors / exceptions

```kusto
let ruleId = "<ARM_ID>";
traces
| where timestamp > ago(7d)
| where businessFlow == "Alerts Agentic Correlation"
| extend rule = tostring(customDimensions.AlertRuleArmId)
| where rule == ruleId
| where severityLevel >= 3
    or message has_any ("error", "exception", "failed", "timeout", "Throttle")
| project timestamp, operation_ParentId, operation_Name, severityLevel, message
| order by timestamp asc
```

```kusto
let ruleId = "<ARM_ID>";
exceptions
| where timestamp > ago(7d)
| extend rule = tostring(customDimensions.AlertRuleArmId)
| where rule == ruleId or operation_ParentId in (
    (traces | where customDimensions.AlertRuleArmId == ruleId | distinct operation_ParentId))
| project timestamp, operation_ParentId, type, outerMessage, innermostMessage, problemId
| order by timestamp desc
```

### A8. Dependencies (Draft, AMP, AOAI)

```kusto
let ruleId = "<ARM_ID>";
let runs = traces
| where timestamp > ago(7d)
| where customDimensions.AlertRuleArmId == ruleId
| distinct operation_ParentId;
dependencies
| where timestamp > ago(7d)
| where operation_ParentId in (runs)
| extend kind = case(
    target has "cognitiveservices.azure.com" or name has_any ("ChatCompletion", "completions"), "AOAI",
    target has "draft" or name contains "Draft",                                                  "Draft",
    target has "alertsmanagement" or name contains "AMP",                                         "AMP",
    type)
| summarize calls=count(), failures=countif(success == false),
            p50=percentile(duration, 50), p95=percentile(duration, 95), p99=percentile(duration, 99)
  by kind, operation_ParentId
| order by failures desc, p95 desc
```

---

## Investigation Workflow B — Eval Score Drops (App Insights)

Use when the user reports an eval regression, weekly health drop, or CI eval gate failure.

App Insights query language is KQL against `customMetrics`. Connect to the `agenticCorrelationEvalReports` component (instrumentation key above) via Azure portal Logs, Workbooks, or `https://api.applicationinsights.io/v1/apps/{appId}/query`.

### B1. Overall score trend (last 14 days, Official only)

```kusto
customMetrics
| where timestamp > ago(14d)
| where name == "ValidationScorePercent"
| extend RunMode = tostring(customDimensions.RunMode)
| where RunMode == "Official"
| summarize avgScore = avg(value), runs = count() by bin(timestamp, 1d)
| order by timestamp asc
| render timechart
```

### B2. Regressions by scenario (compare last 24h vs prior 7d)

```kusto
let baselineEnd = ago(1d);
let baselineStart = ago(8d);
let recent = customMetrics
    | where timestamp > ago(1d)
    | where name == "ValidationScorePercent"
    | where customDimensions.RunMode == "Official"
    | summarize recentScore=avg(value), recentRuns=count() by ScenarioName=tostring(customDimensions.ScenarioName);
let baseline = customMetrics
    | where timestamp between (baselineStart .. baselineEnd)
    | where name == "ValidationScorePercent"
    | where customDimensions.RunMode == "Official"
    | summarize baselineScore=avg(value), baselineRuns=count() by ScenarioName=tostring(customDimensions.ScenarioName);
recent
| join kind=leftouter baseline on ScenarioName
| extend delta = recentScore - baselineScore
| where delta < -5
| project ScenarioName, baselineScore, recentScore, delta, recentRuns, baselineRuns
| order by delta asc
```

### B3. Which check is failing (issue count vs group match)

```kusto
customMetrics
| where timestamp > ago(7d)
| where name in ("IssueCountPassRate", "GroupMatchPassRate")
| where customDimensions.RunMode == "Official"
| summarize passRate=avg(value)
  by name, ScenarioName=tostring(customDimensions.ScenarioName)
| evaluate pivot(name, avg(passRate))
| order by GroupMatchPassRate asc
```

### B4. Consistency / flakiness

```kusto
customMetrics
| where timestamp > ago(7d)
| where name == "ConsistencyPercent"
| extend ScenarioName=tostring(customDimensions.ScenarioName),
         Iterations=toint(customDimensions.Iterations)
| where Iterations >= 2
| summarize avgConsistency=avg(value), minConsistency=min(value), runs=count() by ScenarioName
| where avgConsistency < 80
| order by avgConsistency asc
```

### B5. Delivery-mode breakdown

```kusto
customMetrics
| where timestamp > ago(7d)
| where name == "ValidationScorePercent"
| where customDimensions.RunMode == "Official"
| summarize avg(value) by AlertDeliveryMode=tostring(customDimensions.AlertDeliveryMode)
```

### B6. Correlate a regression to a build

```kusto
customMetrics
| where timestamp > ago(14d)
| where name == "ValidationScorePercent"
| where customDimensions.RunMode == "Official"
| extend SourceBranch=tostring(customDimensions.SourceBranch),
         BuildNumber=tostring(customDimensions.BuildNumber),
         BuildId=tostring(customDimensions.BuildId)
| summarize avgScore=avg(value), scenarios=dcount(tostring(customDimensions.ScenarioName)), runs=count()
  by BuildId, BuildNumber, SourceBranch, bin(timestamp, 1h)
| order by timestamp desc
```

---

## Common Root Causes & Resolutions

| Symptom | Likely root cause | How to confirm | Resolution / next step |
|---|---|---|---|
| No issues created/updated for a rule | No alerts retrieved (`alertCount == 0`) | A4 returns `zeroAlertRuns == runsWithRetrieval` | Expected. Confirm alerts actually fired in scope. |
| No issues, but alerts present | Advisory mode skipped writes | `Skipped issue write: advisory mode` traces | Check rollout flag for the AMW. Not a bug. |
| New issue created instead of updating an existing one | Planner background didn't match prior issue, or AlertToIssueCorrelator scored below threshold | A6 timeline shows `[AlertToIssueCorrelatorPlugin] add_alert_to_issue called` absent / returned `false` | Inspect `correlationBackground` for both issues; refine `UserInstructions`. |
| Planner plan not in logs | Planner not in Plan-Act-Review mode | A5 fallback returns no `Plan phase output:` | Check planner mode config; fetch persisted `CorrelationStrategyPlan` from agent config entity. |
| AOAI failures / timeouts | Throttling, region capacity, model deployment outage | A7 + A8 show `AOAI` failures and `Throttle` / `429` / `RequestTimeout` | Failover region; reduce concurrency; check Azure OpenAI capacity. |
| Eval score drop on one scenario | Prompt / planner regression from a recent build | B2 + B6 isolate to a `BuildId` | Bisect commits in that build; revert prompt/planner change. |
| `GroupMatchPassRate` low, `IssueCountPassRate` high | Right number of issues, wrong grouping | B3 | Inspect `create_issue arguments` for misgrouped alerts; refine correlator instructions. |
| Consistency low (flaky) | Non-deterministic prompt / temperature too high / model nondeterminism | B4 | Lower temperature; add seed; tighten instructions. |
| Raw `UserInstructions` not in Kusto | Scheduler-side config trace missing or out of window | A5 returns no row | Fetch from action rule resource (`UserInstructions` field) or persisted agent config entity. |
| AC never ran for a rule | Scheduler didn't tick / rule not enrolled | No `SchedulerToAgenticCorrelationStateMachinesProcessor` traces for the rule | Verify rule is enrolled in AC and AMW scope is correct. |

---

## Final Report Template

When wrapping an investigation, produce a markdown report with these sections:

1. **Inputs** — Rule ARM ID, time range, environment.
2. **Activity Summary** — Total runs, create-issue runs, update-issue runs, no-op runs.
3. **Alert Retrieval Summary** — `runsWithRetrieval`, `totalAlerts`, `maxAlerts`, `zeroAlertRuns`, `nonZeroAlertRuns`.
4. **Raw User Instructions** — Verbatim from A5 (or "not recovered from Kusto").
5. **Built Plan (CorrelationStrategyPlan)** — Full text if available, otherwise note the fallback source.
6. **Issue Creation Table** — Per create-run: Timestamp, `operation_ParentId`, Issue ID, Issue Title, Issue Background, Correlation Background.
7. **Update Runs Sample** — 2–3 recent `add_alert_to_issue` payloads with `updatedCorrelationBackground`.
8. **Failures / Exceptions** — Top errors with `operation_ParentId` and `problemId`.
9. **Dependencies** — AOAI / Draft / AMP latency + failure summary.
10. **Health Assessment** — Classify the run set as `healthy`, `expected no-op` (no alerts), `degraded` (failures present), or `regression` (eval score drop tied to a build).

Save to `temp/ac-investigation-<short-rule-name>.md` (overwrite if exists) and report the file path.

---

## Analysis Rules (Hard Constraints)

- **Always quantify alert retrieval** before calling a no-write run a failure.
- **Use `operation_ParentId` as the run identifier**, not `operation_Id`.
- **Prefer raw tool-call payloads** (`create_issue arguments`, `add_alert_to_issue arguments`, `IssuesStoreHandler` traces) over `correlationResult.summary` for issue/background text.
- **State default assumptions explicitly** (7-day window, `prod` environment) when the user didn't specify.
- **Don't claim the full plan or full user instructions are recoverable from logs** unless you actually see the full text in trace messages — link to the persisted agent config entity / action rule as the authoritative source.
- **Keep the report run-centric** unless a stable issue ID can be extracted reliably from telemetry.

---

## References

- Product code: `service/src/AgenticCorrelation/` (in the LSA engine repo)
- Eval telemetry schema: `service/tools/AgenticCorrelationEvalFrameworkCli/Services/TelemetryService.cs`
- Memory bank: `memory-bank/correlationAgent.md`, `memory-bank/systemPatterns.md` (AC sections), `memory-bank/telemetry.md`
- Architecture: Semantic Kernel + Azure OpenAI, advisory mode, AMW-scoped shared knowledge base.
