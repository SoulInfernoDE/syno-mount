<h1 align="center">Syno Mount</h1>

<p align="center">
  <img src="assets/branding/icon.svg" alt="Syno Mount icon: a shared folder holding a NAS, locked by SSH" width="128">
</p>

<p align="center">
  English original. German version: <a href="README.de.md">README.de.md</a>
</p>

**Syno Mount** mounts the shared folders of a **Synology NAS** on **Linux** (over **SSHFS**) and **Windows** (as network drives through **rclone** and **WinFsp**), set up by a guided assistant. Folders are encrypted on the way, keep Unix permissions and timestamps, work on the LAN and over the internet, mount at login and come back after suspend or a network change.

It is made for people who found SMB and WebDAV wanting: programs and games that fail on network drives because metadata is missing, WebDAV that drops large files. A **self-test** shows for every folder what it can do before you rely on it.

> **Status: 0.7.** Linux is tested against Virtual DSM 7.2.2 with an administrator and a regular account; the administrator area as well, and mounting through a reverse proxy on port 443 (nginx). **Windows:** mounting, the agent and the self-test are tested on a Windows 11 VM; the window itself, autostart and suspend not yet. Downloads: [releases](https://github.com/SoulInfernoDE/syno-mount/releases). See the [roadmap](ROADMAP.md).
>
> Syno Mount is an independent community project. It is not affiliated with, endorsed by or supported by Synology Inc. "Synology" and "DSM" are trademarks of Synology Inc.

<p align="center">
  <img src="docs/images/overview.en.png" alt="The list of shared folders: three folders mounted, two over the LAN, one over the internet, with latency" width="760">
</p>

## What it does

- **Finds the NAS** on the network (Bonjour and Synology Assistant's own search) or by address; without a port it tries DSM on 5001, then on 443 (behind a reverse proxy).
- **Signs in to DSM once** (with two-step verification) to check that **SFTP** and the **user home service** are on, and switches them on after asking. Accounts that may not use DSM go by SFTP alone.
- **Trusts the NAS deliberately:** shows the SHA-256 fingerprint of its SSH host key and pins it in the app's own `known_hosts`. A changed key stops every mount.
- **Creates an ed25519 key** for this computer and installs it on the NAS over SFTP, with the permissions sshd insists on. No password is stored, neither DSM's nor the SSH one.
- **Mounts each folder** at login if you like, with keep-alives, the fastest cipher for the NAS's processor and parallel connections. On **Linux** as a folder through `sshfs`, one systemd user service each, and your own files show as yours (owner mapping). On **Windows** as a network drive or folder through `rclone`.
- **Keeps folders mounted:** a small agent notices suspend and network changes, releases hanging mounts and mounts again, and switches between the LAN and the internet address.
- **Self-test and speed test** per folder, a status page with route, latency and whether the name of the NAS is looked up with encrypted DNS, the exact `sshfs` or `rclone` command to read, and **undo** of everything, including the key on the NAS.
- **Accounts on the NAS** (administrator area): which DSM accounts may use SFTP and which shared folders they may open (no access, read only, read and write), with a "ready for Syno Mount" check per account. A view by account sets one account's access to every folder and previews what it will see over SFTP, group permissions included. "Prepare key login" fixes a home folder whose Windows ACLs keep SSH from taking the key. Nothing changes in DSM before you confirm the list of changes.

<p align="center">
  <img src="docs/images/admin.en.png" alt="The administrator area: accounts with their SFTP privilege and access to the shared folder Games, and whether each is ready for Syno Mount" width="760">
</p>

<p align="center">
  <img src="docs/images/selftest.en.png" alt="Self-test of a folder: permissions, owner, times, renaming and hard links work; symbolic links and locks are limited; extended attributes do not work" width="760">
</p>

## What a mount can and cannot do

Both ways pass on more than SMB or WebDAV, but they are still network file systems. The self-test tries each point for real.

**Linux (SSHFS):**

| Works                                                                                                                  | Limited                                                                                                | Does not work               |
| ---------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | --------------------------- |
| Unix permissions (in folders without ACL, see below), owner, times, renaming over files, hard links, files beyond 4 GB | Symbolic links (created, but DSM's SFTP server does not read them back), locks (only on this computer) | Extended attributes (xattr) |

**Windows (rclone):** reading, writing, times and renaming work; locks hold only on this computer. Windows has no Unix permissions or owner mapping over SFTP, and links are not supported.

For games, Steam libraries and Wine prefixes that need a real disk, an **iSCSI** backend is planned; see the [roadmap](ROADMAP.md).

### Unix permissions on DSM

DSM creates shared folders with **Windows ACLs**. In such folders DSM ignores `chmod`: every file shows `777`. A folder **without ACL** keeps real Unix permissions over SSHFS. An administrator can remove the ACL of a folder on the NAS:

```sh
sudo synoacltool -del /volume1/<share>/<folder>
```

Afterwards the folder belongs to its owner with the mode it has; set it with `chmod` as usual. Do this only for folders that one account uses: DSM's permission settings no longer apply to them.

### When the NAS refuses the key

DSM creates home folders with Windows ACLs. When the ACL lets others write (often shown as `777` on the home, `.ssh` and `authorized_keys`), SSH ignores the key: the password is accepted and the key installed, but signing in with the key is refused. The assistant notices this, shows the permissions it found and says that an administrator has to prepare the account once.

The administrator does that in Syno Mount: **Accounts on the NAS › By account › Prepare key login**. Syno Mount shows the exact commands first; after the administrator confirms them and enters their password again (DSM asks for it before anything runs as root), it runs them once as root through DSM's Task Scheduler and deletes the task afterwards. The commands remove the ACLs from the home, `.ssh` and `authorized_keys` and set 755, 700 and 600; keys already in the file stay. Then run the assistant again with the account.

Without Syno Mount, an administrator can run the same by hand on the NAS:

```sh
sudo synoacltool -del /var/services/homes/<account>
sudo synoacltool -del /var/services/homes/<account>/.ssh
sudo synoacltool -del /var/services/homes/<account>/.ssh/authorized_keys
sudo chmod 755 /var/services/homes/<account>
sudo chmod 700 /var/services/homes/<account>/.ssh
sudo chmod 600 /var/services/homes/<account>/.ssh/authorized_keys
```

## Windows

On Windows each folder becomes a **network drive** (from `Z:` down) or a folder. [rclone](https://rclone.org) speaks SFTP and [WinFsp](https://winfsp.dev) provides the drive; both are free software (see [Install](#install)).

The assistant, the key, the pinned host key and the administrator area work as on Linux. A small agent (`syno-mount.exe agent`, started at sign-in through the user's `Run` key) starts one rclone per folder, restarts it when it ends or hangs, and moves between the LAN and the internet address.

Why not SSHFS-Win: its last release is from 2021, while rclone and WinFsp are maintained.

## Install

Downloads for both systems are on the [releases](https://github.com/SoulInfernoDE/syno-mount/releases) page; check them with `sha256sum -c SHA256SUMS.txt`.

### Linux

Install the package for your system: `.deb` (Debian, Ubuntu, Linux Mint), `.rpm` (Fedora, openSUSE) or `.AppImage`, each for x86_64 and arm64. Syno Mount needs `sshfs` (3.x, best 3.7 or newer) and FUSE 3 from the distribution. The packages pull them in; for the AppImage install them yourself:

```bash
sudo apt install sshfs
```

### Windows

Windows 10 or 11 on x64 (tested on Windows 11). First install WinFsp and rclone:

```powershell
winget install -e --id WinFsp.WinFsp
winget install -e --id Rclone.Rclone
```

Then run `syno-mount-<version>-windows-x64-setup.exe` (installs for your account, no administrator rights) or the `.msi`. The installers are not signed yet, so SmartScreen may warn: "More info", then "Run anyway". The **System** page of the app shows whether rclone and WinFsp were found.

## How it works

| What                            | Linux                                         | Windows                                        |
| ------------------------------- | --------------------------------------------- | ---------------------------------------------- |
| Keys, `known_hosts`, owner maps | `~/.local/share/syno-mount`                   | `%LOCALAPPDATA%\syno-mount`                    |
| List of folders and NAS         | `~/.config/syno-mount`                        | `%APPDATA%\syno-mount`                         |
| Mounting and the agent          | `~/.config/systemd/user/syno-mount-*.service` | `syno-mount.exe agent` from the `Run` key      |
| Which address a folder uses     | `~/.local/state/syno-mount`                   | `%LOCALAPPDATA%\syno-mount` (with rclone logs) |

Your own `~/.ssh` stays untouched. On Linux each service runs `syno-mount run-mount <id>`, which picks the LAN or internet address and then runs `sshfs`; on Windows the agent does the same with `rclone mount`. The app shows the full command. More in [docs/architecture.md](docs/architecture.md).

**Over the internet** the NAS needs a forwarded SSH port (better not 22), a VPN, or (Linux, new) a **reverse proxy on port 443**: tick "Through HTTPS" next to the internet address, and SSH runs inside TLS, end to end, with the pinned host key as before. The proxy needs a few lines of configuration: [docs/https-tunnel.md](docs/https-tunnel.md). QuickConnect does not carry SSH. Enter the DDNS name and port as the internet address of a folder.

## Build

Requirements: Rust 1.99+, Node.js 24+ and the [Tauri 2 system dependencies](https://tauri.app/start/prerequisites/); to run it, `sshfs` on Linux, WinFsp and rclone on Windows. Windows packages are built on Windows (the CI does it); cross-compiling from Linux does not work.

```bash
npm ci
npm run app:dev
```

`npm run dev` and `http://localhost:5175/?mock` show the interface in the browser with sample data. Tests: `cargo test`, `npm run check`. The whole chain against a test NAS: [docs/test-environment.md](docs/test-environment.md).

## Licence

GPL-3.0-or-later. The DSM client and the network search come from [Syno Companion](https://github.com/SoulInfernoDE/synology-companion-app), where Syno Mount will move later.
