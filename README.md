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

## Why I want to build with Grok

I want to evaluate a Grok-powered assistant with VAGMCP through a compatible MCP client or adapter. My focus is on selecting the right tool, supplying its parameters, and presenting 1C results accurately, including document line items and report output.

The next step is a reproducible demonstration using sample data, with clear handling of empty results and tool errors. Grok integration is planned; this repository does not present it as already completed.

## Project scope and status

- This repository contains the public project description in English and Russian.
- The extension source, packaged extension, connection settings, and business data remain local.
- The local variant uses the `VAG_` prefix and was adapted from an existing OneMCP extension. This project description covers my adapted variant and integration work.
- Current documentation was checked against the local extension export. A live endpoint, a deployed tool inventory, and Grok interoperability were not tested as part of preparing this repository.
- Installation depends on the target 1C configuration and its report infrastructure. Tool code runs on the 1C server; the extension is not an automatic read-only boundary.

Maintained by [Victor192192](https://github.com/Victor192192).
