# IBKRGatewayManager

IBKRGatewayManager runs the Interactive Brokers Gateway VM for QuantStrategyLab's
single portfolio. Investing involves risk. This project provides no investment advice.

## What this is

InteractiveBrokersPlatform connects to the Gateway for paper and live accounts.
This repository deploys the container, monitors login and recovers the API
when it stops responding.

## Architecture

The portfolio combines core (frozen V2 rules for monthly fund allocation), intraday
(long or short Nasdaq 100 exposure through leveraged ETFs, flat each evening)
and trend (one trend-following fund). Intraday and trend each have a small fixed
share. A deterministic gate selects off, shadow (records only), paper (broker
practice account) or live for each part. AI review is advisory.

Cloud schedulers run trading jobs. The web console and Telegram report system
state. An outside timer starts the daily Gateway maintenance here.

## What this is not

- Never use this manager to select strategies, switch lanes, submit orders or cancel them.
- Never interrupt a production session for research or routine diagnostics.
- Never infer account identity from a green workflow, a container or an open port.
  Verify the API and the expected account before routing platform traffic.
- Never acknowledge an unknown Gateway dialog. By default, recovery allows one
  restart for a transient blocker without clicking it. Persistent blockers need operator review.

## Quick start

Run the [local checks](AGENTS.md#local-checks) from the repository root on Linux
with Bash, Python 3 and standard shell utilities. For example, the workflow
check uses local stand-ins for cloud and Docker commands.

```bash
bash tests/test_workflow_shared_config.sh
```

To build the image without starting a session, use Docker with network access.

```bash
docker build --pull --tag ibkr-gateway-manager:ci .
```

## Configuration

Use a Google Compute Engine VM with systemd, Docker, Compose v2, Python 3,
sudo access, SSH through IAP and outbound access to IBKR. Configure Workload
Identity Federation for Actions and grant access to the target's secrets.

Set the Actions secret `IB_GATEWAY_TARGETS_JSON` to single-line JSON keyed by
non-sensitive target names, or a list of objects with unique `name` fields.
[Deploy and Keep Active](.github/workflows/main.yml) also accepts
`IB_GATEWAY_PAPER_TARGETS_JSON`. Every entry there must set `mode` to `paper`.

- Set `gcp_project_id`, `gcp_workload_identity_provider` and
  `gcp_workload_identity_service_account` for cloud access.
- Set `gce_user`, `gce_instance_name`, `gce_zone` and a dedicated `deploy_path`.
- Set `mode` to `paper` or `live`. Restrict `cloud_run_egress_cidr` to trusted
  clients and set `allow_connections_from_localhost_only` for the network path.
- Check API permissions separately. [Compose](docker-compose.yml) defaults
  `READ_ONLY_API` to `no`. Paper mode selects the practice account.
- For installation, supply Secret Manager names in `ssh_private_key_secret_name`,
  `tws_userid_secret_name` and `tws_password_secret_name`. Use
  `gcp_secret_project_id` for a separate secret project in the deploy workflow.
- TOTP autofill is off by default. Setting `ibkr_2fa_autofill` to `true` requires
  `totp_secret_secret_name`. Login does not require VNC.

## Install and run

In **Deploy and Keep Active**, select `main`, one explicit `target` and
`deploy_mode=full`. Set `approved_ref=refs/heads/main` and `expected_sha` to the
exact approved 40-character lowercase commit SHA. A full run replaces the
deployment directory, writes a mode-0600 `.env`, rebuilds and starts the service,
checks readiness and installs the 2FA, health check and daily restart timers.

Timer runs set `as_schedule=true`. They use `keepalive` with the deployed source
and environment, only between 20:00 and 20:55 New York time (on the weekend for
`weekend_only` targets). Start them at 00:15 and 01:15 UTC to cover both clock
changes. GitHub's own schedule is not used because it starts hours late. Recovery
can rebuild a missing image or recreate a container. A timer run can also reset
the VM after a connection failure. Setting `maintenance_enabled` to `false` skips
timer runs for that target. It leaves the VM timers and manual operations active.

Logs name a target only by its position, such as `target-0`. This also works as the
`target` input. A name typed there appears in the public log.

Use `restore-env` with the same target and source checks to restore a missing
`.env` against a matching running container. It refuses to overwrite a file.

## Status and repair

Both workflows below read only `IB_GATEWAY_TARGETS_JSON` and look up the SSH
key in `gcp_project_id`. Select one target explicitly. The default is `all`.

- [Diagnose Gateway](.github/workflows/diagnose.yml) collects filtered diagnostics.
  `GATEWAY_RUNTIME_RECEIPT=READY` means the container runs and all three timers are active.
- [Remote Gateway Maintenance](.github/workflows/remote-maintenance.yml) defaults
  to `stop-2fa-bot`. Choose `status` for inspection. `stop-gateway` disables timers
  and takes Compose down. `restart-gateway` recreates the service without building,
  runs readiness recovery and reinstalls the watchers.

## Repository layout

Compose mounts [the 2FA bot](2fa_bot.py). The
[Dockerfile](Dockerfile) installs its dependencies and the [startup override](container_overrides/run.sh).
[Host scripts](scripts/) manage timers and recovery. [CI](.github/workflows/ci.yml)
runs the shell and Python checks and builds the image.

## Contributing

See the [documentation index](docs/README.md) for contribution and review rules.

## Security

Keep target JSON, credentials, TOTP seeds and account details out of Git and
logs. Restrict access to the VM and its `.env`. [Report exposures privately](SECURITY.md).

## License

See [LICENSE](LICENSE).
