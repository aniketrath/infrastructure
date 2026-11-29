# stackcraft-infra

Declarative NixOS config for a homelab fleet, built as a personal
SRE/DevOps portfolio project. Disk layout, ephemeral root with explicit
persistence, secrets, workloads, and CI/CD — all as code, tested locally
and in CI before anything touches real hardware.

## What this actually is, and why

Every Kubernetes node is defined in this repo — operating system,
partitioning, secrets, networking, and K3s. The separate deployment repo
owns cluster workloads and Flux reconciliation. Configuration evaluation
and VM/Disko tests catch different classes of problems; the disposable
Disko image uses ext4 and does not validate a real host's ZFS layout.

The stack, and why each piece is here:
- **NixOS**, pinned to the `nixos-26.05` **stable** release (not
  `nixos-unstable`) — deliberately, after unstable broke this repo more
  than once mid-project (a QEMU option restructured under us, a
  disko/kernel-packaging incompatibility). Stable moves far less.
- **disko** — turns disk partitioning/ZFS layout into Nix config instead
  of a manual `fdisk`/`mkfs`/`zpool create` session.
- **impermanence** — the "erase your darlings" pattern: root rolls back
  to a blank ZFS snapshot every boot; only explicitly persisted paths
  survive. Forces system state to genuinely live in this repo.
- **agenix** — encrypted secrets committed straight into git, decrypted
  only by keys explicitly trusted per-host.
- **nixos-facter** — scans a real machine's hardware into a report,
  instead of hand-writing `hardware-configuration.nix`.
- **nixos-anywhere** — one command: partition, install, reboot into the
  real system, from a stock installer ISO, no custom image needed.
- **k3s** — the Kubernetes distribution running the deployment cluster.
  Four nodes are defined; `midguard-01` bootstraps the cluster and the
  other nodes join it. Nodes run workloads unless explicitly configured
  as control-plane-only.

## Recent updates
This branch adds a more robust install workflow and first-boot automation:
- `scripts/provision-host.sh` now supports an install step followed by a
  `--post-deploy` step that fetches the host's SSH `ed25519` key,
  rekeys `agenix` secrets, and applies the final remote `nixos-rebuild`
  switch.
- `hosts/<name>/facter.json` is generated during install so hardware
  can be committed and used in later host evaluations.
- `modules/core/first-boot.nix` collects the newly provisioned machine's real
  SSH host key, zpool/zfs status, and a `NEXT_STEPS.md` into the host's
  home directory on first boot.

## Repo layout

```
.
├── flake.nix                     # single source of truth
├── flake.lock                    # flake lock
├── Makefile
├── .gitlab-ci.yml
├── modules/                      # SYSTEM-level config (core, services, testing)
│   ├── core/
│   ├── services/
│   └── testing/
├── hosts/                        # per-host disk definitions and hardware reports
│   ├── midguard-01/
│   ├── midguard-02/
│   ├── midguard-03/
│   ├── midguard-04/
│   └── template/
├── secrets/                      # agenix/age-encrypted secrets and recipients
├── scripts/                      # operational helpers (provisioning, results)
│   └── provision-host.sh
├── tests/                        # test fixtures and disposable helpers
└── CHANGELOG.md
```

