---
title: "Grafická prostředí"
weight: 6
---

Arch po instalaci nemá grafické prostředí. Vybereš si a doinstaluješ ho sám. Nejdřív měj hotové [ovladače grafiky]({{< relref "jadro-a-ovladace#grafika" >}}).

## Které vybrat

| Prostředí | Pro koho | Instalace |
| :-- | :-- | :-- |
| KDE Plasma | Kompletní, hodně nastavení, podobné Windows | `plasma-meta` + `sddm` |
| GNOME | Jednoduché, moderní, málo nastavení | `gnome` + `gdm` |
| Xfce | Lehké, klasické, i na starší počítače | `xfce4 xfce4-goodies` + `lightdm` |
| i3 / Sway | Dlaždicové správce oken, ovládání klávesnicí | `i3-wm` / `sway` |

## KDE Plasma

```bash
sudo pacman -S plasma-meta konsole dolphin sddm
sudo systemctl enable sddm
reboot
```

## GNOME

```bash
sudo pacman -S gnome
sudo systemctl enable gdm
reboot
```

Skupina `gnome` obsahuje i základní aplikace (soubory, terminál, prohlížeč obrázků).

## Xfce

```bash
sudo pacman -S xfce4 xfce4-goodies lightdm lightdm-gtk-greeter
sudo systemctl enable lightdm
reboot
```

## Dlaždicové správce oken

### Sway (Wayland)

```bash
sudo pacman -S sway swaybg swaylock swayidle foot wmenu
```

Spustíš ho z textové konzole příkazem `sway`. Výchozí konfigurace je v `/etc/sway/config`, vlastní si dáš do `~/.config/sway/config`.

### i3 (X11)

```bash
sudo pacman -S xorg-server xorg-xinit i3-wm i3status dmenu xterm
```

Spuštění přes `startx`: do `~/.xinitrc` napiš

```bash
exec i3
```

a spusť `startx`.

> [!NOTE]
> Výchozí terminál pro i3 je určený v konfiguraci. Pokud máš jiný (WezTerm, Alacritty, kitty …), uprav v `~/.config/i3/config` řádek s `bindsym $mod+Return`.

## Wayland nebo X11

- **Wayland** – novější, výchozí v GNOME i KDE Plasma. Lepší pro více monitorů s různým rozlišením.
- **X11** – starší, ale pořád funguje. Některé starší programy a nástroje (např. pro sdílení obrazovky) na něm fungují lépe.

Ve správci přihlášení (sddm, gdm) si sezení můžeš vybrat.

## Čeština a písma

Česká klávesnice v grafickém prostředí:

```bash
sudo localectl set-x11-keymap cz
```

Písma, aby se správně zobrazovaly všechny znaky:

```bash
sudo pacman -S noto-fonts noto-fonts-emoji ttf-dejavu
```

## Související

- [Užitečné aplikace]({{< relref "../software/uzitecne-aplikace" >}})
- [Zvuk]({{< relref "zvuk" >}})
- [Správci souborů]({{< relref "../software/spravci-souboru" >}})
