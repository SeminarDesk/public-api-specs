---
tooling:
  validate: "npm run -s validate"
  lint: "npm run -s lint"

tooling-severity:
  validate: "blocker"
  lint: "important"

risk-paths:
  high:
    - "public-api.json"

axes:
  - name: "api-compatibility"
    paths: ["public-api.json"]
    description: |
      Booking pages and integrators build against this spec; once an operation is on `main` it
      is released. Breaking for a released operation: removing or renaming a path, parameter,
      property or enum value; a new required request property or parameter; a stricter request
      rule (shorter maxLength, narrower pattern or enum); a changed type or format; a changed
      status code or error body for the same condition; a response property that becomes
      optional or nullable; a changed authentication requirement. Enums in this spec are
      closed, so a new value in a response enum breaks clients that switch on it exhaustively:
      report it, the owner decides. Additive changes (new operation, new optional request
      property, new response property) are not breaking. The patch shows the lines a change removes or
      alters: a removed, renamed, retyped or tightened element there is the break to report,
      unless the requirements summary says the operation is not released yet.
    mode: "actionable"
    severity-bias: "important"
    references:
      - kind: "url"
        path: "https://google.aip.dev/180"
      - kind: "url"
        path: "https://opensource.zalando.com/restful-api-guidelines/#compatibility"

  - name: "house-conventions"
    paths: ["public-api.json"]
    description: |
      A new or changed operation follows the operations of the same kind already in this spec;
      cite the precedent. Status codes, error bodies, which operations require the bearer
      token, list shape and paging, parameter and property naming, nullable references as
      `nullable` plus `allOf`. A deviation from the precedent is a finding unless the owner's
      decision is quoted.
    mode: "actionable"
    severity-bias: "important"

  - name: "backend-truth"
    paths: ["public-api.json"]
    description: |
      Every statement about behaviour (status code and when it occurs, validation rule,
      default, what a field contains, whether a field is ever returned) matches the backend in
      ../seminardesk-backoffice: SemOrg/Controllers/ApiController.vb and what it calls (account
      endpoints in SeminarDeskBase/Global/OnlineAccount.vb, request models in
      SeminarDeskBase/Models/ApiModels.vb, SeminarDeskBase/PublicApi/), the routes in
      SemOrg/App_Start/RouteConfig.vb, SQL in Database/dbo/. Cite
      the line that backs a claim; a claim for behaviour not built yet is checked against the
      task named in the commit. Terms shown to users take the English UI label from
      SeminarDeskBase/Resources/*.resx (the neutral, English file).
    mode: "actionable"
    severity-bias: "important"

invariants:
  - id: "next-is-unreleased"
    text: "Work for an unreleased change is committed to `next`. `main` changes only through a release sync from `next`."
  - id: "breaking-needs-decision"
    text: "A breaking change to an operation that exists on `main` ships only with the owner's decision quoted in the task or its comments."
---

# Public API spec: review config

The file under review is a contract, not code. Integrators read the descriptions as promises, so
a description that contradicts the schema, another description or the backend is a defect, not a
style point. Read the whole changed operation, not only the changed lines.

Spectral (`npm run lint`) fails on errors only. Its warnings about missing operation
descriptions and unused components describe the existing spec and are not findings.

`npm run lint` uses the Spectral version pinned in `.tool-versions`, run through mise. Where
mise or the pinned tool is missing, report it as a Required Verification (`mise install` in the
repository root), never as a pass.
