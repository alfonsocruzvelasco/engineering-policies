---
doc_type: system
authority: supporting
owner: Alfonso Cruz
scope: Recorded machine state for fedora-45-fractal (not normative policy)
---

# Machine State — fedora-45-fractal

**Purpose:** Factual snapshot of the primary development workstation. For install conventions (e.g. AppImages), see `rules/development-environment-policy.md`.

**Last updated:** 2026-12-16

---

## Identity

| Field | Value |
| ----- | ----- |
| Static hostname | `fedora-45-fractal` |
| Pretty hostname | unset |
| OS | Fedora Linux 45 Workstation |
| Desktop | GNOME Shell `51.2` on Wayland |

---

## Hardware

| Component | Detail |
| --------- | ------ |
| Motherboard | ASUS ROG STRIX B650E-F |
| CPU | AMD Ryzen 9 7900X |
| RAM | 64 GB |
| Storage | 4 TB |
| GPU (display) | AMD Ryzen 9 7900X iGPU (primary) |
| GPU (compute) | NVIDIA RTX 4070 |

---

## Boot and kernel

| Setting | Value |
| ------- | ----- |
| Default kernel | `7.3.9-300.fc45.x86_64` (GRUB default) |
| Fallback kernel | `7.3.6-100.fc43.x86_64` (second GRUB entry) |
| Installed-kernel limit | `installonly_limit=2` |
| Rescue kernel | `dracut-config-rescue` removed; no rescue entry |
| AMD lockup timeout | `amdgpu.lockup_timeout=10000` |
| AMD GFXOFF mitigation | `amdgpu.ppfeaturemask=0xfff73fff` |
| GRUB cmdline | Both entries and `GRUB_CMDLINE_LINUX` carry `amdgpu.lockup_timeout=10000 amdgpu.ppfeaturemask=0xfff73fff` |

`amdgpu.ppfeaturemask=0xfff73fff` was added on 2026-11-13 to disable
GFXOFF after iGPU `gfx` ring timeouts caused GPU MODE2 resets and
`gnome-shell` `SIGABRT` session logouts.

Fedora was upgraded from 43 to 45 on 2026-12-16 with
`dnf system-upgrade --allowerasing`. The upgrade removed `gpgme2pp`
and `scrcpy`. A temporary root LVM snapshot was used as rollback
protection and deleted after the successful upgrade.

The fallback kernel's `kmod-nvidia` is `580` and does not match the
`620` userspace: display works on the iGPU; the RTX 4070 does not on
that entry. Remove the fallback kernel and its `kmod-nvidia` (installed
from `@commandline`, so `dnf` will not remove it automatically) after
the next `fc45` kernel is installed.

Display topology verified 2026-12-16: the AMD iGPU is the only DRM
display card (`card1`, vendor `0x1002`, `boot_vga=1`). No `amdgpu`
resets and no `gnome-shell` coredumps in the 7 days after the upgrade.

---

## NVIDIA

| Setting | Value |
| ------- | ----- |
| Driver version | `620.85.02` |
| Driver source | RPM Fusion `akmod` |
| Role | Compute (display on iGPU) |
| CUDA toolkit | `13.2` |
| CUDA host compiler | `gcc15` / `gcc15-c++` `15.3.1-1.fc45` for `nvcc` only; system compiler stays GCC 16. `NVCC_CCBIN=/usr/bin/g++-15` and `CUDAHOSTCXX=/usr/bin/g++-15` in `~/.bashrc` (terminals) and `~/.config/environment.d/cuda-host.conf` (graphical session). Remove both env vars and the `gcc15` packages once CUDA supports GCC 16. Verified: `nvcc -x cu -c /dev/null` succeeds. |

---

## Package and repo configuration

| Item | State |
| ---- | ----- |
| `/etc/dnf/dnf.conf` | No exclusions. `exclude=kernel` removed 2026-12-16: it only matched the empty `kernel` metapackage, so `kernel-core`/`kernel-modules` kept updating. |
| Dropbox repo | Disabled — `/etc/yum.repos.d/dropbox.repo`, `enabled=0` |
| CUDA repo | `cuda-fedora45-x86_64` — `/etc/yum.repos.d/cuda-fedora45.repo` |
| CUDA driver exclusion | `nvidia-driver* xorg-x11-drv-nvidia* nvidia-settings* nvidia-modprobe* nvidia-persistenced* akmod-nvidia*` |
| Repos removed | `windsurf.repo`, `sublime-text.repo` (apps not installed) |
| CUDA 12 leftovers removed | Leftover CUDA 12 packages from the Fedora 41 repo removed (`cuda-driver-devel-12-9`, `cuda-opencl-12-8`/`12-9`, `cuda-toolkit-12*-config-common`) |
| Snap | `refresh.retain=2` |
| Docker | Server `29.10.1`; NVIDIA runtime registered; 7 containers |

