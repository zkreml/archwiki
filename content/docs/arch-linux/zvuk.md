---
title: "Zvuk"
weight: 8
---

Moderní Arch používá pro zvuk **PipeWire**. Nahrazuje PulseAudio i JACK a programy psané pro ně fungují dál.

## Instalace

```bash
sudo pacman -S pipewire pipewire-pulse pipewire-alsa wireplumber
```

KDE Plasma a GNOME si PipeWire obvykle nainstalují samy jako závislost.

Služby se spouštějí automaticky po přihlášení uživatele. Kontrola:

```bash
systemctl --user status pipewire pipewire-pulse wireplumber
```

Ověření, že programy mluví s PipeWire:

```bash
pactl info | grep "Server Name"
```

Má tam být něco jako `PulseAudio (on PipeWire …)`. Příkaz `pactl` je v balíčku `libpulse`.

## Ovládání hlasitosti

Grafický mixér (funguje v libovolném prostředí):

```bash
sudo pacman -S pavucontrol
```

Z terminálu přes WirePlumber:

```bash
wpctl status
wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%+
wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%-
wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle
```

Výchozí výstup přepneš podle ID z `wpctl status`:

```bash
wpctl set-default 52
```

## Notebooky bez zvuku

Novější notebooky (hlavně Intel) potřebují firmware Sound Open Firmware:

```bash
sudo pacman -S sof-firmware
reboot
```

Mixér ALSA (hledej ztlumené kanály, mají `MM`, odtlumíš klávesou `M`):

```bash
sudo pacman -S alsa-utils
alsamixer
```

## Bluetooth sluchátka

```bash
sudo pacman -S bluez bluez-utils
sudo systemctl enable --now bluetooth
```

Spárování v terminálu:

```bash
bluetoothctl
[bluetooth]# power on
[bluetooth]# scan on
[bluetooth]# pair XX:XX:XX:XX:XX:XX
[bluetooth]# connect XX:XX:XX:XX:XX:XX
[bluetooth]# trust XX:XX:XX:XX:XX:XX
[bluetooth]# exit
```

V KDE a GNOME to jde i přes nastavení systému.

## Když zvuk nefunguje

1. Je vybraný správný výstup? `wpctl status` nebo `pavucontrol`.
2. Neběží zároveň PulseAudio? `pacman -Qs pulseaudio` – balíček `pulseaudio` s `pipewire-pulse` nepatří dohromady.
3. Restart zvukových služeb:

   ```bash
   systemctl --user restart pipewire pipewire-pulse wireplumber
   ```

4. Chyby v logu:

   ```bash
   journalctl --user -b -u wireplumber
   ```

## Související

- [Grafická prostředí]({{< relref "graficka-prostredi" >}})
- [Řešení problémů]({{< relref "../navody/reseni-problemu" >}})
