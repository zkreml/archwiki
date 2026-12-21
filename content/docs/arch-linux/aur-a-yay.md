---
title: "AUR a yay"
weight: 4
---

AUR (Arch User Repository) je komunitní repozitář. Nejsou v něm hotové balíčky, ale recepty (`PKGBUILD`), podle kterých si balíček sestavíš sám. `yay` je pomocník, který to dělá za tebe.

> [!WARNING]
> Balíčky v AUR píšou uživatelé, ne vývojáři Arch Linuxu. Arch je oficiálně nepodporuje. Před instalací si `PKGBUILD` přečti, hlavně odkud se stahují zdroje a co se spouští.

## Ruční instalace balíčku z AUR

Takhle funguje AUR bez pomocníků. Je dobré to jednou zkusit:

```bash
sudo pacman -S --needed git base-devel
git clone https://aur.archlinux.org/nazev-balicku.git
cd nazev-balicku
less PKGBUILD
makepkg -si
```

- `makepkg -s` doinstaluje závislosti z repozitářů.
- `makepkg -i` hotový balíček nainstaluje přes pacman.

## Instalace yay

Postup podle [oficiálního README](https://github.com/Jguer/yay#installation):

```bash
sudo pacman -S --needed git base-devel
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

Když nechceš yay kompilovat (potřebuje Go), použij předkompilovanou verzi `yay-bin`:

```bash
sudo pacman -S --needed git base-devel
git clone https://aur.archlinux.org/yay-bin.git
cd yay-bin
makepkg -si
```

## Používání

yay používá stejné přepínače jako pacman. Spouštěj ho **bez** `sudo`, o heslo si řekne sám.

| Co chceš udělat | Příkaz |
| :-- | :-- |
| Aktualizovat systém i balíčky z AUR | `yay` (totéž co `yay -Syu`) |
| Hledat a vybrat balíček z nabídky | `yay hledany-vyraz` |
| Nainstalovat balíček | `yay -S balicek` |
| Odebrat balíček | `yay -Rns balicek` |
| Odebrat nepotřebné závislosti | `yay -Yc` |
| Stáhnout PKGBUILD | `yay -G balicek` |
| Statistiky systému | `yay -Ps` |

Při instalaci ti yay nabídne zobrazit rozdíly v `PKGBUILD` (diff). Využij to, hlavně u aktualizací.

## Vývojové balíčky `-git`

Balíčky končící na `-git` se sestavují z aktuálního kódu. Aby yay hlídal jejich aktualizace:

```bash
yay -Y --gendb          # jednou, pokud už nějaké -git balíčky máš
yay -Syu --devel
```

## Tipy

- Než sáhneš po AUR, zkus `pacman -Ss`. Co je v oficiálních repozitářích, instaluj odtud.
- Na stránce balíčku na [aur.archlinux.org](https://aur.archlinux.org/) se podívej na hlasy, datum poslední aktualizace a komentáře.
- Balíček označený jako „Out-of-date“ nebo „Orphan“ může mít problémy.

## Související

- [Pacman a správa balíčků]({{< relref "pacman" >}})
- [Řešení problémů]({{< relref "../navody/reseni-problemu" >}})
