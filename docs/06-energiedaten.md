# Energiedaten

Der Netzbetreiber schickt für jeden aktiven Zählpunkt die Energiedaten in Viertelstundenwerten. eegFaktura speichert
sie und rechnet daraus die Anteile der Gemeinschaft.

## In der Mitgliederliste

Jede Zählpunkt-Karte zeigt die Energiemenge im gewählten Zeitraum:

- bei **Verbrauchern** den Anteil, den sie aus der Gemeinschaft bezogen haben,
- bei **Erzeugern** den Teil ihrer Einspeisung, der in der Gemeinschaft verteilt wurde (Erzeugung minus Überschuss).

Den Zeitraum wählst du oben in der Liste.

## Diagramm eines Zählpunkts

Ein Klick auf einen aktiven Zählpunkt zeigt unter **Energiedaten** ein Diagramm:

![Energiedaten eines Zählpunkts](images/energiedaten-diagramm.png)

| Knopf | Ansicht |
|-------|---------|
| **Y** | ein Jahr |
| **YH** | ein Halbjahr |
| **YQ** | ein Quartal |
| **YM** | ein Monat |
| **D** | ein Tag in Viertelstunden |

**EEG** (grün) ist der Anteil aus der Gemeinschaft, **EVU** der Rest vom Energieversorger bzw. ins Netz. In der
Tagesansicht blätterst du mit den Pfeilen; sie beginnt beim letzten Tag mit Daten:

![Tagesansicht](images/energiedaten-tag.png)

