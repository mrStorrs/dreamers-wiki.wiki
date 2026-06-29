# Tool Inputs And Outputs

## Commit Range

```json
{ "from": "base-sha-or-null", "to": "head-sha" }
```

## Update Plan

```json
{
  "pagesToCreate": [],
  "pagesToUpdate": [],
  "stalePageCandidates": [],
  "commitRange": { "from": null, "to": "head-sha" }
}
```

## Diff Review

```json
{
  "summary": [" M Home.md", "?? Workflow-Overview.md"],
  "diff": "diff --git ..."
}
```

## No-Approval Push Response

```json
{
  "status": "approval-required",
  "committed": false,
  "pushed": false,
  "stateAdvanced": false
}
```

## Approved Push Response

```json
{
  "status": "pushed",
  "committed": true,
  "pushed": true,
  "stateAdvanced": true
}
```
