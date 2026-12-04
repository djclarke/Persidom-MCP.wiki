*How EclipseLink MCP helps a team answer its SOC 2 auditor when AI agents get access to production data. Written for customers and security reviewers. Started 3 December 2026. Each claim is marked **Today** (in the current code) or **Planned** (specified and on the [roadmap](https://github.com/djclarke/eclipselink-mcp/blob/main/docs/roadmap.md)). The detailed gap analysis is in the [SOC 2 hands-on map](https://docs.google.com/document/d/1hdTQjGfhyMUVaH-dw9-ZaiCoWuFWNlOJaxZDUUhodYE) (private Google Doc).*

## The one-paragraph answer

Giving an AI agent access to a production database is a new risk that your SOC 2 auditor will ask about: who can the agent act for, what can it see, what can it change, and how do you know what it did? A generic database MCP server hands the agent a SQL connection, so the honest answer to each of those questions is "whatever the credentials allow". EclipseLink MCP answers them by design. The agent can only call a fixed, reviewed set of named tools over a mapped model. It is read-only unless you opt in to specific writes. Every write is guarded by optimistic locking. Its capabilities are a set of files in version control. That turns "an AI with database access" from an open-ended exception into a control you can describe, test and evidence.

Note: SOC 2 certifies your organization's controls, not a product. No MCP server is "SOC 2 compliant" on its own. What EclipseLink MCP does is make the controls around AI data access easier to design, operate and prove.

## What the auditor tests, and how EclipseLink MCP helps

### Access is limited to what is needed (CC6.1, CC6.3)

- **No SQL, ever.** Agents get named, typed tools over a mapped model (find, query, named reports, named writes). Native SQL is never exposed. *Today.*
- **You choose the tables.** The model is generated from an explicit table selection; nothing else exists for the agent. *Today.*
- **Read-only by default.** Write tools exist only for entities and actions the definition lists, and a deployment can narrow them further (`--writes none`) but never widen them. *Today.*
- **The database stays the boundary.** The server connects with one least-privilege account; the database refuses anything outside its grants, reported to the agent as `PERMISSION_DENIED`. *Today.*
- **Per-caller access.** OAuth 2.1 identifies each caller; write tools appear only for callers with the write scope (for example `adventureworks:write`); tenants come from the token, so one customer's agent can never reach another's rows. *Planned.*

### Changes are authorized, complete and accurate (PI1, CC8.1)

- **Only named changes.** Writes are specific operations (place an order, add a line to an open order, ship it), with conditions such as "only while the order is open". There is no general "update any row". *Today.*
- **No lost updates.** Every write carries the row's version. If someone else changed it first, the agent gets `CONFLICT`, must re-read the latest state, and asks the user before retrying. It never overwrites blindly. *Today.*
- **Clear, safe failures.** Constraint, permission and condition failures each have their own outcome, so the agent can explain what happened instead of guessing. *Today.*

### Nothing leaks through errors or configuration (CC6.1, C1)

- **No SQL or driver messages to the agent.** Database errors are logged on the server and reported to the agent as a sanitized `DATABASE_ERROR`. *Today.*
- **No secrets in files.** Passwords are only references (`${env:...}`, `${file:...}`, later cloud secret managers); a literal password in the definition fails validation. *Today.*
- **Limits on every call.** Query timeouts, page sizes and result-size caps stop an agent from pulling a whole table. *Today.*

### What the agent did is recorded (CC7.2, SR-12)

- **Audit log of every tool call:** tool, outcome, duration, arguments. *Today, basic.*
- **Evidence-grade audit:** structured JSON with caller, scopes, tenant, row count and definition version; personal data redacted from arguments; before and after versions for every write; failed sign-ins and refused calls. *Planned (evidence milestone).*

### Changes to what the agent can do are reviewed (CC8.1)

- **Capabilities are code-reviewed files.** The server definition (model, tools, reports, writes) is plain files in git, with no code, validated in CI with `--validate`. Adding a write operation shows up as a pull request. *Today.*
- **Capability diff and fingerprint:** a summary of what a definition change adds or removes, and a fingerprint in every audit record so you can prove which version was live. *Planned.*

### Access reviews (CC6.2, CC6.3)

- **Access report:** for each scope, which tools, entities and writes it has, next to the database grants the account actually holds, flagging grants wider than needed. This is the artifact for a quarterly user access review. *Planned.*

### Components you can account for (CC9.2, CC6.8)

- **Known, open-source stack.** Eclipse Temurin, EclipseLink, Eclipse Jetty, Nimbus JOSE+JWT. Drivers are supplied by you, from a fixed folder. *Today.*
- **SBOM and pinned JARs** in every package. *Planned.*

## Features that make evidence collection easier

Auditors sample: they pick a period and ask for proof that a control worked. These features turn that request into a command instead of a scramble.

| Evidence the auditor asks for | Feature | Status |
|---|---|---|
| What could the agent do during the period? | The server definition is plain files in git; the history is the change record, and `--validate` output in CI shows each version was checked. | Today |
| Which definition was live on a given day? | Definition fingerprint (a hash) logged at startup and in every audit record. | Planned |
| What changed in what the agent can do, and who approved it? | Capability diff (`edit diff`) on each pull request: "adds write: delete_order". | Planned |
| Who did what, when, with what result? | Structured JSON audit record per call: time, request id, caller, scopes, tenant, tool, entity, outcome, row count, duration. Ships to any SIEM; one `jq` line answers a sample request. | Today in basic text form; JSON planned |
| Was personal data kept out of the logs? | Argument redaction, driven by a `confidential` flag on attributes. | Planned |
| Can every change be reconciled with the database? | Write audit with entity, key, version before and after, and changed attribute names, matched to the row's version column. | Planned |
| Were unauthorized attempts refused? | Audit events for refused calls (401, 403, missing scope or tenant) and `PERMISSION_DENIED` from the database. | Planned (with OAuth) |
| Who has access, and is it least privilege? | `access-report`: per scope, the tools, entities and writes it has, next to the database grants the account holds, flagging grants wider than the model. Run it each quarter for the access review. | Planned |
| What third-party software is running? | CycloneDX SBOM in each package; pinned hashes for driver and plugin JARs. | Planned |
| All of the above, for one audit period | `evidence` command: one folder per period with the definition and fingerprint, capability diffs, access report, audit summary and SBOM. | Proposed |

An EclipseLink-specific bonus: with history support (an EclipseLink-maintained history table for writable entities, on the roadmap), every change made through the MCP is also recorded in the database itself, with as-of reads. That gives a second, independent record to reconcile the audit log against, without relying on log retention alone.

## Talking points

- "With a SQL MCP server, your auditor has to trust the model. With EclipseLink MCP, your auditor reviews a list of tools."
- "Read-only unless you say otherwise, and only the writes you named."
- "An agent can't silently overwrite someone else's change."
- "What the agent can do is in git, reviewed like any other change."

## What your team still owns

Identity provider and MFA, user provisioning and access reviews, log retention and monitoring, TLS and network controls, database backups, and vendor review of the AI client and model provider. EclipseLink MCP plugs into those controls; it doesn't replace them.

## Change log

| Date | Change |
|---|---|
| 2026-12-03 | First version, with the evidence collection section. |