Hat der Zählpunkt [Versorgungslücken](#versorgungslucken), stehen sie unter dem Diagramm.

## Energiedaten exportieren

Der Knopf mit dem Pfeil nach unten oben in der Mitgliederliste öffnet **Download Daten für …**:

![Export](images/energiedaten-export.png)

1. Wähle **Energiedaten** (oder **Stammdaten** für die Mitglieder- und Zählpunktdaten).
2. Bei Energiedaten: Wähle unter **Zeitspanne auswählen** den **Zeitraum**.
3. Klicke auf **Export**. Du bekommst eine Excel-Datei.

Im **Stammdaten**-Export ist das Blatt „Mitglieder“ nach der Mitgliedsnummer sortiert („2“ vor „10“), Mitglieder
ohne Nummer stehen am Ende. Nach „Mitgliedstarif“ folgen die Spalten **Beitrittsgebühr (€)** und **Beitrittsgebühr
Status** (Texte wie beim [Mitglied](02-mitglieder-zaehlpunkte.md#beitrittsgebuhr-eines-mitglieds)). Hat der Tarif eines
Mitglieds keine Gebühr, bleiben beide Zellen leer. Ist die Abrechnung gerade nicht erreichbar, sagt eegFaktura das; der
Export enthält dann alle Mitglieder, nur die Status-Spalte bleibt leer.

Die Spalte **registriert** enthält bei Gemeinschaften mit Online-Anbindung den Wunschtermin, für den die Aktivierung
des Zählpunkts beantragt wird (siehe [Aktiv ab](02-mitglieder-zaehlpunkte.md#aktiv-ab)), nicht mehr den Tag des
Anlegens bzw. „Mitglied seit“; schon früher angemeldete Zählpunkte behalten ihren Wert. Das Datum des Netzbetreibers
steht wie bisher in **aktiviert**.

Die Excel-Datei mit den Energiedaten hat das Blatt **Summary** und, wenn du **Mit Viertelstundenwerten** ankreuzt, das Blatt
**Energiedaten**
(siehe [Mit Viertelstundenwerten](#mit-viertelstundenwerten)):

- **Summary**: Summen der Gemeinschaft (Verbrauch, Erzeugung, Eigendeckung, Überschuss, Mengenbilanz — sie sollte
  nahe 0 sein) und je Zählpunkt, ab wann und bis wann Daten da sind und ob sie **vollständig** sind. Die Spalten
  **L0**, **L2** und **L3** zählen die betroffenen Viertelstunden; die Notiz an der Zahl nennt die Tage.
- **Energiedaten**: alle Viertelstundenwerte je Zählpunkt.

Die Farben zeigen die Qualität der Werte:

| Kennung | Bedeutung | Farbe |
|---------|-----------|-------|
| L1 | gemessener Wert | ohne |
| L2 | Ersatzwert des Netzbetreibers (gilt als vollständig) | gelb |
| L3 | vorläufiger oder fehlerhafter Wert | rot |
| L0 | kein Wert | grau |
| – | Wert in einer [Versorgungslücke](#versorgungslucken) – klären | rot |

Werte mit L0 oder L3 machen einen Zählpunkt „nicht vollständig“. Für sie kannst du die Daten unter
[Prozesse → Zählpunktdaten nachfordern](08-prozesse.md#zahlpunktdaten-nachfordern) erneut anfordern — mit „Smart“
nur die fehlenden.

### Versorgungslücken

--8<-- "pilot.md"

War ein Zählpunkt eine Zeit lang nicht in der Gemeinschaft und wird danach beim **selben Mitglied** wieder aktiv,
merkt sich eegFaktura die Zeit dazwischen als Versorgungslücke: vom Tag nach der Abmeldung bis zum Tag vor der neuen
Aktivierung. Viertelstunden ohne Wert sind dort im Export leer und zählen nicht als L0; „vollständig“ hängt nicht von
ihnen ab. Auch die Prüfungen vor der Abrechnung und „Smart“ beim Nachfordern lassen sie aus.

**Liegen trotzdem Werte in einer Lücke** (Werte von 0 zählen dabei nicht), zählen sie ganz normal – die Abrechnung rechnet sie ab. Dann stimmt entweder
der Wert nicht (der Zählpunkt war nicht dabei) oder die Lücke (der Netzbetreiber hat das Abmeldedatum später
geändert). eegFaktura markiert solche Werte, damit du sie vor der Abrechnung klärst:

- im Export: rot wie L3 – in der **Summary** die Zelle des Zählpunkts, ihre Notiz nennt die Tage; im Blatt
  **Energiedaten** die Viertelstunden;
- in der **Prüfung vor der Abrechnung** als Warnung mit den Tagen;
- im **Dashboard** trägt der Balken im Lastverlauf ein „!“, der Tooltip nennt den Zählpunkt.

Korrigieren kann das nur der Support – melde dich dort mit Zählpunkt und Tagen.

Unter dem [Diagramm des Zählpunkts](#diagramm-eines-zahlpunkts) steht **Nicht in der Gemeinschaft
(Versorgungslücken)** mit den gespeicherten Lücken, nur zum Lesen. Ohne Lücke fehlt die Zeile.

Gut zu wissen:

- Aufgezeichnet werden Lücken ab Dezember 2026. **Ältere Unterbrechungen sind nicht enthalten** und erscheinen im Export
  weiter als L0; sie werden nicht nachgetragen.
- Eine Lücke entsteht nur mit einem echten Aktivierungsdatum des Netzbetreibers. Meldet er „Zählpunkt bereits
  zugeordnet“ oder wird der Zählpunkt ohne Datum aktiv gesetzt, gibt es keine Lücke.
- Meldet ein **anderes** Mitglied den Zählpunkt an, braucht es keine Lücke: Jedes Mitglied hat seinen eigenen Zeitraum.

### Mit Viertelstundenwerten

--8<-- "pilot.md"

Unter dem Zeitraum steht das Häkchen **Mit Viertelstundenwerten**; es ist zu Beginn aus. Ohne Häkchen enthält die
Datei nur das Blatt **Summary**: Sie ist deutlich kleiner und schneller erstellt. Brauchst du die einzelnen
Viertelstundenwerte, setz das Häkchen vor dem Export; dann kommt das Blatt **Energiedaten** dazu. Klickst du ohne
Zeitraum auf **Export**, sagt eegFaktura „Bitte zuerst einen Zeitraum wählen.“

## Woraus die Werte entstehen

Abgerechnet wird beim Erzeuger **Erzeugung minus Überschuss**, also der in der Gemeinschaft verteilte Teil. Das zeigen
auch die Karten in der Mitgliederliste.

??? note "Die Messreihen des Netzbetreibers"
    Der Netzbetreiber schickt je Zählpunkt mehrere Messreihen:

    | Zählpunkt | Messreihe | Bedeutung |
    |-----------|-----------|-----------|
    | Verbraucher | Gesamtverbrauch | was der Zählpunkt insgesamt bezogen hat |
    | Verbraucher | Anteil gemeinschaftliche Erzeugung (G.02) | der Teil der Erzeugung, der dem Zählpunkt nach dem Verteilschlüssel zugeteilt wurde; was davon tatsächlich verbraucht wurde, ist die Eigendeckung |
    | Verbraucher | Eigendeckung (G.03) | der Anteil aus der Gemeinschaft — **Grundlage der Rechnung** |
    | Erzeuger | Erzeugung | was die Anlage insgesamt eingespeist hat |
    | Erzeuger | Überschuss | was davon nicht in der Gemeinschaft verbraucht wurde |

    Im Export stehen die Messreihen mit ihrem vollen Namen in der Zeile **Metercode** des Blatts „Energiedaten“.

??? note "Typische Effekte"
    - **Zeitumstellung:** Ein Tag der Umstellung hat 92 bzw. 100 Viertelstunden statt 96 — beim Nachrechnen von Hand
      daran denken.
    - **Korrekturen:** Vorläufige Werte (L3) ersetzt der Netzbetreiber später durch gemessene oder Ersatzwerte (L2).
      Kleine Differenzen von Bruchteilen eines Prozents zwischen zwei Abfragen sind dadurch normal.
    - **Mengenbilanz** im Export und **Bilanzdifferenz** im Dashboard sollten nahe 0 sein. Größere Abweichungen deuten
      auf fehlende Daten hin — siehe [Bilanzdifferenz](dashboard.md#bilanzdifferenz).

## Energiedaten importieren

Der Knopf mit der Wolke öffnet **Upload Daten für …**. Mit **Stammdaten** liest du Mitglieder und Zählpunkte aus einer
Excel-Datei ein (Blatt „EEG Stammdaten“). Nur bei Gemeinschaften **ohne Online-Anbindung** gibt es zusätzlich
**Energiedaten** (Blatt „Energiedaten“). Heißt das Blatt in deiner Datei anders, trägst du seinen Namen unter
**Sheet-Name** ein. Wähle die Datei mit dem Stern oder ziehe sie in das Fenster (eine Datei je Import) und klicke auf
**Import**.
