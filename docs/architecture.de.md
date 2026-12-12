# Architektur

> Deutsche Fassung. Englisches Original: [architecture.md](architecture.md)

```
┌──────────────────────────── Linux-Desktop ─────────────────────────────┐
│  Oberfläche: Svelte 5 im System-WebView (Tauri 2), Fluent-Übersetzung  │
│        │ Tauri-Befehle                                                 │
│  syno-mount-app   Befehle; außerdem `run-mount <id>` und `agent`       │
│   ├─ syno-discovery   Suche über Bonjour und Synology Assistant        │
│   ├─ syno-dsm         DSM-Web-API: Anmeldung, SFTP, Home, Freigaben    │
│   ├─ syno-ssh         ed25519-Schlüssel, known_hosts, Installation     │
│   └─ syno-mount       sshfs-Befehl, systemd-Units, Status, Selbsttest  │
│                                                                        │
│  systemd --user:  syno-mount-<id>.service → syno-mount run-mount <id>  │
│                   syno-mount-agent.service → syno-mount agent          │
└──────────────┬───────────────────────────────────┬─────────────────────┘
      HTTPS (5001), nur beim Einrichten      SFTP über SSH (22 oder weitergeleitet)
┌──────────────┴───────────────────────────────────┴─────────────────────┐
│  Synology-NAS, DSM 7.2+                                                │
└────────────────────────────────────────────────────────────────────────┘
```

Alle Crates außer `syno-mount-app` enthalten keinen Oberflächen-Code, damit Syno Companion sie übernehmen kann. `syno-dsm` und `syno-discovery` sind Kopien von `companion-dsm` und `companion-discovery` aus Companion; `syno-dsm` ergänzt die Aufrufe in `files.rs`.

## Einrichtung

1. **DSM-Anmeldung** (optional): `SYNO.API.Auth`, mit zweistufiger Bestätigung und Zertifikats-Pinning wie in Companion. Sie liest `SYNO.Core.FileServ.FTP.SFTP` und `SYNO.Core.User.Home` und schaltet beides nach Rückfrage ein (nur Administratoren dürfen das). Der Home-Dienst braucht ein Volume (`location`), sonst antwortet DSM mit 3103. Konten, die DSM abweist (Fehler 402), machen ohne DSM weiter.
2. **Host-Key**: mit russh gelesen, als SHA-256-Fingerabdruck gezeigt und unter dem Alias `syno-mount.<host>_<port>` in `~/.local/share/syno-mount/known_hosts` festgehalten. ssh nutzt ihn über `HostKeyAlias`, sodass LAN- und Internet-Adresse einen Eintrag teilen.
3. **Schlüssel**: ed25519, aus `/dev/urandom` erzeugt, mit Rechten 600 gespeichert; Kommentar `syno-mount:<konto>@<computer>`. Er wird mit dem Passwort per SFTP an `authorized_keys` angehängt; danach meldet sich die App mit dem Schlüssel an, um zu prüfen, dass sshd ihn annimmt. Lehnt sshd ihn ab, liest die noch offene Passwort-Sitzung die Rechte von Home-Ordner, `.ssh` und `authorized_keys`: Dürfen Gruppe oder andere eines davon schreiben (Windows-ACLs zeigen sich als `777`), ist OpenSSHs `StrictModes` der Grund, und der Fehler `key-refused-acl-home` schickt den Nutzer zu einem Administrator; sonst heißt er `key-refused`. In beiden Fällen hat das Passwort gestimmt, die Meldung gibt ihm also nicht mehr die Schuld.
4. **Ordner**: DSM 7 sperrt jedes SFTP-Konto in eine Chroot-Umgebung, deren `/` die Freigaben enthält, die das Konto öffnen darf (auch Administratoren), und der Home-Ordner ist `/home`. Angeboten wird, was SFTP zeigt; die Liste von DSM fügt nichts hinzu, was SFTP nicht öffnen kann.

Das Passwort liegt nur im Speicher, solange der Assistent offen ist.

## Einbinden

Eine Adresse zählt nur, wenn dort SSH antwortet: Die ersten Bytes müssen das SSH-Banner sein, damit ein anderes Gerät mit derselben privaten Adresse in einem fremden Netz nicht zählt (LAN 1,5 s, Internet 5 s pro Schritt; hinter einem Proxy TLS und das Banner dahinter). Jede Adresse eines Namens wird versucht, IPv6 und IPv4. Antwortet keine, sagt das Journal für jede, warum, zum Beispiel `LAN 192.168.1.20:22: timed out; internet nas.example.org:2222: connection refused`, oder dass keine Internet-Adresse eingetragen ist.

`run-mount <id>` lädt den Ordner aus `mounts.json`, probiert bis zu 30 s lang die LAN-Adresse und dann die Internet-Adresse, notiert die Wahl in `~/.local/state/syno-mount/<id>.json` und ersetzt sich durch `sshfs -f`. Optionen:

