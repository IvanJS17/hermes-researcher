---
name: hermes-gateway-debugging
description: Debugging guide for Hermes Gateway issues
---

# Hermes Gateway Debugging

## Gateway Status Check
```bash
hermes status
systemctl --user status hermes-gateway
journalctl --user -u hermes-gateway -n 30 --no-pager
tail -20 ~/.hermes/logs/errors.log
```

## Common Issues

### 1. ImportError: cannot import name 'discover_builtin_tools'
- Symptoms: Gateway fails to process Telegram messages with ImportError
- Debug: Terminal import works fine but gateway context fails
- Note: `from tools.registry import discover_builtin_tools` takes ~12s due to tool discovery - this is normal
- Solution:
  ```bash
  # Clean Python cache
  find ~/.hermes/hermes-agent/tools -name "*.pyc" -delete
  find ~/.hermes/hermes-agent/tools -name "__pycache__" -type d -exec rm -rf {} +
  
  # Restart gateway (use 'start' not 'restart' if stuck in deactivating state)
  systemctl --user stop hermes-gateway
  systemctl --user start hermes-gateway
  ```

### 2. PID File Race on Restart
- Symptoms: "PID file race lost to another gateway instance" error
- Cause: Gateway uses `--replace` flag which replaces in-place. If old process is stuck in "deactivating" state, new process can't start.
- Solution:
  ```bash
  # Check current state
  systemctl --user status hermes-gateway
  
  # If stuck in "deactivating", force kill
  systemctl --user kill hermes-gateway
  sleep 2
  
  # Clean locks
  rm -f ~/.hermes/*.pid ~/.hermes/*.lock
  
  # Start fresh (not restart)
  systemctl --user start hermes-gateway
  ```

### 3. Telegram Network Errors
- Symptoms: "Temporary failure in name resolution", "httpx.ReadError", timeouts
- These are usually transient network issues - gateway auto-reconnects
- If persistent: Check DNS, firewall, or Telegram access

### 4. Telegram Receives Messages but Agent Responses Fail Due to MCP Schema
- Symptoms: Telegram gateway is connected and inbound messages appear in logs, but every agent run fails quickly with an API 400 such as:
  - `Invalid schema for function 'mcp_<server>_<tool>'`
  - `array schema missing items`
  - `Skipping transcript persistence for failed request...`
- Common cause: A configured MCP server registered a malformed tool schema. Example seen with Alegra: `mcp_alegra_invoices__createInvoice` and `mcp_alegra_invoices__updateInvoice` had `invoice.advances` as `type: array` without `items`, which OpenAI/Codex rejects before the model can respond.
- Debug:
  ```bash
  hermes status
  systemctl --user status hermes-gateway --no-pager
  journalctl --user -u hermes-gateway -n 80 --no-pager
  tail -120 ~/.hermes/logs/agent.log
  tail -120 ~/.hermes/logs/errors.log
  python - <<'PY'
  import json, pathlib
  dumps = sorted(pathlib.Path('~/.hermes/sessions').expanduser().glob('request_dump_*.json'))
  if dumps:
      data = json.loads(dumps[-1].read_text())
      body = data.get('request', {}).get('body', {})
      tools = body.get('tools', []) if isinstance(body, dict) else []
      for i, t in enumerate(tools):
          name = t.get('name') or t.get('function', {}).get('name')
          params = t.get('parameters') or t.get('function', {}).get('parameters') or {}
          def walk(path, node):
              if isinstance(node, dict):
                  if node.get('type') == 'array' and 'items' not in node:
                      print(i, name, 'bad array:', path)
                  for k, v in node.items():
                      walk(f'{path}.{k}' if path else k, v)
              elif isinstance(node, list):
                  for j, v in enumerate(node):
                      walk(f'{path}[{j}]', v)
          walk('', params)
  PY
  ```
- Remediation options:
  - Temporarily filter out only the malformed MCP tools for that server, then restart the gateway.
  - Prefer a code fix in Hermes schema sanitization: when any tool JSON schema has `type: array` without `items`, insert a safe `items: {}` before sending tools to the model. This can be fixed locally in `~/.hermes/hermes-agent/tools/schema_sanitizer.py` without touching the MCP server or the upstream API.
  - After `hermes update`, verify whether the built-in sanitizer actually covers this case. As of the observed update to config version 22 / commit `93ddff53`, `tools/schema_sanitizer.py` sanitized object schemas and nested `items`, but did NOT add missing `items` to array schemas. Confirm with a local no-side-effect check:
    ```bash
    cd ~/.hermes/hermes-agent
    source venv/bin/activate
    python - <<'PY'
    from tools.schema_sanitizer import sanitize_tool_schemas
    tools=[{'type':'function','function':{'name':'t','parameters':{'type':'object','properties':{'advances':{'type':'array','description':'x'}}}}}]
    out=sanitize_tool_schemas(tools)
    print(out[0]['function']['parameters']['properties']['advances'])
    PY
    ```
  - If implementing the sanitizer fix, add a regression test in `tests/tools/test_schema_sanitizer.py` for `type: array` without `items`, run that focused test, then restart only `hermes-gateway` and verify Telegram receives/responds.

### 5. Check for Old Gateway Processes
- If behavior is confusing, check whether another gateway is also running:
  ```bash
  ps -eo pid,ppid,stat,lstart,cmd | awk 'NR==1 || /hermes-gateway|openclaw-gateway|telegram|hermes_cli.main gateway/'
  systemctl --user list-units --type=service --all --no-pager | awk 'NR==1 || /hermes|openclaw|telegram/'
  ```
- If another gateway is active, verify whether it uses the same Telegram bot token before blaming token contention. Different bot IDs are not direct polling competitors.

## Restart Sequence
1. Check for running processes: `ps aux | grep hermes`
2. Check current state: `systemctl --user status hermes-gateway`
3. If stuck in "deactivating" or old process alive: `systemctl --user kill hermes-gateway`
4. Clean locks: `rm -f ~/.hermes/*.pid ~/.hermes/*.lock`
5. Start fresh: `systemctl --user start hermes-gateway` (NOT restart)
6. Wait 5s, verify: `systemctl --user status hermes-gateway`

## Manual Import Test
```bash
cd ~/.hermes/hermes-agent && source venv/bin/activate
python -c "from tools.registry import discover_builtin_tools; print(discover_builtin_tools())"
```
