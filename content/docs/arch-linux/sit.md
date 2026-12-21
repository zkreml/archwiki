---
title: "Síť a internet"
weight: 7
---

Na desktopu síť nejčastěji spravuje **NetworkManager**. Ovládá se z grafického prostředí nebo z terminálu příkazem `nmcli`.

## Instalace a spuštění

Pokud jsi ho nenainstaloval už při [instalaci]({{< relref "instalace" >}}):

```bash
sudo pacman -S networkmanager
sudo systemctl enable --now NetworkManager
```

> [!WARNING]
> Nespouštěj zároveň víc správců sítě (NetworkManager, systemd-networkd, iwd jako samostatnou službu, dhcpcd). Budou si překážet.

## Wi‑Fi z terminálu

```bash
nmcli device wifi list
nmcli device wifi connect "Nazev-site" password "heslo"
```

Uložená připojení:

```bash
nmcli connection show
```

Odpojení a smazání uloženého připojení:

```bash
nmcli connection down "Nazev-site"
nmcli connection delete "Nazev-site"
```

Textové menu (pohodlnější než `nmcli`):

```bash
nmtui
```

## Stav sítě

| Co zjistit | Příkaz |
| :-- | :-- |
| Rozhraní a IP adresy | `ip address` |
| Výchozí brána | `ip route` |
| Stav zařízení v NetworkManageru | `nmcli device status` |
| Dostupnost serveru | `ping -c 3 archlinux.org` |
| Překlad jména na IP (DNS) | `resolvectl query archlinux.org` |
| Otevřené porty a spojení | `ss -tulpn` |

> [!NOTE]
> `resolvectl` funguje, jen když běží `systemd-resolved`. Jinak použij `drill archlinux.org` z balíčku `ldns` nebo `dig` z balíčku `bind`.

## Statická IP adresa

```bash
nmcli connection modify "Nazev-pripojeni" \
  ipv4.method manual \
  ipv4.addresses 192.168.1.50/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns "192.168.1.1"
nmcli connection up "Nazev-pripojeni"
```

Zpět na automatické nastavení (DHCP):

```bash
nmcli connection modify "Nazev-pripojeni" ipv4.method auto ipv4.addresses "" ipv4.gateway "" ipv4.dns ""
nmcli connection up "Nazev-pripojeni"
```

## Název počítače

```bash
hostnamectl hostname muj-arch
```

## VPN

NetworkManager umí VPN přes pluginy:

| VPN | Balíček |
| :-- | :-- |
| WireGuard | podpora je přímo v NetworkManageru |
| OpenVPN | `networkmanager-openvpn` |

WireGuard konfiguraci ze souboru naimportuješ:

```bash
nmcli connection import type wireguard file /cesta/wg0.conf
```

## Související

- [Firewall]({{< relref "../servery/firewall" >}})
- [SSH]({{< relref "../servery/ssh" >}})
- [Řešení problémů]({{< relref "../navody/reseni-problemu" >}})
