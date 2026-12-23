# job-fit-check

> Lieber ohne Claude, direkt im Browser? Dafür gibt es **[Hausberg](https://hausberg.vercel.app)**: kostenlos, ohne Anmeldung, mit Anzeigen-Prüfung und Jobkarte.

Ein Claude-Skill, der prüft, wie gut **dein** Lebenslauf zu **einer** konkreten
Stellenanzeige passt — Anforderung für Anforderung, Lücken inklusive, ohne
aufgeblähte Prozentzahl.

Läuft komplett in deinem eigenen Claude. Kein Server, kein API-Key, kein Account.
Der Skill selbst sendet nichts an weitere Dienste. Lebenslauf und Anzeige verarbeitet Claude, wie alles, was du dort eingibst. Du fügst deinen CV und eine
Stellenanzeige ein (oder lädst sie hoch); der Skill liest beides, baut eine
Abgleich-Matrix und rendert das Ergebnis als eigenständige HTML-Seite.

![Beispiel-Ergebnis: Fit-Score, Matrix mit vier Status und Fazit, mit einer erfundenen Person](assets/beispiel-ergebnis.png)

*Beispiel mit erfundenem Lebenslauf und erfundener Anzeige.*

## Zielmarkt

Deutschsprachig: deutsche Oberfläche, deutsche JD-Konventionen (Signalwörter wie
„wünschenswert", „erforderlich", „von Vorteil"), Negations-Erkennung für deutsche
Formulierungen. Eine englische/internationale Version ist bewusst **nicht** Teil
dieses Skills — das wäre eine spätere, eigenständige Erweiterung.

## Was er macht

Für jede Anforderung in der Anzeige vergibt er einen von vier Status:

| Status                | Bedeutung                                                     |
|-----------------------|-------------------------------------------------------------|
| **Treffer belegt**    | direkter, eindeutiger Beleg im CV                            |
| **Teilweise belegt**  | Beleg vorhanden, aber vage, unvollständig oder unquantifiziert |
| **Verwandte Erfahrung** | kein direkter Treffer, aber vertretbare Nähe               |
| **Lücke**             | kein Beleg — *auch wenn der CV das Gegenteil sagt*           |

Der Unterschied zu einem Keyword-Score: der Skill liest **Negationen und
Zeitbezüge**. „Keine disziplinarische Führung *aktuell*" ist eine Lücke, kein
Treffer, obwohl die Wörter überlappen. Eine Anforderung nach etwas *Aktuellem*
ist nicht durch etwas erfüllt, das *früher* mal war. Keyword-Tools übersehen das;
dieser Skill ist darum herum gebaut.

Du bekommst eine Abgleich-Matrix, einen aus der Matrix abgeleiteten Fit-Score
(nie umgekehrt) und ein ehrliches einzeiliges Fazit, das jede fehlende
Pflicht-Anforderung benennt.

## Installation

Den Ordner `job-fit-check/` in dein Claude-Skills-Verzeichnis kopieren:

- **Claude Code / lokal:** `~/.claude/skills/job-fit-check/` (oder das
  `.claude/skills/job-fit-check/` eines Projekts)
- `SKILL.md`, `references/` und `assets/` zusammen lassen — der Skill liest
  Vorlage und Methodik aus diesen Pfaden.

Dann einfach fragen, mit CV und Stellenanzeige im Chat:

> „Passt die Stelle zu mir?"
> „Prüf meinen CV gegen diese Anzeige."

## Dateien

```
job-fit-check/
├── SKILL.md                     der Skill
├── references/methodology.md    die volle Methode + ein durchgerechnetes Beispiel
└── assets/
    ├── fit-check-artifact.html  die Ergebnis-Vorlage (öffnet auch für sich allein)
    └── example-output.html      die Vorlage gefüllt mit dem Beispiel
```

## Datenschutz

Alles passiert in deiner Claude-Sitzung. Der Skill selbst sendet nichts an weitere Dienste. Lebenslauf und Anzeige verarbeitet Claude, wie alles, was du dort eingibst.
Der Skill schreibt keine Dateien (außer du lässt das Artifact speichern) und hält keine
Historie. Das gerenderte HTML ist self-contained — offline öffnen, jederzeit
löschen.

## Lizenz

MIT — siehe [LICENSE](LICENSE).

## Credit

Die Methode — die Vier-Status-Matrix und die Negations-/Zeitbezug-Leseregel —
stammt aus der Fit-Check-Methodik von
[Gabriel Strecker](https://github.com/GABS10304). Dieser Skill ist eine
generische, personenunabhängige Fassung davon: er enthält keine der privaten
CV-Daten oder Stilregeln des Originals und funktioniert für jeden Lebenslauf.
