---
title: "Systemd"
weight: 3
---

Systemd spouští a hlídá služby, spravuje logy (journal) a plánované úlohy (timery). Na Archu je výchozí.

## Služby

| Co chceš udělat | Příkaz |
| :-- | :-- |
| Stav služby | `systemctl status nginx` |
| Spustit / zastavit | `sudo systemctl start nginx` / `sudo systemctl stop nginx` |
| Restartovat | `sudo systemctl restart nginx` |
| Znovu načíst konfiguraci (bez přerušení) | `sudo systemctl reload nginx` |
| Spouštět po startu | `sudo systemctl enable nginx` |
| Spouštět po startu a hned spustit | `sudo systemctl enable --now nginx` |
| Nespouštět po startu a zastavit | `sudo systemctl disable --now nginx` |
| Služby, které selhaly | `systemctl --failed` |
| Všechny běžící služby | `systemctl list-units --type=service --state=running` |

> [!NOTE]
> `reload` umí jen služby, které to podporují. Když nefunguje, použij `restart`.

## Logy (journalctl)

| Co chceš vidět | Příkaz |
| :-- | :-- |
| Log jedné služby | `journalctl -u nginx` |
| Sledovat živě | `journalctl -u nginx -f` |
| Jen od posledního startu | `journalctl -b` |
| Z předchozího startu | `journalctl -b -1` |
| Jen chyby a horší | `journalctl -p err -b` |
| Za poslední hodinu | `journalctl --since "1 hour ago"` |
| Hlášky jádra | `journalctl -k` |
| Kolik místa logy zabírají | `journalctl --disk-usage` |

Velikost logů omezíš v `/etc/systemd/journald.conf.d/velikost.conf`:

```ini {filename="/etc/systemd/journald.conf.d/velikost.conf"}
[Journal]
SystemMaxUse=500M
```

```bash
sudo systemctl restart systemd-journald
```

## Vlastní služba

Příklad: spouštění skriptu jako služby. Soubor `/etc/systemd/system/moje-aplikace.service`:

```ini {filename="/etc/systemd/system/moje-aplikace.service"}
[Unit]
Description=Moje aplikace
After=network-online.target
Wants=network-online.target

[Service]
User=aplikace
WorkingDirectory=/srv/aplikace
ExecStart=/srv/aplikace/start.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Po každé změně souboru:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now moje-aplikace
```

Úprava služby z balíčku bez změny původního souboru (vytvoří tzv. drop-in):

```bash
sudo systemctl edit nginx
```

## Plánované úlohy (timer)

Místo cronu. Dva soubory se stejným jménem:

```ini {filename="/etc/systemd/system/uklid.service"}
[Unit]
Description=Úklid dočasných souborů

[Service]
Type=oneshot
ExecStart=/usr/local/bin/uklid.sh
```

```ini {filename="/etc/systemd/system/uklid.timer"}
[Unit]
Description=Každý den ve 3:00

[Timer]
OnCalendar=*-*-* 03:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now uklid.timer
systemctl list-timers
```

`Persistent=true` spustí zmeškanou úlohu po zapnutí počítače.

Ověření zápisu času:

```bash
systemd-analyze calendar "*-*-* 03:00:00"
```

## Uživatelské služby

Služby pod tvým uživatelem (bez `sudo`) patří do `~/.config/systemd/user/` a ovládají se s `--user`:

```bash
systemctl --user enable --now syncthing
journalctl --user -u syncthing
```

## Související

- [Monitoring]({{< relref "monitoring" >}})
- [Řešení problémů]({{< relref "../navody/reseni-problemu" >}})
- [Zálohování serveru]({{< relref "zalohovani" >}}) – timer pro zálohy
