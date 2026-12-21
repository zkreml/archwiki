# Arch Linux CZ – komunitní dokumentace

Statický web z Markdownu. Generátor [Hugo](https://gohugo.io/), téma [Hextra](https://imfing.github.io/hextra/).

## Lokální spuštění

### Arch Linux

```bash
sudo pacman -S hugo git
hugo version          # musí být >= 0.146.0
```

### Ubuntu / Debian

Verze v repozitářích bývá starší, než Hextra potřebuje. Použij oficiální `.deb` z GitHubu:

```bash
HUGO_VERSION=0.172.4
wget https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_extended_${HUGO_VERSION}_linux-amd64.deb
sudo apt install ./hugo_extended_${HUGO_VERSION}_linux-amd64.deb
hugo version
```

### Stažení a spuštění

```bash
git clone --recurse-submodules https://gitea.example.cz/archlinux-cz/dokumentace.git
cd dokumentace
hugo server --buildDrafts
```

Web běží na `http://localhost:1313/` a při uložení souboru se sám obnoví.

Když jsi klonoval bez `--recurse-submodules` a chybí téma:

```bash
git submodule update --init
```

## Sestavení

```bash
hugo --gc --minify
```

Hotový web je ve složce `public/`. Stačí ho nahrát na libovolný webserver.

## Struktura

```text
.
├── hugo.yaml                 # hlavní konfigurace
├── content/                  # obsah (Markdown)
│   ├── _index.md             # úvodní stránka
│   └── docs/
│       ├── _index.md         # rozcestník dokumentace
│       ├── jak-prispet.md
│       ├── arch-linux/       # 1 složka = 1 sekce v menu
│       ├── software/
│       ├── servery/
│       └── navody/
├── archetypes/default.md     # šablona nového návodu (hugo new content …)
├── assets/
│   ├── css/custom.css        # barvy a drobné úpravy vzhledu
│   └── js/vendor/            # FlexSearch (hledání) – bez CDN
├── i18n/cs.yaml              # české texty rozhraní
├── static/                   # soubory 1:1 (favicon, obrázky pro celý web)
├── themes/hextra/            # téma (git submodule, needitovat)
├── deploy/nginx.conf         # vzorová konfigurace Nginx
└── .gitea/workflows/deploy.yaml
```

## Aktualizace tématu

Téma je zafixované na konkrétní verzi. Aktualizuj ručně a vyzkoušej lokálně:

```bash
cd themes/hextra
git fetch --tags
git checkout v0.13.0        # nová verze
cd ../..
hugo server                 # zkontrolovat, že vše funguje
git commit -am "Hextra: aktualizace na v0.13.0"
```

Při aktualizaci Huga změň i `HUGO_VERSION` v `.gitea/workflows/deploy.yaml`.

## Přispívání

Viz stránka [Jak přispět](content/docs/jak-prispet.md).
