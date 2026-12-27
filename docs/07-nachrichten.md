# Nachrichten

Unter **Nachrichten** (nur EEG-Admins) zeigt eegFaktura die Rückmeldungen des Netzbetreibers und eigene Hinweise,
die neuesten oben. Die Seite zeigt die letzten 30 Nachrichten.

![Nachrichten](images/nachrichten.png)

Jede Nachricht hat unten Datum, Uhrzeit und ein technisches Kürzel für die Art (z. B. `ANTWORT_ECON`). Das Kürzel
hilft dem Support, du brauchst es sonst nicht. Die häufigsten Nachrichten:

| Nachricht | Bedeutung |
|-----------|-----------|
| Online-Registrierung angefordert / gestartet | eegFaktura hat einen Zählpunkt beim Netzbetreiber angemeldet, der Netzbetreiber hat sie angenommen |
| … vom Mitglied erfolgreich bestätigt | das Mitglied hat die Datenfreigabe bestätigt |
| … Datenfreigabe nicht bestätigt, … bereits zugeordnet, … beim Netzbetreiber angefordert | siehe [Meldungen zur Anmeldung und Abmeldung](#meldungen-anmeldung) |
| … vom Netzbetreiber in deine EEG aufgenommen | der Zählpunkt ist aktiv |
| Anmeldung … wurde abgebrochen (Grund) | der Netzbetreiber hat eine laufende Anmeldung abgebrochen, siehe [Abbruch durch den Netzbetreiber](08-prozesse.md#abbruch-durch-den-netzbetreiber) |
| … abgelehnt (Code) | der Netzbetreiber hat abgelehnt; der Grund steht beim Zählpunkt und in der [Prozess History](08-prozesse.md#prozess-history) |
| Energiedatenanfrage … angenommen | eine Nachforderung wurde angenommen; die Daten kommen danach in eigenen Nachrichten, bei vielen Zählpunkten kann das Stunden dauern |
| **Energiedaten-Anforderung läuft** | Zwischenstand einer laufenden Nachforderung; Zählpunkte ohne Antwort stehen unter „Antwort noch offen“. Die Nachricht wird danach zur Zusammenfassung |
| **Zusammenfassung Energiedaten-Anforderung** | Ergebnis einer Nachforderung: wie viele Zählpunkte angefordert und angenommen wurden, darunter aufklappbar „Abgelehnt“, „Keine Antwort“, „Bereits angefordert“ (mit „frei ab …“), „Nicht angefordert“ und „Keine fehlenden Daten oder L3-Werte“. **Datenstand prüfen** zeigt, ob die Daten inzwischen da sind |
| Datenfreigabe aufgehoben | ein Zählpunkt ist nicht mehr Teil der Gemeinschaft |
| Antwort / Ablehnung zur Aufhebung | der Netzbetreiber hat eine Abmeldung bestätigt oder abgelehnt; eine Ablehnung nennt den Grund, z. B. „Keine Datenfreigabe vorhanden“ (siehe [Zählpunkt abmelden](08-prozesse.md#was-nach-dem-anfordern-passiert)) |
| Teilnahmefaktor … abgelehnt | der Netzbetreiber hat eine Änderung des Teilnahmefaktors abgelehnt; bei „Prozessdatum falsch“ zwischen 9 und 17 Uhr erneut senden. Eine Annahme erscheint nur in der [Prozess History](08-prozesse.md#prozess-history) (ANTWORT_CPF) |
| E-Mail-Texte: … | ein eigener Mailtext konnte nicht verwendet werden, es ging der Standardtext hinaus; oder eegFaktura hat den Standardtext einer Mail geändert, die ihr angepasst habt — eure Fassung gilt weiter (siehe [E-Mail-Texte](03-email-texte.md)) |
| Mailversand nicht bestätigt: … | der Mailserver hat nicht rechtzeitig geantwortet oder den Versand nicht bestätigt; lies, was die Nachricht rät (siehe [Mailversand nicht bestätigt](#mail-nicht-bestaetigt)) |
| Mailversand fehlgeschlagen: … | eine der Mails zu Zählpunkten (Freigabe-Aufforderung, aktiv, inaktiv, [Freigabe fehlt](03-email-texte.md#freigabe-fehlt)) konnte nicht verschickt werden, mit Grund. Fehler beim Versand von Rechnungen erscheinen hier **nicht** (siehe [Abrechnung](05-abrechnung.md#nach-der-abrechnung)) |
| Excel Stammdaten importiert — Hinweise: … | ein Stammdaten-Import hat Hinweise oder Fehler ergeben (siehe [Stammdaten aus Excel importieren](stammdaten-import.md)). Ohne Hinweise kommt keine Nachricht |

Nachrichten lassen sich nicht als gelesen markieren oder löschen. Läuft gerade eine Nachforderung, lädt die Seite
jede Minute neu.

Kommt nach einer Anmeldung oder Nachforderung auch nach Stunden nicht einmal die Bestätigung des Netzbetreibers
(„angenommen“ bzw. „gestartet“), wende dich an den [Support](einrichtung-hilfe.md#hilfe-und-support). Die
Energiedaten selbst brauchen länger (siehe [Wie lange dauert es?](08-prozesse.md#wie-lange-dauert-es)).

## Mailversand nicht bestätigt {#mail-nicht-bestaetigt}

--8<-- "pilot.md"

Die Nachricht hat zwei mögliche Texte. Auch die [Testmail](03-email-texte.md#vorschau-und-testmail) meldet sich so.

| Text | Was du tust |
|------|-------------|
| „Der Mailserver hat den Versand nicht rechtzeitig bestätigt. Die Mail ist sehr wahrscheinlich angekommen – es ist nichts zu tun. Nur wenn der Empfänger sie nicht erhalten hat: erneut senden.“ | nichts |
| „Der Mailserver hat nicht rechtzeitig geantwortet. Ob die Mail verschickt wurde, ist unklar – bitte beim Empfänger nachfragen und sie nur erneut senden, wenn sie nicht angekommen ist.“ | beim Empfänger nachfragen |

## Meldungen zur Anmeldung und Abmeldung {#meldungen-anmeldung}

--8<-- "pilot.md"

| Nachricht | Bedeutung |
|-----------|-----------|
| … wurde die Datenfreigabe nicht bestätigt (Grund) | das Mitglied hat abgelehnt oder nicht rechtzeitig reagiert; es bekommt dazu die Mail [„Freigabe fehlt“](03-email-texte.md#freigabe-fehlt) |
| … kamen unterschiedliche Antworten zur Datenfreigabe | die Nachricht betrifft mehrere Zählpunkte, nicht alle wurden bestätigt; sieh beim jeweiligen Zählpunkt nach |
| … waren beim Netzbetreiber bereits zugeordnet und sind aktiv | du musst nichts tun |
| … Online-Registrierung gestartet (Hinweis) | die Anmeldung läuft; der Netzbetreiber nennt einen [Hinweis](08-prozesse.md#hinweise-zaehler) |
| … AUFHEBUNG der DATENFREIGABE beim Netzbetreiber angefordert | deine Abmeldung ist erst angefragt, der Zählpunkt bleibt bis zur Antwort aktiv |

## Versandbericht der Abrechnung

Nach dem [Senden der Belege](05-abrechnung.md#nach-der-abrechnung) steht unter **Nachrichten** ein **Versandbericht
Abrechnung** mit dem Abrechnungszeitraum (solange der Versand läuft: „Versand Abrechnung … läuft …“). Die Seite zeigt
die Berichte der letzten 20 Abrechnungen, die nach Einführung des Berichts versendet wurden; frühere Abrechnungen haben
keinen.

Den Bericht öffnest du auch direkt bei der [Abrechnung](05-abrechnung.md#nach-der-abrechnung), dort auch dann,
wenn er unter Nachrichten nicht mehr angezeigt wird: Nach dem Versand heißt der Knopf **SENDEN** **Versandbericht
(Datum)**. Wurden Mails nicht versendet, ist er rot und nennt ihre Zahl, z. B. „Versandbericht · 2 nicht versendet“.
Nach einem fehlgeschlagenen Versand bleibt **Erneut senden**; den Bericht öffnet dann das kleine Symbol daneben.

Die Zeile mit den Zahlen lautet z. B. „Belege 40 · an den Mailserver übergeben 38 · nicht versendet 2“:

| Zahl | Bedeutung |
|------|-----------|
| **Belege** | so viele Belege hat die Abrechnung |
| **an den Mailserver übergeben** | diese Mails hat eegFaktura an den Mailserver abgegeben |
| **nicht versendet** | diese Mails sind nicht hinausgegangen |

Darunter stehen aufklappbar die Mitglieder, bei denen du nachschauen solltest, jeweils mit Mitgliedsnummer, Name,
Adresse und Grund:

- **Nicht versendet:** Die Mail ging nicht hinaus. Gründe sind „Adresse fehlt oder ungültig“, „Domain nimmt keine Mails
  an – Tippfehler?“ (z. B. „gmx.att“ statt „gmx.at“) und „Übergabe an den Mailserver fehlgeschlagen“. Korrigiere die
  Adresse beim Mitglied und gib ihm den Beleg aus dem **DOWNLOAD** (ZIP); ein erneuter Versand der Abrechnung ist nicht
  möglich, wenn andere Mails schon hinausgegangen sind.
- **Teilweise versendet:** Das Mitglied hat mehrere Adressen, die Mail ging an die brauchbaren hinaus, an andere nicht.
  Der Grund nennt, welche Adresse ausgelassen wurde.

Bei mehr als 20 Einträgen je Gruppe steht am Ende „… und N weitere“. Sind alle Mails übergeben, steht dort „Alle Mails
wurden an den Mailserver übergeben.“

**„An den Mailserver übergeben“ heißt nicht „zugestellt“.** Der Bericht zeigt nicht, ob die Mail im Postfach des
Mitglieds angekommen ist („Zustellstatus nicht verfügbar“). Die Mails gehen außerdem gedrosselt hinaus: Bei großen
Abrechnungen kommen die letzten Mails erst einige Stunden nach dem Versand an.

**Domain-Prüfung:** Vor dem Versand prüft eegFaktura für jede Domain, ob sie überhaupt Mails annimmt. Nur wenn sicher
feststeht, dass sie es nicht tut, hält eegFaktura die Mail zurück und zeigt sie im Bericht. Kann die Prüfung nicht
antworten, geht die Mail trotzdem hinaus. Steht im Bericht „Domain-Prüfung nicht oder nur teilweise möglich“, wurden
einige oder alle Domains nicht geprüft; eine falsche Adresse fällt dann nicht auf, sondern kommt vielleicht zurück.
