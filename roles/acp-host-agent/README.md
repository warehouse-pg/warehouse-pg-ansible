# acp-host-agent

Installs the `edb-acp-host-agent` RPM from the EDB repository on **all cluster nodes** (`whpg_clusters`: coordinator, standby and segments). The agent connects to the WEM relay port and registers activity handlers that WEM uses to execute cluster management operations remotely.

The agent's configuration file `/etc/edb/acp-host-agent/acp-host-agent.conf` is edited in place - only the keys controlled by Ansible variables are written; all RPM-shipped commented examples remain untouched.

## Run

```bash
ansible-playbook -i inventory-with-standby-and-monitoring.yml playbook.yml --tags acp-host-agent
```

## Key variables

| Variable | Default | Description |
|---|---|---|
| `acp_agent_package_name` | `edb-acp-host-agent` | RPM package name from the EDB repository. |
| `acp_agent_version` | `""` | Pin a specific RPM version (e.g. `1.2.3`). Leave empty to install whatever the EDB repository provides. |
| `acp_agent_upgrade` | `install-but-no-automatic-upgrades` | Install/upgrade/remove policy. Accepted values: `install-but-no-automatic-upgrades`, `always-upgrade-to-latest-minor`, `absent`. |
| `wem_connect_address` | `{{ wem_connect_host }}:{{ wem_port + 1 }}` | WEM relay address (`host:port`). Derived in the role defaults from `wem_host` IP (`wem_connect_host`, fallback `127.0.0.1`) and `wem_port` (fallback `8080`) + 1. Override via inventory or `-e wem_connect_address=<host>:<port>`. |
| `wem_task_queues` | auto-derived from `whpg_role` | Task queue(s) the agent polls. Comma-separated. Defaults to `coordinator-tasks` for coordinators, `standby-tasks` for standbys. For segments no value is written to the agent config and the agent uses its built-in default. |
| `wem_join_token` | `""` | Join token of the WEM cluster these hosts belong to (`wemjt_` followed by 43 base64url characters), copied from WEM when the cluster is added. Set per cluster in the inventory's `cluster_<name>/vars`, next to `wem_host`. When set, it is written to `/etc/edb/acp-host-agent/join-token` (owner `acp-host-agent`, mode `0600`) before the agent starts, and WEM approves each host into that cluster on its first registration. Empty leaves the file alone: the agent generates its own token and waits for an admin to approve it in WEM. The play fails early when the value is not shaped like a join token. |
| `wem_db_credentials` | `[]` | Database roles and passwords (a list of `{role, password}`) the agent logs in to the local coordinator with when WEM reaches the cluster's database through the agent; WEM itself never holds them. Written on the coordinator and standby hosts to `/etc/edb/acp-host-agent/db-credentials` (`acp_agent_db_credentials_file`; owner `acp-host-agent`, mode `0600`, one `role:password` per line with `\` and `:` in the password escaped by a backslash). Changing them rewrites the file and restarts the agent. Empty leaves the file alone; the file is removed with the agent (`acp_agent_upgrade: absent`). The coordinator's `pg_hba.conf` must accept each role from `127.0.0.1` with a password method; `whpg_user` already is (`md5`), so `[{role: "{{ whpg_user }}", password: "{{ whpg_password }}"}]` works as is. |
| `agent_id` | `""` | Stable per-host identifier. Leave empty to auto-derive from DMI UUID / MAC. |
| `agent_state_dir` | `""` | Directory where the Ed25519 enrollment keypair is stored. Leave empty to use the RPM default. |
| `wem_database` | `""` | WHPG database psql connects to for WEM data (default: `wem` if unset). |
| `agent_log_level` | `info` | Log level filter (`error`, `warn`, `info`, `debug`, `trace`). |
| `greenplum_path` | `/usr/edb/whpg7/greenplum_path.sh` | Path to `greenplum_path.sh`, sourced before running WHPG commands. |

## Notes

- Runs on all hosts in `whpg_clusters` (coordinator, standby and segments).
- `wem_connect_address` is resolved automatically from `wem_host` in the role defaults - it points to the WEM host's private IP at `wem_port + 1`. Override via inventory or `-e wem_connect_address=<host>:<port>`.
- WEM runs as a single process; no additional services need to be managed separately.
- `wem_db_credentials` holds secrets: the tasks that check and write them run with `no_log: true` (a failed password check prints only the task name), and the role check prints role names only. Keep the passwords in Ansible Vault.
- `wem_join_token` is a secret: the task that writes it runs with `no_log: true`, and the pre-flight check reports only the expected format, never the value. Keep it in an Ansible Vault-encrypted variable rather than in plain inventory. Changing it rewrites the file and restarts the agent.
