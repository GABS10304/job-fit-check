# Methodik

Die ausführliche Fassung der Methode aus `SKILL.md`, mit Begründung und einem
durchgerechneten Beispiel. Vor dem ersten Lauf lesen.

## Warum es das gibt

Die meisten „Match-Score"-Tools vergleichen Schlüsselwörter. Ein
Schlüsselwort-Vergleich kann nicht unterscheiden zwischen:

- „führt ein Produktteam" und „führt kein Produktteam mehr"
- „fünf Jahre Kubernetes" und „ein Workshop zu Kubernetes"
- „verantwortet aktuell die Roadmap" und „hat die Roadmap bis 2021 verantwortet"

Ein Recruiter, der den CV liest, erkennt alle drei in Sekunden. Diese Methode
bringt das Modell dazu, genauso zu lesen — und die Lücken zu benennen, statt sie
hinter einem Durchschnitt zu verstecken.

## Die vier Status

| Status      | Bedeutung                                             | typischer Beleg |
|-------------|------------------------------------------------------|-----------------|
| `belegt`    | direkter, eindeutiger Beleg                           | eine konkrete Zeile, die die Sache benennt, mit Umfang oder Dauer |
| `teilweise` | vorhanden, aber vage, unvollständig, unquantifiziert  | das Thema taucht auf, aber ohne Tiefe, Zahlen oder Aktualität |
| `verwandt`  | kein direkter Treffer, aber vertretbare Nähe          | eine benachbarte Fähigkeit / eine vergangene oder andersartige Variante |
| `luecke`    | kein Beleg, **oder der CV sagt das Gegenteil**        | nichts — oder eine ausdrückliche Verneinung |

`luecke` ist kein Mangel des CV. Eine JD fordert immer Dinge, die eine bestimmte
Person nicht gemacht hat. Diese ehrlich zu benennen, macht den Rest der Matrix
glaubwürdig.

## Schritt 1 — Anforderungsanalyse

Die JD in einzeln prüfbare Anforderungen zerlegen. Pro Anforderung notieren:

- **Typ**: Must-have oder Nice-to-have. „erforderlich", „zwingend", „setzen wir
  voraus", „unbedingt" → Must. „wünschenswert", „von Vorteil", „idealerweise",
  „nice to have" → Nice. Unmarkiert: danach urteilen, ob die Rolle ohne das
  plausibel ist.
- **Schlüsselbegriffe**: die exakt verwendeten Wörter (Tools, Methoden,
  Zertifikate).
- **Kontext**: Senioritätsstufe, Teamgröße, Budget, Branche, Stakeholder-Umfang.

Die ~10–12 tragendsten Anforderungen behalten. Mehr, und die Matrix wird
unleserlich; der lange Rest ändert die Entscheidung selten.

## Schritt 2 — Ziellevel der Stelle

Die vier Status prüfen sonst nur, **ob** ein Beleg existiert — nicht, ob seine
Tiefe zum Level der Stelle passt. Ein Beleg, der für „Junior Product Owner"
eindeutig `belegt` wäre, kann für „Senior Product Lead" nur `teilweise` sein,
weil die Tiefe fehlt. Ohne Level-Bezug erzeugt die Matrix falsche Sicherheit —
genau das Problem, das die Negationsregel für falsche Treffer löst.

Also: **vor** der Matrix das Level aus der JD ableiten.

| Level              | Signalwörter in der JD |
|--------------------|------------------------|
| Junior / Einstieg  | „Junior", „Berufseinsteiger", „erste Erfahrung", „0–2 Jahre", „unter Anleitung", „Trainee" |
| Erfahren / mittel  | „mehrjährige Erfahrung", „fundierte Kenntnisse", „3–5 Jahre", „selbstständige Bearbeitung" |
| Senior / Lead      | „Senior", „Lead", „Principal", „fachliche/disziplinarische Führung", „strategische Verantwortung", „5+ Jahre", „gestaltet", „verantwortet end-to-end" |

Das Level **und die tragenden Signalwörter** festhalten (ins JSON: `level.erkannt`
+ `level.belege`).

**Kein klares Signal → `level.unklar = true`.** Dann die Matrix normal bauen,
aber im Fazit offen sagen, dass sie ohne Level-Schärfung entstand. Nicht raten.

