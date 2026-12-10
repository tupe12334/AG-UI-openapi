# AG-UI OpenAPI

OpenAPI 3.1.0 contracts for all [AG-UI protocol events](https://docs.ag-ui.com/concepts/events).

`openapi.json` defines every event in the AG-UI streaming protocol as a JSON Schema, plus a discriminated-union `Event` schema keyed on the `type` field.

## Contents

- **`openapi.json`** — the spec. 29 event schemas + shared components.

## Events

| Category | Events |
|----------|--------|
| Lifecycle | `RunStarted`, `RunFinished`, `RunError`, `StepStarted`, `StepFinished` |
| Text message | `TextMessageStart`, `TextMessageContent`, `TextMessageEnd`, `TextMessageChunk` |
| Tool call | `ToolCallStart`, `ToolCallArgs`, `ToolCallEnd`, `ToolCallResult`, `ToolCallChunk` |
| State | `StateSnapshot`, `StateDelta`, `MessagesSnapshot` |
| Activity | `ActivitySnapshot`, `ActivityDelta` |
| Reasoning | `ReasoningStart`, `ReasoningMessageStart`, `ReasoningMessageContent`, `ReasoningMessageEnd`, `ReasoningMessageChunk`, `ReasoningEnd`, `ReasoningEncryptedValue` |
| Special | `Raw`, `Custom` |
| Draft | `MetaEvent` |

## Structure

- **`BaseEvent`** — common fields (`type`, `timestamp`, `rawEvent`). Every event extends it via `allOf`.
- **`EventType`** — enum of all 29 `type` discriminator values.
- **`Role`** — message sender role enum (`developer`, `system`, `assistant`, `user`, `tool`).
- **`JSONPatchOperation`** — RFC 6902 op, used by `StateDelta` and `ActivityDelta`.
- **`Event`** — `oneOf` all events with a `type` discriminator + mapping.

Each event sets `type` via `const` and lists its required fields per the docs.

## Transport

Events stream over Server-Sent Events. Spec models this with `POST /agent/run` returning `text/event-stream` of `Event`. Each SSE data payload is one event.

## Usage

Validate:

```bash
python3 -c "import json; json.load(open('openapi.json'))"
```

Generate clients, mocks, or docs with any OpenAPI 3.1 tool (e.g. `openapi-generator`, `redocly`, `swagger-ui`).

## Source

Schemas derived from <https://docs.ag-ui.com/concepts/events>.

## See also

- [moadim](https://moadim.io/) — loop engineering: build, schedule & run agent loops.
