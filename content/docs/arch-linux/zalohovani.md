---
title: "Zálohování"
weight: 10
---

Záloha, kterou jsi nikdy neobnovil, není záloha. Tady jsou dva jednoduché způsoby: `rsync` na externí disk a šifrované zálohy s historií přes `borg`.

## Co zálohovat

- `/home/uzivatel` – tvoje data a nastavení programů.
- `/etc` – konfigurace systému.
- Seznam nainstalovaných balíčků:

  ```bash
  pacman -Qqen > ~/balicky-repo.txt
  pacman -Qqem > ~/balicky-aur.txt
  ```

  `-e` = ručně nainstalované, `-n` = z oficiálních repozitářů, `-m` = ostatní (AUR).

Systém samotný nemusíš zálohovat. Přeinstaluješ ho a balíčky vrátíš:

```bash
sudo pacman -S --needed - < ~/balicky-repo.txt
```

## Rychlá kopie přes rsync

Externí disk připojený např. v `/run/media/uzivatel/ZALOHA`:

```bash
sudo pacman -S rsync
rsync -aAXv --delete ~/ /run/media/uzivatel/ZALOHA/home/
```

- `-a` zachová práva, časy, odkazy.
- `-A -X` zachová ACL a rozšířené atributy.
- `--delete` smaže v záloze to, co jsi smazal ty.

> [!WARNING]
> S `--delete` záloha kopíruje i tvoje chyby. Smažeš omylem soubor → po další záloze zmizí i ze zálohy. Pro historii verzí použij borg.

Před prvním spuštěním si vyzkoušej nanečisto (`-n`):

```bash
rsync -aAXvn --delete ~/ /run/media/uzivatel/ZALOHA/home/
```

## Šifrované zálohy s historií: borg

```bash
sudo pacman -S borg
```

Vytvoření repozitáře na externím disku (zeptá se na heslo, **nezapomeň ho**):

```bash
borg init --encryption=repokey /run/media/uzivatel/ZALOHA/borg
```

Záloha domovské složky:

```bash
borg create --stats --progress \
  /run/media/uzivatel/ZALOHA/borg::{hostname}-{now} \
  ~ \
  --exclude ~/.cache
```

Seznam záloh:

```bash
borg list /run/media/uzivatel/ZALOHA/borg
```

Obnova (rozbalí do aktuální složky):

```bash
mkdir ~/obnova && cd ~/obnova
borg extract /run/media/uzivatel/ZALOHA/borg::nazev-zalohy
```

Úklid starých záloh – ponechat 7 denních, 4 týdenní, 6 měsíčních:

```bash
borg prune --keep-daily 7 --keep-weekly 4 --keep-monthly 6 /run/media/uzivatel/ZALOHA/borg
borg compact /run/media/uzivatel/ZALOHA/borg
```

> [!IMPORTANT]
> Při `repokey` je klíč uložený v repozitáři a chráněný heslem. Exportuj si ho jinam: `borg key export /cesta/k/repo ~/borg-klic.txt`.

> [!WARNING] Neověřeno
> Příkazy jsou pro borg 1.x. Borg 2 mění některé příkazy (např. vytvoření repozitáře). Verzi zjistíš `borg --version`.

## Pravidlo 3‑2‑1

- **3** kopie dat,
- na **2** různých médiích,
- **1** mimo domov (jiný byt, server, cloud se šifrováním).

## Související

- [Zálohování serveru]({{< relref "../servery/zalohovani" >}}) – automatické zálohy přes restic a systemd timer.
- [Zabezpečení systému]({{< relref "zabezpeceni" >}})
