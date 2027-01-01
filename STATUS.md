# Playboy Archiv -- Projektstatus

Stand: 2027-01-01
Referenz-Commit: `e1665892855e25e03ebb06d9c65858996b7d583a`

> Verbindliche Übergabedatei. Vor neuer Arbeit `AGENTS.md` lesen, Referenz mit `main` vergleichen und aktuelle Dateien abrufen. Vollständige Ersatzdateien liefern; Benutzer lädt selbst hoch. Nicht direkt pushen. APK ausschließlich als Update installieren, niemals deinstallieren.

## Bestätigter Ausgangsstand: Build 629

Vorschaukarte, Weglassen leerer Zusammenfassungsbereiche und Erklärung am Ende sind auf main angekommen: www/index.html Git-Blob b56cdc0f85bd133d5c758b8b7b5982723fa26d50, STATUS.md c65503745aba76b9077e464282cddf7d35729ace. Seit Referenz a55992b nur diese beiden Dateien in zwei Upload-Commits verändert. Finaler vollständiger Build **629**, Lauf **53136696811**, einschließlich APK-Prüfung, Signierung und Upload erfolgreich. Benutzer arbeitet weiter im Archiv und wünscht die folgenden Verbesserungen anhand der Shootingverwaltung und Printartikelansicht.

Lebendiges Archiv bleibt das Ziel. Automatische Foto-/Video-/3D-Körpermaßermittlung bleibt entfernt. Manuelle Profilwerte, Medien und Archivfunktionen bleiben erhalten.

## Neue Änderung vorbereitet: Fotografen an Shootings und Zählerdarstellung

Benutzerwunsch: Fotografen auf Shootingkarten wie bei Printartikeln anzeigen, überflüssigen „Prüfen“-Button entfernen, in der Archivzusammenfassung normales x statt Multiplikationszeichen verwenden und Rubrikanzahlen ergänzen.

### Shootingkarten

- Alle vier Shootingkarten-Vorlagen in der Verwaltung zeigen nun die im Shooting erfassten Fotografen mit Kamerasymbol und Namenszeile im Stil der Printartikel. Dazu gehören die normale Shootingliste und die vorhandenen Karten in älteren Direktzuordnungs-/Überführungsansichten. Doppelte Credits werden nicht mehrfach angezeigt, fremde Rollen und namenlose Datensätze nicht als Fotograf ausgegeben. Namen bleiben HTML-maskiert.
- Die vier redundanten **„Prüfen“**-Buttons entfernt. Wichtig: Der normale Button war nicht nur Migration, sondern öffnete die regulären Shootingdetails. Daher bleiben die bestehenden Öffnungsaktionen auf Karteninhalt bzw. Vorschau samt Handlern erhalten. Shootingdetails sind per Antippen weiterhin erreichbar. Bearbeiten, Löschen, Videoaktionen und Medienöffnung bleiben erhalten.
- Echte Überführungsfunktionen und „In Beitrag überführen“ NICHT entfernt. Keine Datenmigration gestartet, kein vorhandenes Shooting/Medium gelöscht oder umgehängt. Nur die überflüssigen zusätzlichen Öffnungsbuttons entfernt.

### Archivzusammenfassung

- Häufigkeiten bei Fotografen und gemeinsamen Models mit normalem **1x, 2x** statt 1×, 2×.
- Zusätzlich positive Gesamtzahl **Rubriken** im Zählblock. Unter „Rubriken“ pro Rubrik die Zahl der zugeordneten Beiträge als „Rubrikname • 2x“.
- Zählung pro Rubrik: tatsächliche zugeordnete Beiträge für das Model, jeweils einmal pro Beitrags-ID. Alte direkte Shootingzuordnungen werden zusätzlich nur gezählt, soweit dasselbe Shooting in dieser Rubrik noch nicht über einen Beitrag abgebildet ist. Zwei eigenständige Beiträge desselben Shootings sind zwei Beiträge; eine Galerie plus Video desselben Beitrags erhöht die Zahl nicht. Gleichnamige Rubriken/Fakten werden weiterhin zusammengefasst, dabei IDs per Set dedupliziert.
- Nur bestätigter Rubrikname ohne konkret zugeordneten Beitrag/Shooting bleibt ohne erfundene Häufigkeit sichtbar. Keine automatische Annahme „1x“ und keine Summe aus nicht eindeutig zuordenbaren Faktenmengen. Der Gesamtzähler zählt bekannte unterschiedliche Rubriknamen.
- Die Berechnung liefert zusätzlich reine UI-Daten `seriesEntries` mit Name/Zahl; die bisherige `series`-Namensliste bleibt erhalten. Alle übrigen Foto-/Video-/Shooting-/Print-/Zusammenarbeits-/Titelregeln unverändert. Vorschau/Mehr anzeigen, Weglassen von Null-/Leerbereichen und Erklärung am Ende bleiben erhalten.

Nur **www/index.html** funktional geändert, **STATUS.md** aktualisiert. Keine Änderung an Profil-/Archivdaten, Quellen, Coverimport, Artikelanzeige, nativen Dateien, Workflows, Signierung, Archivschema oder Speichersystemen.

### Verifikation und Grenzen

- Beide Inline-JavaScript-Blöcke mit Node syntaxgeprüft; die vier redundant beschrifteten Prüfen-Buttons fehlen, die zugehörigen Öffnungsattribute/Handler der Karten bleiben erhalten.
- Bestehenden vollständigen JSDOM-/fake-IndexedDB-Zusammenfassungstest erweitert. Bisherige Foto-/Video-/Shooting-/Print-/Titel-/Zusammenarbeitsfälle sowie Vorschau/Leerzustände weiter erfolgreich. Normales x und zusätzliche Rubrikzahl geprüft; konkrete Beiträge, alte Direktshootings und nur bestätigter Name ergeben die erwarteten Häufigkeiten.
- Mischfall derselben Rubrik mit altem Shooting und bereits neuem Beitrag desselben Shootings zählt nicht doppelt. Mehrere echte Beiträge zählen getrennt, gleichnamige zusätzliche Verknüpfungen nicht mehrfach.
- Shootingverwaltung mit doppeltem Fotografencredit und anderer Berufsrolle geöffnet: genau eine richtige Fotografenzeile. Bearbeiten/Löschen vorhanden, kein Prüfen-Button; Antippen der Karte öffnet weiterhin Shootingdetails mit Fotograf. Zustand vor/nach unverändert, keine Datenmutation durch Anzeigen/Öffnen.
- JSDOM hat die bekannte CSS-Parsergrenze. Kein echter Handy-Layouttest und kein vollständiger lokaler Android-/Gradle-Build. Build 629 bestätigt die Ausgangsbasis, nicht diese vorbereitete Änderung.

## Lieferung und nächster Schritt

Zwei vollständige Ersatzdateien:
1. **index.html** → **www**.
2. **STATUS.md** → **Hauptverzeichnis**, zuletzt.

Nach Benutzerupload beide Git-Blobs gegen die aktuelle Lieferung prüfen, main erneut abrufen und finalen vollständigen Build inklusive Signierung prüfen. Erst dann genaue neue APK-Nummer nennen. APK ausschließlich als Update installieren; keine Zwischenbuilds empfehlen.

Handytest: Verwaltung → Shootings → Fotograf unter der Medienanzahl sichtbar, Prüfen entfernt, Bearbeiten/Löschen erreichbar. Karteninhalt antippen → normale Details müssen öffnen. Profilzusammenfassung öffnen → 1x/2x, Gesamtzahl der Rubriken und bekannte Beitragshäufigkeiten pro Rubrik prüfen. Bei abweichenden Rubrikzahlen konkrete Beitrags-/Altzuordnungen untersuchen; keine Archivdaten automatisch verändern.

---

## Historische Übergabe vor der Shooting-/Zähleranpassung

Die folgenden Stände werden zur Nachvollziehbarkeit bewahrt. Frühere Prüfen-Buttons auf Shootingkarten, Multiplikationszeichen und reine Rubriknamen ohne konkrete Häufigkeit sind durch die oben beschriebene Darstellung ersetzt. Historische Maßforschungspläne bleiben verworfen.

# Playboy Archiv -- Projektstatus

Stand: 2027-01-01
Referenz-Commit: `a55992b0818e635614ebc76aa4583b152fec91ab`

> Verbindliche Übergabedatei. Vor neuer Arbeit `AGENTS.md` lesen, Referenz mit `main` vergleichen und aktuelle Dateien abrufen. Vollständige Ersatzdateien liefern; Benutzer lädt selbst hoch. Nicht direkt pushen. APK ausschließlich als Update installieren, niemals deinstallieren.

## Bestätigter Ausgangsstand: Build 627

Die Archivzusammenfassung ist auf main angekommen: www/index.html Git-Blob 4f1f8d29861ef623fa3151fe690d262d4ce1891c, STATUS.md 4b70ffb4781956ed7b75325b59a20a5309e08aec. Seit Referenz d552f09 nur diese beiden Dateien in zwei Upload-Commits verändert. Finaler vollständiger Build **627**, Lauf **53134190370**, einschließlich APK-Prüfung, Signierung und Upload erfolgreich. Benutzer hat die Zusammenfassung ausdrücklich als funktionierend bestätigt und wünscht die folgenden Darstellungsänderungen anhand zweier Screenshots.

Lebendiges Archiv bleibt das Ziel. Automatische Foto-/Video-/3D-Körpermaßermittlung bleibt entfernt. Manuelle Profilwerte, Medien und Archivfunktionen bleiben erhalten.

## Neue Darstellungsanpassung vorbereitet: Vorschau und nur belegte Einträge

Benutzerwunsch:
1. Archivzusammenfassung wie die Kurzbio bereits teilweise sichtbar, mit „Mehr anzeigen“.
2. Angaben ohne Einträge vollständig weglassen, insbesondere Videos mit Nullwert und leere Titel-/Rubrikbereiche.
3. Erklärung „Fotos und Videos zählen zugeordnete Mediendateien, Zusammenarbeiten je gemeinsamem Shooting.“ ganz ans Ende setzen.

### Umsetzung in www/index.html

- Bisheriges vollständig geschlossenes details/summary-Element durch eine Vorschaukarte mit denselben bestehenden Kopf-, Inhalts-, Verlaufs- und „Mehr anzeigen“-Klassen wie die Kurzbio ersetzt. Anfangs eingeschränkte Inhaltshöhe mit weichem Verlauf; Kopf bzw. „Mehr anzeigen“ öffnet den gesamten Inhalt. Der Kopf schließt wieder zur Vorschau. Buttons sind beschriftet und der Kopf pflegt aria-expanded/aria-controls.
- Wiederholtes Rendern desselben Models erhält den offenen Zustand. Beim Wechsel zu einem anderen Model startet die Zusammenfassung wieder als Vorschau. Kein zusätzlicher Archiv-/Datenbankeintrag oder dauerhafter Zählzustand.
- Nur positive Zählungen werden angezeigt. Leere Hauptbereiche und leere Untergruppen (Fotografen/Models) entfallen einschließlich Überschrift und bisheriger „Noch keine …“-Hinweise. Wenn ein Profil überhaupt keine zusammenfassbaren Einträge hat, wird die ganze Karte ausgeblendet. Ein Profil nur mit Titeln zeigt weiterhin seine Titel, ohne leeren Zählblock.
- Die Erklärung zur Zählweise ist das letzte Element im gesamten Zusammenfassungsinhalt, nach allen vorhandenen Listen. Keine Erklärung mehr zwischen den Zählungen und Zusammenarbeiten.
- Die Berechnungsfunktion `buildModelArchiveSummary` wurde gegenüber main bytegleich erhalten. Nur Präsentation/Öffnen/Schließen/CSS der Zusammenfassung geändert. Bestehende unbekannte Daten innerhalb echter Einträge (z. B. noch nicht erfasste Artikelseiten) werden nicht erfunden oder gelöscht.

Nur **www/index.html** funktional geändert, **STATUS.md** aktualisiert. Keine Änderung an Zählregeln, Profil-/Archivdaten, Quellen, Coverimport, Artikelanzeige, nativen Dateien, Workflows, Signierung, Archivschema oder Speichersystemen.

### Verifikation und Grenzen

- Beide Inline-JavaScript-Blöcke mit Node syntaxgeprüft; Berechnungsfunktion direkt mit aktueller main-Basis verglichen und unverändert bestätigt.
- Bestehenden vollständigen JSDOM-/fake-IndexedDB-Zusammenfassungstest an die gewünschte Darstellung angepasst: sämtliche bisherigen Zähl-/Zuordnungsfälle bleiben erfolgreich. Vorschauklassen wie Kurzbio, Mehr-anzeigen-/Kopftoggle, ARIA-Zustände, Erhalt bei gleichem Model und Rückkehr zur Vorschau bei Modelwechsel geprüft.
- Profil nur mit Foto/Shooting/Fotograf: keine Video-/Print-Nullzeilen, keine leeren Titel-/Rubrik-/Model-Untergruppen. Reines Titelprofil ohne Zählblock sowie ganz leeres Profil ohne Karte geprüft. Erklärung jeweils genau einmal und als letztes Element. Keine Datenänderung durch Anzeigen/Öffnen/Schließen.
- JSDOM hat die bekannte CSS-Parsergrenze. Das prüft DOM-Verhalten, nicht die tatsächliche optische Vorschau auf dem S25. Kein vollständiger lokaler Android-/Gradle-Build. Build 627 bestätigt die Ausgangsbasis, nicht diese vorbereitete Darstellungsanpassung.

## Lieferung und nächster Schritt

Zwei vollständige Ersatzdateien:
1. **index.html** → **www**.
2. **STATUS.md** → **Hauptverzeichnis**, zuletzt.

Nach Benutzerupload beide Git-Blobs gegen die aktuelle Lieferung prüfen, main erneut abrufen und finalen vollständigen Build inklusive Signierung prüfen. Erst dann genaue neue APK-Nummer nennen. APK ausschließlich als Update installieren; keine Zwischenbuilds empfehlen.

Handytest: Profil öffnen → Zusammenfassung muss bereits einen Ausschnitt mit Verlauf und „Mehr anzeigen“ zeigen. Vollständig öffnen und wieder schließen. Beispielprofil ohne Videos/Titel/Rubriken darf keine entsprechenden Null-/Leerbereiche zeigen. Erklärung muss erst nach dem letzten vorhandenen Abschnitt erscheinen. Zu anderem Model wechseln; Zahlen/Listen müssen korrekt bleiben und wieder in Vorschau starten.

---

## Historische Übergabe vor der Vorschauanpassung

Die folgenden Stände werden zur Nachvollziehbarkeit bewahrt. Frühere vollständig zugeklappte Zusammenfassungen und Null-/Leerhinweise sind durch die oben beschriebene Darstellung ersetzt. Historische Maßforschungspläne bleiben verworfen.

# Playboy Archiv -- Projektstatus

Stand: 2027-01-01
Referenz-Commit: `d552f09d50290c9af2d0b9d6d8d506172bf94832`

> Verbindliche Übergabedatei. Vor neuer Arbeit `AGENTS.md` lesen, Referenz mit `main` vergleichen und aktuelle Dateien abrufen. Vollständige Ersatzdateien liefern; Benutzer lädt selbst hoch. Nicht direkt pushen. APK ausschließlich als Update installieren, niemals deinstallieren.

## Bestätigter Ausgangsstand: Build 625

Direktes Hinzufügen/Ändern von Printcovern ist auf main angekommen: www/index.html Git-Blob a2844532a89ef569293cb263e2e4781560e02bcf, STATUS.md 080f9944a54a6c3697cc1c4ff04b0b4b08525292. Seit Referenz 2256f97 nur diese beiden Dateien in zwei Upload-Commits verändert. Finaler vollständiger Build **625**, Lauf **53124839562**, einschließlich APK-Prüfung, Signierung und Upload erfolgreich. Benutzer hat das Hinzufügen des Covers ausdrücklich als funktionierend bestätigt. Reihenauswahl, Quellensuche und Artikel-Seitenanzeige bleiben ebenfalls im aktuellen Stand enthalten.

Lebendiges Archiv bleibt das Ziel. Automatische Foto-/Video-/3D-Körpermaßermittlung bleibt entfernt. Manuelle Profilwerte, Medien und Archivfunktionen bleiben erhalten.

## Neue Änderung vorbereitet: aufklappbare Archivzusammenfassung im Profil

Benutzer wünscht anstelle des Erschließungsgrads eine nützliche Zusammenfassung der vorhandenen Modeldaten: Foto-/Video-/Shooting-/Printanzahl, Zusammenarbeiten mit Fotografen und Models samt Häufigkeit, Titel mit Zeitangaben, Rubriken sowie Printausgaben gruppiert nach Reihe mit Artikelseiten.

### Darstellung

- Bisherige Erschließungsgradkarte einschließlich zugehöriger Berechnung und ausschließlich dafür verwendeter Hilfsfunktionen/CSS entfernt.
- An ihrer Stelle **„Archivzusammenfassung“**, zunächst zugeklappt. Natives zugängliches details/summary-Element, auf dem Handy antippbar und per Tastatur bedienbar. Öffnen bleibt beim Neurendern der Profilinhalte erhalten; keine zusätzliche Archivmetadaten-Speicherung dafür.
- Aufgeklappt vier Zählungen: Fotos, Videos, Shootings, Printausgaben. Danach Zusammenarbeit mit Fotografen und Models („Name • n×“), nach Häufigkeit und Name sortiert. Eigenes Model wird nicht als Zusammenarbeitspartner aufgeführt.
- Titel nach Klasse gruppiert (z. B. Cyber Girl, Special Editions Model), mit of the Week/Month/Year und gespeicherter Datums-/Zeitraumangabe. Exaktes ISO-Wochendatum wird als deutsches Datum angezeigt; Monats- und Jahrestitel behalten ihre vorhandene Genauigkeit. Fehlende Zeitangaben werden kenntlich gemacht, nicht erfunden.
- Rubriken als Namensliste; Printausgaben nach Reihe gruppiert mit Ausgabenkennung/Zeitraum und den für dieses Model erfassten Artikelseiten. Mehrere Artikel derselben Ausgabe ergeben nur eine gezählte Printausgabe, eindeutige Seitenangaben werden gemeinsam aufgelistet. Coverbeteiligung ist separat als „Cover“ sichtbar, fehlende Artikelseiten werden kenntlich gemacht.
- Leeres Profil zeigt Nullwerte und passende Leerhinweise. Die bisherige separate Karte „Bestätigte Fakten“ samt Korrektur/Zurückziehen bleibt unverändert erhalten.

### Zähl- und Zuordnungsregeln

- Grundlage ist das gesamte zugeordnete Archiv des gewählten Models, unabhängig von Filtern/aktuellem Archivtab. Berechnung erfolgt nur lesend aus vorhandenen Metadaten; keine Statistiken persistiert, kein Datenbank-/Schemawechsel und keine Änderung bestehender Model-/Archiv-/Faktendaten.
- Shootings werden je archiviertem Shooting einmal gezählt, auch wenn dort noch keine Mediendateien liegen. Zusammenarbeiten ebenfalls je gemeinsamem Shooting, nicht pro Galerie, Datei, Video oder Artikel. Doppelte Model-/Fotografen-IDs innerhalb eines Shootings erhöhen die Häufigkeit nicht. Fotografen stammen aus Shootingcredits sowie expliziten Fotografencredits zugehöriger Werke; reine andere Rollen werden nicht mitgezählt. Nicht vorhandene Personen-/Modeldatensätze werden nicht als Namen erfunden.
- Fotos/Videos zählen eindeutig zugeordnete Medienobjekte, keine leeren Galerie-/Video-Platzhalter und keine behaupteten Mengen aus Research/Fakten. Gleiche ID bzw. vorhandener gleicher Fingerprint wird über mehrere Verknüpfungen nur einmal berücksichtigt. Bild-/Videotyp nach MIME, bei unbekanntem Typ nach bekannter Dateiendung; PDFs werden nicht als Fotos gezählt. Das ist keine Prüfung, ob alle Binärdateien physisch noch vorhanden sind.
- Berücksichtigt werden direkte Modelmedien, direkte Shootingmedien und zugeordnete Galerie-/Videomedien. Beidseitige bzw. nur inverse Links werden gelesen. Eigene Modelzuordnungen eines Werks und Ausschlüsse werden beachtet, sodass eine importierende Model-ID nicht allein Dateien aus einem ausdrücklich ausgeschlossenen Werk zurückzählt. Bei expliziter Covermodelzuordnung zählt das Covermedium ebenfalls als Foto; ein bloßer Artikel im Heft macht das Cover nicht zum Foto dieses Artikelmodels.
- Für Printartikel haben explizite Artikelmodels Vorrang vor allen Models eines zugewiesenen Gruppenshootings. Ohne explizite Artikelmodels werden Shooting-/Werkzuordnungen verwendet. Ausgabe zählt über passenden Artikel, Covermodel oder direkte ältere Modelzuordnung; bloß andere Models in derselben Ausgabe begründen keine Zusammenarbeit oder zusätzliche Zuordnung.
- Titel/Rubriken kommen aus realen Model-/Shooting-/Beitragsverknüpfungen sowie aktiven bestätigten Archivfakten. Verknüpfte Fakten und entsprechende Archivobjekte werden nicht doppelt gelistet. Identische ausreichend datierte Titel werden zusammengefasst; mehrere undatierte Vorgänge werden nicht ohne Beleg zu einem zusammengelegt. Zurückgezogene Archivfakten werden nicht verwendet. Namensgleiche Rubriken werden einmal mit der vorhandenen kanonischen Schreibweise gezeigt. Offene Research-Behauptungen und freie Biotexte werden nicht ausgewertet.

Nur **www/index.html** funktional geändert: Ersatz der Coverage-UI/-Helfer durch neue lesende Zusammenfassung und deren CSS/Aufruf im Profilrenderer. **STATUS.md** aktualisiert. Keine Änderung an nativen Dateien, Workflows, Signierung, Archivschema oder bestehenden Speichersystemen.

### Verifikation und Grenzen

- Beide Inline-JavaScript-Blöcke mit Node syntaxgeprüft, keine verbleibenden Aufrufe/IDs der alten Erschließungsgradkarte.
- Vollständige App in JSDOM mit fake IndexedDB und umfangreichem synthetischem Mehrmodelarchiv geprüft: mehrfach verknüpfte/gleiche Medien, Fingerprints, direkte und inverse Links, eigene Werkzuordnungen/Ausschlüsse, PDFs, direkt zugeordnete Dateien und Cover, leere Shootings, fremde Models. Erwartete Zählungen unabhängig hergeleitet und geprüft.
- Zusammenarbeit je Shooting, keine Selbsteinträge, mehrere Fotografen/andere Rollen und keine Erhöhung durch weitere Galerie-/Artikelverknüpfungen geprüft. Titel über Shooting/Beitrag/bestätigten Fakt, Datumsdarstellung, Dubletten, getrennte undatierte Vorgänge und Zurückziehen geprüft.
- Mehrere Artikel pro Ausgabe, individuelle Printseiten, Coverbeteiligung, explizite Artikelmodels trotz Gruppenshooting, Rubriken und bestätigte Rubriknamen geprüft. Übersichtfilter beeinflussen die Zusammenfassung nicht. Erneutes Rendern und Relationsänderung aktualisieren Werte; Daten vor/nach unverändert, Profilwechsel zeigt keine Inhalte des vorherigen Models. HTML-Sonderzeichen korrekt maskiert.
- Neue Karte zunächst geschlossen, explizites Öffnen und Erhalt beim Rendern sowie Null-/Leerzustände geprüft. Bestehende Tests für Printreihenauswahl/Quellensuche, direkten Coverimport und normale Galerie-/Foto-/Videofunktionen weiterhin erfolgreich; keine Maßanalyse wieder eingeführt.
- JSDOM hat die bekannte CSS-Parsergrenze. Kein echter Handy-Layouttest und kein vollständiger lokaler Android-/Gradle-Build. Build 625 bestätigt die Ausgangsbasis, nicht diese vorbereitete Zusammenfassung.

## Lieferung und nächster Schritt

Zwei vollständige Ersatzdateien:
1. **index.html** → **www**.
2. **STATUS.md** → **Hauptverzeichnis**, zuletzt.

Nach Benutzerupload beide Git-Blobs gegen die aktuelle Lieferung prüfen, main erneut abrufen und finalen vollständigen Build inklusive Signierung prüfen. Erst dann genaue neue APK-Nummer nennen. APK ausschließlich als Update installieren; keine Zwischenbuilds empfehlen.

Handytest: Profil öffnen → statt Erschließungsgrad muss „Archivzusammenfassung“ erscheinen → aufklappen. Ein Model mit bekannten gemeinsamen Shootings prüfen: eigene Modelperson darf nicht als Partner erscheinen, mehrere Artikel desselben Hefts nur eine Printausgabe ergeben, Artikelseiten müssen darunter stehen. Titel-/Rubriklisten und ein weiteres/noch leeres Profil vergleichen. Bei abweichenden erwarteten Zählungen zuerst konkrete Zuordnungen und oben dokumentierte Zählweise prüfen, keine Daten automatisch verändern.

---

## Historische Übergabe vor der Archivzusammenfassung

Die folgenden Stände werden zur Nachvollziehbarkeit bewahrt. Frühere Erschließungsgradoberflächen/-berechnungen sind durch die oben beschriebene Zusammenfassung ersetzt. Historische Maßforschungspläne bleiben verworfen.

# Playboy Archiv -- Projektstatus

Stand: 2027-01-01
Referenz-Commit: `2256f978552159121aeacaac034d3668ee24d585`

> Verbindliche Übergabedatei. Vor neuer Arbeit `AGENTS.md` lesen, Referenz mit `main` vergleichen und aktuelle Dateien abrufen. Vollständige Ersatzdateien liefern; Benutzer lädt selbst hoch. Nicht direkt pushen. APK ausschließlich als Update installieren, niemals deinstallieren.

## Bestätigter Ausgangsstand: Build 623

Die Artikel-Seitenanzeige ist auf main angekommen: www/index.html Git-Blob bfb00a567be346b75c8b78990faaf970f8aa2916, STATUS.md 9e4855698b36808fe7d43035e7d89a342939a83f. Seit Referenz b3cbaab nur diese beiden Dateien in zwei Upload-Commits verändert. Finaler vollständiger Build **623**, Lauf **53050374372**, einschließlich APK-Prüfung und Signierung erfolgreich; Artefakt **Playboy-Archiv-Build-623**. Aktuelle Benutzerscreenshots zeigen Seitenzahlen auch bei Artikeln mit Shooting. Reihenauswahl und Quellensuche waren zuvor ausdrücklich am S25 bestätigt.

Lebendiges Archiv bleibt das Ziel. Automatische Foto-/Video-/3D-Körpermaßermittlung bleibt entfernt. Manuelle Profilwerte, Medien und Archivfunktionen bleiben erhalten.

## Neue Korrektur vorbereitet: Cover direkt in einer Printausgabe hinzufügen

Benutzer kann bei Voluptuous Vixens Feb/Mar 2009 kein Cover hinzufügen, während Girlfriends bereits ein Cover hat. Screenshots zeigen „Kein Cover“ in Verwaltung und Detailansicht. Im aktuellen Code gibt es dort nur Cover-Vollbild und ggf. „Cover lösen“, keinen direkten Dateiauswahlknopf. Der bestehende Weg über Medienverwaltung/Zuordnung ist weiterhin vorhanden. Ohne Zugriff auf den Gerätespeicher keine Behauptung über konkrete früher fehlgeschlagene Dateien oder persönliche Archivdaten.

### Umsetzung in www/index.html

- In der bearbeitbaren Ausgabedetailansicht neue Aktionen **„Cover hinzufügen“** bzw. **„Cover ändern“** und **„Cover über Android-Dateien auswählen“**. Normaler Bilddialog mit image/*; Android-Dateien-Alternative wie bei den vorhandenen Dateiaktionen ohne MIME-Vorfilter.
- Die Auswahl ist fest an die Ausgabe gebunden, von der aus sie geöffnet wurde. Ein späterer Wechsel zu einer anderen Ausgabe kann das Bild nicht versehentlich dorthin umleiten. Abbrechen verändert nichts; paralleles Hochladen für dieselbe Ausgabe ist gesperrt.
- Leere Dateien und Nicht-Bilder werden abgewiesen. Bild wird vor Speicherung auf Lesbarkeit geprüft. Falls Android keinen Dateityp bzw. application/octet-stream liefert, wird für bekannte Bildendungen ein Bildtyp gesetzt und anschließend ebenfalls dekodiert. Nicht lesbare/unterstützte Bilder ergeben einen sichtbaren Hinweis. Kein Zuschneiden, keine Generierung, keine Bildoptimierung; Originalbytes bleiben erhalten.
- Das Bild wird als reguläres Archivmedium in der vorhandenen Medien-IndexedDB gespeichert. `publication.coverMediaId`, Publikationslinks und Medienlinks verweisen aufeinander. Damit laufen Bild und Metadaten über bestehende Vorschauen, Medienexporte und Archivfunktionen. Kein separater Base64-Speicher.
- Beim Ersetzen bleibt das bisherige Bild im Archiv erhalten; nur die bisherige Coverbeziehung wird gelöst. Andere Ausgaben und ihre Cover werden nicht geändert. Bestehende Legacy-Coverblobs werden nicht automatisch entfernt.
- Bei Dateilesefehler, Medien-Schreibfehler oder sofortiger Metadaten-Speicherablehnung bleibt die bisherige Zuordnung erhalten. Schon angelegte neue Medien/Blobs werden im Fehlerpfad aufgeräumt. Die bestehende asynchrone Metadaten-Speicherkette und deren Fehlermeldungen bleiben unverändert; keine neue globale Speicherarchitektur.
- Nach Erfolg werden Verwaltung und Printübersicht aktualisiert. Ist noch dieselbe Ausgabedetailansicht offen, wird sie aktualisiert; bei zwischenzeitlich geschlossener/gewechselter Ansicht wird sie nicht wieder aufgezwungen. Schreibgeschützte Detailansichten haben keine neuen Uploadaktionen. Vorhandenes Cover-Vollbild, Cover lösen, Medienverwaltung-Zuordnung, PDF und Artikel bleiben erhalten.

Nur **www/index.html** funktional geändert: neue Cover-Dateiauswahl/-Importhelfer sowie Aktionen/Zuordnung der geöffneten Ausgabedetailansicht. **STATUS.md** aktualisiert. Keine Änderung an nativen Dateien, Workflows, Signierung, Archivschema oder Datenbankversionen.

### Verifikation und Grenzen

- Beide Inline-JavaScript-Blöcke mit Node syntaxgeprüft.
- Vollständige App in JSDOM mit fake IndexedDB und zwei synthetischen Ausgaben geprüft: neue Ausgabe ohne Cover, Girlfriends mit vorhandenem Bild. Normale Bildauswahl und Android-Dateien-Eingang, Abbrechen ohne Änderung, Bild mit fehlendem MIME, richtige Zielausgabe und gegenseitige Links, Laden über bestehenden Coverrenderer, Ersetzen unter Erhalt des alten Mediums und unverändertes anderes Cover getestet.
- Schreibgeschützte Ansicht ohne Uploadaktionen, leere Datei, PDF statt Bild, simulierter Dekodierfehler, Medien-Schreibfehler und sofortige Metadaten-Speicherablehnung mit Rückrollen und Blob-Aufräumen getestet. Wechsel der geöffneten Ausgabe während der Dateiauswahl verändert nicht das Ziel und öffnet die alte Ansicht nicht erneut.
- Neustart mit derselben fake IndexedDB: Cover-ID, Medienmetadaten und gespeicherte Bildbytes erhalten. Vollständiger State-Export enthält die neuen Medienreferenzen; bestehende Medienexportliste schließt alle type=media-Datensätze ein. Bisheriger Archiv-Rückbautest für Galerie/Fotos/Video und manuelle Werte erneut erfolgreich.
- Bilddekodierung in der DOM-Prüfung simuliert; der tatsächliche Android-Dateiauswahldialog und reale WebView-Bilddekodierung sind NICHT lokal geprüft. JSDOM hat die bekannte CSS-Parsergrenze. Kein vollständiger lokaler Android-/Gradle-Build. Build 623 bestätigt nur die Ausgangsbasis, nicht diese vorbereitete Coveränderung.

## Lieferung und nächster Schritt

Zwei vollständige Ersatzdateien:
1. **index.html** → **www**.
2. **STATUS.md** → **Hauptverzeichnis**, zuletzt.

Nach Benutzerupload beide Git-Blobs gegen die aktuelle Lieferung prüfen, main erneut abrufen und finalen vollständigen Build inklusive Signierung prüfen. Erst dann genaue neue APK-Nummer nennen. APK ausschließlich als Update installieren; keine Zwischenbuilds empfehlen.

Handytest: Verwaltung → Print → Voluptuous Vixens → Ausgabe öffnen → **Cover hinzufügen** → Bild wählen. Falls nötig die Alternative **Cover über Android-Dateien auswählen** nutzen. Das Cover muss sofort in der Ausgabe/Verwaltung und nach App-Neustart erscheinen. Girlfriends-Cover muss unverändert bleiben. Coveränderung und Abbruch einer Dateiauswahl anschließend kurz prüfen. Bei weiterem Fehler die genaue sichtbare Meldung erfragen; nicht ohne Beleg Datenverlust oder einen Defekt der Originaldatei unterstellen.

---

## Historische Übergabe vor dem direkten Coverimport

Die folgenden Stände werden zur Nachvollziehbarkeit bewahrt. Frühere Detailansichten ohne Cover-Hinzufügen-Knopf sind durch die oben beschriebene Ergänzung ersetzt. Historische Maßforschungspläne bleiben verworfen.

# Playboy Archiv -- Projektstatus

Stand: 2026-12-31
Referenz-Commit: `b3cbaaba6ef13686b4778e1285f3994887a8bd3d`

> Verbindliche Übergabedatei. Vor neuer Arbeit `AGENTS.md` lesen, Referenz mit `main` vergleichen und aktuelle Dateien abrufen. Vollständige Ersatzdateien liefern; Benutzer lädt selbst hoch. Nicht direkt pushen. APK ausschließlich als Update installieren, niemals deinstallieren.

## Bestätigter Ausgangsstand: Build 621

Printreihenauswahl und durchsuchbare Quellen sind auf main angekommen: www/index.html Git-Blob 4eb98c0ae4115dc72497c69144b860535854cb12, STATUS.md e437bd5c7a17031fe594f1b9fbc6ab4cd5962693. Seit Referenz 92a97f0 nur diese beiden Dateien in zwei Upload-Commits verändert. Finaler vollständiger Build **621**, Lauf **53045733061**, einschließlich APK-Prüfung und Signierung erfolgreich; Artefakt **Playboy-Archiv-Build-621**. Benutzer hat ausdrücklich bestätigt: „Funktioniert beides super.“ Damit sind Reihenauswahl und Quellensuche am S25 bestätigt.

Das lebendige Archiv bleibt das Ziel. Automatische Foto-/Video-/3D-Körpermaßermittlung bleibt entfernt. Manuelle Profilwerte, Medien und Archivfunktionen bleiben erhalten.

## Neue Korrektur vorbereitet: Artikelseiten statt Shootingnummer in Printausgaben

Benutzer zeigt Artikelkarten einer Printausgabe: ohne Shooting steht „Seiten 3–9“, mit Shooting „Nr. 20“. Gewünscht ist die einheitliche Anzeige der Artikelseiten auch bei zugewiesenem Shooting.

Der bisherige Renderer gab eine vorhandene Shootingbezeichnung und eine vorhandene `release.printPages`-Angabe getrennt aus. Es gab darin keine Bedingung, die gespeicherte Seitenzahlen bei Shootingzuordnung grundsätzlich ausblendete. Eine fehlende Seitenangabe ließ jedoch nur die Shootingnummer stehen. Ohne Zugriff auf das persönliche Archiv keine Aussage behaupten, ob im gezeigten zweiten Artikel bereits Seiten gespeichert waren.

### Kleine Änderung in www/index.html

Nur `publicationArticleAreaHtml` angepasst: Die Artikelkarte zeigt unter den Modelnamen einheitlich **„Seiten …“** aus dem Artikel, unabhängig von seiner Shootingzuordnung. Die Shootingbezeichnung wird in dieser Karte nicht mehr ausgegeben. Wenn keine Seiten erfasst sind (auch bei reinem Leertext), erscheint **„Seiten noch nicht erfasst“**. Keine Seitenzahlen aus Shootingnummern oder anderen Daten ableiten.

Shootingzuordnung und Shootingdaten bleiben unverändert erhalten. Vorschau, Modelnamen, Fotografen, Artikeltext, Bearbeiten/Lösen und schreibgeschützte Ansicht bleiben im bestehenden Renderer. Kein Speichercode, Formular, Datenschema, Workflow, native Datei oder Medienbestand geändert. **STATUS.md** im selben Arbeitsgang aktualisiert.

### Verifikation und Grenzen

- Beide Inline-JavaScript-Blöcke mit Node syntaxgeprüft. Nur sechs geänderte Diff-Zeilen in der HTML-Datei.
- Vollständige App in JSDOM mit fake IndexedDB gebootet. Artikel ohne Shooting und mit Shooting Nr. 20: gespeicherte „Seiten 3–9“ erscheinen in beiden Fällen; Shootingnummer nicht in der Artikelkarte. Vorschau und Bearbeiten weiterhin vorhanden, schreibgeschützte Artikelansicht ohne Bearbeiten geprüft.
- Vorhandenen Artikel im Editor mit und ohne Shooting geöffnet: Seitenfeld bleibt „3–9“, zugewiesenes Shooting bleibt ausgewählt. Rendering ändert keine gespeicherten Artikel-/Shootingdaten oder Verknüpfungen.
- Fehlende/leerzeichenhaltige Seiten mit vorhandenem, fehlendem und nicht mehr vorhandenem Shooting ergeben den Hinweis. Seitentext bleibt korrekt HTML-maskiert.
- JSDOM meldet weiterhin die bekannte CSS-Parsergrenze. Kein echter Handy-Layouttest und kein vollständiger lokaler Android-/Gradle-Build. Build 621 bestätigt die Ausgangsbasis, nicht diese vorbereitete Artikelkorrektur.

## Lieferung und nächster Schritt

Zwei vollständige Ersatzdateien:
1. **index.html** → **www**.
2. **STATUS.md** → **Hauptverzeichnis**, zuletzt.

Nach Benutzerupload beide Git-Blobs gegen die aktuelle Lieferung prüfen, main erneut abrufen und finalen vollständigen Build inklusive Signierung prüfen. Erst dann genaue neue APK-Nummer nennen. APK ausschließlich als Update installieren; keine Zwischenbuilds empfehlen.

Handytest: Printausgabe → Artikel mit und ohne Shooting vergleichen. Beide zeigen ihre erfassten Seiten. Falls „Seiten noch nicht erfasst“ erscheint: Artikel bearbeiten → Seiten / Fundstelle eintragen → speichern. Das Shooting muss zugewiesen bleiben; seine Nummer ist keine Ersatz-Seitenangabe.

---

## Historische Übergabe vor der Artikelanzeigekorrektur

Die folgenden Stände werden zur Nachvollziehbarkeit bewahrt. Frühere Shootingnummern in Printartikelkarten sind durch die Seitenanzeige oben ersetzt. Historische Maßforschungspläne bleiben verworfen.

# Playboy Archiv -- Projektstatus

Stand: 2026-12-31
Referenz-Commit: `92a97f0c61e0949361b13f8ad17e9fc75c93c7eb`

> Verbindliche Übergabedatei. Vor neuer Arbeit `AGENTS.md` lesen, Referenz mit `main` vergleichen und aktuelle Dateien abrufen. Vollständige Ersatzdateien liefern; Benutzer lädt selbst hoch. Nicht direkt pushen. APK ausschließlich als Update installieren, niemals deinstallieren.

## Bestätigter Ausgangsstand: Build 619

Die Herkunfts-/Fundstellenkorrektur ist vollständig auf main angekommen: www/index.html Git-Blob 2ad01a94eb3526296d0481a379953d87dcb83847, STATUS.md 6f69ca2eb6d36259faa2794ba6b2702180c84044. Seit Referenz 3142672 nur diese beiden Dateien in zwei Upload-Commits verändert. Finaler vollständiger Build **619**, Lauf **52984550440**, einschließlich APK-Prüfung und Signierung erfolgreich; Artefakt **Playboy-Archiv-Build-619**. Benutzer hat die Funktion am Handy bestätigt und danach die Bearbeitung bestehender Quellen besprochen. Quellenkorrekturen gelten weiterhin für alle verknüpften Angaben; eigene Fundstellen je Feld/Model bleiben erhalten.

Das lebendige Archiv bleibt das Ziel. Keine automatische Foto-/Video-/3D-Körpermaßermittlung wieder einführen. Manuelle Profilwerte, Medien und Archivfunktionen bleiben erhalten.

## Neue Änderung vorbereitet: Printreihenauswahl und durchsuchbare Quellen

Benutzerwunsch anhand von vier Screenshots: In der Printübersicht eine Reihenauswahl wie in der Verwaltung statt aller Reihen untereinander; Quellen wie Herkunftsangaben über Suchtext und Vorschläge auswählbar machen, damit die wachsende Liste übersichtlich bleibt.

### Printübersicht

- Der aktive Renderer der globalen Printübersicht zeigt nur die gewählte Printreihe mit deren Ausgaben. Antippen des Reihennamens mit Pfeil öffnet die Reihenauswahl im bestehenden Stil der Verwaltung. Auswahl einer anderen Reihe ersetzt die angezeigte Karte, statt weitere Reihen darunter zu zeigen.
- Die Auswahl wird als reiner UI-Zustand während der Sitzung gehalten (`window.globalPrintSeriesBrowseId`), getrennt von der Verwaltung. Keine Änderung oder Speicherung von Archivobjekten durch einen Reihenwechsel.
- Bestehende Filterlogik, Sortierung, Coverdarstellung, Bestandskennzeichen und schreibgeschütztes Öffnen der Printausgaben bleiben erhalten. Nur Reihen mit Ausgaben, die durch die vorhandenen Filter kommen, sind auswählbar. Falls die bisherige Reihe nicht mehr passt, wird die erste passende angezeigt; ohne Treffer bleibt der vorhandene Leerhinweis. Keine Änderung an der bisherigen inhaltlichen Filterauswertung.

### Quellen auswählen und bearbeiten

- Sichtbare Suchfelder mit antippbaren Vorschlägen ersetzen die nativen langen Dropdowns bei allen Profilquellen, im vorhandenen Profilevidenzformular und unter „Vorhandene Quelle bearbeiten“.
- Suche ohne Beachtung der Groß-/Kleinschreibung in Bezeichnung und allgemeinen Quellenangaben; mehrere Suchwörter müssen gemeinsam passen. Maximal acht passende Quellen gleichzeitig, bei mehr Treffern ein Hinweis zum Eingrenzen. Gelb/grün und die Quellenbezeichnung bleiben in den Vorschlägen sichtbar.
- Antippen eines Vorschlags wählt die bestehende stabile Quellen-ID. „Ohne Quelle“ ist beim Öffnen/bei leerem Suchtext ausdrücklich auswählbar. Neue Quellen werden weiter ausschließlich über „＋ Neu“ erstellt. Suchtext allein erstellt und verändert keine Quelle und keine Zuordnung.
- Eine abgebrochene Suche, Verlassen des Suchfelds oder Escape stellt die Anzeige der bisherigen Auswahl wieder her. Bisherige Quelle und Fundstelle bleiben dabei erhalten. Erst der bewusste Wechsel der Quelle entfernt wie bisher die alte Fundstelle; erneute Auswahl derselben Quelle erhält sie.
- Quellenverwaltung öffnet nach Auswahl den Editor der bestehenden Quelle. Änderungen weiter mit „Quelle übernehmen“ vormerken und „Profil speichern“/„Evidenz speichern“ persistieren; Abbrechen unverändert. Gemeinsamer Quellenstatus und individuelle Seitenzahlen bleiben getrennt.
- Combobox-/Vorschlagsrollen, Beschriftungen, Tastaturbedienung mit Pfeilen/Enter/Escape und begrenzte scrollbare Vorschlagsliste ergänzt. Der bisherige Select bleibt nur unsichtbar als interne ID-Auswahl, damit die vorhandene Zuordnungslogik erhalten bleibt. Keine zusätzliche Quelle oder neue Metadatenstruktur hierfür.

Nur **www/index.html** funktional geändert: aktiver globaler Printrenderer, Quellen-Suchhelfer/Anbindung und zugehörige CSS. **STATUS.md** aktualisiert. Keine Änderung an nativen Dateien, Workflows, Signierung, Archivschema, Datenbank oder Medien.

### Durchgeführte Prüfungen und Grenzen

- Beide Inline-JavaScript-Blöcke mit Node syntaxgeprüft.
- Neue vollständige DOM-/fake-IndexedDB-Prüfung: genau eine Printreihe sichtbar, Wechsel zwischen zwei Reihen, bestehende Filter/Leerzustand, Auswahl bleibt bei erneutem Rendern gültig, Escape schließt Auswahl, Ausgaben weiterhin schreibgeschützt geöffnet, keine Änderung der Archivobjekte.
- Quellensuche mit 27 synthetischen Quellen: Namens-/Metadatensuche mit mehreren Wörtern, begrenzte Vorschläge, Trefferhinweis, kein Treffer, Auswahl per Antippen und Tastatur, Escape/Verlassen ohne Zuordnungsänderung, explizite Entfernung, Abbrechen/Speichern, richtige stabile ID und Erhalt/Entfernung individueller Seitenangaben geprüft.
- Suche auch in Quellenverwaltung und Evidenzformular geprüft; nachträgliche Quellenkorrektur, Neuanlage, Maskierung von HTML-Sonderzeichen und wiederholtes Öffnen ohne doppelte IDs/Handler geprüft.
- Bestehende Tests für Quellenanlage/-sicherung/-rücknahme/-wiederverwendung, Herkunftskreis, Fundstellen je Feld/Model, Umstellung alter Quellen, IndexedDB-Neustart, Export/-Import, Speicherrückrollen und normale Galerie-/Foto-/Videofunktionen weiterhin erfolgreich. Keine Analysefunktionen wieder eingeführt.
- JSDOM hat weiterhin dieselbe CSS-Parsergrenze wie die Ausgangsbasis. Kein echter Android-/Handy-Layouttest und kein lokaler vollständiger Gradle-Build. Build 619 bestätigt den Ausgangsstand; diese beiden neuen Oberflächenänderungen sind noch nicht auf GitHub gebaut oder am S25 getestet.

## Lieferung und nächster Schritt

Zwei vollständige Ersatzdateien:
1. **index.html** → **www**.
2. **STATUS.md** → **Hauptverzeichnis**, zuletzt.

Nach Benutzerupload beide Git-Blobs gegen die aktuelle Lieferung prüfen, main erneut abrufen und finalen vollständigen Build inklusive Signierung prüfen. Erst dann genaue neue APK-Nummer nennen. APK ausschließlich als Update installieren, keine Zwischenbuilds empfehlen.

Handytest: Übersicht → Print → Reihennamen antippen, zwischen Girlfriends und Voluptuous Vixens wechseln; nur die gewählte Reihe darf angezeigt werden, Ausgabe muss weiter öffnen. Profil bearbeiten → bei Quelle den Namensanfang tippen → passenden Vorschlag antippen → Fundstelle prüfen und Profil speichern. Quelle unter „Quellen verwalten“ ebenfalls über Suchtext auffinden. Eine reine Suche ohne Auswahl darf die vorherige Quelle samt Seitenzahl nicht ändern. Nach App-Neustart gespeicherte Zuordnung prüfen.

---

## Historische Übergabe vor der Such-/Auswahlverbesserung

Die folgenden Stände werden zur Nachvollziehbarkeit bewahrt. Hinweise auf alle Printreihen untereinander oder native Quellen-Dropdowns sind durch die oben beschriebene Änderung ersetzt. Historische Maßforschungspläne bleiben verworfen.

# Playboy Archiv -- Projektstatus

Stand: 2026-12-31
Referenz-Commit: `3142672efc094d1ce1438665754ddb72090d3bac`

> Verbindliche Übergabedatei. Vor neuer Arbeit `AGENTS.md` lesen, Referenz mit `main` vergleichen und aktuelle Dateien abrufen. Vollständige Ersatzdateien liefern; Benutzer lädt selbst hoch. Nicht direkt pushen. APK ausschließlich als Update installieren, niemals deinstallieren.

## Bestätigter Ausgangsstand: Quellenverwaltung in Build 617

Beide Dateien der ersten Quellenlieferung wurden auf main geprüft: www/index.html Git-Blob fc4620c9746768e9a59bec952bc7088eee6fa6e4, STATUS.md 333656cb486768678d5f910d6adc109bbb409e76. Seit Referenz 344ef2c nur diese zwei Dateien in zwei Upload-Commits verändert. Vollständiger Build **617**, Lauf **52979548145**, einschließlich Signierung und APK-Prüfung erfolgreich; Artefakt **Playboy-Archiv-Build-617**. Benutzer hat installiert und Quellenfunktion am Handy bestätigt. Screenshot zeigt grüne Belege bei Breann McGregor.

Das lebendige Archiv bleibt das Ziel. Der bestätigte Rückbau der automatischen Foto-/Video-/3D-Körpermaßermittlung bleibt unverändert. Keine erneute Maßanalyse. Manuelle Profilwerte, Medien und Archivfunktionen bleiben erhalten.

## Neue Korrektur vorbereitet: Herkunftskreis und Fundstellen pro Angabe

Zwei konkrete Benutzerwünsche:
1. Quellenmarkierung zur Herkunft zusammengefasst hinter dem Land statt zwischen Stadt, Region und Land.
2. Seitenzahl gehört zur einzelnen Quellenzuordnung, weil dieselbe Ausgabe unterschiedliche Angaben auf unterschiedlichen Seiten und zu verschiedenen Models enthalten kann.

### Umsetzung in www/index.html

- Herkunft bleibt als vollständiger Text „Stadt, Region, Land“ erhalten. Ein einziger gemeinsamer Quellenkreis folgt am Ende. Er ist grün, wenn alle dort verknüpften Quellen gesichert sind; bei mindestens einer ungesicherten Quelle gelb. Ohne gültigen Beleg kein Kreis. Die Einzelzuordnungen zu Stadt/Region/Land bleiben erhalten, sodass keine bisherige Teilbelegung verloren geht oder eine gesicherte Quelle stillschweigend unbelegte Felder bestätigt.
- Antippen zeigt, welche Herkunftsangaben belegt sind, mit jeweiliger Quelle, Status und eigener Fundstelle. Andere Profilkreise zeigen ebenfalls die Fundstelle der zugehörigen Angabe.
- Unter jeder ausgewählten Profilquelle ein eigenes Feld **„Fundstelle / Seite für diese Angabe“**. Es gehört zu dieser Zuordnung, nicht zum zentralen Quellendatensatz. Auch das vorhandene Profilevidenzformular hat dieses Feld. Seitenbereiche, Tabellenbezeichnungen oder Videostellen können als Text eingetragen werden.
- Zentrale Quelle enthält Bezeichnung/Ausgabe, optionale allgemeine Quellenangaben (z. B. Verlag, Ausgabenkennung oder Quellen-URL) und gemeinsamen Prüfstatus. Der Editor erklärt, dass die Seitenzahl bei der jeweiligen Angabe eingetragen wird. Eine neue Zuordnung derselben Quelle beginnt mit leerer Fundstelle, unabhängig von anderen Feldern/Models.
- Wechsel auf eine andere Quelle entfernt die bisherige Fundstelle dieser Zuordnung. Änderung des belegten Werts hebt die alte Zuordnung samt Fundstelle wie bisher auf. Änderungen an Quellenstatus oder allgemeinen Quellenangaben verändern keine Seitenzahlen anderer Verknüpfungen. Abbrechen verwirft auch Seitenänderungen.

### Bestehende Quellen und Datenerhalt

Die vorherige Quellenfassung hatte `source.details` als gemischtes Feld „Fundstelle / weitere Angaben“. Dieser Inhalt kann Seitenzahl, aber auch zusätzliche Hinweise enthalten. Er wird daher OHNE Textraten vollständig in die Fundstellen der bereits damit verknüpften Modellfelder bzw. Profilevidenzen übernommen. Bereits vorhandene lokale Fundstellen werden dabei erhalten; der bisherige gemeinsame Text wird gegebenenfalls angehängt. Eine Versionsmarkierung macht die Umstellung idempotent. Quellen-IDs, Prüfstatus, tatsächliche Profilwerte und alte Evidenztexte bleiben erhalten.

Der bisherige Originaltext bleibt zusätzlich unsichtbar als `source.legacyDetails` für Datenerhalt verfügbar, auch wenn eine alte Quelle noch gar nicht verknüpft war. Neue Zuordnungen erben diesen Alttext NICHT. Allgemeine neue Quellenangaben stehen in `source.notes`; `source.citationVersion=2` kennzeichnet die umgestellte Struktur. Keine automatische Zusammenlegung ähnlich benannter Altquellen, keine automatische Seitenzahlerkennung oder Aufteilung gemischter Alttexte.

Zuordnungen: `model.profileSources[field].location`; Profilevidenzen: `evidence.sourceLocation`. Diese optionalen Felder laufen unverändert durch bestehendes IndexedDB-System und vollständige State-Exporte. Alte und neue Archivimporte werden berücksichtigt. Kein Schema-/Storewechsel, keine neue Datenbank, kein Reset und keine Medienänderung. Erst „Profil speichern“ bzw. „Evidenz speichern“ persistiert die Entwürfe. Der gemeinsame Quellenprüfstatus gilt weiter modellübergreifend.

Nur **www/index.html** funktional geändert, gezielt innerhalb der Quellenhelfer und des Evidenzspeicherns. **STATUS.md** aktualisiert. Keine Änderung an nativen Dateien, Workflows, Signierung oder anderen Archivfunktionen.

### Verifikation und Grenzen

- Beide Inline-JavaScript-Blöcke mit Node syntaxgeprüft.
- Neuer vollständiger DOM-/fake-IndexedDB-Test mit simulierten Quellen aus Build 617: Umstellung alter gemischter Quellenangaben in alle bestehenden Zuordnungen, Erhalt von Status/Werten/Alttext, wiederholte Normalisierung ohne Duplizierung, unbenutzte Altquelle, voneinander unabhängige Fundstellen über mehrere Felder und Models, eigenes Evidenzseitenfeld geprüft.
- Herkunft: genau ein Kreis nach dem vollständigen Text, auch bei drei Belegen derselben Quelle; gemischte Prüfstatus gelb, nach Sicherung aller verknüpften Quellen grün; Antippen zeigt genaue Feldbelegung und Fundstellen. Kein Kreis zwischen Ortsbestandteilen.
- Abbrechen, Quellenwechsel, Wertänderung, globale Statusänderung ohne Fundstellenänderung, korrekt maskierte Texte, Neustart mit derselben fake IndexedDB, JSON-Export/-Import und Wiederherstellung eines älteren Backups geprüft.
- Bisheriger Quellenfunktionstest und Archiv-Rückbautest erneut erfolgreich: Wiederverwendung, Sicherung/Rücknahme, Speicherrückrollen, normale Galerien/Fotos/Videos und manuelle Werte bleiben erhalten; keine Analysefunktionen wieder eingeführt.
- JSDOM hat weiterhin dieselbe CSS-Parsergrenze wie die Ausgangsbasis. Keine echte mobile Layoutprüfung und kein lokaler vollständiger Android-/Gradle-Build behaupten. Build 617 bestätigt nur den bereits installierten Ausgangsstand. Diese Korrektur ist noch nicht auf GitHub gebaut oder am S25 getestet.

## Lieferung und nächster Schritt

Zwei vollständige Ersatzdateien:
1. **index.html** → **www**.
2. **STATUS.md** → **Hauptverzeichnis**, zuletzt.

Nach Benutzerupload beide Git-Blobs gegen die Korrekturlieferung prüfen, aktuellen main erneut abrufen und finalen vollständigen Build inklusive Signierung prüfen. Erst dann genaue neue APK-Nummer nennen. APK ausschließlich als Update installieren. Keine Zwischenbuilds empfehlen.

Handytest: Breann-Profil öffnen → Herkunftskreis muss hinter „USA“ stehen; Antippen zeigt die vorhandene Stadt-/Regions-/Landbelegung. Profileditor öffnen → bisherige Fundstellen müssen bei den zugehörigen Angaben stehen. Dieselbe Quelle bei zwei Werten mit unterschiedlichen Seiten verwenden, Profil speichern, beide Kreise antippen und nach App-Neustart erneut prüfen. Ein anderer Modeldatensatz mit derselben Quelle darf seine eigene Fundstelle behalten. Gemeinsamer Quellenstatus soll weiter für alle gelten.

---

## Historische Übergabe vor der Korrektur

Die folgenden Stände werden zur Nachvollziehbarkeit bewahrt. Frühere gemeinsame Quellenfundstellen und mehrere Herkunftskreise sind durch die oben beschriebene Korrektur ersetzt; alle historischen Maßforschungspläne bleiben verworfen.

# Playboy Archiv -- Projektstatus

Stand: 2026-12-31
Referenz-Commit: `344ef2c84a158a3e653b6c3e380b40e02fdccbe2`

> Verbindliche Übergabedatei. Vor neuer Arbeit `AGENTS.md` lesen, Referenz mit `main` vergleichen und aktuelle Dateien abrufen. Benutzer lädt vollständige Ersatzdateien selbst hoch. Nicht direkt pushen.

## Bestätigter Ausgangsstand

Der vollständige Rückbau der automatischen Foto-/Video-/3D-Körpermaßermittlung ist auf main angekommen. Die vier Upload-Commits seit 40a5c956 wurden geprüft; geändert wurden ausschließlich die fünf gelieferten Rückbaudateien. Letzter verifizierter vollständiger erfolgreicher APK-Build: **615**, Workflowlauf **52853998891**, signiertes Artefakt **Playboy-Archiv-Build-615**. Der Benutzer hat installiert und nach erster Durchsicht bestätigt, dass der Rückbau funktioniert. Frühere Hinweise „Rückbau vorbereitet, noch nicht gebaut“ sind historisch überholt.

Verbindliches Ziel bleibt das lebendige Archiv. Keine Wiederaufnahme automatischer Maßermittlung. Manuell gepflegte Profilangaben, Medien und normales Archiv bleiben erhalten. APK ausschließlich als Update installieren; App nicht deinstallieren und Speicher nicht zurücksetzen.

## Neue Änderung vorbereitet: wiederverwendbare Quellen für Profilangaben

Benutzerwunsch: Eine erworbene Printausgabe hat Korrekturen am Profil von Breann McGregor ermöglicht. Profilangaben sollen mit wiederverwendbaren Quellen verknüpft werden. Gelber Kreis bedeutet Quelle vorhanden; grüner Kreis bedeutet Quelle vom Benutzer gesichert. Der Prüfstatus gehört zur Quelle und gilt für alle verknüpften Angaben, auch bei anderen Models.

### Umsetzung in www/index.html

- Im Profileditor optionale Quellenauswahl direkt bei Name, Land, Region, Stadt, Größe, Maßen, Gewicht, Geburtsdatum und Kurzbio. Bestehende Quellen auswählen oder über „＋ Neu“ eine Quelle anlegen.
- Gemeinsame Quellenverwaltung im Profileditor: Bezeichnung, Fundstelle/weitere Angaben (z. B. Ausgabe, Seite oder URL) und Checkbox „Quelle gesichert – von mir geprüft“. Vorhandene Quellen können umbenannt, ergänzt, gesichert und wieder auf ungesichert gesetzt werden. Gleichlautende Bezeichnung plus gleiche Fundstelle wird als Dublette abgewiesen. Unterschiedliche Fundstellen bleiben möglich.
- Dezente gelbe/grüne Kreise bei den zugehörigen Angaben in der Profilansicht. Antippen zeigt Quelle, Fundstelle und Status; dort ist auch der Wechsel zum Profileditor möglich. Kein Kreis ohne gültige Quellenverknüpfung. Bei Herkunft separate Zuordnung zu Stadt/Region/Land, bei Geburtsdatum umfasst die Anzeige auch das daraus berechnete Alter.
- Der Status wird beim Anzeigen anhand einer gemeinsamen stabilen Quellen-ID aufgelöst. Eine Änderung am Quellenstatus gilt für alle verknüpften Profilangaben; keine Kopie eines grünen Status in jedem einzelnen Wert.
- Quellenzuordnungen enthalten zusätzlich den ursprünglich zugeordneten Wert. Bei Änderung der Angabe wird die bisherige Zuordnung aufgehoben und kann neu gewählt werden. Das betrifft auch Änderungen am BH-Größensystem. Ein veralteter Beleg soll keinen anderen Wert grün bestätigen. Änderungen an Quellen selbst ändern keine Profilwerte.
- Quellenbearbeitung und Zuordnungen bleiben zunächst ein Entwurf. „Quelle übernehmen“ merkt sie vor; erst „Profil speichern“ bzw. „Evidenz speichern“ persistiert sie. Abbrechen verwirft den Entwurf. Ein noch offener Quelleneditor blockiert das äußere Speichern mit einem Hinweis, bis er übernommen oder abgebrochen wird.
- Auch das vorhandene Evidenzformular für Größe/Herkunft verwendet die gemeinsame Quellenliste. Frühere Freitextquellen aus diesen Profilevidenzen werden additiv zu zunächst ungesicherten Quellen, mit ID und Wertbezug. Die alten Texte bleiben erhalten. Der alte Evidenzstatus „verifiziert“ sichert NICHT automatisch eine Quelle. Allgemeine Research-Belege und bestätigte Karriere-/Bio-/Archivfakten behalten ihre bisherige eigene Arbeitsweise.

### Speicherung und Umfang

Neue optionale Metadaten: `state.profileSources`, `model.profileSources[field]={sourceId,value}` und `evidence.sourceId/sourceValue`. Keine neue Datenbank, kein Datenbank-Reset, kein Wechsel von Store/Schema/App-ID und keine Löschung vorhandener Daten. JSON- und vollständige Archivexporte enthalten weiterhin den gesamten State und damit auch Quellen/Zuordnungen. Die Archivwiederherstellung berücksichtigt neue sowie ältere Sicherungen. IndexedDB-Metadatenspeicherung bleibt im bestehenden System. Sofortige Speicherablehnungen rollen die neu geänderten Profil-/Quellendaten zurück; vorhandene asynchrone Speicherfehlerbehandlung bleibt unverändert.

Nur **www/index.html** funktional geändert. Keine Änderungen an nativer Bridge, Android-Workflow, Signierung oder Medienfunktionen. **STATUS.md** im selben Arbeitsgang aktualisiert.

### Durchgeführte Prüfungen und Grenzen

- Beide Inline-JavaScript-Blöcke mit Node syntaxgeprüft.
- Vollständige App in JSDOM mit fake IndexedDB gebootet. Quellen anlegen, auswählen, wiederverwenden, Abbrechen, Dublettenprüfung, globale Sicherung/Rücknahme und Umbenennung über mehrere Profile getestet. Kreise und antippbare Quellendetails geprüft. Eingabeänderungen und BH-Systemwechsel entfernen alte Zuordnungen; ein programmatisch geänderter Wert übernimmt keinen alten grünen Beleg.
- Alte Freitextquellen bleiben lesbar und werden ohne automatische Sicherung wiederverwendbar. Quellen enthalten korrekt maskierte Texte, auch bei HTML-/Anführungszeichen in Bezeichnung und Fundstelle. Sofortig abgewiesenes Speichern für Profil und Evidenz rollt zurück.
- Neustart mit derselben fake IndexedDB sowie JSON-Export/-Import und Wiederherstellung eines älteren Backups getestet: Quellen-IDs, Status, Zuordnungen und Werte erhalten. Quelleneditor-Wechsel auf doppelte Formular-IDs geprüft.
- Bestehender Archiv-Rückbautest erneut erfolgreich: Einstellungen, Shooting mit Fotos/Video, Galerie, Bildvollbild/Zurück und Videowiedergabe weiterhin zugänglich. Keine automatischen Maßanalyse-Einstiege zurückgekehrt; manuelle Werte und alte unsichtbare Metadaten bleiben erhalten.
- JSDOM meldet weiterhin die bereits im Ausgangsstand bestehende CSS-Parsergrenze. Das ist keine echte mobile Layoutprüfung. Kein vollständiger lokaler Android-/Gradle-Build und noch kein Test dieser Änderung auf dem S25. Erfolgreicher Build 615 bestätigt nur die Ausgangsbasis, nicht diese Quellenänderung.

## Lieferung und nächster Schritt

Zwei vollständige Ersatzdateien mit unveränderten Namen:
1. **index.html** → Repositoryordner **www**.
2. **STATUS.md** → Hauptverzeichnis, am besten zuletzt hochladen.

Nach „Hochgeladen“ beide Dateien gegen die Quellenlieferung prüfen, aktuellen main erneut abrufen und den dazugehörigen endgültigen vollständigen APK-Build einschließlich Signierung prüfen. Erst dann genaue neue APK-Nummer nennen. Zwischenbuilds nicht installieren. APK ausschließlich als Update.

Handytest: Breann McGregor öffnen → Profil bearbeiten → bei einem passenden Feld neue Printquelle mit Ausgabe/Seite anlegen → Quelle übernehmen → Profil speichern. Gelber Kreis muss im Profil antippbar sein. Dieselbe Quelle bei einer weiteren Angabe wählen und speichern. Quelle unter „Quellen verwalten“ gesichert markieren, übernehmen und Profil speichern: beide Kreise grün. App neu öffnen und Erhalt prüfen. Bei Änderung eines belegten Werts muss dessen bisherige Zuordnung entfallen, bis die passende Quelle erneut gewählt wird. Andere Profilwerte und Archivfunktionen müssen erhalten bleiben.

---

## Historische Übergabe vor dem erfolgreichen Rückbau

Der folgende unverändert bewahrte Verlauf beschreibt frühere Arbeitsschritte. Aussagen zum damals nur vorbereiteten Rückbau und alle älteren Maßforschungspläne sind durch den aktuellen Stand oben ersetzt.

# Playboy Archiv -- Projektstatus

Stand: 2026-12-30
Referenz-Commit: `40a5c956c1c6ce644a6ba4ff8bc0174d9d847c3f`

> Verbindliche Übergabedatei. Vor neuer Arbeit `AGENTS.md` vollständig lesen und prüfen, ob `main` seit dem Referenz-Commit weitergelaufen ist.

## Verbindlicher Arbeitsablauf

- Vor jeder Änderung `STATUS.md` vollständig lesen, Referenz-Commit mit `main` vergleichen und Änderungen seitdem rekonstruieren.
- Vor Bearbeitung aktuelle Datei aus `main` lesen; nur darauf arbeiten; Änderung klein halten.
- Vollständige Ersatzdatei mit exaktem Repository-Dateinamen liefern.
- Benutzer lädt selbst hoch; danach `main` erneut prüfen.
- Android-APK immer als UPDATE installieren, niemals deinstallieren.
- Vor Gerätetests fachliches Ziel, Änderung, sichtbare Stelle und Erfolgskriterium erklären.

## Aktueller Stand: gesamte Foto-/Video-/3D-Maßermittlung beendet; Rückbau vorbereitet

**Verbindliche Benutzerentscheidung vom 30.12.2026:** Zurück zum lebendigen Archiv. Sowohl der 3D-Versuch als AUCH die frühere Maßermittlung anhand von Fotos und Videos sollen aus der App verschwinden, weil beide Ansätze nicht zum Ziel führten. Keine neuen Modell-/Tahlia-/Tiffany-Versuche oder Messpipelines ohne neuen ausdrücklichen Auftrag. Die erste Lieferung Archiv-ohne-3D.zip ist dadurch ÜBERHOLT und wird durch **Archiv-ohne-Massermittlung.zip** ersetzt. Noch keine Entfernung auf GitHub gebaut oder am S25 bestätigt.

### Ausgangsbasis und Arbeitsweg

Main am 30.12. frisch über GitHub geprüft: 40a5c956c1c6ce644a6ba4ff8bc0174d9d847c3f. Alle wiederhergestellten Textdateien gegen Git-Blob-SHA-1 geprüft. Seit vorheriger Referenz 12f6fe8 zwei Upload-Commits mit genau vier Dateien (STATUS.md, Mehrfoto-UI, Mehrfoto-Kern, index.html), Diff geprüft. Letzter im Gespräch verifizierter vollständiger APK-Build: 611 / Lauf 40235716669. Nicht aus dessen Erfolg auf den neuen Rückbau schließen. Benutzer lädt vollständige Ersatzdateien weiterhin selbst hoch.

### Fünf vollständige Ersatzdateien – jetzt einschließlich ursprünglicher 2D-Auswertung

1. **www/index.html:** Technik-/Einfoto-/Mehrfoto-3D-Tests vollständig aus Einstellungen, Fotovollbild und Shootingdetails entfernt; zugehörige CSS, Rechen-/Darstellungsblöcke, externe Skripte und Back-/Pause-Hooks entfernt. Zusätzlich 53 Funktionen der ursprünglichen Foto-/Video-Maßanalyse entfernt: Posenerkennung, Ganzkörper-/Perspektivenprüfung, Vergleichsgeometrie, Kontur-/Umfangsschätzung, Fotoquellenwahl/-bewertung, shootingweise Quellenbilanz, Video-Grob-/Feinscan, Videoframe-Bewertung und Messrollen/-linien. Zugehörige Shooting-Panels, Aktionen und CSS entfernt. Keine neue Analyse oder Messgruppenbildung.
2. **native/ArchiveDirectoryPlugin.java:** analyzePose und sämtliche Pose-/Segmentierungs-/Kontur-/Rohmasken-Helfer samt ML-Kit-/Bitmap-Imports entfernt. Nur Archivpfadauflösung (resolvePath/findChild) und normaler Video-Vollbildmodus (setVideoImmersive) bleiben. Diese drei vorhandenen Methoden bleiben im Inhalt unverändert. MainActivity.java nicht geändert.
3. **.github/workflows/android-debug-apk.yml:** ONNX UND ML-Kit-Pose/Selfie-Abhängigkeiten entfernt; keine Python/Torch/ONNX-Modellerzeugung, 3D-Berichte, native Body3D-Kopie/-Registrierung oder ONNX-Initialisierer-Patches mehr. Normaler Archiv-APK-Build mit identischer App-Identität, Icon, permanentem Schlüssel, Signaturprüfung und Artefaktname bleibt. Neuer APK-Guard weist auch alte Pose-/Segmentierungs-Klassen sowie Foto-/Videoanalyse-Einstiege ab.
4. **.github/workflows/body-3d-preflight.yml:** stillgelegter Workflow (nur manueller Trigger, Job immer false), keine Modelle/Downloads/Rechenläufe. Alte GitHub-Historie bleibt, nicht Teil des APK-Builds.
5. **STATUS.md:** diese Entscheidung und vollständiger Rückbau statt weiterer Messforschung.

### Normale Archivfunktionen und Daten erhalten

Die drei normalen Galerie-Funktionen openGalleryDetail, openShootingGalleryDetail und openManagementPhotoGrid lagen mitten zwischen Analysefunktionen und wurden ausdrücklich BEWAHRT. Ebenso vollständige Foto-/Diashow-/Galerie-Download-/Video-Funktionen, Verwaltungszuordnungen, Modelprofile, Research, Cover/Videovorschau, manuelle Maßfelder und deren vorhandene Einheitenformatierung. Die MP4-Strukturanalyse ist eine Wiedergabe-/Dateidiagnose, KEINE Körpermaßanalyse, und bleibt erhalten.

Kein Schemawechsel, keine neue Migration, keine automatische Löschung im Benutzerarchiv und kein Datenbank-Reset. Eingetragene Maß-/Höhen-/Gewichtsangaben und alle Originalfotos/-videos bleiben erhalten. Frühere Analysemetadaten können zum Datenerhalt unsichtbar in alten Datensätzen/Backups stehen; sie werden nicht mehr angezeigt, ausgewertet oder aktualisiert. Diese bewusste Datenbewahrung nicht mit verbleibender Analysefunktion verwechseln und ohne weiteren Auftrag keine persönlichen Datenfelder bereinigen.

Alte separate 3D-Quellendateien dürfen noch im GitHub-Quellbestand/Verlauf stehen. Ein gezielter neuer Build-Schritt entfernt ausschließlich aus dem wegwerfbaren CI-Checkout www/body3d-multiview*.js, native/Body3DPlugin.java, body3d_multiview_probe.py und die generierten body3d-Verzeichnisse. Deshalb keine zusätzlichen sechs manuellen Löschschritte am Handy nötig; Altdateien werden weder geladen, kompiliert noch in die APK übernommen. Eine spätere reine Quellbestandsbereinigung ist optional. Der frühere 2D-Code ist hingegen direkt aus der aktiven HTML-/Bridge-Datei entfernt.

### Tatsächlich durchgeführte Prüfungen und Grenzen

- Beide verbleibenden Inline-JavaScript-Blöcke mit Node syntaxgeprüft, keine Aufrufreste der 53 entfernten Analysefunktionen oder der 3D-Oberflächen. Workflow-YAML und eingebettete Python-Blöcke geparst/kompiliert; Preflight hat keinen aktiven Rechenjob.
- Vollständige HTML-App in DOM-Simulation mit fake IndexedDB und synthetischem Archiv gebootet. Einstellungen, Shooting mit vier Fotos/einem Video, normale Galerie und Shooting-Fotoraster, Bildvollbild/Zurück und Video-Öffnen/Schließen getestet. Analysepanels und zugehörige Globals fehlen. Alle Test-Modelmaße und Shooting-/Medienmetadaten vor/nach unverändert, auch alte Analysefelder. Kein tatsächliches Benutzerarchiv verwendet. JSDOM hat dieselbe bereits im Ausgangsstand bestehende CSS-Parsergrenze; daher KEINE echte mobile Layoutprüfung behaupten.
- CI-Bereinigung im isolierten Verzeichnis: nur exakt benannte Altdateien gelöscht, Archiv-/Bridge-/Icon-/HTML-Testdateien erhalten. Kein Installationsschritt für ONNX oder ML Kit. Signierung/Icon/Artefaktschritte gegenüber main unverändert; package.json, capacitor.config.json und MainActivity.java bytegleich.
- APK-Guard mit konstruierten ZIP-Testcontainern: sauberen Container akzeptiert, neun alte Modell-/Skript-/Native-/ONNX-/ML-Kit-/UI-Varianten abgewiesen. Das ist KEIN vollständiger Android-APK-/Gradle-/Signaturtest. Kein vollständiger Android-Build oder echter S25-Test lokal. Der neue endgültige GitHub-Build muss vor Installation geprüft werden.

### Lieferung und nächster Schritt

Nur neues Paket **Archiv-ohne-Massermittlung.zip** verwenden, nicht das vorangehende Archiv-ohne-3D.zip. Es enthält fünf flache vollständige Ersatzdateien und Anleitung.txt (Anleitung nicht hochladen):
1. index.html → www.
2. ArchiveDirectoryPlugin.java → native.
3. STATUS.md → Hauptverzeichnis.
4. ZULETZT beide Workflowdateien android-debug-apk.yml UND body-3d-preflight.yml gemeinsam → **.github/workflows** (mit führendem Punkt, NICHT der alte Ordner github/workflows).

Zwischenbuilds nicht installieren. Nach „Hochgeladen“ alle fünf Dateien gegen DIESE Lieferung und finalen vollständigen erfolgreichen Build prüfen; genaue neue APK-Nummer nennen. APK ausschließlich als UPDATE installieren, App nicht deinstallieren und Speicher nicht zurücksetzen. Danach kurzer Handytest: normale Einstellungen, Galerien/Fotos/Diashow/Video und Shootingdetails; weder 3D-Tests noch Körperangaben-prüfen-/Quellen-/Messfoto-/Videoframe-Auswertung sichtbar; vorhandene Archivdaten und eingetragene Maße erhalten. Anschließend wieder Archivpflege und Präsentation, keine Maßforschung.

---

## Abgeschlossene Historie: Maßermittlungsversuche, nicht fortsetzen

Alle folgenden Fortsetzungspläne zur Maßermittlung aus Fotos, Videos oder 3D-Modellen sind durch die Entscheidung oben aufgehoben.

## Historischer Stand: Build 609 bestätigt; Shootinggruppe und freie Abschnitte vorbereitet

main frisch abgerufen: 12f6fe85512780c6c1ea43ab21367ff5a105b000. Seit Referenz 30b1b75 nur vier gelieferte Auswahlkorrektur-Dateien hochgeladen, Diff und Bytes geprüft. Build 609 / Lauf 40222962423 vollständig erfolgreich einschließlich Signierung/Assets/Telemetriesperre. Benutzer hat 609 getestet: acht statt fünf Fotos technisch zugänglich, davon viele aus seiner Sicht nicht hilfreich. Der bisherige Ganzrumpffilter bleibt für seine Ziele zu eng.

### Aktuelle fachliche Vorgaben (ersetzen historische pauschale Regeln)

- Benutzer bestätigt ausdrücklich: **Tiffany Ryan, alle Shootings gleicher Körperstand**. Diese Shootings dürfen eine gemeinsame Quellengruppe bilden. Keine anderen Models beimischen, keine dauerhaften Archiv-/Profilgruppen automatisch schreiben. Tahlia 1/2/6 früherer Körperstand bleibt andere, unveränderte Zuordnung; NICHT alle Tahlia-Shootings automatisch vereinen.
- Kleidung ist KEIN pauschaler Fotoausschluss mehr. Wenn ein freier Körperbereich hilfreiche Information trägt, soll er beitragen können, auch bei Rock/Kleid außerhalb dieses Bereichs. Historischer genereller Rock-/Kleidausschluss ist damit aufgehoben. Verdeckte Konturen dürfen nicht als beobachteter Körperrand gelten. Automatische Kleidungs-/Gewebeerkennung weiterhin nicht vorhanden.
- Langfristiges Ziel unverändert: viele unterschiedliche Ansichten/Posen eines bestätigten Körperstands, eigene Pose/Kamera je Foto, gemeinsame Form, Sichtbarkeit pro Bereich, Gegenprüfung an zurückgehaltener Ansicht. Kein verifiziertes Maß aus bloß plausibler 3D-Ansicht ableiten. Keine Zentimeter/Cup/Profilwerte automatisch schreiben.

### Vier vorbereitete Dateien, noch NICHT hochgeladen/gebaut/gerätetestbestätigt

1. www/body3d-multiview-ui.js:
   - Neuer Auswahlpunkt Quellengruppe: Dieses Shooting oder Alle Shootings dieses Models · gleicher Körperstand. Standard bleibt das geöffnete Shooting. Bei Wechsel alle Fotos von Shootings mit exakt EINEM identischen Model-ID-Wert einbeziehen, Mehrmodel- und Fremdmodel-Shootings ausschließen. Kein Name-Matching/Hardcode Tiffany und keine Datenbankschreibvorgänge. Einbezogene Shootings mit Namen/Fotoanzahlen aufklappbar sichtbar. Finale Sammelbestätigung benennt auch den gleichen Körperstand der einbezogenen Shootings.
   - Gruppenschlüssel umfasst Model-ID und sortierte Shooting-IDs. Vor jeder Stufe gesamte Gruppenliste/Foto-/Modelsignatur prüfen; neue/entfernte/umzugeordnete Shootings bei All-Modus invalidieren die laufende Quelle. Auf Archivwechsel ebenfalls Abbruch. Gruppenwechsel verwirft alten Vorschlag/Ergebnis und scannt neu. Einzelfotos aus mehrfachen Shootingzuordnungen nur einmal per Media-ID, SHA-Duplikate weiter im Kern zurückstellen. Keine automatische Körperstandsentscheidung.
   - JEDES erfolgreich gelesene Foto bleibt in Sichtung, auch wenn Pose/Maskenprüfung scheitert. Solche Fotos tragen Grund und deaktivierte Berechnungsfreigabe; kein stilles Verschwinden, aber auch keine falsche Behauptung, sie würden bereits gerechnet. Nicht lesbare Dateien separat gezählt. Bilder ohne sichere Schulter-/Hüftanker oder zwölf freie konservative Maskenzeilen können im aktuellen Fit weiterhin NICHT verwendet werden.
   - Kategorien: Nicht freigegeben / Gesamter geprüfter Rumpf frei / Bikini-Fenster / Nur markierter Abschnitt frei. Bei letzterem zwei Grenzen in Prozent der Bildhöhe mit Schiebereglern; markierter Streifen im kleinen sowie vergrößerten Original, zusätzlich ausdrückliche Bestätigung beider von Kleidung/Verdeckung freier Konturränder. Jede Grenzänderung löscht die Bestätigung. Ungültige/zu kleine Abschnitte zählen nicht und zeigen Grund an der Fotokarte. Beschränkung auf Bildzeilen ist keine anatomische Messhöhe, keine allgemeine gekrümmte Bereichsmaske.
   - Teilbereichsfreigabe nicht als Ganzrumpffreigabe cachen. Bestehende aktuelle beide Taille/Hüfte-Kleidungsausschlüsse löschen alte Sitzungsfreigabe; Foto bleibt zur erneuten bewussten Abschnittsfreigabe sichtbar. Keine Personenmaske als Kleidungserkennung darstellen.
   - Nur sichere Foto-/Modellzeilen innerhalb des expliziten Abschnitts gehen in target/links/rows ein. Masken-/Arm-/Modellkomponentenfilter unverändert. Foto-Konturkontrolle, Kontrollfoto und gemeinsame Identität weiterhin gleicher Ablauf. Abschnitt gilt für genau diese unveränderte per SHA geprüfte Datei und diese Sitzung.
2. www/body3d-multiview.js: neue explizite Kategorie visible_region in Auswahl und Fitvalidierung; wie Bikini nur mit endlichem geordnetem Fenster, jede Beobachtungszeile muss darin liegen. Unbekannte Kleidung/Freigaben weiterhin gesperrt; skirt_dress als pauschale ganze Foto-Freigabe bleibt ungültig, ein solcher Inhalt kann aber per visible_region für seinen freien Abschnitt freigegeben werden. Fitnumerik unverändert.
3. www/index.html: lokale Skriptversion group3, Schieberegler volle Kartenbreite statt bisheriger Checkboxbreite. Keine neue DB/Navigation/Nativeänderung.
4. STATUS.md: dieser Stand.

### Tatsächlich geprüft und Grenzen

- JS-Syntax, bestehende Einfoto-/Kontur-/Referenz-/Farbkartenprüfungen erneut bestanden.
- Tatsächliche Gruppen-UI mit DOM, echter Canvas und Crypto, aber nachgebildeter MLKit/Body3D/Worker-Brücke: zwei Shootings eines Models trotz nur zwei Fotos pro Shooting gemeinsam berechnet; Fremd- und Mehrmodel-Shootings ausgeschlossen, Gruppenschlüssel geprüft, Archiv unverändert. Modeländerung am zweiten Shooting vor Fit wird abgewiesen, keine Rechnung. Einzelfall/Teilrumpf/Bikini/Abbruch/Ergebnis-/Ressourcenfreigabe weiterhin bestanden.
- Fehlerhafte Foto-Geometrie bleibt als vierte Karte mit Begründung sichtbar und nach busy(false) weiterhin gesperrt. Keine stille Erhöhung der tatsächlich nutzbaren Quellen behaupten.
- Freier Abschnitt ohne Checkbox nicht vorgeschlagen; Grenzänderung löscht Checkbox und sperrt erneut; bestätigter Abschnitt mit Fenster 72..132 Arbeitsbildpixel gelangt in Gruppe, ausschließlich Zeilen darin. Rückprüfung/Startmediane/Kontrollausschluss weiterhin wie vorher.
- Core mit echten Decoderbasis-Fixtures gegen synthetische bekannte Konturen: gemeinsame sichtbare Abschnittsquellen akzeptiert; eine Zeile außerhalb des Fensters bereits bei Validierung abgewiesen. Bestehende zusammenhängende Rumpfkontur, finite Differenzen, abstehender Arm, widersprüchliche/unbrauchbare/gegen Einzelbild verschlechterte Kontrolle weiterhin bestanden. Worker separat bestanden. Das ist KEIN echter Rekonstruktionstest an Benutzerfotos und kein Genauigkeitsnachweis.
- Keine native Modell-/Gradleänderung, keine Archiv-/Profilpersistenz. Nicht lokal als komplette Android-APK gebaut. Echter Touch/WebView-/Gruppen-/Abschnitts-Gerätetest auf S25 erst nach nächstem geprüften vollständigen GitHub-Build.
- **Pilotgrenzen ausdrücklich weiter vorhanden:** vier bis sechs gewählte Quellen je Fit, Mindestzahl vier, feste vorab geschätzte Posen während Formfit, sichere Schulter-/Hüftanker, konservative horizontale Rumpfmaskenzeilen. Reine Brustnahaufnahme ohne Hüfte wird jetzt sichtbar, aber noch nicht verwendet. Frei markierte Abschnitte ersetzen keine unabhängige Oberbrust-/Unterbrust-/Taillen-/Hüftbeobachtung und lösen keinen vollständigen beliebigen Pose-/Mehransichtenfit. Keine Maße, physische Skalierung oder anatomische Richtigkeit bestätigt. Große Shootinggruppen dauern länger und halten mehr kleine Vorschaubilder/Masken im Speicher; Originale werden sequenziell verarbeitet, Abbruch bleibt möglich.

### Lieferung und nächster Schritt

ZIP Mehrfoto-Shootinggruppe.zip mit vier vollständigen Ersatzdateien. body3d-multiview.js und body3d-multiview-ui.js nach www, danach index.html nach www und STATUS.md in Hauptverzeichnis. Keine native Datei/Worker erneut nötig. Benutzer lädt selbst hoch. Danach main/alle vier Bytes und finalen erfolgreichen APK-Build prüfen, genaue Nummer nennen. APK als UPDATE installieren, nicht deinstallieren.

Gerätetest: von Tiffany-Shooting Mehrfoto öffnen, oben Quellengruppe Alle Shootings dieses Models wählen, aufklappbare Liste prüfen und lokalen Scan abwarten. Alle lesbaren Fotos sollen sichtbar sein, einschließlich zurückgestellter mit Grund. Wenige geeignete Ganzrumpf-/Bikinifotos oder ausdrücklich bestätigte freie Abschnitte freigeben. Vorschlag aus vier bis sechs Quellen bilden, gleichen Körperstand bestätigen, rechnen. Ergebnis/Fehler und ggf. zurückgehaltene Kontrollfotoüberlagerung zeigen lassen. Nächster fachlicher Nachweis bleibt reale Verbesserung einer zurückgehaltenen Ansicht; keine weitere Auswahlkosmetik als Rekonstruktionsnachweis verkaufen.

## Historischer Stand: Build 607 bestätigt; Rumpfauswahl korrigiert vorbereitet

Main frisch abgerufen: 30b1b75e61b9a618dc57c2af113d444f4b682acc. Seit e1850ed exakt sechs Pilotdateien hochgeladen, bytegenau geprüft; Build 607 / Lauf 40221090634 vollständig erfolgreich, APK signiert. Benutzer hat neue Oberfläche getestet: nur fünf Kandidaten zur Kleidungsfreigabe, darunter zwei bekleidete; drei freie reichen nicht. Bisherige Aussage „Röcke/Kleider ausgeschlossen“ gilt erst NACH Benutzerfreigabe, keine automatische Kleidungs-Vision. Dies dem Benutzer korrigiert erklärt.

Gezielter Fix, noch NICHT hochgeladen/gebaut/gerätetestbestätigt:
- Keine Pflicht mehr für Kopf, Knie, Knöchel, fullBody oder das native Ganzkörper-safelyFramed-Flag. Vier sichere Schulter-/Hüftpunkte innerhalb Bildrand und Mindest-Rumpfspanne bleiben nötig. Qualitätswert ausschließlich aus diesen vier Ankern. Gliedmaßen optional zur Posendiversität; fehlende Punkte erzeugen keine künstliche Neuheit. Rumpffotos ohne Kopf/Füße sind damit zugänglich, reine Brustnahaufnahmen ohne Hüften noch nicht. Sitzende/kniende Posen können bestehen, sofern Rumpfmaskenzeilen brauchbar sind; liegende/überlagerte Rümpfe bleiben konservativ begrenzt durch bisherigen Maskenalgorithmus, keine pauschale Nutzbarkeitszusage.
- Alle Shootingfotos statt nur gleichmäßig verteilter 40 prüfen. Originale weiterhin nacheinander lokal lesen; nur kleine Vorschaubilder/Masken im Sitzungsspeicher. Größere Shootings dauern länger und benötigen mehr Speicher für diese kleinen Daten, Abbruch bleibt möglich. Kein Foto-Cloud-Upload.
- Automatischer Rahmen akzeptiert sichere Rumpfgeometrie, keine 12-Punkte-/35%-Ganzkörperpflicht; Punkte außerhalb des Fotos ignoriert. BodyPhotoMath.crop validiert weiter den Ausschnitt.
- Freie Kontur, mindestens zwölf sichere Rumpfmaskenzeilen, Armfilter, explizite Kleidungsfreigabe, Bikini-Fenster, Duplikat-/Kontextschutz, mindestens vier unterschiedliche freigegebene Quellen, gemeinsame Form/ Kontrollfoto unverändert. Bekleidete Bilder können ohne Kleidungsdetektor weiterhin in der Kleidungsprüfung auftauchen, dürfen nicht freigegeben werden. Keine automatische Bekleidungserkennung behaupten.
- UI erklärt lokale Vollprüfung und Rumpfausschnitte. index lädt Auswahlskripte mit neuer Version group2. Native Klassen, Worker, Modelle, Fit und Datenbank unverändert.

Prüfung: neuer Auswahltest Rumpf ohne Kopf/Knie/Knöchel sowie Rand-/Konfidenzschutz, fehlende Gliedmaßen ohne künstliche Distanz; tatsächliche DOM/Canvas-UI mit nachgebildeter Brücke auch für vier solche Teilfotos; bisherige Freigabe/Bikini/Abbruch/Ergebnis-/Kontrolltests bestanden. Echter Decoderfixture-Fit und zusammenhängende Konturtests erneut bestanden. Keine neuen echten Fotoinferenzen, kein S25-Test des Fixes. Kein Anatomie-/Maßgenauigkeitsnachweis.

Lieferung vier vollständige Dateien: body3d-multiview.js und body3d-multiview-ui.js nach www; index.html nach www; STATUS.md ins Hauptverzeichnis. Keine native Datei nochmals nötig. Benutzer lädt selbst hoch, danach main bytegenau und finalen vollständigen APK-Build prüfen; genaue neue Buildnummer nennen. Als Update installieren, nicht deinstallieren. Test Tiffany Ryan Shooting Nr. 2: alle Fotos scannen lassen; zusätzliche freie Rumpffotos sollten erreichbar sein, soweit Masken/Anker bestehen. Nur geeignete unbedeckte Fotos oder freies Bikini-Fenster freigeben. Kein Aufweichen auf drei Quellen als Ersatz für fehlende Bilder.

## Historischer Stand: Build 604 bestätigt; erster bedienbarer Mehrfoto-Pilot vorbereitet

Aktuelles main vor Bearbeitung frisch abgerufen und auf diesen Dateien weitergearbeitet: `e1850ed6291a626f7eee0633d29fa1b8c5ca62fe`. Seit bisheriger Referenz 27cc498 ausschließlich die zwei gelieferten Buildkorrektur-Dateien geändert; Diff geprüft. **Build 604**, Lauf **40206347954**, vollständig erfolgreich einschließlich Android-Kompilierung, Modell-/APK-/Telemetrieprüfung und dauerhafter Signierung. Build 603 war noch der Zwischenstand vor dem Java-Fix. Fehler aus 602 behoben, nicht weiter auf alte JVM-JSON-Prüfung vertrauen. AGENTS-/STATUS-Regeln gelten.

### Umfang dieser Lieferung

Sechs vollständige Dateien, noch nicht auf main hochgeladen, als neue APK gebaut oder auf dem S25 getestet:

- www/body3d-multiview.js: bestehender Kern mit Kleidungsfreigabe, zusammenhängenden Rumpfkonturen und erweiterten Kontrollen.
- www/body3d-multiview-ui.js: neue lokale Vorschlags-, Bestätigungs-, Stapelverarbeitungs- und Ergebnisoberfläche.
- www/body3d-multiview-worker.js: neuer Rechenworker.
- www/index.html: Button/Styles, Skriptanbindung sowie Back-/Pause-Anbindung, bisheriger Einfoto-Test unverändert.
- native/Body3DPlugin.java: Gruppenvorbereitung erweitert um Posen-/Kamerainitialisierung bei gemeinsamen Größen und effiziente Einzeldekodierung für neutrale Vorschau.
- STATUS.md: dieser Stand.

ArchiveDirectoryPlugin.java, Modelle, Preflight-/APK-Workflow, MainActivity und Python-Prototyp unverändert. Kein Schema-Bump, keine Migration, keine Archiv-/Profilwerte oder Messgruppen geschrieben. Bisheriger App-/Einfoto-Gerätetest bleibt Stand 598; 604 bestätigt nur den bisherigen Backend-Build. **Diese neue Oberfläche ist noch NICHT auf dem Gerät bestätigt.**

### Verbindliche neue Kleidungsregel des Benutzers

Keine Fotos mit **Rock oder Kleid** als Mehrfoto-Quellenvorschlag. Bikinifotos können für tatsächlich freie Teilbereiche nützlich sein. Die bestehende Personenmaske erkennt keine Kleidungsarten zuverlässig; keine automatische Rock-/Kleidererkennung behaupten.

- Unbekannte Kleidung standardmäßig NICHT freigegeben. Zuerst eigene **Kleidungsprüfung**, ausdrücklich noch keine Quellenvorschläge: Benutzer gibt nur wenige geeignete Fotos frei, nicht wieder alle Messfelder jedes Fotos. Auswahl **Freie Rumpfkontur · kein Rock/Kleid** oder **Bikini · markierter Bereich frei**, sonst Nicht freigegeben. Nur Bilder mit genau einer vollständig erkennbaren Person freigeben. Keine automatische Freigabe anhand Hautfarbe, Dateiname oder fehlendem Ausschluss.
- Bestehende aktuelle Maßbewertungen werden ausschließlich lesend berücksichtigt: Sind Taille UND Hüfte wegen Kleidung ausgeschlossen, Foto bereits vor der Vorausprüfung zurückstellen. Einzelne bedeckte Bereiche allein sperren nicht pauschal ein sonst hilfreiches Bikinifoto. Es wird nicht behauptet, diese alten Bewertungen benennen eine konkrete Kleidungsart.
- Erst aus explizit freigegebenen Fotos erstellt der Auswahlkern einen Vorschlag. Kern UND Fitvalidierung lehnen unbekannte/fremde Kleidungswerte einschließlich skirt_dress ab. Keine stillschweigende Freigabe, um Mindestanzahlen zu erreichen.
- Für Bikini im Pilot nur mittlerer Rumpfbereich: 45 % unter Schultermittelpunkt bis 12 % oberhalb Hüftmittelpunkt, bezogen auf vertikale Schulter-Hüftspanne. Das ist ein konservatives Diagnosefenster, KEINE anatomische Messhöhe. Fenster wird in kleinen und vergrößerten Fotos markiert; Benutzer soll nur freigeben, wenn es wirklich unbedeckt ist. Brust-/Hüftbereiche unter Bikini werden dadurch nicht als beobachtet gewertet. Werte/Fenster auch im Worker validiert.
- Freigaben nur als Foto-SHA-256 → Kategorie im Arbeitsspeicher dieser App-Sitzung; gleiche unveränderte Datei muss nicht ständig neu freigegeben werden. Keine Archiv-/Profilpersistenz und keine Kleidungsinferenz. Bei neuer Datei anderer SHA unbekannt. Nach Appneustart keine Wiederherstellung der flüchtigen Freigaben.

### Bedienung und lokale Vorausprüfung

Im **Shootingdetail** bei mindestens vier Fotos und genau einem zugeordneten Model Button **Mehrfoto-3D · Test**. Zunächst ein Shooting, keine automatische Zusammenlegung anderer Shootings/Körperstände. Tiffany Ryan Nr. 2 bleibt Testfall; Tahlia 1/2/6 bleibt gesonderte bestätigte Vorgabe und wird hier nicht automatisch verknüpft.

- Bis zu 40 über das Shooting verteilte Fotos frisch lokal prüfen; aktueller Fingerprintbestand fehlt im alten Geometriecache, deshalb diesen nicht blind übernehmen. Nur JPEG/PNG/WebP/AVIF-Rasterdaten, Dateisignatur prüfen, höchstens 64 MiB je Quelldatei. Vor jeder Aufnahme Kontexthash/Archivinstanz/Shooting-Modelzuordnung kontrollieren. Keine Video-Frames oder neuen Dateien erzeugen/speichern.
- Vorhandenes getMedia liest Original lokal; SHA-256 über tatsächliche Dateibytes. Arbeitscanvas maximal 1280 Pixel lange Kante, automatische Personenrahmen und bereits vorhandene ML-Kit-Pose-/Personenmaske. Kein Cloud-/Medienupload. Originale unverändert; Scan-/Kleidungs-/Maskendaten flüchtig, alte bodyCheck-/Messbewertungen werden nicht überschrieben.
- Vorauswahl verlangt sichere Ganzkörper-/Kopfpunkte, Rahmen und mindestens zwölf konservativ brauchbare Rumpfzeilen. Vorhandene Arm-/Unsicherheitsfilter aus Fotokontur weiterverwendet. Kleidung ist dabei trotz gültiger Maske weiter unbestätigt und muss durch obige Freigabe. Vorschaubilder sind kleine im Speicher erzeugte JPEGs; Vergrößern liest dasselbe SHA-geprüfte Original, kein neuer Analyseauftrag.
- Aus freigegebenen Bildern maximal sechs unterschiedliche Kandidaten vorschlagen, mindestens vier nötig. Doppelte SHA/IDs und ähnliche normalisierte 2D-Posen zurückstellen. 2D-Verschiedenheit ist keine garantierte Seiten-/Rückansicht oder unabhängige Tiefenbeobachtung, Bildformate/Posefehler können Ähnlichkeitsprüfung beeinträchtigen. Keine Perspektivlabels als Wahrheit benutzen.
- Benutzer bestätigt Auswahl und genau EIN Kästchen **dieselbe Person im selben Körperstand**. Einzelne Bilder können abgewählt werden; mindestens vier müssen verbleiben. Vor jeder 3D-Analyse steht bereits fest, welche letzte ausgewählte Aufnahme die **Kontrollaufnahme** ist. Sie wird später nicht nach gutem Ergebnis ausgetauscht. Zu wenig geeignete Bilder bedeutet keine Berechnung, keine Ersatz-/Notfreigabe von Kleidungsbildern.

### Tatsächlicher gemeinsamer Formfit

1. Ausgewählte Originale SHA-/Maß-geprüft erneut laden. Lokale Einfotoanalyse mit includeParameters=true, zunächst ohne Posentest/Canonicalisierung; 45 Identitäts- und 204 Poseparameter, Kamera/Bildpunkte holen. Bisherige Einzelbildansicht fordert diese Zusatzdaten nicht an und bleibt unverändert.
2. **Nur aus den Anpassungsfotos**, NICHT aus dem Kontrollfoto, komponentenweise Float32-Mediane als gemeinsame 45er-Startidentität und 74 Größenkanäle 130..203 bilden. Gemeinsame Kopf-/Hand-/Größenanteile danach über alle Quellen gleich. Das ist nur Initialisierung; Ergebnis ist nicht bloß dieser Median.
3. Pro Foto gemeinsame Größen einsetzen, eigene Rotation/Rootpose beibehalten. Native prepareSharedFormBasis optional mit refinePose=true gegen dessen 2D-Bildpunkte initialisieren (bestehender begrenzter Posentest, keine gelockerten Winkelgrenzen). Falls dieser nicht übernommen wird, Kamera zusätzlich anhand derselben Modell-/Bildpunkte abgleichen. Auch Kontrollpose/-kamera werden nur aus Bildpunkten initialisiert, nicht gegen ihre Maske optimiert. Danach Posen während des gemeinsamen Formfits fest; noch KEINE vollständige gemeinsame Pose-/Form-Bündeloptimierung.
4. Bestehenden vollständigen Decoder für Basisnetz plus zwanzig Formbasisrichtungen verwenden. Native preparationRevision=2 liefert zusätzlich tatsächliche Decoderpunkte, finale Pose/Kamera und Bericht; Layout/Basisrevision 1 unverändert. Fixed-Parameter-/Baseline-/Topologiegleichheit im Kern nochmals prüfen. Ausdruck bleibt null, Größen im Fit fest, Posekorrekturen im vollständigen Decoder erhalten.
5. Foto-Maskenzeilen und initiale Modellkonturzeilen konservativ schneiden: beide Rumpfbereiche/Armfilter müssen bestehen, Fotomittellinie muss in Modellrumpfkomponente liegen. Mindestens zwölf Zeilen je Foto, anschließend höchstens etwa 24 verteilt verwenden. Keine Auswahl anhand kleiner Fehler oder guter späterer Verbesserung. Bikini nur innerhalb freigegebenem markiertem Fenster. Unterbrechungen ausdrücklich nicht zu bestätigten Linien überbrücken.
6. Worker optimiert 20 **gemeinsame** Körperformdeltas und eigene Kameratranslation je Anpassungsfoto. Beobachtung ist zusammenhängender Dreiecksnetz-Querschnitt um Foto-Rumpfmittellinie, nicht die gesamte äußere Breite einschließlich abstehender Arme. Getrennte Komponenten zusammenführen, dann Rumpfkomponente wählen; aktive Randableitungen analytisch. Breitenbereich 0,5–2 der initialen Modellrumpfbreite dient nur numerischer Plausibilität, keine validierte Anatomie.
7. Bestehende weiche Verlustfunktion/Prior/Iterationsgrenzen und gleiche Gewichtung je Foto bleiben. Kontrollkontur nicht im Optimierungsziel, Kontrollkamera für Vorher/Nachher unverändert. Übernahme nur bei Konvergenz und Verbesserung an JEDER Anpassungs-/Kontrollaufnahme (2 % und >0,05 Pixel). Das sind interne Versuchsregeln, keine Messgenauigkeit.
8. Zusatzkontrolle gegen künstlich schlechte gemeinsame Startform: die ursprünglichen Körperkoeffizienten des Kontrollfotos werden erst NACH dem Fit bei gleicher Pose/Kamera und gemeinsamen übrigen Parametern zum Vergleich ausgewertet. Wenn vergleichbar, darf gemeinsamer Kandidat diese Einzelbild-Körperform um höchstens 0,05 Pixel verschlechtern. Dessen Koeffizienten fließen trotzdem nicht in Startform/Training ein. Nicht vergleichbare Kontur zählt nicht als Erfolg; fehlende Kontrollkontur verwirft den Kandidaten. Ergebnis nennt verständlichen Ablehnungsgrund statt alle Verbesserungen pauschal grün zu bewerten.

### Ergebnis, Worker, Abbruch

- Bei Übernahme: **Gemeinsamer Formkandidat**, interne RMS-Tabelle (Arbeitsbildpixel), neue neutrale 3D-Vorschau. Native baseOnly=true dekodiert dafür genau einmal, keine unnötige weitere 20er-Basis. Noch keine Zentimeter/Cupwerte oder Profilübernahme. Modell kann spezielle Körperformen/weiches Gewebe trotz mehrerer Ansichten unzureichend darstellen; viele Frontfotos beweisen keine Tiefe.
- Direktes Gegenprüfen am Originalfoto, standardmäßig Kontrollaufnahme: Grün erkannte Maske, Orange gemeinsame Startform, Violett gemeinsamer Kandidat. Arbeitsbild wird neu SHA-geprüft geladen. Linien nur über bestätigte Zeilenabschnitte verbinden, Daten aus derselben Optimierungsprojektion. Bei Kontrollaufnahme identische vorab geschätzte Pose/Kamera für beide Formen. Wechsel zu anderen ausgewählten Fotos möglich; deren Kamera wird im Formfit separat angepasst, deshalb dort Änderungen nicht allein der Figur zuschreiben.
- Bei Ablehnung keine Kandidatenparameter/-konturen/-vorschau übernehmen; Bericht/RMS und Ablehnungsgrund sichtbar. Keine Diagnose „anderer Körperstand“ automatisch daraus ableiten. Unklare Masken, Kleidung, Haltung, Kameramodell und begrenzter Formraum bleiben mögliche Ursachen.
- Rechenworker als Blob aus ausschließlich zwei lokal gebündelten Skriptdateien; keine Worker-Netzwerk-/Mediendaten nach außen. Versionsprüfung, cachefreie lokale Ressourcen und deduplizierte Transferliste für Basis-/Topologiebuffer. Hauptthread bleibt für Fortschritt/Abbruch frei. Fitbudget 90 Sekunden, maximal 50 Iterationen je Teilfit; kein Geschwindigkeitsversprechen für das S25.
- Schließen, Android-Back, Abbrechen und App-Hintergrund stoppen Worker/weitere Stufen und fordern nativen Abbruch zwischen Inferenzaufrufen an. Aktuelle ML-Kit-Analyse kann auslaufen, deren Ergebnis wird dann verworfen. Keine nächste Datei nach Abbruch. Native Sitzungen/Tensoren geschlossen, Worker/Blob-URLs/GL-Kontext/Foto-Canvas freigegeben. Bei Dateibestand-/Kontextänderung keine alten Ergebnisse weiterverwenden. Nur freigegebene Kleidungskategorien anhand SHA bleiben in Sitzungscache, keine Bilder darin.
- Neue JSON-Verwendung weiterhin gegen **Android-kompatible checked JSONException** prüfen; Deklaration jsonVector throws org.json.JSONException aus Build-604-Fix erhalten. Keine Modelle/Toleranzen, Signierung, Lizenz-/Telemetriesperren oder Datenbankpfade geändert.

### Tatsächlich durchgeführte Prüfungen und Grenzen

- Vollständige native Klasse gegen reale ORT-1.31-Java-Klassen, Android-API-JAR, Android-kompatible checked-JSON-Bibliothek und Capacitor-Stubs kompiliert. Basisrekonstruktion mit realer Java-ORT und verifiziertem Build-598-Decoder erneut bestanden (max. 5,93638e-7 m, gleiche Modelle wie bisher), Eingaben/Größen fest und Abbruchcallback geprüft.
- Neue native Gruppenmethode selbst mit realer ORT, gepacktem Modellmanifest/Modellen, checked-JSON/Base64, aber nachgebildeter Android-Asset-/Capacitor-Hülle ausgeführt: baseOnly, volle Basis inklusive Poseninitialisierung bei gemeinsamen Größen, 70 tatsächliche Decoderpunkte, feste 99 Parameter und Abweisung fehlender Fotoeingaben bestanden. Kein echter Android-Bridge-/Gradle-/S25-Test.
- Neuer zusammenhängender Rumpfrand gegen bekannte synthetische Szenen geprüft, abstehende separate Armkomponente wird nicht zur Rumpfbreite. Analytische Ableitungen gegen zentrale Differenzen geprüft. Mit echten Decoderbasisdaten gemeinsamer Fit von drei künstlichen Ansichten plus Kontrolle: Kontroll-RMS 11,256 → 0,051 Pixel, Trainings-RMS 2,005/2,711/3,893 → 0,011/0,011/0,018. Zahlen gehören nur zu künstlichen bekannten Posen/Zielsilhouetten, keine reale Genauigkeit.
- Widersprüchliche Kontrollsilhouette abgelehnt. Zusätzlich Fall abgelehnt, der gemeinsame Startform verbessert, aber die unabhängige Einzelbild-Form der Kontrolle verschlechtert. Nicht vergleichbare Kontrollkomponente gibt kein Ergebnis, Nullform nicht als Verbesserung angenommen. Alter Python-/JS-Referenzfall weiterhin bestanden. Keine neue echte Körperstands-/Fotorekonstruktion außerhalb des Handys ausgeführt und keine Benutzerfotos dafür hochgeladen.
- Tatsächlicher Worker-Code in eigenem Host-Worker ausgeführt: echter Decoderfixture-Fit, Fortschritt/Ergebnis, übertragene/detachte ArrayBuffer, Fehlerprotokoll und harte Worker-Beendigung ohne späteres Ergebnis bestanden. Das testet Workerlogik, nicht Android-WebView-Verhalten.
- Tatsächliche UI mit DOM, nativer Canvas-Implementierung und Crypto, jedoch nachgebildeter Bild-/MLKit-/Body3D-/Worker-Brücke getestet: unbekannte Kleidung vor Vorschlag gesperrt, Bikini-Fenster, Sammelbestätigung, echte Buffertransfers, Startmediane ohne Kontrolle, gemeinsame Größen/eigene Pose, Foto- und Neutralvorschau, abgelehnter Kandidat ohne Vorschau, Nutzer-/Hintergrundabbruch, bestehende Kleidungsbewertung, URL/GL-Freigabe und unveränderte Archivdaten bestanden. Native-/Workerberechnung separat wie oben wirklich ausgeführt; daraus keinen vollständigen echten Fotopipeline-Test behaupten.
- Vorauswahl-/Kleidungs-/Duplikat-/Rahmen-/Kontexttests, alle vier bisherigen Inline-Skripte, drei externe Skripte, bisherige Einfoto-/Formvergleichs-/Kontur-/Farbkartenprüfungen erneut bestanden. Keine Rock/Kleid-Visionerkennung implementiert, sondern strikte Freigabe vor Vorschlag. Alle Lieferdateien/ZIP bytegenau geprüft.
- **Offen:** echter Browser/WebView-/Touch-/APK-Gruppentest, S25-Spitzenspeicher/Bridge-Transfer/Laufzeit, reale Masken-/Posenqualität und Eignung des MHR-Formraums. Noch kein vollständiger neuer Gradle-/APK-Lauf lokal. Pflichtprüfungen müssen im nächsten GitHub-Build bestehen. Keine künstlichen Testergebnisse als bestätigte Anatomie/Körpermaße ausgeben.

### Lieferung und konkreter nächster Schritt

ZIP **Mehrfoto-Pilot.zip** ist flach. Zuerst **body3d-multiview.js**, **body3d-multiview-ui.js**, **body3d-multiview-worker.js** nach **www**, danach **index.html → www**, **STATUS.md → Hauptordner**, **Body3DPlugin.java zuletzt → native**. Benutzer lädt selbst hoch, keine direkten Repo-Schreibzugriffe. Zwischenbuilds nicht installieren. Nach Upload alle sechs Dateien/main und finalen vollständigen erfolgreichen APK-Build prüfen, genaue Buildnummer nennen. APK immer als Update, niemals deinstallieren.

Erster Gerätetest erst nach geprüfter APK: **Tiffany Ryan → Shooting Nr. 2 öffnen → Mehrfoto-3D · Test**. Lokale Prüfung abwarten. Nur wenige geeignete Fotos ohne Rock/Kleid freigeben, Bikinis nur bei wirklich freiem markierten Abschnitt. Vorschlag bilden, vier bis sechs ausgewählt lassen, dieselbe Person/Körperstand einmal bestätigen, gemeinsam berechnen und App geöffnet lassen. Auch Ablehnung ist ein auswertbares Ergebnis. Screenshot des Ergebnis-/Fehlerberichts, bei Kandidat zusätzlich Kontrollfoto-Überlagerung, genügt. Keine Einzel-Messfelder erneut bearbeiten und keine weiteren Körperstände zusammenführen. Dauerhafte Freigabe zum Weiterarbeiten gilt.

## Historischer Stand: Build 602 Java-Kompilierfehler, gezielte Korrektur vorbereitet

main `27cc4982d46e2799cc3b42f3cc91e9d56cc32ecc` frisch geprüft. Seit Referenz 4aaf58c nur die drei gelieferten Kern-Dateien hochgeladen; body3d-multiview.js, STATUS.md und Body3DPlugin.java alle bytegenau angekommen. Build **602**, Lauf **40205477101**, Job **121205355209**, fehlgeschlagen bei **Build debug APK**. Die installierte App wird durch einen fehlgeschlagenen CI-Build nicht verändert. Mehrfoto-UI weiterhin nicht angeschlossen; kein Handytest für diesen Backendstand nötig.

### Nachgewiesene Ursache

Android-Javac meldet Body3DPlugin.java:231: `unreported exception JSONException; must be caught or declared to be thrown`. Neue Hilfsmethode jsonVector ruft JSONArray.put(double) auf, ohne die auf Android geprüfte JSONException zu deklarieren. Fehler liegt in der vom Assistenten gelieferten Java-Datei, nicht im Upload oder beim Benutzer. Kein Modell-/Kontur-/Gerätefehler.

Frühere lokale Prüfung benutzte eine gewöhnliche aktuelle org.json-JAR, deren JSONException eine RuntimeException ist. Dadurch blieb dieser Android-Typunterschied unentdeckt. Künftig native JSON-Verwendung ausdrücklich gegen eine Android-kompatible JSON-Bibliothek mit geprüfter JSONException kompilieren; gewöhnliche JVM-org.json allein genügt dafür nicht.

### Minimale Korrektur und tatsächliche Prüfung

Zwei vollständige Ersatzdateien vorbereitet: native/Body3DPlugin.java und STATUS.md. Im Java-Code genau eine Methodensignatur geändert: `jsonVector(float[] values) throws org.json.JSONException`. Beide Aufrufer liegen bereits in bestehenden try/catch(Exception)-Pfaden. Ausnahme nicht verschlucken und Fehler nicht als erfolgreiches Ergebnis ausgeben. Kein Algorithmus, keine Modell-/API-/UI-/Workflowänderung.

Unveränderten Fehler lokal mit Android-kompatibler JSON-JAR reproduziert: exakt dieselbe eine unhandled-JSONException-Stelle. Anschließend vollständige korrigierte Klasse gegen ORT-1.31-Java-Klassen, Android-API-JAR, diese Android-JSON-Bibliothek und Capacitor-Stubs kompiliert: erfolgreich. Zur Laufzeit ausdrücklich geprüft, dass JSONException KEINE RuntimeException ist. JSON-Float-Roundtrip und NaN-Abweisung bestanden; bestehende Canonicalisierungs-/Normalisierungstests mit derselben Bibliothek erneut bestanden. Keine erneuten teuren Modellläufe nötig, da ausschließlich die Ausnahmedeklaration geändert ist.

Noch kein neuer Gradle-/APK-CI-Lauf nach Korrektur; neuer Build muss nach Upload bestehen. Nicht bereits als grünen Android-Build darstellen. Der letzte sichtbare gerätetest-bestätigte Appstand bleibt 598; grüne Zwischenbuilds 600/601 enthalten nicht den vollständigen neuen nativen Kern und sind kein Grund zur Installation.

### Lieferung und nächster Schritt

Flaches ZIP **Mehrfoto-Buildkorrektur.zip**: **STATUS.md → Hauptordner**, danach **Body3DPlugin.java → native** ersetzen. Index, body3d-multiview.js, Python-Prototyp und Workflows nicht erneut hochladen. ZIP bytegenau geprüft. Benutzer lädt selbst hoch; danach aktuellen main und automatisch neu gestarteten vollständigen APK-Build prüfen. Alten Lauf 602 nicht bloß erneut ausführen, da er denselben fehlerhaften Commit verwendet. Noch keine Installation/weiterer Handytest für den weiterhin unsichtbaren Backendstand nötig. Anschließend Mehrfoto-Daten-/Worker-/UI-Integration fortsetzen; aktuelle Fehlerkorrektur nicht als abgeschlossene Mehrfoto-Appfunktion bezeichnen.

## Historischer Stand: Mehrfoto-Auswahl/Rechenkern und native Formbasis vorbereitet

main `4aaf58c6bbb45541c782ad2cd246926089f2de09` frisch abgerufen. Benutzer hat die zwei Entwicklungsdateien STATUS.md und body3d_multiview_probe.py vollständig und bytegenau hochgeladen; seit bisheriger Referenz 5968087 nur diese beiden Dateien geändert. Kein neuer Handytest für diesen Upload erforderlich. Sichtbare Appfunktion weiterhin Stand Build 598; spätere reine Entwicklungsdatei-Builds nicht als neue Mehrfoto-Oberfläche bezeichnen.

Vor Änderung AGENTS und aktuellen STATUS berücksichtigt, Referenzdiff geprüft und aktuelle main-Dateien gelesen. Die bekannten Gerätetests und Mehrfoto-Zielrichtung im folgenden historischen Abschnitt bleiben gültig. Benutzer möchte ohne wiederholtes „weiter“ vorankommen; keine neuen Einzelbild-Diagnoseschleifen als Ersatz für gemeinsame Formanpassung.

### Neu vorbereitete drei Ersatz-/Ergänzungsdateien

1. Neue **www/body3d-multiview.js**: wiederverwendbare Auswahl- und Optimierungslogik ohne DOM-/Netzwerk-/Archivzugriff. Noch NICHT in index.html eingebunden.
2. **native/Body3DPlugin.java**: optionale Ausgabe der bereits berechneten latenten Parameter und neue Vorbereitung einer linearen Formbasis für einen zukünftigen Mehrfoto-Auftrag.
3. **STATUS.md**: dieser Entwicklungsprüfstand.

Bestehende www/index.html, ArchiveDirectoryPlugin.java, Modelle, Python-Prototyp, APK-/Preflight-Workflow und MainActivity bleiben unverändert. Die bisherige App ruft die neuen optionalen Pfade noch nicht auf. **Noch keine sichtbare Mehrfoto-Funktion und noch kein echter Foto-Gruppenfit auf dem S25.** Neue native Klasse noch nicht als neue APK gebaut/auf S25 getestet.

### Quellenwahl aus bereits vorhandenen Geometrien

- Eingang ausschließlich Metadaten/Geometrien je Foto; kein Medienlesen und keine Speicherung im Auswahlkern. Expliziter bestätigter Shooting-/Körperstands-Schlüssel erforderlich, fremde Kontexte ausgeschlossen.
- Standard maximal sechs, mindestens vier genügend unterschiedliche Kandidaten; höchstens acht konfigurierbar. Letzter ausgewählter Kandidat als unabhängige Kontrollaufnahme reserviert, übrige für Anpassung. „ready“ bedeutet nur genügend Vorauswahl, keine geprüfte Körperform oder sichere Segmentierung.
- Erfordert fullBody/safelyFramed sowie Schulter-, Hüft-, Knie-, Knöchelpunkte und mindestens einen Kopfpunkt mit Konfidenz ≥0,6 innerhalb des Bildes, Mindestspanne, nutzbare Rumpflänge und Randabstand. Diese Vorbedingungen bleiben Heuristiken, kein Beweis für komplette/maßgeeignete Fotos.
- Nach Hüftmittelpunkt und Rumpflänge normalisierte 2D-Körper-/Armkonfiguration als Ähnlichkeitsmerkmal. Doppelte Medien-ID/Fingerprints ausschließen; weitere Kandidaten nach geometrischer Verschiedenheit und Punktkonfidenz wählen, nahezu gleiche Posen zurückstellen. Keine Perspektivbezeichnung als Wahrheit, keine automatisch behauptete Seiten-/Rückansicht oder Chronologie. 2D-Poseverschiedenheit garantiert keine verschiedene Kamera oder sichtbare Tiefe.
- Bereits gespeicherte bodyCheck.geometrySamples bieten die nötigen Felder. Die spätere Appanbindung muss vor Nutzung Foto-ID-Bestand/Analyseversion/Fingerprints auf Aktualität prüfen, Vorschläge als kleine Fotoliste gemeinsam bestätigen lassen und erst danach Maskeneignung prüfen. Das ist noch nicht implementiert; keine Archivdaten ungeprüft als finale Quellen verwenden.

### JavaScript-Kern für gemeinsame Form

- Erwartet 3..8 unabhängige Quellen mit mindestens zwei Fit- und einer Kontrollquelle; Auswahlstandard liefert mindestens drei Fit- plus eine Kontrollquelle. Explizite Rollen, gleicher Gruppenschlüssel, eindeutige Source-IDs und nichtleere unabhängige Fingerprints. Basisrevision und gepinnte Netzflächen-Topologie müssen stimmen.
- Alle Quellen müssen dieselbe 45er-Identitäts-Ausgangsform und dieselben 25 Kopf-/Hand- plus 74 Größen-/Skalierungsparameter (99 feste Parameter) deklarieren. Unterschiedliche Baselines/Größen werden abgelehnt, damit fotoabhängige Figuren nicht als „gemeinsame Form“ durchrutschen. Auch Kopf-/Handteil der Ausgangsform gegen die festen Parameter prüfen. Gültige Metadaten allein beweisen nicht die korrekte Erzeugung der Basis; zukünftiger nativer Datenadapter muss diese gemeinsamen Werte tatsächlich setzen.
- Passt 20 gemeinsame Körperkoeffizienten als Delta relativ zur gemeinsamen Ausgangsform und eigene Kameratranslation pro Fit-Foto an. Identitätsausgabe nach Übernahme besteht aus gemeinsamer Ausgangsform plus Delta, Kopf/Hand unverändert; Größenparameter bleiben fest. **Posen sind pro Ansicht vorgegeben und bleiben hier fest**. Damit weiterhin noch keine gemeinsame Pose-/Form-Optimierung aus unsicheren realen Fotos.
- Analytische Projektions-/Silhouettenableitungen, gleiche Zeilenschnitt-Grundlage wie Python-Prototyp, schwacher Formprior, soft_l1 mit gedämpften Normalgleichungen, höchstens 50 Iterationen je Teilfit. Erst Kamera bei unveränderter Form, dann gemeinsame Form/Kameras. Kameragrenzen relativ zu jeweiliger Ausgangskamera, Formdelta ±2 als reine experimentelle Zahlengrenze, nicht anatomisch validiert.
- Gleiche Gewichtung je Foto unabhängig von Zeilenzahl. Kontrollkontur NICHT im Fit, Kontrollkamera bleibt vorgegeben. Übernahme nur bei konvergiertem Kamera-/Formfit und Verbesserung an jeder Fit-/Kontrollquelle um mindestens 2 % und mehr als 0,05 Pixel. Noch keine fachlich validierte Maßfreigabe. Bei Verwerfen keine Kandidatenform/-kameras zurückgeben.
- Prüfungen endlicher Daten, richtiger Basisdimensionen (18.439×3×20), Flächenindizes, steigender Zeilen und Kamera vor Netz; Abbruchcallback, Fortschrittscallback und Zeitbudget zwischen Verarbeitungsschritten. Noch kein Worker integriert: synchronen Kern später NICHT auf dem WebView-Hauptthread starten. Zeitpunkt/Transfer/Abbruch der Worker-Anbindung bleiben offen.

### Native Erweiterung, bestehender Fotopfad bleibt Standard

- analyzePhoto fordert nur bei explizitem **includeParameters=true** zusätzlich 45 identityParameters und die finale 204er poseParameters samt parameterRevision=1 an. Vorhandene Einfoto-UI übergibt diese Option nicht. Bisherige Ergebnisse/Formvergleich/Konturpfade ohne diese Option unverändert.
- Neue Methode **prepareSharedFormBasis** erhält commonShape[45] und photoPose[204]. Zukünftiger Adapter muss Kopf/Hand/Größenanteile gemeinsam setzen und Foto-Rotationen getrennt belassen. Endliche Dimensionen und konservative Zahlenobergrenze prüfen; eine Aufgabe gleichzeitig über denselben Worker/Busy-/Cancel-/Pausepfad wie bisher.
- Verwendet nur vorhandenen vollständigen Decoder: Basisnetz zur gemeinsamen Ausgangsform, danach zwanzig Inferenzläufe mit jeweils einem Körperkoeffizienten +1. Liefert Differenzen relativ zum Basisnetz in Vision-Metern, Float32 little endian, Layout [Vertex,Achse,Körperkoeffizient]. Ausdruck bleibt null; Pose-/Größenkanäle werden zwischen diesen Basisläufen nicht verändert.
- Resultat enthält Basisrevision 1, Topologiehash, gemeinsame Ausgangsform und 99 feste Parameter, 221.268 Bytes Basisnetz und 4.425.360 Bytes Formbasis, jeweils Base64 transportiert. Das ist pro Foto ein merklicher transienter Transfer; kein S25-Spitzenspeicher-/Bridge-Benchmark. Keine Komprimierung/Quantisierung/Änderung der Gewichte. Maske/Medien/Profilwerte nicht im neuen API-Aufruf.
- Abbruch vor/zwischen/nach Decoderaufrufen, keine Unterbrechung einer laufenden synchronen Inferenz. Fehler/OOM geben Busy wieder frei; keine teilweise Formbasis übernehmen. Native Modelle/Telemetriesperren, Signierung, Lizenzen und bisherige numerische Referenzfehlergrenzen unverändert.

### Tatsächlich geprüft

- Vollständige Body3DPlugin-Klasse mit echten ORT-1.31-Java-Klassen plus Android-/Capacitor-Stubs kompiliert. Bestehende native Canonicalisierungstests erneut bestanden. Kein vollständiger Gradle-/Android-Build dieses Stands.
- Tatsächliche neue native prepareBasis-Hilfsmethode unter echter Linux-Java-ORT-1.31-Laufzeit mit verifiziertem Build-598-Decoder ausgeführt. Gemeinsame Ausgangsform/Posen nichtnull, zwanzig Basisläufe und zusätzliche unabhängige Decoderinferenz mit mehreren veränderten Koeffizienten. Maximale Rekonstruktionsabweichung **5,93638e-7 Meter**; Bytes/Layout, unveränderte Eingaben und Abbruchcallback bestanden. Kein körperlicher Genauigkeitsnachweis, kein S25-Test. Gesamte Android-Bridge/JSON-Übertragung nicht auf Host ausgeführt.
- Neuer JS-Kern mit denselben echten Decoder-Basisdaten des Python-Versuchs ausgeführt, keine Ersatzellipse/kein künstlicher anderer Körpergenerator. Drei Fit- und eine Kontrollansicht. End-RMS je Ansicht 0,080507 / 0,067683 / 0,076471 / 0,071505 Pixel; Abweichung zum unabhängigen Python-Fit unter 0,000001 Pixel. Ausgangs-Kamerafits leicht verschieden, keine Behauptung identischer Optimierungspfade. Native Basis mit Float32 getestet, JS-Vergleich verwendet die aus Python exportierten Float64-Basisarrays.
- Widersprüchliche Kontrollform korrekt abgelehnt und keine Kandidatenparameter zurückgegeben; bereits passende Nullform nicht als Verbesserung ausgegeben. Doppelte IDs/Fingerprints, anderer Körperstand, unterschiedliche feste Parameter/Identitätsbaseline, unbekannte Topologie, fehlende Kontrollquelle, falsche Basis/Zeilen abgewiesen. Echter Abbruch und abgelaufenes Zeitbudget geprüft.
- Vorauswahl gegen synthetische Geometriemetadaten geprüft: gleiche Gruppe, Duplikate/Fingerprints, nahezu gleiche Posen, Skalierungs-/Translationsnormalisierung, fehlende/unsichere Körper-/Kopfpunkte, angeschnittene Bildfassung, unterschiedliche Posen, Anzahlgrenze und genau eine Kontrollrolle. Keine echte Benutzerfoto-Vorauswahl auf dem S25 geprüft.
- JS-Syntax geprüft, tatsächliche abschließende Produktdatei erneut gegen die Decoderfixtures ausgeführt. Positivlauf auf Host rund 2.29 Sekunden (nur JS-Fit, keine Bildanalyse/Basisbereitung), kein Leistungsversprechen fürs Handy. Neue native Basisfunktion und vorhandene Referenzfunktionen verwenden unveränderte Modellassets. Flat-ZIP bytegenau geprüft, keine Medien/Modelle enthalten.

### Noch notwendige Integration, bevor ein Benutzer-Gruppentest sinnvoll ist

1. Auswahlkern an aktuellen Shooting-/Analysebestand anschließen, Vorschlag mit wenigen Vorschaubildern gesammelt bestätigen lassen. Fehlende/veraltete Geometrien lokal nachholen, ohne vollständige manuelle Feldbewertung.
2. Begrenzte lokale Erfassung der ausgewählten Fotos mit Parametern/Masken, Fortschritt/Abbruch; gemeinsame Identitäts-/Größeninitialisierung konsistent bilden, native Formbasis pro Foto bereiten. Gruppierung ausschließlich bestätigter Körperstand; kein automatisches Vermischen von Shootings.
3. Geeignete tatsächliche Foto-Konturen und Verdeckungen in einheitlichen Bildkoordinaten aufbereiten. Der aktuelle Rechenkern nutzt volle Modellsilhouette; die bisherigen sicheren Rumpfzeilen sind noch NICHT angeschlossen. Hintergrund/Haare/Arme/Kleidung nicht durch Körperform „wegoptimieren“.
4. Worker-/Speicher-/Transferintegration und Ergebnisvorschau, Kontrollaufnahme sichtbar behalten. Separate unsichere Posen/Kameras müssen fachlich mit berücksichtigt werden; bekannter-Pose-Test ist kein Beleg, dass die bisherigen fehlerhaften Einzelbildposen schon als Fitbasis genügen.
5. Erst dann begrenzter echter lokaler Mehrfoto-Test. Keine Zentimeter-/Cupwerte, Profilübernahmen oder verlässlich rekonstruierte Körperform vorher behaupten.

### Lieferung und nächster Schritt

Drei vollständige Dateien im flachen **Mehrfoto-Kern.zip**: **body3d-multiview.js → www**, **STATUS.md → Hauptordner**, **Body3DPlugin.java zuletzt → native**. Kein neuer Index/Workflow. Benutzer lädt selbst hoch; danach main/Dateien und nativen CI-Build prüfen. Die neuen Pfade sind noch nicht durch die UI erreichbar; daher keine APK-Installation und kein Handytest allein für diesen Backend-Prüfstand nötig. Dies ist weiterer implementierter Unterbau, keine fertige Mehrfoto-Appfunktion. Dauerhafte Benutzerfreigabe zum Weiterarbeiten gilt.

## Historischer Stand: Build 598 bestätigt; gemeinsamer Mehrbild-Formfit als Rechenprototyp geprüft

Berücksichtigtes main frisch abgerufen: `5968087fe3293dd79e78a09e4de749f2e20cfca1`. Seit Referenz 632e884 nur die drei Fotokontur-Dateien hochgeladen; nach Upload bytegenau mit Lieferung verglichen. Build **598**, Lauf **40193381811**, erfolgreich inklusive 3D-Assets, APK-/Telemetrieprüfung und dauerhafter Signierung; Artifact **Playboy-Archiv-Build-598**. AGENTS-/STATUS-Workflow gilt. Aktuelle Appdateien unverändert auf Basis dieses main.

### Gerätetests der Fotokontur bestätigt

- Tiffany Ryan, Shooting Nr. 2, bisheriges Foto mit angehobenen Armen: 18.439 Punkte, 1,8 Sekunden ohne Posentest. Fotokontur sichtbar, 52 Bildzeilen angezeigt, eine ausgelassen. Originalkamera-Punktmedian 35,9 Pixel / 2,33 % Diagonale, Maximum 84,3; angepasster Kameramedian 21,6. Grün/Orange am Rumpf sichtbar verschieden. Technische Darstellung bestätigt, nicht richtige Anatomie.
- Danach Posentest mit Kontur: angewendet, 70/70 Paare, Median 5,5 Pixel / 0,36 %, Maximum 18,7. Maximalwinkel 8,6°, Kontroll-RMS 24,0 → 8,8 Pixel; erneut 52/1 Konturzeilen. Konturabweichungen bleiben sichtbar, keine klare Konturverbesserung aus Screenshots bewiesen. Grenze nicht erhöhen. Keine Wiederholung dieser Einzelbildtests nötig.
- Benutzer weist zutreffend darauf hin, dass neben Pose auch die geschätzte Figur abweicht. Bisherige Pose-/Kamerafits hielten Körperform ausdrücklich fest und konnten diesen Teil gar nicht korrigieren. Kamera verändert Projektion, nicht die zugrunde liegende Figur. Exakte Fehleraufteilung trotzdem nicht aus Konturbild allein behaupten.

### Verbindliche neue Arbeitsrichtung

Benutzer bestätigt ursprüngliches Ziel: möglichst viele ergänzende Fotos desselben Körperstands gemeinsam nutzen. Eine gemeinsame Körperform, eigene Pose und Kamera je Foto. Automatische Auswahl unterschiedlicher, geeigneter Ansichten mit gesammelter Bestätigung; keine erneute Feld-für-Feld-Bearbeitung. Ähnliche Aufnahmen und Videoframes dürfen nicht künstlich mehrfach zählen. Tiffany Ryan Shooting Nr. 2 bleibt begrenzter Testfall, mehrere Shootings nur nach bewusster Körperstandsbestätigung. Tahlia 1/2/6 frühere Gruppe bleibt separate Vorgabe; keine IDs erraten oder Profil-/Gruppendaten automatisch schreiben.

Keine bloße Mittelung vorhandener Einzelbildnetze als Mehrbildrekonstruktion bezeichnen. Der gemeinsame Formparameter muss gegen mehrere Beobachtungen tatsächlich optimiert und an unabhängiger Ansicht kontrolliert werden. Keine weiteren App-Diagnoseschalter als Ersatz für diesen Kern ausliefern. Die automatische mobile Quellenwahl und gemeinsame Formanpassung sind noch NICHT in der APK implementiert.

### Neu: reproduzierbarer synthetischer Rechenprototyp

Neue vollständige Datei **body3d_multiview_probe.py** im Repository-Hauptordner, zusammen mit dieser STATUS-Datei vorbereitet. Reiner Entwicklungsversuch auf Host; keine Android-/UI-/Workflowänderung, keine Archivmedien, keine Profilwerte, keine Cloudverarbeitung von Benutzerfotos. Benutzer benötigt keinen PC und soll das Script nicht selbst ausführen. Ein APK-Build nach Upload nur dieser zwei Entwicklungsdateien enthält dieselbe App wie 598 und muss nicht installiert werden.

- Modellassets direkt aus verifiziertem Build-598-APK-Artifact gelesen. Artifact-ZIP-SHA 80fe11f7e7f620577a814fcc5a05eda1431d4a169be53d0b520e3d0db84e9cc4 geprüft; Decoder, Netzflächen und Manifest aus APK extrahiert, Dateilängen und SHA-256 gegen APK-Manifest geprüft. Keine anderen Gewichte eingesetzt.
- Vor ORT-Import ORT_DISABLE_TELEMETRY=1, zusätzlich API-Abschaltung; ORT 1.31.0 CPU, zwei Threads, gleiche deaktivierte BF16-/GELU-Abkürzungen. Frühere Modelle/Exporter/Referenztoleranzen unverändert.
- Decoder ist bei festgehaltener Pose und allen Größenkanälen linear in seinen Identitätskoeffizienten. Tatsächlichen Decoder je Ansicht mit Nullform und 20 Körperbasisvektoren gerechnet; daraus schnelle kombinierbare Basis für erste 20 Körperkoeffizienten. Kopf-/Handkoeffizienten 20..44 sowie Größenkanäle 130..203 in diesem Versuch identisch null/fest; nicht pro Foto frei zum Ausgleichen einer abweichenden Körperform. Linearkombination gegen zusätzliche echte Decoderinferenz geprüft, maximale Koordinatenabweichung 1.02063158e-06 Meter. Ausschließlich Rechenparität, keine körperliche Genauigkeit.
- Vier künstliche Ansichten derselben bekannten synthetischen Form, unterschiedliche bekannte Posen sowie Drehungen 0°, -65°, 70°, 135°. Drei Anpassungsansichten und eine vollständig zurückgehaltene Form-Kontrollansicht. Keine Fotografien und keine realen Maskenfehler. Posen und Drehrichtungen sind VORGEGEBEN, werden hier NICHT optimiert. Nur die Kameratranslation je Anpassungsansicht wird neben 20 gemeinsamen Körperkoeffizienten frei angepasst. Die Kontrollkamera bleibt bekannt/fest.
- Beobachtungen sind tatsächliche äußere Zeilenschnitte des projizierten Dreiecksnetzes. Kein unterstellter bekannter Vertex als Fotokonturkorrespondenz. Schnittpunkte mit Netzrändern analytisch berechnet; keine Rasterauflösung als künstliche Optimierungsgrenze. Volle Silhouette enthält auch Gliedmaßen, deshalb noch kein sachlich geprüfter Torsofit für Fotos.
- Analytische Ableitung der perspektivischen Projektion und des jeweils aktiven Silhouettenrandes nach Form und Kameratranslation; gegen unabhängige zentrale Differenzen für drei Formparameter und alle drei Kameraparameter geprüft. Form-/Kamerafit per begrenztem Least Squares mit soft_l1; Kameras zunächst bei unveränderter Nullform optimiert, damit der Ausgangsvergleich nicht nur von schlechter Kamera profitiert. Je Ansicht gleicher Beitrag unabhängig von Zeilenzahl; schwacher festgelegter Formprior, Beta-Grenzen ±2 als numerische Experimentgrenzen, keine anatomisch validierten Grenzen.
- Kontrollierte synthetische Zielkontur mit 0,08 Pixel unabhängigem Rauschen. Kleine Werte sind bewusst einfache Rechenprüfung innerhalb desselben Generatormodells (Inverse-Problem-Test), kein Nachweis für reale Fotos oder Menschen. Bestehen erfordert Verbesserungen an jeder Anpassungs- und Kontrollansicht, mindestens 2 % und mehr als 0,05 Pixel; diese Schwellen sind nur Experimentregeln, keine validierte Freigaberegel für Körpermaße.

### Tatsächliche Ergebnisse des abschließenden Laufs

- Positivfall: acht Solverauswertungen, alle drei Anpassungsansichten verbessert. Kontur-RMS 1,273 → 0,081; 2,594 → 0,068; 2,709 → 0,076 Pixel. Zurückgehaltene vierte Ansicht 2,380 → 0,072 Pixel, obwohl ihre Kontur nicht im Fit war. Synthetischer Kontrolltest bestanden.
- Gegen bekannte generierte Oberfläche: RMS normierter Netzhöhe 0,34284 % → 0,00983 %. Diese Werte sind KEINE Genauigkeit am Benutzerarchiv. Auch passende Silhouetten bestimmen die zugrunde liegenden Koeffizienten nicht exakt; Koeffizienten-RMSE noch rund 0,0667. Einzelne gut passende Fotos lösen daher nicht automatisch Formmehrdeutigkeit.
- Negativkontrolle: Kontrollansicht absichtlich aus widersprüchlicher anderer Form erzeugt. Fit der drei Trainingsansichten unverändert gut, aber Kontroll-RMS 1,930 → 4,271 Pixel. Gemeinsames Ergebnis korrekt abgelehnt. Diese Kontrolle ist ein künstlicher Widerspruch, keine automatische Erkennung tatsächlicher Körperstandsänderungen.
- Bereits passende Nullform: keine Änderung als Verbesserung ausgegeben, Ergebnis nicht übernommen. Doppelte Source-ID, unterschiedliche deklarierte Körperstandsgruppen und fehlende Kontrollansicht abgefangen. Eindeutige IDs allein beweisen keine unabhängigen Ansichten; echte Duplikat-/Ansichtsclusterprüfung bleibt später nötig.
- Gesamter letzter Hostlauf rund 16.3 Sekunden einschließlich Basisberechnungen, Positiv-/Negativ-/Nullfall und Guards. Kein S25-Benchmark; ORT meldete unvollständige Host-CPU-Erkennung, Rechnung wurde dennoch vollständig ausgeführt und Prüfungen bestanden.
- Ausgeliefertes Script selbst vollständig erneut mit verifizierten Assets ausgeführt; Python-Syntax geprüft. Flaches ZIP enthält nur vollständige STATUS.md und body3d_multiview_probe.py, bytegenau abgeglichen. Keine Modellgewichte/Benutzerfotos/APK enthalten. App-/Native-/Workflowdateien gegenüber main unverändert.

### Offen, bevor es eine echte Mehrfoto-Appfunktion gibt

1. Automatische, nachvollziehbare Auswahl unterschiedlicher Fotos desselben bestätigten Körperstands. Sichtbare Zielperson, Unabhängigkeit/Ähnlichkeit, ergänzende Perspektiven und Verdeckungen berücksichtigen; mehrere frontale Fotos liefern nicht automatisch beobachtete Tiefe/Rückseite.
2. Mobile flüchtige Erfassung von Fotoeingaben, Masken, Form-/Größenparametern, Posen und Kameras, mit Fortschritt/Abbruch und ohne Archiv-/Profiländerung. Gemeinsame Größen-/Skalierungskanäle konsistent festlegen; getrennte fotoabhängige Größen würden die gemeinsame Form umgehen.
3. Erweiterung vom bekannten-Pose-Prototyp auf unsichere, fotoabhängige Posen/Kameras. Vorhandener 2D-Posentest kann dafür nur eine Initialisierung sein. Gegen falsche Posen, Segmentierungsfehler, Kleidung, Arme und Hintergrund robuste Maskenbeobachtungen plus getrennte Kontrollen erforderlich. Keine ungeprüfte Figuranpassung, die Pose-/Maskenfehler kompensiert.
4. Android-Integration und echte lokale Mehrfoto-Kontrollansicht; erst danach Fachprüfung einer gemeinsamen Form. Physikalische Skalierung, Zentimeter-/Cupwerte und Profilübernahme weiterhin gesperrt.

### Lieferung und Arbeitsfortsetzung

Zwei vollständige Entwicklungsdateien im flachen ZIP **Mehrfoto-Rechenprototyp.zip**, beide ins Hauptverzeichnis: STATUS.md und neue body3d_multiview_probe.py. Keine vorhandene Java-/Index-/Workflowdatei ersetzen, keine neue APK installieren und kein weiterer Gerätetest für diesen rein synthetischen Prüfstand nötig. Benutzer lädt selbst hoch; danach main abgleichen. Dies ist ein nachvollziehbarer Entwicklungsprüfstand, keine fertige Mehrfoto-Rekonstruktion. Dauerhafte Freigabe zum Weiterarbeiten gilt; keine wiederholte „weiter“-Freigabe oder Rohfoto-Cloud-Uploads verlangen.

## Historischer Stand: Build 594 Farbansicht bestätigt; Foto-Konturdiagnose vorbereitet

Vor Bearbeitung main erneut abgerufen: `632e8845fa42d993189b0d014bb019a54897d151`. Seit letzter Referenz 26fb441 nur die zwei gelieferten Farbansichtsdateien geändert; beide nach Benutzerupload bytegenau geprüft. Bestehende AGENTS-/STATUS-Regeln gelesen, vollständiger aktueller STATUS-Text aus main übernommen; auf diesen aktuellen Dateien weitergearbeitet. Build **594**, Lauf **40177600318**, erfolgreich inklusive Modellassets, APK-/Telemetrieprüfung, permanenter Signierung, Artifact **Playboy-Archiv-Build-594**.

### Neuer bestätigter Gerätetest

Benutzerscreenshots zeigen dieselben beiden Fotos in **Tiffany Ryan · Shooting Nr. 2**, Referenz `27006_full.jpg`, Vergleich `26994_full-0.jpg`: RMS **0,369 %**, größter einzelner Punktabstand **0,644 %** der normierten Netzhöhe. Farbansicht vorne und seitlich sichtbar, Auswahl und Legende funktionieren auf S25. Größere Unterschiede visuell an Brust, Armen sowie Hüfte/Oberschenkeln, geringere im Schulterbereich; keine abgesicherte Regionalmessung. Die vorherigen 0,354 % stammen aus einem anderen Gerätedurchlauf; identische Rahmen-/Eingabedaten wurden nicht nachgewiesen, keine numerische Regression oder Verbesserung daraus ableiten. Keine anatomische oder metrische Genauigkeit bestätigt. Weitere Wiederholung dieses neutralen Farbtests vorerst nicht erforderlich.

### Nächster Schritt: Fotokontur ansehen statt Modell nur mit sich selbst vergleichen

Die vorhandene Personenmaske aus ML Kit wird schon beim automatischen Rahmenvorschlag lokal gerechnet, bisher aber nur zu wenigen Breitenwerten verdichtet. Neue optionale Ausgabe und Konturzeichnung nutzen genau diesen bestehenden Aufruf; keine zusätzlichen Bildmodell-/Decoderläufe, kein neuer ML-Download, keine Umfangs-/Ellipsenberechnung oder Reaktivierung verworfener Maßheuristiken.

Drei vollständige Ersatzdateien vorbereitet, noch nicht hochgeladen, als neue APK gebaut oder auf S25 getestet: `www/index.html`, **`native/ArchiveDirectoryPlugin.java`**, `STATUS.md`. **Body3DPlugin.java unverändert**, ebenso Modelle, APK-/Preflight-Workflow, MainActivity, Signierung und Datenmodell.

### Native Erweiterung der bestehenden Poseanalyse

- `analyzePose` akzeptiert optional `includePhotoMask`, Standard false. Alle bisherigen Galerie-/Video-/Archivanalysen rufen ohne diese Option weiter denselben bisherigen Pfad auf. Nur der flüchtige Einfoto-Rahmenvorschlag fordert die neue Ausgabe an. Bestehende Konturbreiten und Posebeurteilungen unverändert.
- Nach bestehender Segmentierung zusätzlich kompakte Konfidenzmaske `photoMask`: Revision 1, Quelle mlkit_person_confidence, Bild-/Maskenmaße, Base64-Uint8. Lange Kante höchstens 256; Seitenverhältnis erhalten, nächster Pixel am jeweiligen Zielpixelzentrum, Konfidenz 0..1 auf 0..255 gerundet. Höchstens 65.536 Nutzbytes; bei 1280-Pixel-Arbeitsbild gröbere Abtastung als Originalfoto, keine pixelgenaue anatomische Grenze.
- Liest duplizierten ByteBuffer in dessen ursprünglicher Byteordnung, verändert dessen Position nicht. Dimensions-/Längen-/Nichtendlichkeits-/Wertebereichsprüfung. Fehlende/ungültige optionale Maske markiert nur photoMaskUnavailable und lässt bisherigen Posepfad bestehen. Erfolgs-/Fehler-Cleanup von Detector, Segmenter und Bitmap bleibt erhalten.
- Offizieller API-Vertrag geprüft: ohne enableRawSizeMask liefert SegmentationMask die InputImage-Abmessungen, Float32-Konfidenz 0..1 in nativer Byteordnung. Quelle: https://developers.google.com/android/reference/com/google/mlkit/vision/segmentation/SegmentationMask und https://developers.google.com/ml-kit/vision/selfie-segmentation/android . Bestehende SINGLE_IMAGE_MODE-Konfiguration ohne RawSizeMask erhalten.

### Sichtprüfung im Foto, keine neue Messung

- Unter berechnetem Foto neue Checkbox **Fotokontur (Test)**, Standard AUS, erst mit Ergebnis und passender Personenmaske bedienbar. Einschalten blendet die dichte Bild-/3D-Punktwolke und die violette Netzfüllung aus; Originalfoto und dünne Konturlinien bleiben sichtbar. Benutzer kann Netzfüllung anschließend bei Bedarf wieder einschalten. Einschalten der Punktwolke schaltet Kontur aus; Legende wechselt passend.
- Grün zeigt geeignete Außenkanten der erkannten Personenmaske im vorgeschlagenen Rumpfbereich, Orange den äußeren projizierten Modellumriss in denselben Bildzeilen. Kein direkter Ground-Truth-Körperrand: Maske kann Haare/Kleidung/Hintergrund einschließen. Sichtprüfung ausdrücklich erforderlich; kein Fehlerprozentwert, keine Körpermaße und keine automatische Formanpassung.
- Rumpfbereich allein als Diagnosefenster aus Schulter-/Hüftpunkten: 18 % unter Schultermittelpunkt bis 12 % unter Hüftmittelpunkt der vertikalen Schulter-Hüftspanne. Diese Grenzen sind KEINE anatomischen Brust-/Taillen-/Hüftmesshöhen und erhalten keine solchen Labels.
- Erfordert alle acht Schulter-, Hüft-, Ellbogen- und Handgelenkpunkte mit Konfidenz mindestens 0,7 innerhalb des Bildes und nutzbare vertikale Rumpfspanne. Zusammenhängende Personenmaske um interpolierte Rumpfmittellinie, Saatkonfidenz mindestens 204/255, Laufgrenze 140/255. Bildrandkontakt, übermäßig breite Außenkante, weicher/unklarer Maskenrand und Nähe zu Armlinien werden konservativ ausgelassen. Armnähe über Kapseln um Schulter/Ellbogen/Handgelenk, Radius 16 % der größeren Schulter-/Hüftpunktdistanz, mindestens drei Maskenpixel. Das sind heuristische Störfallfilter, keine validierte anatomische Segmentierung.
- Weniger als sechs geeignete Bildzeilen oder fehlende Punkte: keine grüne Fotokontur, erklärender Hinweis. Zwischen ausgelassenen Zeilen keine Verbindung/Interpolation zeichnen. Grün fehlt bedeutet ungeprüft, nicht korrekter Modellrand. Auch hohe Segmentierungskonfidenz kann sachlich falsch sein; Kleidung/Haare nicht zuverlässig separat erkannt.
- Orange aus Rasterung derselben posierten Netzpunkte und derselben in der Fotoansicht ausgewählten Kamera. Projektionsfunktion/Fokus/Bildmitte unverändert. Dreiecke vor Kamera auf Maskenauflösung binär vereinen; Modellrand nur, wenn ein zusammenhängender Modellbereich um Fotomittellinie vorhanden und nicht angeschnitten ist. Kann weiterhin Arme/andere Modellteile enthalten, deshalb äußerer Modellumriss statt bestätigte Rumpfoberfläche. Keine künstliche Anpassung an Grün, keine Breitenkorrektur oder Auswahl nach geringem Fehler.
- Kamera Original/Angepasst/Posentest aktualisiert Kontur; Cache gilt nur für aktuelle Kamera und aktuelles Fotoergebnis. Maskenantwort darf verspätet ankommen, überschreibt dann keinen manuell gesetzten Rahmen und kein Ergebnis; nach Schließen ignorieren. Fehlende alte native Ausgabe/Segmentierungsfehler lässt bisherigen Einfoto- und Formvergleich nutzbar.
- Neuberechnung/Rahmen-/Posenoptionswechsel räumt Modellkontur und Cache auf, sperrt Konturschalter bis Ergebnis; zur selben Fotoquelle gehörende Personenmaske bleibt flüchtig verfügbar. Schließen verwirft die Foto-Masken-/Konturdaten. Referenz- und Farbvergleich weiterhin ausschließlich normalisierte Netze, ohne Übernahme von Masken.
- Keine Archiv-/Profil-/IndexedDB-Schreibvorgänge, Medienuploads, Gruppenänderung, Migration oder Schema-Bump. Die neue Maske wird von keinem Archivpersistenzpfad angefordert oder gespeichert.

### Tatsächlich geprüfte Änderung und Grenzen

- Vollständige neue ArchiveDirectoryPlugin-Klasse gegen echte Google-ML-Kit-Klassen der verwendeten Pose-/Segmentierungsversionen, Vision-/Task-Bibliotheken, Android-API-Jar sowie Capacitor/SAF/MainActivity-Stubs kompiliert. Kein vollständiger Gradle-/Android-Build.
- Exakt aus Produktquelle extrahierten statischen Maskenpacker auf JVM ausgeführt: beide Byteordnungen, Quantisierung, 512×256 → 256×128, unveränderte ursprüngliche Bufferposition, Längen-/Dimensionsgrenzen, NaN und ungültige Konfidenz. Ganze Klasse auf Host nicht initialisiert, weil zusätzliche Android-/MLKit-Laufzeitabhängigkeiten fehlen; keine tatsächlich ausgeführte MLKit-Inferenz in diesem Arbeitsgang.
- Alle vier Inline-Skripte syntaktisch geprüft. Tatsächliche Konturfunktionen mit synthetischer bekannter Personenmaske und tatsächlicher Produkt-Projektion geprüft: Kantenpositionen, native Datenkennungen/Seitenverhältnis, fehlende Gelenke, Armnähe, weiche Maskenkante, Randanschnitt, Kameraverschiebung, hinter Kamera liegendes Netz und keine Linienbrücken über ausgelassene Zeilen. Grüne/orange Linien mit nativer Canvas-Bibliothek gerendert und Bild visuell geprüft. Keine Benutzerfotos als Testeingabe.
- Tatsächliches Panel-Script mit simuliertem DOM geprüft: neue optionale Native-Anforderung, verspätete Antwort während Busy ohne Rahmenänderung, Kamera-Cache/Legende, Antwort nach Schließen ignorieren, fehlende Maske und gesperrter Schalter nach clear. Bestehende Referenz-/Kontext-/Formvergleichs-/Farbkartenprüfungen und echte Canvas-Tiefen-/Farbrastertests erneut bestanden.
- Kein echter Browser-/WebView-/Touchtest, kein neuer APK-Build und kein S25-Konturtest dieser Erweiterung. Vorhandene 3D-Modelle/Decoder und deren Toleranzen unverändert; kein erneuter Export nötig. Nächste CI muss vollständige Pflichtprüfungen bestehen. S25-Bildmaskenqualität, Verfügbarkeit konservativ gefilterter Konturen, Laufzeit/Speicher und sichtbare Linienabstände bleiben offen.
- Flaches Liefer-ZIP gegen alle drei vollständigen Ersatzdateien bytegenau geprüft; keine Modellgewichte oder Archivmedien enthalten.

### Lieferung und nächster Schritt

**1. index.html → www**, **2. STATUS.md → Hauptordner**, **3. ArchiveDirectoryPlugin.java zuletzt → native**. Nicht mit Body3DPlugin.java verwechseln. Benutzer lädt selbst hoch. Anschließend main/Dateien abgleichen und konkrete vollständige erfolgreiche APK-Buildnummer nennen. Zwischenbuilds nicht installieren; APK ausschließlich als Update, niemals deinstallieren.

Gerätetest erst nach geprüfter APK: nur eines der bisherigen Ganzkörperfotos, möglichst das mit angehobenen Armen und sichtbaren Seiten. 3D-Test öffnen, Rahmen prüfen, einmal berechnen. Unter Foto **Fotokontur (Test)** einschalten. Erwartet: Foto ohne dichte Punkte/Netzfüllung, grüne Personen- und orange Modelllinien im geeigneten Rumpfabschnitt, dazu erklärender Bericht. Ausgelassene Linien/entsprechender Hinweis sind zulässiges Diagnoseergebnis, keine Aufforderung zur Feldbewertung. Screenshot mit Foto und Konturbericht genügt. Kein Zweifoto-Referenztest erneut erforderlich. Danach tatsächliche Maskenqualität und Störeinflüsse beurteilen, erst dann an gezielte Formanpassung denken. Keine verlässlichen Maße behaupten.

## Historischer Stand: Build 592 bestätigt; lokale Farbansicht vorbereitet

main `26fb441c66c842123b2cbb961724079dbbd2820f` frisch abgerufen. Seit bisheriger Referenz 19b5bb5 ausschließlich drei gelieferte Formvergleichsdateien hochgeladen; alle bytegenau gegen Lieferung geprüft. Build **592**, Lauf **40175861935**, erfolgreich inklusive 3D-Asset-Vorbereitung, APK-/Telemetrieprüfung, permanenter Signierung und Artifact **Playboy-Archiv-Build-592**. Vor Änderungen aktuellen main-Dateistand verwendet; bestehende AGENTS-/STATUS-Regeln gelten.

### Bestätigter Gerätetest und korrekte Zuordnung

Screenshot zeigt **Tiffany Ryan · Shooting · Nr. 2**, Referenz `27006_full.jpg`, Vergleich `26994_full-0.jpg`, Gesamtnetz-RMS **0,354 % der normierten Netzhöhe**. Beide Fotos werden korrekt als zwei unterschiedliche Medien im gleichen Shooting verglichen; neutraler Formvergleich auf S25 technisch bestätigt. Die UI-Zuordnung ist Tiffany Ryan, nicht Tahlia; frühere Annahmen zum Namen dieser zwei Testfotos nicht weiterführen. Tahlia-Gruppierungswunsch 1/2/6 bleibt davon unberührt.

Im gezeigten Lauf Posentest AUS: Originalkamera 70/70 Punktpaare, Median 35,3 Pixel / 2,29 % Diagonale, Maximum 84,4; angepasster Kameramedian 21,1. Deutliche Pose-/Konturabweichungen weiter sichtbar. Neutraler Formvergleich und Punktvergleich prüfen unterschiedliche Dinge; 0,354 % ist keine Maßfehler-/Genauigkeitsangabe. Keine echten Maße oder Profilwerte bestätigt.

### Entscheidung: zunächst örtliche Unterschiede sichtbar machen

Der Gesamt-RMS kann größere Abweichungen kleiner Netzbereiche verdecken. Benutzer stimmt weiterer Arbeit an Brustkorb/Taille/Hüfte zu. Die offiziellen MHR-Werkzeuge gruppieren Netzpunkte über Gelenknamen und Skinninggewichte (Quelle geprüft: https://github.com/facebookresearch/MHR/blob/main/tools/mhr_create_segmentation/example.py). Daraus allein folgen nach unserer Einordnung noch keine validierten Brust-/Taillen-/Hüftmessregionen oder Umfangslinien. Keine willkürlichen Höhenbänder unter anatomischen Namen als fertige Regionalmessung ausliefern.

Stattdessen jetzt ein begrenzter visueller Zwischenschritt: farbige Darstellung des Punktunterschieds am neutralen Vergleichsnetz. Automatische anatomische Regionalwerte bleiben offen. Die Darstellung soll klären, wo Unterschiede liegen, bevor solche Regionen fachlich festgelegt und geprüft werden.

### Neu vorbereitet, noch nicht auf dem Gerät geprüft

Zwei vollständige Ersatzdateien: `www/index.html`, `STATUS.md`. Native Plugin-Datei, Modelle, Preflight-/APK-Workflow unverändert gegenüber Build 592. Keine zusätzlichen Modellaufrufe und kein neues Asset erforderlich.

- Nach Merken einer Referenz und Berechnung eines anderen Fotos desselben eindeutigen Einzelmodel-Shootings erscheint im vorhandenen Formvergleich eine **Neutrale Ansicht**. Auswahl **Vorne**, **Schräg vorne**, **Seite**, **Hinten**, **Andere Seite**. Rückseite ist nur die Rückseite des geschätzten Netzes, keine zusätzlich beobachtete Fotoinformation.
- Zeigt das bereits normalisierte neutrale Netz des Vergleichsfotos; Farbwert je Vertex `100 * norm(current - reference)`. Gleiche korrespondierende Topologie wie beim RMS. Keine neue Registrierung, Kameraoptimierung, Anpassung oder individuelle Skalierung für den Farbvergleich. Orthografische Anzeige passt lediglich den Bildausschnitt an die Darstellung an.
- Feste Skala für alle Vergleiche: Blau = 0, Gelb = 0,5, Rot = ab 1 % der normierten Netzhöhe. Größere Werte werden farblich bei Rot gesättigt; größter tatsächlicher Vertexabstand separat genannt. Farben zwischen Vertexwerten baryzentrisch interpoliert. Keine unterschiedliche Autoskalierung, kein richtig/falsch-Schwellenwert, keine Ampel für anatomische Genauigkeit. Ein großer Punktabstand enthält auch tangentiale Korrespondenzunterschiede und ist kein Abstand zum echten Körper.
- CPU-Canvas-Rasterung 600×720, orthografische Projektion, pixelweiser Tiefenpuffer verdeckt hintere Oberflächen korrekt. Seitenansichten können durch Arme verdeckt sein; Schräg-/andere Seite sind zusätzliche Sichtmöglichkeiten. Keine künstliche Armabtrennung oder implizit valide Torsosegmentierung.
- Darstellung nur nach tatsächlich vorliegendem Zweifotovergleich, nicht für Referenz selbst, unbekannte Zuordnung oder unberechnetes Foto. Referenzspeicherung/Medienidentität/Shooting- und Archivwechselregeln aus 592 erhalten. Kein weiterer Eingabefeldsatz.
- Neuberechnung/Rahmenänderung/Optionswechsel löscht aktuelle Karte; Referenz verbleibt wie zuvor flüchtig. Leeren oder Kontextwechsel blendet Karte aus und verkleinert ihren Canvas auf 1×1. Cache nur für dieselben zwei Arrays und Ansichtsrichtung; kein erneutes Rasterisieren bei unveränderter Anzeige. Ansichtfehler isoliert: Zahlenvergleich und Fotoanalyse bleiben nutzbar, Fehlerhinweis statt Karte.
- Keine Profil-/Archiv-/IndexedDB-Schreibvorgänge, keine Medienübertragung, Migration, Maße oder automatische Körperstandsgruppen. Keine Anatomie-/Maßgenauigkeit aus kleinen Unterschieden ableiten.

### Tatsächlich geprüft

- Alle vier vollständigen Inline-Skripte syntaktisch geprüft; bestehende Formvergleichs- und Paneltests erneut bestanden.
- Lokale Vertexabstände gegen bekanntes Beispiel geprüft (ein Punkt mit 0,01 normierten Einheiten → 1 %); feste Palettenendpunkte/Mittelpunkt/Sättigung geprüft. Falsche Dimensionen, ungültige Ansicht, nichtendliche Punkte und unzulässige Flächenindizes abgewiesen.
- Tatsächlicher Produkt-Rasterizer mit nativer Canvas-Bibliothek ausgeführt: sich überlagernde nahe/ferne Dreiecke liefern die erwarteten tatsächlichen Vorderpixel; Rückansicht kehrt Sichtbarkeit korrekt um. Synthetische geometrische Figur vorne/seitlich gerendert und Bild visuell geprüft. Keine Benutzerfotos oder echten Modellresultate für diese Rasterprüfung verwendet.
- Tatsächliches Panel mit simuliertem DOM und echter Canvas-Fläche geprüft: Karte sichtbar, Cachewiederverwendung, Ansichtswechsel, Leeren, Canvasfreigabe, ungültige Kartendaten mit weiterhin vorhandenem Zahlenvergleich. Zusätzlich Kontext-/Mehrmodel-/Duplikat-/Referenztests, native Aufrufflags, alte APK abweisen und Knopfzustände nach Fehler erneut bestanden.
- Kein echter Browser-/WebView-/Touchtest dieser Erweiterung, keine neue Gradle-/APK-Kompilierung und keine S25-Laufzeit-/Speichermessung in diesem Arbeitsgang. Native-/Modellrechnung unverändert und daher kein erneuter Exportlauf erforderlich. Nächster CI-Build muss vorhandene vollständige Pflichtprüfungen bestehen. Flaches Liefer-ZIP bytegenau gegen beide Ersatzdateien geprüft.

### Lieferung und nächster Schritt

**1. STATUS.md → Hauptordner**, **2. index.html zuletzt → www**. Keine Java-/Workflowdatei ersetzen. Benutzer lädt selbst hoch; danach main erneut prüfen und genaue vollständige erfolgreiche APK-Buildnummer nennen. Zwischenbuilds nicht installieren; APK immer als Update und niemals vorher deinstallieren.

Nach geprüfter APK dieselben zwei bisherigen Fotos verwenden: erstes berechnen und als Referenz merken, schließen, zweites berechnen. Unter **Formvergleich im Shooting → Neutrale Ansicht** zuerst Vorne, dann Schräg vorne/Seite ansehen. Screenshot der Farbansicht samt Legende genügt. Ziel: räumliche Verteilung der Modellunterschiede prüfen; noch keine behaupteten Brust-/Taillen-/Hüftmaße. Keine weiteren Fotos oder manuelle Feldbewertungen notwendig. Dauerhafte Freigabe zum selbstständigen Weiterarbeiten gilt.

## Historischer Stand: Build 589 bestätigt; neutraler Zweifoto-Formvergleich vorbereitet

Vor Änderung AGENTS und gesamte STATUS gelesen; main frisch geklont und vor Lieferung erneut abgeglichen: `19b5bb5e32e7f6bb63e65d344deb230da3567a86`. Seit bisheriger Referenz 53b5288 ausschließlich die vier gelieferten Posentest-Dateien geändert; Diff geprüft. Build **589**, Lauf **40082012095**, wurde im vorherigen Arbeitsgang einschließlich Assets/APK/Signierung geprüft. Benutzer hat den begrenzten Posentest auf S25 erfolgreich ausgeführt. Keine neue Buildnummer vor dem Upload erfinden.

### Bestätigte Gerätetests

- `27006_full.jpg`, 26/26, gesenkte/überkreuzte Arme: 4,1 Sekunden; 70/70 Punkte, Median 4,3 Arbeitsbildpixel / 0,28 % Diagonale, Maximum 15,6; Posentest angewendet, max. Winkeländerung 6,7°, Kontroll-RMS 40,2 → 6,8 Pixel.
- `26994_full-0.jpg`, 14/26, angehobene Arme: 5,5 Sekunden; 70/70 Punkte, Median 5,3 Pixel / 0,35 %, Maximum 21,5; angewendet, max. Winkeländerung 8,6°, Kontroll-RMS 24,5 → 9,3 Pixel. Dieser Lauf berührt die bestehende Winkelgrenze; keine pauschale Erweiterung der Grenze vorgenommen.
- Form-/Größenparameter blieben beim Posentest fest. Kleinere modellinterne Punktabstände belegen weder korrekte Anatomie noch Maße. Restabweichungen der Kontur sichtbar. Keine weiteren Wiederholungstests dieser zwei bisherigen Posen nötig.
- Vorbereitender Stabilitätsversuch im vorigen Arbeitsgang auf sieben leicht geänderten Varianten desselben öffentlichen OpenCV-Testbildes: normalisierte Gesamtnetz-Proportionen höchstens rund 0,3 % verändert. Keine Benutzerfotos. Das zeigt nur geringe Empfindlichkeit gegenüber den geprüften Änderungen, keine richtige Körperform; ein ähnlicher Modellmittelwert könnte ebenfalls stabil sein. Der Versuch wurde in diesem Arbeitsgang nicht erneut ausgeführt.

### Neu vorbereitet: Formvergleich im selben Shooting

Drei vollständige Ersatzdateien: `www/index.html`, `native/Body3DPlugin.java`, `STATUS.md`. Noch nicht hochgeladen, als neue APK gebaut oder auf S25 geprüft.

- Bestehender Einfoto-Test, Rahmenbedienung, Punktvergleich und optionaler Posentest bleiben bestehen. Neuer aufklappbarer Bereich **Formvergleich im Shooting (Test)**. Nach erster Berechnung **Als Referenz merken**, Fototest schließen, anderes Foto desselben Shootings öffnen und berechnen. Danach Vergleich automatisch im neuen Bereich; kein weiterer Satz Bewertungsfelder.
- Nur eindeutige tatsächliche Archivbeziehungen Foto → Shooting bzw. Foto → Galerie → Shooting und genau ein Model im Shooting. Widersprüchliche/fehlende Zuordnung und Mehrmodel-Shootings deaktivieren den Vergleich, Einfoto-Test bleibt nutzbar. Keine Gruppierung nach Dateiname, Galerieähnlichkeit oder vermuteter Chronologie. Medien-ID am tatsächlich geöffneten Lightbox-Bild hinterlegt; noch nicht vollständig geladenes Bild startet keinen 3D-Test.
- Native Fotoanalyse erhält optional `compareForm`. Nur dafür ein zusätzlicher Lauf des vorhandenen vollständigen Decoders innerhalb derselben Sitzung. 45 Formkoeffizienten sowie Größen-/Skalierungskanäle 130..203 bleiben erhalten; Kanäle 0..129 werden in einer Kopie genullt. Dadurch feste neutrale Decoderpose inklusive Root, keine Übernahme der Fotohaltung oder der Posentest-Winkel in den Formvergleich. Ausdruck wie bisher null. Kein neuer Modell-Download/Export/Workflow erforderlich.
- Neutrales Gesamtnetz um mittlere Vertexposition zentrieren und durch seine eigene vertikale Spanne teilen, anschließend Vision-Achsenzeichen. Normierte Netzhöhe ist ausdrücklich KEINE gemessene Körpergröße. Rückgabe Float32 little endian mit Revision, Koordinatenkennung und geprüftem Netzflächen-Hash. Fotoüberlagerung selbst unverändert in ihrer bisherigen Pose/Kamera.
- Vergleich korrespondierender 18.439 Netzpunkte: `100 * sqrt(sum_xyz(delta²) / 18439)` in Prozent der normierten vertikalen Netzspanne. Kein Kamerafit, keine nachträgliche Rotation oder Formanpassung zur Verkleinerung dieses Wertes. Erfasst Proportionsunterschiede im Gesamtnetz einschließlich Kopf/Gliedmaßen; kein spezieller Brust-/Taillen-/Hüftfehler, keine Unsicherheits- oder Genauigkeitsprozentzahl und keine Zentimeter/Cupwerte. Kein Schwellwert für richtig/falsch oder gleicher Körperstand.
- Bewusst gemerkte Referenz hält nur eine kopierte normalisierte Punktmenge plus IDs/Namen im Arbeitsspeicher; kein Foto, Tensor oder Profilwert. Referenz überlebt Schließen des Fototests, wird bei Vergleich leeren, anderem/unklarem Shooting, anderer Modelzuordnung/Archivinstanz oder Neustart verworfen. Dieselbe Medienidentität bzw. identischer vorhandener Fingerprint gilt nicht als zweites unabhängiges Foto. Erneutes Merken ersetzt die Referenz bewusst. Bei laufender Berechnung/Bearbeitung gesperrt; ungültige neue Ergebnisse werden nicht gemerkt.
- Kleine Unterschiede können auch von einem ähnlichen Modellstandardkörper stammen; die UI weist darauf hin. Kein gemeinsames Netz, keine Mehrbildoptimierung, keine Maßgenauigkeit behauptet. Körperform trotz fester neutraler Pose weiterhin fotoabhängige Schätzung. Tahlia 1/2/6 frühere Ausgangsgruppe, übrige nur vorläufig später; keine automatische Gruppenanlage oder Mittelwerte.
- Keine Archiv-/Profil-/IndexedDB-Schreibzugriffe, Medienuploads, Schemaänderung oder Migration. Vorhandene Modelle, Telemetriesperren, Lizenzen, Signierung, Preflight und APK-Workflow unverändert.

### Tatsächlich geprüfte Änderung und Grenzen

- Vollständige neue native Klasse mit echten ORT-1.31-Java-Klassen, Android-API-Jar und Capacitor-Stubs kompiliert. Neue Produkt-Hilfsmethoden auf JVM geprüft: Posekanäle korrekt genullt, Größenparameter und Eingaben unverändert; Normalisierung unabhängig von einheitlicher positiver Skalierung und Translation, vertikale Spanne eins; falsche Punktzahl, degeneriertes Netz, NaN und fehlender Punkt abgelehnt.
- Alle vier Inline-Skripte syntaktisch geprüft. Tatsächliche neue JS-Logik gegen unabhängiges bekanntes RMS-Beispiel getestet; direkte/indirekte Shootingbeziehungen, widersprüchliche Zuordnung, mehrere Models, fehlende ID, doppelte Fingerprintidentität, Topologie-/Revisions-/Datenformatfehler, Referenzkopie, Shooting-/Archivwechsel und Leeren geprüft.
- Tatsächliches Panel-Script mit simuliertem DOM/Canvas ausgeführt: Merken, zweites Foto vergleichen, Busy-/Bearbeitungssperren, Ergebnislöschen mit gesperrtem Rahmen, native compareForm-Flag, fehlender Kontext ohne Vergleich, alte APK abweisen und Knöpfe nach Fehler wieder freigeben. Logiktests, kein echter Browser-/WebGL-/Touchtest.
- Kein erneuter Lauf der echten Modelle mit dieser neuen zusätzlichen Decoderverkettung, kein Gradle-/APK-Build und kein S25-Test der Erweiterung in diesem Arbeitsgang. Bestehender Decoder/Exporter und numerische Referenztoleranzen unverändert. Neuer APK-Build muss seine bisherigen vollständigen Pflichtprüfungen bestehen. Mehrbedarf an Laufzeit/Speicher auf S25 noch nicht gemessen.
- Flaches ZIP bytegenau gegen die vollständigen Ersatzdateien geprüft; keine Modelle oder Originalmedien enthalten. Dateien aus externem Git-Projekt, keine zusätzliche Ablage im persönlichen Dateibestand.

### Lieferung und nächster Schritt

ZIP entpacken und Einzeldateien ersetzen: **1. index.html → www**, **2. STATUS.md → Hauptordner**, **3. Body3DPlugin.java zuletzt → native**. Keinen Workflow ersetzen. Benutzer lädt selbst hoch. Danach main/Dateien prüfen und genaue Nummer des letzten vollständigen erfolgreichen APK-Builds nennen; Zwischenbuilds nicht installieren. APK immer als Update, niemals deinstallieren.

Gerätetest erst nach geprüfter APK: eines der bisherigen zwei Ganzkörperfotos öffnen → 3D-Test → Rahmen prüfen → berechnen → **Als Referenz merken**. Fototest schließen, anderes Foto desselben Shootings öffnen → 3D-Test → Rahmen prüfen → berechnen. **Formvergleich im Shooting (Test)** soll beide Dateinamen und einen Netzunterschied anzeigen. Posentest dafür nicht erforderlich, Canonicalisierung entfernt die Fotowinkel ohnehin. Screenshot dieses Vergleichs genügt. Ziel ist die Konsistenz zweier fotoabhängiger Formschätzungen; noch keine richtigen Körpermaße. Keine vollständige Galerie bewerten lassen. Bestehende Freigabe zum selbstständigen Weiterarbeiten gilt.

## Historischer Stand: Build 585; begrenzter Posentest vorbereitet

Berücksichtigtes main `53b52887c4deee453aee3597caf9854e357d5e50`. Vor Bearbeitung erneut abgerufen und Änderungen seit Ref 53b5288 geprüft: keine. Seit der älteren STATUS-Referenz 2f8d302 wurden genau die vier Decoderpunkt-Dateien hochgeladen und bytegenau geprüft. **Build 585**, Lauf **40075133100**, erfolgreich einschließlich 3D-Asset-Prüfung, APK-Prüfung und dauerhaft signiertem APK-Artifact. Benutzer hat ihn auf dem S25 getestet.

### Gerätetests und Einordnung

Foto mit angehobenen Armen: Kameraanpassung an Decoderpunkte läuft, Pose/Netz besonders an Kopf/Schultern/Armen weiter unzureichend. Zweites Foto aus derselben Umgebung mit gesenkten, vor dem Körper überkreuzten Händen zeigt ebenfalls Abweichungen. Das zweite Foto ist keine völlig neutrale, unverdeckte Haltung. Keine Körpermaßgenauigkeit oder anatomische Richtigkeit bestätigt, kein Fehler allein durch kleine Punktabstände als behoben erklären.

Untersuchter gepinnter InstantHMR-Code enthält einen neueren MHR-only-Trainingspfad ohne unabhängigen 3D-Kopf. In der untersuchten öffentlichen Hugging-Face-Veröffentlichung wurden nur die bisherigen ONNX-/PTH-Gewichte gefunden, keine getrennt angebotenen MHR-only-Gewichte. Kein stiller Modellwechsel oder Nachtraining. Quelle für Rotations-/Größenkanäle: instanthmr_distill_train/mhr_cont.py, Commit e125a1e8427739c40439f8d2eb66a924c742a178.

### Neu vorbereitet: optionaler begrenzter Posentest

Vier vollständige Ersatzdateien auf aktuellem main: `.github/workflows/body-3d-preflight.yml`, `www/index.html`, `STATUS.md`, `native/Body3DPlugin.java`. Noch nicht hochgeladen, als Android-APK gebaut oder auf S25 getestet.

- Standard bleibt bisheriger Fototest. Neue Checkbox **Begrenzter Posentest**, standardmäßig AUS, in der vorhandenen Leiste über dem Foto. Umschalten verwirft nur das flüchtige Ergebnis und verlangt Neuberechnung; Rahmen bleibt gesperrt und unverändert. Keine zusätzlichen Bewertungsfelder.
- Bei Aktivierung führt die bestehende native Fotoanalyse nach dem Bildmodell einen optionalen Hintergrund-Fit aus. Optimiert Kameratranslation und Rotationsparameter **3..69**, begrenzte Änderungen **±0,15 rad / ±8,59°** relativ zur Vorhersage, L2-Rückbindung mit Sigma 0,05 rad. 45 Formkoeffizienten, Root-Translation 0..2, Kanäle 70..129, flexible Größenkanäle 130..135 und 68 Skalierungsparameter 136..203 bleiben fest. Diese technischen Grenzen sind KEINE validierten anatomischen Gelenkgrenzen.
- 49 festgelegte 2D-Modellpunkte dienen der Anpassung, 21 andere Punkte desselben Bildmodells dem Kontrollvergleich. Ausgangspunkt des Vergleichs ist ein Kamerafit bei unveränderter Pose. Übernahme nur bei mindestens 2 % UND mehr als 0,05 Pixel RMS-Verbesserung sowohl an Anpassungs- als auch Kontrollpunkten. Sonst ursprüngliche Pose UND ursprüngliche Kamera unverändert zurückgeben. Ein besserer interner Kontrollwert belegt keine echte Anatomie, da die Zielpunkte selbst Modellschätzungen sind und aus demselben Foto stammen.
- Gedämpftes Least-Squares-Verfahren mit analytischer Kamera- und numerischer Winkelableitung, maximal zwölf Iterationen je Teilfit, Zeitbudget 25 Sekunden zwischen Iterationen; laufende Inferenz kann darüber hinausreichen. Abbruch zwischen Modellaufrufen über vorhandene Cancel-Logik. Keine Geschwindigkeitszusage für S25.
- Neues kleines **mhr_pose.onnx** aus dem bestehenden Decoder herausgeschnitten: nur dessen Skelett-/Punktzweig, keine neu gelernten Gewichte. Lokal **3.212.418 Bytes**, nur Eingang pose, Ausgang decoder_joints. Prüft dieselben Punkte wie der volle Decoder. Nach akzeptiertem Fit wird das volle Netz mit den korrigierten Rotationen und unveränderten Form-/Größenparametern einmal neu dekodiert, inklusive bestehender Posekorrekturen.
- Native Berichtsdaten: angewendet/verworfen, RMS vor/nach an Anpassungs- und Kontrollpunkten, größte Winkeländerung, Modellaufrufzahl, Zeitlimit. Bei ungültiger Ausgangstiefe ursprüngliche Werte behalten. Punkte/Netz verwenden weiter denselben Decoderbezug.
- Bei Übernahme zeigt die Kameraauswahl **Kamera des Posentests**. Zusätzlicher JS-Kamerafit ist dafür deaktiviert, damit der anschließende Fit auf allen 70 Punkten den internen Kontrollvergleich nicht überlagert. Native Pose-/Kamerawerte werden gemeinsam angezeigt. Bei verworfenem oder ausgeschaltetem Posentest bleibt bisheriger Kameravergleich möglich.
- Die Hinweise unterscheiden jetzt ausdrücklich Kameraänderung allein von angewendetem Posentest. Körperformparameter bleiben fest; durch Posekorrekturen kann sich die sichtbare Netzoberfläche trotzdem verändern. Keine Zentimeter-/Cupwerte und keine Aussage zu bestätigter Formgenauigkeit.
- Kleiner ergänzender Bedienungsfix: clearResult setzte trotz editing=false den Auswahlcanvas zuletzt auf pointer-events:auto. Jetzt bleibt er nach Löschen/Fehler/Optionswechsel auf none; damit blockiert eine gesperrte Auswahl nach diesen Pfaden auch nicht versehentlich das Scrollen. Pointer-Guards/Rahmenübernahme bleiben erhalten.
- Keine Archiv-/Profil-/IndexedDB-Schreibzugriffe, Migration oder Medienuploads. Alle neuen Ergebnisse nur im Arbeitsspeicher. Aktiver APK-Workflow und MainActivity unverändert, vorhandene Telemetriesperren und Lizenzen erhalten.

### Prüfungen dieses Arbeitsgangs

- Python-Prototyp auf öffentlichem OpenCV-Beispielfoto, NICHT auf Benutzerfoto: nur Kamera → begrenzte Gelenk-/Kameraanpassung; Median der 21 nicht angepassten Punkte **5,3205 → 2,4036 px**, RMS **11,6362 → 5,7607 px**, maximale Winkeländerung **4,9232°**, Form-/Größenparameter unverändert. Kein anatomischer Genauigkeitsnachweis.
- Tatsächlicher Java-Fit mit echter **Linux-Java-ONNX-Runtime 1.31.0** und aus dem Produkt-Exporthelfer erzeugtem Skelettmodell ausgeführt: angewendet, Kontroll-RMS **11,6362 → 5,7614 px**, Anpassungs-RMS **7,0045 → 2,86235 px**, max. **4,92086°**, 274 Modellaufrufe, Zeitlimit nicht erreicht.
- Java-Integration prüft feste Parameter und unveränderte Eingabearrays, keinen Eingriff bei exakt passenden Zielpunkten, unveränderte Rückgabe bei absichtlich verschlechterten Kontrollpunkten trotz gleichem Anpassungsdatensatz, ungültige Tiefe und tatsächlichen Abbruch per Callback. Alle bestanden.
- Produkt-Exporthelfer lokal ausgeführt; zwölf unterschiedliche Eingaben durch vollen Decoder und abgeschnittenen Posezweig geprüft: maximaler Punktunterschied **0,0 m**. Neuer Preflight Revision 9 führt zusätzlich diese zwölf Posezweig-Paritätsprüfungen aus und verpackt mhr_pose.onnx samt Manifest pose_refine_revision=1. Bestehende Netz-/Punktprüfungen gegen den offiziellen TorchScript-Decoder bleiben unverändert.
- Native Klasse auch gegen Android-ORT-1.31-Klassen mit Android-/Capacitor-Stubs kompiliert. Bestehender Diagnosevergleich mit Originaltoleranz, NaN-Abweisung und Fehlerzählung erneut bestanden.
- Alle vier Inline-Skripte syntaktisch geprüft; tatsächliches Panel-Script mit simuliertem DOM/Canvas getestet: Checkbox default aus, refinePose-Flag, Bericht/Kameraoptionen nach angewendetem Fit, Ergebnislöschen, Bearbeitungssperre, ältere APK erkannt, Schließen. Workflow-YAML geparst, eingebettetes Python kompiliert, ZIP vollständig gegengeprüft.
- Noch KEIN vollständiger neuer Download-/TorchScript-/Exportlauf lokal, kein Gradle-/Android-APK-Build und kein echter Browser-/S25-Touch-/Rendertest dieser Erweiterung. Die echte Java-Laufzeitprüfung ist ein Host-Test, keine S25-Leistungsmessung. Neue CI muss den vollständigen Preflight bestehen. Kein bereits gelöster Pose-/Körpermaßfehler behaupten.

### Konkreter nächster Schritt

ZIP ist flach. **1. body-3d-preflight.yml → .github/workflows**, **2. index.html → www**, **3. STATUS.md → Hauptordner**, **4. Body3DPlugin.java zuletzt → native**. Nach Upload main/Dateien vergleichen und konkrete Nummer des letzten vollständigen erfolgreichen APK-Builds nennen. Zwischenbuilds nicht installieren. APK immer als Update, niemals vorher deinstallieren.

Gerätetest: möglichst dasselbe zweite Foto mit gesenkten Armen, vollständigen Personenrahmen prüfen/übernehmen. **Begrenzter Posentest aktivieren**, einmal berechnen und App geöffnet lassen. Anschließend NICHT noch eine Kameraoption ändern: bei Übernahme ist „Kamera des Posentests“ ausgewählt. Screenshot mit Posentest-Bericht und Foto genügt, auch wenn Bericht „verworfen“ meldet. Ohne Checkbox bleibt alte Funktion. Weiterhin keine Maße, automatischen Profiländerungen oder neue Feldbewertungen. Bestehende dauerhafte Freigabe zum Weiterarbeiten beachten.

## Historischer Stand: Build 581 / Vorbereitung Decoderpunkte

Berücksichtigtes main `2f8d302725e98f4507dfad276d4f6dcef0f9ca61`. Vor Änderung erneut abgerufen; seit Referenz 8d077c7 wurden nur die gelieferten STATUS-/Index-Dateien zur Rahmensperre hochgeladen. Beide nach Upload bytegenau geprüft. **Build 581**, Lauf **40072463743**, erfolgreich und APK-Artifact vorhanden. Benutzer hat ihn installiert und Original/Angepasst aus derselben Fotoanalyse gezeigt.

### Gerätetest und bisherige Einordnung

Screenshot zeigt „Rahmen gesperrt“ und nach bewusstem Ganzkörperrahmen wieder Punkte/Netz bei der Person statt oben links. Ein gesonderter ausdrücklicher Nachweis aller Touch-/Scrollfälle liegt nicht vor. Im angepassten Kameramodus liegen orange/grüne Punkte näher beieinander; Netz an Kopf/Armen bleibt unzureichend. Der sichtbare kleinere Punktabstand bestätigt weder korrekte Körperform noch Maßgenauigkeit.

### Nachgewiesener Unterschied und Quellen

Im gepinnten InstantHMR-Referenzcode e125a1e8427739c40439f8d2eb66a924c742a178 (Naturalpad-studio/InstantHMR, instanthmr/mhr_renderer.py) werden 70 Punkte aus 127 MHR-Skelettgelenken über instanthmr_distill_train/assets/mhr_j127_to_kp70.npy regrediert. Die bisher für Kameraanpassung genutzte separate Bildmodell-Ausgabe joints_3d muss damit nicht exakt übereinstimmen. Koordinaten werden wie im Referenzcode von MHR cm/Y-oben/Z-hinten in Vision-Meter/Y-unten/Z-vorne umgerechnet; Punkte sind keine garantierten Oberflächenpunkte oder Maßendpunkte.

Öffentliches OpenCV-Testfoto intern mit echtem FP32-Bildmodell und bisherigem Decoder geprüft: Differenz separater 3D-Ausgabe zu Decoderpunkten Median 0,0328648 m, Mittel 0,0360291 m, Maximum 0,1348886 m. Dies sind Modellkonsistenzwerte am öffentlichen Beispielfoto, keine Körpermaßfehler und keine Messung des Benutzerfotos. Der frühere Kameraerfolg am separaten 3D-Kopf beweist somit keine entsprechende Verbesserung des Netzes. Die Ursache aller verbleibenden Fotoabweichungen ist weiterhin nicht vollständig isoliert.

### Neu vorbereitet: Kameravergleich mit Decoderpunkten

Vier vollständige Ersatzdateien auf aktuellem main, noch nicht hochgeladen/gebaut/auf S25 getestet:

- `.github/workflows/body-3d-preflight.yml`: Preflight-Revision 8. Gepinnte Punktezuordnung (35.688 Bytes, SHA-256 d0a64adcec183a892167ea1df1657a8c819fcddbc721f6b8a46f6336ea90292a) und zugehörige Apache-2.0-Quelllizenz (11.905 Bytes, SHA-256 ac522c297992539ad2ef77b6780c1d5456e4194ff9109767cf54032aa6fe2f8a) werden begrenzt heruntergeladen und hashgeprüft. Lizenz wird in Android- und öffentliche Lizenzassets übernommen, Quelle im NOTICE genannt.
- Bestehendes kompaktes MHR-ONNX erhält nur einen zusätzlichen Ausgabezweig: globaler Float-Skelettzustand strukturell eindeutig erkannt → Translationen slicen → Vision-Transformation → gepinnte 70×127-Matrix. Ausgabe **decoder_joints [1,70,3]**. Bestehende Knoten, Initializer und vertices-Ausgabe bleiben unverändert; das wird beim Ergänzen geprüft. Neue Größe im lokalen Test **59.623.748 Bytes**, rund 36 KB Zusatzdaten.
- Die vorhandene CI vergleicht weiterhin 12 Netze mit dem offiziellen TorchScript-Decoder unter unverändertem atol=0,001/rtol=0,0001. Zusätzlich werden 12 Punktmengen mit unabhängig aus dessen Skelettzustand berechneten Punkten verglichen (Vision-Meter, atol=0,00001/rtol=0,0001). Manifest erhält decoder_points_revision=1 und Zuordnungshash. photo_revision=1 und diagnostic_revision=3 bleiben bestehen.
- `native/Body3DPlugin.java`: Fototest verlangt neue Manifestkennzeichnung und holt Netz UND Punkte aus derselben Decoder-Inferenz. Kein weiterer Modelllauf. joints3d im Fotoprotokoll enthält jetzt die validierten Decoderpunkte; pointSource=decoder_skeleton. Der separate 3D-Ausgabekopf des Bildmodells wird dafür nicht mehr ausgelesen. Bestehender synthetischer Netztest nutzt unveränderte Schnittstelle/Fehlergrenzen.
- `www/index.html`: prüft den neuen Punktbezug und zeigt Orange als projizierte Decoderpunkte an. Bestehender Kamerafit arbeitet damit auf diesen Punkten, Netz und Fit beruhen auf derselben Decoderpose. Kamera Original bleibt Standard, Angepasst (Test) bleibt freiwillig umschaltbar ohne erneute Analyse. Form, Pose und Brennweite werden durch den Fit nicht geändert.
- Rahmensperre und Bedienung „Rahmen ändern → Rahmen übernehmen → berechnen“ unverändert erhalten. Keine neuen Bewertungsfelder, Profil-/Archiv-/IndexedDB-Schreibvorgänge, Migrationen, Zentimeter-/Cupwerte oder Medienuploads. Aktiver APK-Workflow und MainActivity bleiben unverändert.

### Tatsächlich durchgeführte Prüfungen und Grenzen

- Neue ONNX-Ausgabe lokal aus vorhandenem bereits geprüftem Decoder ergänzt und gegen eine separate Zwischenausgabe des alten Decoders plus unabhängige NumPy-Punkteregression geprüft: 12 unterschiedliche Eingaben, korrekte 1×70×3-Ausgaben, maximaler Punktfehler **0,000000715256 m**. Alle 12 vertices-Arrays **bitgenau identisch**, maximaler Netzunterschied 0. Kein getauschter/prunierter Mesh-Decoder.
- Produkt-JS mit echtem öffentlichen Decoderpunktresultat ausgeführt: Median 7,83747 → 4,58813 Pixel durch Kameratranslation, ursprüngliche Eingaben unverändert. Dieser Wert darf nicht direkt als besser/schlechter als der frühere separate Kopf (6,24 → 1,73 px) bewertet werden: andere 3D-Punktgrundlage. Ziel ist Netzbezug, kein möglichst kleiner Fehler einer unabhängigen Punktausgabe.
- Native Klasse mit realen ORT-1.31-Klassen, Android-API-Jar und Capacitor-Stubs kompiliert. Bestehender Diagnosevergleich inklusive Originaltoleranz, vollständiger Fehlerzählung und NaN-Ablehnung bestanden.
- Alle vier Inline-Skripte syntaktisch geprüft; neuer Punktquellencheck, echte Kamerafit-Ausgabe, unveränderte Daten und bestehende Rahmensperre geprüft. Workflow-YAML geparst, eingebettetes Python kompiliert. Beide neuen gepinnten Downloads als gültiger Cache getestet und korrupte Zuordnung verworfen.
- Vollständiger aktualisierter Download/TorchScript/Export-Preflight wurde in diesem Arbeitsgang lokal NICHT erneut ausgeführt. Die neue 12-Fälle-TorchScript-Punktprüfung ist vorbereitet und muss beim APK-CI-Lauf bestehen. Keine neue APK lokal gebaut, kein Android- oder echter Browser-Rendertest dieser Änderung. Gerätetest bleibt erforderlich. Keine behauptete anatomische Korrektur oder Maßgenauigkeit.

### Lieferung und konkreter nächster Schritt

ZIP ist flach. Genau diese Reihenfolge: **1. body-3d-preflight.yml → .github/workflows**, **2. index.html → www**, **3. STATUS.md → Hauptordner**, **4. Body3DPlugin.java zuletzt → native**. Zwischendurch entstehende Builds können unvollständige Datei-Kombinationen enthalten; erst nach Upload den finalen main und vollständigen letzten erfolgreichen APK-Build prüfen und konkrete Nummer nennen. Keine eigene Buildnummer raten. APK immer als Update installieren, niemals vorher deinstallieren.

Gerätetest: dasselbe Foto, vollständiger korrekter Personenrahmen, Rahmen übernehmen, einmal berechnen. Dann Original und Angepasst (Test) ohne erneute Berechnung vergleichen. Orange zeigt jetzt Decoderpunkte, Violett Netz. Screenshot mit Punktbericht und Foto; keine neue manuelle Bewertung. Auch bei besserer Überlagerung noch keine Körpermaße ausgeben. Nicht allein anhand eines Punkt-Medians zu Mehrbildmessungen übergehen. Dauerhafte Benutzerfreigabe zum selbstständigen Weiterarbeiten gilt; nur bei tatsächlichem Upload-/Gerätetestbedarf unterbrechen.

## Historischer Stand: Build 579 / Vorbereitung Rahmensperre

Am 24.10.2026 aktuellen main erneut gelesen: `8d077c748a2cc3268a1fd4d52c878ec7d1958e18`, unverändert seit der ursprünglichen Rahmensperren-Lieferung. Dateien waren für den Benutzer nicht mehr herunterladbar; deshalb vollständige Ersatzdateien erneut aus aktuellem main mit derselben Rahmensperren-Änderung hergestellt. Kein GitHub-Schreibzugriff und keine neuen Modell-/Native-/Workflowänderungen.

### Bestätigte Diagnose

Build 579 (Run 40019171244) enthält den Kameravergleich und ist erfolgreich gebaut. Benutzer hat Original und Angepasst (Test) getestet: grüne wie orange Punkte lagen oben links, Netz war nicht sichtbar. Weiterer Screenshot nach „Rahmen ändern“ zeigte einen sehr schmalen Rahmen oben links im Hintergrund, nicht um die Person. Benutzer bestätigt, dass der Rahmen auch ohne aktiviertes „Rahmen ändern“ verschoben werden kann. Code hatte keinen ausdrücklichen Bearbeitungszustand: Pointerereignisse außerhalb busy/result wurden akzeptiert; die Bildfläche blockierte Scrollen mit touch-action:none. Dieser Bedienungsfehler erklärt die falsche Ausschnittwahl in diesem Durchlauf. Nicht behaupten, damit seien die früheren Pose-/Passformabweichungen gelöst.

### Rahmensperre vorbereitet, Gerätetest offen

- Anfangszustand editing=false. Auswahlcanvas pointer-events:none und zusätzliche JS-Sperre; Bildfläche touch-action:pan-y. Normales Scrollen zeichnet keinen neuen Rahmen.
- „Rahmen ändern“ aktiviert editing=true, verwirft das bisherige Ergebnis und wechselt zu „Rahmen übernehmen“. Bearbeitungszustand sichtbar und aria-pressed gesetzt. Berechnung während Bearbeitung gesperrt.
- „Rahmen übernehmen“ validiert den bestehenden Crop-Vertrag, sperrt anschließend die Auswahl und gibt Berechnen frei. Keine automatische native Analyse beim Übernehmen. Ungültiger Rahmen bleibt zur Korrektur offen.
- Nur Primärzeiger und passende Pointer-ID; Abbruch/verlorene Pointer-Capture stellen den alten Rahmen wieder her. Bearbeitungsende räumt Drag-Zustand auf.
- Berechnungs-/Rahmenbuttons in einer haftenden Leiste oberhalb des Fotos; sichtbarer Hinweis, ob Scrollen oder Zeichnen aktiv ist. Verzögerter automatischer Rahmenvorschlag überschreibt keine manuelle Bearbeitung.
- Keine Änderungen an Kamerafit, Bildmodell, Decoder, Profilen, Archivschema oder Datenbank. Keine neuen Maße, Migrationen oder Medienuploads.

### Prüfungen und Grenzen

Ursprüngliche Lieferung: Inline-Syntax und tatsächliche Panel-Interaktionslogik mit simuliertem DOM/Canvas bestanden (gesperrtes Öffnen, ignorierte Wischgesten, Bearbeiten/Übernehmen, erneute Sperre, Abbruch, ungültiger Rahmen, Schließen). Bei erneuter Bereitstellung alle vier Inline-Skripte syntaktisch und Sperren-/Bearbeiten-/Übernehmen-/Drag-Abbruch-Zustände erneut geprüft. ZIP-Inhalt gegen vollständige Ersatzdateien verifiziert. Noch kein Gradle-/APK-Build oder echter Touch-/Rendertest der Rahmensperre auf S25. Native/Modelle unverändert; kein erneuter Exportlauf nötig.

### Nächster Schritt

ZIP entpacken: zuerst STATUS.md im Hauptordner ersetzen, zuletzt index.html unter www. Danach main prüfen und konkrete Nummer des letzten vollständigen erfolgreichen APK-Builds nennen. APK als Update installieren, niemals vorher deinstallieren.

Gerätetest: dasselbe Foto öffnen → 3D-Test. Erst über das Foto scrollen: Rahmen muss unverändert bleiben. „Rahmen ändern“ wählen, eine vollständige Person inklusive Kopf/Arme/Füße einrahmen, „Rahmen übernehmen“, einmal berechnen. Erst Originalansicht prüfen; anschließend ohne Neuberechnung auf Angepasst (Test) umschalten. Screenshot mit Punktbericht und Foto genügt. Noch keine verlässlichen Körpermaße. Dauerhafte Freigabe zum selbstständigen Weiterarbeiten gilt; keine leeren Statusantworten oder wiederholte „weiter“-Aufforderungen verlangen.

## Historischer Stand: Build 577 / Kameravergleich-Vorbereitung

Berücksichtigtes main `52df36825e8069d8236475dd3ef1e2c090ea0d47`. Nach Upload alle drei Punktdiagnose-Dateien bytegenau mit Lieferung verglichen. Build **577**, Lauf **40012134421**, erfolgreich und APK-Artifact vorhanden. Main seitdem vor neuer Bearbeitung erneut geprüft, keine weiteren Änderungen.

Benutzer-Gerätetest erfolgreich: Screenshot des gleichen Fotos zeigt **18.439 Netzpunkte, 1,7 Sekunden**, **70/70 Punktpaare**, Median **36,4 Arbeitsbildpixel / 2,37 % der Bilddiagonale**, Maximum **56,9 Bildpixel**. Orange projizierte 3D-Punkte am Oberkörper gegenüber grünen 2D-Punkten nach oben versetzt, Beine/Füße näher beieinander. Das belegt unterschiedliche Modellausgaben; es beweist allein weder einen Decoderfehler noch eine falsche Brennweite. Keine Körpermaßgenauigkeit bestätigt. Keine erneute manuelle Feldbewertung anfordern.

### Benutzerwunsch zum Arbeitsablauf

Benutzer hat ausdrücklich dauerhaft freigegeben, ohne wiederholtes „weiter“ bis zum nächsten konkreten Ergebnis weiterzuarbeiten. Bei vorhandener Autorisierung keine erneute Freigabe für routinemäßige Arbeit einholen und keine Abfolge leerer Statusantworten. Benutzer nur für tatsächlichen Upload/Gerätetest oder notwendige fehlende Information einbeziehen. Nicht behaupten, zwischen abgeschlossenen Antworten im Hintergrund weiterzuarbeiten. Manuelle Datei-Uploads bleiben der vereinbarte Repository-Workflow.

### Neu vorbereitet: umschaltbarer Kameravergleich

Zwei vollständige Ersatzdateien: `www/index.html` und `STATUS.md`, noch nicht hochgeladen oder als APK gebaut/getestet. Keine native Änderung und keine neuen Modelle/Workflows erforderlich; native Punktdiagnose aus Build 577 bleibt Voraussetzung.

- Nach genau einer Fotoanalyse berechnet JS eine alternative **Kameratranslation tx/ty/tz** mit unveränderter Brennweite = Bilddiagonale, unverändertem Hauptpunkt und identischen 3D-Punkten. Levenberg-Marquardt mit analytischer Jacobi-Matrix, gedämpftem 3×3-System, maximal 100 Iterationen; ausschließlich endliche Verbesserungen und vor der Kamera liegende Punkte akzeptieren.
- Optimiert wird die Summe quadrierter Bildabstände aller 70 3D-Modellpunkte zu den 70 2D-Modellpunkten. Keine anatomischen Referenzmessungen, keine tatsächliche Kamerakalibrierung. Ungültige Ausgangspunkte werden von der bestehenden Diagnose abgelehnt, unvollständig sichtbare/fehlende Verbesserung liefert keine Vergleichskamera. Nicht als Beleg physikalisch richtiger Kamera oder Körpermaße interpretieren.
- Neuer Schalter direkt oberhalb des Fotos: **Kamera: Original / Angepasst (Test)**. Original bleibt Standard; alternative Option nur bei numerischer Verbesserung verfügbar. Umschalten ohne erneuten nativen Modelldurchlauf. Punktbericht zeigt gewählte Ansicht und beide Medianwerte, auch wenn Optimierungsziel der quadratische Abstand ist. Ein gesunkener quadratischer Fehler garantiert keinen gesunkenen Median oder bessere Anatomie.
- Orange 3D-Punkte und violettes Netz verwenden in der Fotoansicht gemeinsam die gewählte Kameratranslation. Grüne 2D-Punkte bleiben unverändert. WebGL aktualisiert Kamerauniform pro draw; keine Neuinitialisierung/Bufferverschiebung erforderlich. Separate Drehansicht, Originalmodell, Pose, Netzpunkte und Körperform bleiben unverändert. Auch die Brennweite wird nicht optimiert: am öffentlichen Testbild ergab das kaum Zusatznutzen und schlechteren gehaltenen Median.
- **Rahmen ändern / neu berechnen** setzt Vergleich auf Original zurück; alte Kamerawerte und Berichte werden verworfen. Beim Schließen alles flüchtig wie zuvor. Kein Archiv-/Profil-/IndexedDB-Schreiben, keine neuen Körpermaße, keine Migration und kein Medienupload.

### Durchgeführte Prüfung

- Python-Vorversuch mit öffentlichem OpenCV-Testfoto und echten Modellausgaben, nicht mit Benutzerfoto: Median vor Anpassung **6,2411 px**, nur Kameratranslation **1,7342 px**; RMS 6,6153 → 3,0268 px; Maximum weiterhin 10,1697 px. Fit auf 49 Punkten, getrennt geprüfte 21 Punkte: Median 4,1075 → 2,6702 px. Keine Aussage zur Überlagerungsqualität oder Maßgenauigkeit des Benutzerfotos.
- Numerischer Test mit bekannter Kamera und 70 räumlich verteilten synthetischen Punkten: Zielkamera aus gestörter Startposition innerhalb 0,00001 wiedergefunden; Pose und Input unverändert.
- Produkt-JS gegen unabhängigen NumPy-Kamerafit am echten öffentlichen 70-Punkt-Resultat geprüft: Median 1,734187143 und Kamerawerte innerhalb 0,00001 identisch. Fälle ohne Fehler, ungültige Tiefe und fehlende Verbesserung geprüft.
- Alle vier Inline-Skripte syntaktisch geprüft. WebGL-Aufrufprüfung mit GL-Stub: angepasste Kamera wird bei draw übertragen, folgender Originalaufruf stellt ursprüngliche Werte wieder her, keine weiteren draw-Aufrufe nach dispose. Dies ist ein Logiktest, kein echter WebGL-/Browser-Rendertest.
- Modell-/Native-Code unverändert; kein erneuter teurer Exportlauf erforderlich. APK-/Gradle-Build und sichtbarer Android-Kamerawechsel noch offen. Kein bereits behobener Passformfehler behauptet.

### Konkreter nächster Schritt

ZIP entpacken, **zuerst STATUS.md im Hauptordner**, **zuletzt index.html unter www** ersetzen. Nach „Hochgeladen“ main und letzte vollständige erfolgreiche APK-Buildnummer prüfen und nennen. APK als Update installieren, niemals vorher deinstallieren.

Gerätetest: dasselbe Foto → 3D-Test → berechnen → oberhalb des Fotos Kamera von Original auf **Angepasst (Test)** stellen. Screenshot mit Punktbericht und Foto senden. Ziel: sehen, welche Verschiebung sich allein durch Kameraposition verändert und wo Pose/Modell weiter abweichen. Kein neuer Dateneingabedurchlauf. Nicht voreilig zu Mehrbildmessungen übergehen und keinen Einzelfoto-Fit als metrische Validierung behandeln.

## Historischer Stand: Build 574 / Vorbereitung Punktdiagnose 1

Berücksichtigtes main `6ff0ab20ac230e3460d9a5ac62d45b40634dedba`. Alle vier Einfoto-Ersatzdateien nach Upload bytegenau mit Lieferung verglichen. **Build Android Debug APK 574**, Lauf **40007986560**, erfolgreich, Artifact **Playboy-Archiv-Build-574** vorhanden. CI-Code entspricht vollständiger Lieferung. Neue Änderungen nach diesem main derzeit nicht vorhanden.

Benutzer hat die APK auf dem S25 getestet. Screenshots von Foto `26994_full-0.jpg` zeigen erfolgreiche Berechnung **18.439 Netzpunkte, 1,6 bzw. 1,9 Sekunden** und violette Netzüberlagerung. Grüne 2D-Modellpunkte liegen an Beinen/Füßen näher am Foto, im Kopf-/Schulterbereich weichen auch sie sichtbar ab. Netz an Kopf/Armen/Schultern verschoben. Kein Beleg für zuverlässige Körpermaße; Drehansicht wurde durch diese Screenshots nicht gesondert bestätigt. Keine Ursache aus dem Screenshot allein als bewiesen ausgeben.

### Neu vorbereitet: Punktdiagnose 1

Drei Ersatzdateien auf Basis dieses main: `www/index.html`, `native/Body3DPlugin.java`, `STATUS.md`. Noch nicht hochgeladen, gebaut oder auf dem S25 bestätigt.

- Native analyzePhoto gibt zusätzlich die vorhandene Modellausgabe joints_3d zurück: exakt 1 × 70 × 3, endliche Zahlen, rig-lokale Vision-Koordinaten in Metern. Keine weitere Achsenumwandlung dieser bereits im Vision-System gelieferten Modellpunkte. Kennzeichnung pointDiagnosticRevision=1. MHR-Decoder und seine cm/Y/Z-Transformation bleiben unverändert.
- Oberfläche projiziert die 3D-Punkte mit derselben Kamera/Brennweite wie das Netz. Grüne gefüllte Punkte = 2D-Modellkopf zurück ins Vollbild, orange Ringe = projizierter 3D-Modellkopf, dünne Verbindungslinien = gleiche Punktindizes. Checkbox **Bild- und 3D-Punkte** standardmäßig aktiv. Legende und Punktbericht direkt vor dem Foto; keine zusätzliche Dateneingabe erforderlich.
- Bericht: gültige Paare von 70, Median-/Maximalabstand in Arbeitsbildpixeln und Median in Prozent der Bilddiagonale. Dies ist eine modellinterne Konsistenzprüfung, weder anatomischer Fehlerwert noch Maßgenauigkeit. 2D- und 3D-Modellköpfe sind nicht automatisch identisch mit den Netzgelenken. Hinter der Kamera liegende Punkte werden beim Abstand ausgelassen; kein gültiges Paar führt zu klarer Fehlermeldung.
- Keine Kamerakorrektur, kein Verschieben/Skalieren des Netzes auf die Punkte, keine optimierte Form, keine neuen Maße. Diese Diagnose dient der Eingrenzung vor einer fachlich begründeten Korrektur.
- Nur kurzlebige Ergebnisdaten; keine Archiv-/Profil-/Datenbankschreibvorgänge, kein Medienupload, keine Migration. Bestehende synthetische Prüfung und Telemetriesperren unverändert. Kein neuer Preflight-/APK-Workflow und keine neuen Modellassets erforderlich.

### Prüfung dieses Arbeitsgangs

- Vorhandenen öffentlichen Testfoto-Durchlauf erneut mit echtem FP32-Bildmodell gerechnet: alle fünf Ausgaben vorhanden, 70 3D-Punkte. Projizierter 3D-Kopf gegen zurücktransformierten 2D-Kopf: Median **6,2411 Pixel**, Maximum **13,8369 Pixel** bei 548 × 342. Diese Zahlen gehören zum öffentlichen Beispielfoto, ausdrücklich nicht zum Benutzerfoto.
- Neue JS-Projektion mit diesen echten 70 Punkten gegen unabhängig in NumPy berechnete Projektion verglichen: Median stimmt innerhalb 0,001 Pixel überein.
- Alle vier Inline-Skripte syntaktisch geprüft. Diagnosefälle: identische Punkte, Punkte hinter Kamera, fehlende Revision und NaN-Ablehnung bestanden.
- Native Klasse mit realen ORT-1.31-Klassen, Android-API-Jar und Capacitor-Stubs kompiliert. 3D-Punktserialisierung, 70-Punkt-/Dreierdimensionen, ungültige Werte geprüft. Bestehende Rahmen-/CLIFF- und Diagnosevergleichstests mit Originaltoleranz erneut bestanden.
- Noch kein Gradle-/APK-Build dieser Änderung und keine Browser-/Geräteprüfung der neuen orangefarbenen Marker. Bestehende Rendering-Kette aus Build 574 unverändert. Kein Behaupten eines bereits gelösten Passformfehlers.

### Nächster Schritt für den Benutzer

ZIP entpacken und **index.html → www**, **STATUS.md → Hauptordner**, **zuletzt Body3DPlugin.java → native** ersetzen. Danach main prüfen und konkrete vollständige erfolgreiche APK-Buildnummer nennen. APK immer als Update, niemals vorher deinstallieren. Dasselbe Foto öffnen, 3D-Test berechnen; Marker erscheinen automatisch. Screenshot mit Legende, Punktabstand und Foto erbitten. Keine manuellen Bewertungsfelder und keine neue Mehrbildanalyse erforderlich.

Bei Interpretation unterscheiden: (a) grüner 2D-Kopf passt zum Foto, orange 3D-Punkte und Netz nicht → Kamera/3D-Modellkonsistenz untersuchen; (b) orange/grün ähnlich, Netz anders → Decoder-/Gelenkbezug untersuchen; (c) bereits grün unpassend → Ausschnitt oder 2D-Modellschätzung beteiligt. Diese Fälle sind Indizien, keine isolierten Beweise. Erst dann gezielte Korrektur testen. Tahlia-Gruppierung weiterhin 1/2/6 früh, Rest nur vorläufig später; noch keine Körpermaße oder Profiländerungen.

## Historische Vorbereitung: lokaler Einfoto-3D-Test

Basis: main `5d6255dfc08c2cad26283c402642b8681a22e488`. Änderungen seit b9ed375 geprüft: nur STATUS; bestätigter APK-Code weiterhin Build 569. Die unten beschriebenen Ersatzdateien sind vorbereitet, noch nicht vom Benutzer hochgeladen oder auf dem S25 getestet.

### Umfang und Bedienung

- In der geöffneten Fotoansicht neuer Button **3D-Test**. Genau eine Person möglichst vollständig von Kopf bis Fuß wählen; vorgeschlagenen Personenrahmen prüfen oder mit dem Finger neu aufziehen/Ecken korrigieren. **3D-Modell berechnen** startet die lokale Modellkette.
- Ergebnis: schattiertes Netz über dem Foto, regelbare Deckkraft, optionale Modell-Bildpunkte und separate drehbare Modellansicht. Keine Fototextur, keine Zentimeter, keine Maßprüfung und keine automatische Profiländerung. Ein einzelnes Bild enthält für verdeckte Bereiche nur Modellannahmen.
- Vorschlag über vorhandenes lokales analyzePose; falls nicht verfügbar oder unvollständig, manueller Rahmen. JPEG-Arbeitsbild maximal 1280 Pixel lange Kante, aus bereits dekodiertem Foto. Original bleibt unverändert. Rahmen wird mit 1,2-facher langer Seite quadratisch erweitert, schwarz gepolstert und bilinear auf 224 × 224 gebracht. RGB, ImageNet-Normalisierung, Float32 NCHW little endian.
- Native Methode analyzePhoto validiert Bildtensor und Rahmen, berechnet pixelbasierte CLIFF-Bedingung selbst, führt Bildmodell und anschließend Decoder in getrennten Sitzungen aus. MHR-Netz cm/Y-oben/Z-hinten wird in Meter/Y-unten/Z-vorne konvertiert. Kameratranslation wird für die Überlagerung addiert; keine künstliche Neuzentrierung/Anpassung ans Foto. Separate Drehansicht darf zur Anzeige zentrieren.
- Projektionsannahme ohne Kamerakalibrierung: Brennweite = Bilddiagonale, Hauptpunkt Bildmitte. Sichtprüfung ausdrücklich erforderlich. Keine Annahme metrischer Körpermaßgenauigkeit.
- mesh-faces.u16 wird aus den offiziellen Decoder-Netzflächen exportiert: 36.874 Dreiecke, 221.244 Bytes, SHA-256 f2ac1f031a34dc4fd475b5d735904a65c2cd1b76a37c77ff2c44cb77597a5c36. Native Größen-, Hash- und Indexprüfung. Manifest photo_revision=1, diagnostic_revision=3, image_compute=float32; Preflight test_revision=7.
- Kein Netzwerkpfad für Archivfotos. Ergebnis nur im Arbeitsspeicher, beim Schließen verworfen; Abbruch wird zwischen nativen Verarbeitungsschritten geprüft. Kein Archiv-/Profil-/IndexedDB-Schreibzugriff des Fototests, keine Migration. Bestehender synthetischer Test und Telemetrieabschaltung bleiben erhalten.

### Durchgeführte Prüfungen und Grenzen

- Vollständiger neuer Python-Preflight tatsächlich ausgeführt: verifizierte Modelldownloads, FP32-Konvertierung, offizieller TorchScript-Decoder, 12 Export-Paritätsfälle, ONNX-Export, 12 Laufzeitvergleiche und synthetische Gesamtmodellkette bestanden. Originaltoleranz unverändert atol=0,001 / rtol=0,0001. Asset-Paket samt Netzflächen und Manifest erzeugt.
- Native Klasse mit ORT 1.31-Klassen, Android-API-Jar und Capacitor-Stubs kompiliert. Reflexionstests: bestehender Diagnosevergleich inklusive NaN und Originaltoleranz; neue CLIFF-Berechnung und Ablehnung ungültiger Rahmen bestanden. Kein vollständiger Android-Gradle-Build lokal.
- Öffentliches OpenCV-Beispielfoto (messi5.jpg) intern auf CPU durch beide echten Modelle gerechnet: endliche 18.439 Netzpunkte und gültige Kameratranslation. Keine Benutzerfotos verwendet, Beispielbild nicht Bestandteil der Lieferung. Dies prüft die technische Verarbeitung, nicht Körpermaßgenauigkeit.
- JavaScript: alle vier Inline-Skripte syntaktisch geprüft; Tensorgröße/Kanalnormalisierung, Base64-Little-Endian-Rückweg, Rahmenprüfung, Projektion und Netznormalen mit echtem Modellresultat geprüft.
- Browser-Rendertest in dieser Umgebung konnte wegen nicht startendem Chromium nicht durchgeführt werden. WebGL-Schattierung, Touch-Rahmen, Overlayausrichtung, Speicher und Geschwindigkeit auf dem S25 sowie APK-Build noch offen; keine Darstellung als bereits auf dem Gerät bestätigt ausgeben.

### Lieferung und nächster Schritt

Vier vollständige Ersatzdateien, genau in dieser Reihenfolge hochladen: `.github/workflows/body-3d-preflight.yml`, `www/index.html`, `STATUS.md`, **zuletzt** `native/Body3DPlugin.java`. Damit enthält der letzte automatisch gestartete APK-Build alle Dateien. ZIP ist absichtlich flach; Dateien einzeln in die genannten bestehenden Ordner hochladen. Keine Modelle, Originalfotos oder APK im ZIP. Aktiver APK-Workflow und MainActivity bleiben unverändert; vorhandener APK-Workflow erzeugt die Modellassets aus dem Preflight-Code.

Nach Upload main prüfen und **konkrete Buildnummer des letzten vollständigen Build Android Debug APK** nennen, nicht raten. APK als Update installieren, niemals deinstallieren. Für Gerätetest ein vollständiges Einzelpersonenfoto öffnen → 3D-Test → Rahmen prüfen → berechnen. Erfolg: Netzüberlagerung und drehbare Modellansicht erscheinen, schließen/neu öffnen möglich. Screenshot erbitten, erst dann Mehrbildabgleich planen. Noch keine Körpermaße ableiten.

Vertrag/Quellen: gepinnte Modellkarte https://huggingface.co/momolesang/InstantHMR/blob/3504446fc31e7f76fdb1cd7e463189e7cf0fdd0f/README.md sowie InstantHMR-Quellstand e125a1e8427739c40439f8d2eb66a924c742a178, Dateien instanthmr/inference.py und instanthmr/mhr_renderer.py (Naturalpad-studio/InstantHMR). Pixel-CLIFF des vorhandenen Checkpoints verwenden, nicht das neuere Winkel-CLIFF. Öffentliches internes Testbild https://raw.githubusercontent.com/opencv/opencv/4.x/samples/data/messi5.jpg.

## Historischer bestätigter Stand: FP32-Techniktest Build 569

Berücksichtigtes main: `b9ed375e221c587ac4641ef583949c8eed89fa5b`. Seit Referenz ca67977 wurden Preflight-Revision 6, STATUS und native Prüfung 3 hochgeladen; Änderungen geprüft. **APK-Build 569**, Lauf **40001344901**, erfolgreich mit FP32-Vorbereitung, APK-/Manifestprüfung, permanenter Signatur und Upload. Benutzer hat genau diese APK als Update installiert.

### Gerätetest am 23.10.2026 bestätigt

Benutzer bestätigt „Hat geklappt.“; Screenshot zeigt:

> Bestanden: Bildmodell und 3D-Decoder laufen auf diesem Handy. 18.439 Netzpunkte geprüft · 1.8 Sekunden. Noch kein Fototest und keine Maßprüfung.

- Gerät: **Samsung Galaxy S25 Ultra SM-S938B/DS**; ausschließlich Handy, kein PC beim Benutzer.
- Synthetische FP32-Bildmodell→MHR-Kette und isolierter Decodervergleich haben die bestehenden Fehlergrenzen auf dem Gerät bestanden. Beide Vergleiche bleiben verpflichtend; keine Lockerung von atol 0,001 / rtol 0,0001.
- **Angezeigter einzelner Durchlauf: 1,8 Sekunden.** Kein gemessener Dauerbetrieb, kein Speicher-/Wärmebenchmark und keine Aussage zur Geschwindigkeit ganzer Galerien. Genaue erfolgreiche Fehlerwerte werden in der vorhandenen UI nicht angezeigt und daher nicht erfunden.
- Der zuvor mit FP16 beobachtete Referenzfehler tritt in diesem FP32-Gerätetest nicht mehr auf. Die konkrete verantwortliche interne Rundungs-/Kernelstelle wurde nicht instrumentiert. Keine pauschale Aussage über andere Modelle oder Geräte daraus ableiten.
- Noch keine echte Fotoeingabe, Mehrbildrekonstruktion, Skalierung oder Körpermaßgenauigkeit geprüft. Es wurden keinerlei Profilangaben oder Archivdaten verändert und keine Archivmedien hochgeladen.
- Build 569 ist der bestätigte App-Stand. Keine weiteren synthetischen Wiederholungstests und keine Neuinstallation für diesen Statusnachtrag notwendig. Ein automatischer Build nach reinem STATUS-Upload enthält keine funktionale Änderung und muss nicht installiert werden.

### Relevante stabile technische Grundlage

- Lokale FP32-Bildrechnung mit exakt aus den gepinnten FP16-Gewichtswerten überführten Tensorwerten; Float16-Ausführungstypen/Casts entfernt. Bildmodell 161.106.320 Bytes; kompakter MHR-Decoder 59.587.507 Bytes mit allen Posekorrekturen, 18.439 Netzpunkten.
- CI prüft Originaldownloads, Konvertierung, verbleibende Float16-Typen, Decoder-Exportparität und synthetische Modellkette. Native Seite prüft Manifestversion 3 / `image_compute: float32`, isolierten Decoder und Gesamtkette.
- CPU-Ausführung, lazy Modellinitialisierung, sequentielle Sitzungen, mmap statt kompletter Java-Bytearray-Kopie. Telemetrie vor Initialisierung gesperrt und automatischer Android-Provider entfernt. Keine NPU-/GPU-/NNAPI-Freigabe und kein Medien-Upload.
- Bestehende Signierung/Updatefähigkeit, Modelldaten, Archivschema und UI bleiben unverändert. Vollständige SAM-/MHR-Lizenzen werden mitgeliefert.

### Verbindlicher nächster Arbeitsblock: genau ein echtes Foto

1. Vor Implementierung Eingabevertrag des **konkret gepinnten InstantHMR-Modells** prüfen: RGB/NCHW, Normalisierung, Personenausschnitt, Seitenverhältnis/Padding, `cliff_cond`-/Kamerakonvention und Rückprojektion. Den erfolgreichen künstlichen Nulltensor nicht als Beleg korrekter Fotoverarbeitung behandeln; neuere Repository-Dokumentation kann von den gepinnten Gewichten abweichen.
2. Einen begrenzten lokalen Einfoto-Test in der vorhandenen Android-App vorbereiten. Auswahl eines vorhandenen Archivfotos; keine Aufforderung zum Cloud-Upload und keine erneute Feld-für-Feld-Beurteilung ganzer Shootings.
3. Originalfoto und daraus geschätztes Körpernetz sichtbar vergleichen, mit einer überlagerten Darstellung oder klar zugeordneten 3D-Ansicht. Zunächst prüfen, ob Lage, Haltung und Körperkontur plausibel zum Foto passen. Fehlerhafte Ausschnitte, mehrere Personen oder unzureichende Erkennbarkeit nicht als belastbare Form akzeptieren.
4. Noch keine Zentimeter-/Cupwerte ausgeben, keine Profiländerungen und keine automatische Messgruppenanlage. Erst nach plausiblem Fotoergebnis weitere Ansichten desselben Körperstands ergänzen und gemeinsame Form stabilisieren.

Tahlia Paris: Shootings **1, 2 und 6** sind die vom Benutzer bestätigte frühere Ausgangsgruppe. Übrige Shootings nur vorläufig spätere Gruppe; Nummern sind keine Datierung. Keine körperstandsübergreifenden Mittelwerte oder automatisch erratenen Archiv-IDs.

### Dieser Arbeitsgang

Nur diese vollständige STATUS-Ersatzdatei wurde aktualisiert und als ZIP bereitgestellt; kein App-Code geändert und kein neuer Build ausgelöst. Grundlage sind aktueller main-Abgleich, bereits geprüfter Build 569 und der vom Benutzer vorgelegte erfolgreiche Gerätescreenshot. Für eine reine Dokumentationsaktualisierung sind keine weiteren Modell-/App-Tests erforderlich.

## Historische Übergabe: Bildmodell intern FP16, FP32-Ausführung vorbereitet

Berücksichtigtes main: `ca679774ec88ad40fe6af553cf703afaa9bad796`. Seit Referenz 8b79f79 wurden Preflight, STATUS und native Diagnose hochgeladen und geprüft. **APK-Build 566**, Lauf **39994767028**, war erfolgreich gebaut, auf verpackte Assets/Telemetriesperren geprüft und dauerhaft signiert. Benutzer hat diese APK installiert und Diagnose 2 ausgeführt.

### Gerätetest Build 566 und Eingrenzung

Screenshot: `Decoder/feste Eingaben OK (max. 7.62939e-05)`; Bildparameter Form-Delta **0.0509033**, Pose-Delta **0.0457764**; Gesamtkette **55100/55317** Koordinaten abweichend, max. **1.60893**, erster Punkt 1/Achse 1: **4.70747 statt 5.17596**.

Damit besteht der Decoder den synthetischen Paritätstest auf dem S25, wenn exakt dieselben Eingabewerte verwendet werden. Die Form-/Poseausgabe des Bildmodells unterscheidet sich bereits vor dem Decoder. Das belegt keine Genauigkeit realer Körpermaße. Keine Archivfotos verwendet.

### Tatsächliche Analyse des Bildmodells

- Gepinntes Original-ONNX aus der Build-563-APK untersucht. Trotz Float32-Ein-/Ausgängen rechnet der Graph intern mit Float16: **826 Float16-Initializer**, weitere Float16-Konstanten, Eingabecasts auf Typ 10 und Ausgabecasts zurück auf Float32. Es enthält keine Dropout-/Random-Operatoren.
- Vier identische hiesige CPU-Inferenzen sind bitgleich. Die vollständigen 45 Form- und 204 Poseparameter stimmen hier außerdem exakt mit den Referenzparametern aus dem tatsächlichen CI-Bericht von Build 566 überein. Der Bildmodellunterschied auf dem S25 ist damit bestätigt; die genaue verantwortliche Kernel-/Rundungsstelle wurde nicht auf dem Gerät instrumentiert.
- Interne Float16-Ausführung ist eine konkrete, jetzt gezielt adressierte Ursache für plattformabhängige numerische Unterschiede. Nicht pauschal als Handydefekt, Eingabefehler oder unzureichende Hardware darstellen.

### Vorbereitete Änderung, noch nicht hochgeladen

Flaches ZIP **3D-FP32-Test.zip**, drei vollständige Dateien, keine Gewichte enthalten. Reihenfolge:

1. `body-3d-preflight.yml` nach `.github/workflows/` ersetzen (Revision **6**).
2. `STATUS.md` im Hauptverzeichnis ersetzen.
3. **`Body3DPlugin.java` zuletzt nach `native/` ersetzen.** Erst die APK dieses letzten Uploads verwenden.

Kein neuer Index und keine Änderung von `android-debug-apk.yml` nötig. Kein zusätzlicher manueller Diagnose-Workflow erforderlich: der APK-Build führt die Vorbereitung selbst aus.

### Technische Änderung

- Originaler Download bleibt gepinnt und SHA-256-verifiziert. Daraus wird in CI `instanthmr-fp32.onnx` erzeugt. Als APK-Asset bleibt der bekannte Name `body3d/instanthmr.onnx` erhalten; verpackt wird ausdrücklich die neue FP32-Datei, nicht der ursprüngliche FP16-Download.
- Vorhandene Float16-Tensorwerte werden exakt als Float32 gespeichert. Dies stellt keine verlorene Trainingspräzision wieder her, verändert keine Gewichtswerte und trainiert nichts nach. Entscheidend ist die Umstellung der internen Tensor-/Ausführungstypen und Float16-Casts auf Float32.
- **1020 Tensoren**, **1457 Typdeklarationen**, **18 Cast-Ziele** umgestellt. Initializer, Konstanttensoren, Typdeklarationen und verschachtelte Graphen/Funktionen berücksichtigt. Rekursive abschließende Prüfung verweigert verbleibende Float16-Tensoren, -Typen oder -Casts. ONNX-Graphprüfung bestanden.
- Neue Bildmodelldatei **161.106.320 Bytes**, vorher **80.961.622 Bytes**. APK und installierter Modellbestand werden größer. Native mmap-Größenobergrenze deshalb gezielt von 120 auf 200 MiB angehoben. S25-Arbeitsspeicher und Laufzeit mit FP32 noch nicht gemessen.
- `mlas.enable_gemm_fastmath_arm64_bfloat16=0` und `optimization.enable_gelu_approximation=0` im CPU-Test und auf Android ausdrücklich gesetzt; beides entspricht dem dokumentierten Standard der verwendeten Version. Keine NPU-/GPU-/NNAPI-Ausführung ergänzt.
- Manifest trägt `diagnostic_revision: 3`, `image_compute: float32`. Die bekannten synthetischen CI-Eingabeparameter und die aus dem offiziellen MHR-Decoder erzeugte Netzreferenz werden mit dem neuen FP32-Bildmodell neu bestimmt. Native Seite verweigert alte bzw. nicht als FP32 vorbereitete Metadaten. Ausführliche Fehler beginnen mit **„Prüfung 3“**.
- MHR-Decoderklasse und Körpermodellgleichungen bleiben identisch. **Keine Aufweitung der Toleranz:** weiterhin atol 0,001 und rtol 0,0001. Isolierter Decoder und Gesamtkette müssen bestehen. Keine stillschweigende Freigabe einer Abweichung.
- Telemetrie bleibt vor Bibliotheksinitialisierung gesperrt; automatischer Android-Telemetrieprovider bleibt entfernt. Permanente Signierung, APK-/Fingerprintprüfungen, Datenmodell und UI bleiben unverändert. Keine Medien-Uploads, Profiländerungen, Archivschreibzugriffe, Migration oder Schemaänderung. Modelllizenzen bleiben erhalten; FP32-Umstellung im APK-NOTICE dokumentiert.

### Abgeschlossene Prüfungen und Grenzen

- Exakte ausgelieferte Konvertierungsfunktion auf dem tatsächlichen gepinnten Originalmodell ausgeführt. Für jeden umgestellten Tensor Rückkonvertierung gegen die originalen Float16-Werte geprüft; verbleibende halbe Präzision rekursiv ausgeschlossen; ONNX-Checker bestanden. Konverter mit aktuellen und älteren Protobuf-Deskriptor-APIs kompatibel gemacht und erneut getestet.
- Vollständige lokale FP32-Bildmodell→MHR-ONNX-Kette mit zwei Wiederholungen je Konfiguration ausgeführt: volle Optimierung bei 1/2/4 Threads und ohne Graphoptimierungen bei 2 Threads. Innerhalb jeder Konfiguration bitgleiche Wiederholungen. Alle Netze endlich und korrekt geformt; **alle vier Konfigurationen innerhalb der unveränderten Netzvergleichstoleranz**. Maximaler Unterschied zwischen Konfigurationen: Form 5,96e-7, Pose 1,13249e-6, Netz 7,62939e-5 in nativen Recheneinheiten. Das ist kein S25-Benchmark und keine Körpermaßgenauigkeit.
- Exakter ausgelieferter Konverter nochmals geprüft; erzeugte ONNX-Datei bytegleich mit dem zuvor tatsächlich ausgeführten FP32-Modell.
- YAML, Shell, eingebetteter Python-Code, unveränderte Decoderklasse, richtige Auswahl des FP32-Assets bei Verpackung, Manifestversion/-Präzision und native Grenzwert-/Fehlersperren geprüft. Verpackungszweig mit kleinen Dateien getestet, keine fertige neue APK damit behauptet.
- Native Java-Datei gegen tatsächliche ORT-Android-1.31.0-Klassen und Android-/Capacitor-Stubs typ-/syntaxgeprüft. Vergleichstests auf JVM erneut bestanden: genaue Übereinstimmung, alte Toleranz, Fehlerzählung/erster Punkt, NaN-Abweisung und JSON-Floatkonvertierung.
- Lokaler neuer vollständiger Torch-/APK-Build nicht ausgeführt (Torch hier nicht verfügbar). Die unveränderten Original-MHR-/Export-Paritätsprüfungen und neue FP32-Vorbereitung laufen im nächsten CI-APK-Build. Gerätetest mit FP32 und die Beseitigung der Android-Abweichung sind daher noch offen. Keine voreilige Erfolgsmeldung.

### Verbindlicher nächster Schritt

Drei Dateien in obiger Reihenfolge hochladen. Danach main und APK-Build des letzten Plugin-Uploads prüfen und dessen genaue Buildnummer nennen. APK ausschließlich als **Update** installieren, niemals deinstallieren. Unter Einstellungen den vorhandenen 3D-Techniktest einmal starten. Erwartet wird die bestehende Bestanden-Meldung; falls nicht, vollständigen Text **„Prüfung 3“** auswerten. Build 566 nicht nochmals testen.

Ziel: Stabilität der FP32-Bildmodellrechnung und unveränderte Decoder-Parität auf S25 prüfen. Noch keine realen Körpermaße und keine weitere manuelle Foto-Feldbewertung. Erst nach bestandenem Rechentest folgt ein einzelnes echtes Foto mit korrektem Ausschnitt und räumlicher Darstellung. Tahlia-Gruppen 1/2/6 vs. übrige vorläufig unverändert.

## Historische Übergabe: Gerätetest Build 563, Diagnose 2 bereitgestellt

Berücksichtigtes main: `8b79f792899adfd69f635b6554ec2232be229bd8`. Seit der bisherigen Referenz d68b4fc wurden www/index.html, Preflight-Workflow, STATUS und aktiver APK-Workflow hochgeladen; Änderungen geprüft. APK-Build **563**, Lauf **39961989033**, war erfolgreich, einschließlich 3D-Assetbereitstellung, Android-Kompilierung, tatsächlicher APK-/Manifestprüfung, permanenter Signatur und Upload. Richtiger APK-Artifact: `Playboy-Archiv-Build-563`; `3D-Preparation-563` ist nur der Prüfbericht.

### Beobachtung und noch ungeklärte Ursache

- Benutzer hat Build 563 auf Samsung Galaxy S25 Ultra SM-S938B/DS installiert. Screenshot des gestarteten Tests zeigt: **„Test nicht abgeschlossen: Der 3D-Vergleich weicht von der Referenz ab.“**
- Meldung entsteht nach Ausführung beider Modelle und Lesen der Decoder-Ausgabe. Die bisherige Sammelbedingung unterscheidet weder nichtendliche Werte von Zahlenabweichungen noch Bildmodell- von Decoderabweichungen. Kein vollständiger Erfolg und noch keine Ursachenfeststellung.
- Tatsächliche Modell-/Referenzdateien aus der signierten Build-563-APK hier geprüft, ohne Archivfotos. Fehler auch auf hiesiger CPU mit ORT 1.31.0 reproduziert: maximale Kettenabweichung ca. **0,0210414 in nativen MHR-Recheneinheiten**, 30.198 von 55.317 Koordinaten außerhalb der bisherigen Toleranz. Abschalten von CPU-Arena und Memory Pattern wie auf Android verändert dies nicht; ohne Graphoptimierungen bleibt die Abweichung bestehen (max. ca. 0,0211434; 21.874 Koordinaten außerhalb). Keine dieser Varianten wird als Abhilfe ausgeliefert.
- Abweichung also nicht ausschließlich auf S25 beobachtet. Ihre Ursache und Aufteilung auf Bildmodell/Decoder bleiben offen. Zahlen sind ausschließlich Rechenabweichungen bei künstlicher Eingabe, keine Genauigkeit realer Körpermaße.

### Neue vollständige Ersatzdateien, noch nicht hochgeladen

Flaches Paket **3D-Diagnose-2.zip**, ohne versteckte Unterordner und ohne Modellgewichte:

1. `body-3d-preflight.yml` nach `.github/workflows/` ersetzen. Workflowrevision **5** speichert die exakten synthetischen Form-/Poseparameter des CI-Bildmodells zusätzlich in der vorhandenen APK-Datei `body3d/manifest.json`: `diagnostic_revision: 2`, `synthetic_inputs`. Der Float32→JSON→Float32-Roundtrip wird bitgenau geprüft.
2. `STATUS.md` im Repository-Hauptverzeichnis ersetzen.
3. **`Body3DPlugin.java` zuletzt nach `native/` ersetzen.** Nur den danach erzeugten APK-Build verwenden.

Kein neuer Index und keine Änderung des aktiven APK-Workflows notwendig. Dieser führt automatisch den aktualisierten Preflight aus. Die neuen kleinen Metadaten werden mit der bestehenden Manifestdatei verpackt; vorhandene Gewichts-Fingerprints, Lizenzkopien und APK-Prüfungen bleiben gültig. Zwischenbuilds nicht installieren; den separaten manuellen Preflight nicht zusätzlich starten.

### Aussage der Diagnose 2

- Bildmodell weiterhin mit künstlichem Nulltensor. Meldung zeigt maximale Abweichung seiner Form- und Poseparameter von den gespeicherten CI-Werten.
- Decoder einmal mit tatsächlichen Geräteparametern (Gesamtkette), zusätzlich mit exakt den CI-Parametern (isolierter Vergleich). Beide Netze werden vollständig gegen die in CI aus dem offiziellen Originaldecoder erzeugte Referenz geprüft.
- Meldung beginnt bei einem Fehler mit **„Diagnose 2“**. Sie nennt `Decoder/feste Eingaben`, Form-/Pose-Delta und `Gesamtkette`; bei Abweichungen Zahl betroffener Koordinaten, Maximum und ersten Punkt/Achse mit Ist-/Referenzwert. Frühere Fehler erhalten die betroffene Stufe im Text. Nichtendliche Werte werden ausdrücklich gemeldet.
- **Unveränderte Fehlergrenzen:** `atol=0,001`, `rtol=0,0001`. Beide Vergleiche müssen bestehen. Ein bestandener isolierter Decoder macht eine abweichende Gesamtkette nicht grün. Kein Aufweiten von Toleranzen und kein stillschweigendes Akzeptieren eines Fehlers.
- Bei vollständigem Erfolg weiterhin die bestehende Bestanden-Anzeige. Ein erneuter roter Text mit ausführlicher Diagnose ist ein verwertbares Diagnoseergebnis. Noch keine Zusage, dass die Ursache behoben ist.
- Modellgleichungen, Gewichte, CPU-Ausführungsoptionen, Telemetriesperren vor Laden samt Entfernung des automatischen Providers, Pluginregistrierung, UI und Signierung unverändert. Keine Archivschreibzugriffe, Medien-Uploads, Profiländerungen, Migration oder Schemaänderung.

### Abgeschlossene Prüfungen und Grenzen

- Originalfehler mit tatsächlichen Build-563-Assets unter drei CPU-Konfigurationen reproduziert. Alle ORT-Aufrufe mit `ORT_DISABLE_TELEMETRY=1` vor Import und zusätzlicher API-Abschaltung.
- Neue Java-Datei gegen echte ORT-Android-1.31.0-Klassen, Android-API-JAR und Capacitor-/Os-Stubs typ-/syntaxgeprüft. Neue Vergleichslogik auf JVM getestet: exakte Übereinstimmung, ursprüngliche Toleranz, vollständige Fehlerzählung, erster Punkt/Achse, NaN-Abweisung und exakte JSON-Floatkonvertierung bestanden. Kein neuer Android-Build hier behauptet.
- YAML, Shell und eingebetteter Python-Code geprüft. Decoder-Klasse gegenüber Build 563 byteidentisch; ursprüngliche Grenzen und kombinierte Fehlersperre im neuen Java geprüft.
- Tatsächliche neue `package_assets`-Funktion mit kleinen Verpackungsdateien und realen synthetischen CPU-Parametern getestet: JSON-Roundtrip bitgenau, Feldgrößen 45/204, Metadaten unter dem nativen 32-KB-Limit. Dies ist ein Serialisierungs-/Verpackungstest, keine erneute vollständige Torch-Exportprüfung.
- Dateien waren beim zwischenzeitlichen Ausfall der Arbeitsumgebung erhalten. Prüfungen nach Wiederverfügbarkeit erneut bestanden; ZIP-Inhalte byteweise mit Quelldateien abgeglichen. Die vorherige Sitzung endete vor Erstellung der STATUS-Datei und des ZIP; dies ist jetzt nachgeholt.
- Vollständiger neuer CI-/APK-Build der Revision 5 und Gerätetest Diagnose 2 stehen noch aus. CI führt beim Upload die unveränderten Originaldecoder-/Exporttests sowie die neue Serialisierungsprüfung aus.

### Verbindlicher nächster Schritt

Drei Dateien in obiger Reihenfolge hochladen. Danach main und den Build des letzten Plugin-Uploads prüfen und dessen genaue APK-Buildnummer nennen. Nur diese APK als **Update** installieren, niemals deinstallieren. In Einstellungen einmal den vorhandenen 3D-Techniktest starten und vollständige Diagnose-2-Meldung per Screenshot auswerten. Ziel ist die Trennung von Bildmodell- und Decoderabweichung. Build 563 nicht nochmals testen.

Erst nach geklärter und bestandener Rechenprüfung einen echten Fotoeingang vorbereiten. Keine weitere Feld-für-Feld-Bewertung nötig. Tahlia-Körperstandsgruppen 1/2/6 vs. übrige vorläufig unverändert; weiterhin keine Zentimeter-/Cupschätzungen oder automatischen Profiländerungen.

## Historische Übergabe: Android-3D-Test vorbereitet, Downloadpaket erneuert

Berücksichtigtes main: `d68b4fce48bfd725d74bb6d2ab9b6d2fe7b9d632`. Änderungen seit der früheren Referenz wurden geprüft: separater Diagnose-Workflow Revision 3, STATUS und zuletzt `native/Body3DPlugin.java`. App-Index und APK-Workflow sind noch unverändert. Die vorbereiteten Ersatzdateien sind nur lokal ausgeliefert; es wurde noch keine neue 3D-APK gebaut oder auf dem S25 getestet.

### Aktueller Uploadstand und Downloads

- `native/Body3DPlugin.java` ist auf main angekommen und bytegenau mit der geprüften Datei identisch. Kein erneuter Upload nötig.
- Die übrigen alten Downloadlinks waren wegen nicht mehr vorhandener Arbeitsdateien ungültig. Die Programmdateien wurden wiederhergestellt und ihre SHA-256-Fingerprints stimmen mit der ursprünglichen geprüften Lieferung überein. Keine funktionale Änderung bei dieser Wiederbereitstellung.
- Das neue flache ZIP `3D-Testdateien.zip` enthält alle fünf vollständigen Dateien mit ihren exakten Repository-Dateinamen. Keine versteckten ZIP-Unterordner und keine Modellgewichte. ZIP auf dem Handy entpacken und die enthaltenen Einzeldateien hochladen, nicht die ZIP ins Repository.
- Noch hochzuladen, in dieser Reihenfolge: `index.html` nach `www/`; `body-3d-preflight.yml` nach `.github/workflows/`; `STATUS.md` ins Hauptverzeichnis; **`android-debug-apk.yml` zuletzt nach `.github/workflows/`**.
- Zwischenzeitliche automatische Builds nicht installieren. Erst der letzte APK-Build integriert alle Teile. Der separate manuelle „3D-Techniktest (keine APK)“ muss dafür nicht noch einmal gestartet werden; seine Prüfungen sind im neuen APK-Build eingebunden.

### Bereits tatsächlich geprüfter Modellstand

- GitHub-Preflight Revision 3, Lauf 39862837019 (#3), Commit `25e2f307e8d301637996b482c35b10d913f46480`: alle acht Stufen erfolgreich, vom Benutzer bestätigt. Keine Archivmedien verwendet.
- Kompakter MHR-Decoder überspringt ausschließlich exakt nullbesetzte Blöcke der Posekorrekturmatrix. Alle Formparameter, Gesichtsausdrücke, Gelenke, Skinning und Posekorrekturen bleiben enthalten. Keine Quantisierung und kein Abschneiden kleiner Nichtnullwerte.
- ONNX-Dateigröße jetzt **59.587.507 Bytes** statt 703.789.981 Bytes, rund 92 Prozent kleiner. Dies ist ausdrücklich keine gemessene Verringerung des Android-Arbeitsspeichers.
- Revision 4 vor dem Ausfall der Arbeitsumgebung vollständig lokal ausgeführt: beide öffentlichen Downloads mit Fingerprints, synthetisches Bildmodell, offizieller MHR-Decoder, zwölf Vergleiche der kompakten Nachbildung, ONNX-Export/Graphprüfung, zwölf Runtime-Vergleiche, gesamte Bildmodell→Decoder-Kette gegen Original sowie Android-Assetbereitstellung. Alle neun Stufen bestanden.
- Maximale ONNX-Abweichung der zwölf Vergleichsfälle 0,0000611 in MHR-Zentimetereinheiten. Das belegt ausschließlich Rechenparität, keine Genauigkeit echter Körpermaße.
- Umgebung dieser Prüfung: Python 3.12.14, Torch 2.7.1+cpu, NumPy 2.2.6, ONNX 1.18.0 und ONNX Runtime 1.31.0. Kein S25-Benchmark.

### Android-Integration und Telemetriesperre

- Neue Aktion unter Zahnrad → Einstellungen → **3D-Techniktest · Android** → **3D-Techniktest starten**.
- Verwendet ausschließlich einen künstlichen Null-Bildeingabetensor; prüft anschließend alle 18.439 Netzpunkte gegen die in CI aus dem Originalmodell erzeugte Referenz. Erfolgsmeldung: **„Bestanden: Bildmodell und 3D-Decoder laufen auf diesem Handy.“**, dazu Netzpunktzahl und Dauer. Noch kein echtes Foto, keine Mehrbildrekonstruktion und keine Maßprüfung.
- Ein Auftrag gleichzeitig, separater Worker, zwei CPU-Threads und ein Interop-Thread. Bildmodell-Sitzung wird vor Decoder-Sitzung geschlossen. Modelle werden unkomprimiert aus APK-Assets per mmap geladen, ohne vollständige Java-Bytearray-Kopie. Keine Modellinitialisierung beim normalen App-Start.
- Beim Verlassen der App wird nach der gerade laufenden nativen Stufe abgebrochen. Eine synchrone Inferenz wird nicht mitten in der Berechnung beendet. Ressourcen werden danach geschlossen; der Executor beim Zerstören beendet.
- Zwei frühere weitere Modellläufe wurden von automatischer Sicherheitsprüfung wegen möglicher Microsoft-Telemetrie angehalten. Die spätere API-Abschaltung allein war unzureichend, da ONNX Runtime 1.31.0 den 1DS-Provider schon beim Laden initialisieren kann.
- Daher `ORT_DISABLE_TELEMETRY=1` im Python-Test vor dem Import und auf Android per `android.system.Os.setenv` vor dem ersten `OrtEnvironment`-Zugriff; zusätzlich API-Abschaltung. Fehler bei der Umgebungsvariablen brechen vor ORT ab. Der offizielle Quellcode überspringt mit diesem frühen Opt-out die Telemetrieinitialisierung dauerhaft für den Prozess. Der vollständige lokale Lauf mit früher Sperre bestand.
- Das tatsächliche Android-AAR enthält außerdem den automatisch startenden ContentProvider `ai.onnxruntime.TelemetryInitializer`. Der APK-Workflow entfernt ihn mit einer Manifest-Merge-Regel `tools:node="remove"`. Nach Gradle wird sein Fehlen in den zusammengeführten Manifesten verpflichtend geprüft, sonst wird nicht signiert.
- Geprüfte Quellen: https://github.com/microsoft/onnxruntime/blob/v1.31.0/onnxruntime/core/platform/telemetry_environment.h und https://github.com/microsoft/onnxruntime/blob/v1.31.0/onnxruntime/core/platform/telemetry_1ds.cc . Keine Freigabe für Telemetrie oder Medien-Uploads erteilt.
- Der APK-Build erzeugt und prüft die Gewichte selbst. Ca. 81 MB Bildmodell plus ca. 60 MB Decoder und Runtime vergrößern die APK deutlich. Keine Modelle manuell ins Repository laden. Laufzeit, Spitzenspeicher, Wärme und echter Fotoeingang auf dem S25 bleiben offen. Die an zwei Punkten erhobenen Prozess-PSS-Werte sind keine Spitzenmessung und umfassen nicht alle WebView-Prozesse.
- `native/MainActivity.java` im Repository bleibt unverändert. Der Workflow kopiert sie und ergänzt die Pluginregistrierung nur in der generierten Android-Plattform; der eindeutige Einfügepunkt wird geprüft. Die neue Plugin-Java-Datei wird dort ebenfalls kopiert.
- Vollständige SAM- und MHR/Apache-Lizenzen sowie Änderungshinweise liegen in den APK-Assets; Textkopien sind aus den Einstellungen verlinkt. Modelle behalten ihre jeweiligen Bedingungen.
- Nach dem Build werden Modell- und Referenzdateien direkt in der APK auf unkomprimierte Ablage, Länge und SHA-256 geprüft; Lizenzdateien müssen nativ und im Webbereich vorhanden sein.
- Keine Archivschreibzugriffe, keine Profiländerung, kein Schema-Bump, keine Migration. Permanente Signier-, Umbenennungs- und APK-Uploadschritte unverändert. APK ausschließlich als **Update** installieren, niemals deinstallieren.

### Abgeschlossene Codeprüfungen und Grenzen

- Java-Typ-/Syntaxprüfung vor dem Ausfall gegen echte ORT-Android-1.31.0-Klassen und Android-/Capacitor-Stubs bestanden; Capacitor-8-Schnittstellen mit veröffentlichtem Quellcode abgeglichen. Dies ist kein Gradle-/Android-Build.
- YAML, Shell und eingebettete Python-Blöcke geprüft. Alle drei Inline-JavaScript-Blöcke geprüft; bestehende App-Skripte identisch. Neue Schaltfläche mit Erfolg, Fehler, fehlender Bridge und ungültigem Ergebnis getestet; Knopf danach wieder bedienbar. Keine visuelle Geräteprüfung.
- Generierte Gradle-, Activity- und Manifeständerungen an separaten Dateivorlagen ausgeführt. Nachgelagerte Verpackungsprüfung mit ZIP-Vorlage und negativen Fällen geprüft: komprimierte Modelle oder verbliebener Telemetrie-Provider führen zum Fehler. Das ist kein tatsächlicher Manifest-Merge-/APK-Test.
- Bei dieser Wiederbereitstellung: Programmdatei-Fingerprints gegen die ursprüngliche geprüfte Lieferung abgeglichen, YAML/Shell/Python und JavaScript erneut syntaktisch geprüft, ZIP-Inhalte auf unveränderte Bytes geprüft. Keine erneute Modellinferenz erforderlich oder behauptet.

### Verbindlicher nächster Schritt

Die vier noch fehlenden Dateien in der oben genannten Reihenfolge hochladen. Anschließend main und APK-Build zum letzten Upload prüfen. Nach grünem Build APK als Update installieren und den synthetischen Test einmal bei geöffneter App starten. Erst nach Bestanden-Meldung folgt ein echter Fotoeingang mit korrektem Ausschnitt und räumlicher Darstellung; danach gemeinsame Formanpassung innerhalb bestätigter Körperstände.

Tahlia Paris Shootings 1/2/6 bleiben frühere Ausgangsgruppe; übrige nur vorläufig spätere Gruppe. Keine gruppenübergreifenden Mittelwerte und keine automatischen Profilübernahmen. Es werden bislang keine Zentimeter- oder Cupschätzungen ausgegeben.

## Historische Übergabe: Messquellen-UI und lokaler 3D-Pilot

Berücksichtigtes main: `4fd1e8b9d1aae457171026944571ef6bdbd16137`. App-Code: `aec046c1e2317c75a9a06396f0d5bcce9d82cbb1`, www/index.html Git-Blob `981086297535a76e4b9b3f9651cbda841753c2fa`. Danach wurden nur die separaten Diagnose-Workflows ergänzt/geändert. Die weiter unten stehenden stabilen Funktionsbeschreibungen sind historischer Stand vor diesem UI-Umbau.

### Bestätigter Verlauf

- Speichern nur tatsächlich bearbeiteter Foto-/Videokarten und geänderter Messlinien; unberührte ältere Rollen anderer Fotos erzwingen keine Nachbearbeitung. Gespeicherte Felder auberginefarben, ungespeicherte Änderungen ockerfarben, offene Felder unmarkiert. Detailfelder nur bei Messrollen sichtbar; „Messstelle am Körper“ ersetzt im Formular „Messhöhe“.
- Uploadverzögerung beziehungsweise ältere Builds verursachten zwischenzeitlich Verwirrung. Richtige Index-Datei ist im Repository angekommen; Benutzer bestätigt inzwischen, dass die neue Version funktioniert. Ein vollständiger gesonderter Wiederöffnungs-/Persistenztest wurde nicht ausdrücklich dokumentiert.
- Der Benutzer pausiert weitere mühsame Einzelbewertung und beauftragt einen gemeinsamen messorientierten 3D-Ansatz je Körperstand.
- Tahlia Paris: Shootings 1, 2 und 6 bilden die vom Benutzer vorgegebene frühere Ausgangsgruppe. Alle übrigen sollen wahrscheinlich zur späteren Gruppe gehören; diese bleibt vorläufig. Nummern sind keine Chronologie; keine unbekannten Archiv-IDs erraten oder Gruppen automatisch in vorhandene Daten schreiben.
- Verbindliche Zielplattform: ausschließlich Samsung Galaxy S25 Ultra SM-S938B/DS; kein PC beim Benutzer. Lokale Verarbeitung auf Android, kein Cloud-Upload von Archivfotos freigegeben.
- MeshPose nur statisch untersucht; erforderliche Gewichte laut Projekt erst nach Zugriffsanfrage. Keine Anfrage gesendet. Nicht als fertige Android-Lösung darstellen.
- Konkreter aktueller Kandidat: veröffentlichter InstantHMR-ONNX-Regressor plus vollständiges MHR-Körpermodell. Mobile Ausführung und Maßgenauigkeit bleiben ungeprüft.

### Zwei ausgewertete GitHub-Prüfläufe

1. Lauf 39859798994 (#1), Commit bc9a8f581ee2543f83d18bef58700ad91bccc9d0: Downloads, Bildmodell auf CPU und vollständiger MHR-Decoder bestanden. Körpernetz: 18439 Punkte. Direkter ONNX-Export scheitert an interner Parameterzählung von PyTorch.
2. Lauf 39860927270 (#2), Commit 4fd1e8b9d1aae457171026944571ef6bdbd16137: gleiche Vorstufen bestanden; die neue Exporthülle scheitert am typisierten gefrorenen Untermodul. Diese zweite Hülle war eine fehlerhafte Anpassung des Assistenten.

Keine dieser Fehler ist ein Nachweis einer ungeeigneten Handyhardware. Alle Eingaben waren künstlich; keine Archivbilder wurden verwendet.

### Revision 3: tatsächlich lokal mit Modellen getestet

Vollständige Ersatzdatei: `.github/workflows/body-3d-preflight.yml` aus techniktest-3d-geprueft. Basis ist der aktuelle Workflow auf main, keine App-Datei wird geändert.

- Statt geschachtelter gefrorener ScriptModules verwendet die Revision eine quellcodebasierte Tensor-Nachbildung der offiziellen MHR-v1.0.1-Berechnung. Form, Gesichtsausdruck, vollständige Gelenkhierarchie, Skinning und Posekorrekturen bleiben enthalten. Sparse-Korrekturmatrix wird einmalig in eine äquivalente dichte Matrix umgesetzt.
- Tatsächlich lokal ausgeführt: beide öffentlichen Downloads mit verifizierten SHA-256, synthetische InstantHMR-Inferenz, Original-MHR-Ausführung, Nachbildung gegen Original in zwölf Testfällen, ONNX-Export, ONNX-Graphprüfung, ONNX-Runtime-Ausführung und zwölf numerische Vergleiche sowie Bildmodell→Decoder gegen Original.
- Alle Stufen dieser lokalen Gesamtausführung bestanden. ONNX-Datei: 703789981 Bytes (rund 704 MB dezimal). Dies ist eine relevante noch offene Speicherhürde für Android.
- Maximale absolute Abweichung exportierter Vertices in den zwölf Vergleichsfällen rund 0,0000611 in den MHR-Zentimetereinheiten. Das ist ausschließlich Rechen-/Exportparität mit dem Originalmodell, ausdrücklich keine Genauigkeitsangabe für reale Körpermaße.
- Python-Prüfung mit Python 3.12.14, Torch 2.7.1+cpu, NumPy 2.2.6, ONNX 1.18.0 und ONNX Runtime 1.31.0. Python 3.12 und diese Paketversionen sind auch im Workflow festgelegt. Alte ORT-Versionen brachen in der eingeschränkten lokalen CPU-Erkennung ab; ORT 1.31.0 lief. Das ist kein S25-Benchmark.
- YAML und eingebetteter Python-Code geprüft. Nur manueller Trigger, Repository-Berechtigung contents:read, kein Checkout, keine Archivfotos/Signiersecrets. Nur JSON-/Textbericht als Artifact, keine Modellgewichte. Vollständiger Apache-2.0-Hinweis zum MHR-Adapter ist im Workflow enthalten. InstantHMR-Gewichte behalten ihre separaten Bedingungen.
- Revision 3 wurde noch nicht im Benutzer-Repository gestartet. Dort liegt noch Revision 2. Keine neue Test-APK erstellt; Android-/GPU-/NPU-Ausführung, Wärme, Arbeitsspeicher, echte Bilder, gemeinsame Mehrbild-Form und Umfangsschätzungen sind weiterhin offen. Keine Profiländerung, kein Schema-Bump.

### Historischer nächster Schritt (durch aktuelle Übergabe oben ersetzt)

Benutzer ersetzt die Workflowdatei in `.github/workflows`; danach main erneut prüfen und einen neuen „Run workflow“ auf main auslösen, nicht einen alten Lauf wiederholen. Wenn Revision 3 auch dort besteht, die Modellgröße reduzieren beziehungsweise einen Android-tauglichen Decoderpfad und eine begrenzte Einfoto-Diagnose vorbereiten. Vor jedem Gerätetest Ziel, sichtbare Stelle und Erfolgskriterium erklären. Keine Maße ausgeben, bevor der Oberflächen- und Mehrbildtest überzeugt. Benutzer braucht weder PC noch weitere Feld-für-Feld-Eingabe.

## Historischer gerätetest-bestätigter Stand vor Messlinien-Umbau

- App-Paket: `de.playboy.archiv`
- Schema: `6`
- Aktuell berücksichtigter Code: `355f8714313ce46c748a1ed5de8696136aa49a94`
- Verifizierter SHA-256 von `www/index.html`: `4f31133b885ad6e4020d437d2bf0cc8d53d45827f1ff668c0b3dd7d79e195b96`.
- Titelkopf, Hinzufügen-Button, echte Titel-Beitragskarte und der klar getrennte Migrationsbereich für direkte Altzuordnungen sind gerätetest-bestätigt.
- Etappe 4c samt Folgekorrekturen getestet.
- Etappe 5a inklusive 5a.1 und 5a.2 gerätetest-bestätigt.
- Etappe 6a Print-Grundstruktur inklusive Reihen, Ausgaben, Cover/PDF und Löschschutz gerätetest-bestätigt.
- Print/Reihen-Feinschliff einschließlich einheitlicher Aktionsbuttons gerätetest-bestätigt.
- Rubriken-Übertragung auf die Print-Designsprache einschließlich anschließendem Feinschliff gerätetest-bestätigt.
- Medienkarten, Shootingkarten, der visuelle Zuordnungswähler `Shooting | Beitrag`, die indirekte Shooting-Medienauflösung, der bereinigte Importworkflow sowie der neue Beitrags-Zuordnungsmodus sind gerätetest-bestätigt.
- Direkte Rubrik-/Titel→Shooting-Altzuordnungen werden getrennt von echten Beiträgen als `Umstellung erforderlich` ausgewiesen. Eine einzeln bestätigte Migration kann daraus einen echten Beitrag mit ausgewählten freien Galerien/Videos erzeugen und entfernt erst anschließend genau diese Altzuordnung.
- Importworkflow-Korrektur gerätetest-bestätigt: Bereits einem Shooting zugeordnete Fotos können zusätzlich einer Galerie zugeordnet werden; vollständig unzugeordnete Dateien können auch bei `Alle Models` zurück in die Inbox verschoben werden.
- Galerie-/Videodarstellung in der Verwaltung gerätetest-bestätigt: natürliche Dateisortierung, erste Hochformataufnahme als Vorschau, separate reine Foto-Galeriekarte, einzelne Fotos daraus im Fullscreen und Videos ausschließlich über separate ▶︎-Aktionen.
- Der Rubrik-Arbeitsbereich `Nicht zugeordnet` zählt Beiträge nur noch dann, wenn weder Rubrik noch Titel noch Printausgabe verknüpft ist; Titelbeiträge und Printartikel werden nicht mehr fälschlich erfasst.
- Beiträge ohne Veröffentlichungskontext und Galerien/Videos ohne Beitrag besitzen getrennte Teilzähler und können nach Sicherheitsabfrage einzeln gelöscht werden. Elf tatsächlich verwaiste Beiträge wurden damit auf dem Gerät identifiziert und bewusst entfernt.
- `Nicht zugeordnet` ersetzt zugleich die frühere separate Individuals-Logik für fachlich gültige eigenständige Beiträge ohne Rubrik, Titel oder Printausgabe. Solche Beiträge können direkt dort mit optionalem Namen angelegt werden; Galerien und Videos lassen sich ihnen anschließend regulär zuordnen.
- Der reale Testfall `Bed Time` wurde als eigenständiger Beitrag angelegt und erfolgreich mit zwei Videos desselben Shootings verbunden. Er bleibt bewusst ohne Veröffentlichungskontext und wird nicht als verwaister Datensatz behandelt.
- Ehemalige Individuals besitzen nun einen eigenen kontrollierten Migrationsweg: freie Galerien/Videos werden pro Shooting unter `Bisherige Individuals` gebündelt und über `In Beitrag überführen` einem neuen eigenständigen Beitrag zugeordnet, ohne Shooting, Werke oder Dateien zu kopieren.
- Der reale Fall April Katherine wurde mit leerem individuellen Namen erfolgreich überführt: Die vorhandene Galerie wurde übernommen, danach erschien genau ein eigenständiger Beitrag mit `34 Fotos · 0 Videos`.
- Die kontrollierte Überführung der tatsächlichen Archivdaten ist abgeschlossen: `132 von 132` Zuordnungen verwenden die neue Beitragslogik, es besteht keine Altzuordnung mehr. Die nur während der Migration benötigte Fortschrittsanzeige wurde danach entfernt.
- Die durch die neue getrennte Galerie-/Video-Logik entstandene Verzögerung im Medienbereich ist behoben. Ein gemeinsamer Beziehungsindex ersetzt wiederholte vollständige Archivdurchläufe; Dateilisten, Modelableitungen und die Nummerierung gleicher Modelkombinationen werden pro Datenstand wiederverwendet. Beide Optimierungsstufen sind auf dem Android-Gerät bestätigt; die Medienverwaltung reagiert wieder unmittelbar.
- Medienvorschauen werden nur im sichtbaren beziehungsweise nahen Bereich geladen, temporäre Vorschau-URLs anschließend freigegeben und laufende Vorschauerzeugung beim Ansichtswechsel oder Wechsel in den Hintergrund beendet. Fullscreen-Foto- und Videowiedergabe bleiben unverändert.
- Der Verwaltungsumbau einschließlich Datenüberführung und Leistungsoptimierung ist abgeschlossen.
- Der abschließende visuelle Verwaltungsfeinschliff für Titel, Rubriken, Medien, Shootings und Print ist auf dem Android-Gerät bestätigt. Die Bereiche verwenden nun eine einheitliche Modelgruppierung, Kartenhierarchie und Foto-/Videodarstellung.
- Der während der Migration auffällige Akkuverbrauch hat sich nach Abschluss der Überführung und den Vorschau-/Indexoptimierungen bei normaler Nutzung wieder normalisiert.
- Der vorübergehend ergänzte Verwaltungsfilter `Alle Bereiche` wurde am 13.10.2026 wieder entfernt, weil er die Verwaltungsarbeit unnötig komplizierte. Der Model-Mehrfachfilter und die bereichseigenen Tabs bleiben erhalten.
- Reine Videoinhalte besitzen jetzt automatisch erzeugte und lokal zwischengespeicherte 2:3-Vorschauen. Vorhandene Fotovorschauen haben immer Vorrang und werden nicht ersetzt.
- Die automatische Videovorschau prüft mehrere Zeitpunkte, verwirft dunkle beziehungsweise inhaltsarme Kandidaten und richtet den 2:3-Ausschnitt anhand verfügbarer Gesichts- oder Personenflächen-Indizien aus. `Bed Time` und `Beach Comber` wurden dadurch auf dem Android-Gerät deutlich aussagekräftiger dargestellt.
- Reine Videoinhalte besitzen zusätzlich die gerätetest-bestätigte manuelle Aktion `Vorschau festlegen`. Videozeitpunkt und horizontaler 2:3-Ausschnitt können bewusst gewählt und dauerhaft gespeichert werden; die automatische Vorschau überschreibt diese Auswahl nicht.
- `Nicht zugeordnet` wird in Übersicht und Modelprofil als virtueller Rubrikenbereich angezeigt, sofern tatsächlich kontextlose Beiträge vorhanden sind. Es wird dabei kein synthetisches Rubrikobjekt gespeichert.
- Körpermaße werden im Modelprofil kompakt in der Reihenfolge `metrische Körpermaße • ursprüngliche Angabe • europäische BH-Größe` dargestellt. Bestätigtes Beispiel: `94-58-86 • US 32DD-23-34 • EU 70E-58-86`.
- Die ursprüngliche Maßangabe bleibt unverändert gespeichert. Das BH-Größensystem kann als US, UK oder EU hinterlegt werden; Bandmaß, Cup und Körpermaße bleiben logisch unterscheidbar. Cupangaben bis mindestens `DDDD` werden verarbeitet, ohne sichtbare Klammern zu benötigen.
- Der erste metrische Wert ist bei vorhandener BH-Angabe ein gerundeter Brustumfang-Mittelwert; die spätere Analyse darf intern weiterhin einen Bereich samt Unsicherheit führen. Bestehende Profilwerte werden nicht automatisch überschrieben.
- Die erste shootingweise On-Device-Körperprüfung ist auf dem Android-Gerät bestätigt. Sie verwendet ML Kit Pose Detection lokal und überträgt weder Fotos noch Analysedaten an einen Server.
- Pro Shooting werden Ganzkörpererkennbarkeit, vollständige Bildfassung, Oberkörperfotos und ungeeignete Fotos gezählt. Die Ergebnisse bleiben am Shooting gespeichert und werden nur verwendet, solange dessen Fotobestand unverändert ist.
- Perspektiven und ähnliche Posen werden heuristisch gruppiert. Die Zusammenfassung führt die Shootings eines einzelnen Models zusammen, ohne Shootings oder Mediendaten zu vermischen.
- Die lokale Konturprüfung mit Selfie-Segmentierung ist technisch funktionsfähig. Direkte automatische Umfangswerte aus Silhouetten erwiesen sich jedoch trotz Koordinaten- und Armüberlagerungskorrektur als unplausibel und werden nicht als Körpermaße angezeigt.
- Für die bewusste manuelle Auswahl stehen alle 96 Geometriefotos bereit. Der aktuelle Stand auf `main` kann Fotos bereits getrennt Brust, Taille und Hüfte zuordnen und hebt perspektivisch ausgewogene Vorschläge hervor. Diese modellweite Auswahl ist noch nicht der endgültige Workflow und soll vor umfangreicher manueller Arbeit durch benennbare Körperstände ersetzt werden.
- Seit Analysestand 6 werden normalisierte Vergleichsgeometrien aus Kopf-, Schulter-, Arm-, Hüft-, Knie-, Knöchel-, Fersen- und Fußpunkten gespeichert. Dadurch können auch Oberkörper- und Nahaufnahmen über gemeinsame Körperpunkte mit Torso- und Ganzkörperaufnahmen verbunden werden.
- Die Vergleichsgeometrien werden ohne Zentimeterwerte zunächst perspektivweise auf Konsistenz geprüft. Ganzkörperanker, Torso-Brücken und Oberkörper-Verknüpfungen verwenden robuste Median-/Abweichungsgrenzen; nicht passend vernetzte Fotos werden zurückgestellt statt durch Ersatzwerte ergänzt.
- Gerätetest Tiffany Ryan: vier Shootings mit 96 Fotos; 96 Geometriefotos, 91 Torsofotos und 36 automatisch erkannte Ganzkörperanker. Die strengere Konsistenzprüfung ergab 24 von 34 stabile Ganzkörperanker, 89 von 91 stabile Torso-Brücken, 69 von 96 verknüpfte Oberkörperaufnahmen, insgesamt 94 vernetzte Fotos und zwei zurückgestellte Ausreißer. Die Grundlage wird als `Stabile Vergleichsgeometrie` ausgewiesen.
- Die bekannte Körpergröße von Tiffany Ryan (155 cm) wurde noch nicht auf die Geometrien übertragen. Es werden weiterhin weder Zentimeterbereiche noch Gewicht oder Cupgröße aus Fotos behauptet und keine vorhandenen Profilangaben verändert.
- Der lokale Videoanalyse-Pilot ist auf dem Android-Gerät bestätigt. Pro Video werden zunächst 24 gleichmäßig verteilte Frames ausschließlich lokal auf Pose, Ganzkörpererkennbarkeit, Perspektive und Vergleichsgeometrie geprüft. Gespeichert werden nur Zeitpunkte und Geometrien, keine zusätzlichen Videokopien und noch keine Maße.
- Die 24 Video-Stichproben sind mit Zeitpunkt und automatischer Einordnung sichtbar. Einzelne Zeitbereiche können bewusst mit jeweils neun zusätzlichen Frames feiner geprüft werden; Ergebnisse bleiben shootingweise gespeichert.
- Gerätetest Tahlia Paris, Shooting Nr. 1: 40 Fotos und das Video `Rustic Charmer.mp4` mit 7:32 Minuten bei 1920×1080. Der Grobscan erkannte in 15 von 24 Frames eine Pose, darunter sechs Ganzkörperansichten; automatisch eingeordnet wurden null frontal, zwei schräg und zehn seitlich.
- Fünf bewusst ausgewählte Video-Feinscans bestätigten viele seitliche und schräge Ansichten, aber keine belastbare frontale Ansicht. Die manuelle Sichtung des Videos bestätigt diese Quellencharakteristik; weitere Feinscans dieses Videos sind vorerst nicht erforderlich.
- Die Fotoanalyse desselben Shootings ergab 19 geeignete Ganzkörperfotos, ein angeschnittenes Ganzkörperfoto, 18 Oberkörperfotos und zwei ungeeignete Fotos. Die automatische Perspektive ordnete null frontal, 16 schräg, 22 seitlich und zwei unklar ein, obwohl die Galerie visuell frontale beziehungsweise nahezu frontale Aufnahmen enthält. Die Perspektivheuristik ist damit ausdrücklich nur ein korrigierbarer Vorschlag.
- Die shootingweise Quellenbilanz ist gerätetest-bestätigt. Für Tahlia Shooting Nr. 1 wurden die Fotos bewusst als `Breite + Ganzkörperskalierung` und das Video als `Tiefe + Schrägansichten` bestätigt. Die App weist dies als `Ergänzende Quellen bestätigt` aus; fehlende Perspektiven werden nicht durch Ersatzwerte aufgefüllt.
- Die shootingweise Messquellen-Beurteilung ist auf dem Android-Gerät bestätigt. Die Automatik zeigt nur noch eine kleine geometrische Vorauswahl und bezeichnet diese ausdrücklich nicht als Direktquelle. Ansicht und Haltung beginnen unbestätigt; eine direkte Messrolle wird erst nach manueller Bestätigung einer aufrechten Haltung und der passenden Ansicht freigeschaltet.
- Die derzeit implementierten Direktrollen sind noch streng an Perspektive und insgesamt aufrechte Haltung gebunden: Vorder-/Rückansicht liefert Breite, Seitenansicht Tiefe und Schrägansicht die räumliche Ergänzung; Rückansichten sind im aktuellen Code für Ober- und Unterbrust gesperrt. Der reale Bildvergleich hat gezeigt, dass diese Sperren fachlich zu pauschal sind und im nächsten Arbeitsblock maßbezogen ersetzt werden müssen.
- Beim ersten Gerätetest wurde `332079_full.jpg` als aufrechte Schrägansicht und die freie Taille zunächst als direkte Schrägquelle bestätigt; Oberbrust und Unterbrust wurden wegen Kleidung und die Hüfte ebenfalls wegen Kleidung ausgeschlossen. Die Taille wurde anschließend wegen erhobener Arme und Rumpfdrehung bewusst auf `nur Vergleich` korrigiert; der erste gespeicherte Zwischenstand `Taille 1` ist daher nicht mehr die aktuelle Beurteilung.
- Nach Korrektur der zu optimistischen Direktrolle von `332079_full.jpg` auf Vergleich und zusätzlicher Bestätigung von `332053_full.jpg` weist die shootingweise Zusammenfassung `Oberbrust 1 Breite`, `Unterbrust 1 Breite`, `Taille 0 Breite · 0 Tiefe · 0 Schräg · 2 Vergleich` sowie `Hüfte 0` aus. Die feste vierzeilige Darstellung je Maß ist auf dem Android-Gerät bestätigt und deutlich übersichtlicher als die frühere Fließdarstellung.
- Feingescannte Videoframes können im aktuellen Stand als eigene Messquellen geöffnet werden. Die App zeigt höchstens acht seitliche oder schräge Kandidaten, erzeugt ihre Vorschaubilder nur temporär aus dem Originalvideo und speichert weder zusätzliche Bilder noch Videokopien. Ansicht, Haltung und Rolle werden wie bei Fotos bewusst manuell bestätigt; gespeicherte Foto- und Videoquellen werden getrennt geführt und in der Shooting-Zusammenfassung gemeinsam gezählt.
- Gerätetest Tahlia Paris, `Rustic Charmer.mp4`: Acht Framevorschauen wurden korrekt geladen. Die technische Auswahl funktioniert, die fachliche Vorauswahl ist aber noch zu großzügig: ähnliche Frames derselben Sequenz, sitzende/kniende Posen und ein starker Detailausschnitt bei 4:19 wurden angeboten; 4:19 wurde dabei fälschlich als Ganzkörper erkannt. Der Frame bei 6:18 erscheint als aussichtsreichste Seitenquelle. Es wurden bewusst noch keine Video-Messrollen gespeichert.
- Keine automatische Massenmigration; kein Schema-Bump.

## Körperangaben und Analyse -- festgelegte Zielstruktur

- Verbindliche Kette: `Model → Körperstand/Messgruppe → ausgewählte Shootings → beurteilte Messfotos → interne Analyse → bestätigte kompakte Profilzeile`.
- Ein Körperstand fasst ausschließlich bewusst ausgewählte Shootings zusammen. Mehrere Körperstände desselben Models werden nicht gemittelt; dies ist insbesondere für Lisa und Tahlia wegen erkennbarer körperlicher Veränderungen erforderlich.
- Körperstände sind individuell benennbar, beispielsweise `Frühe Shootings`, `Spätere Shootings`, `Vor 2008` oder `Shootings 1–3`. Reihenfolge und Sichtbarkeit im Profil sollen manuell steuerbar sein.
- Da Shootingdaten häufig fehlen, sollen Körperstände standardmäßig neutral und automatisch anhand der bestätigten relativen Abfolge benannt werden, etwa `Früherer`, `Mittlerer` und `Späterer Körperstand`; dies ist keine behauptete Datierung. Bei unklarer Reihenfolge dienen `Körperstand A/B/C` als Rückfall. Manuelles Umbenennen bleibt für Ausnahmefälle möglich.
- Jeder Körperstand besitzt eigene Messfoto-Beurteilungen und eigene Ergebnisse. Ein Shooting darf bei fachlichem Bedarf auch allein ausgewertet werden.
- Die automatische Perspektive ist nur ein Vorschlag. Pro Foto müssen Ansicht (`vorne`, `hinten`, `seitlich`, `schräg`, `unklar`) und Haltung (`aufrecht`, `liegend`, `kniend`, `vorgebeugt`, `verdreht`, `andere`) korrigierbar sein.
- Pro Messbereich wird die Rolle eines Fotos ausdrücklich festgelegt: `Breite`, `Tiefe`, `Breite + Tiefe/schräg`, `nur Vergleich`, `nicht verwenden` oder Ausschluss wegen Kleidung, Armen/Händen, Haltung beziehungsweise anderem Grund.
- Die Eignung wird künftig pro Maß und sichtbarer Messlinie beurteilt, nicht pauschal pro Foto oder Gesamthaltung. Entscheidend sind eine zuverlässig bestimmbare Messhöhe und zwei sichtbare äußere Endpunkte; Verdeckungen innerhalb der Linie sind unschädlich, solange sie Endpunkte und Messhöhe nicht verfälschen.
- Stehen, Sitzen oder Knien sind keine automatischen Ausschlussgründe. Für jedes Maß wird zusätzlich festgehalten, ob die sichtbare Linie neutral, gestreckt, gestaucht, seitlich gebeugt, verdreht oder belastet ist. Daraus folgt die Einstufung `direkte Messlinie`, `korrigierbare Messlinie`, `nur Vergleich` oder `nicht nutzbar`.
- Rückansichten können direkte Breiteninformation liefern. Unterbrust, Taille und Hüfte sind bei sichtbaren Endpunkten grundsätzlich nutzbar; auch die Oberbrust kann aus einer exakt ausgerichteten Rückansicht Breite liefern, wenn ihre seitlichen Konturen sichtbar über die Unterbrust hinausragen. Eine leichte Schrägstellung macht die Quelle nicht wertlos, sondern querprüfungsbedürftig.
- Haltungseinflüsse werden nicht mit pauschalen Standardkorrekturen geschätzt. Neutrale und beeinflusste Fotos beziehungsweise benachbarte Videoframes desselben Körperstands werden über gemeinsame Geometrien verglichen, um Richtung und Größenordnung von Stauchung, Streckung oder perspektivischer Verzerrung zu bestimmen.
- Relevante Beispiele: Sitzen/Hocken kann die Hüfte verbreitern und ihre Tiefe verzerren; Strecken beziehungsweise erhobene Arme können Oberbrust, Unterbrust und Taille verändern; seitliches Beugen staucht eine Taillenseite und streckt die andere; Drehung vermischt sichtbare Breite und Tiefe. Die tatsächliche Nutzbarkeit wird durch Quercheck entschieden.
- Brust wird intern in Oberbrust und Unterbrust getrennt. Erst aus beiden Bereichen darf zusammen mit dem gewählten Größensystem ein möglicher Band-/Cupbereich abgeleitet werden. Eine veröffentlichte Angabe wie `32DD` gilt nicht als sicherer Messwert.
- Interne Analysewerte bleiben differenziert: Bereiche, Mittel-/Bestätigungswert, Differenzen, Unsicherheit, verwendete Fotos, Perspektiven, Kleidung/Verdeckungen, Schwierigkeiten und ursprüngliche Quellenangabe.
- Das Profil zeigt keine Formulierungen wie `möglicherweise` oder breite Analysebereiche. Sichtbar sind ausschließlich ausdrücklich bestätigte eindeutige Archivwerte in der kompakten Form, beispielsweise `94-58-86 • US 32DD-23-34 • EU 70E-58-86`.
- Bei mehreren bestätigten Körperständen erscheinen mehrere kompakte Maßzeilen mit ihrer individuellen Bezeichnung. Bei genau einem Körperstand kann die Bezeichnung entfallen.
- Analysen überschreiben Profilangaben niemals automatisch. Die App schlägt aus dem internen Bereich einen eindeutigen Wert vor; erst die manuelle Bestätigung übernimmt ihn als sichtbaren Archivwert.
- Eine vorhandene Maßangabe wird nur dann zur Korrektur vorgeschlagen, wenn der neue Wert auf ausreichend belastbarer Grundlage plausibler erscheint. Bei unzureichender oder widersprüchlicher Grundlage bleibt die vorhandene Angabe bestehen und wird intern als ungeklärt vermerkt.
- Intern bleiben ursprüngliche Quellenangabe, ermittelter Bereich, vorgeschlagener Archivwert, Abweichung, Qualität und Schwierigkeiten der Datengrundlage sowie die abschließende Entscheidung erhalten.
- Ziel des späteren Standardworkflows ist `Shootings vorsortieren → Körperstände bestätigen → vorhandene Maße prüfen → eindeutige Archivwerte freigeben`. Die aufwendige Einzelprüfung dient jetzt dem Referenzfall und darf nicht zur dauerhaften Hauptaufgabe werden.
- Eindeutige Fälle sollen später automatisch vorbereitet und gesammelt bestätigt werden. Manuelle Detailarbeit ist auf unsichere Perspektiven, widersprüchliche Quellen und wahrscheinliche Körperstandsänderungen zu begrenzen; Profilwerte werden trotzdem nie automatisch übernommen.
- Exakte körperliche Schneidermaße können aus Fotos nicht garantiert werden. Ziel ist eine dokumentierte, möglichst belastbare Plausibilitätsprüfung und ein bewusst bestätigter Archivwert, keine scheinexakte automatische Wahrheit.

## Fachliches Soll-Modell

- `Shooting = Entstehung`
- `Galerie/Video = Werk bzw. Medium`
- `Rubrik/Titel/Printausgabe = Veröffentlichungskontexte`
- `release = einzelner konkreter Beitrag innerhalb eines Veröffentlichungskontexts`
- `Seiten = konkrete Fundstelle innerhalb einer Printausgabe`

`release` bleibt technisch wichtig, ist aber kein sichtbarer konkurrierender Hauptbereich. Rubrik, Titel und Print bleiben getrennte Verwaltungs- und Übersichtsbereiche.

### Archivbereiche

Übergeordnete Archivbereiche: Playboy, Special Editions, Cyber Club, Playboy Plus. Der Archivbereich ist ein übergeordneter Filter/Kontext und wird bewusst zugeordnet. Keine Bereichszuordnung allein anhand Datum oder Titelklasse.

Bestätigte fachliche Beispiele:
- Special Editions: Titel `SE Model`; Rubriken/Reihen wie `Girlfriends`, `Lingerie` etc.
- Cyber Club: Titel `Coed`, `Cyber Girl`; Rubriken wie `Busty Babes`, `Women of Playboy` etc.
- Playboy Plus: Titel `Cyber Girl`; Rubriken wie `Amateur`, `Cyber Girl` etc.
- Playboy: Titel `Playmate`; reguläre Ausgaben.

In der Verwaltung steht der Model-Filter über den Haupttabs. Der zusätzliche globale Auswahlfilter `Alle Bereiche` wurde vorerst wieder entfernt. Archivbereiche bleiben an den jeweiligen Objekten gespeichert und in ihren Bearbeitungsabläufen nutzbar.

## Shooting

Entstehungskontext mit Datum/Ort sowie Model(s)/Fotograf(en). Kein fachlicher Shootingtitel und keine künstlichen Platzhalter. Identifikation über Model bzw. exakte Model-Kombination + Shootingnummer, z. B. `April Katherine • Shooting • Nr. 1`. Nummernreihe pro exakter Model-Kombination; Datum/Ort nur Zusatz. Gerätetest bestätigt.

Aktueller gerätetest-bestätigter Verwaltungsstand:
- zweistufige Darstellung wie in den anderen Bereichen: feste Überschrift `Shootings`, darunter auberginefarbener Kopf `Shootings`;
- Karten in der gemeinsamen sehr hellen Kartenfarbe mit einzelner 2:3-Vorschau;
- `Noch kein Medium` ist in der leeren Vorschau zentriert;
- rechts stehen Shootingbezeichnung, Models, Foto-/Videoanzahl sowie die kompakten Aktionen `Bearbeiten` und `Löschen`;
- bei genau einem Shooting derselben exakten Modelkombination erscheint `Shooting`, ab mehreren `Shooting • Nr. 1`, `Shooting • Nr. 2`, ...;
- Shootings bleiben eigenständige Entstehungskontexte ohne direkte Archivbereichszuordnung;
- neue direkte Zuordnungen `Shooting → Rubrik/Titel` wurden einschließlich der dadurch funktionslosen Mehrfachauswahl entfernt;
- vorhandene Legacy-Verknüpfungen zu Rubriken/Titeln bleiben lesbar und werden in den jeweiligen Verwaltungsbereichen ausdrücklich als `Umstellung erforderlich` gekennzeichnet;
- die kontrollierte Einzelmigration erzeugt nur mit mindestens einer ausgewählten, noch freien Galerie beziehungsweise einem freien Video einen echten Beitrag und entfernt erst nach erfolgreichem Speichern genau die betroffene Direktzuordnung;
- Shootingvorschau und Medienanzahl berücksichtigen sowohl direkt verknüpfte Legacy-Dateien als auch Fotos/Videos aus den zugeordneten Galerie-/Videoobjekten;
- identische Dateien werden dabei mit der bestehenden Medienidentität nur einmal gezählt;
- die korrekte Anzeige für neue Testdaten mit `Datei → Galerie/Video → Shooting` ist auf dem Android-Gerät bestätigt.
- Im Verwaltungsbereich kann zwischen `Alle` und `Ohne Medien` gefiltert werden; `Ohne Medien` zeigt ausschließlich Shootings, deren berechnete Medienanzahl `0 Fotos · 0 Videos` beträgt.
- Der Filter berücksichtigt damit direkte Legacy-Medien ebenso wie indirekte Medien aus Galerie/Video, ist mit Suche und Model-Filter kombinierbar und verändert keine Zuordnungen. Gerätetest bestätigt.

## Galerie / Video

Galerie = Foto-Werk/Container; Video fachlich parallel. Beide optional mit Shooting und Beitrag (`release`). Models, Fotograf(en), Datum und Ort werden aus Shooting geerbt; Ausschlüsse möglich.

Zielmodell Medien:
- Foto → Galerie → Shooting
- Videodatei → Video → Shooting

Der neue Schreibweg folgt ausschließlich `Datei → Galerie/Video → Shooting`. Die direkte Importaktion `Datei → Shooting` ist entfernt. Vorhandene direkte Legacy-Verknüpfungen bleiben lesbar und können gezielt gelöst werden. Visuelle Galerie-/Video-Zielkarten sind getestet.

Aktueller gerätetest-bestätigter Verwaltungsstand in Commit `fb9ff5a5370f426842930a8f33de0cec1de88945`:
- `Galerien` und `Videos` sind unter dem gemeinsamen Haupttab `Medien` zusammengefasst;
- der Bereich besitzt oben die feste Überschrift `Medien` mit Suche und passender Hinzufügen-Aktion;
- darunter folgt wie bei Rubriken ein eigener auberginefarbener Auswahlkopf, über den zwischen `Galerien` und `Videos` gewechselt wird;
- `Import` bleibt als eigenständiger Haupttab mit seinem bisherigen Workflow und den Foto-/Video-/PDF-Filtern erhalten;
- Galerie- und Videokarten verwenden eine einzelne 2:3-Vorschau in der gemeinsamen sehr hellen Kartenfarbe;
- die redundante sichtbare Kartenbezeichnung `Galerie` beziehungsweise `Video` rechts neben der Vorschau wurde entfernt;
- oberhalb der Karten steht die aus den zugeordneten Shootings abgeleitete exakte Modelkombination als zentrierte Gruppenüberschrift; mehrere Models werden ohne Trennzeichen untereinander dargestellt;
- rechts neben der Vorschau stehen die individuelle Bezeichnung beziehungsweise die bei mehreren Objekten derselben Modelkombination erforderliche Nummer, die Medienanzahl sowie `Bearbeiten` und `Löschen`;
- existiert pro Medientyp nur eine Galerie beziehungsweise ein Video derselben exakten Model-Kombination, bleibt die Bezeichnung ohne Nummer; ab zwei Einträgen derselben Kombination werden sichtbar `Nr. 1`, `Nr. 2`, ... ergänzt;
- Beitrag, Shooting, Datum, Ort, Fotografen und Notiz bleiben gespeichert und über `Bearbeiten` erreichbar, werden auf der kompakten Karte aber nicht mehr angezeigt;
- beim Bearbeiten einer Galerie oder eines Videos steht ein gemeinsamer Umschalter `Shooting | Beitrag` zur Verfügung;
- der Shooting-Wähler verwendet wie der Beitragswähler visuelle Auswahlkarten mit 2:3-Vorschau, Modelkombination, Shootingbezeichnung, Datum/Ort und Medienanzahl;
- der Umschalter wechselt nur die sichtbare Zuordnungsansicht: Shooting- und Beitragsbeziehung bleiben unabhängig voneinander gleichzeitig speicherbar;
- `Shooting noch nicht bekannt` und `Noch keinem Beitrag zugeordnet` bleiben als bewusste neutrale Optionen erhalten;
- Model- und Fotografenvererbung aus dem gewählten Shooting funktioniert unverändert;
- bestehende Galerie- und Videozuordnungen wurden jeweils mit dem visuellen Umschalter geprüft; Shooting- und Beitragskarte zeigen die korrekten Beziehungen;
- `Shooting zuordnen` wurde aus dem Import entfernt; der zugehörige Dialog und direkte Schreibcode sind nicht mehr vorhanden;
- die Importtabs und `Alle auswählen` verwenden dieselbe Statuslogik und erkennen Zuordnungen zu Galerie, Video, Printausgabe sowie direkte Legacy-Shootingbeziehungen;
- unter `Import → Zugeordnet` können Shooting-Fotos zusätzlich einer Galerie zugeordnet werden, ohne ihre Shootingbeziehung zu verlieren;
- `Zur Inbox` funktioniert für vollständig unzugeordnete Dateien auch bei aktivem Filter `Alle Models`; Dateien mit irgendeiner bestehenden Shooting-, Galerie-, Video- oder Printzuordnung bleiben geschützt;
- im Shootingdetail erscheint `Direkte Zuordnung lösen` ausschließlich bei einer tatsächlichen direkten Legacy-Datei↔Shooting-Beziehung; indirekte Dateien aus Galerie/Video erhalten keine wirkungslose Löseaktion;
- zweistufige Überschrift, Umschalter, Suche, Hinzufügen-Aktionen, Medienzugriff und Importworkflow sind gerätetest-bestätigt;
- der gesamte aktuelle Galerie-/Video-Kartenfeinschliff ist auf dem Android-Gerät bestätigt.
- Galeriezuordnung aus `Zugeordnet` und Rückgabe unzugeordneter Dateien in die Inbox sind auf dem Android-Gerät bestätigt.
- Galerie- und Videodateien werden nach Dateinamen natürlich sortiert (`1, 2, 10` statt `1, 10, 2`).
- Die Verwaltung verwendet für Galerie-/Beitragsvorschauen die erste vorhandene Hochformataufnahme; das gespeicherte Medium und seine Reihenfolge werden dadurch nicht verändert.
- Antippen einer Verwaltungsvorschau öffnet zuerst eine eigene Galeriekarte mit ausschließlich allen Fotos dieser Galerie; ein einzelnes Foto öffnet anschließend die vorhandene Fullscreen-Galerie.
- Videos werden nicht in der Galeriekarte angezeigt. Sie stehen auf der Beitragskarte als separate ▶︎-Aktionen bereit und öffnen direkt den Fullscreen-Videoplayer.
- `Diashow`, `Alle` und `×` wurden in der immersiven Fullscreen-Fotoansicht näher an den oberen Rand gesetzt; auch das Video-`×` verwendet die neue obere Position. Gerätetest bestätigt.

## Beitrag (`release`)

Kleinster fachlich sinnvoller Veröffentlichungszusammenhang. Er wird innerhalb des Veröffentlichungskontexts angelegt, nicht als Haupttyp. Galerie/Video sind Medien des Beitrags; Shooting ist Entstehung. Beitrag kann Rubrik, Titel und künftig Printausgabe referenzieren. Individueller Originalname gehört zum Beitrag. Models werden aus Galerie/Video → Shooting abgeleitet; der Model-Filter ist keine fachliche Quelle.

Beitragsnummerierung:
- einzelner Beitrag derselben Rubrik/Model-Kombination: keine `Nr. 1`;
- ab mindestens zwei Beiträgen derselben Rubrik und exakt derselben Model-Kombination: `Nr. 1`, `Nr. 2`, ...;
- andere Model-Kombination = eigene Reihe;
- individueller Name wird sichtbar bevorzugt;
- interne Nummer darf stabil gespeichert bleiben;
- manuelle Eingabe der Beitragsnummer ist aus Anlegen/Bearbeiten entfernt; die sichtbare Nummerierung wird automatisch aus dem Beitragskontext bestimmt.

Gerätetest-bestätigter Beitragseditor:
- der Veröffentlichungskontext wird bewusst als `Keine Zuordnung`, `Rubrik`, `Titel` oder `Rubrik und Titel` gewählt;
- Standardfall ist genau ein Kontext: Rubrik oder Titel;
- nur der zur Auswahl passende Zuordnungsbereich wird angezeigt;
- `Rubrik und Titel` bleibt als bewusster Ausnahmefall möglich und zeigt einen deutlichen Warnhinweis;
- vorhandene Doppelzuordnungen werden beim Öffnen erkannt und automatisch im Ausnahmefall `Rubrik und Titel` angezeigt;
- beim Speichern verlangt der Doppelmodus beide Werte; eine bestehende Beziehung wird nicht stillschweigend beim Öffnen gelöscht.

## Rubriken -- gerätetest-bestätigter Feinschliff

Hierarchie: **Rubrik → Beitrag → Galerie/Video**.

Echte Rubrik bietet `＋ Beitrag hinzufügen`; intern entsteht `release`. Beiträge können von Rubriken gelöst werden, ohne Beitrag/Medien zu löschen. `Nicht zugeordnet` zeigt Beiträge ohne Rubrik sowie Galerien/Videos ohne Beitrag und folgt dem gewählten Archivbereich.

Aktuell bestätigte Rubrik-Darstellung:
- kompakter auberginefarbener Rubrikkopf;
- Rubriktitel horizontal in der verfügbaren Mittelzone zentriert;
- Kopfaktionen stehen ruhig auf derselben Höhe;
- gemeinsame kompakte Aktionsbuttons sind explizit weiß, fein umrandet und schattenfrei;
- innere Beitragskarten sehr hell aubergine;
- 2:3-Vorschau mit Rundungen an allen vier Ecken;
- Modelname auf Beitragskarten bewusst ruhiger (`14px`, weniger fett), damit Mehrfach-Models nicht dominieren;
- Medienanzahl bleibt sichtbar;
- direkte Galerie-/Video-Sprungbuttons wurden aus der Rubrik-Beitragskarte entfernt; die Beziehungen selbst bleiben unverändert;
- `Bearbeiten` und `Lösen` bleiben die fachlichen Kartenaktionen.
- Der reine Erklärungstext oberhalb von `＋ Beitrag hinzufügen` wurde entfernt; der Button beginnt direkt im Rubriken-Inhaltsbereich.
- `Nicht zugeordnet` verwendet denselben auberginefarbenen Auswahlkopf, denselben Hinzufügen-Button und dieselbe 2:3-Beitragskarte wie reguläre Rubriken; die frühere technische Arbeitsbereichsdarstellung wurde entfernt.
- Reine Videobeiträge verwenden auch dort die automatisch erzeugte 2:3-Videovorschau und behalten zusätzlich ihre einzelnen ▶︎-Aktionen. Sobald Fotos vorhanden sind, hat die Fotovorschau Vorrang.
- Beitragskarten zeigen die Zahl der tatsächlich enthaltenen Fotos statt der Zahl ihrer Galerie-Container; identische Fotodateien werden dabei nicht doppelt gezählt.
- Beiträge einer Rubrik sowie eigenständige Beiträge unter `Nicht zugeordnet` werden nach exakter Modelkombination gruppiert. Der Modelname erscheint einmal als Gruppenüberschrift und wird in der einzelnen Karte nicht wiederholt.
- Innerhalb der Karte bleibt nur der individuelle Beitragsname beziehungsweise bei mehreren Beiträgen derselben Rubrik/Modelkombination `Nr. 1`, `Nr. 2`, ... sichtbar. Ein einzelner unbenannter Beitrag erhält weiterhin keine Nummer.

Der gesamte Feinschliff wurde auf dem Android-Gerät bestätigt.

Bestätigter Migrationsweg (inzwischen vollständig abgeschlossen):
- echte Beiträge und direkte Rubrik→Shooting-Altzuordnungen werden in der Verwaltung getrennt dargestellt;
- Altzuordnungen erscheinen als `Alte Direktzuordnungen` mit Zähler `Umstellung erforderlich` und gelten ausdrücklich nicht als Beiträge;
- `In Beitrag überführen` bietet ausschließlich Galerien/Videos des betreffenden Shootings an, die noch keinem Beitrag zugeordnet sind;
- die ausgewählten Werke werden einem neu erzeugten echten Beitrag der festen Rubrik zugeordnet; bereits anderweitig zugeordnete Werke werden nicht verändert;
- ohne auswählbares Werk entsteht kein leerer Beitrag;
- die alte Direktzuordnung wird erst nach erfolgreichem Speichern entfernt; bei Speicherfehler wird der Ausgangszustand wiederhergestellt;
- der erste reale Durchlauf wurde mit einer Titelzuordnung und einer neu angelegten Galerie erfolgreich auf dem Android-Gerät getestet; anschließend wurden alle realen Fälle einzeln kontrolliert über denselben Schreibweg abgeschlossen.

## Titel -- Etappe 5a funktional stabil, Beitragskarten gerätetest-bestätigt

Hierarchie: **Titel → Beitrag → Galerie/Video**.

Vorhandene Titel-Tabs bleiben fachlich bestätigt: erste Ebene z. B. `Coed`, `Cyber Girl`, `Playmate`, `SE Model`; zweite Ebene z. B. `of the Week`, `of the Month`, `of the Year`.

Titelüberschrift z. B. `Cyber Girl of the Week` / `3. Woche Juni 2001`; kleiner Pokal links, Modelname nicht in der Überschrift. `＋ Beitrag hinzufügen` steht oberhalb der Beiträge. Beiträge werden nach exakter Modelkombination gruppiert. Die zentrierte Gruppenüberschrift zeigt jedes Model ohne Trennzeichen in einer eigenen Zeile; die Karte wiederholt die Models nicht. In der Karte bleibt nur der individuelle Name beziehungsweise bei mehreren Beiträgen derselben Kombination die Nummer; die Medienanzahl bleibt sichtbar. Direkte Galerie-/Video-Sprungbuttons werden nicht angezeigt. `Lösen` entfernt nur Beitrag ↔ Titel. Gerätetest bestätigt.

Bei Galerie/Video → Beitrag wird zusätzlich der Titelkontext angezeigt. Alte direkte Titel→Shooting-Verknüpfungen werden getrennt als `Alte Direktzuordnungen` / `Umstellung erforderlich` angezeigt und können einzeln kontrolliert in echte Beiträge überführt werden.

Aktueller visueller Stand in Commit `8e627b13187d9f317634b2b7e6178883496f7ce0`:
- der kompakte auberginefarbene Titelkopf mit mittiger Titel-/Zeitraumdarstellung sowie `Bearbeiten` und quadratischem `×` ist gerätetest-bestätigt;
- `＋ Beitrag hinzufügen` entspricht nun optisch dem bestätigten Rubriken-Button und ist gerätetest-bestätigt;
- die echte Titel-Beitragskarte entspricht optisch der bestätigten Rubrik-Beitragskarte und ist auf dem Android-Gerät bestätigt;
- Medienvorschau und Medienanzahl bleiben sichtbar; die überflüssigen direkten Galerie-/Video-Sprungbuttons wurden wie bei Rubriken entfernt, ohne Beziehungen oder Medien zu verändern;
- `Bearbeiten` und `Lösen` bleiben die fachlichen Kartenaktionen;
- der frühere sichtbare Legacy-Bereich ist nun ein eindeutig gekennzeichneter Migrationsbereich; `Prüfen` öffnet das Shooting und `In Beitrag überführen` startet die kontrollierte Einzelmigration;
- eine reale Titel-Altzuordnung wurde erfolgreich in einen echten Beitrag mit einer Galerie überführt; anschließend war genau diese Direktzuordnung entfernt;
- die Galerie enthielt beim Test noch keine Fotos und zeigte deshalb fachlich korrekt `1 Galerie · 0 Videos` am Beitrag sowie `0 Fotos` an der Galerie.
- Titel-Fachlogik, Beziehungen und Schema wurden nicht verändert.

## Titelhierarchien -- vorerst fachlich geklärt

Für den aktuellen Ausbau ist keine zusätzliche gespeicherte Week→Month→Year-Verknüpfung nötig. Die vorhandenen Felder für Titelklasse, Ebene und konkreten Zeitraum reichen zunächst aus.

Bekannte Hierarchien:
- Coed: `of the Week → of the Month`
- Cyber Girl: `of the Week → of the Month → of the Year`
- Special Editions Model: `of the Year`

Keine automatische Beziehung nur aus Datum und kein automatisches `Cyber Girl = Cyber Club`. Spätere optionale Funktion: eigene Model-Seite `Titelhistorie`, abgeleitet aus tatsächlich vorhandenen Titeln/Beiträgen.

## Print -- Etappe 6a stabil

Fachliche Grundhierarchie: **Reihe → Ausgabe**.

Referenzfall:
- Archivbereich: `Special Editions`
- Reihe: `Girlfriends`
- Ausgabe: `Nr. 5`
- Zeitraum: `Juli/August 2002`
- Cover-Models: `Candice Michelle + Harmony Guffey`
- physischer Status: `Bestellt`

`Nr. 5` ist die Ausgabennummer innerhalb der Printreihe und nicht die Beitragsnummerierung.

### Reihen

- eigene technische Objekte `printSeries`;
- `＋ Reihe` legt eine Reihe mit bewusst gewähltem Archivbereich an;
- `＋ Ausgabe` innerhalb der Reihe legt eine konkrete Ausgabe an;
- Bereichsfilter zeigt passende Reihen/Ausgaben;
- leere Reihen können gelöscht werden;
- Reihe mit zugeordneten Ausgaben ist gegen Löschen geschützt;
- Legacy-Ausgaben mit altem Reihen-Text bleiben sichtbar/übernehmbar; keine automatische Migration.

### Ausgaben

Technischer Typ bleibt vorerst `publication`. Grunddaten: Reihe, Ausgabennummer, Zeitraum, Archivbereich, Cover-Models, Cover-Fotograf(en), physischer Bestandsstatus (`Nicht vorhanden`, `Bestellt`, `Im Bestand`).

Cover-Models sind Metadaten der Ausgabe und erzeugen keinen Beitrag bzw. keinen Nachweis für einen Inhalt im Heft. Verwaltungsdarstellung: Reihe als übergeordneter Kopf; Ausgabennummer und Zeitraum in einer Zeile. Mehrmonatige Zeiträume werden in der Verwaltung platzsparend angezeigt, z. B. `Jul./Aug. 2002`, ohne die gespeicherten Grunddaten zu verändern.

Cover-Fotograf(en) werden als eigene optionale ID-Liste direkt an der Ausgabe gespeichert. Sie erscheinen auf Ausgabekarte und Detailansicht als `Cover-Foto: …`, sind über die Verwaltungssuche auffindbar und werden weder in allgemeine Credits geschrieben noch auf Artikel oder Shootings übertragen. Anlegen, Bearbeiten, erneutes Öffnen, Anzeige und Suche sind auf dem Android-Gerät bestätigt.

### Cover und PDF

Cover und PDF werden über die normale Medienverwaltung zugeordnet:
- Foto → `Als Cover zuordnen` → konkrete Ausgabe;
- PDF → `Als PDF zuordnen` → konkrete Ausgabe;
- vorhandenes Cover/PDF kann nach Rückfrage ersetzt werden;
- `Cover lösen` / `PDF lösen` entfernt nur die Zuordnung; Medium bleibt erhalten;
- Löschen des Mediums entfernt die Print-Verknüpfung;
- alte spezielle Cover-/PDF-Speicherung bleibt als Fallback lesbar.

Zuordnen, Ersetzen und Lösen sind gerätetest-bestätigt.

### Print-Detailansicht

Antippen einer Ausgabe öffnet die Detailansicht mit vorhandenen Rubrik-/Printbeziehungen sowie dem neuen Artikelbereich. Der aktuelle Stand ist auf dem Android-Gerät bestätigt:
- die Reihenansicht bleibt ruhig und zeigt ausschließlich die kompakten Ausgaben untereinander;
- Artikel werden nicht mehr direkt unter der Ausgabekarte aufgefächert, sondern ausschließlich in der geöffneten Ausgabedetailansicht;
- die sichtbare Aktion heißt im Printkontext `＋ Artikel hinzufügen`; technisch bleibt das Artikelobjekt vorerst `release`;
- `Bearbeiten` und `Lösen` stehen am Artikel zur Verfügung; `Lösen` entfernt nur Artikel ↔ Ausgabe und erhält Artikel, Galerien und Videos;
- der Artikeleditor zeigt die konkrete Printausgabe;
- saubere Printartikel besitzen keine zusätzliche Rubrik-/Titelwahl mehr, da die Ausgabe ihr eindeutiger Veröffentlichungskontext ist;
- vorhandene ältere Zusatzverknüpfungen werden nicht automatisch gelöscht: Nur in diesem Fall erscheint einmalig ein gekennzeichneter Bereinigungsbereich, über den bewusst `Keine Zuordnung` gewählt werden kann; die Printzuordnung bleibt dabei erhalten;
- Seiten/Fundstelle, ausdrücklich gespeicherte Models und ein deutscher Erklärungstext können beim Anlegen und Bearbeiten erfasst werden und bleiben vollständig vorausgewählt;
- jeder Artikel kann genau einem vorhandenen Shooting zugeordnet werden; angeboten werden nur Shootings, die alle ausdrücklich gewählten Artikel-Models enthalten;
- einzelne Fotos und Galerien werden Artikeln bewusst nicht direkt zugeordnet;
- die feste 2:3-Vorschau sowie Fotograf(en), Ort und Entstehungsdatum werden ausschließlich aus dem zugeordneten Shooting abgeleitet;
- die Artikelkarte zeigt die Seiten separat und darunter die kompakten Shootingdaten, z. B. `📷 Mizuno · Los Angeles` sowie `Shooting • Nr. 1 · 1995 (?)`;
- der deutsche Erklärungstext ist standardmäßig auf vier Zeilen begrenzt und lässt sich durch Antippen vollständig ein- und wieder ausklappen;
- Galerie-/Videozahlen werden im Printartikel nicht angezeigt;
- Printartikel und Printausgaben besitzen keine eigene Recherchemarkierung mehr; der Arbeitsbedarf wird zentral über `Shootings → Ohne Medien` ermittelt;
- vorhandene ältere Artikel-Metadaten für Fotograf, Ort und Entstehungsjahr werden nicht automatisch in Shootings übertragen; automatische Mehrfachnutzung oder Datenüberschreibung findet nicht statt;
- beim erneuten Speichern eines Artikels werden noch vorhandene direkte Foto-/Galeriezuordnungen am Artikel entfernt, die Mediendateien selbst bleiben erhalten;
- Cover/PDF, Reihenlogik, Bestand und vorhandene Beziehungen blieben unverändert;
- kein Schema-Bump und keine automatische Migration.
- die redundante Ausgabenüberschrift oberhalb des Covers wurde entfernt, weil Ausgabennummer und Zeitraum bereits auf der Ausgabekarte sichtbar sind;
- Cover und Artikel verwenden dasselbe zweispaltige Kartenraster mit gleich großer 2:3-Vorschau;
- Antippen des Covers öffnet es in der vorhandenen Fullscreen-Fotoansicht;
- Cover-Models und Cover-Fotografen erscheinen zentriert, ohne Trennzeichen und bei mehreren Namen jeweils untereinander;
- Artikel zeigen ebenfalls Models und Fotografen untereinander; dazwischen stehen nur der Seitenbereich und – ausschließlich bei mehreren Shootings derselben exakten Modelkombination – `Nr. 1`, `Nr. 2`, ...;
- die auf vier Zeilen begrenzte und aufklappbare Kurzinfo sowie `Bearbeiten` und `Lösen` bleiben erhalten.

### Print-Design -- vollständig gerätetest-bestätigt

Der Print/Reihen-Bereich bleibt die bestätigte Referenz für Ausgabekarten:
- Ausgabe als innere Karte in sehr hellem Aubergine;
- 2:3-Cover links mit Rundungen an allen vier Ecken;
- Ausgabennummer links und Zeitraum rechts in einer Zeile;
- `＋ Ausgabe`, `×`, `Bearbeiten` und `Lösen` bilden eine gemeinsame Buttonfamilie;
- `Lösen` trennt die Ausgabe von der Reihe, ohne die Ausgabe oder ihre Medien zu löschen.
- Nur Ausgabennummer und kompakter Zeitraum behalten ihre links/rechts angeordnete gemeinsame Zeile. Archivbereich, Cover-Models, Cover-Fotografen, Bestands-/PDF-Kennzeichen und Aktionen sind horizontal zentriert.
- Mehrere Cover-Models und Cover-Fotografen stehen ohne Trennzeichen jeweils untereinander; der bisherige dezente graue Schriftstil der Ausgabekarte bleibt erhalten.

Der finale Buttonstandard wurde auf dem Android-Gerät ausdrücklich bestätigt.

Der Print-Reihenkopf verwendet nun direkt dieselbe bestätigte Struktur und Designklasse wie der Rubrikkopf:
- gleich kompakte Kopfzeile mit Symbol, mittig angeordnetem Reihennamen samt Auswahlpfeil, `Bearbeiten` und quadratischem `×`;
- `＋ Ausgabe hinzufügen` entspricht optisch `＋ Beitrag hinzufügen`;
- Reihenwahl und Reihenbearbeitung funktionieren weiterhin;
- die bestätigten Print-Ausgabekarten und die Print-Fachlogik blieben unverändert.

Diese Angleichung wurde auf dem Android-Gerät vollständig bestätigt.

## Verwaltung -- aktueller UI-Stand

- Model-Filter ganz oben; mehrere Models können nacheinander ausgewählt und als einzeln entfernbare Chips angezeigt werden.
- Mehrfachauswahl verwendet eine echte UND-Verknüpfung: Ein gemeinsames Shooting beziehungsweise ein gemeinsamer Beitrag muss alle gewählten Models enthalten; getrennte Einzelvorkommen gelten nicht als gemeinsamer Treffer.
- Die UND-Filterung gilt für Print, Titel, Rubriken, Medien, Shootings und Import einschließlich ihrer inneren Karten und Container.
- Model-Mehrfachfilter, Suche, Archivbereich und `Shootings → Ohne Medien` bleiben miteinander kombinierbar. Auswahl, Entfernen und Ergebnisfilterung sind auf dem Android-Gerät bestätigt.
- Die Suchfelder der Verwaltungsbereiche behalten während der Eingabe dasselbe aktive Eingabefeld; nur die Ergebnisliste wird neu aufgebaut. Dadurch bleiben Android-Tastatur und Cursor beim Tippen stabil. Für Print, Titel, Rubriken, Medien, Shootings und Import gerätetest-bestätigt.
- Archivbereich darunter als Auswahlfeld.
- Haupttabs horizontal: `Print`, `Titel`, `Rubriken`, `Medien`, `Shootings`, `Import`.
- Der Haupttab `Medien` zeigt oben die feste Bereichsüberschrift und darunter den auberginefarbenen Auswahlkopf `Galerien` / `Videos`; `Import` bleibt fachlich und funktional getrennt. Diese Struktur ist gerätetest-bestätigt.
- Tabstreifen ist auf den Verwaltungscontainer begrenzt.
- Printbereich heißt innen `Reihen`.
- Vorschaubilder in den bearbeiteten Verwaltungskarten haben Rundungen an allen vier Ecken.
- Print-Ausgabekarten und Rubrik-Beitragskarten folgen inzwischen derselben Grundsprache.
- Print- und Rubrikkopf sowie ihre Hinzufügen-Buttons sind nun optisch identisch und gerätetest-bestätigt.
- Rubriken sind nach dem Feinschliff gerätetest-bestätigt.
- Titel ist funktional stabil. Titelkopf, `＋ Beitrag hinzufügen`, echte Beitragskarten und die als Migrationsfälle gekennzeichneten Shootingkarten sind visuell angeglichen und gerätetest-bestätigt.
- Shooting-Haupttab und der visuelle Galerie-/Video-Zuordnungswähler `Shooting | Beitrag` sind gerätetest-bestätigt.
- Rubriken und Titel trennen echte Beiträge jetzt sichtbar von alten Direktzuordnungen. Die kontrollierte Einzelmigration und der ergänzte Importweg `Zugeordnet → Galerie zuordnen` sind gerätetest-bestätigt.
- `Rubriken → Nicht zugeordnet` ist jetzt ein präziser Arbeitsbereich: Beiträge benötigen dort das vollständige Fehlen von Rubrik, Titel und Printausgabe; Galerien/Videos werden separat nur ohne Beitrag gezählt.
- Beide Gruppen zeigen eigene Anzahlen und besitzen manuelle Löschaktionen. Beim Löschen eines Beitrags bleiben Galerien, Videos und Mediendateien erhalten und werden lediglich wieder als unzugeordnet sichtbar. Anzeige, Sicherheitsabfrage und Löschung wurden auf dem Android-Gerät bestätigt.
- Eigenständige Beiträge können unter `Nicht zugeordnet` direkt angelegt werden. Die reguläre Medien→Beitrag-Zuordnung bündelt anschließend auch mehrere Videos zu einem nachvollziehbaren Beitrag, ohne eine künstliche Rubrik zu erzeugen.
- Noch nicht überführte ehemalige Individuals erscheinen dort shootingweise als `Bisherige Individuals · Umstellung erforderlich`. `Prüfen` öffnet das Shooting; `In Beitrag überführen` bietet ausschließlich seine noch freien Galerien/Videos an und wählt sie kontrollierbar voraus.
- Beim Speichern wird nur der fehlende kontextlose Beitrag ergänzt. Shooting, Galerie, Video und Mediendateien bleiben unverändert; bereits einem Beitrag zugeordnete Werke werden ausgeschlossen. Ein leerer Beitrag ohne ausgewähltes Werk wird verhindert.
- Ein individueller Name ist auch für eigenständige Beiträge optional. Ein einzelner unbenannter Beitrag derselben Modelkombination bleibt ohne Nummer; mehrere unbenannte Beiträge erhalten automatisch `Nr. 1`, `Nr. 2`, ... .
- Rubrik-, Titel- und eigenständige Beitragskarten zeigen `Fotos · Videos`; reine Videobeiträge besitzen eine 2:3-Videovorschau. Shootingkarten wählen das erste natürlich sortierte Hochformatfoto auch dann, wenn die Datei nur über `Foto → Galerie → Shooting` indirekt verbunden ist.
- Rubrikbeiträge sind nach Model beziehungsweise exakter Modelkombination gruppiert; die Karte wiederholt den Modelnamen nicht. Die vorhandene Regel „ein Beitrag ohne Nummer, mehrere Beiträge als Nr. 1, Nr. 2, ...“ bleibt bestehen.
- Die Überführung steht bei `100 %` (`132 von 132`); es bestehen keine alten Direktzuordnungen oder bisherigen Individuals mehr. Der temporäre Fortschrittsblock wird deshalb nicht mehr angezeigt.
- Der Medien-Tab verwendet indizierte Beziehungen und pro Datenstand zwischengespeicherte Werkberechnungen. Die zuvor mit wachsendem Archiv auftretende Verzögerung ist auf dem Android-Gerät behoben.
- Titel, Rubriken, Medien und Shootings verwenden dieselbe zweistufige Modeldarstellung: exakte Modelkombination als zentrierte Gruppenüberschrift, darunter die zugehörigen Karten. Vor- und Nachnamen bleiben zusammen; mehrere Models stehen ohne Trennzeichen untereinander.
- Karten zeigen eine vorhandene individuelle Bezeichnung oder – bei mehreren Objekten derselben Modelkombination – die erforderliche Nummer sowie die Medienanzahl. Bei genau einem unbenannten Objekt entfällt die Nummer weiterhin.
- Die Fotoansicht ist in diesen Verwaltungsbereichen vereinheitlicht: Eine 2:3-Vorschau öffnet eine reine, natürlich sortierte Fotokarte ohne redundante Bezeichnung und Medienanzahl; einzelne Fotos wechseln von dort in die Fullscreenansicht. Videos erscheinen ausschließlich als separate runde ▶︎-Aktionen und nicht in der Fotokarte.
- Der Printbereich ist ebenfalls abschließend angeglichen: zentrierte Ausgabemetadaten, gestapelte Model-/Fotografennamen sowie ein einheitliches Cover-/Artikelraster in der Detailansicht. Dieser Stand ist gerätetest-bestätigt.

## Übersicht -- auf die neue Beitragslogik umgebaut und gerätetest-bestätigt

- Die Hauptbereiche der Übersicht sind `Models`, `Titel`, `Rubriken` und `Print`; der frühere sichtbare Bereich `Individuals` ist entfernt.
- `Models` bleibt die fachliche Grundansicht und wird auch bei aktiver Filterung immer als Bereich angeboten. Innerhalb der Ansicht erscheinen nur die Models, die der aktuellen Filterauswahl entsprechen.
- Titel, Rubriken und Printausgaben werden ausschließlich aus den bestätigten Beziehungen `Veröffentlichungskontext → Beitrag → Galerie/Video → Shooting` abgeleitet. Frühere direkte Shooting-Zuordnungen und die alte Individuals-Logik werden nicht erneut als Übersichtsdaten verwendet.
- Titel- und Rubrikenansicht übernehmen die bestätigte Karten- und Modelgruppierung aus der Verwaltung, sind jedoch reine Leseansichten ohne Bearbeiten-, Lösen-, Löschen- oder Hinzufügen-Aktionen.
- Kontextlose Beiträge erscheinen unter `Rubriken → Nicht zugeordnet`; im Modelprofil werden dort ausschließlich die zum geöffneten Model gehörenden Beiträge gezeigt. Der virtuelle Bereich wird nur eingeblendet, wenn passende Beiträge existieren.
- Beitragsvorschauen öffnen weiterhin die reine Fotokarte beziehungsweise einzelne Videos über ihre separaten ▶︎-Aktionen.
- Die Printübersicht zeigt nur tatsächlich vorhandene Reihen und Ausgaben. Leere Reihen werden nicht ausgegeben; Ausgabekarten und die geöffnete Detailansicht sind read-only, während Cover, Artikelvorschauen, Galerien und Videos weiterhin geöffnet werden können.
- Der gemeinsame Archivfilter lässt sich auf Android zuverlässig über `Filter anwenden` bestätigen und schließt anschließend den Filterdialog.
- Freitext wird kontextgenau ausgewertet: Eine Rubrik wie `Busty Babes` zeigt nur die zugehörigen Models und ausschließlich Beiträge dieser Rubrik; fachlich fremde Titel, Rubriken und Printausgaben desselben Models werden nicht mit ausgegeben.
- `Models` bleibt im Navigationsstreifen immer sichtbar. `Titel`, `Rubriken` und `Print` erscheinen bei aktiver Filterung nur, wenn der jeweilige Bereich eigene Treffer enthält; fällt der aktuell geöffnete Bereich weg, wechselt die Übersicht automatisch in einen weiterhin passenden Bereich.
- Die Kombination aus Model-Grundansicht, dynamischer Bereichsauswahl und kontextgenauer Filterung ist auf dem Android-Gerät bestätigt.

## Weitere stabile Funktionen

SAF-Restore; permanente Signierung/Update-Installation; Foto-Pinch-Zoom; Video-Wiedergabe; Models, Titel, Rubriken, Shootings, Galerien, Videos, Beiträge, Medienverwaltung; Archivfilter/Suche/Bewertung/Profilbildfilter; Research mit `careerFacts`, `bioFacts`, `archiveFacts`, Korrekturlogik, Profilfakten, Bio-Generator, Import und Erschließungsgrad.

Research-Löschschutz implementiert, separater Gerätetest noch nicht dokumentiert.

## Risiken / offene Punkte

- Research-Löschschutz separat noch nicht gerätetest-dokumentiert.
- Die automatische 2:3-Videovorschau bleibt ein lokaler heuristischer Best-Effort-Ansatz. Schwierige Videos werden über die inzwischen bestätigte manuelle Aktion `Vorschau festlegen` korrigiert; eine aggressivere Automatik ist nicht vorgesehen.
- Die kompakte metrische Maßdarstellung und die lokale Analysegrundlage sind gerätetest-bestätigt. Die eigentliche Skalierung in Zentimeter und die daraus folgende Plausibilitätsprüfung vorhandener Werte sind noch offen.
- Auch mit 96 Fotos bleiben Körperumfänge aus zweidimensionalen Bildern Schätzbereiche. Perspektive, Pose, Kleidung, Verdeckung und Objektivwirkung müssen als Unsicherheit berücksichtigt werden; keine scheinexakten Körpermaße oder Gewichte ausgeben.
- Die Perspektivklassifikation und Körperpunkte stammen aus lokaler Heuristik beziehungsweise ML Kit und können einzelne Fotos falsch einordnen. Deshalb bleiben robuste Ausreißerbehandlung und manuelle Bestätigung verbindlich.
- Der reale Tahlia-Test zeigt, dass die Heuristik auch eine ganze Galerie ohne frontale Treffer einordnen kann, obwohl visuell frontale beziehungsweise nahezu frontale Fotos vorhanden sind. Quellenrollen und spätere Messrollen dürfen deshalb nie allein aus der automatischen Perspektive abgeleitet werden.
- Bildorientierung und Körperhaltung dürfen nicht verwechselt werden: liegende, kniende, vorgebeugte, verdrehte und rückseitige Posen können trotz automatischer Kennzeichnung `frontal` oder `seitlich` für eine andere Messrolle geeignet oder ungeeignet sein.
- Brustbreite beziehungsweise Brustumfang ist wegen Kleidung, Armen, Dekolleté und unterbrochener Vorderkontur besonders fehleranfällig. Nahaufnahmen dürfen nur über stabile Vergleichsketten skaliert und nicht isoliert vermessen werden.
- Ober- und Unterbrust benötigen getrennte Foto- und Messlinien. BH, Kleidung, Stützwirkung und weiches Gewebe können beide Bereiche unterschiedlich verändern; eine Cupgröße darf nur als systemabhängige Ableitung aus bestätigten Bereichen entstehen.
- Neue Messfoto-Beurteilungen werden shootingweise gespeichert. Die frühere modellweite Auswahl bleibt nur als Altbestand lesbar und darf für Models mit mehreren Körperständen nicht als gemeinsame Messgrundlage verwendet werden. Shootings werden erst nach Einzelprüfung bewusst zu benennbaren Messgruppen beziehungsweise Körperständen zusammengeführt.
- Video-Frames derselben zusammenhängenden Sequenz sind keine voneinander unabhängigen Quellen. Viele ähnliche Frames erhöhen nicht künstlich die Sicherheit; Video dient vor allem zur räumlichen Ergänzung, Bewegungsbeobachtung und Auswahl weniger belastbarer Referenzzeitpunkte.
- Die aktuelle Video-Vorauswahl bewertet Ganzkörpererkennbarkeit und Gesamthaltung noch zu grob. Vor weiterer manueller Zuordnung muss sie starke Ausschnitte, zeitlich nahezu identische Frames und maßbezogen ungeeignete Körperhaltungen besser erkennen beziehungsweise gruppieren; ein einzelnes globales Haltungsurteil darf nicht alle vier Maße sperren.
- Sichtbare Endpunkte sind notwendig, aber nicht allein ausreichend. Pose, Belastung, Perspektive und Objektivwirkung können eine klar sichtbare Linie trotzdem verformen. Solche Quellen bleiben als korrigierbare Linie oder Vergleich erhalten und werden erst nach Quercheck direkt verwendet oder verworfen.
- Der spätere Normalbetrieb darf keine vollständige manuelle Sichtung jeder Galerie und jedes Videos verlangen. Die App muss eindeutige Fälle vorsortieren, wenige geeignete Quellen vorschlagen und dem Benutzer primär Gruppierungs-, Plausibilitäts- und Ausnahmeentscheidungen vorlegen.
- Die Analyse bewahrt Originalangaben. Spätere Ergebnisse erscheinen ausschließlich als nachvollziehbare Bereiche mit Unsicherheit; Profiländerungen erfolgen nur nach ausdrücklicher manueller Bestätigung.
- Die erstmalige automatische Analyse benötigt pro reinem Videoinhalt kurzzeitig mehr Rechenleistung; anschließend wird ausschließlich die gespeicherte Vorschau verwendet. Akkuverhalten bei normaler Nutzung weiter beobachten.
- Print besitzt die gerätetest-bestätigte Grundstruktur **Ausgabe → Artikel → Shooting** einschließlich der fachlichen Artikeldaten und unabhängiger Cover-Fotografen.
- Der Umbau der Übersicht auf die neue Beitrags-, Print- und Bereichsstruktur ist abgeschlossen und gerätetest-bestätigt.
- Der während der intensiven Migration beobachtete hohe Akkuverbrauch ist technisch durch Lazy Loading, Abbruch nicht mehr benötigter Vorschauen und die neuen Berechnungsindizes adressiert. Nach abgeschlossener Migration hat sich der Akkuverbrauch bei normaler Nutzung wieder normalisiert.
- ältere 3e-Werknummerierung technisch vorhanden.
- Play-Protect-Vorfall aus 3g nicht als Source-Code-Kausalität behaupten. Play Protect nicht deaktivieren; APK nur als Update.

## Verworfene Ansätze

Nicht ohne neuen ausdrücklichen Plan wieder einführen:
- `Veröffentlichung` als sichtbarer Hauptbereich;
- 4b mit separat zu erstellender Veröffentlichung;
- sichtbares Zusammenführen von Rubrik/Titel/Printausgabe;
- `Individual` als separater fachlicher Haupttyp;
- synthetische Rubrik `Nicht zugeordnet`;
- künstliche Datums-/Ortsangaben zur Shooting-Unterscheidung;
- Model-Filter als Beitragsidentität;
- Galerie-/Video-Nummer als sichtbare Veröffentlichungsidentität;
- Cover/PDF als eigener Datei-Upload direkt im Printformular.
- direkte Foto- oder Galeriezuordnung am Printartikel; Artikel referenzieren ausschließlich ein Shooting.
- eigene Recherchemarkierungen an Printartikeln und Printausgaben; Recherchebedarf wird über Shootings ohne Medien sichtbar.
- automatische direkte Umfangsberechnung aus frontaler und seitlicher Silhouettenbreite per Ellipsenformel; die realen Tests lieferten trotz Korrekturen unplausible Werte deutlich über dem sinnvollen Messbereich.
- Ganzkörperfotos als zwingende Voraussetzung für jede Teilmessung; gute Oberkörper- und Nahaufnahmen werden stattdessen über gemeinsame Vergleichsgeometrien mit Torso- und Ganzkörperankern verbunden.
- ungeprüfte Skalierung jedes einzelnen Fotos unmittelbar über die Körpergröße; zuerst müssen stabile dimensionslose Vergleichsketten und Ausreißer bestimmt werden.
- gemeinsame Maßauswertung aller Shootings eines Models; bei erkennbar unterschiedlichen Körperständen entstünde ein fachlich falscher Mittelwert.
- automatische Bindung `frontal = Breite` und `seitlich = Tiefe` ohne Korrektur von Ansicht und Haltung.
- sichtbare unsichere Bereiche und Möglichkeitsformulierungen im kompakten Modelprofil; Unsicherheiten bleiben intern, sichtbare Werte werden ausdrücklich bestätigt.

## Historischer nächster Schritt vor dem 3D-Pilot

**Verwaltung, Datenüberführung, Leistungsoptimierung, Übersicht, manuelle Videovorschau, kompakte Maßdarstellung, lokale Foto-/Videoanalyse, shootingweise Quellenbilanz, zweistufige Fotoquellen-Bestätigung und die technische Bereitstellung feingescannter Videoframes sind auf dem Android-Gerät bestätigt. Tiffany Ryans 96 Fotos bilden mit 94 vernetzten Fotos eine stabile Foto-Testgrundlage. Tahlia Paris Shooting Nr. 1 bestätigt zusätzlich lokalen Video-Grobscan, gezielte Feinscans, getrennte Foto-/Videoquellen sowie temporär erzeugte Vorschauen von acht Videokandidaten. Noch wurde kein Videoframe als Messquelle gespeichert.**

Der folgende Arbeitsblock ist mit der oben beschriebenen Ersatzdatei vorbereitet und benötigt noch Upload und Gerätetest: Die bisher pauschalen Direktquellen-Sperren durch eine maßbezogene Bewertung ersetzen. Je Oberbrust, Unterbrust, Taille und Hüfte werden sichtbare Endpunkte, Messlinienart und Haltungseinfluss getrennt erfasst. Rückansichten sowie sitzende oder kniende Posen bleiben nutzbar, wenn die betreffende Linie erkennbar ist; leichte Schrägstellung, Streckung, Stauchung oder Beugung führen zunächst zu einer korrigierbaren Quelle statt zum automatischen Ausschluss. Die Video-Vorauswahl muss zugleich starke Ausschnitte und redundante Frames zurückstellen und pro Sequenz nur wenige fachlich unterschiedliche Kandidaten anbieten.

Anschließend wird Tahlia Paris Shooting Nr. 1 mit wenigen bewusst bestätigten Foto- und Videoquellen ergänzt. Haltungseinflüsse werden über neutrale und beeinflusste Fotos beziehungsweise benachbarte Videoframes desselben Körperstands quergeprüft; es werden keine pauschalen Korrekturprozente angenommen. Aus den bestätigten Quellen entsteht zunächst ausschließlich eine dimensionslose Shooting-Signatur, noch keine Zentimeterwerte.

Danach werden weitere Tahlia-Shootings einzeln analysiert und ihre Shooting-Signaturen paarweise als `wahrscheinlich gleicher Körperstand`, `wahrscheinlich unterschiedlicher Körperstand` oder `unklar` vorsortiert. Der Benutzer bestätigt `zusammenführen`, `getrennt halten` oder `vorläufig unklar`. Erst innerhalb bestätigter Körperstände folgt die Kalibrierung über Tahlia Paris' bekannte Körpergröße 5′4″ beziehungsweise intern 162,6 cm, anschließend die Plausibilitätsprüfung vorhandener Maße. Korrekturen werden nur vorgeschlagen, wenn sie auf belastbarer Grundlage plausibler erscheinen; bis dahin keine sichtbare Zentimeter- oder Cupschätzung und keine automatische Profiländerung.

