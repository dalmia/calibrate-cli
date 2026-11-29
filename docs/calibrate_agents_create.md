## calibrate agents create

Create agent

### Synopsis

Create an agent to test inside Calibrate or connect your existing agent to Calibrate

```
calibrate agents create [flags]
```

### Examples

```
  calibrate agents create --name Support Agent
```

### Options

```
      --body string                     Request body as JSON (alternative to individual flags). Can also be provided via stdin.
  -c, --config-param type               Agent behavioral config. The keys depend on type.
                                        
                                        **`type=agent`**, built inside Calibrate:
                                        - `system_prompt`: the agent's instructions
                                        - `llm.model`: `provider/model`, e.g. `openai/gpt-4.1` or `google/gemini-3.5-flash-lite`
                                        - `stt.provider`: `deepgram`, `openai`, `cartesia`, `elevenlabs`, `google`, `sarvam`, or `smallest`
                                        - `tts.provider`: `cartesia`, `openai`, `google`, `elevenlabs`, `sarvam`, or `smallest`
                                        - `settings.agent_speaks_first`, `settings.max_assistant_turns`
                                        - `system_tools.end_call`: let the agent end the call
                                        - `data_extraction_fields`: `[{name, type, description, required}]`
                                        - `knowledge_base.text`: information the agent reads before every reply, added after `system_prompt`. At most 5,000 characters
                                        
                                        ```json
                                        {
                                          "system_prompt": "You are a helpful support agent.",
                                          "llm": {"model": "openai/gpt-4.1"},
                                          "stt": {"provider": "deepgram"},
                                          "tts": {"provider": "elevenlabs"},
                                          "settings": {"agent_speaks_first": true, "max_assistant_turns": 50}
                                        }
                                        ```
                                        
                                        **`type=connection`**, your own HTTP endpoint:
                                        - `agent_url`: public HTTP(S) endpoint your agent is called at
                                        - `agent_headers`: headers sent on each request, e.g. auth
                                        - `benchmark_provider`: `openrouter` by default. Other values: `openai`, `google`, `anthropic`, `meta-llama`, `mistralai`, `deepseek`, `x-ai`, `cohere`, `qwen`, or `ai21`
                                        
                                        ```json
                                        {
                                          "agent_url": "https://api.example.com/agent",
                                          "agent_headers": {"Authorization": "Bearer <token>"},
                                          "benchmark_provider": "openrouter"
                                        }
                                        ```
                                        
                                        **Either type**:
                                        - `traces.scoring.enabled`: whether the traces you send for this agent are scored by its linked evaluators. On unless you set it to `false`. Turning it back on needs at least one linked evaluator that can score traces
                                        
                                        ```json
                                        {"traces": {"scoring": {"enabled": false} }}
                                        ```
                                        
                                        - `talk_to_agent.messages_per_day`: how many replies the agent's chat link may give in a day, counted from midnight UTC. From 1 up to `max_chat_replies_per_day` from `GET /org-limits/me`. Omit to use the workspace's `talk_to_agent.default_messages_per_day`
                                        
                                        ```json
                                        {"talk_to_agent": {"messages_per_day": 50} }
                                        ```
                                        
                                        Every request Calibrate makes to your endpoint carries the header
                                        `X-Calibrate-Eval: 1`. Read it to tell a test run from a real user, for example
                                        to tag the trace you send back or to skip sending one.
                                        
                                        For `type=agent`, omitted keys inherit managed defaults. Omit `config` entirely to use all defaults. For `type=connection`, `config` is stored as-is and must contain `agent_url`
  -h, --help                            help for create
  -i, --interaction-type conversation   What the agent expects in the request body:
                                        
                                        - conversation: a normal back-and-forth agent, answers within an ongoing conversation. Receives `{"messages": [...]}`
                                        - `general`: a one-shot agent, takes a single plain input and produces a single plain output, no conversation. Receives `{"input": "..."}` (options: conversation, general) (default "conversation")
  -n, --name string                     Agent name, unique within the workspace [required]
  -t, --type agent                      - agent: built inside Calibrate
                                        - `connection`: your existing agent connected to Calibrate (options: agent, connection) (default "agent")
  -x, --x-api-key string                string value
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
