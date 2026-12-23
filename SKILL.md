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
selbst ab. Der Skill selbst sendet nichts an weitere Dienste. Lebenslauf und Anzeige verarbeitet Claude, wie alles, was du dort eingibst.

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

**Format ist egal — das dem Nutzer aktiv sagen.** Beim Nachfragen ausdrücklich
formulieren: *„Füg deinen CV in beliebigem Format ein — Stichpunkte, Fließtext,
kopierte PDF-Absätze, eine Mischung. Alles davon funktioniert."* Den Nutzer nie
ein erwartetes Format raten lassen. Unstrukturierten Text genauso tolerant
parsen wie eine saubere Gliederung; fehlende Struktur ist kein Grund für ein
schlechteres Ergebnis, nur für sorgfältigeres Lesen.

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

### Schritt 2 — Ziellevel der Stelle bestimmen

Bevor die Matrix entsteht: das **Level** der Stelle aus der JD ableiten. Es ist
danach Kontext für **jede** Statusvergabe — nicht „kommt der Beleg vor", sondern
„reicht die im CV beschriebene Tiefe für *dieses* Level".

Signalwörter:

- **Junior / Einstieg** — „Junior", „Berufseinsteiger", „erste Erfahrung",
  „0–2 Jahre", „unter Anleitung", „Trainee".
- **Erfahren / mittel** — „mehrjährige Erfahrung", „fundierte Kenntnisse",
  „3–5 Jahre", „selbstständige Bearbeitung", „(Junior) …" nicht genannt.
- **Senior / Lead** — „Senior", „Lead", „Principal", „Team-/fachliche Führung",
  „strategische Verantwortung", „5+ Jahre", „gestaltet", „verantwortet
  end-to-end", „Sparringspartner der Geschäftsführung".

Das erkannte Level **und die Belege dafür** festhalten. **Gibt die JD kein klares
Level-Signal: Level als „unklar" markieren** und das im Ergebnis offen sagen —
nicht raten. Gleiche fail-ehrlich-Logik wie bei Negationen (Schritt 4): eine
Matrix, die falsche Sicherheit über das Level suggeriert, ist so schädlich wie
ein falscher Treffer.

### Schritt 3 — Abgleich-Matrix

Für **jede** Anforderung genau einen Status vergeben, durch wörtliches Lesen des
CV **und gegen das Level aus Schritt 2**:

| Status      | Bedeutung                                                        |
|-------------|----------------------------------------------------------------|
| `belegt`    | direkter, eindeutiger Beleg im CV — mit ausreichender Tiefe für das Level |
| `teilweise` | Beleg vorhanden, aber vage, unvollständig, unquantifiziert — oder für das Level zu dünn |
| `verwandt`  | kein direkter Treffer, aber vertretbare Nähe                    |
| `luecke`    | kein Beleg — **auch wenn der CV das Gegenteil sagt**            |

**Tiefe gegen Level prüfen.** Ein Beleg, der für eine Junior-Anforderung klar
`belegt` wäre, kann bei einer Senior-Anforderung nur `teilweise` sein, wenn die
Tiefe fehlt: keine Dauer, kein Umfang, keine eigenständige Verantwortung, nur
Mitwirkung/Zuarbeit. Die **Notiz** muss den Level-Bezug nennen, z. B. „für
Senior zu dünn: nur Projektmitarbeit, keine Ownership genannt". Ist das Level
„unklar", die Matrix normal bauen, aber im **Fazit** sagen, dass sie ohne
Level-Schärfung entstanden ist.

Pro Zeile festhalten: die Anforderung, den Status, ein kurzes **Beleg**-Zitat
(nahezu wörtlich aus dem CV, oder `null` bei einer Lücke) und eine einzeilige
**Notiz**, die die Einordnung begründet (inkl. Level-Bezug, wo relevant).

### Schritt 4 — Negationen und Zeitbezüge lesen (die Kernregel)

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

### Schritt 5 — Score (aus der Matrix abgeleitet, nie umgekehrt)

```
Gewicht:  belegt 1.0 · teilweise 0.65 · verwandt 0.35 · luecke 0.0
score = runden( summe(gewichte) / anzahl_anforderungen * 100 )
```

Der Score fasst die Zeilen zusammen, er ist kein Urteil. Ist ein **Must-have**
eine `luecke`, das im Fazit ausdrücklich benennen — unabhängig von der Zahl. Ein
solider Score mit fehlendem Must-have bleibt eine schwache Bewerbung.

### Schritt 6 — Nie erfinden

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
     "level": {
       "erkannt": "Junior | Erfahren | Senior | unklar",
       "belege": ["JD-Signalwörter, die das Level tragen"],
       "unklar": false
     },
     "fazit": "Ein bis zwei Sätze. Jede Must-have-Lücke hier benennen. Bei level.unklar hier sagen, dass die Matrix ohne Level-Schärfung entstand.",
     "matches": [
       {
         "anforderung": "…",
         "must_have": true,
         "status": "belegt | teilweise | verwandt | luecke",
         "beleg": "nahezu wörtliches CV-Zitat, oder null",
         "notiz": "eine Zeile zur Einordnung (inkl. Level-Bezug, wo relevant)"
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

- [ ] Der Nutzer wurde nicht nach einem CV-Format gefragt — jedes Format wurde
      akzeptiert und das aktiv gesagt.
- [ ] Das Ergebnis gilt für *diesen* CV und *diese* JD — keine Inhalte anderer
      Personen, keine Platzhalter-Zeilen mehr drin.
- [ ] Das JD-Level wurde bestimmt (oder als „unklar" markiert und im Fazit
      offengelegt); jede Statusvergabe ist gegen dieses Level geprüft.
- [ ] Jede Anforderung hat Status, Beleg-Zitat oder `null`, und Notiz.
- [ ] Jede Negation / jeder Zeitbezug im CV wurde geprüft (Schritt 4).
- [ ] Der Score entspricht der Formel auf die Matrix angewandt.
- [ ] Jede Must-have-`luecke` steht im Fazit.
- [ ] Das Artifact öffnet und zeigt die eingesetzten Daten, nicht den
      „Noch nicht befüllt"-Hinweis.
