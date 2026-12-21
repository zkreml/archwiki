---
title: "Internetové prohlížeče"
linkTitle: "Prohlížeče"
weight: 6
---

## V oficiálních repozitářích

| Prohlížeč | Balíček | Poznámka |
| :-- | :-- | :-- |
| Firefox | `firefox` | Výchozí volba, open source, nezávislý na Googlu |
| Chromium | `chromium` | Open source základ Chrome |
| GNOME Web | `epiphany` | Jednoduchý, pro GNOME |
| qutebrowser | `qutebrowser` | Ovládání klávesnicí jako ve Vimu |
| Tor Browser | `torbrowser-launcher` | Anonymní prohlížení přes síť Tor |

```bash
sudo pacman -S firefox firefox-i18n-cs
```

`firefox-i18n-cs` přidá češtinu do rozhraní Firefoxu.

## V AUR

Tyto prohlížeče nejsou v oficiálních repozitářích. Instalace přes [yay]({{< relref "../arch-linux/aur-a-yay" >}}):

| Prohlížeč | Balíček v AUR | Poznámka |
| :-- | :-- | :-- |
| LibreWolf | `librewolf-bin` | Firefox s důrazem na soukromí |
| Brave | `brave-bin` | Založený na Chromiu, blokuje reklamy |
| Google Chrome | `google-chrome` | Proprietární |
| Ungoogled Chromium | `ungoogled-chromium-bin` | Chromium bez služeb Googlu |

> [!WARNING] Neověřeno
> Názvy balíčků v AUR se mohou měnit. Ověř si je na [aur.archlinux.org](https://aur.archlinux.org/) nebo přes `yay -Ss nazev`.

## Video a hardwarová akcelerace

Pro plynulé video s menším zatížením procesoru potřebuješ ovladače VA-API pro svoji grafiku:

| Grafika | Balíček |
| :-- | :-- |
| Intel (Broadwell a novější) | `intel-media-driver` |
| AMD | součástí `mesa` |

Kontrola:

```bash
sudo pacman -S libva-utils
vainfo
```

> [!NOTE]
> Jestli prohlížeč akceleraci opravdu použije, záleží na jeho verzi a nastavení. Ve Firefoxu to zjistíš na stránce `about:support` (sekce Media).

## Soukromí – rychlé tipy

- Doplněk [uBlock Origin](https://addons.mozilla.org/cs/firefox/addon/ublock-origin/) blokuje reklamy a sledovací skripty.
- Ve Firefoxu zapni **Režim pouze HTTPS** (Nastavení → Soukromí a zabezpečení).
- Hesla ukládej do správce hesel, např. KeePassXC ([Užitečné aplikace]({{< relref "uzitecne-aplikace" >}})).

## Související

- [Užitečné aplikace]({{< relref "uzitecne-aplikace" >}})
- [Jádro a ovladače]({{< relref "../arch-linux/jadro-a-ovladace" >}})
