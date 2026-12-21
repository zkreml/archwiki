---
title: "Užitečné příkazy"
weight: 3
---

Tahák na nejčastější příkazy. Podrobnosti vždy v `man prikaz` nebo `tldr prikaz`.

## Systém

| Co | Příkaz |
| :-- | :-- |
| Verze jádra | `uname -r` |
| Informace o systému | `hostnamectl` |
| Jak dlouho běží | `uptime` |
| Procesor | `lscpu` |
| Paměť | `free -h` |
| PCI zařízení (grafika, síť) | `lspci -k` |
| USB zařízení | `lsusb` (balíček `usbutils`) |
| Disky a oddíly | `lsblk -f` |
| Místo na discích | `df -h` |
| Velikost složky | `du -sh slozka` |

## Balíčky

| Co | Příkaz |
| :-- | :-- |
| Aktualizace | `sudo pacman -Syu` |
| Ručně nainstalované balíčky | `pacman -Qe` |
| Balíčky z AUR a jiné cizí | `pacman -Qm` |
| Osiřelé balíčky | `pacman -Qdt` |
| Kontrola souborů balíčků | `sudo pacman -Qkk 2>/dev/null \| grep -v " 0 altered"` |
| Poslední akce pacmanu | `tail -n 30 /var/log/pacman.log` |

Více v návodu [Pacman]({{< relref "../arch-linux/pacman" >}}).

## Služby a logy

| Co | Příkaz |
| :-- | :-- |
| Stav služby | `systemctl status sluzba` |
| Selhané služby | `systemctl --failed` |
| Log služby živě | `journalctl -u sluzba -f` |
| Chyby od startu | `journalctl -p err -b` |
| Naplánované timery | `systemctl list-timers` |
| Doba startu systému | `systemd-analyze blame` |

Více v návodu [Systemd]({{< relref "../servery/systemd" >}}).

## Soubory

| Co | Příkaz |
| :-- | :-- |
| Najít soubor podle jména | `find / -name "*.conf" 2>/dev/null` |
| Najít text v souborech | `grep -rn "text" /etc` |
| Sbalit složku | `tar -czf archiv.tar.gz slozka/` |
| Rozbalit | `tar -xf archiv.tar.gz` |
| Kopírovat s průběhem | `rsync -ah --info=progress2 zdroj/ cil/` |
| Oprávnění a vlastník | `ls -l soubor` |
| Změnit vlastníka | `sudo chown uzivatel:skupina soubor` |
| Kontrolní součet | `sha256sum soubor` |

## Síť

| Co | Příkaz |
| :-- | :-- |
| IP adresy | `ip -brief address` |
| Výchozí brána | `ip route` |
| Otevřené porty | `sudo ss -tulpn` |
| Test spojení | `ping -c 3 archlinux.org` |
| Stáhnout soubor | `curl -LO https://adresa/soubor` |
| HTTP hlavičky | `curl -I https://archlinux.org` |

## Procesy

| Co | Příkaz |
| :-- | :-- |
| Přehled procesů | `btop` / `htop` |
| Najít proces | `pgrep -a nazev` |
| Ukončit proces | `kill PID` |
| Ukončit podle jména | `pkill nazev` |
| Co drží soubor / port | `sudo fuser -v /cesta` (balíček `psmisc`) |

## Užitečné triky v Bashi

| Co | Zápis |
| :-- | :-- |
| Zopakovat poslední příkaz se sudo | `sudo !!` |
| Poslední argument předchozího příkazu | `!$` nebo `Alt` + `.` |
| Vrátit se do předchozí složky | `cd -` |
| Hledat v historii | `Ctrl` + `R` |
| Vymazat obrazovku | `Ctrl` + `L` |
| Přerušit příkaz | `Ctrl` + `C` |

## Související

- [Terminálové nástroje]({{< relref "../software/terminalove-nastroje" >}})
- [Řešení problémů]({{< relref "reseni-problemu" >}})
