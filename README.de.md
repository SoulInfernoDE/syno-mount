<h1 align="center">Syno Mount</h1>

<p align="center">
  <img src="assets/branding/icon.svg" alt="Syno-Mount-Icon: ein Ordner mit einem NAS darin, mit SSH verschlossen" width="128">
</p>

<p align="center">
  Deutsche Fassung. Englisches Original: <a href="README.md">README.md</a>
</p>

**Syno Mount** bindet die Freigaben eines **Synology-NAS** unter **Linux** (per **SSHFS**) und **Windows** (als Netzlaufwerke über **rclone** und **WinFsp**) ein, eingerichtet von einem geführten Assistenten. Die Ordner sind unterwegs verschlüsselt, behalten Unix-Rechte und Zeitstempel, funktionieren im LAN und über das Internet, werden bei der Anmeldung eingebunden und kommen nach Standby oder Netzwechsel zurück.

Gemacht für alle, denen SMB und WebDAV nicht reichen: Programme und Spiele, die auf Netzlaufwerken scheitern, weil Metadaten fehlen, und WebDAV, das bei großen Dateien aussteigt. Ein **Selbsttest** zeigt für jeden Ordner, was er kann, bevor du dich darauf verlässt.

> **Stand: 0.7.** Linux ist mit Virtual DSM 7.2.2 getestet, mit einem Administrator- und einem normalen Konto, ebenso der Adminbereich und das Einbinden über einen Reverse-Proxy auf Port 443 (nginx). **Windows:** Einbinden, Agent und Selbsttest sind auf einer Windows-11-VM getestet; das Fenster selbst, Autostart und Standby noch nicht. Downloads: [Releases](https://github.com/SoulInfernoDE/syno-mount/releases). Siehe [Roadmap](ROADMAP.de.md).
>
> Syno Mount ist ein unabhängiges Community-Projekt. Es ist nicht mit Synology Inc. verbunden und wird von Synology weder unterstützt noch empfohlen. „Synology“ und „DSM“ sind Marken der Synology Inc.

<p align="center">
  <img src="docs/images/overview.de.png" alt="Die Liste der Freigaben: drei Ordner eingebunden, zwei über das LAN, einer über das Internet, mit Latenz" width="760">
</p>

## Was es tut

- **Findet das NAS** im Netzwerk (Bonjour und die Suche von Synology Assistant) oder über die Adresse; ohne Port sucht es DSM auf 5001, dann auf 443 (hinter einem Reverse-Proxy).
- **Meldet sich einmal bei DSM an** (mit zweistufiger Bestätigung), prüft, ob **SFTP** und der **Benutzer-Home-Dienst** an sind, und schaltet sie nach Rückfrage ein. Konten, die DSM nicht nutzen dürfen, gehen nur über SFTP.
- **Vertraut dem NAS bewusst:** zeigt den SHA-256-Fingerabdruck seines SSH-Host-Keys und hält ihn in den eigenen `known_hosts` der App fest. Ein geänderter Schlüssel stoppt jeden Mount.
- **Erzeugt einen ed25519-Schlüssel** für diesen Computer und installiert ihn per SFTP auf dem NAS, mit den Rechten, die sshd verlangt. Es wird kein Passwort gespeichert, weder das von DSM noch das für SSH.
- **Bindet jeden Ordner ein**, auf Wunsch bei der Anmeldung, mit Keep-alives, der schnellsten Verschlüsselung für den Prozessor des NAS und parallelen Verbindungen. Unter **Linux** als Ordner über `sshfs`, mit einem eigenen systemd-User-Dienst pro Ordner, und eigene Dateien gehören dir (Besitzer-Zuordnung). Unter **Windows** als Netzlaufwerk oder Ordner über `rclone`.
- **Hält Ordner eingebunden:** Ein kleiner Agent bemerkt Standby und Netzwechsel, löst hängende Mounts, bindet neu ein und wechselt zwischen LAN- und Internet-Adresse.
- **Selbsttest und Geschwindigkeitstest** pro Ordner, eine Statusseite mit Weg, Latenz und ob der Name des NAS per verschlüsseltem DNS aufgelöst wird, der genaue `sshfs`- oder `rclone`-Befehl zum Nachlesen und **Rückgängig** für alles, auch für den Schlüssel auf dem NAS.
- **Konten auf dem NAS** (Adminbereich): welche DSM-Konten SFTP nutzen dürfen und welche Freigaben sie öffnen dürfen (kein Zugriff, nur lesen, lesen und schreiben), mit einer Prüfung „bereit für Syno Mount“ pro Konto. Eine Ansicht nach Konto setzt den Zugriff eines Kontos auf jede Freigabe und zeigt vorab, was es über SFTP sehen wird, Gruppenrechte eingeschlossen. „Schlüssel-Login vorbereiten“ behebt einen Home-Ordner, dessen Windows-ACLs SSH den Schlüssel nicht annehmen lassen. In DSM ändert sich nichts, bevor du die Liste der Änderungen bestätigst.

<p align="center">
  <img src="docs/images/admin.de.png" alt="Der Adminbereich: Konten mit ihrem SFTP-Recht und dem Zugriff auf die Freigabe Games, und ob jedes bereit für Syno Mount ist" width="760">
</p>

<p align="center">
  <img src="docs/images/selftest.de.png" alt="Selbsttest eines Ordners: Rechte, Besitzer, Zeiten, Umbenennen und harte Links funktionieren; symbolische Links und Sperren sind eingeschränkt; erweiterte Attribute funktionieren nicht" width="760">
</p>

## Was ein eingebundener Ordner kann und was nicht

Beide Wege reichen mehr durch als SMB oder WebDAV, bleiben aber Netzwerk-Dateisysteme. Der Selbsttest probiert jeden Punkt echt aus.

**Linux (SSHFS):**

| Funktioniert                                                                                                              | Eingeschränkt                                                                                                        | Funktioniert nicht           |
| ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| Unix-Rechte (in Ordnern ohne ACL, siehe unten), Besitzer, Zeiten, Umbenennen über Dateien, harte Links, Dateien über 4 GB | Symbolische Links (werden angelegt, aber DSMs SFTP-Server liest sie nicht zurück), Sperren (nur auf diesem Computer) | Erweiterte Attribute (xattr) |

**Windows (rclone):** Lesen, Schreiben, Zeiten und Umbenennen funktionieren; Sperren gelten nur auf diesem Computer. Windows kennt über SFTP keine Unix-Rechte und keine Besitzer-Zuordnung, Links werden nicht unterstützt.

Für Spiele, Steam-Bibliotheken und Wine-Präfixe, die eine echte Platte brauchen, ist ein **iSCSI**-Backend geplant, siehe [Roadmap](ROADMAP.de.md).

### Unix-Rechte unter DSM

DSM legt Freigaben mit **Windows-ACLs** an. In solchen Ordnern ignoriert DSM `chmod`: Jede Datei zeigt `777`. Ein Ordner **ohne ACL** behält über SSHFS echte Unix-Rechte. Ein Administrator kann die ACL eines Ordners auf dem NAS entfernen:

```sh
sudo synoacltool -del /volume1/<freigabe>/<ordner>
```

Danach gehört der Ordner seinem Besitzer mit den Rechten, die er hat; setze sie wie gewohnt mit `chmod`. Mach das nur für Ordner, die ein einziges Konto nutzt: Die Rechte-Einstellungen von DSM gelten für sie dann nicht mehr.

### Wenn das NAS den Schlüssel ablehnt

DSM legt Home-Ordner mit Windows-ACLs an. Erlaubt die ACL anderen das Schreiben (oft als `777` auf Home-Ordner, `.ssh` und `authorized_keys` zu sehen), ignoriert SSH den Schlüssel: Das Passwort wird angenommen und der Schlüssel installiert, aber die Anmeldung mit dem Schlüssel wird abgelehnt. Der Assistent erkennt das, zeigt die gefundenen Rechte und sagt, dass ein Administrator das Konto einmal vorbereiten muss.

Der Administrator macht das in Syno Mount: **Konten auf dem NAS › Nach Konto › Schlüssel-Login vorbereiten**. Syno Mount zeigt zuerst die genauen Befehle; nachdem der Administrator sie bestätigt und sein Passwort noch einmal eingegeben hat (DSM fragt es ab, bevor etwas als root läuft), führt es sie einmal als root über den Aufgabenplaner von DSM aus und löscht die Aufgabe danach. Die Befehle entfernen die ACLs von Home-Ordner, `.ssh` und `authorized_keys` und setzen 755, 700 und 600; Schlüssel in der Datei bleiben erhalten. Danach den Assistenten mit dem Konto noch einmal starten.

Ohne Syno Mount kann ein Administrator dasselbe von Hand auf dem NAS ausführen:

```sh
sudo synoacltool -del /var/services/homes/<konto>
sudo synoacltool -del /var/services/homes/<konto>/.ssh
sudo synoacltool -del /var/services/homes/<konto>/.ssh/authorized_keys
sudo chmod 755 /var/services/homes/<konto>
sudo chmod 700 /var/services/homes/<konto>/.ssh
sudo chmod 600 /var/services/homes/<konto>/.ssh/authorized_keys
```

## Windows

Unter Windows wird jeder Ordner ein **Netzlaufwerk** (ab `Z:` abwärts) oder ein Ordner. [rclone](https://rclone.org) spricht SFTP, [WinFsp](https://winfsp.dev) stellt das Laufwerk bereit; beides ist freie Software (siehe [Installation](#installation)).

Assistent, Schlüssel, festgehaltener Host-Key und Adminbereich funktionieren wie unter Linux. Ein kleiner Agent (`syno-mount.exe agent`, bei der Anmeldung über den `Run`-Schlüssel des Nutzers gestartet) startet pro Ordner ein rclone, startet es neu, wenn es endet oder hängt, und wechselt zwischen LAN- und Internet-Adresse.

Warum nicht SSHFS-Win: Die letzte Version stammt von 2021, rclone und WinFsp werden dagegen gepflegt.

## Installation

Die Downloads für beide Systeme liegen bei den [Releases](https://github.com/SoulInfernoDE/syno-mount/releases); prüfen mit `sha256sum -c SHA256SUMS.txt`.

### Linux

Installiere das Paket für dein System: `.deb` (Debian, Ubuntu, Linux Mint), `.rpm` (Fedora, openSUSE) oder `.AppImage`, jeweils für x86_64 und arm64. Syno Mount braucht `sshfs` (3.x, am besten 3.7 oder neuer) und FUSE 3 aus der Distribution. Die Pakete ziehen beides nach; für das AppImage installierst du es selbst:

```bash
sudo apt install sshfs
```

### Windows

Windows 10 oder 11 auf x64 (getestet unter Windows 11). Zuerst WinFsp und rclone installieren:

```powershell
winget install -e --id WinFsp.WinFsp
winget install -e --id Rclone.Rclone
```

Dann `syno-mount-<version>-windows-x64-setup.exe` ausführen (installiert für dein Konto, ohne Administratorrechte) oder die `.msi`. Die Installer sind noch nicht signiert, SmartScreen kann deshalb warnen: „Weitere Informationen“, dann „Trotzdem ausführen“. Die Seite **System** der App zeigt, ob rclone und WinFsp gefunden wurden.

## So funktioniert es

| Was                                            | Linux                                         | Windows                                              |
| ---------------------------------------------- | --------------------------------------------- | ---------------------------------------------------- |
| Schlüssel, `known_hosts`, Besitzer-Zuordnungen | `~/.local/share/syno-mount`                   | `%LOCALAPPDATA%\syno-mount`                          |
| Liste der Ordner und NAS                       | `~/.config/syno-mount`                        | `%APPDATA%\syno-mount`                               |
| Einbinden und Agent                            | `~/.config/systemd/user/syno-mount-*.service` | `syno-mount.exe agent` aus dem `Run`-Schlüssel       |
| Welche Adresse ein Ordner gerade nutzt         | `~/.local/state/syno-mount`                   | `%LOCALAPPDATA%\syno-mount` (mit rclone-Protokollen) |

Dein eigenes `~/.ssh` bleibt unberührt. Unter Linux startet jeder Dienst `syno-mount run-mount <id>`, das die LAN- oder Internet-Adresse wählt und dann `sshfs` startet; unter Windows macht der Agent dasselbe mit `rclone mount`. Die App zeigt den vollständigen Befehl. Mehr in [docs/architecture.de.md](docs/architecture.de.md).

**Über das Internet** braucht das NAS einen weitergeleiteten SSH-Port (besser nicht 22), ein VPN oder (Linux, neu) einen **Reverse-Proxy auf Port 443**: „Über HTTPS“ neben der Internet-Adresse anhaken, dann läuft SSH Ende-zu-Ende in TLS, mit dem festgehaltenen Host-Key wie bisher. Der Proxy braucht ein paar Zeilen Konfiguration: [docs/https-tunnel.de.md](docs/https-tunnel.de.md). QuickConnect leitet kein SSH weiter. Trage DDNS-Name und Port als Internet-Adresse eines Ordners ein.

## Bauen

Voraussetzungen: Rust 1.99+, Node.js 24+ und die [Systemabhängigkeiten von Tauri 2](https://tauri.app/start/prerequisites/); zum Ausführen `sshfs` unter Linux, WinFsp und rclone unter Windows. Windows-Pakete werden unter Windows gebaut (das macht die CI); Cross-Kompilieren von Linux aus funktioniert nicht.

```bash
npm ci
npm run app:dev
```

`npm run dev` und `http://localhost:5175/?mock` zeigen die Oberfläche im Browser mit Beispieldaten. Tests: `cargo test`, `npm run check`. Die ganze Kette gegen ein Test-NAS: [docs/test-environment.de.md](docs/test-environment.de.md).

## Lizenz

GPL-3.0-or-later. Der DSM-Client und die Netzwerksuche stammen aus [Syno Companion](https://github.com/SoulInfernoDE/synology-companion-app), wohin Syno Mount später umzieht.
