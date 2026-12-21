---
title: "Instalace Arch Linuxu"
linkTitle: "Instalace"
weight: 1
---

Tento návod tě provede základní instalací Arch Linuxu na počítač s UEFI. Výsledkem je funkční systém s textovou konzolí, sítí a zavaděčem GRUB. Grafické prostředí přidáš potom.

> [!IMPORTANT]
> Oficiální a vždy aktuální postup je [Installation guide](https://wiki.archlinux.org/title/Installation_guide) na ArchWiki. Tento návod je zjednodušený a předpokládá jeden disk, který celý smažeš.

> [!CAUTION]
> Rozdělení disku smaže všechna data na disku. Než začneš, zálohuj si je.

## Co budeš potřebovat

- USB flash disk aspoň 2 GB.
- Počítač s UEFI (většina počítačů od roku 2012).
- Připojení k internetu (kabel je nejjednodušší).

## 1. Stažení a ověření ISO

ISO stáhni ze stránky [archlinux.org/download](https://archlinux.org/download/). Ze stejné stránky stáhni i podpis `.sig`.

Ověření podpisu na jiném Linuxu:

```bash
gpg --keyserver-options auto-key-retrieve --verify archlinux-*.iso.sig
```

Na Arch Linuxu:

```bash
pacman-key -v archlinux-*.iso.sig
```

## 2. Zápis na USB

Zjisti, jak se jmenuje USB disk:

```bash
lsblk
```

Zapiš ISO (místo `/dev/sdX` dej svůj USB disk, **ne oddíl** typu `/dev/sdX1`):

```bash
sudo dd bs=4M if=archlinux-*.iso of=/dev/sdX conv=fsync oflag=direct status=progress
```

> [!WARNING]
> Špatně zvolené zařízení v `of=` přepíše jiný disk. Dvakrát zkontroluj výstup `lsblk`.

## 3. Spuštění z USB

Nabootuj z USB. V nabídce zvol první položku. Za chvíli se objeví příkazový řádek `root@archiso`.

Česká klávesnice:

```bash
loadkeys cz-qwertz
```

Ověř, že běžíš v režimu UEFI. Příkaz má vypsat `64`:

```bash
cat /sys/firmware/efi/fw_platform_size
```

Když soubor neexistuje, počítač je spuštěný v režimu BIOS (legacy) a tento návod pro něj neplatí.

## 4. Připojení k internetu

Kabel funguje sám. Wi‑Fi nastavíš nástrojem `iwctl`:

```bash
iwctl
[iwd]# device list
[iwd]# station wlan0 scan
[iwd]# station wlan0 get-networks
[iwd]# station wlan0 connect "Nazev-site"
[iwd]# exit
```

Ověř připojení:

```bash
ping -c 3 archlinux.org
```

Hodiny se synchronizují samy. Kontrola:

```bash
timedatectl
```

## 5. Rozdělení disku

Zjisti název disku (`/dev/sda`, `/dev/nvme0n1` …):

```bash
lsblk
```

Vytvoříme dva oddíly:

| Oddíl | Velikost | Typ | Použití |
| :-- | :-- | :-- | :-- |
| 1 | 1 GiB | EFI System | `/boot` |
| 2 | zbytek | Linux filesystem | `/` |

```bash
cfdisk /dev/nvme0n1
```

V `cfdisk` zvol typ tabulky **gpt**, vytvoř oddíly podle tabulky, nastav jim **Type**, zvol **Write** a potvrď `yes`.

## 6. Formátování a připojení

Příklad pro NVMe disk (oddíly `p1` a `p2`). Pro SATA disk to budou `/dev/sda1` a `/dev/sda2`.

```bash
mkfs.fat -F 32 /dev/nvme0n1p1
mkfs.ext4 /dev/nvme0n1p2

mount /dev/nvme0n1p2 /mnt
mount --mkdir /dev/nvme0n1p1 /mnt/boot
```

> [!TIP]
> Swap teď nepotřebuješ. Když bude potřeba, přidáš ho později jako soubor, viz [Praktické návody]({{< relref "../navody/prakticke-navody" >}}).

## 7. Instalace základního systému

```bash
pacstrap -K /mnt base linux linux-firmware networkmanager nano sudo man-db
```

Podle procesoru přidej mikrokód:

```bash
pacstrap /mnt intel-ucode   # procesor Intel
pacstrap /mnt amd-ucode     # procesor AMD
```

Vytvoř `fstab` (seznam disků, které se připojí při startu):

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

## 8. Nastavení nového systému

Přepni se do nového systému:

```bash
arch-chroot /mnt
```

Časové pásmo a hodiny:

```bash
ln -sf /usr/share/zoneinfo/Europe/Prague /etc/localtime
hwclock --systohc
```

Jazyk. V `/etc/locale.gen` odkomentuj řádky `cs_CZ.UTF-8 UTF-8` a `en_US.UTF-8 UTF-8`, pak:

```bash
nano /etc/locale.gen
locale-gen
echo "LANG=cs_CZ.UTF-8" > /etc/locale.conf
echo "KEYMAP=cz-qwertz" > /etc/vconsole.conf
```

Název počítače:

```bash
echo "muj-arch" > /etc/hostname
```

Heslo pro `root`:

```bash
passwd
```

Síť po startu:

```bash
systemctl enable NetworkManager
```

## 9. Zavaděč GRUB

```bash
pacman -S grub efibootmgr
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

`grub-mkconfig` sám najde nainstalovaný mikrokód a přidá ho.

## 10. Restart

```bash
exit
umount -R /mnt
reboot
```

Vytáhni USB. Po startu se přihlas jako `root`.

## Jednodušší cesta: archinstall

Na instalačním ISO je průvodce `archinstall`. Ptá se na všechno v menu a nainstaluje systém včetně grafického prostředí:

```bash
archinstall
```

Je to rychlejší, ale méně se naučíš. Pro první instalaci je ruční postup dobrá škola.

## Co dál

- [První nastavení systému]({{< relref "prvni-nastaveni" >}}) – uživatel, sudo, aktualizace.
- [Grafická prostředí]({{< relref "graficka-prostredi" >}})
- [Řešení problémů]({{< relref "../navody/reseni-problemu" >}}) – když systém nenaběhne.
