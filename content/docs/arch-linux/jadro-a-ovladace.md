---
title: "Jádro a ovladače"
weight: 5
---

Arch má několik oficiálních jader. Ovladače pro většinu hardwaru jsou přímo v jádře. Zvlášť řešíš hlavně grafiku a mikrokód procesoru.

## Jádra

| Balíček | K čemu |
| :-- | :-- |
| `linux` | Výchozí, nejnovější stabilní jádro |
| `linux-lts` | Dlouhodobá podpora. Záloha, když nové jádro dělá problémy |
| `linux-zen` | Ladění pro desktop |
| `linux-hardened` | Zaměřené na bezpečnost, některé programy s ním nemusí fungovat |

Druhé jádro jako záložní:

```bash
sudo pacman -S linux-lts
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

Při startu ho pak vybereš v nabídce GRUBu (často pod „Advanced options“).

Pro moduly typu DKMS (např. VirtualBox, některé ovladače z AUR) potřebuješ i hlavičky jádra: `linux-headers`, `linux-lts-headers` atd.

Které jádro právě běží:

```bash
uname -r
```

> [!NOTE]
> Po aktualizaci jádra restartuj. Dokud běží staré jádro, nemusí jít načíst nové moduly (třeba při připojení USB zařízení).

## Mikrokód procesoru

Opravy chyb procesoru. Nainstaluj podle výrobce:

```bash
sudo pacman -S intel-ucode   # Intel
sudo pacman -S amd-ucode     # AMD
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

## Grafika

Zjisti, jakou máš kartu a jaký ovladač ji používá:

```bash
lspci -k | grep -A 3 -E "VGA|3D"
```

### Intel

```bash
sudo pacman -S mesa vulkan-intel
```

### AMD

```bash
sudo pacman -S mesa vulkan-radeon
```

### NVIDIA

```bash
sudo pacman -S nvidia-open nvidia-utils
```

Pro `linux-lts` a jiná jádra než `linux` použij `nvidia-open-dkms` a příslušné hlavičky jádra.

> [!WARNING] Neověřeno
> Které balíčky NVIDIA použít, záleží na generaci karty a mění se to. Otevřené moduly (`nvidia-open`) podporují karty od generace Turing (GTX 16xx, RTX 20xx) dál. Pro starší karty se podívej na aktuální stav na ArchWiki: [NVIDIA](https://wiki.archlinux.org/title/NVIDIA).

## Ostatní hardware

Firmware pro Wi‑Fi, Bluetooth a další zařízení je v balíčku `linux-firmware` (nainstalovaný při [instalaci]({{< relref "instalace" >}})).

Načtené moduly jádra:

```bash
lsmod
```

Informace o modulu:

```bash
modinfo nazev_modulu
```

Hlášky jádra (užitečné, když něco nefunguje):

```bash
sudo journalctl -k -b
```

## initramfs

Ručně ho přegeneruješ (pro všechna jádra) takto. Běžně to dělá pacman sám po aktualizaci jádra:

```bash
sudo mkinitcpio -P
```

## Související

- [Grafická prostředí]({{< relref "graficka-prostredi" >}})
- [Řešení problémů]({{< relref "../navody/reseni-problemu" >}})
