# Was ist neu?

Neue Funktionen von eegFaktura, die du als EEG-Admin bemerkst. Die Kapitel beschreiben jeweils den aktuellen
Stand.

## In der Pilot-Zone

--8<-- "pilot.md"

- **Zählpunkt abmelden:** das Ende der Teilnahme kann schon der heutige Tag sein →
  [Ende der Teilnahme](08-prozesse.md#ende-der-teilnahme)
- **Mail „Freigabe fehlt“:** der Standardtext sagt klarer, was passiert ist und was das Mitglied tun kann →
  [Was im Standardtext steht](03-email-texte.md#freigabe-fehlt-text)

## Dezember 2026

- **Mail „Freigabe fehlt“:** scheitert eine Anmeldung an der Datenfreigabe, erfährt das Mitglied es per Mail, die du
  anpassen kannst → [Die Mail „Freigabe fehlt“](03-email-texte.md#freigabe-fehlt)
- **Anmeldung:** „Noch kein fernauslesbarer Zähler“ ist nur noch ein Hinweis, die Anmeldung läuft weiter und du musst
  nichts neu anmelden → [Hinweis zum Zähler](08-prozesse.md#hinweise-zaehler)
- **Zugriff von Anbietern:** einem registrierten Anbieter zustimmen und den Zugriff wieder beenden →
  [Zugriff beenden](anbieter-zugriff.md#zugriff-beenden)
- **Versorgungslücken:** war ein Zählpunkt kurz nicht in der Gemeinschaft und ist beim selben Mitglied wieder aktiv,
  zählt die Zeit dazwischen nicht mehr als L0; aufgezeichnet ab Dezember 2026, ältere Fälle bleiben L0; Werte, die
  trotzdem in einer Lücke liegen, zählen und werden markiert (rot im Export, Warnung in der Prüfung, „!“ im Dashboard) →
  [Versorgungslücken](06-energiedaten.md#versorgungslucken)
- **Energiedaten-Export:** die Viertelstundenwerte nur noch mit Häkchen, ohne ist die Datei viel kleiner →
  [Mit Viertelstundenwerten](06-energiedaten.md#mit-viertelstundenwerten)
- **Versandbericht der Abrechnung:** unter Nachrichten und am Knopf der Abrechnung steht, welche Beleg-Mails nicht
  versendet wurden; Mails an Domains ohne Mailserver (Tippfehler) gehen nicht mehr hinaus → [Versandbericht der
  Abrechnung](07-nachrichten.md#versandbericht-der-abrechnung)
- **Abrechnungseinstellungen:** Kopie der Beleg-Mails an die EEG nur noch mit Schalter, Telefonnummer auf den Belegen
  abschaltbar → [Kopie der Mails und Telefonnummer](05-abrechnung.md#kopie-der-mails-und-telefonnummer)
- **Abbruch durch den Netzbetreiber:** der Zählpunkt steht mit Grund als abgewiesen bzw. nicht angenommen da; du
  meldest ihn danach neu an → [Abbruch durch den Netzbetreiber](08-prozesse.md#abbruch-durch-den-netzbetreiber)
- **Mitgliederliste:** eine Sortierung **Name** statt Nachname/Vorname, Firmen stehen mit im Alphabet; die Suche
  ignoriert Umlaute und Akzente → [Sortierung nach Name](02-mitglieder-zaehlpunkte.md#sortierung-nach-name)

## November 2026

- **SEPA-Dateien:** im Format ISO 20022 Version 2019 → [Format der Dateien](05-abrechnung.md#format-der-dateien)
- **Abrechnungsintervall:** monatlich, vierteljährlich, halbjährlich oder jährlich stellst du selbst auf der EEG-Seite
  um → [Abrechnungsintervall wechseln](05-abrechnung.md#abrechnungszeitraum-wechseln)
- **Anmeldung beim Netzbetreiber:** nur noch online, die Offline-Registrierung mit Aktivierungs-Code gibt es nicht
  mehr; den Wunschtermin für die Aktivierung wählst du von morgen bis 30 Arbeitstage im Voraus →
  [Aktiv ab](02-mitglieder-zaehlpunkte.md#aktiv-ab)
- **Zählpunkt abmelden:** inaktiv wird der Zählpunkt erst mit der Antwort des Netzbetreibers; die optionale
  Begründung geht an ihn mit → [Zählpunkt abmelden](08-prozesse.md#zahlpunkt-abmelden)
- **Mitglied registrieren:** geht nur mit mindestens einem hinzugefügten Zählpunkt; einen eingetragenen Zählpunkt
  änderst oder entfernst du vor dem Registrieren →
  [Neues Mitglied anlegen](02-mitglieder-zaehlpunkte.md#neues-mitglied-anlegen)
- **Peer-to-Peer und Eigenversorgung:** Abrechnung als Vorschau, z. B. für Vorlage-Rechnungen; keine endgültige
  Abrechnung → [Peer-to-Peer und Eigenversorgung](eeg-seite.md#peer-to-peer-und-eigenversorgung)
- **Mitgliederliste:** Suche mit mehreren Begriffen, Sortierung nach Energiemenge, Mitgliedsnummer hinter dem Namen;
  Rot heißt nur noch abgewiesen, aufgehoben oder ungültig, eine laufende Anmeldung ist orange →
  [Die Mitgliederliste](02-mitglieder-zaehlpunkte.md#die-mitgliederliste)
- **Stammdaten-Import:** übernimmt auch Mitgliedstarif und Zählpunkttarif; neue Vorlage →
  [Stammdaten aus Excel importieren](stammdaten-import.md)
- **Gemeinschaft wechseln:** im Benutzermenü, mit Suche → [Gemeinschaft wechseln](01-anmeldung.md#gemeinschaft-wechseln)
- **Dashboard:** Übersicht EEG mit dem Stand von heute; Sommer- und Winterhalbjahr für Lastverlauf und Tagesverlauf →
  [Dashboard](dashboard.md)

## Oktober 2026

- **E-Mail-Texte:** die automatischen Mails an Mitglieder selbst gestalten, mit Bildern, Vorschau und Testmail →
  [E-Mail-Texte](03-email-texte.md)
- **Beitrittsgebühr:** einmalige Gebühr im Mitgliedstarif, mit eigener Bezeichnung auf der Rechnung; beim Mitglied
  nachverrechnen oder „außerhalb bezahlt“ erfassen → [Beitrittsgebühr](04-tarife.md#beitrittsgebuhr)
- **Abrechnung:** immer für die ganze Gemeinschaft; die Haken in der Mitgliederliste entfallen →
  [Abrechnungsmodus](05-abrechnung.md#abrechnungsmodus)
- **Energiedaten nachfordern:** „Smart“ fordert nur an, wo Daten fehlen oder vorläufig sind →
  [Zählpunktdaten nachfordern](08-prozesse.md#zahlpunktdaten-nachfordern)
- **Mitgliederliste:** Anzeige Standard, Alle, Aktive oder Inaktive und wählbare Sortierung →
  [Anzeige, Zeitraum und Sortierung](02-mitglieder-zaehlpunkte.md#anzeige-zeitraum-und-sortierung)
- **Dashboard:** die Bilanzdifferenz im Lastverlauf zeigt fehlende Energiedaten →
  [Bilanzdifferenz](dashboard.md#bilanzdifferenz)
- **Tarife:** Liste nach Art gruppiert, mit Suche → [Die Tarifliste](04-tarife.md#die-tarifliste)
- **Dokumente:** Verträge durch Ziehen hochladen, mehrere auf einmal →
  [Dokumente eines Mitglieds](02-mitglieder-zaehlpunkte.md#dokumente-eines-mitglieds)
