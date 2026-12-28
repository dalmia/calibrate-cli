## calibrate datasets upload-item

Upload dataset item

### Synopsis

Add one item to a dataset: a WAV file with its transcript for STT, or only the text for TTS

```
calibrate datasets upload-item [flags]
```

### Examples

```
  calibrate datasets upload-item --dataset-id f47ac10b-58cc-4372-a567-0e02b2c3d479
```

### Options

```
  -a, --audio string        WAV file of the spoken audio, at most 25 MB and 10 minutes long. **Required for STT datasets. Must be omitted for TTS datasets**
      --dataset-id string   The dataset to add the item to [required]
  -h, --help                help for upload-item
  -t, --text string         For STT, the ground-truth transcript of the audio. For TTS, the text to synthesize [required]
  -x, --x-api-key string    string value
```

### Options inherited from parent commands

```
      --agent-mode             Enable structured errors and default TOON output for AI coding agents. Automatically enabled when a known agent environment is detected (CLAUDE_CODE, CURSOR_AGENT, etc.). Use --agent-mode=false to disable.
      --api-key-auth string    Workspace API key. Create one under Your workspace → API keys.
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

* [calibrate datasets](calibrate_datasets.md)	 - Operations for datasets