## Schritt 3 — Abgleich-Matrix

Eine Zeile pro Anforderung. Genau einen Status vergeben — gelesen gegen den
CV-Text **und** gegen das Level aus Schritt 2. Festhalten:

- `anforderung` — die Anforderung, schlicht formuliert.
- `must_have` — Boolean.
- `status` — einer der vier.
- `beleg` — ein nahezu wörtliches CV-Zitat, das den Status rechtfertigt, oder
  `null` bei einer `luecke`. Kurz halten; es steht unter der Anforderung.
- `notiz` — eine Zeile: warum dieser Status und nicht der benachbarte. Wo die
  Tiefe das Level nicht trägt, das hier benennen („für Senior zu dünn: nur
  Zuarbeit, keine Ownership").

**Tiefe-gegen-Level, konkret:**

> JD (Senior): *„Mehrjährige Erfahrung in der Führung von Produkt-Roadmaps."*
> CV: *„In einem Projekt an der Roadmap-Pflege mitgewirkt."*
> → `teilweise`, Notiz: „für Senior zu dünn — Mitwirkung, keine mehrjährige
> Führung der Roadmap".

> Gleiches CV, JD (Junior): *„Erste Berührung mit Roadmap-Arbeit von Vorteil."*
> → `belegt`. Dieselbe Zeile, anderes Level, anderer Status.

## Schritt 4 — Negationen, Einschränkungen, Zeitbezüge

Bevor `belegt` oder `teilweise` geschrieben wird: die Wörter um den Treffer
herum im CV ansehen.

**Negation.** „keine", „kein", „nicht", „ohne", „nie", „nicht mehr", „aktuell
nicht", „noch nicht". Sitzt die passende Phrase in einer Verneinung, ist die
Anforderung eine `luecke`. Wortüberlappung ist irrelevant.

> JD: *„Erfahrung in der disziplinarischen Führung eines Produktteams ist
> erforderlich."*
> CV: *„Keine disziplinarische Führung eines Produktteams aktuell, aber
> Erfahrung mit 12 Mitarbeitenden in früherer Station."*
> → `luecke`. Die Notiz hält die benachbarte frühere Personalverantwortung fest,
> aber die Anforderung wie geschrieben (aktuell, Produktteam) ist nicht erfüllt.

**Einschränkung.** „nur", „lediglich", „am Rande", „unterstützend",
„mitgewirkt an", „Grundkenntnisse", „erste Berührung mit". Auf `teilweise`
deckeln und die Grenze benennen.

> JD: *„Tiefes, praktisches Terraform."*
> CV: *„Erste Berührung mit Terraform im Rahmen einer Migration."*
> → `teilweise`, Notiz: „nur Berührung, keine Tiefe oder Verantwortung genannt".

**Zeitbezug.** Eine Anforderung nach etwas *Aktuellem* ist nicht durch einen
Beleg über etwas *Vergangenes* erfüllt. „früher", „bis 2021", „in einer
früheren Rolle", „zu Beginn der Laufbahn".

> JD: *„Betreibt aktuell eine Datenplattform in Produktion."*
> CV: *„Datenplattform 2017–2019 betrieben."*
> → `verwandt`, Notiz: „vergangene Rolle, nicht aktuell; ca. 5 Jahre her".

## Schritt 5 — Score

```
Gewicht:  belegt 1.0 · teilweise 0.65 · verwandt 0.35 · luecke 0.0
score = runden( summe(gewichte) / anzahl_anforderungen * 100 )
```

Flache Gewichte pro Status, kein Must-have-Multiplikator. Das hält die Zahl
schlicht und die Matrix — nicht die Zahl — zum eigentlichen Lesestoff. Ausgleich
in Worten: ist ein Must-have eine `luecke`, muss das Fazit es klar sagen. (Eine
Must-have-Gewichtung ist eine mögliche spätere Version; v0.1 bleibt flach, passend
zur Artifact-Vorlage.)

## Schritt 6 — Ehrlichkeitsregeln

1. Der Beleg muss im gelieferten CV-Text stehen. Kein Schluss über das
   Geschriebene hinaus.
2. Keinen Status hochstufen, damit das Ergebnis besser aussieht.
3. Mehrdeutigkeit löst sich zu `teilweise` mit benannter Unklarheit auf, nie
   zugunsten der Person.
4. Ist der CV zu dünn, um eine Anforderung überhaupt zu beurteilen: das ist eine
   `luecke` mit der Notiz „CV gibt nichts her, woran sich das beurteilen ließe".
5. Level unklar → im Fazit sagen, nicht raten (Schritt 2).
6. Format des CV war unklar/unstrukturiert → trotzdem auswerten, nie nach einem
   „richtigen" Format verlangen.

## Durchgerechnetes Beispiel

**CV**

> Customer-Success-Managerin mit Schwerpunkt Software für Handwerksbetriebe.
> Verantwortet Onboarding und Verlängerungsgespräche für rund 120 Kundenkonten.
> Arbeitet seit über einem Jahr hands-on mit CRM-Automatisierung, einen
> Newsletter-Workflow termingebunden zur Jahreskonferenz ausgeliefert. Erfahrung
> mit interdisziplinärer Teamarbeit und Abstimmung über mehrere Abteilungen
> hinweg. Keine disziplinarische Führung eines Teams aktuell, aber Erfahrung mit
> 12 Mitarbeitenden in früherer Station als Filialleiterin im Einzelhandel.

**JD**

> Wir suchen eine erfahrene Person mit Erfahrung in Kundenbindung und
> Verlängerungsmanagement. Sicherer Umgang mit CRM-Automatisierung wünschenswert.
> Erfahrung in der disziplinarischen Führung eines Customer-Success-Teams
> erforderlich. Kenntnisse im Markt für Handwerkssoftware von Vorteil. Ausgeprägte
> Abstimmungsfähigkeit über mehrere Abteilungen hinweg wird vorausgesetzt.

**Level (Schritt 2)**

Erkannt: **Erfahren** — Signal: „erfahrene Person", „Erfahrung in …",
„ausgeprägte …". Kein „Senior"/„Lead"/Jahresangabe, also nicht Senior; klar über
Junior. Die Tiefe-Prüfung in der Matrix läuft gegen dieses Level.

**Matrix**

| # | Anforderung | Must | Status | Begründung (inkl. Level-Bezug) |
|---|-------------|------|--------|-----------|
| 1 | Kundenbindung und Verlängerungsmanagement | ja | `teilweise` | Verlängerungsgespräche direkt belegt und mit Verantwortung für rund 120 Konten — für „erfahren" ausreichend; eine ausdrückliche *Kundenbindungs-Strategie* fehlt, das drückt auf `teilweise` (Scope, nicht Tiefe) |
| 2 | Sicherer Umgang mit CRM-Automatisierung | nein | `belegt` | „seit über einem Jahr hands-on … Workflow ausgeliefert" — Dauer + Ergebnis tragen auch ein erfahrenes Level |
| 3 | Disziplinarische Führung eines Customer-Success-Teams | ja | `luecke` | CV ausdrücklich: „Keine … aktuell". Frühere Führung von 12 Mitarbeitenden ist benachbart, aber kein Customer-Success-Team und nicht aktuell (Negation + Zeitbezug schlagen Level) |
| 4 | Kenntnisse im Markt für Handwerkssoftware | nein | `belegt` | „Software für Handwerksbetriebe" — direkt |
| 5 | Abstimmung über mehrere Abteilungen hinweg | ja | `belegt` | „Abstimmung über mehrere Abteilungen hinweg" — nahezu wörtlich, für „erfahren" genug |

**Score**

`belegt` ×3 (3,0) + `teilweise` ×1 (0,65) + `luecke` ×1 (0,0) = 3,65
`runden(3,65 / 5 × 100)` = **73**

**Fazit-Zeile**

> 3 von 5 Anforderungen klar belegt, 1 teilweise, 1 Lücke — und die Lücke betrifft
> eine ausdrücklich erforderliche Anforderung (aktuelle disziplinarische Führung
> eines Customer-Success-Teams). Eine Bewerbung ist vertretbar, aber diese Must-have-Lücke
> wird die erste Frage im Screening-Gespräch sein.

Die gerenderte Fassung dieses Beispiels ist `assets/example-output.html`.
