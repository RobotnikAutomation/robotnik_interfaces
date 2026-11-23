# Command Manager API 2.0

This package defines the public command envelope and ROS transports, not the
payload fields of each robot operation. The configured ROS action Goal or service
Request is the source of truth for JSON argument fields and types.

- `Command`: `command_name` and a JSON object encoded in `args`. Empty strings mean `{}`.
- `CommandInfo`: manager command UUID, JSON command envelope and ROS creation time.
- `CommandSpec`: command name, category, ROS interface identifier and target server.
- `Feedback`: command identification and raw action Feedback JSON in `data`.
- `Result`: command identification, explicit state, success, diagnostic message and payload JSON.

Result status constants:

| Value | Name | Meaning |
| --- | --- | --- |
| 0 | UNKNOWN | No such command/result |
| 1 | RUNNING | Accepted but not terminal |
| 2 | SUCCEEDED | ROS action succeeded or service response received |
| 3 | FAILED | Invalid input, dispatch failure or aborted/rejected action |
| 4 | CANCELED | Underlying action completed cancellation |

`success` is true only for `SUCCEEDED`. A service response may itself contain a
domain-specific `success: false` while the manager reports `SUCCEEDED`: the ROS
service call completed, and the domain response is preserved unchanged in `data`.
Action result and feedback JSON contain the actual ROS payload, not middleware
wrappers such as `status`, `result`, `goal_id` or `feedback`.

These encodings apply only to ROS string fields. REST uses native JSON objects
with `Content-Type: application/json`: `args`, `data` and `command_data` are not
JSON encoded inside strings. A missing payload is an empty ROS `data` string or
REST `null`; a valid empty message is ROS `"{}"` or REST `{}`. Conversion failures
omit only invalid feedback samples (with a logged diagnostic); invalid final
payloads produce `FAILED` with no payload. Non-finite numbers are rejected.

The Goal/Request's declared ROS metadata also constrains numeric ranges, bounded
strings and container lengths, recursively and before execution. Booleans are
not accepted as integers; ordinary float rounding is allowed, but wrapping,
overflow and nonzero-to-zero underflow are not. Scalar octets use one-character
U+0000-U+00FF strings from the standard converter, not numbers or base64. Octet
arrays/sequences retain standard list representations; uint8 lists are numeric.
REST names must be actual strings and `args` actual objects: wrong envelope
types return JSON HTTP 422 without dispatch. Valid envelopes containing invalid
ROS fields instead receive an identified failed command result.

Narrow ROS `string` fields, including bounded strings, reject NUL (U+0000) before
execution, recursively through containers and nested messages. Diagnostics name
the field/index (for example `args.items[0].value`); the input is not sanitized.
`wstring` containing NUL and octet zero remain accepted. This targeted input
restriction does not add general CDR/DDS validation or production serialization
checks; REST remains native JSON and ROS envelope fields remain JSON strings.

`ExecuteCommandAsync.success` acknowledges dispatch, not eventual completion.
`CancelCommand.success` acknowledges a cancellation request, not final cancellation.
Services are not generically cancelable. Query `GetResult` for terminal state.
The action transport also reports its standard ROS goal status.

Synchronous execution waits up to 60 seconds. A timeout response retains the
command ID and `RUNNING` state; it does not cancel the underlying operation.
An empty `GetResult`/`GetFeedback` command ID queries the latest published value.

## Breaking Migration

Version 2 removes CommandArg and template fields from CommandSpec, extends Result
and ExecuteCommandAsync, and changes CancelCommand responses. All ROS clients and
servers must rebuild together. Endpoint prefixes alone cannot make old generated
ROS types compatible with new definitions. The configuration `api_version` is
deployment API metadata, separate from the installed message package version.