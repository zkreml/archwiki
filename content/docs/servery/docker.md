---
title: "Docker"
weight: 6
---

Docker spouští aplikace v kontejnerech. Každá aplikace má svoje knihovny a nemíchá se se systémem.

## Instalace

```bash
sudo pacman -S docker docker-compose
sudo systemctl enable --now docker.service
```

Balíček `docker-compose` přidává příkaz `docker compose`.

Ověření:

```bash
sudo docker run --rm hello-world
```

### Docker bez sudo

```bash
sudo usermod -aG docker $USER
```

Pak se odhlas a znovu přihlas.

> [!WARNING]
> Členství ve skupině `docker` je prakticky stejné jako práva roota. Přidávej do ní jen důvěryhodné uživatele.

## Základní příkazy

| Co chceš udělat | Příkaz |
| :-- | :-- |
| Běžící kontejnery | `docker ps` |
| Všechny kontejnery | `docker ps -a` |
| Log kontejneru | `docker logs -f nazev` |
| Příkaz uvnitř kontejneru | `docker exec -it nazev sh` |
| Zastavit / spustit | `docker stop nazev` / `docker start nazev` |
| Stažené obrazy | `docker images` |
| Úklid nepoužívaných dat | `docker system prune` |
| Kolik místa Docker zabírá | `docker system df` |

## Docker Compose

Aplikace popsaná v souboru je přehlednější a snadno se zálohuje. Příklad pro jednoduchý web:

```yaml {filename="/srv/docker/web/compose.yaml"}
services:
  web:
    image: nginx:stable
    restart: unless-stopped
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
```

```bash
cd /srv/docker/web
docker compose up -d
docker compose ps
docker compose logs -f
```

Aktualizace na nové verze obrazů:

```bash
docker compose pull
docker compose up -d
```

Zastavení a odstranění kontejnerů (data ve `volumes` zůstanou):

```bash
docker compose down
```

## Bezpečnost

- Porty publikuj na `127.0.0.1` a ven je pusť přes [Nginx]({{< relref "nginx#reverzní-proxy" >}}). Publikované porty totiž [obcházejí ufw]({{< relref "firewall#docker-a-firewall" >}}).
- Používej oficiální nebo ověřené obrazy a konkrétní verze (tagy), ne jen `latest`.
- Data kontejnerů zálohuj: složky ve `volumes` a soubory `compose.yaml`. Viz [Zálohování serveru]({{< relref "zalohovani" >}}).

## Kde Docker ukládá data

Obrazy, kontejnery a pojmenované svazky jsou v `/var/lib/docker/`. Když dochází místo na disku, podívej se nejdřív sem:

```bash
sudo du -sh /var/lib/docker
docker system df
```

## Související

- [Nginx]({{< relref "nginx" >}})
- [Firewall]({{< relref "firewall" >}})
- [Monitoring]({{< relref "monitoring" >}})
