---
title: "Grafické aplikace"
weight: 3
---

Aplikace pro práci s obrázky, fotkami, videem a 3D. Všechny jsou open source a v oficiálních repozitářích.

| Aplikace | Balíček | K čemu |
| :-- | :-- | :-- |
| GIMP | `gimp` | Úprava fotek a rastrových obrázků |
| Krita | `krita` | Digitální malba a kreslení |
| Inkscape | `inkscape` | Vektorová grafika (SVG), loga, plakáty |
| darktable | `darktable` | Úprava fotek z RAW |
| digiKam | `digikam` | Správa velké sbírky fotek |
| Kdenlive | `kdenlive` | Střih videa |
| Shotcut | `shotcut` | Střih videa, jednodušší |
| Blender | `blender` | 3D modelování, animace, i střih videa |
| Flameshot | `flameshot` | Snímky obrazovky s poznámkami |

Instalace například:

```bash
sudo pacman -S gimp inkscape krita
```

## Snímky obrazovky

KDE (Spectacle) i GNOME mají vlastní nástroj na klávese `Print Screen`. Pro ostatní prostředí:

```bash
sudo pacman -S flameshot
flameshot gui
```

Na Waylandu ve Sway:

```bash
sudo pacman -S grim slurp
grim -g "$(slurp)" ~/snimek.png
```

## Prohlížeče obrázků

| Aplikace | Balíček | Prostředí |
| :-- | :-- | :-- |
| Gwenview | `gwenview` | KDE |
| Loupe | `loupe` | GNOME |
| Ristretto | `ristretto` | Xfce |
| imv | `imv` | Minimalistický, i pro Sway/i3 |

## Převody obrázků z terminálu

ImageMagick:

```bash
sudo pacman -S imagemagick
magick obrazek.png obrazek.jpg
magick obrazek.jpg -resize 50% mensi.jpg
```

> [!NOTE]
> ImageMagick 7 používá příkaz `magick`. Starší příkaz `convert` může v novějších verzích vypisovat varování o zastarání.

## Související

- [Užitečné aplikace]({{< relref "uzitecne-aplikace" >}})
- [Grafická prostředí]({{< relref "../arch-linux/graficka-prostredi" >}})
