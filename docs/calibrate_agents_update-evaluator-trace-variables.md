## calibrate agents update-evaluator-trace-variables

Update evaluator trace variables

### Synopsis

Choose which part of a trace fills each variable of an evaluator

```
calibrate agents update-evaluator-trace-variables [flags]
```

### Examples

```
  calibrate agents update-evaluator-trace-variables --agent-uuid f47ac10b-58cc-4372-a567-0e02b2c3d479 --evaluator-uuid f47ac10b-58cc-4372-a567-0e02b2c3d479 --trace-variables '{"ai_reply":"output.response","nurse_reply":"metadata.expert_answer"}'
```

### Options

```
  -a, --agent-uuid string       The agent the evaluator is linked to [required]
      --body string             Request body as JSON (alternative to individual flags). Can also be provided via stdin.
  -e, --evaluator-uuid string   The evaluator whose variables to fill [required]
  -h, --help                    help for update-evaluator-trace-variables
  -t, --trace-variables input   Which part of a trace fills each variable, keyed by variable name. Each value is one of:
                                
                                - input: the trace's input
                                - `output.response`: the agent's reply
                                - `output.tool_calls`: the tool calls the agent issued
                                - `labels`: the trace's labels
                                - `conversation_id`: the conversation ID sent with the trace
                                - `message_id`: the message ID sent with the trace
                                - `feedback.comment`: the comment given by the user along with the feedback for the trace
                                - `metadata.<key>`: the metadata entry with that key
                                - `fixed:<value>`: the text after `fixed:`, used unchanged for every trace
                                
                                Every variable needs a value. Replaces the stored choices, and an empty object clears them [required]
  -x, --x-api-key string        string value
```

### Options inherited from parent commands

```
      --agent-mode             Enable structured errors and default TOON output for AI coding agents. Automatically enabled when a known agent environment is detected (CLAUDE_CODE, CURSOR_AGENT, etc.). Use --agent-mode=false to disable.
      --api-key-auth string    Workspace API key. Create one under Workspace settings → API keys.
      --color string           Control colored output: auto (color when output is a TTY), always, or never. Respects NO_COLOR and FORCE_COLOR env vars. (default "auto")
  -d, --debug                  Log request and response diagnostics to stderr
      --dry-run                Preview the request that would be sent without executing it (output to stderr)
  -H, --header stringArray     Set a custom HTTP request header (format: "Key: Value"). Can be specified multiple times.
      --include-headers        Include HTTP response headers in the output
  -q, --jq string              Filter and transform output using a jq expression (e.g., '.name', '.items[] | .id')
      --no-interactive         Disable all interactive features (auto-prompting, explorer auto-launch, TUI forms)
  -o, --output-format string   Specify the output format. Options: pretty, json, yaml, table, toon. (default "pretty")
      --server string          Select a server by index (for indexed servers) or name (for named servers)
      --server-url string      Override the default server URL
      --timeout string         HTTP request timeout (e.g., 30s, 5m, 100ms)
      --usage                  Print the CLI Usage schema in KDL format
```

### SEE ALSO

* [calibrate agents](calibrate_agents.md)	 - Operations for agents
