---
title: "První nastavení systému"
weight: 2
---

Po [instalaci]({{< relref "instalace" >}}) jsi přihlášený jako `root`. Tady nastavíš běžného uživatele, `sudo` a pár užitečných věcí.

## Vlastní uživatel

Pod rootem se běžně nepracuje. Vytvoř si uživatele a přidej ho do skupiny `wheel`:

```bash
useradd -m -G wheel jmeno
passwd jmeno
```

## sudo

Povol skupině `wheel` používat `sudo`:

```bash
EDITOR=nano visudo
```

Najdi a odkomentuj řádek:

```text
%wheel ALL=(ALL:ALL) ALL
```

> [!TIP]
> `visudo` před uložením zkontroluje syntaxi. Soubor `/etc/sudoers` proto nikdy needituj přímo.

Odhlas se (`exit`) a přihlas se jako nový uživatel. Ověř:

```bash
sudo whoami
```

Má vypsat `root`.

## Aktualizace

```bash
sudo pacman -Syu
```

Více v návodu [Pacman a správa balíčků]({{< relref "pacman" >}}).

## Rychlejší zrcadla

Nástroj `reflector` vybere rychlá zrcadla:

```bash
sudo pacman -S reflector
sudo reflector --country CZ,DE --protocol https --latest 10 --sort rate --save /etc/pacman.d/mirrorlist
```

## Síť

Pokud jsi při instalaci povolil NetworkManager, síť už běží. Wi‑Fi připojíš:

```bash
nmcli device wifi list
nmcli device wifi connect "Nazev-site" password "heslo"
```

Více v návodu [Síť a internet]({{< relref "sit" >}}).

## Údržba SSD

Pravidelný TRIM pro SSD (časovač je součástí `util-linux`):

```bash
sudo systemctl enable --now fstrim.timer
```

## Užitečné balíčky

```bash
sudo pacman -S base-devel git bash-completion man-pages htop
```

- `base-devel` – potřebuješ pro [AUR]({{< relref "aur-a-yay" >}}).
- `bash-completion` – doplňování tabulátorem i pro parametry příkazů.
- `man-pages` – manuálové stránky (`man-db` už máš z instalace).

## Co dál

- [Jádro a ovladače]({{< relref "jadro-a-ovladace" >}})
- [Grafická prostředí]({{< relref "graficka-prostredi" >}})
- [Zvuk]({{< relref "zvuk" >}})
- [Zabezpečení systému]({{< relref "zabezpeceni" >}})
