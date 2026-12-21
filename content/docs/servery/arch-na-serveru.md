---
title: "Arch Linux na serveru"
linkTitle: "Arch na serveru"
weight: 1
---

Arch jde na serveru provozovat bez problémů. Je ale „rolling release“: nemá stabilní verze ani automatické bezpečnostní aktualizace. Server tedy potřebuje pravidelnou péči.

## Zásady

1. **Aktualizuj pravidelně a ručně.** Třeba jednou týdně. Nikdy ne automaticky z cronu.
2. **Před aktualizací čti novinky** na [archlinux.org/news](https://archlinux.org/news/). Odebírat je můžeš přes RSS nebo mailing list `arch-announce`.
3. **Po aktualizaci zkontroluj služby** a restartuj, pokud se změnilo jádro.
4. **Používej `linux-lts`.** Méně změn, méně překvapení.
5. **Měj zálohy a otestovanou obnovu.** [Zálohování serveru]({{< relref "zalohovani" >}}).
6. **Instaluj jen to, co potřebuješ.** Žádné grafické prostředí, AUR jen výjimečně.

## Základní instalace

Postupuj podle [Instalace Arch Linuxu]({{< relref "../arch-linux/instalace" >}}). Rozdíly pro server:

```bash
pacstrap -K /mnt base linux-lts linux-firmware openssh sudo nano man-db
```

Síť na serveru je jednodušší přes `systemd-networkd` než přes NetworkManager. Soubor `/etc/systemd/network/20-wired.network`:

```ini {filename="/etc/systemd/network/20-wired.network"}
[Match]
Name=en*

[Network]
DHCP=yes
```

Statická adresa místo DHCP:

```ini {filename="/etc/systemd/network/20-wired.network"}
[Match]
Name=enp1s0

[Network]
Address=192.0.2.10/24
Gateway=192.0.2.1
DNS=192.0.2.1
```

Povolení služeb (v `arch-chroot` nebo po startu):

```bash
systemctl enable systemd-networkd systemd-resolved sshd
ln -sf ../run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
```

> [!NOTE]
> Odkaz na `stub-resolv.conf` vytvoř až v nainstalovaném systému, ne v instalačním prostředí. Uvnitř `arch-chroot` `/etc/resolv.conf` připojuje chroot sám.

## Postup aktualizace

```bash
# 1. novinky: https://archlinux.org/news/
# 2. aktualizace
sudo pacman -Syu
# 3. nové konfigurační soubory
sudo pacdiff
# 4. služby, které po aktualizaci spadly
systemctl --failed
# 5. restart při novém jádře
sudo reboot
```

Co se změnilo, najdeš v logu:

```bash
grep -E "upgraded|installed" /var/log/pacman.log | tail -n 30
```

`pacdiff` je v balíčku `pacman-contrib`, viz [Pacman]({{< relref "../arch-linux/pacman#soubory-pacnew" >}}).

## Kontrola, zda jsou aktualizace k dispozici

Bez změny systému (z `pacman-contrib`):

```bash
checkupdates
```

`checkupdates` stahuje databáze do dočasné složky, takže nezpůsobí částečnou aktualizaci.

## Časová synchronizace

```bash
sudo systemctl enable --now systemd-timesyncd
timedatectl
```

## Související

- [SSH]({{< relref "ssh" >}}) – zabezpečení vzdáleného přístupu
- [Firewall]({{< relref "firewall" >}})
- [Monitoring]({{< relref "monitoring" >}})
