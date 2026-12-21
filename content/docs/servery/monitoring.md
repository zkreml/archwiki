---
title: "Monitoring"
weight: 8
---

Monitoring = vědět o problému dřív než uživatelé. Začni jednoduchými příkazy a pravidelnou kontrolou. Složitější nástroje přidej, až je budeš opravdu potřebovat.

## Rychlá kontrola serveru

| Co | Příkaz |
| :-- | :-- |
| Zátěž a jak dlouho běží | `uptime` |
| Paměť | `free -h` |
| Místo na discích | `df -h` |
| Co zabírá místo | `sudo ncdu /` |
| Procesy | `btop` nebo `htop` |
| Služby, které selhaly | `systemctl --failed` |
| Chyby od posledního startu | `journalctl -p err -b` |
| Otevřené porty | `sudo ss -tulpn` |
| Přihlášení uživatelé | `who` |
| Poslední přihlášení | `last -n 20` |

## Stav disků (SMART)

```bash
sudo pacman -S smartmontools
sudo smartctl -H /dev/sda
sudo smartctl -a /dev/nvme0
```

Průběžné hlídání a test jednou týdně:

```bash
sudo systemctl enable --now smartd
```

## Upozornění, když služba spadne

Systemd umí při selhání služby spustit jinou službu. Příklad: poslat zprávu do Matrixu nebo na e‑mail vlastním skriptem.

```ini {filename="/etc/systemd/system/upozorneni@.service"}
[Unit]
Description=Upozornění na selhání %i

[Service]
Type=oneshot
ExecStart=/usr/local/bin/upozorneni.sh %i
```

Ke službě, kterou chceš hlídat, přidej přes `sudo systemctl edit nginx`:

```ini
[Unit]
OnFailure=upozorneni@%n.service
```

Skript `/usr/local/bin/upozorneni.sh` dostane jméno služby jako první parametr a pošle zprávu, jak potřebuješ (`curl` na webhook, `mail` …).

> [!NOTE]
> Stejně můžeš hlídat i [zálohy]({{< relref "zalohovani" >}}): přidej `OnFailure=` do `zaloha.service`.

## Hlídání dostupnosti zvenku

Kontrola z jiného stroje odhalí i výpadek celého serveru. Jednoduchá self-hosted možnost je **Uptime Kuma** (běží v [Dockeru]({{< relref "docker" >}}), webové rozhraní, upozornění do Matrixu, e‑mailu a dalších služeb). Instalace podle [oficiálního README](https://github.com/louislam/uptime-kuma).

> [!TIP]
> Uptime Kuma spusť na **jiném** stroji, než který hlídá.

## Grafy a metriky

Pro dlouhodobé grafy (CPU, paměť, disky, síť) se používá:

| Nástroj | Balíček | Poznámka |
| :-- | :-- | :-- |
| Prometheus | `prometheus` | Sbírá a ukládá metriky |
| Node exporter | `prometheus-node-exporter` | Poskytuje metriky serveru pro Prometheus |
| Grafana | `grafana` | Grafy a dashboardy |

Na jeden malý server je to často zbytečně složité. Začni s příkazy výše a upozorněním při selhání.

## Související

- [Systemd]({{< relref "systemd" >}}) – logy a služby
- [Řešení problémů]({{< relref "../navody/reseni-problemu" >}})
- [Užitečné příkazy]({{< relref "../navody/uzitecne-prikazy" >}})
