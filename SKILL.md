---
name: job-fit-check
description: >-
  Prüft, wie gut ein Lebenslauf zu einer konkreten Stellenanzeige passt —
  Anforderung für Anforderung, ehrlich, ohne geschönte Prozentzahl. Erzeugt eine
  Vier-Status-Matrix (belegt / teilweise belegt / verwandte Erfahrung / Lücke)
  plus einen daraus abgeleiteten Fit-Score und rendert das Ergebnis als
  eigenständiges HTML-Artifact. Nutzen, wenn jemand seinen CV zusammen mit einer
  Stellenanzeige einfügt oder hochlädt und wissen will, ob sich eine Bewerbung
  lohnt, wo die Lücken sind oder wie ein Recruiter die Passung liest. Auslöser:
  „passt die Stelle zu mir", „CV gegen diese Anzeige prüfen", „Fit-Check",
  „Lebenslauf mit Stellenausschreibung abgleichen", „soll ich mich bewerben".
metadata:
  version: 0.1.0
---

# Job-Fit-Check

Gleicht einen Lebenslauf gegen **eine** Stellenanzeige ab — so, wie ein Recruiter
den ersten Durchgang liest: Anforderung für Anforderung, Lücken inklusive, ohne
aufgeblähte Zahl.

Der Skill schreibt den CV **nicht** um und braucht **keinen** externen Dienst und
**keinen** API-Key. Das Modell, das diesen Skill ausführt, liest und gleicht
selbst ab; nichts wird gespeichert oder irgendwohin gesendet.

## Zielmarkt: deutschsprachig

Dieser Skill ist bewusst auf den **deutschen Markt** ausgelegt: deutsche
Oberflächentexte, deutsche JD-Konventionen (Signalwörter wie „wünschenswert",
„erforderlich", „von Vorteil", „vorausgesetzt", „zwingend"), Negations- und
Zeitbezug-Erkennung primär für deutsche Formulierungen. Englische oder andere
Sprachen sind **nicht** Teil dieses Scopes — das wäre eine spätere,
eigenständige Erweiterung. Alle nutzer-sichtbaren Ausgaben auf Deutsch, sofern
nicht ausdrücklich anders verlangt.

## Eingaben

Nach beidem fragen, wenn eines fehlt:

1. **Der Lebenslauf / CV** — als eingefügter Text oder hochgeladene Datei.
2. **Die Stellenanzeige (JD)** — als eingefügter Text oder Text eines Links.

Wenn nur eines geliefert wird, nach dem anderen fragen. Aus einem bloßen
Jobtitel **keine** JD erfinden — ohne echte Ausschreibung gibt es nichts
Konkretes zum Abgleichen.

## Methode

Schritte in dieser Reihenfolge. `references/methodology.md` enthält die
vollständigen Regeln und ein durchgerechnetes Beispiel — vor dem ersten Lauf
lesen.

### Schritt 1 — Anforderungsanalyse

Die JD in einzelne, konkret prüfbare Anforderungen zerlegen. Erfassen:

