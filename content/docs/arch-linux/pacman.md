---
title: "Pacman a správa balíčků"
linkTitle: "Pacman"
weight: 3
---

Pacman je správce balíčků Arch Linuxu. Instaluje, aktualizuje a odebírá programy. Tady najdeš příkazy, které budeš potřebovat nejčastěji.

> [!NOTE]
> Příkazy, které mění systém, spouštíš přes `sudo`. Dotazy (vyhledání, informace) fungují i bez něj.

## Rychlý přehled

| Co chceš udělat | Arch Linux | Ubuntu / Debian |
| :-- | :-- | :-- |
| Aktualizovat celý systém | `sudo pacman -Syu` | `sudo apt update && sudo apt upgrade` |
| Nainstalovat balíček | `sudo pacman -S balicek` | `sudo apt install balicek` |
| Odebrat balíček i nepotřebné závislosti | `sudo pacman -Rs balicek` | `sudo apt remove balicek && sudo apt autoremove` |
| Hledat v repozitářích | `pacman -Ss slovo` | `apt search slovo` |
| Informace o balíčku | `pacman -Si balicek` | `apt show balicek` |
| Soubory nainstalovaného balíčku | `pacman -Ql balicek` | `dpkg -L balicek` |
| Komu patří soubor | `pacman -Qo /cesta/k/souboru` | `dpkg -S /cesta/k/souboru` |

## Aktualizace systému

```bash
sudo pacman -Syu
```

- `-S` pracuje s repozitáři (sync).
- `-y` stáhne aktuální seznam balíčků.
- `-u` aktualizuje všechny zastaralé balíčky.

Pacman vypíše, co se bude měnit, a čeká na potvrzení.

> [!CAUTION]
> Nikdy nespouštěj jen `pacman -Sy balicek`. Stáhneš nový seznam balíčků, ale zbytek systému zůstane starý. Takové „částečné aktualizaci“ Arch Linux nepodporuje a může rozbít knihovny. Nový balíček instaluj buď po `pacman -Syu`, nebo rovnou: `sudo pacman -Syu balicek`.

## Instalace balíčku

```bash
sudo pacman -S htop
```

Víc balíčků najednou:

```bash
sudo pacman -S htop git rsync
```

## Odebrání balíčku

{{< tabs >}}
{{< tab name="Jen balíček" >}}
```bash
sudo pacman -R htop
```
Závislosti, které balíček přinesl, v systému zůstanou.
{{< /tab >}}
{{< tab name="I se závislostmi" >}}
```bash
sudo pacman -Rs htop
```
Odebere i závislosti, které nic jiného nepotřebuje a které jsi neinstaloval ručně. **Tohle je nejčastější volba.**
{{< /tab >}}
{{< tab name="Bez záloh konfigurace" >}}
```bash
sudo pacman -Rns htop
```
`-n` navíc smaže změněné konfigurační soubory. Bez něj je pacman uloží s příponou `.pacsave`.
{{< /tab >}}
{{< /tabs >}}

## Hledání a informace

Hledat v repozitářích:

```bash
pacman -Ss editor
```

Hledat mezi nainstalovanými balíčky:

```bash
pacman -Qs editor
```

Podrobnosti o nainstalovaném balíčku:

```bash
pacman -Qi htop
```

Který balíček vlastní daný soubor:

```bash
pacman -Qo /usr/bin/ls
```

## Osiřelé balíčky

Osiřelé balíčky se nainstalovaly jako závislost, ale už je nic nepotřebuje.

Vypsat je:

```bash
pacman -Qdt
```

Odebrat je:

```bash
sudo pacman -Rns $(pacman -Qdtq)
```

> [!WARNING]
> Před odebráním si seznam projdi. Když je seznam prázdný, druhý příkaz skončí chybou. To je v pořádku.

## Čištění cache balíčků

Pacman si stažené balíčky ukládá do `/var/cache/pacman/pkg/`. Časem tam zabírají hodně místa.

Doporučený způsob je `paccache` z balíčku `pacman-contrib`. Ponechá poslední 3 verze každého balíčku, takže se můžeš vrátit k předchozí verzi:

```bash
sudo pacman -S pacman-contrib
sudo paccache -r
```

Pacman sám umí smazat balíčky, které už nejsou nainstalované:

```bash
sudo pacman -Sc
```

## Užitečné nastavení `/etc/pacman.conf`

V sekci `[options]` odkomentuj (smaž `#` na začátku řádku):

```ini {filename="/etc/pacman.conf"}
[options]
Color
VerbosePkgLists
ParallelDownloads = 5
```

- `Color` – barevný výstup v terminálu.
- `VerbosePkgLists` – při aktualizaci tabulka s verzemi a velikostí.
- `ParallelDownloads` – kolik balíčků se stahuje najednou.

## Soubory `.pacnew`

Když balíček přinese novou verzi konfiguračního souboru, který jsi upravil, pacman tvůj soubor nepřepíše. Novou verzi uloží vedle s příponou `.pacnew`. Najdeš je a porovnáš nástrojem `pacdiff` (také z `pacman-contrib`):

```bash
sudo pacdiff
```

> [!WARNING] Neověřeno
> `pacdiff` ve výchozím stavu používá `vim -d` pro porovnání. Jiný nástroj nastavíš proměnnou `DIFFPROG`, např. `sudo DIFFPROG=meld pacdiff`. Ověř v `man pacdiff`.

## Související návody

- [AUR a yay]({{< relref "aur-a-yay" >}}) – balíčky, které nejsou v oficiálních repozitářích.
- [Zálohování]({{< relref "zalohovani" >}}) – než uděláš velkou aktualizaci.
- [Řešení problémů]({{< relref "../navody/reseni-problemu" >}})
- ArchWiki: [pacman](https://wiki.archlinux.org/title/Pacman) (anglicky)
- Manuálové stránky: `man pacman`, `man pacman.conf`