---

## Paths and symlinks

| Path | Notes |
| ---- | ----- |
| Ollama models | `/usr/local/lib/ollama` → `~/dev/models/ollama/lib` |
| Cursor | RPM `cursor` 3.34.23 (`.el8`) from the Cursor repo, `/usr/share/cursor`; no AppImage installed |

---

## Storage

VG `fedora` is backed by RAID1 device `md127`
(`nvme0n1p3` + `nvme1n1p3`).

| LV | Size / mount |
| -- | ------------ |
| `root` | `220G` |
| `data` | `625.30G` — `/mnt/devops` |
| `docker` | `500G` |
| `home` | `500G` |
| `swap` | `16G` |

Root was expanded from `120G` to `220G` on 2026-11-13 by shrinking
the `data` LV.

---

## Security and hardening

- `sshd` disabled on 2026-12-16; no accepted SSH logins had been
  observed since 2026-05-15. Re-enable if deliberately required with
  `sudo systemctl enable --now sshd`.
- SmokePing publishes only on `127.0.0.1:80`; previous wildcard
  exposure on `0.0.0.0:80` / `[::]:80` was removed.
- Weekly Lynis monitoring runs Sunday around 10:00 through
  `/usr/local/bin/lynis-watch.sh` and
  `/etc/systemd/system/lynis-watch.{service,timer}`.
- Lynis alerts only on new warnings or a hardening-index decrease.
  Fedora 45 baseline hardening index: `70`.
- `/etc/lynis/custom.prf` contains `skip-test=FINT-4316`; AIDE is
  deliberately not used.
- Fedora `security-lab` package group installed; OWASP ZAP installed
  through Flatpak.
- Antigravity repository currently uses Google's official
  `gpgcheck=0` configuration.
- Secure Boot disabled; fwupd UEFI dbx update `20260707`
  deliberately not applied while Secure Boot stays off.
- Journald capped at 1 GB via
  `/etc/systemd/journald.conf.d/size.conf` (`SystemMaxUse=1G`).

---

## Backups

- Backend: `restic` → `rclone:dropbox:fractal-bu`.
- Script: `~/admin/admin-scripts/backup-fractal.sh`.
- Schedule: weekly cron, Friday 17:00.
- Retention: `keep-last 8`.
- Since 2026-12-16, `restic forget` uses
  `--group-by paths,tags` so hostname changes do not split retention
  groups.
- Backup exit code `3` from unreadable root-only `/etc` files is
  tolerated so `forget --prune` still runs. Previously `set -e`
  aborted the script and pruning had not run since August 2026.
- Restore test passed on 2026-11-16.
- Last verified snapshot: `8201c864` (2026-12-11).

---

## Verified toolchain (2026-12-16)

Factual snapshot of the current workstation. This table does **not** add
install requirements; authoritative machine-setup rules live in
`rules/production-policy.md` and `rules/language-policies.md`.

| Item | Value |
| ---- | ----- |
| OS | Fedora Linux 45 Workstation, x86_64 |
| GPU | NVIDIA GeForce RTX 4070 |
| NVIDIA driver | `620.85.02` |
| Python version manager | pyenv |
| Active Python | 3.11.9 |
| Package / tool runner | uv `0.13.13` |
| Ruff | `0.14.10` (canonical formatter/linter) |
| mypy | `1.20.2` (canonical strict type checker) |
| pre-commit | `4.6.2` |
| Python stdlib verification | `ssl`, `sqlite3`, `ctypes`, `lzma`, `bz2`, `readline` load successfully |
| GitHub CLI | authenticated to GitHub over HTTPS |
| Docker | server `29.10.1` |
| CMake | `4.3.0` |
| GCC | `16.2.1` (system); CUDA host compiler `g++-15` via `gcc15` packages — see NVIDIA section |
| Rust | rustup stable, rustc `1.100.1` |
| jj (Jujutsu) | `0.48.0` via cargo (`~/.cargo/bin/jj`) |
| pip | pyenv 3.11.9: pip `24.0`; system Python 3.15: pip `26.1.2` (not for project work) |
| IDEs present | VS Code, Cursor, PyCharm, CLion, DataGrip |
