---
title: "Užitečné aplikace"
weight: 1
---

Výběr osvědčených aplikací z oficiálních repozitářů. Všechny nainstaluješ přes `sudo pacman -S balicek`. Seznam není úplný. Svůj tip přidej přes [Jak přispět]({{< relref "../jak-prispet" >}}).

## Kancelář a internet

| Aplikace | Balíček | K čemu |
| :-- | :-- | :-- |
| Firefox | `firefox` | Webový prohlížeč, viz [Prohlížeče]({{< relref "prohlizece" >}}) |
| Thunderbird | `thunderbird` | E-mail a kalendář |
| LibreOffice | `libreoffice-fresh` | Kancelářský balík (dokumenty, tabulky, prezentace) |
| Okular | `okular` | Prohlížeč PDF (KDE) |
| Papers / Evince | `papers` / `evince` | Prohlížeč PDF (GNOME) |

Čeština pro LibreOffice a Thunderbird:

```bash
sudo pacman -S libreoffice-fresh-cs thunderbird-i18n-cs
```

Kontrola pravopisu (LibreOffice, Firefox, Thunderbird přes hunspell):

```bash
sudo pacman -S hunspell hunspell-cs
```

> [!WARNING] Neověřeno
> Balíček `hunspell-cs` jsem v repozitářích neověřil. Zkontroluj `pacman -Ss hunspell` a vyber český slovník.

## Multimédia

| Aplikace | Balíček | K čemu |
| :-- | :-- | :-- |
| mpv | `mpv` | Minimalistický přehrávač videa |
| VLC | `vlc` | Přehrávač, který přehraje skoro všechno |
| OBS Studio | `obs-studio` | Nahrávání obrazovky a streamování |
| Audacity | `audacity` | Úprava zvuku |

## Hesla a bezpečnost

| Aplikace | Balíček | K čemu |
| :-- | :-- | :-- |
| KeePassXC | `keepassxc` | Správce hesel, data máš u sebe v souboru |

## Synchronizace a soubory

| Aplikace | Balíček | K čemu |
| :-- | :-- | :-- |
| Syncthing | `syncthing` | Synchronizace složek mezi počítači bez cloudu |
| Nextcloud klient | `nextcloud-client` | Synchronizace s vlastním Nextcloudem |

Syncthing spustíš jako uživatelskou službu:

```bash
systemctl --user enable --now syncthing.service
```

Ovládání pak v prohlížeči na `http://127.0.0.1:8384/`.

## Komunikace

| Aplikace | Balíček | K čemu |
| :-- | :-- | :-- |
| Element | `element-desktop` | Klient pro Matrix |
| Telegram | `telegram-desktop` | Telegram |

## Flatpak

Některé aplikace jsou snáz k dispozici jako Flatpak (např. z Flathubu):

```bash
sudo pacman -S flatpak
flatpak install flathub nazev.aplikace
```

> [!NOTE]
> Přednost dávej balíčkům z oficiálních repozitářů. Flatpak má smysl hlavně u aplikací, které v repozitářích nejsou.

## Související

- [Terminálové nástroje]({{< relref "terminalove-nastroje" >}})
- [Grafické aplikace]({{< relref "graficke-aplikace" >}})
- [AUR a yay]({{< relref "../arch-linux/aur-a-yay" >}})
