# Changelog

All notable changes to this guide. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- Pilot release of 27.12.2026 (backend 1.30.0, web 1.41.0) with the pilot hint: member mail „Freigabe fehlt“ (chapter
  E-Mail-Texte, chapter 8); codes 182/183 as hints of a pending metering point and the status „Noch keine bestätigte
  Anmeldung“ (chapters 2 and 8); the two texts of „Mailversand nicht bestätigt“ and new notifications about
  registration and revocation (chapter 7); all response codes in the process history (chapter 8). „Was ist neu?“ lists
  the mail and the hints under „In der Pilot-Zone“. Two quoted confirmation messages in chapter 8 are now paraphrased.
- Chapter „Zugriff von Anbietern“: section „Mehrere Gemeinschaften“ – consent covers every community of the account;
  if not every community commissioned the provider, the commissioning community requests an additional account from
  VFEEG and consents with it. The consent hints follow the sharpened dialog text (platform, 22.12.2026).
- Chapter „Zugriff von Anbietern“: consent of an EEG admin to a registered provider and how to end the access
  (account page → „Anwendungen“), without pilot hint: pilot and production share the Keycloak. „Was ist neu?“ lists it
  under December 2026. The first provider (S4E) is set up on the shared Keycloak since 20.12.2026.
- Chapter 8 „Häufige Ablehnungsgründe“ and the status row „Zustimmung des Mitglieds noch ausstehend.“ in chapter 2
  link to „Datenfreigabe der Mitglieder“ with the guides per grid operator (data release, quarter-hour values).
