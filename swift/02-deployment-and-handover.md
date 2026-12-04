# OpenStack Swift SAIO - Person 2: Installation, Configuration & Handover

## 1. Environment & Installed Packages
- Host: `swift01` (`192.168.1.180` on `localnet1`)
- OS: Ubuntu 24.04.3 LTS (2 vCPU / 2 GB RAM)
- Packages Installed: `swift` (2.33.0), `swift-proxy`, `swift-account`, `swift-container`, `swift-object`, `memcached` (1.6.24), `rsync` (3.2.8), `python3-swiftclient` (4.5.0)
- Storage Ownership & Cache: Set `/srv/node/vdb{1..4}` and `/var/cache/swift` ownership to `swift:swift`

## 2. Service Components & Configuration
All services bind to `127.0.0.1` so access stays internal and client testing goes through an SSH tunnel via `controller01`.

| Service | Bind Address & Port | Key Settings |
| :--- | :--- | :--- |
| `swift-proxy` | `127.0.0.1:8080` | `workers = 1`, TempAuth (`test:tester`, `admin:admin`), `account_autocreate = true` |
| `swift-object` | `127.0.0.1:6200` | `workers = 1`, `devices = /srv/node`, `mount_check = true` |
| `swift-container` | `127.0.0.1:6201` | `workers = 1`, `devices = /srv/node`, `mount_check = true` |
| `swift-account` | `127.0.0.1:6202` | `workers = 1`, `devices = /srv/node`, `mount_check = true` |
| `memcached` | `127.0.0.1:11211` | 64 MB memory limit (`-m 64`) |
| `rsync` | `127.0.0.1:873` | Modules: `account`, `container`, `object` pointing to `/srv/node/` |

- Hash & Storage Policy (`/etc/swift/swift.conf`): Generated random `swift_hash_path_prefix` and `swift_hash_path_suffix` (redacted in evidence), configured `Policy-0` as default.
- Memory Tuning (2 GB RAM): Set `workers = 1` across proxy and storage servers and disabled non-essential background daemons (`swift-container-reconciler`, `swift-container-sharder`, `swift-container-sync`, `swift-object-reconstructor`).

## 3. Swift Rings
Created and rebalanced `account.ring.gz`, `container.ring.gz`, and `object.ring.gz` with identical topology:
- Parameters: `part_power = 10` (1024 partitions), `replicas = 3`, `min_part_hours = 1`
- Devices: `vdb1` (Zone 1), `vdb2` (Zone 2), `vdb3` (Zone 3), `vdb4` (Zone 4) in Region 1, weight `100` each
- Rebalance Result: 3072 partitions assigned, `Balance = 0.00`, `Dispersion = 0.00` across all 3 rings

## 4. Verification Summary
Full redacted outputs are stored in `swift/evidence/person2-deployment-evidence.txt`.
- Services & Healthcheck: `memcached`, `rsync`, `swift-proxy`, `swift-account`, `swift-container`, and `swift-object` are all `active`; `curl http://127.0.0.1:8080/healthcheck` returns `OK`.
- Memory Usage: `790 MiB` used, `1.1 GiB` available out of `1.9 GiB`.
- Smoke Test (`test:tester`): Uploaded `smoke.txt` to container `smoke-test`, verified 3 `.data` replicas distributed across `/srv/node/vdb1`, `vdb2`, and `vdb3`, downloaded the file with matching MD5 (`ab11044a45184c41b22db716fcde3d7c`), and cleaned up the test container.

## 5. Issues Encountered & Fixes
1. `systemctl` warnings during `apt install`: Package post-install attempted to start Swift units before `/etc/swift/*.conf` and rings existed. Resolved once config files and rings were created and services restarted.
2. Wildcard permission error on `/etc/swift/*.conf`: Directory `/etc/swift` is restricted to `root:swift`, causing shell glob expansion under user `ubuntu` to fail before `sudo`. Fixed by running wildcard commands inside `sudo bash -c '...'`.
3. 2 GB RAM constraint: Reduced `workers = 1` on all servers and disabled unused background daemons, keeping over 1 GiB of available memory.
4. `Objects: 0` right after upload in `swift stat`: Expected eventual consistency behavior in Swift where account-level object counters update asynchronously.

## 6. Handover to Person 3 (Testing)
- API Endpoint: `http://127.0.0.1:8080`
- Auth URL (TempAuth): `http://127.0.0.1:8080/auth/v1.0`
- Test Accounts: `test:tester` (primary test user) and `admin:admin` (passwords delivered privately via DM)
- Capacity Note: Usable storage is ~6.5 GB (20 GB raw divided by 3 replicas); use small-to-medium test files.

SSH Tunnel Command (Tab 1):

    ssh -N -L 8080:127.0.0.1:8080 -i <YOUR_GRP25_KEY> -o "ProxyCommand=ssh -i <YOUR_GRP25_KEY> -W %h:%p ubuntu@172.31.4.154" ubuntu@192.168.1.180

Quick Verification Commands (Tab 2):

    curl -s http://127.0.0.1:8080/healthcheck
    swift -A http://127.0.0.1:8080/auth/v1.0 -U test:tester -K <PASSWORD> stat