---
title: "Textové editory"
weight: 5
---

Na Linuxu se konfigurace upravuje v textových souborech. Bez editoru se neobejdeš.

## V terminálu

| Editor | Balíček | Pro koho |
| :-- | :-- | :-- |
| nano | `nano` | Začátečníci. Nápověda klávesových zkratek je dole na obrazovce |
| micro | `micro` | Začátečníci. Zkratky jako v grafických editorech (`Ctrl` + `S`, `Ctrl` + `C`) |
| Vim | `vim` | Pokročilí. Rychlá práce klávesnicí, je skoro všude |
| Neovim | `neovim` | Moderní Vim, konfigurace v Lua, pluginy |
| Helix | `helix` | Modální editor s funkcemi IDE bez konfigurace (`hx`) |

### nano – nejnutnější minimum

```bash
nano soubor.txt
```

| Klávesy | Akce |
| :-- | :-- |
| `Ctrl` + `O`, `Enter` | Uložit |
| `Ctrl` + `X` | Konec |
| `Ctrl` + `W` | Hledat |
| `Ctrl` + `K` | Vyjmout řádek |
| `Ctrl` + `U` | Vložit |

### Vim – jak z něj odejít

| Klávesy | Akce |
| :-- | :-- |
| `i` | Začít psát |
| `Esc` | Konec psaní |
| `:w` `Enter` | Uložit |
| `:q` `Enter` | Konec |
| `:q!` `Enter` | Konec bez uložení |

Výuka přímo v terminálu (asi 30 minut):

```bash
vimtutor
```

Pro Neovim je ekvivalent příkaz `:Tutor` uvnitř editoru.

### Neovim s hotovou konfigurací

Hotové distribuce konfigurace (např. LazyVim) změní Neovim na plnohodnotné IDE. Postup instalace se mění, řiď se jejich oficiální dokumentací ([lazyvim.org](https://www.lazyvim.org/)).

## Výchozí editor

Který editor otevře `sudoedit`, `git commit` a další. Do `~/.bashrc`:

```bash
export EDITOR=nvim
export VISUAL=nvim
```

Bezpečná úprava systémových souborů (edituješ kopii jako běžný uživatel):

```bash
sudoedit /etc/pacman.conf
```

## Grafické

| Editor | Balíček | Poznámka |
| :-- | :-- | :-- |
| Kate | `kate` | KDE, výkonný, i pro programování |
| Text Editor | `gnome-text-editor` | GNOME, jednoduchý |
| Mousepad | `mousepad` | Xfce, jednoduchý |
| Code – OSS | `code` | Open source build VS Code z oficiálních repozitářů |

> [!NOTE]
> Balíček `code` je sestavený z otevřeného kódu a používá jiný obchod s rozšířeními než Microsoft VS Code. Oficiální build Microsoftu je v AUR (`visual-studio-code-bin`).

## Související

- [Terminálové nástroje]({{< relref "terminalove-nastroje" >}})
- [První nastavení systému]({{< relref "../arch-linux/prvni-nastaveni" >}})