- **Must-haves** — ausdrücklich gefordert („erforderlich", „zwingend", „setzen
  wir voraus") oder für die Rolle unverzichtbar.
- **Nice-to-haves** — „wünschenswert", „von Vorteil", „idealerweise".
- **Schlüsselbegriffe & Tools** — exakte Wortwahl (Recruiter und ATS matchen
  darauf).
- **Verantwortungsebene & Kontext** — Teamgröße, Budget, Stakeholder, Branche.
- **Kultur-/Soft-Signale** — „hands-on", „eigenverantwortlich", „schnelllebig".

Auf die ~10–12 wichtigsten Anforderungen begrenzen, wichtigste zuerst. Jede als
Must-have oder Nice-to-have markieren.

### Schritt 2 — Abgleich-Matrix

Für **jede** Anforderung genau einen Status vergeben, durch wörtliches Lesen des
CV:

| Status      | Bedeutung                                                        |
|-------------|----------------------------------------------------------------|
| `belegt`    | direkter, eindeutiger Beleg im CV                               |
| `teilweise` | Beleg vorhanden, aber vage, unvollständig oder unquantifiziert  |
| `verwandt`  | kein direkter Treffer, aber vertretbare Nähe                    |
| `luecke`    | kein Beleg — **auch wenn der CV das Gegenteil sagt**            |

Pro Zeile festhalten: die Anforderung, den Status, ein kurzes **Beleg**-Zitat
(nahezu wörtlich aus dem CV, oder `null` bei einer Lücke) und eine einzeilige
**Notiz**, die die Einordnung begründet.

### Schritt 3 — Negationen und Zeitbezüge lesen (die Kernregel)

Ein Wort, das in beiden Texten vorkommt, ist **kein** Treffer. Vor der Vergabe
von `belegt` oder `teilweise` die Formulierung im CV drumherum prüfen:

- **Negation** — „keine", „kein", „nicht", „ohne", „nie", „nicht mehr",
  „aktuell nicht", „noch nicht": die Anforderung ist eine `luecke`, auch bei
  starker Wortüberlappung.
  Beispiel: JD will „disziplinarische Führung eines Produktteams"; CV sagt „keine
  disziplinarische Führung eines Produktteams aktuell" → `luecke`, kein Treffer.
- **Einschränkung** — „nur", „lediglich", „am Rande", „unterstützend",
  „Grundkenntnisse", „erste Berührung mit": höchstens `teilweise`, mit der
  Einschränkung in der Notiz.
- **Zeitbezug** — eine Anforderung nach etwas *Aktuellem* ist nicht durch einen
  CV-Beleg über etwas *Vergangenes* erfüllt („früher", „in einer früheren
  Station", „bis 2021", „zuvor"). Das ist höchstens `verwandt`, und die Notiz
  muss es benennen.

Das ist der ganze Zweck des Skills. Keyword-Tools übersehen es; hier nicht.

### Schritt 4 — Score (aus der Matrix abgeleitet, nie umgekehrt)

```
Gewicht:  belegt 1.0 · teilweise 0.65 · verwandt 0.35 · luecke 0.0
score = runden( summe(gewichte) / anzahl_anforderungen * 100 )
```

Der Score fasst die Zeilen zusammen, er ist kein Urteil. Ist ein **Must-have**
eine `luecke`, das im Fazit ausdrücklich benennen — unabhängig von der Zahl. Ein
solider Score mit fehlendem Must-have bleibt eine schwache Bewerbung.

### Schritt 5 — Nie erfinden

- Kein Beleg, der nicht im CV-Text steht, den die Person geliefert hat.
- Eine `luecke` nicht abschwächen, damit das Ergebnis besser aussieht. Die Lücke
  zu zeigen **ist** der Wert.
- Ist der CV echt mehrdeutig: `teilweise` verwenden und benennen, was unklar ist
  — nie zugunsten der Person auflösen.

## Ausgabe — das HTML-Artifact

Das Ergebnis als eine eigenständige HTML-Seite rendern, nicht nur als
Markdown-Liste.

1. Die Vorlage `assets/fit-check-artifact.html` lesen.
2. Ein JSON-Objekt in genau dieser Form bauen:

   ```json
   {
     "score": 73,
     "sprache": "de",
     "fazit": "Ein bis zwei Sätze. Jede Must-have-Lücke hier benennen.",
     "matches": [
       {
         "anforderung": "…",
         "must_have": true,
         "status": "belegt | teilweise | verwandt | luecke",
         "beleg": "nahezu wörtliches CV-Zitat, oder null",
         "notiz": "eine Zeile zur Einordnung"
       }
     ],
     "meta": { "erstellt": "JJJJ-MM-TT" }
   }
   ```

3. In der Vorlage **nur** den Inhalt von
   `<script type="application/json" id="fit-data">…</script>` durch dieses JSON
   ersetzen. Sonst nichts ändern. In jedem String `<` als `<` schreiben, damit
   kein Wert die Seite zerlegen kann.
4. Die gesamte bearbeitete Datei als HTML-Artifact ausgeben.

Die Vorlage rendert das Score-Panel, eine Klappanzeige-Zeile je Anforderung
(nach Status eingefärbt), eine Legende und einen Footer. Sie enthält **keine**
Matching-Logik — jede Zahl und jedes Label kommt aus dem JSON, das du einsetzt.

`assets/example-output.html` ist die Vorlage bereits gefüllt mit dem
durchgerechneten Beispiel aus `references/methodology.md`; damit prüfen, ob die
Einsetzung richtig geformt ist.

## Selbstcheck vor der Rückgabe

- [ ] Das Ergebnis gilt für *diesen* CV und *diese* JD — keine Inhalte anderer
      Personen, keine Platzhalter-Zeilen mehr drin.
- [ ] Jede Anforderung hat Status, Beleg-Zitat oder `null`, und Notiz.
- [ ] Jede Negation / jeder Zeitbezug im CV wurde geprüft (Schritt 3).
- [ ] Der Score entspricht der Formel auf die Matrix angewandt.
- [ ] Jede Must-have-`luecke` steht im Fazit.
- [ ] Das Artifact öffnet und zeigt die eingesetzten Daten, nicht den
      „Noch nicht befüllt"-Hinweis.
