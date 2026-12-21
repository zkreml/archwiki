---
title: "Terminálové nástroje"
weight: 2
---

Nástroje, které ušetří čas v terminálu. Všechny jsou v oficiálních repozitářích.

```bash
sudo pacman -S btop ncdu tmux fzf ripgrep fd bat eza tealdeer zoxide
```

## Přehled

| Nástroj | Balíček | Nahrazuje | K čemu |
| :-- | :-- | :-- | :-- |
| btop | `btop` | `top` | Přehled procesů, CPU, paměti, disků, sítě |
| htop | `htop` | `top` | Jednodušší přehled procesů |
| ncdu | `ncdu` | `du` | Co zabírá místo na disku |
| tmux | `tmux` | – | Více terminálů v jednom, běží i po odpojení SSH |
| fzf | `fzf` | – | Interaktivní hledání (historie, soubory) |
| ripgrep | `ripgrep` | `grep` | Rychlé hledání v souborech (`rg`) |
| fd | `fd` | `find` | Jednodušší hledání souborů |
| bat | `bat` | `cat` | Výpis souborů se zvýrazněním syntaxe |
| eza | `eza` | `ls` | Barevný výpis souborů, i stromově |
| tealdeer | `tealdeer` | `man` | Krátké praktické příklady (`tldr`) |
| zoxide | `zoxide` | `cd` | Skok do často používaných složek (`z`) |

## Příklady

Co zabírá místo v domovské složce:

```bash
ncdu ~
```

Najdi text ve všech souborech projektu:

```bash
rg "hledany text"
```

Najdi soubory s příponou `.conf`:

```bash
fd -e conf
```

Výpis souboru se zvýrazněním a čísly řádků:

```bash
bat /etc/pacman.conf
```

Strom složek:

```bash
eza --tree --level 2
```

Příklady použití příkazu:

```bash
tldr --update
tldr tar
```

## tmux v kostce

```bash
tmux                 # nové sezení
tmux new -s prace    # pojmenované sezení
tmux ls              # seznam sezení
tmux attach -t prace # připojit se zpátky
```

Klávesy (výchozí prefix je `Ctrl` + `b`, pak klávesa):

| Klávesa | Akce |
| :-- | :-- |
| `d` | Odpojit se (sezení běží dál) |
| `c` | Nové okno |
| `n` / `p` | Další / předchozí okno |
| `%` | Rozdělit svisle |
| `"` | Rozdělit vodorovně |
| šipky | Přepínání mezi panely |

## fzf a zoxide v shellu

Pro Bash přidej do `~/.bashrc`:

```bash
eval "$(fzf --bash)"
eval "$(zoxide init bash)"
```

Pak `Ctrl` + `R` hledá v historii přes fzf a `z nazev` skočí do složky.

> [!NOTE]
> `fzf --bash` funguje od fzf 0.48. Pro Zsh a Fish jsou volby `--zsh` a `--fish`.

## Související

- [Užitečné příkazy]({{< relref "../navody/uzitecne-prikazy" >}})
- [Textové editory]({{< relref "textove-editory" >}})
- [Správci souborů]({{< relref "spravci-souboru" >}}) – i terminálové
