---
title: "Zálohování serveru"
weight: 7
---

Automatické šifrované zálohy serveru pomocí **restic** a systemd timeru. Restic umí zálohovat na disk, přes SFTP na jiný server i do S3.

## Co zálohovat

| Co | Kde typicky |
| :-- | :-- |
| Konfigurace | `/etc` |
| Data webů | `/srv` |
| Docker aplikace | `/srv/docker` (compose soubory a svazky) |
| Databáze | **výpis** (dump), ne soubory běžící databáze |
| Seznam balíčků | `pacman -Qqe` |

## Instalace a repozitář

```bash
sudo pacman -S restic
```

Heslo k repozitáři ulož do souboru, který čte jen root:

```bash
sudo install -m 600 /dev/null /root/.restic-heslo
sudo nano /root/.restic-heslo
```

> [!IMPORTANT]
> Heslo si ulož i jinam (správce hesel). Bez něj zálohy neobnovíš.

Repozitář přes SFTP na jiném serveru (root musí mít SSH klíč pro `zaloha@zalozni-server`):

```bash
sudo restic -r sftp:zaloha@zalozni-server:/zalohy/muj-server \
  --password-file /root/.restic-heslo init
```

Nebo na připojený disk:

```bash
sudo restic -r /mnt/zaloha/restic --password-file /root/.restic-heslo init
```

## Skript pro zálohu

```bash {filename="/usr/local/bin/zaloha.sh"}
#!/bin/bash
set -euo pipefail

export RESTIC_REPOSITORY="sftp:zaloha@zalozni-server:/zalohy/muj-server"
export RESTIC_PASSWORD_FILE="/root/.restic-heslo"

# seznam balíčků
pacman -Qqe > /root/balicky.txt

# (volitelně) výpis databáze, např. PostgreSQL:
# sudo -u postgres pg_dumpall > /root/postgres.sql

restic backup /etc /srv /root \
  --exclude-caches \
  --tag automaticka

# ponechat 7 denních, 4 týdenní, 6 měsíčních záloh
restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune

# kontrola repozitáře
restic check
```

```bash
sudo chmod 700 /usr/local/bin/zaloha.sh
sudo /usr/local/bin/zaloha.sh
```

## Automatické spouštění

```ini {filename="/etc/systemd/system/zaloha.service"}
[Unit]
Description=Záloha serveru (restic)
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/zaloha.sh
```

```ini {filename="/etc/systemd/system/zaloha.timer"}
[Unit]
Description=Denní záloha ve 2:30

[Timer]
OnCalendar=*-*-* 02:30:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now zaloha.timer
systemctl list-timers zaloha.timer
```

Výsledek poslední zálohy:

```bash
journalctl -u zaloha.service -n 50
```

## Obnova

Seznam záloh:

```bash
sudo restic -r sftp:zaloha@zalozni-server:/zalohy/muj-server \
  --password-file /root/.restic-heslo snapshots
```

Obnovení poslední zálohy do dočasné složky:

```bash
sudo restic -r sftp:zaloha@zalozni-server:/zalohy/muj-server \
  --password-file /root/.restic-heslo \
  restore latest --target /tmp/obnova
```

Obnovení jen jedné složky:

```bash
sudo restic -r sftp:zaloha@zalozni-server:/zalohy/muj-server \
  --password-file /root/.restic-heslo \
  restore latest --target /tmp/obnova --include /etc/nginx
```

> [!TIP]
> Obnovu si jednou za čas vyzkoušej. Teprve pak víš, že záloha funguje.

## Obnova celého serveru

1. Nainstaluj čistý Arch ([Arch Linux na serveru]({{< relref "arch-na-serveru" >}})).
2. Nainstaluj restic a obnov zálohu do `/tmp/obnova`.
3. Vrať balíčky: `sudo pacman -S --needed - < /tmp/obnova/root/balicky.txt`
4. Zkopíruj zpět potřebné části `/etc` a `/srv` (ne celé `/etc` naslepo).
5. Obnov databáze z výpisů a spusť služby.

> [!NOTE]
> `balicky.txt` obsahuje i balíčky z AUR. Ty `pacman` nenajde a skončí chybou. Takové řádky ze seznamu odeber nebo použij `pacman -Qqen` (jen oficiální repozitáře).

## Související

- [Zálohování (desktop)]({{< relref "../arch-linux/zalohovani" >}}) – rsync a borg
- [Systemd]({{< relref "systemd" >}})
- [Monitoring]({{< relref "monitoring" >}}) – hlídej, jestli zálohy proběhly
