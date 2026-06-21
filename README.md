<<<<<<< HEAD
# awesome--ambient-agents
=======
# Ambient Agents — Observability Pipeline

Prometheus + logs → Kafka → Ollama triage → Claude escalation → Slack

```
Alertmanager ──webhook──┐
                        ├──► ws-gateway ──► metrics.raw ──┐
Prometheus remote_write─┘                                  │
                                                           ├──► triage-agent (Ollama, always-on)
Vector (container logs) ──────────────────► logs.raw ──────┘         │
                                                                      │ red_flag=true only
                                                                      ▼
                                                           events.scored
                                                                      │
                                                                      ▼
                                                    escalation-agent (Claude)
                                                                      │
                                                          ┌───────────┴────────────┐
                                                          ▼                        ▼
                                                  incidents.enriched          Slack webhook
```

**Two-tier LLM design:**
- **Ollama (local, always-on):** classifies every event, cheap, no API cost, no data leaving your network.
- **Claude (cloud, conditional):** only called when Ollama (or a deterministic rule) sets `red_flag=true`. Does root-cause analysis and drives the Slack notification.

## Quick start

```bash
cp .env.example .env          # fill in ANTHROPIC_API_KEY and SLACK_WEBHOOK_URL
make build
make up
make kafka-topics             # verify all 5 topics created
make test-webhook             # fire a synthetic critical alert end-to-end
```

Kafka UI is available at http://localhost:8089.

## Services

| Service | Port | Purpose |
|---|---|---|
| `ws-gateway` | 8001 | Receives Alertmanager webhooks + Prometheus remote_write, broadcasts WS, publishes to Kafka |
| `triage-agent` | — | Ollama-powered consumer of `metrics.raw` + `logs.raw` |
| `escalation-agent` | — | Claude-powered consumer of `events.scored` (red flags only) |
| `log-shipper` | — | Vector: tails container logs → `logs.raw` |
| `kafka` | 9092 | Message broker |
| `kafka-ui` | 8089 | Topic browser |
| `prometheus` | 9090 | Metrics collection |
| `alertmanager` | 9093 | Alert routing |
| `ollama` | 11434 | Local LLM server |

## Kafka topics

| Topic | Retention | Purpose |
|---|---|---|
| `metrics.raw` | 24h | Raw normalized metric/alert events |
| `logs.raw` | 24h | Raw normalized log events |
| `events.scored` | 7d | Ollama-triaged events with `red_flag` flag |
| `incidents.enriched` | 30d | Claude-analyzed incidents |
| `agent.dlq` | 14d | Dead-letter queue for failed processing |

## Tuning red flag sensitivity

Edit `services/triage-agent/app/rules.py` to adjust CPU/memory/disk thresholds and error log keyword patterns. These deterministic rules run before any LLM call and are the primary cost control lever.

## GPU for Ollama

The `docker-compose.yml` includes an `nvidia` device reservation block. If you're on a CPU-only host, comment out the `deploy:` section in the `ollama` service.

## Adding log sources

Edit `services/log-shipper/config/vector.toml`. Swap `docker_logs` for a `file` source if you're tailing app log files on disk rather than container stdout.
>>>>>>> 23de310 (Initial commit)
