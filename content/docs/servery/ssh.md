---
title: "SSH"
weight: 2
---

SSH slouží k bezpečnému vzdálenému přihlášení. Na serveru běží služba `sshd`, na tvém počítači klient `ssh`. Obojí je v balíčku `openssh`.

## Instalace serveru

```bash
sudo pacman -S openssh
sudo systemctl enable --now sshd
```

## Přihlášení klíčem

Na **svém počítači** vytvoř klíč (stačí jednou):

```bash
ssh-keygen -t ed25519 -C "jmeno@pocitac"
```

Klíč nahraj na server:

```bash
ssh-copy-id uzivatel@server
```

Vyzkoušej přihlášení. Nesmí se ptát na heslo uživatele (jen na heslo ke klíči, pokud jsi ho nastavil):

```bash
ssh uzivatel@server
```

## Zabezpečení serveru

Nastavení dej do samostatného souboru, ať ti ho aktualizace nepřepíše:

```text {filename="/etc/ssh/sshd_config.d/10-zabezpeceni.conf"}
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

> [!CAUTION]
> Než zakážeš hesla, **ověř, že přihlášení klíčem funguje**. Nech si otevřené jedno SSH spojení, dokud nové nastavení nevyzkoušíš v druhém okně.

Ověř, že `sshd_config` složku `sshd_config.d` načítá:

```bash
grep -i "^Include" /etc/ssh/sshd_config
```

Má vypsat `Include /etc/ssh/sshd_config.d/*.conf`. Pokud řádek chybí, přidej ho na začátek `/etc/ssh/sshd_config`.

Kontrola syntaxe a výpis platného nastavení:

```bash
sudo sshd -t
sudo sshd -T | grep -E "passwordauthentication|permitrootlogin"
```

Načtení nové konfigurace:

```bash
sudo systemctl reload sshd
```

## Klientská konfigurace

Aby sis nemusel pamatovat adresy a porty. Na svém počítači:

```text {filename="~/.ssh/config"}
Host muj-server
    HostName server.example.com
    User uzivatel
    Port 22
    IdentityFile ~/.ssh/id_ed25519
```

Pak stačí:

```bash
ssh muj-server
```

## Kopírování souborů

```bash
scp soubor.txt muj-server:/home/uzivatel/
rsync -avz slozka/ muj-server:/home/uzivatel/slozka/
```

## Ochrana proti hádání hesel

S vypnutými hesly je útok hrubou silou neúspěšný. Pokud chceš útočníky i blokovat, použij `fail2ban`:

```bash
sudo pacman -S fail2ban
```

```ini {filename="/etc/fail2ban/jail.local"}
[sshd]
enabled = true
backend = systemd
```

```bash
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

> [!WARNING] Neověřeno
> Výchozí nastavení fail2ban na Archu (akce firewallu, backend) jsem neověřil. Po zapnutí zkontroluj `fail2ban-client status sshd` a log `journalctl -u fail2ban`.

## Související

- [Firewall]({{< relref "firewall" >}}) – povolit port SSH
- [Arch Linux na serveru]({{< relref "arch-na-serveru" >}})
- [Systemd]({{< relref "systemd" >}})
