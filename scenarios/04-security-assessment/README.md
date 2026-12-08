# Szenario 04 – Security Configuration Assessment (SCA)

**Zeitraum:** 19. November 2026
**Wazuh:** 4.14.9
**Status:** Durchgeführt mit einer dokumentierten technischen Ausnahme unter Ubuntu (`35509`)

## 1. Ziel

Bewertung der Sicherheitskonfiguration von Windows- und Ubuntu-Endpunkten mithilfe des Wazuh-Moduls „Security Configuration Assessment“ (SCA), Korrektur einer gezielten Auswahl von CIS-Kontrollen sowie Vergleich der Ergebnisse vor und nach der Behebung.

Die SCA-Ergebnisse sind Kontrollen zur Einhaltung einer Referenzrichtlinie. Sie stellen für sich genommen weder einen absoluten Maßstab für das Sicherheitsniveau noch einen Nachweis für eine Ausnutzung dar.

## 2. Umgebung und bewertete Richtlinien

| Element | Ubuntu | Windows |
|---|---|---|
| Agent | `ubuntu-linux-arm64` (ID `002`) | `windows11-arm64` (ID `001`) |
| IP-Adresse | `192.168.64.4` | `192.168.64.5` |
| System | Ubuntu 24.04 LTS ARM64 | Windows 11 Pro ARM64 |
| SCA-Richtlinie | CIS Ubuntu 24.04 LTS Benchmark v1.0.0 | CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0 |
| Letzter Referenzscan | 19.11.2026 15:48:32 | 19.11.2026 15:02:26 |

**Einschränkung beim Vergleich:** Die beiden Endpunkte verwenden unterschiedliche Benchmarks. Zudem ist der installierte Windows-Benchmark auf die Enterprise-Edition ausgerichtet, während der Endpunkt im Labor Windows 11 Pro nutzt. Die Prozentangaben sind daher nützlich, um die Entwicklung jedes Endpunkts im Vergleich zu seiner eigenen Baseline zu verfolgen, ermöglichen jedoch keinen direkten Vergleich zwischen Windows und Ubuntu.

## 3. Ergebnisse vorher und nachher

Die „Passed“-Prozentsätze werden auf der Grundlage der relevanten Prüfungen (`Passed + Failed`) berechnet, wobei `Not applicable` nicht berücksichtigt wird.

### Ubuntu 24.04 LTS

| Indikator | Vorher | Nachher | Veränderung |
|---|---:|---:|---:|
| Bestanden | 108 | 110 | +2 |
| Nicht bestanden | 137 | 135 | -2 |
| Nicht zutreffend | 34 | 34 | 0 |
| Anwendbare Prüfungen | 245 | 245 | 0 |
| Bestehensquote | 44,1 % | 44,9 % | +0,8 Prozentpunkte |

### Windows 11 Pro

| Indikator | Vorher | Nachher | Veränderung |
|---|---:|---:|---:|
| Bestanden | 114 | 120 | +6 |
| Nicht bestanden | 358 | 352 | -6 |
| Nicht zutreffend | 10 | 10 | 0 |
| Anwendbare Prüfungen | 472 | 472 | 0 |
| „Bestanden“-Quote | 24,2 % | 25,4 % | +1,3 Prozentpunkte |

**Ergebnis der Messung:** Acht zusätzliche Prüfungen sind in den erfassten Ergebnissen von „Nicht bestanden“ auf „Bestanden“ gewechselt: sechs unter Windows und zwei unter Ubuntu. Die Gesamtzahlen für „Nicht anwendbar“ blieben unverändert.

## 4. Korrekturmaßnahmen unter Windows

Der Windows-Endpunkt ist ein eigenständiger Rechner (nicht in einer Domäne oder Arbeitsgruppe `WORKGROUP` eingebunden). Die Einstellungen wurden lokal angepasst.

### Passwortrichtlinie

Verwendeter Befehl:

```powershell
net accounts /uniquepw:24 /minpwage:1 /minpwlen:14
```

Mit `net accounts` überprüfte Ergebnisse:

| Einstellung | Wert nach Korrektur |
|---|---:|
| Passwortverlauf | 24 |
| Mindestgültigkeitsdauer des Passworts | 1 Tag |
| Mindestlänge | 14 Zeichen |