- Pilot release of 07.12.2026 (web 1.37.0, backend 1.27.0, eda-xp 1.7.0, energystore 1.14.0) with the pilot hint: chapter 6 „Mit
  Viertelstundenwerten“ (export checkbox, off by default, platform#303); chapter 8 „Abbruch durch den Netzbetreiber“
  (ABBRUCH_ECON/ECOF with reasons 203/204) and two rows in „Häufige Ablehnungsgründe“; chapter 2 „Sortierung nach
  Name“ (platform#302) and „Umlaute und Akzente“ in the search, a status row „Die Anmeldung wurde abgebrochen.“;
  dashboard „Vorgewählter Abschnitt“ (switch opens the segment of the last data). „Was ist neu?“ lists the export
  and the abort under „In der Pilot-Zone“; sorting, preselection and search are not listed (rule 3).

### Fixed
- Chapter 8 „Zählpunkt abmelden“: the end can be the current day, at most 30 working days ahead (platform#327), with
  the pilot hint; „Was ist neu?“ lists it under „In der Pilot-Zone“.
- Chapter E-Mail-Texte: new default text of the member mail „Freigabe fehlt“ (platform#328), with the pilot hint and in
  „Was ist neu?“.
- Review of the guide against the released code (23.12.2026): „Stammdaten importieren“ no longer lists the English import
  hints (German with row and column since eegfaktura-backend 1.23.0); chapter 5 names the fifth check „Versorgungslücken“
  (eegfaktura-web 1.40.0); „EEG-Seite“ names the labels of the company number per legal form (eegfaktura-web 1.34.0);
  the chapter table lists „Zugriff von Anbietern“; chapter 7: two general paragraphs moved out of „Versandbericht der
  Abrechnung“; one name for the demo community. The screenshot `abrechnung-pruefung` still shows four checks.
- Chapter 2: the sort list no longer offers „Einzugsart“ and „Ort“, dropped in eegfaktura-web 1.36.0 (02.12.2026,
  prod and pilot).

### Changed
- Production release 2026-12-28 (backend 1.30.0, web 1.41.0): pilot hints removed from chapters 2, 3, 7 and 8; the two entries
  of „Was ist neu?“ moved from „In der Pilot-Zone“ to December 2026.
- Allocation keys above 100 % (code 183) are only mentioned in the table „Häufige Ablehnungsgründe“: they concern older
  communities with a static allocation, new contracts since 05.10.2026 use the dynamic one. The row on the participation factor
  (code 188) now says that the grid operator rejects and what to do.
- Chapter „Stammdaten aus Excel importieren“: the import template is served from this guide (`docs/assets/`) instead of
  the test folder of eegfaktura-backend. README: links to the developer docs removed (no longer public).
- Production release 2026-12-14: pilot hints removed from all chapters, „Was ist neu?“ block December 2026 (#40);
  screenshots `mitglieder-sortierung` (sort „Name“) and `energiedaten-export` (checkbox „Mit Viertelstundenwerten“)
  regenerated from the local stack.
- Production release 2026-11-29: pilot hints removed from all chapters (`snippets/pilot.md` stays for future
  pilot features); „Was ist neu?“ entries moved from „In der Pilot-Zone“ to November 2026 and merged with existing
  entries; the empty section „In der Pilot-Zone“ removed.
- Screenshots regenerated with realistic demo data: the demo community is „EEG Sonnenhang“ with complete master data
  (grid operator Energienetze Steiermark, AT008000), members with names and addresses, tariffs „Mitgliedsbeitrag“,
  „Einspeisung“ and „Bezug Standard“, a joining fee with 20 % VAT. Billing images show the closed quarter Jul-Sep 2026
  with the invoice date 05.10.2026 (`scripts/prepare-local-stack.sql` resets the billing history of the demo community;
  its guard now checks fixture ids instead of the fixture name). Script fixes: the billing images wait for the end state
  of a run, lists and the billing settings are no longer cut off, the participation factor image no longer depends on
  the time of day, the mail text step types a real sentence. Review of #33: consistent messages, no WARN meter, private
  members on CORE, the member images after the billing (joining fee charged as in the billing images), the SEPA dialog
  in full, the contact rows idempotent; optional `scripts/prepare-local-keycloak.sh` for the admin in the user menu.
- Bloat review (Fable), part 2: one home per topic, chapters reorganised; content moved, merged or shortened.
  - Dashboard and EEG page are their own pages (`dashboard.md`, `eeg-seite.md`); chapter 1 keeps login, interface,
    user menu and switching community. Anchor ids stay, the page changes (e.g. `01-anmeldung/#bilanzdifferenz` →
    `dashboard/#bilanzdifferenz`).
  - Chapter 2 in task order (list → create → import pointer → admit → view → metering points → documents → member
    leaves → move/owner change); „Gut zu wissen“ dissolved
    into the sections it belongs to; new sections „Aktiv am …“, „Ein Mitglied tritt aus“, „Zählpunkt verschieben oder
    Besitzer wechselt“.
  - Joining fee: rules only in chapter 4, actions only in chapter 2. Consent ID only in chapter 8. Participation factor
    sum rule only in chapter 8.
  - Chapter 5: invoice date once, as a warning in „Abrechnung durchführen“; new section „Gutschriften und
    Umsatzsteuer“ as the one home of UID, „Privat“/„Firma“ texts and reverse charge (tax-adviser sentence kept).
  - Chapter 8: new section „Monatliche Routine: Daten prüfen“.
- Bloat review (Fable), quick wins: the guide is shorter and easier to scan (docs 1,972 → 1,726 lines, about 75 more
  lines folded into `??? note` blocks).
  - „Was ist neu?“ follows a new rule: one block per month, at most about 8 one-liners with a link, only changes to a
    task, end states only. The rule and the release procedure are in the README.
  - The master data import is its own page („Stammdaten aus Excel importieren“); chapter 2 keeps a short pointer.
  - Folded: model and proximity area, the protocol abbreviations, the measurement series and typical effects, what
    blocks an interval change, the detailed link rules.
  - Paragraph-long table cells shortened (number start value, dashboard tiles, support); new section „Dafür schreibst
    du ein Ticket“ as the single home of the bulk change.
  - Removed: quoted tooltips, button lists, file name patterns, rare dialog cases, the closing pointer in chapter 2,
    the section „Weiterführende Informationen“ in „Einrichtung & Hilfe“ (both links are in the chapters).
  - The dashboard gear is explained once („Anderen Zeitraum für eine Kachel wählen“).
  - Anchors that no longer exist (nothing links to them, external bookmarks land at the page top): `#einzelner-tag`,
    `#sommer-und-winter`, `#nach-energiemenge-sortieren`, `#weiterfuhrende-informationen`,
    `#prozesse-beim-netzbetreiber`, `#was-den-wechsel-aufhalt`, `#nachrichtenarten-in-der-spalte-protokoll`,
    `#typische-effekte`.

### Added
- Chapter 6 „Energiedaten exportieren“, with the pilot hint: the column „registriert“ of the master data export is the
  requested day („Aktiv ab“) for online communities, the grid operator's date stays in „aktiviert“ (platform#272,
  backend 1.23.0).
- Pilot release of 28.11.2026, 16:38 (backend 1.23.0, web 1.31.0, billing 1.14.0), with the pilot hint: „Aktiv ab“ as
  the requested day of the activation for online communities (platform#272). Chapter 2: step 4 of „Neues Mitglied
  anlegen“, „Aktiv am …“ (start is the later of „Mitglied seit“ and „Aktiv ab“, at most 30 working days ahead, nothing
  is sent beyond), new section „Aktiv ab: Wunschtermin und Aktivierungsdatum“ (labels by state, grid operator's date
  after the activation, „Zählpunkt aktiv ab …“, re-activation keeps the first date, offline unchanged), adding a
  metering point to a member; chapter 8 „Zählpunkt aktivieren“ with the new image `prozesse-aktivieren`. „Was ist
  neu?“ lists it under „In der Pilot-Zone“. The demo data set RC100100 online again (as in the fixture), so the meter
  images show the field of an online community.
- Texts for three web fixes of the same pilot release (platform#277, #278, #280), with the pilot hint: chapter 2 „Farben“ (orange while a registration is under way, red only for rejected, revoked or invalid) and
  „Neues Mitglied anlegen“ step 6 („Registrieren“ refused without an added metering point or with an unsaved metering
  point form); chapter 3 „Gut zu wissen“ (hint below the send button when the mails went out with the default text).
  „Was ist neu?“ lists the colours and the registration rule under „In der Pilot-Zone“; the hint is not listed (no
  changed task).
  The pilot hints of step 6 and „Gut zu wissen“ sit in the affected list item, not under the heading.
- Pilot release of 28.11.2026 (web 1.30.0, billing 1.13.1, eda-xp 1.6.1), chapter 5 with the pilot hint: „Format der
  Dateien“ (SEPA in ISO 20022 version 2019, pain.008.001.08 / pain.001.001.09) and „Kopf je Zählpunkt“ (equipment
  number back in the block header, discount in the same parenthesis). „Was ist neu?“ lists both under „In der
  Pilot-Zone“. eda-xp 1.6.1 (process date, no DateTo) changes nothing an admin operates, so it is not listed.
- Taken over from the BookStack FAQ before it is deleted (only tips that are still valid and add value; each checked
  against the current code): chapter 1 „Verteilt“ in the dashboard; chapter 2 a later start date with „Aktiv am …“
  (at most 30 working days ahead), member fee and metering point fee are never prorated, bulk change of SEPA mandate
  data by the support; chapter 4 bulk tariff change by the support; chapter 5 numbering start value, a document date in
  the past (e.g. 31.12.) and its own date field for the final run, IBAN printed shortened, plant name for cost
  centres; „Einrichtung & Hilfe“ the bulk change in the support table.
- Chapter 6: the series „Anteil gemeinschaftliche Erzeugung“ and where the export names the series („Metercode“).

### Changed
- BookStack „Hintergrundwissen“ reduced to background only: the guide no longer links the pages „Energiedaten
  herunterladen“ (the export names its series in plain text), „Datenkontrolle Energie“ (in the month view of the
  dashboard each bar is a day and unbalanced days carry „!“; the check before billing covers completeness) and „Prozess
  History“ (covered by chapter 8). Chapter 8: the monthly routine now uses the dashboard; chapter 1 says what a bar
  stands for per period.
- Links to docs.eegfaktura.at point to the renamed BookStack book „Hintergrundwissen“ (`/books/hintergrundwissen/…`,
  formerly „Workflow/Prozesse“); the old addresses redirect, the new ones do not depend on it.

### Fixed
- Review of the whole guide against the current code and the ebUtilities process descriptions valid since 05.10.2026
  (tracking workspace W-261126-mm1): 69 findings, 65 corrected, one commit per chapter.
  The most important:
  - chapter 5: a producer with UID does not get an automatic reverse-charge credit note; only the „Firma“ texts are
    used, VAT comes from the tariff, eegFaktura prints no reverse-charge note by itself;
  - chapter 2: the step „Hinzufügen“ when registering a member, the field „Aktiv am …“, colours of the metering point
    cards as the code shows them today (platform#277);
  - chapter 8: codes 182/183 as eegFaktura shows them today (platform#276), the process history columns, ABBRUCH_ECON;
  - chapters 1 and 6: „EVU“ in the overview is the surplus; where the period is chosen; the producer card text;
  - chapters 3, 5, 7: invoice mail placeholders and copy, sending again, SEPA prerequisites, missing message types;
  - „Was ist neu?“: the P2P/EVA entry of 08.11.; new entries „Menü: Handbuch“ and „Zählpunkt hinzufügen:
    Teilnahmefaktor vorbelegt“ (web 1.28.0/1.28.1, 25.11.2026);
  - overview page: community types EEG, BEG, GEA (P2P/EVA with limits), „Was ist neu?“ in the chapter table, the
    menu entry „Handbuch“;
  - codes 182/183: chapters 2 and 8 now agree (do not delete, do not re-register), one warning box in chapter 8.
  Not changed yet: the EDA link under „Einrichtung & Hilfe“ (waits for confirmation which EDA form applies).

### Changed
- `mkdocs.yml`: `validation` reports broken anchors as warnings, so `--strict` catches them.

### Added
- Consolidation with the BookStack book „Workflow/Prozesse“ on docs.eegfaktura.at (the guide is the leading
  documentation; BookStack keeps background knowledge only). Taken over from there:
  - chapter 1: how to read the bars of „Lastverlauf“ and „Tagesverlauf“;
  - chapter 2: create the tariffs first; remind a member whose consent is pending; without a smart meter the
    completion can take long; after a direction change pick a tariff of the new direction (the old one stays);
  - chapter 4: proven practice when changing tariffs; link to the VAT background page;
  - chapter 6: link to the OBIS background page;
  - chapter 7: no answer after hours → support;
  - chapter 8: choose a large enough period in the process history; „Noch kein fernauslesbarer Zähler eingebaut“ gets
    its own row — a hint, not a rejection (EC_REQ_ONL: the registration continues), also for a smart meter not yet
    in operation; participation limit 5; a monthly data check routine; links to the
    BookStack pages on messages and data control;
  - „Einrichtung & Hilfe“: contract templates of the coordination office; new section „Weiterführende
    Informationen“ with the BookStack pages that remain.
- Chapter 2, master data import: the columns `MandatRef` (mandate reference) and `MandatDat` (mandate date) are
  documented; the import read them already. For `CORE`/`B2B` both should be filled.
- Chapter 2, „Import zuerst mit wenigen Mitgliedern testen“: test the master data import with two or three members
  (status `NEW`), check them, delete them with „Nein, Löschen“, then import all; members imported as active cannot
  be deleted by the community (platform#264).
- Member list sort by energy (platform#259, eegfaktura-web 1.27.0, pilot): new section „Nach Energiemenge sortieren“
  in chapter 2 (pilot hint), the sort list there names „Energiemenge“; „Was ist neu?“ lists it under „In der
  Pilot-Zone“. The screenshot of the sort menu still shows the earlier state.
- Dashboard summer and winter (platform#258, pilot): new section „Sommer und Winter“ in chapter 1 (pilot hint):
  summer and winter in the list „Halbjahr“ of „Lastverlauf“ and „Tagesverlauf“; „Was ist neu?“ lists it under
  „In der Pilot-Zone“.

### Changed
- Chapter 4, „Einen Tarif anlegen“ (tracking web 261126-mm2): the tariff name allows umlauts and ß (platform#228);
  the guide still said „ohne Umlaute“. Pre-existing wrong statement.
- Chapter 2, „Gut zu wissen“, member without e-mail (tracking web 261126-mm1): „leave the field empty“ cannot be done,
  the form requires an e-mail. Now: only the master data import creates a member without e-mail; it gets no mails;
  no made-up address. Pre-existing wrong statement.
- Chapter 2, import: an existing member does not get „only the new metering points“ — if it already has one of the
  file's metering points, nothing is imported for it (error under Nachrichten). Pre-existing wrong statement.
- Pilot hint removed with the prod release of 21.11.2026 (web 1.27.0): „Nach Energiemenge sortieren“ applies to
  all; „Was ist neu?“ lists it under „Herbst 2026 (seit 21.11.2026)“. The screenshot of the sort menu still shows the
  earlier state.
- Pilot hints removed with the prod release of 19.11.2026 (web 1.26.0, backend 1.20.0, billing 1.13.0, eda-xp 1.6.0):
  „Sommer und Winter“ and „Begründung“ apply to all; „Was ist neu?“ lists them under „Herbst 2026 (seit 19.11.2026)“,
  with „Aktiv ab“ and the joining fee text. Chapter Tarife: new field „Bezeichnung auf der Rechnung“ of the joining
  fee (platform#260). The screenshot of the tariff dialog still shows the earlier state.
- Revoke reason (eegfaktura-backend#127, eegfaktura-web#245, eegfaktura-eda-xp#59, pilot): „Zählpunkt abmelden“ no longer
  says the „Begründung“ is not sent; new section „Begründung“ (pilot hint): sent to the grid operator, stored in the
  process history, at most 50 characters, no personal data. „Was ist neu?“ lists it under „In der Pilot-Zone“.
- „Aktiv seit“ of a metering point is now called „Aktiv ab“ (eegfaktura-web, platform#257): the date often lies in
  the future when a metering point is added; also in the member list sort „Aktiv ab (neueste zuerst)“.
- Pilot hints removed with the prod release of 11.11.2026 (web 1.23.1, backend 1.18.0, billing 1.11.0): the sections
  „Suche“, „Zählpunkt vor dem Registrieren ändern oder entfernen“ and „Abrechnungsintervall wechseln“ apply to all;
  „Was ist neu?“ lists the entries under „Herbst 2026 (seit 11.11.2026)“.
- P2P and EVA (platform#255): all functions as for an EEG, billing as a preview only; chapter 1 „Peer-to-Peer und
  Eigenversorgung“, a note under „Abrechnung durchführen“ and an entry in „Was ist neu?“.
- Pilot features of 10.11.2026 (web 1.23.0/1.23.1, backend 1.18.0, billing 1.11.0): member number in brackets in the
  member list; search with several terms (new section „Suche“, pilot hint); correct or remove a metering point before
  „Registrieren“ (new section, pilot hint) and „Bank (optional)“; „Beitrittsgebühr nachverrechnen“ only for members
  already billed with energy; master data export sorted by member number; thousands separator on new invoices;
  „Gemeinschaft wechseln“ always in the user menu; a „Gut zu wissen“ hint for a metering point that is already
  assigned. „Was ist neu?“ lists them under „In der Pilot-Zone“. Screenshots of the member list, the registration
  and the user menu still show the earlier state.
- EEG page without the card „Einstellungen“ (platform#245, pilot): the interval is „Abrechnungsintervall“ under
  „Allgemeines“ (chapters Anmeldung & Oberfläche, Abrechnung, „Was ist neu?“ with the pilot hint). The section keeps the
  id `abrechnungszeitraum-wechseln`, so the help link of eegfaktura-web and older links still land there. The
  screenshot of the EEG page still shows the earlier state. „Gemeinschaft wechseln“ no longer points to the removed
  select on the EEG page.
- CI: the dependency scan (Trivy + OSV-Scanner) no longer gates the deploy. It runs for pull requests, weekly and by
  hand; a merge to `main` publishes after the strict build only. On 08.11.2026 a 504 from the OSV-Scanner download
  held back the published guide (the pilot hints stayed online) although the build was green.

### Changed
- Production release of 08.11.2026: the pilot features of 06.–08.11.2026 are live everywhere. The hint „Derzeit nur in
  der Pilot-Zone“ is removed from all sections (`--8<-- "pilot.md"`), „Was ist neu?“ lists them under „Herbst 2026
  (seit 08.11.2026)“. `snippets/pilot.md` stays for the next pilot features. Screenshots of the user menu, the
  community picker and the dashboard still show the earlier state (follow-up).

### Added
- Standard for features that run only in the pilot zone (README „Features in the pilot zone“): shared hint
  `snippets/pilot.md` („Derzeit nur in der Pilot-Zone“), included with `--8<-- "pilot.md"` (pymdownx.snippets, part
  of the pinned pymdown-extensions) under each heading; removed by deleting those lines at the production release.
- Pilot features of 06.–08.11.2026, each with the hint: Abrechnungszeitraum wechseln with the 12-month gap rule and the
  first open period after the change (web 1.20.0–1.21.0, backend 1.16.0–1.17.0); Zählpunkt abmelden — inactive only
  after the grid operator's answer, reason of a rejection (platform#238); Dashboard „Übersicht EEG“ with today's
  state; EEG-Seite „Modell“ (long form) and „Nahebereich“ (ElWG names), P2P/EVA without billing (platform#229);
  „Gemeinschaft wechseln“ with a search field and „Aktuelle Gemeinschaft“ in the user menu (platform#241). „Was ist
  neu?“ lists them under „In der Pilot-Zone“.
- Abrechnung: section „Abrechnungszeitraum wechseln“ (vfeeg-development/eegfaktura-platform#230; the dialog in
  eegfaktura-web links to its anchor `#abrechnungszeitraum-wechseln`): who can change the interval, from when the new
  one applies (start of the period after the last final billing, everything before billed; example monthly →
  quarterly), what blocks it (open periods, a running calculation; a preview does not), what stays (documents,
  numbers, exports) and that membership fee, metering-point fee and free kWh are charged per run, so the yearly amount
  changes with the interval. The decision and informing the members are the community's matter. Anmeldung → EEG-Seite
  no longer calls the interval „fest eingestellt“ and links the section. Published with the pilot hint (see above).

### Removed
- Mitglieder & Zählpunkte, Prozesse: the offline registration with an activation code (checkbox
  „Offline-Registrierung“, field „Aktivierungs-Code“, ONLINE/OFFLINE switch in „Zulassen“) — grid operators no longer
  support it; eegFaktura registers metering points online only (eegfaktura-web#246, eegfaktura-backend#129).
  „Was ist neu?“ has a short note.
- Überblick: the role "Mitglied mit Zugang" — eegFaktura has no member login today; the guide names EEG-Admins only.

### Added
- Aspects of the previous guide (docs.eegfaktura.at), each checked against the code: new page Einrichtung & Hilfe
  (connection via the VFEEG KEP, members' data release with links to the grid-operator guides, data protection,
  support channels); Excel master-data import and practical cases in chapter 2; protocol codes, rejection reasons
  with what to do and typical lead times in chapter 8; measurement series and typical data effects in chapter 6;
  document contents, `##` line breaks and SEPA terms in chapter 5. Not taken over: statements the code contradicts
  (e.g. a placeholder e-mail for members without e-mail, cells as text in the import, a QoV sheet, 16:00 limit).
- Chapters Tarife, Abrechnung, Energiedaten, Nachrichten and Prozesse beim Netzbetreiber; section Dokumente in
  Mitglieder & Zählpunkte. `scripts/prepare-local-stack.sql` adds the demo data they need to the local stack (a consumer
  tariff, tariffs on all metering points, billing settings); the billing screenshots create a preview and, once, a final
  billing run there.

- First version (decided 2026-10-26): MkDocs Material in the style of the member-onboarding user guide, deploy to
  GitHub Pages, Playwright screenshot script against a local stack with fixture data. Chapters: Überblick,
  Anmeldung & Oberfläche, Mitglieder & Zählpunkte, E-Mail-Texte.
- Differences to the onboarding guide: the theme font is committed (Roboto, no request to Google), no repository link
  in the header, no Mermaid diagrams (would load an unpinned script from unpkg.com) — the published site makes no
  external request. CI scans the pinned packages with Trivy and OSV-Scanner; only the deploy job can write.
- CI scan findings fixed before the first release: pymdown-extensions 10.21.3 → 11.0.1 (PYSEC-2026-3609, -3654);
  `requests` with certifi (PYSEC-2026-4320) dropped, it is only used by plugins this site does not enable.

### Changed
- Brought in line with the production release of 29.10.2026 (web 1.18.0, backend 1.13.0, billing 1.7.0), each point
  checked against the code: joining fee in the member tariff, its status line and actions in the member details and the
  two export columns (chapters 2, 4, 5, 6); member list „Anzeige“ (Standard / Alle / Aktive / Inaktive) and tooltips;
  billing always covers the whole community, € switch tooltip, no run without energy, final runs one at a time
  (chapter 5); drag & drop and the sheet name in the import dialog, drag & drop for contracts (chapters 2, 6); grouped,
  sorted and searchable tariff list (chapter 4); new mail images start small (chapter 3); „Was ist neu?“ lists the
  release. Screenshots of the changed screens retaken on the local stack at the release state;
  `scripts/prepare-local-stack.sql` gives the fixture member tariff a joining fee, the screenshot scripts follow the new
  member list (no check boxes, „Anzeige“) and add `tarife-beitrittsgebuehr.png`.
- Brought in line with the production release of 28.10.2026 (web 1.14.0, backend 1.10.0, billing 1.5.0), each
  point checked against the code: member list filters Alle/Aktive/Inaktive and the new sort options (chapter 2);
  mail texts: font size, image size, pasting/dropping images, fixed footer, link rules, 3 images and no PDF for
  member mails (chapter 3); dashboard membership fees (chapter 1); 0 % VAT for tariffs without „Umsatzsteuer
  anführen“ (chapter 4); ZIP file names (chapter 5); direction and equipment name in the process selections, date
  and time in the process history (chapter 8); „Was ist neu?“ now describes the production state instead of
  „pilot only“. Screenshots retaken on the local stack at the release state.
- Screenshots: window 1440 px wide; a page is shot in full height (the window grows to the content, up to 2400 px)
  instead of being cut off at 800 px. A failed step leaves a debug image in `.cache/`.
