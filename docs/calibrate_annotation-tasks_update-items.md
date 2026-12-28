## calibrate annotation-tasks update-items

Bulk update items

### Synopsis

Bulk-update item payloads in a task

```
calibrate annotation-tasks update-items [flags]
```

### Examples

```
  calibrate annotation-tasks update-items --task-uuid f47ac10b-58cc-4372-a567-0e02b2c3d479 --updates '[{"uuid":"f47ac10b-58cc-4372-a567-0e02b2c3d479","payload":{"name":"<value>","chat_history":[{"role":"<value>","file":{"data":"data:image/jpeg;base64,/9j/4AAQSkZJRgABAQ..."} }],"agent_response":{"content":"<value>","file":{"data":"data:image/jpeg;base64,/9j/4AAQSkZJRgABAQ..."} },"input":"<value>","output":null,"transcript":[{"role":"<value>","file":{"data":"data:image/jpeg;base64,/9j/4AAQSkZJRgABAQ..."} }]} }]'
```

### Options

```
      --body string        Request body as JSON (alternative to individual flags). Can also be provided via stdin.
  -h, --help               help for update-items
  -t, --task-uuid string   Annotation task to act on [required]
  -u, --updates string     The new payload for each item you're updating. Entries not in this task, or referencing deleted items, are skipped [required]
  -x, --x-api-key string   string value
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

* [calibrate annotation-tasks](calibrate_annotation-tasks.md)	 - Operations for annotation-tasks