`modules/core/` vs `modules/services/`: `modules/core/` is system-level plumbing
(users, disks, secrets, the machine's own identity) — the same on every
host regardless of what it's actually for. `modules/services/` is what the
machine is FOR — actual workloads like k3s. This split keeps "is this
machine set up correctly" separate from "is this machine running the
right software," which matters more once there's more than one workload.

## `flake.nix`: the `hosts` attrset

Every real machine is one entry in a single `hosts = { ... }` attrset
near the top of `flake.nix`. From that one entry, `flake.nix`
automatically generates: the real `nixosConfigurations.<name>`, its
disposable `<name>-disko-test` twin, the buildable `<name>-disko-image`
package, and CI coverage for all of it — nothing hand-duplicated per
host. To add a machine: one entry in `hosts`, plus `hosts/<name>/disko.nix`
(copy `hosts/template/disko.nix` as a starting point).

A host's real config only gets `nixos-facter`'s hardware module wired in
once `hosts/<name>/facter.json` actually exists and is committed — before
that, the host evaluates fine without it (this is what lets a host entry
exist as a config today, with no real hardware yet, without breaking
anything).

## Local testing (Makefile)

Run evaluation checks without launching QEMU:
```bash
make check
```

Run the full interactive local suite when a graphical session and the
required QEMU image-builder support are available:
```bash
make test DEBUG=1
```

**1. Shared VM smoke test**
```bash
make vm
```
Builds `.#vm-test` and opens it in a graphical QEMU window. It requires a
local `DISPLAY` or `WAYLAND_DISPLAY`; it does not automatically verify SSH
readiness.

**2. Synthetic Disko image smoke test**
```bash
make disko HOST=<hostname>
```
Builds the host-named test image, which deliberately uses a single ext4
partition rather than the host's ZFS layout, then boots it under QEMU and
checks readiness over SSH. QEMU uses TCG for this boot, but the Disko image
builder may require `/dev/kvm`; shared runners without KVM cannot be relied
on to build it. This validates the test image path, not the real host's
ZFS, impermanence, or storage layout. Those still need separate validation.

## Secrets Management & Host Keys (`agenix`)

Managed via [agenix](https://github.com/ryantm/agenix) — encrypted at
rest in `secrets/*.age`, decrypted on each node using its persistent SSH
host identity and the repository's recipient rules.

### 1. Adding a host recipient

The provisioning flow fetches the newly installed node's SSH host public
key. Add that key to `secrets/secrets.nix` using the recipient format already
used by the repository, then rekey the secrets. Do not copy a host private
key from a laptop onto the node.

### 2. Creating and encrypting secrets
From the root directory, navigate to `secrets/` and use `agenix` along with `mkpasswd` or `openssl`:

```bash
cd secrets

# User password hash
nix run nixpkgs#mkpasswd -- -m sha-512
nix run github:ryantm/agenix -- -e usercreds_homelabadmin.age -i ~/.ssh/id_ed25519

# K3s token
openssl rand -hex 16
nix run github:ryantm/agenix -- -e clustercreds_k3s.age -i ~/.ssh/id_ed25519

# After adding a host recipient, rekey all secrets:
RULES=./secrets.nix nix run github:ryantm/agenix -- --rekey

cd ..
```

## Provisioning real hardware (Alternative via `nixos-anywhere`)

```bash
scripts/provision-host.sh <hostname> root@<live-installer-ip>
```
One-shot install via `nixos-anywhere`: generates the hardware report,
partitions via that host's `disko.nix`, installs the closure, and reboots
into it. See the comments at the top of the script for the manual
prerequisites (real disk path, a real `hostId`) that need filling in per
host before running it.

After the install completes, finish the setup automatically with:

```bash
./provision-host.sh --post-deploy <hostname> <target-ip>
```

Right after this finishes, and before you do anything else on that
machine: `modules/core/first-boot.nix`'s `first-boot-setup` service runs
automatically, once, on the first real boot — it collects the host's
SSH key, ZFS pool status, and disk info into
`~homelabadmin/first-boot-info.tar.gz`, and writes a `NEXT_STEPS.md`
right there with this specific host's real values already filled in
(the host-key and `agenix` steps to extend secrets trust, and
the `git` commands to commit its hardware report). SSH in and start
there — no need to reconstruct these steps from memory.

Note: the impermanence rollback service is self-bootstrapping — it
creates the `@blank` snapshot itself, automatically, on that same first
boot. There's no longer a manual "snapshot before the first reboot"
race to worry about.

### ZFS Impermanence & Rollback Setup

#### Enable Systemd Initrd [Already enabled for now, Optional as per use case]
If you are using the ZFS root rollback feature for impermanence, ensure that systemd is explicitly enabled inside the initrd. Without this flag, NixOS will use the legacy initrd setup and **silently ignore** any custom systemd services required to execute the rollback.

Add this configuration to your base system settings or impermanence module:

```nix
{
  boot.initrd.systemd.enable = true;
}
```
**A Quick Tip for Future Maintenance**
If you ever intentionally change or update things directly inside the root filesystem (though with impermanence, you generally won't need to, since most config is in Nix and state is in /persist), those changes will disappear on reboot. If you ever want to update your baseline @blank snapshot to include new foundational layout changes, you would manually destroy the old snapshot and take a new one:
``` bash
# Optional: Only if you want to update your baseline state
sudo zfs destroy zroot/root@blank
sudo zfs snapshot zroot/root@blank
```

## CI/CD

Two jobs in `.gitlab-ci.yml`, same stage, run in parallel:
- **`build-config`** runs `make check`, including flake evaluation and a
  check that each configured NixOS hostname matches its flake host key, then
  builds `.#vm-test`.
- **`disko-boot-test`** runs `make disko HOST=<name>` for each configured
  host. It checks the synthetic ext4 image, not the host's actual ZFS
  layout, and is `allow_failure` because its image builder may require
  `/dev/kvm`, which shared runners may not provide.


## Kubernetes storage-node preparation

This repository configures the NixOS hosts for the K3s cluster; the
deployment repository manages Kubernetes workloads. The K3s module enables
Open-iSCSI, loads the `iscsi_tcp` kernel module, and installs NFS client and
disk-inspection utilities. The impermanence configuration persists
`/var/lib`, which includes Longhorn's default `/var/lib/longhorn` data
directory. This path is on the persistent ZFS dataset, but it is not a
dedicated Longhorn disk and does not by itself provide disk-failure
protection or backups.

Before installing Longhorn, select a Longhorn release and verify its
Kubernetes/K3s compatibility, kernel and mount-propagation requirements,
and node-to-node firewall ports against that release's documentation.
Dedicated data-disk provisioning, firewall changes, StorageClasses, and
volume migration are intentionally not configured here.

## Branch and node upgrades

The NixOS automatic-upgrade configuration explicitly reads this repository's
`staging` ref and selects the configuration named for the node hostname.
Keep changes and validation on `staging`; choose a separate production
promotion process before changing the ref used by deployed nodes.
