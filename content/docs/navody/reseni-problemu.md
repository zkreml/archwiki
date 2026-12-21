---
title: "Řešení problémů"
weight: 2
---

Postup: **přečti chybovou hlášku**, podívej se do logu, hledej podle přesného textu chyby. Většina problémů už má řešení na ArchWiki nebo ve fóru.

## Kde hledat příčinu

```bash
journalctl -p err -b         # chyby od posledního startu
journalctl -b -1 -p err      # chyby z minulého startu
systemctl --failed           # služby, které selhaly
grep -i -E "error|warning" /var/log/pacman.log | tail -n 30
```

## Pacman

### „unable to lock database“

```text
error: failed to init transaction (unable to lock database)
```

Nejdřív ověř, že neběží jiný pacman ani yay:

```bash
pgrep -a pacman
```

Když nic neběží (třeba po pádu), smaž zámek:

```bash
sudo rm /var/lib/pacman/db.lck
```

### Chyby podpisů (PGP)

```text
error: … signature from "…" is unknown trust
error: … invalid or corrupted package (PGP signature)
```

Obvykle zastaralé klíče. Aktualizuj nejdřív klíčenku, pak zbytek:

```bash
sudo pacman -Sy archlinux-keyring
sudo pacman -Su
```

> [!NOTE]
> Tady je `-Sy` výjimečně v pořádku, protože hned následuje `-Su`. Nenechávej systém v tomto stavu.

### „conflicting files“ / „exists in filesystem“

Soubor už existuje a nepatří žádnému balíčku (často po ruční instalaci nebo `pip install` jako root). Zjisti vlastníka:

```bash
pacman -Qo /cesta/k/souboru
```

Když nepatří žádnému balíčku, přesuň ho stranou a aktualizaci zopakuj. **Nepoužívej** `--overwrite '*'` naslepo.

### Pomalé nebo nedostupné zrcadlo

Aktualizuj seznam zrcadel, viz [První nastavení]({{< relref "../arch-linux/prvni-nastaveni#rychlejší-zrcadla" >}}).

## Systém nenaběhne

Nabootuj z instalačního USB a dostaň se do svého systému:

```bash
lsblk
mount /dev/nvme0n1p2 /mnt
mount /dev/nvme0n1p1 /mnt/boot
arch-chroot /mnt
```

Teď můžeš:

- dokončit přerušenou aktualizaci: `pacman -Syu`,
- přegenerovat initramfs: `mkinitcpio -P`,
- přeinstalovat zavaděč a obnovit jeho konfiguraci: `grub-mkconfig -o /boot/grub/grub.cfg`,
- opravit `/etc/fstab`.

Pak `exit`, `umount -R /mnt`, `reboot`.

> [!TIP]
> Mít nainstalované záložní jádro `linux-lts` se vyplatí. Když nové jádro nefunguje, vybereš v GRUBu to druhé. [Jádro a ovladače]({{< relref "../arch-linux/jadro-a-ovladace" >}}).

## Po aktualizaci nefunguje USB / nový hardware

Běží ještě staré jádro, ale moduly jsou už nové. Restartuj:

```bash
uname -r              # běžící jádro
pacman -Q linux       # nainstalované jádro
```

## Černá obrazovka po startu grafiky

1. Přepni se na textovou konzoli: `Ctrl` + `Alt` + `F3`.
2. Přihlas se a podívej se do logu správce přihlášení: `journalctl -b -u sddm` (nebo `gdm`, `lightdm`).
3. Zkontroluj ovladače grafiky: [Jádro a ovladače]({{< relref "../arch-linux/jadro-a-ovladace#grafika" >}}).

## Dochází místo na disku

```bash
df -h
sudo ncdu /
sudo paccache -r                     # cache pacmanu
journalctl --disk-usage              # logy
sudo journalctl --vacuum-size=200M   # zmenšit logy
docker system df                     # pokud používáš Docker
```

## Nefunguje síť

```bash
ip address                    # má rozhraní adresu?
ip route                      # je výchozí brána?
ping -c 3 1.1.1.1             # funguje spojení na IP?
ping -c 3 archlinux.org       # funguje DNS?
systemctl status NetworkManager
```

Funguje ping na IP, ale ne na jméno → problém s DNS. Viz [Síť a internet]({{< relref "../arch-linux/sit" >}}).

## Jak se správně zeptat

Když se ptáš v komunitě, přidej:

- co přesně děláš (příkaz),
- **celou** chybovou hlášku (zkopírovanou, ne přepsanou),
- výstup z `journalctl` nebo `pacman.log`,
- co už jsi zkusil.

Delší výstup vlož přes pastebin a pošli odkaz.

## Související

- [Užitečné příkazy]({{< relref "uzitecne-prikazy" >}})
- [Pacman a správa balíčků]({{< relref "../arch-linux/pacman" >}})
- [Systemd]({{< relref "../servery/systemd" >}})