### Richtlinie zur Kontosperrung

Verwendeter Befehl:

```powershell
net accounts /lockoutthreshold:5 /lockoutduration:15 /lockoutwindow:10
```

Mit `net accounts` überprüfte Ergebnisse:

| Einstellung | Wert nach Korrektur |
|---|---:|
| Sperrschwelle | 5 Versuche |
| Sperrdauer | 15 Minuten |
| Beobachtungsfenster | 10 Minuten |

Die Einstellung **„Relax minimum password length limits“** wurde ebenfalls in `secpol.msc` unter `Account Policies > Password Policy` aktiviert.

### Bestätigte Windows-Prüfungen

| Prüf-ID | Prüfung | Ergebnis nach Behebung |
|---|---|---|
| `26000` | Passwortverlauf erzwingen – 24 Passwörter oder mehr | Bestanden |
| `26002` | Mindestgültigkeitsdauer des Passworts – 1 Tag oder mehr | Bestanden |
| `26003` | Mindestlänge des Passworts – 14 Zeichen oder mehr | Bestanden |
| `26004` | Lockerung der Mindestlänge für Passwörter | Bestanden |
| `26005` | Dauer der Kontosperrung – 15 Minuten oder mehr | Bestanden |
| `26006` | Schwellenwert für Kontosperrung – 5 oder weniger Versuche, jedoch nicht 0 | Bestanden |

**Betriebshinweis:** Die Schwelle von fünf Versuchen kann zu versehentlichen Sperrungen führen oder missbraucht werden, um einen lokalen Denial-of-Service-Angriff auszulösen. Die Dauer und das Zeitfenster wurden auf 15 bzw. 10 Minuten festgelegt. Diese Einstellungen sollten an die Nutzungsanforderungen des Rechners angepasst werden.

## 5. Ubuntu-Behebungsmaßnahmen

### Checks `35510` und `35511` – Separate Einbindung und Option `nodev` für `/tmp`

Ausgangssituation: `/tmp` befand sich auf dem ext4-Root-Dateisystem und war kein eigenständiger Einhängepunkt. Da der verfügbare Speicher und der Swap-Speicher zum Zeitpunkt der Diagnose fast vollständig belegt waren, kam `tmpfs` nicht in Frage.

Die LVM-Volumengruppe `ubuntu-vg` verfügte über 30,47 GiB freien Speicherplatz. Daher wurde ein dediziertes logisches Volume mit 2 GiB auf Festplattenspeicher angelegt.

Wichtigste Befehle:

```bash
sudo lvcreate -L 2G -n tmp-lv ubuntu-vg
sudo mkfs.ext4 -L tmp /dev/ubuntu-vg/tmp-lv
```

UUID des Volumes:

```text
4f9225d6-6ecc-4af0-af17-9a9bf33e9075
```

Eintrag in `/etc/fstab` hinzugefügt:

```fstab
UUID=4f9225d6-6ecc-4af0-af17-9a9bf33e9075 /tmp ext4 defaults,nodev,relatime 0 2
```

Nach dem Neustart haben die Überprüfungen Folgendes bestätigt:

- Quelle: `/dev/mapper/ubuntu--vg-tmp--lv`;
- Einhängepunkt: `/tmp`;
- Dateisystem: `ext4`;
- Einhängoption: `nodev`;
- Berechtigungen: `1777`, Eigentümer `root:root`;
- Wazuh-Agent: `aktiv`.

SCA-Ergebnis:

| Check-ID | Prüfung | Ergebnis nach Behebung |
|---|---|---|
| `35510` | Sicherstellen, dass `/tmp` eine separate Partition ist | Bestanden |
| `35511` | Sicherstellen, dass die Option `nodev` für die `/tmp`-Partition gesetzt ist | Bestanden |

### Check `35509` – Nicht verwendete Dateisystemmodule

Die Diagnose bezog sich auf die Module `afs`, `ceph`, `cifs`, `exfat`, `ext`, `fat`, `fscache`, `fuse`, `gfs2`, `nfs_common`, `nfsd` und `smbfs_common`.

Festgestellte Ergebnisse:

