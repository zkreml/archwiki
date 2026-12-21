---
title: "Tipy od komunity"
weight: 4
---

Drobnosti, které se osvědčily. Máš vlastní tip? Přidej ho na konec stránky přes [Jak přispět]({{< relref "../jak-prispet" >}}). Jeden tip = krátký nadpis, jedna dvě věty a příkaz.

## Přehled dostupných aktualizací bez instalace

```bash
sudo pacman -S pacman-contrib
checkupdates
```

Nezpůsobí částečnou aktualizaci, databáze stahuje do dočasné složky.

## Barevný pacman a paralelní stahování

V `/etc/pacman.conf` odkomentuj `Color` a `ParallelDownloads`. Detaily v návodu [Pacman]({{< relref "../arch-linux/pacman#užitečné-nastavení-etcpacmanconf" >}}).

## Automatický úklid cache pacmanu

Časovač z `pacman-contrib` jednou týdně spustí `paccache -r`:

```bash
sudo systemctl enable --now paccache.timer
```

## Seznam balíčků pro reinstalaci

```bash
pacman -Qqen > balicky.txt
```

Na novém systému:

```bash
sudo pacman -S --needed - < balicky.txt
```

## Které balíčky jsou největší

```bash
sudo pacman -S expac
expac -H M '%m\t%n' | sort -h | tail -n 20
```

## Proč je balíček nainstalovaný

```bash
pactree -r nazev-balicku
```

Ukáže, které balíčky ho potřebují (`pactree` je v `pacman-contrib`).

## Novinky Arch Linuxu v terminálu

Před velkou aktualizací se vyplatí přečíst [novinky](https://archlinux.org/news/). Zdroj RSS: `https://archlinux.org/feeds/news/`.

## Rychlé hledání manuálových stránek

```bash
man -k firewall
```

Vypíše manuálové stránky, které v popisu obsahují dané slovo. Když nic nenajde, aktualizuj databázi: `sudo mandb`.

## Omezení velikosti logů

Viz [Systemd → Logy]({{< relref "../servery/systemd#logy-journalctl" >}}).

## Související

- [Užitečné příkazy]({{< relref "uzitecne-prikazy" >}})
- [Terminálové nástroje]({{< relref "../software/terminalove-nastroje" >}})
