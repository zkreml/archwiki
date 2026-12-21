---
title: "Praktické návody"
weight: 1
---

Krátké postupy na věci, které řešíš jednou za čas.

## Swap jako soubor

Když dochází paměť nebo chceš uspávání na disk (to potřebuje další nastavení). Příklad pro 4 GiB na souborovém systému ext4:

```bash
sudo dd if=/dev/zero of=/swapfile bs=1M count=4096 status=progress
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

Aby se zapnul po startu, přidej do `/etc/fstab`:

```text {filename="/etc/fstab"}
/swapfile none swap defaults 0 0
```

Kontrola:

```bash
swapon --show
free -h
```

> [!WARNING]
> Na Btrfs tento postup nefunguje, swap soubor tam potřebuje zvláštní nastavení. Viz ArchWiki: [Swap](https://wiki.archlinux.org/title/Swap#Swap_file).

## Připojení disku natrvalo

Zjisti UUID oddílu:

```bash
lsblk -f
```

Vytvoř přípojný bod a přidej řádek do `/etc/fstab` (UUID a typ podle výstupu `lsblk -f`):

```bash
sudo mkdir -p /mnt/data
```

```text {filename="/etc/fstab"}
UUID=1234abcd-…  /mnt/data  ext4  defaults,nofail  0 2
```

`nofail` zajistí, že systém nabootuje, i když disk chybí.

Vyzkoušení bez restartu:

```bash
sudo systemctl daemon-reload
sudo mount -a
```

> [!CAUTION]
> Chyba v `/etc/fstab` může zastavit start systému. Po úpravě vždy spusť `sudo mount -a` a zkontroluj, že nevypíše chybu.

## Disk z Windows (NTFS)

Jádro má ovladač `ntfs3`:

```bash
sudo mount -t ntfs3 /dev/sdb1 /mnt/windows
```

Když disk nejde připojit kvůli „dirty“ stavu, nastartuj Windows a vypni je úplně (ne přes rychlé spuštění / hibernaci).

## Formátování USB flash disku

```bash
lsblk
sudo umount /dev/sdX1
sudo mkfs.exfat -n FLASKA /dev/sdX1
```

exFAT přečtou Linux, Windows i macOS. Nástroj je v balíčku `exfatprogs`.

> [!CAUTION]
> Zkontroluj, že `/dev/sdX1` je opravdu USB disk. Formátování smaže data.

## Výchozí shell

```bash
sudo pacman -S zsh
chsh -s /usr/bin/zsh
```

Projeví se po novém přihlášení.

## Automatické přihlášení na konzoli

Pro jednoúčelové stroje (kiosek, HTPC). Přes drop-in pro `getty@tty1`:

```bash
sudo systemctl edit getty@tty1
```

```ini
[Service]
ExecStart=
ExecStart=-/sbin/agetty -o '-p -f -- \\u' --noclear --autologin jmeno %I $TERM
```

> [!WARNING] Neověřeno
> Řádek `ExecStart` se liší podle verze `agetty`/systemd. Porovnej ho s původním: `systemctl cat getty@tty1`, a změň jen přidání `--autologin jmeno`.

## Související

- [Užitečné příkazy]({{< relref "uzitecne-prikazy" >}})
- [Řešení problémů]({{< relref "reseni-problemu" >}})
