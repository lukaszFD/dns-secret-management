# dns-secret-management

Backup DNS node for the home network, running on a Raspberry Pi 4B.
Pi-hole filters ads and malicious domains, Unbound resolves recursively (no third-party upstream DNS), HashiCorp Vault keeps the secrets, and Nginx puts the web UIs behind TLS. Everything is deployed with Ansible.

It is the fallback resolver for when the main [Cyber Sentinel](https://github.com/lukaszFD/cyber-sentinel) host is down or being redeployed.

## How it works

```
LAN client ──53/udp,tcp──► Pi-hole (10.10.10.4) ──► Unbound (10.10.10.2) ──► root / TLD / authoritative servers
                                │
                                └─ blocklists from config/pihole/adlists.txt

Browser ──443──► Nginx (10.10.10.100) ──► pihole:80
                                       └► hashicorp_vault:8200
```

All containers share the `internal_network` bridge (`10.10.10.0/24`). Only port 53 (Pi-hole), 80/443 (Nginx) and 8200 (Vault) are published on the host.

| Service | Image | IP | Role |
|---|---|---|---|
| unbound | `klutchell/unbound` | 10.10.10.2 | Recursive resolver with DNSSEC, prefetch and serve-expired cache |
| pihole | `pihole/pihole` | 10.10.10.4 | DNS filtering, the address clients use |
| vault | `hashicorp/vault` | 10.10.10.12 | Secret storage (KV v2, file backend) |
| nginx-proxy | `nginx` | 10.10.10.100 | TLS termination for the web UIs (started by playbook 05) |

## Repository layout

```
ansible/
  00_main.yml                     # entry point, imports the playbooks below
  01_setup_secrets.yml            # .env with the Vault token
  02_setup_security.yml           # UFW: deny all, allow 22/80/443/53
  03_setup_system.yml             # base packages, Docker CE + Compose plugin (amd64/arm64/armhf)
  04_1_prepare_stack.yml          # directories, compose file, Unbound config
  04_2_deploy_containers.yml      # docker compose up
  04_3_post_config.yml            # Fail2Ban for SSH (+ Pi-hole password/adlists, currently commented out)
  05_deploy_proxy.yml             # certificates from Ansible Vault + Nginx container
  06_initialize_provision_vault.yml  # Vault init, unseal, KV engine, app secrets
  group_vars/all/all_servers.yml  # paths and deployment user
  hosts.ini                       # inventory (rpi4-prod)
  templates/                      # env.j2, nginx_service.conf.j2
config/
  unbound/unbound.conf
  pihole/adlists.txt
docker/docker-compose.yml
```

## Requirements

- Raspberry Pi 4B (or any Debian-based host) reachable over SSH as `hunter`
- Ansible on the control machine, with the `community.docker` collection
- SSH key on a PKCS#11 token (OpenSC) — see `ssh_args` in `ansible.cfg`; remove that option if you use a regular key
- TLS certificate and key for each proxied service (`pihole.secure`, `hashicorp_vault.secure`)

## Configuration

1. Adjust `ansible/hosts.ini` (host IP and user) and `ansible/group_vars/all/all_servers.yml` (`main_repo_source_dir` must point to your clone).
2. Create the vault password file `ansible/.vault_pass` (git-ignored) and update its path in `ansible.cfg`.
3. Create the encrypted secrets file `ansible/group_vars/all/vault.yml` (git-ignored):

   ```bash
   ansible-vault create ansible/group_vars/all/vault.yml
   ```

   Variables the playbooks expect:

   ```yaml
   vault_root_token: ""              # Vault root token, filled in after the first 06 run
   vault_pihole_admin_password: ""
   vault_mysql_password: ""          # stored in Vault for Cyber Sentinel
   vault_pihole_cert: |              # PEM, used by 05
   vault_pihole_key: |
   vault_hashicorp_vault_cert: |
   vault_hashicorp_vault_key: |
   # still referenced by 04_1 (inherited from Cyber Sentinel)
   vault_grafana_password: ""
   vault_mongodb_password: ""
   vault_mysql_root_password: ""
   ```

4. Add or remove blocklists in `config/pihole/adlists.txt`.

## Deployment

Uncomment the playbooks you want in `ansible/00_main.yml` and run:

```bash
cd ansible
ansible-playbook 00_main.yml
```

Order for a fresh host: `01 → 02 → 03 → 04_1 → 04_2 → 04_3 → 05 → 06`.

### First Vault start

Playbook 06 initializes and unseals Vault, then prints the root token and unseal keys **once**. Save them somewhere safe, put the root token into `vault_root_token` in `vault.yml`, and re-run 01 so `.env` gets it.

Vault uses the file backend, so after a container or host restart it comes up sealed and has to be unsealed again (`vault operator unseal`).

## Access

Add the names to your local DNS (e.g. a Pi-hole local record pointing to the RPi):

- Pi-hole: `https://pihole.secure/admin`
- Vault: `https://hashicorp_vault.secure`

Point clients (or the router's secondary DNS) at the RPi's IP to use it as the backup resolver.

## Checks

```bash
dig @<rpi-ip> example.com            # resolves through Pi-hole + Unbound
dig @<rpi-ip> <blocklisted-domain>   # should return 0.0.0.0
dig @<rpi-ip> dnssec-failed.org      # should return SERVFAIL (DNSSEC validation)
docker exec hashicorp_vault vault status
```