- Keines der untersuchten Module war zum Zeitpunkt der Diagnose geladen.
- `fat` und `fuse` wurden als in den Kernel integriert (`builtin`) angezeigt.
- `ext`, `fscache`, `nfs_common` und `smbfs_common` waren unter diesen Modulnamen im verwendeten Kernel nicht verfügbar.
- `afs`, `ceph`, `cifs`, `exfat`, `gfs2` und `nfsd` standen zum Laden über `modprobe` zur Verfügung, waren jedoch nicht geladen.
- Zum Zeitpunkt der Überprüfung war kein Dateisystem der gesuchten Typen (`afs`, `ceph`, `cifs`, `exfat`, `gfs2`, `nfs`, `nfs4`) eingehängt.

Die Prüfung `35509` blieb im Status **Failed**. In diesem Szenario wurde kein Modul deaktiviert oder auf die Blacklist gesetzt: Die Behebung kann Auswirkungen auf die Speichernutzung oder die Dateifreigabe haben und erfordert eine Überprüfung Modul für Modul. Die Tatsache, dass ein Modul derzeit nicht geladen ist, beweist allein noch nicht, dass es ohne Folgen deaktiviert werden kann.

Dieser Punkt wird als **verbleibende Abweichung / aufgeschobene Behebung** erfasst und nicht als bestandene Prüfung oder als nachgewiesenes Fehlalarm.

## 6. Zusammenfassung der behobenen Prüfungen

| Endpunkt | Prüf-ID | Endergebnis |
|---|---|---|
| Windows | `26000` | Bestanden |
| Windows | `26002` | Bestanden |
| Windows | `26003` | Bestanden |
| Windows | `26004` | Bestanden |
| Windows | `26005` | Bestanden |
| Windows | `26006` | Bestanden |
| Ubuntu | `35510` | Bestanden |
| Ubuntu | `35511` | Bestanden |
| Ubuntu | `35509` | Nicht bestanden – Behebung zurückgestellt |

## 7. Einschränkungen und Vorsichtsmaßnahmen

- Die Ergebnisse beschreiben die Einhaltung der ausgewählten SCA-Richtlinien, stellen jedoch weder eine CIS-Zertifizierung noch eine absolute Risikobewertung dar.
- Der Windows Enterprise-Benchmark wird auf einen Windows Pro-Endpunkt angewendet; die Anwendbarkeit bestimmter Kontrollen muss im Einzelfall geprüft werden.
- Die Korrekturmaßnahmen in diesem Szenario beschränken sich auf die oben genannten Kontrollen; die übrigen Kontrollen mit dem Status „Failed“ wurden nicht behoben.
- Die Kontrolle `35509` bleibt offen. Eine Entscheidung über die Aufnahme in die Blacklist erfordert eine Bewertung der aktuellen und zukünftigen Nutzung der betroffenen Module sowie einen erneuten Test.
- Die Einbindung `/tmp` basiert nun auf einem logischen Volume mit 2 GiB. Ihre Kapazität muss entsprechend den auf der VM ausgeführten Anwendungen überwacht werden.
- Die Windows-Sperrrichtlinie kann nach fünf aufeinanderfolgenden Fehlversuchen innerhalb des festgelegten Zeitfensters zur Sperrung von Konten führen.

## 8. Fazit

Das Szenario 04 – Security Configuration Assessment ermöglichte eine erste Bewertung und gezielte Korrekturmaßnahmen an beiden Endpunkten.

Die Endergebnisse zeigen acht zusätzliche Kontrollen im Status `Passed`: sechs unter Windows und zwei unter Ubuntu. Die beiden Ubuntu-Kontrollen bezüglich `/tmp` sind konform, nachdem ein separates logisches Volume erstellt und `nodev` aktiviert wurde.

Die Ubuntu-Prüfung `35509` bleibt im Status „Failed“ und wurde unverändert belassen, um eine nicht bewertete Deaktivierung von Kernelmodulen zu vermeiden.

**Fazit:** Das Szenario ist für den festgelegten Korrekturumfang abgeschlossen, mit einer ausdrücklich dokumentierten technischen Ausnahme. Die endgültigen SCA-Zahlen lauten:

- **Ubuntu:** 110 bestanden, 135 nicht bestanden, 34 nicht zutreffend.
- **Windows:** 120 bestanden, 352 nicht bestanden, 10 nicht zutreffend.
