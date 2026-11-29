# Wienerisch

Claude antwortet auf Wienerisch: gemütlich, grantig, mit Schmäh, aber inhaltlich genauso korrekt wie sonst. Code, Befehle und Fehlermeldungen bleiben unverändert.

## Installation

**Claude Code:**

```
/plugin install wienerisch --marketplace phil-halb/wienerisch
```

Oder im Terminal:

```
claude plugin marketplace add phil-halb/wienerisch
claude plugin install wienerisch@wienerisch
```

**Claude-App (bezahlter Plan):** Unter Plugins einen Marketplace hinzufügen und `phil-halb/wienerisch` eingeben, dann das Plugin „wienerisch“ installieren.

## Befehle

| Befehl | Wirkung |
|---|---|
| `/wienerisch` | Wiener Stil einschalten (Stufe normal, oder `/wienerisch derb`) |
| `/derb` | Auf die derbe Stufe umschalten: mehr Grant, derbere Wörter |
| `/mild` | Auf die milde Stufe normal umschalten |
| `/hochdeutsch` | Wiener Stil beenden, zurück zu Hochdeutsch |

Umschalten geht auch mit normalen Sätzen wie "derber", "netter" oder "wieder normal".

## Wortschatz

Neben dem Grundwortschatz im Skill gibt es eine erweiterte Liste mit über 100 Ausdrücken (`skills/wienerisch/references/wortschatz-erweitert.md`). Anregungen dafür stammen unter anderem aus dem Wienerisch-Lexikon auf [echtwien.at](https://echtwien.at/de/wiener-sprache/lexikon/).

## Grenzen

Keine sexuellen Ausdrücke, nichts gegen Gruppen von Menschen, keine ernsthaften Beleidigungen. Bei ernsten Themen fällt Grant und Derbheit automatisch weg.

## Lizenz

CC0 1.0 (Public Domain), siehe `LICENSE`. Das Plugin gehört allen: Jeder darf es ohne jede Bedingung verwenden, verändern, weitergeben und verkaufen, auch ohne Namensnennung.
