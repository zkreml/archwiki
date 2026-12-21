---
title: "Firewall"
weight: 4
---

Firewall určuje, kdo se smí připojit k tvému počítači nebo serveru. Nejjednodušší je **ufw**. Pro pokročilé je tu přímo **nftables**.

> [!CAUTION]
> Na vzdáleném serveru **nejdřív povol SSH**, teprve pak zapni firewall. Jinak se odřízneš.

## ufw

```bash
sudo pacman -S ufw
```

Základní pravidla:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw enable
sudo systemctl enable --now ufw
```

Stav a pravidla:

```bash
sudo ufw status verbose
sudo ufw status numbered
```

### Časté příklady

| Co povolit | Příkaz |
| :-- | :-- |
| SSH | `sudo ufw allow 22/tcp` |
| SSH s omezením opakovaných pokusů | `sudo ufw limit 22/tcp` |
| Web (HTTP a HTTPS) | `sudo ufw allow 80/tcp` a `sudo ufw allow 443/tcp` |
| Port jen z místní sítě | `sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp` |
| Jednu IP adresu | `sudo ufw allow from 203.0.113.5` |

Smazání pravidla podle čísla z `ufw status numbered`:

```bash
sudo ufw delete 3
```

Vypnutí:

```bash
sudo ufw disable
```

## nftables

ufw je jen nadstavba. Pokud chceš pravidla psát přímo:

```bash
sudo pacman -S nftables
```

Jednoduchý firewall pro server s SSH a webem:

```text {filename="/etc/nftables.conf"}
#!/usr/bin/nft -f
flush ruleset

table inet filter {
  chain input {
    type filter hook input priority filter; policy drop;

    ct state established,related accept
    ct state invalid drop
    iif "lo" accept
    meta l4proto { icmp, ipv6-icmp } accept

    tcp dport { 22, 80, 443 } accept
  }
  chain forward {
    type filter hook forward priority filter; policy drop;
  }
  chain output {
    type filter hook output priority filter; policy accept;
  }
}
```

Kontrola a zapnutí:

```bash
sudo nft -c -f /etc/nftables.conf
sudo systemctl enable --now nftables
sudo nft list ruleset
```

> [!WARNING]
> ufw a vlastní `nftables.conf` nepoužívej najednou. Vyber si jedno.

## Docker a firewall

Docker si sám přidává pravidla. Podle [dokumentace Dockeru](https://docs.docker.com/engine/network/packet-filtering-firewalls/) porty publikované kontejnerem (`-p 8080:80`) **obcházejí pravidla ufw**. Vlastní omezení pro kontejnery se podle dokumentace přidávají do řetězce `DOCKER-USER`.

Nejjednodušší ochrana: publikuj porty jen na localhost a ven je pusť přes [Nginx]({{< relref "nginx" >}}):

```bash
docker run -p 127.0.0.1:8080:80 nginx
```

## Související

- [SSH]({{< relref "ssh" >}})
- [Docker]({{< relref "docker" >}})
- [Zabezpečení systému]({{< relref "../arch-linux/zabezpeceni" >}})
