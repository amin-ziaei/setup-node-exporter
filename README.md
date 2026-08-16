# Setup Node Exporter

An Ansible role and playbook to install, configure, and run [Prometheus Node Exporter](https://github.com/prometheus/node_exporter) as a `systemd` service on Linux hosts.

## Description

This project automates the deployment of Node Exporter, which exposes a wide
variety of hardware- and OS-level metrics for collection by Prometheus.

The role performs the following steps:

1. Creates a dedicated system group and user (`node_exporter`) with no login shell.
2. Downloads the requested Node Exporter release from GitHub.
3. Extracts the archive and installs the binary to `/usr/local/bin/node_exporter`.
4. Renders a `systemd` unit file from a template.
5. Enables and starts the `node_exporter` service.
6. Cleans up temporary download and extraction artifacts.

## Requirements

- Ansible 2.9+ on the control node.
- A Linux target host (x86_64 / `amd64`) with `systemd`.
- `become` (sudo/root) privileges on the target host.
- Outbound internet access on the target host to download the release from GitHub.

## Project Structure

```text
ansible.cfg                         # Ansible configuration (roles_path, inventory)
node-exporter.yaml                  # Playbook that applies the node_exporter role
README.md
roles/
└── node_exporter/                  # Ansible role
    ├── defaults/
    │   └── main.yml                # Default variables
    ├── handlers/
    │   └── main.yml                # Handlers (reload systemd, restart service)
    ├── tasks/
    │   └── main.yml                # Main task list
    └── templates/
        └── node_exporter.service.j2  # systemd unit template
```

## Role Variables

All variables are defined in `node_exporter/defaults/main.yml` and can be overridden.

| Variable                       | Default                       | Description                                         |
| ------------------------------ | ----------------------------- | --------------------------------------------------- |
| `node_exporter_version`        | `1.12.1`                      | Node Exporter release version to install.           |
| `node_exporter_user`           | `node_exporter`               | System user that runs the service.                  |
| `node_exporter_group`          | `node_exporter`               | System group for the service user.                  |
| `node_exporter_listen_address` | `0.0.0.0:9100`                | Address and port the exporter listens on.           |
| `node_exporter_textfile_directory` | `/var/lib/node_exporter/textfile_collector` | Directory scanned by the `--collector.textfile` collector. Created and chowned to `node_exporter_user`/`node_exporter_group` automatically. |
| `node_exporter_extra_collectors` | see `defaults/main.yml`     | List of collectors to enable that are **not enabled by default** (e.g. `meminfo`, `diskstats`, `netstat`, `systemd`, `processes`, etc.). Collectors already enabled by default (`filesystem`, `loadavg`, ...) don't need to be listed. |
| `node_exporter_download_url`   | GitHub release URL (computed) | Download URL, derived from `node_exporter_version`. |
| `node_exporter_http_proxy`     | `""` (disabled)               | HTTP proxy used when downloading the release (e.g. `http://proxy.example.com:3128`). |
| `node_exporter_https_proxy`    | `""` (disabled)               | HTTPS proxy used when downloading the release. |

## Usage

### 1. Define your inventory

Create an inventory file (e.g. `inventory.ini`):

```ini
[all]
server1 ansible_host=192.168.1.10
server2 ansible_host=192.168.1.11
```

### 2. Run the playbook

```bash
ansible-playbook -i inventory.ini node-exporter.yaml
```

### 3. Override defaults (optional)

You can override variables on the command line:

```bash
ansible-playbook -i inventory.ini node-exporter.yaml \
  -e "node_exporter_version=1.8.2" \
  -e "node_exporter_listen_address=0.0.0.0:9200"
```

Or in your playbook / `group_vars`:

```yaml
- name: Install Node Exporter
  hosts: all
  become: true
  roles:
    - role: node_exporter
      vars:
        node_exporter_version: "1.8.2"
        node_exporter_listen_address: "0.0.0.0:9100"
```

## Verification

After the playbook completes, verify the service and metrics endpoint on a target host:

```bash
systemctl daemon-reload
systemctl restart node_exporter

# Check the service status
systemctl status node_exporter

# Query the metrics endpoint
curl http://localhost:9100/metrics
```

To confirm which collectors are active:

```bash
curl -s http://localhost:9100/metrics | grep 'node_scrape_collector_success{'
```

Each line shows `collector="<name>"` with a value of `1` (enabled/success) or `0` (failed). Collectors not listed here are disabled.

## Prometheus Scrape Configuration

Add the targets to your Prometheus configuration to start collecting metrics:

```yaml
scrape_configs:
  - job_name: "node_exporter"
    static_configs:
      - targets:
          - "192.168.1.10:9100"
          - "192.168.1.11:9100"
```

## Uninstall

Node Exporter can be removed manually from a target host:

```bash
sudo systemctl disable --now node_exporter
sudo rm /etc/systemd/system/node_exporter.service
sudo systemctl daemon-reload
sudo rm /usr/local/bin/node_exporter
sudo userdel node_exporter
```


