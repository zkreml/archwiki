---
title: "Jak přispět"
weight: 90
---

Dokumentace je obyčejný Git repozitář s Markdown soubory. Každý návod je jeden soubor `.md`.

## Malá oprava přímo v prohlížeči

1. Na stránce klikni dole na **Upravit tuto stránku v Gitea**.
2. Oprav text.
3. Ulož změnu do nové větve a otevři pull request.

## Nový návod

```bash
git clone --recurse-submodules https://gitea.example.cz/archlinux-cz/dokumentace.git
cd dokumentace
git switch -c novy-navod
hugo new content docs/arch-linux/muj-navod.md
hugo server --buildDrafts
```

Otevři `http://localhost:1313/` a piš. Stránka se při uložení sama obnoví.

Hotový návod:

1. V hlavičce souboru smaž řádek `draft: true`.
2. Commitni a pushni větev.
3. Otevři pull request.

## Pravidla psaní

- Piš česky, krátkými větami.
- Každý příkaz musí jít zkopírovat a spustit.
- Příkazy ověřuj v oficiální dokumentaci nebo v manuálových stránkách (`man`).
- Co nemáš ověřené, označ:

  ```markdown
  > [!WARNING] Neověřeno
  > Tento postup zatím nikdo neotestoval.
  ```

- Na konec návodu přidej odkazy na související stránky.

## Hlavička stránky

```yaml
---
title: "Název návodu"
weight: 10        # pořadí v menu, menší číslo = výš
---
```

## Obrázky

Obrázek dej vedle návodu. Ze souboru udělej složku (tzv. page bundle):

```text
content/docs/arch-linux/muj-navod/
├── index.md
└── screenshot.png
```

V textu pak:

```markdown
![Popis obrázku](screenshot.png)
```

## Upozornění a poznámky

```markdown
> [!NOTE]
> Užitečná poznámka.

> [!TIP]
> Tip pro pohodlnější práci.

> [!WARNING]
> Pozor, může se něco pokazit.

> [!CAUTION]
> Nebezpečná operace, třeba ztráta dat.
```

## Odkazy na jiné návody

```markdown
[Pacman a správa balíčků]({{</* relref "arch-linux/pacman" */>}})
```

`relref` hlídá, že odkazovaná stránka existuje. Když ji někdo smaže nebo přejmenuje, sestavení webu skončí chybou.
