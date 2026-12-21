---
title: "Zabezpečení systému"
weight: 9
---

Základ bezpečnosti je jednoduchý: aktualizovaný systém, silná hesla, nic zbytečně otevřeného do sítě.

## 1. Pravidelně aktualizuj

```bash
sudo pacman -Syu
```

Na Archu je aktualizace nejdůležitější ochrana. Před aktualizací se podívej na [novinky na archlinux.org](https://archlinux.org/news/). Občas je potřeba ruční zásah.

Seznam známých zranitelností v nainstalovaných balíčcích:

```bash
sudo pacman -S arch-audit
arch-audit
```

## 2. Nepracuj jako root

Používej běžného uživatele a `sudo`, viz [První nastavení]({{< relref "prvni-nastaveni" >}}).

Zamknutí přímého přihlášení roota heslem (sudo pak musí fungovat!):

```bash
sudo passwd -l root
```

> [!CAUTION]
> Před zamknutím ověř, že `sudo whoami` vypíše `root`. Jinak se k administraci nedostaneš a budeš potřebovat instalační USB.

## 3. Firewall

Na desktopu stačí zakázat všechna příchozí spojení:

```bash
sudo pacman -S ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo systemctl enable --now ufw
```

Podrobnosti v návodu [Firewall]({{< relref "../servery/firewall" >}}).

## 4. Zbytečné služby

Co poslouchá na síti:

```bash
sudo ss -tulpn
```

Co je povolené po startu:

```bash
systemctl list-unit-files --state=enabled
```

Co nepotřebuješ, vypni:

```bash
sudo systemctl disable --now nazev.service
```

## 5. SSH

Pokud máš na počítači SSH server, používej klíče a zakaž přihlášení heslem. Návod: [SSH]({{< relref "../servery/ssh" >}}).

## 6. Šifrování disku

U notebooku je dobré šifrovat disk (LUKS). Nastavuje se při instalaci, dodatečně je to složitější.

> [!NOTE]
> Šifrování disku zatím v této wiki nemáme. Do té doby viz ArchWiki: [dm-crypt/Encrypting an entire system](https://wiki.archlinux.org/title/Dm-crypt/Encrypting_an_entire_system). Chceš návod napsat? [Jak přispět]({{< relref "../jak-prispet" >}}).

## 7. AUR s rozmyslem

Balíčky z AUR si před instalací prohlédni. Viz [AUR a yay]({{< relref "aur-a-yay" >}}).

## 8. Zálohy

Zabezpečení je i to, že o data nepřijdeš. [Zálohování]({{< relref "zalohovani" >}}).

## Kontrolní seznam

- [ ] Systém aktualizovaný
- [ ] Běžný uživatel se `sudo`, root nepoužívám
- [ ] Firewall zapnutý
- [ ] Žádné zbytečné služby v `ss -tulpn`
- [ ] SSH jen s klíčem
- [ ] Zálohy fungují a umím je obnovit
