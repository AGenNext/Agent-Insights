# Agent-Insights

Agent-Insights turns metrics, research, benchmarks, traces, and ecosystem signals into actionable publications for decision makers.

It is the Gartner-style insight layer for the AGenNext ecosystem: journals, whitepapers, briefs, advisories, trend reports, maturity reports, benchmark interpretations, and strategic recommendations.

## Decision

Agent-Analytics owns metrics and quantitative analysis.

Agent-Insights owns actionable interpretation and published insight artifacts.

```txt
Agent-Analytics
  = metrics, aggregation, quantitative trends

Agent-Insights
  = actionables, interpretation, journals, whitepapers, strategic recommendations
```

## Scope

Agent-Insights owns:

- actionable insights
- strategic recommendations
- journals
- whitepapers
- advisory notes
- trend reports
- market/technology interpretation
- benchmark interpretation reports
- maturity insights
- executive briefs
- operational insight reports
- decision-ready publications

Agent-Insights does not own:

- raw metric collection
- metric aggregation
- live monitoring
- benchmark execution
- research source collection
- newsletter publishing cadence
- final platform decisions

## Boundary

| Component | Responsibility |
|---|---|
| Agent-Insights | Actionable publications, whitepapers, journals, strategic interpretation |
| Agent-Analytics | Metrics, aggregation, trends, quantitative analysis |
| Agent-Monitor | Live monitoring and signal generation |
| Agent-Research | Evidence gathering and research workflows |
| Agent-World | External ecosystem change tracking |
| Agent-Bench | Benchmark runs and benchmark result packages |
| Agent-Letters | Newsletter/digest publishing |
| Agent-Platform | Final operational decisions |

## Publication types

```txt
journal
whitepaper
advisory_note
trend_report
benchmark_insight
maturity_report
strategy_brief
incident_learning_report
cloud_agent_insight
agent_world_insight
```

## Flow

```txt
Agent-Analytics provides metrics
  ↓
Agent-Research provides evidence
  ↓
Agent-Bench provides benchmark results
  ↓
Agent-World provides external ecosystem signals
  ↓
Agent-Insights creates actionable publication
  ↓
Agent-Letters may distribute digest/newsletter versions
```

## Rule

Insights must be evidence-backed, source-linked, and actionable.

Metrics alone are not insights.
