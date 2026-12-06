# VAGMCP — MCP tools inside 1C:Enterprise

[Русская версия](README.ru.md)

VAGMCP is my local adaptation of a 1C:Enterprise extension that exposes configurable business tools through the Model Context Protocol (MCP). It connects an AI assistant to operations implemented inside a 1C infobase, using tool descriptions and named parameters instead of screen automation.

The goal is to make 1C business information easier to work with in a conversation: discover the available tools, call the appropriate operation, and return a result that the assistant can explain to the user.

## What the extension implements

| Capability | Implementation in the local extension |
| --- | --- |
| Tool discovery | `tools/list` builds tool descriptions and input schemas from the `VAG_Инструменты` catalog. |
| Tool calls | `tools/call` finds a configured tool by name and passes its arguments to the 1C execution module. |
| Parameter mapping | English parameter aliases are mapped to the internal names used by the tool. The advertised input schema currently uses string parameters. |
| Business logic | Tools can run stored BSL code or use an existing report variant when no tool code is supplied. |
| Results | Execution results are returned as MCP text content. Report output is converted to text. |
| Execution history | `VAG_ЛогИнструментов` records the tool, timestamp, status, and a result or error excerpt. |
| Tool transfer | A built-in processor exports and imports tool definitions as XML. |

The HTTP service is named `VAG_MCP`, with the root URL `mcp`. Its JSON-RPC dispatcher implements `initialize`, `tools/list`, and `tools/call`. The initialization response declares protocol version `2025-03-26` and server name `VAG_MCP_Server_1C`.

These are capabilities observed in the local source export. The business tools available in a particular infobase depend on the catalog entries configured there.

## How it fits together

```mermaid
flowchart LR
    A[AI assistant through an MCP client or adapter] --> B[VAG_MCP HTTP service]
    B --> C[Tool catalog and parameter mapping]
    C --> D[BSL code or report variant]
    D --> E[1C infobase]
    D --> F[Execution log]
    D --> B
    B --> A
```

Tools are configured inside 1C. A client discovers their names, descriptions, and arguments, then calls the relevant tool. This makes the extension adaptable to the business objects and reports of the target configuration.

## Example workflow to demonstrate

A planned demonstration is a purchase-order lookup: ask an assistant for the latest supplier order and receive its header and line items in a readable response. This requires a suitable tool configured in the target infobase; the extension export alone does not include that business dataset or prove that this workflow has passed an end-to-end test.

Other candidate workflows include document lookups and parameterized reports, implemented as specific tools for a selected 1C configuration.

## Development roadmap: controlled agents for enterprise software

I want to develop VAGMCP into a foundation for an agent system that works with enterprise applications, starting with 1C. I want to control the requests agents make, learn how to assign their permissions, and make their actions understandable to the people responsible for the business process.

The following sections describe development goals. They extend beyond the capabilities of the current local extension.

### Control requests and database queries

I want an operator to see which agent requested an operation, why it needs the data, which tool it selected, and what arguments it supplied. For operations that execute 1C queries, I want to inspect and constrain the query as well as the MCP request around it.

- Register approved tools and query templates, with parameters that the server validates before execution.
- Limit the requested organization, warehouse, document type, date range, returned fields, and number of rows where the business task permits those limits.
- Set execution timeouts, concurrency limits, and request quotas to avoid overloading the infobase.
- Separate data retrieval, draft preparation, and changes to business records. Require a person's approval for consequential writes, posting, deletion, or mass operations.
- Show a proposed change and its affected records before approval. Bind the approval to that operation and its parameters; a changed request needs another decision.
- Let an operator pause an agent, cancel a queued request, or revoke its access. Handle an operation already in progress according to the application's transaction capabilities.

The intended control point is a server-side policy layer before tool execution. An instruction written in an agent's prompt would not be the permission mechanism.

### Learn to assign permissions to individual agents

I want to give each agent a defined identity and an explicit set of allowed tools and actions. Its access should also fit the user, organization, and task on whose behalf it works.

| Planned role | Intended responsibility | Access boundary |
| --- | --- | --- |
| Coordinator | Break a task into steps and route work to other agents. | Coordination does not grant another agent's application permissions. |
| Reader | Retrieve approved documents and reference data. | Selected read operations and data scopes. |
| Analyst | Run approved reports and explain their results. | Approved reports and the data needed for the task. |
| Operator | Propose changes and execute an approved business action. | Named write tools, scoped records, and any required human approval. |
| Verifier | Check a result against the source records and the requested change. | Read access for validation; no automatic right to repeat the write. |

