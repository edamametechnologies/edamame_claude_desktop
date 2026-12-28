# Validation Matrix

| Area | Check | Mechanism | Expected result |
|---|---|---|---|
| Transcript contract | Parse Desktop Cowork transcript fixtures from the local-agent-mode root | `node --test tests/adapter.test.mjs` | transcript parsing yields valid `RawReasoningSessionPayload` rows with correct `agent_type`, `agent_instance_id`, tools, commands, ports, paths, and expected traffic hints |
| Bridge contract | Exercise MCP lifecycle, tool dispatch, resources, pairing, refresh hooks, and retry behavior | `node --test tests/bridge.test.mjs` | `initialize`, `tools/list`, `resources/read`, control-center tools, `claude_desktop_refresh_behavioral_model`, and `claude_desktop_healthcheck` behave consistently |
| Package install | Render a per-user install and MCP snippet | `bash setup/install.sh <workspace>` or `pwsh ./setup/install.ps1 -WorkspaceRoot <workspace>` | package files, config, and Claude Desktop MCP registration are created without overwriting unrelated user config |
| Local health | Validate config, credentials, endpoint reachability and the divergence engine (the model's status is in the EDAMAME app) | `bash setup/healthcheck.sh --strict --json` | all checks report healthy when Claude Desktop is paired to a running EDAMAME host |
| Raw ingest E2E | Inject synthetic Claude Desktop transcripts and poll the merged behavioral model | `bash tests/e2e_inject_intent.sh` | every injected `session_key` appears under the correct `agent_type=claude_desktop` and `agent_instance_id` |
| Workflow parity | Verify install/unit contract in CI | `.github/workflows/tests.yml` | manifest, structure, install, unit tests, and bridge contract checks pass on Linux, macOS, and Windows |
| Workflow E2E | Retired in EDAMAME 1.7.0 | none (the stub workflow is gone) | see [edamame_posture fleet monitoring](https://github.com/edamametechnologies/edamame_posture_cli/blob/main/tests/e2e/E2E_TESTS.md) |
| Pairing UX | Validate app-mediated and posture-hosted pairing flows manually | workstation exercise | control-center status becomes healthy and persisted credentials let the bridge reconnect cleanly |
| Restart recovery | Restart the EDAMAME host with an empty remote model store | workstation exercise | the next Claude Desktop refresh restores or repushes the local contributor slice |

## Recommended Local Sequence

1. `node --test tests/*.test.mjs`
2. `bash setup/healthcheck.sh --strict --json`
3. `bash tests/e2e_inject_intent.sh`