- ssh: `IdentityFile`, `IdentitiesOnly`, `UserKnownHostsFile`, `HostKeyAlias`, `HostKeyAlgorithms`, `StrictHostKeyChecking=yes`, `BatchMode=yes`, `ServerAliveInterval=15`, `ServerAliveCountMax=3`, `Ciphers` (AES-GCM zuerst bei Intel/AMD, ChaCha20 zuerst bei ARM; Kommas für FUSE maskiert), Kompression nur über das Internet.
- sshfs: `reconnect`, `max_conns` (ab sshfs 3.7), `auto_unmount`, `fsname=syno-mount:<id>`, Cache für Ordnerlisten und `idmap=file` mit `uidfile`/`gidfile`, die die Nummern des Kontos auf dem NAS dem lokalen Nutzer und seiner Gruppe zuordnen.

Der Dienst hat `Restart=on-failure`, systemd versucht es also alle 10 Sekunden erneut, solange das NAS weg ist.

Eine Internet-Adresse kann **hinter einem Reverse-Proxy** liegen (`tunnel` in `mounts.json`). Dann heißt „erreichbar“: TLS zum Proxy und das SSH-Banner des NAS dahinter, und sshfs bekommt `ProxyCommand='<programm>' tunnel <id>`: `syno-mount tunnel` öffnet TLS mit dem ALPN-Protokoll `syno-mount-ssh` (rustls, aws-lc-rs) und verbindet es mit Standardein- und -ausgabe von ssh. Alles andere, auch der festgehaltene Host-Key, bleibt, wie es ist. Siehe [https-tunnel.de.md](https-tunnel.de.md).

## Agent

Alle 5 Sekunden vergleicht der Agent die Zeit seit dem Start (`/proc/uptime`, zählt Standby mit) mit einer monotonen Uhr, die das nicht tut, und `/proc/net/route` mit dem letzten Stand. Nach Standby oder geänderten Routen, und ohnehin alle 30 Sekunden, prüft er jeden laufenden Ordner: Ein Mount, der nicht binnen 4 Sekunden antwortet, wird gelöst (`fusermount3 -uz`) und sein Dienst neu gestartet; ein Ordner auf der Internet-Adresse wechselt zurück, sobald das LAN wieder antwortet, und umgekehrt.

## Selbsttest

In einem temporären Ordner im Mount: 1 MiB schreiben und lesen, `chmod 640`, Besitzer, `mtime`, über eine Datei umbenennen, Symlink anlegen und zurücklesen, harter Link, `user.*`-xattr, `flock` und eine dünn belegte 5-GiB-Datei. Sperren gelten immer als eingeschränkt, weil SFTP sie nicht weitergibt.

## Adminbereich

Eine eigene DSM-Anmeldung, die ein Administrator sein muss. Sie liest `SYNO.Core.User` (Konten), `SYNO.Core.Group.Member` (Mitglieder von „administrators“), `SYNO.Core.AppPriv.Rule` für die Anwendung `SYNO.SFTP` (die Regel für alle und Regeln pro Konto), `SYNO.Core.Share` und pro Freigabe `SYNO.Core.Share.Permission`. Die Ansicht nach Konto liest `SYNO.Core.Share.Permission` `list_by_user`: pro Freigabe das eigene Recht des Kontos und in `inherit`, was seine Gruppen und die ACL der Freigabe ihm geben (`rw`, `ro`, `na` für kein Zugriff, `-` für nichts). Die Vorschau wendet DSMs Regel an (kein Zugriff gewinnt, sonst das weitere Recht), auf die noch nicht gesendeten Änderungen, und ergänzt `/home`, wenn der Home-Dienst an ist; bei verweigertem SFTP zeigt sie nichts. Änderungen werden in der Oberfläche gesammelt und erst gesendet, wenn der Nutzer die Liste bestätigt hat: Eine SFTP-Regel pro Konto wird gesetzt (`set`) oder entfernt (`delete`, zurück zur Regel für alle), und die eigenen Rechte der Konten auf eine Freigabe werden in einem `set`-Aufruf geschrieben. „Angepasste“ Rechte aus DSMs ACL-Editor werden gezeigt, aber nicht geändert.

„Schlüssel-Login vorbereiten“ führt ein kurzes Skript als root aus, denn nur root kann die ACLs eines Home-Ordners entfernen. Die Web-API erreicht root nur über den Aufgabenplaner, mit den Aufrufen, die DSMs eigene Systemsteuerung macht (DSM 7.4.1): `SYNO.Core.User.PasswordConfirm` `auth` mit dem Passwort des Administrators liefert ein kurzlebiges `SynoConfirmPWToken`; `SYNO.Core.TaskScheduler.Root` `create` (Version 4) legt damit eine deaktivierte benutzerdefinierte Skript-Aufgabe mit Besitzer root an (DSMs Aufgabendienst bricht ab, wenn ein Feld des Zeitplans fehlt, deshalb werden alle gesendet); `SYNO.Core.TaskScheduler` `run` startet sie; `get_history_status_list` liefert ihren Exit-Code, sobald `exit_type` nicht mehr `running` ist; `delete` entfernt die Aufgabe, auch wenn das Ausführen fehlschlug. Die Ausgabe des Skripts wird nicht gelesen, weil DSM sie nur mit einer globalen Einstellung aufhebt, die Syno Mount nicht ändert; stattdessen hat jeder Schritt einen eigenen Exit-Code, und der letzte prüft die Rechte. Das Skript wird dem Administrator gezeigt, bevor es läuft.

