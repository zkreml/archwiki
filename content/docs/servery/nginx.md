---
title: "Nginx"
weight: 5
---

Nginx je webový server. Hodí se pro statické weby a jako reverzní proxy před aplikacemi (třeba v [Dockeru]({{< relref "docker" >}})).

## Instalace

```bash
sudo pacman -S nginx
sudo systemctl enable --now nginx
```

Výchozí stránka běží na `http://adresa-serveru/`.

Na Archu je celá konfigurace v `/etc/nginx/nginx.conf`. Složky `sites-available` a `sites-enabled` tu nejsou. Weby si dáme do samostatných souborů.

## Příprava: konfigurace po souborech

V `/etc/nginx/nginx.conf` uvnitř bloku `http { … }` přidej řádek:

```nginx {filename="/etc/nginx/nginx.conf"}
http {
    # … původní nastavení …
    include /etc/nginx/conf.d/*.conf;
}
```

```bash
sudo mkdir -p /etc/nginx/conf.d
```

## Statický web

Soubory webu dej do `/srv/http/muj-web/`:

```bash
sudo mkdir -p /srv/http/muj-web
echo "Funguje" | sudo tee /srv/http/muj-web/index.html
```

```nginx {filename="/etc/nginx/conf.d/muj-web.conf"}
server {
    listen 80;
    listen [::]:80;
    server_name web.example.com;

    root /srv/http/muj-web;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Kontrola a načtení:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

> [!TIP]
> `nginx -t` spouštěj po každé změně. Chybná konfigurace se pak nenačte a web poběží dál se starou.

## Reverzní proxy

Aplikace běží na `127.0.0.1:3000` a Nginx ji zpřístupní na doméně:

```nginx {filename="/etc/nginx/conf.d/aplikace.conf"}
server {
    listen 80;
    listen [::]:80;
    server_name app.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Pro aplikace s WebSockety (chaty, živé aktualizace) přidej do `location`:

```nginx
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
```

## HTTPS s Let's Encrypt

```bash
sudo pacman -S certbot certbot-nginx
sudo certbot --nginx -d web.example.com
```

Certbot upraví konfiguraci webu a přidá certifikát.

Certifikát platí 90 dní. Automatické obnovování přes [systemd timer]({{< relref "systemd#plánované-úlohy-timer" >}}):

```ini {filename="/etc/systemd/system/certbot-renew.service"}
[Unit]
Description=Obnovení certifikátů Let's Encrypt

[Service]
Type=oneshot
ExecStart=/usr/bin/certbot renew --quiet
```

```ini {filename="/etc/systemd/system/certbot-renew.timer"}
[Unit]
Description=Dvakrát denně zkusit obnovit certifikáty

[Timer]
OnCalendar=*-*-* 00,12:00:00
RandomizedDelaySec=1h
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now certbot-renew.timer
sudo certbot renew --dry-run
```

> [!WARNING] Neověřeno
> Neověřil jsem, jestli balíček `certbot` na Archu nepřináší vlastní časovač. Zkontroluj `systemctl list-timers` a `pacman -Ql certbot | grep systemd`, ať neběží dva.

Port 80 a 443 musí být otevřené ve [firewallu]({{< relref "firewall" >}}).

## Logy

```bash
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
journalctl -u nginx
```

## Související

- [Docker]({{< relref "docker" >}})
- [Firewall]({{< relref "firewall" >}})
- [Monitoring]({{< relref "monitoring" >}})