A human administrator would manage these assignments, review changes to tool definitions, and revoke access. I want to explore temporary permissions, per-task access, and delegation that cannot broaden the original scope. The policy layer would check each tool call together with the target application's own access controls. Agents would not grant themselves rights or modify their permission policy.

### Give the operator a control panel and an audit trail

I want to build a view that connects a user's task to the agents, requests, approvals, and application results involved in it.

- Show the plan, current step, responsible agent, pending approvals, and final outcome.
- Record a request identifier, caller identity, tool name, policy decision, approval reference, duration, and outcome.
- Link results to the relevant document identifiers and report parameters so a person can check the answer.
- Track errors, retries, query volume, model usage, and cost when the provider supplies usage information.
- Apply retention rules and redact sensitive fields in logs; keep the audit detail useful without duplicating whole business documents.

The existing extension has a basic execution log. This richer audit trail and operator interface are planned additions.

### Introduce agents into enterprise applications in stages

I want to start with a controlled pilot in one 1C environment. After that, I want to explore connectors for other enterprise programs, such as a CRM, a document management system, or a task tracker. Each connector would have its own identity, allowed operations, and data scope.

One target workflow is purchasing: a reader retrieves a supplier order with its line items, an analyst checks the relevant information, an operator prepares a proposal, a person approves the change, and a verifier checks the resulting document. A coordinator would track the steps and return unresolved questions to the user.

I want to define the responsibility for each handoff, the conditions for stopping, and the recovery path if an application returns an error. The initial workflow should keep a person involved in decisions that change business records.

### Additional engineering goals

- **Prevent duplicate operations.** Use request identifiers, idempotency controls where the application supports them, and checks before retrying a write after an uncertain response.
- **Test with sample data.** Build a sandbox and repeatable tasks for tool selection, argument validation, reports, line items, and error handling before expanding the pilot.
- **Protect the instruction boundary.** Test whether text returned from documents can steer an agent into an unauthorized action. Treat retrieved content as data and check the resulting tool request against policy.
- **Control what reaches the model.** Send the approved fields needed for a task, with masking where required. Keep credentials and unrelated records outside model context.
- **Explain answers with evidence.** Return document references, selection criteria, and report periods alongside conclusions, and make missing or conflicting data visible.
- **Measure practical value.** Track task completion, correction rates, approval turnaround, query load, response time, and usage cost. Use those results to decide which workflows to expand.

### First pilot milestones

| Stage | What I want to demonstrate |
| --- | --- |
| Read and explain | Retrieve a sample supplier order with its header and line items, and preserve the source values in the assistant's answer. |
| Enforce permissions | Allow one agent to use an approved tool and deny an out-of-scope call before it reaches business execution. |
| Review and approve | Show a proposed change, obtain a person's approval, execute the scoped operation, and verify its result. |
| Coordinate agents | Complete a purchasing scenario with separate agent roles, a traceable handoff, and a documented error path. |

## Why I want to build with Grok

I want to evaluate Grok as the reasoning component of this system through a compatible MCP client or adapter. I want to test how it selects tools, asks for missing information, prepares bounded requests, and explains results from Russian-language business applications.

The work would cover multi-agent coordination, permission-aware tool use, human approval steps, and recovery from empty results, tool errors, or uncertain responses. I also want to collect reproducible failure cases and share feedback on tool calling and enterprise workflows with the Grok team.

The next step is a demonstration with sample data and explicit evaluation criteria. Grok integration, the permission layer, and the enterprise agent system described above are development goals, rather than completed features of the current extension.

## Project scope and status

- This repository contains the public project description in English and Russian.
- The extension source, packaged extension, connection settings, and business data remain local.
- The local variant uses the `VAG_` prefix and was adapted from an existing OneMCP extension. This project description covers my adapted variant and integration work.
- Current documentation was checked against the local extension export. A live endpoint, a deployed tool inventory, and Grok interoperability were not tested as part of preparing this repository.
- Installation depends on the target 1C configuration and its report infrastructure. Tool code runs on the 1C server; the extension is not an automatic read-only boundary.

Maintained by [Victor192192](https://github.com/Victor192192).
