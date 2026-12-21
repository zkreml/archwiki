---
title: "Správci souborů"
weight: 4
---

Grafický správce souborů obvykle přijde s prostředím. Terminálové správce se hodí na serverech a pro rychlou práci.

## Grafické

| Správce | Balíček | Prostředí |
| :-- | :-- | :-- |
| Dolphin | `dolphin` | KDE Plasma |
| Files (Nautilus) | `nautilus` | GNOME |
| Thunar | `thunar` | Xfce |
| PCManFM | `pcmanfm` | Lehký, pro i3, Sway, Openbox |

### Připojování disků, koš, síťové složky

Ve správcích mimo KDE (Thunar, PCManFM) doinstaluj `gvfs`. Bez něj nebude fungovat koš, automatické připojení USB ani síťové složky:

```bash
sudo pacman -S gvfs gvfs-smb gvfs-mtp
```

- `gvfs-smb` – sdílené složky Windows / Samba.
- `gvfs-mtp` – telefony s Androidem.

### Náhledy obrázků a videí

```bash
sudo pacman -S tumbler ffmpegthumbnailer   # Thunar
sudo pacman -S ffmpegthumbs                # Dolphin
```

## Terminálové

| Správce | Balíček | Ovládání |
| :-- | :-- | :-- |
| Midnight Commander | `mc` | Dva panely, ovládání `F1`–`F10`, jednoduchý pro začátek |
| ranger | `ranger` | Klávesy jako ve Vimu, náhledy |
| yazi | `yazi` | Rychlý, náhledy obrázků v podporovaných terminálech |
| nnn | `nnn` | Velmi malý a rychlý |

### Midnight Commander v kostce

```bash
mc
```

| Klávesa | Akce |
| :-- | :-- |
| `Tab` | Přepnutí panelu |
| `F3` | Zobrazit soubor |
| `F4` | Upravit soubor |
| `F5` | Kopírovat do druhého panelu |
| `F6` | Přesunout / přejmenovat |
| `F7` | Nová složka |
| `F8` | Smazat |
| `F10` | Konec |

## Související

- [Terminálové nástroje]({{< relref "terminalove-nastroje" >}})
- [Praktické návody]({{< relref "../navody/prakticke-navody" >}}) – připojení disku
