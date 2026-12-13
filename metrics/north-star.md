# North star metrics: Incident Triage Copilot

## Scenario
A mid-size online company runs its apps on AWS. On-call engineers get 30–50 alerts a day and spend 20–40 minutes digging through logs to find the cause of each one. They paste the alert into this tool to get the likely cause and next steps faster.

*All numbers are invented for a synthetic scenario.*

## North star
**% of all incidents in a week where the engineer used the tool and confirmed its suggested root cause was correct.**

North star = Adoption × Accuracy

Example: the tool is used on 40 of 100 incidents (40%) and is right on 30 of those 40 (75%), so the north star is 40% × 75% = 30%.

## Metrics tree
```mermaid
graph TD
  NSM["North star: % of incidents where the tool was used<br/>and its cause confirmed correct (weekly)"]
  NSM --> A["Adoption: % of incidents where the tool was used"]
  NSM --> B["Accuracy: % of suggestions confirmed correct"]
  NSM --> C["Speed: median mins to root cause, with vs without tool"]
  subgraph Guardrails
    G1["Cost per incident triaged"]
    G2["p95 response time"]
    G3["% of high-confidence answers that were wrong"]
  end
```

## Guardrails (must not get worse)
- **Cost per incident triaged:** bigger models and longer prompts cost more per call.
- **p95 response time:** engineers shouldn't be kept waiting during an incident.
- **% of high-confidence answers that were wrong:** a confidently wrong answer sends engineers down the wrong path.

## OKR (Q1)
**Objective:** Help engineers find the cause of an alert faster.

**Key result:** Median time to find the cause: from 30 minutes to 15 minutes by the end of March.