Das Konto besitzt seinen Home-Ordner und könnte dort Links ablegen, denen root folgen würde (`.ssh -> /etc`, `authorized_keys -> /etc/shadow`). Deshalb übernimmt das Skript zuerst den Home-Ordner (Besitzer root, 755, keine ACL) und dann `.ssh` (Besitzer root, 700); ab dann kann das Konto darin nichts mehr hinzufügen oder austauschen. Es lehnt `.ssh` oder `authorized_keys` ab, wenn sie Links sind, kein einfacher Ordner bzw. keine einfache Datei, oder eine Datei mit mehr als einem harten Link (Exit 15), nutzt `chown -h` und gibt beide Ordner am Ende dem Konto zurück, auch wenn ein Schritt scheitert (ein `trap`). Der Kontoname kommt einmal quotiert als Variable in das Skript. Lässt sich die Aufgabe nicht löschen, sagt der Fehler das und nennt sie, vor jedem anderen Grund. Getestet auf Virtual DSM mit `.ssh` als Link auf einen root-Ordner, `authorized_keys` als Link auf eine root-Datei und als harter Link auf die Schlüsseldatei eines anderen Kontos: jeweils abgelehnt, die Ziele unverändert.

Die Anmeldung nutzt den Sitzungsnamen `FileStation`: DSM weist Konten außerhalb der Administratoren bei unbekannten Sitzungsnamen mit Fehler 402 ab, `FileStation` dagegen ist für jedes Konto offen und erlaubt trotzdem die Admin-APIs.

## Verschlüsseltes DNS

Der Status eines eingebundenen Ordners sagt, wie der Name der genutzten Adresse aufgelöst wird (`dns.rs`, eine Minute zwischengespeichert): keine Abfrage bei einer IP-Adresse oder einem Namen aus der hosts-Datei; Multicast-DNS bei `.local`; unter Linux mit systemd-resolved der DNS-over-TLS-Modus der Verbindung, die geantwortet hat (`resolvectl query`, `resolvectl dnsovertls`: `yes` verschlüsselt, `opportunistic` vielleicht nicht); ein anderer Resolver auf `127.0.0.1` lässt sich nicht beurteilen; alles andere ist normales DNS. Unter Windows liest PowerShell die DNS-Server der Schnittstelle mit der Standardroute und ob für jeden DNS-over-HTTPS eingerichtet ist (`Get-DnsClientDohServerAddress`, `DohFlags` pro Schnittstelle, `EnableAutoDoh`). Beurteilt wird nur der Weg zum Resolver; der Resolver selbst sieht den Namen weiterhin.

## Windows

Windows bindet mit [rclone](https://rclone.org) über [WinFsp](https://winfsp.dev) ein statt mit sshfs. SSHFS-Win wurde geprüft und verworfen: Die letzte Version stammt von 2021. Der Rest ist gemeinsam: Assistent, Schlüssel, festgehaltener Host-Key, Adminbereich, Selbsttest.

- **Befehl:** `rclone mount :sftp,host=…,port=…,user=…,key_file=…,known_hosts_file=…,ciphers=…,shell_type=none,disable_hashcheck=true,set_modtime=true:/<freigabe> Z: --network-mode --vfs-cache-mode writes …`. Es wird keine rclone-Konfigurationsdatei geschrieben. rclone prüft Host-Keys nach Adresse, deshalb steht der festgehaltene Schlüssel zusätzlich unter `host` und `[host]:port` für LAN- und Internet-Adresse.
- **Agent:** `syno-mount.exe agent` hält eine Sperrdatei, es läuft also einer pro Nutzer. Alle 2 Sekunden startet er für jeden Ordner, der eingebunden sein soll (eine `<id>.want`-Datei von der App oder „bei der Anmeldung einbinden“), ein rclone, startet eines neu, das beendet ist (nach 5 Sekunden) oder hängt (alle 30 Sekunden geprüft), wechselt zurück ins LAN, sobald es wieder antwortet, und beendet rclone für gestoppte oder entfernte Ordner. Die Meldungen von rclone landen in `<id>.log`; die App zeigt die letzten Zeilen, wenn ein Ordner scheitert.
- **Autostart:** Solange ein Ordner bei der Anmeldung eingebunden werden soll, startet der Wert „Syno Mount“ in `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` den Agenten.
- **Selbsttest:** ohne Rechte, Besitzer, Links, xattr und die 5-GiB-Datei (rclone würde sie komplett hochladen).
