# Umbau-Stand: Frontend-Redesign TravelMate

**Stand:** 26.11.2026
**Erster Sicherungspunkt:** Branch `sicherung-2026-08-09-2052` auf `main`

Diese Datei ist die Uebergabe fuer die naechste Sitzung. Sie enthaelt
bewusst **keine** echten Reisedaten, nur Entscheide und offene Punkte.

---

## Offen, Stand 26.11.2026

Diese Liste ersetzt die verstreuten Abschnitte «Offen» weiter unten.
Was dort steht und hier fehlt, ist erledigt oder gestrichen.

Gemessen am 26.11.2026: `tests/kern.test.js` 115 bestanden,
`tests/e2e.test.js` 145 bestanden, `.pruefung-sw.js` 17 bestanden.
Bei 320, 360 und 390 px kein seitlicher Ueberlauf auf allen sechs
Reitern, Reiterknoepfe 53, 59 und 64 px breit. Lesbarkeit am Geraet
ist nicht gemessen.

### Am Handy pruefen, vor der Abreise

1. Einmal mit WLAN oeffnen und ein Foto lesen lassen. Die
   Texterkennung laedt dabei einmalig rund 8 MB, erst danach geht
   sie offline.
2. Texterkennung mit echten Fotos und bunten App-Screenshots: Tempo
   und Trefferquote.
3. Teilen-Menue von Android (installierte App, Datei und Link aus
   Mail oder Galerie).
4. Screenshot aus der Zwischenablage in «Reise planen» einfuegen.
5. Reisebericht ueber den Druckdialog als PDF speichern.
6. DeepL: ist Thai auf Webseite oder App waehlbar? Falls ja, in
   `SPRACHEN` bei `TH` den dritten Wert auf `th` setzen.
7. Datenpflege «erst im November»: Transfers mit Zeiten, Koordinaten
   und Nummern der Unterkuenfte. Echte Reisedaten, nur in der App
   pflegen, nicht ueber Claude.

### Funktionsluecken, gebaut wird nur auf Entscheid

1. Titel und Zeitraum einer Reise lassen sich nicht von Hand setzen.
   Eine neue Reise hat weder Start noch Ende, bis Buchungen erfasst
   sind.
2. Eine Reise im Archiv laesst sich nicht endgueltig loeschen.
3. Hotelfotos werden nicht mitarchiviert. Sie liegen nach Hotelname in
   eigener Ablage. Vermutung, nicht geprueft: eine spaetere Reise mit
   gleichem Hotelnamen zeigt das alte Foto.
4. Zuordnung im Dokumente-Plus braucht Buchungsnummer, Flugnummer mit
   Datum oder Namen. Ein Foto ohne diese Angaben bekommt keinen
   Vorschlag.
5. Texterkennung liest keine thailaendische Schrift. Thai-Sprachdaten
   unter `vendor/ocr/` brauchen zuerst eine Aenderung in CLAUDE.md.
6. Kursdienst fuehrt rund 30 Waehrungen. Dong, Kip, Riel und Rupien
   nur mit eigenem Kurs. Bleibt so, ein dritter Host ist
   ausgeschlossen.
7. Laender mit mehreren Zeitzonen: die Zeit stimmt nur ueber den
   Ankunftsflughafen.
8. `Kern.zoneAmTag` ist ungenutzt, aber getestet. Bleibt fuer den
   Fall, dass die Uhren zurueckkommen.

Empfehlung vom 26.11.2026: Punkte 1 bis 3 erst nach der Reise bauen.
Die laufende Reise braucht keinen davon.

### Behoben am 26.11.2026

`.gitignore` deckte die Sicherungen der App nicht ab:
`reiseplan-sicherung-*.json`, `ausgaben-sicherung-*.json`,
`dokumente-sicherung-*.json` und `reisekosten-*.csv`. Jetzt
ausgeschlossen.

### Umbau vom 30.11.2026: Reiseplan, Transport, Budget aus Kontostand

Branch `claude/friendly-davinci-8gqzjq`. Kein Pull Request ohne Auftrag.

| # | Entscheid | Begruendung |
|---|---|---|
| 35 | **Keine Karte «Buchungen» mehr im Reiseplan.** Buchungen stehen unter Dokumente in ihrer Kachel, mit «Buchung ansehen und bearbeiten» | Wunsch Lio. Der Reiseplan ist der Plan. Die Buchungen standen ohnehin schon in den Kacheln, die Karte war doppelt |
| 36 | **Leere Tage stehen nicht in der Ortskarte.** Leer heisst ohne Verbindung, ohne Programm, ohne Hinweis. Ein Hinweis steht mit Text da | Wunsch Lio: das Programm entsteht vor Ort. Eine Station ganz ohne Eintrag zeigt keinen Aufklapp-Pfeil |
| 37 | **Budget aus Kontostand.** Reisekonto plus Reserve, die App rechnet das bis jetzt Bezahlte dazu. Anzeige «ohne Reserve». Gesamtbudget von Hand bleibt moeglich und hebt den Kontostand auf | Ein Kontostand direkt als Budget haette bereits Bezahltes doppelt abgezogen. Wird eine offene Buchung spaeter bezahlt, bleibt Verbleibend gleich |
| 38 | **Transport-Kachel: alle Abfahrten ausser Fluegen nach Datum**, mit Abfahrtsort und Route. Belege ohne Verbindung darunter | Wunsch Lio: die Piers der Reihe nach. Die Orte stehen in den Transfers der Tage, nicht an den Belegen |
| 39 | **Reiter: Heute, Reiseplan, Dokumente, Budget, Translator, Mehr** | Entscheid Lio. Hebt Entscheid 33 auf |
| 40 | **Flugnummer in der Tageszeile des Reiseplans**, etwa «Flug ZB 202 · 11:30» | Wunsch Lio, fuer den Check-in. Aus dem Feld Nummer der Buchung, sonst aus dem Text der Verbindung. Ohne Treffer bleibt sie weg |

**Voraussetzung fuer Entscheid 37:** Was noch vom Konto abgebucht wird,
etwa Hotels, muss in der App als Buchung mit Preis und Zahlung
«offen» stehen. Fehlt ein Preis, ist Verbleibend um diesen Betrag zu
hoch. Ausgaben, die schon vom Konto weg sind, vor dem Eintragen des
Kontostands erfassen, sonst zaehlen sie doppelt.

Tests: Kern 117, Oberflaeche 152. Kein Ueberlauf bei 320, 360 und
390 px auf Reiseplan, Transport, Budget und Budget-Blatt. In einem von
vier Laeufen brach der Oberflaechentest frueh mit einem Klick-Timeout
ab, an einer Stelle, die dieser Umbau nicht beruehrt.

---

**Ab hier Verlauf.** Fuer den aktuellen Stand gilt der Abschnitt oben.

---

## Ausgangslage

Das Aussehen der App gefaellt nicht. Es liegt ein neuer Design-Entwurf
vor, erstellt mit ChatGPT: dunkles Theme, Tuerkis als Primaerfarbe,
vier Tabs (Heute, Reiseplan, Dokumente, Mehr).

Befund nach Pruefung des Codes: Die vorhandene Struktur passt bereits
zum Entwurf. `screenToday`, `screenPlan`, `screenDay`, `screenTickets`,
`screenMap` und `docTiles` existieren. Es ist ein Design-Refresh, kein
Neubau.

---

## Getroffene Entscheide

| # | Entscheid | Begruendung |
|---|---|---|
| 1 | **Neues Design auf bestehende Logik.** Datenschicht, Import, Export, Service Worker und Karte bleiben | Nichts Funktionierendes wegwerfen |
| 2 | **Kartenscreen bleibt** | Fertig, offline, verletzt keine Regel |
| 3 | **Ortsfavoriten "In der Naehe" entfallen** | Google Maps mit Zwischenschritt, hoechster Bauaufwand, schlechteres Ergebnis |
| 4 | **Wetter bleibt, CSP wird gezielt geoeffnet** | Siehe Regelaenderung unten |
| 5 | **Uebersetzer bleibt** (DE-EN, DE-Thai) plus Knopf "In Google Translate oeffnen" fuer den Offline-Fall | Ein eingebauter Uebersetzer kann in einer PWA nicht offline |
| 6 | **Ausgabenrechner bleibt im Werkzeug-Screen**, nicht auf Heute | Ausdruecklicher Wunsch. Gegenmittel: PWA-Schnellzugriff beim langen Druecken aufs App-Icon fuehrt direkt zu "Ausgabe erfassen" |
| 7 | **Dunkles Theme bleibt**, aber mit Kontrastkorrektur | OLED spart Akku. Kleintext 11px auf `#788484` war bei Sonnenlicht unlesbar |
| 8 | **Buchungsnummern und PINs kommen nicht in die Daten** | Vor Ort nicht noetig. Sie stehen auf den hinterlegten Bestaetigungen |
| 9 | **Kein Webfont.** `system-ui` statt Inter | Offline-Betrieb, keine externe Verbindung. Ergibt auf Android Roboto |
| 10 | **Dokumente-Kacheln zweischichtig:** Farbverlauf plus Icon als Grundlage, Bild optional darueber | App funktioniert vollstaendig ohne Bilder, Bilder koennen nachlaufen |

---

## Regelaenderung, noch einzutragen in CLAUDE.md

Die bestehende Regel "CSP nicht aufweichen" wird **praezisiert, nicht
aufgehoben**:

- `connect-src` wird um **genau einen Wetterdienst** erweitert
  (Open-Meteo, kein Schluessel, kein Konto).
- Die uebergebenen Koordinaten werden **auf eine Nachkommastelle
  gerundet**, rund elf Kilometer Unschaerfe. Der Dienst erfaehrt die
  Region, nicht die Unterkunft.
- Alles andere bleibt: `default-src 'none'`, `form-action 'none'`,
  kein Backend, kein Tracking, keine Telemetrie.

**Ohne diese Praezisierung blockiert die Regel beim naechsten Mal genau
das Feature, das bestellt wurde.**

---

## Bereits erledigt

- [x] Sicherungsbranch `sicherung-2026-08-09-2052` angelegt
- [x] `:root`-Variablenblock in `index.html` komplett ersetzt:
      Farbwelt, Akzente nach Bedeutung, Linien, Radien, Abstaende,
      Bedienmasse, Schriftstack. Bestehende Variablennamen beibehalten,
      damit die Aenderung ohne Umbau der 1'300 CSS-Zeilen greift
- [x] Kontrastkorrektur: `--muted` von `#85a09d` auf `#B7C0C0`
      angehoben, `--faint` nur noch fuer Nebensaechliches

---

## Naechste Schritte

- [ ] Typografie-Skala anwenden (Groessen im CSS sind noch die alten)
- [ ] Phosphor-Icons einbinden, Outline, Strichstaerke 1.75
- [ ] Dokumente-Kacheln als Farbverlauf plus Icon
- [ ] CSP fuer den Wetterdienst oeffnen, CLAUDE.md entsprechend anpassen
- [ ] Wetter-Karte mit Zwischenspeicher, Zeitstempel und fest
      eingebauten Klimamittelwerten fuer Dezember und Januar
- [ ] Ausgaben-Block im Werkzeug-Screen, Eingabe in zwei Tipps
- [ ] Export und Import fuer das Zwischenspeichern pruefen und
      verbessern. **Wichtig:** Reisedaten und Ausgaben trennen, damit
      ein Import der Route die erfassten Ausgaben nicht ueberschreibt
- [ ] PWA-Schnellzugriff aufs App-Icon
- [ ] Ortsfavoriten ausbauen

---

## Offene Fragen: am 09.08.2026 geklaert

| Frage | Entscheid |
|---|---|
| **Ausgaben-Kategorien** | **Sechs:** Essen, Transport, Unterkunft, Aktivitaet, Roller, Sonstiges. Transport schluckt Boot, Taxi, Bus und Flug. Begruendung: weniger Pillen heisst schnelleres Tippen, blind bedienbar |
| **Kritischer Reisetag** | **Warnkarte plus Vorabend-Hinweis.** Am Tag selbst eine rote Karte ganz oben auf Heute mit der Abfahrtszeit, am Vorabend zusaetzlich ein Eintrag unter "Nicht vergessen". Keine Push-Benachrichtigung, darauf ist bei Android kein Verlass |
| **Begruessung** | **Ohne Namen**, nur "Guten Morgen". Spart die oberste Zeile fuer das, was zaehlt |
| **Schrift** | **`system-ui`**, ergibt auf Android Roboto. Kein Webfont, nichts das offline fehlen kann. Bereits eingetragen |

**Einzige noch offene Frage:**

**Aussehen des Werkzeug-Screens.** Dafuer existiert kein Entwurf.
Enthaelt: Umrechner, Ausgaben, Uebersetzer, Notfallnummern,
Datensicherung. Bewusst nicht vorbesprochen: Der Vorschlag wird gebaut
und danach am fertigen Bild korrigiert, das ist schneller als darueber
zu reden, ohne ihn zu sehen.

---

## Assets: am 10.08.2026 eingebaut

Quelle war `C:\Users\remar\Desktop\Rreiseapp\Bilder`, alle Bilder
1254 x 1254. Skaliert und komprimiert wurde lokal mit PowerShell und
System.Drawing, **nicht** mit dem Python-Skript aus ChatGPT.

| Datei | Inhalt | Groesse |
|---|---|---|
| `assets/icon-192.png` | App-Icon | 43 KB |
| `assets/icon-512.png` | App-Icon | 317 KB |
| `assets/icon-maskable-512.png` | App-Icon, Android-Maske | 186 KB |
| `assets/hero.jpg` | Bungalow im Breitformat, Heute-Screen | 37 KB |
| `assets/tile-flug.jpg` | Flugzeug, blau | 15 KB |
| `assets/tile-boot.jpg` | Longtail-Boot, tuerkis | 15 KB |
| `assets/tile-hotel.jpg` | Bungalow, warm | 18 KB |
| `assets/tile-pass.jpg` | Reisepass, rotbraun | 13 KB |
| `assets/tile-schutz.jpg` | Schutzschild, violett | 10 KB |

**Zwei Dateien fehlen weiterhin, beide folgenlos:**
`assets/tile-visa.jpg` (Motiv noch nicht erzeugt) und
`assets/tile-default.jpg`. Die App faellt ueber `withAsset()` auf den
Farbverlauf zurueck, und `cache.add()` faengt Fehlschlaege ab.

**Drei Dinge, die beim Einbau aufgefallen sind:**

1. Das Manifest verwies auf **SVG-Data-URIs**. Chrome auf Android
   nimmt SVG-Icons fuer den Startbildschirm nur unzuverlaessig an,
   deshalb jetzt echte PNG.
2. Das maskable Icon aus ChatGPT waere falsch geworden: Das Skript
   skaliert das fertige Icon **inklusive seiner abgerundeten Kachel**
   und setzt es auf einen Grund. In der Android-Maske ergibt das eine
   zweite, sichtbare Kante. Richtig ist nur das Motiv auf
   vollflaechigem Grund, hier `#001014`, die gemessene Kachelfarbe.
3. Der schwarze Rand des Quellbilds wurde weggeschnitten. Gemessen,
   nicht geschaetzt: die Kachel liegt bei 111 bis 1142.

**Ansehen:** `node .server.js` im Repo starten, dann
`http://localhost:8123` im Browser. Ueber `file://` laeuft der
Service Worker nicht. Der Server lauscht auf `0.0.0.0`, du kommst
also auch vom Handy im gleichen WLAN darauf. **Aber:** Ueber eine
LAN-Adresse ohne HTTPS startet der Service Worker nicht, das Aussehen
kannst du dort pruefen, den Offline-Betrieb nicht.

---

## Umbau nach Lios erstem Feedback: 11.08.2026

Reihenfolge bewusst gewaehlt: **Struktur zuerst, Design danach.**
Grund: Reiseplan und Dokumente aendern das Layout ohnehin komplett,
zuerst gestalten hiesse zweimal gestalten.

### Heute

- Knoepfe erscheinen nur, wenn sie etwas tun koennen. Vorher war
  "Anrufen" nur ausgegraut und "Karte" gar nicht geprueft.
- **Behobener Fehler:** `callBtn.disabled = true` wurde nie wieder
  zurueckgesetzt. Nach einem Tag ohne Nummer blieb der Knopf auch
  bei Hotels mit Nummer tot.
- Der Nachtflug wird als solcher erkannt und heisst "Heute Nacht
  unterwegs", mit Flugzeug-Symbol statt Bett. Erkennungszeichen:
  Transfer am selben Tag, dazu weder Koordinaten noch Nummer.
- "Foto" heisst jetzt "Hotelfoto" und verschwindet an Flugtagen.
  Lio hatte den Knopf fuer einen QR-Scanner gehalten, zu Recht.
- **Wetter am Ziel statt am Start.** Hat der heutige Tag keine
  Koordinaten, wird der naechste Tag genommen, der welche hat.
  Damit ist die Karte am Abreisetag nicht mehr leer.
- **Zwei Uhren**, Zuhause und Ziel. Beide ueber `Intl` aus einer
  benannten Zeitzone, nicht ueber die Geraeteuhr. Sonst zeigt die
  Heimatuhr vor Ort thailaendische Zeit. Laeuft offline.
- Begruessung jetzt wirklich ohne Namen, wie am 09.08. entschieden.
  Der Code hing noch am alten Stand.

### Reiseplan

Statt einer Zeile pro Tag eine Karte pro Ort. Antippen klappt die
Tage auf. Gruppiert wird nach **Zielort plus Hotel**, nicht nach dem
ganzen Ortstext.

**Warum das wichtig ist:** Erst gruppierte ich nach dem vollen Text.
Ergebnis waren 17 Gruppen statt 10, weil "Bangkok → Chiang Mai" und
"Chiang Mai" bei identischem Hotel getrennt blieben. Der Rauchtest
hat das aufgedeckt, nicht das Auge.

### Dokumente

Sechs feste Kacheln, spaltenweise gefuellt: links Hotels, Boote und
Faehren, Fluege. Rechts Einreise und Visa, Reisepass, Versicherung.
Sie entstehen nicht mehr aus den vorhandenen Dokumenten, sondern
stehen immer da. Leere Kacheln sagen "noch nichts".

- Kachel antippen oeffnet den Inhalt unter dem Raster, die aktive
  Kachel ist markiert. In einem zweispaltigen Raster gibt es kein
  "direkt darunter", ohne die Spaltenordnung zu zerreissen.
- **Hotels sind der Sonderfall:** Sie kommen aus `tage[].hotel`,
  nicht aus `tickets`. Jede Unterkunft einmal, mit Zeitraum,
  Adresse, Anrufen, WhatsApp und Route nach Google Maps.
- Dokumente, die in keine Kachel passen, stehen unter "Nicht
  zugeordnet" statt stillschweigend zu verschwinden.
- `tile-default.jpg` wird nicht mehr gebraucht. **Es fehlt nur noch
  `assets/tile-visa.jpg`.**

### Mehr

- Kategorien neu: Essen, Transport, **Konsum**, Aktivitaeten,
  Roller, Sonstiges. Unterkunft faellt weg. Konsum ist Einkaufen,
  Mitbringsel und Genussmittel in einem Topf.
- **Der schnelle Weg bleibt zwei Tipps.** Betrag, Kachel, gebucht.
  Ein Stift auf jeder Kachel oeffnet ein Blatt mit Unterpunkten und
  Notizfeld. Kein langes Druecken: versteckte Gesten findet niemand.
- **Verlauf** mit Bearbeiten und Loeschen, nach Tagen gruppiert.
- **Notizfeld**, eigener Speicherplatz, sichert beim Tippen. Fester
  Hinweis: keine PINs, keine Kartennummern. Damit bleibt Entscheid 8
  in Kraft.
- Alte Buchungen werden migriert: "Aktivitaet" wird "Aktivitaeten",
  "Unterkunft" wird "Sonstiges" mit dem alten Namen als Notiz.

### Getestet

`jsdom`-Rauchtest ausserhalb des Repos, kein `node_modules` im
Projekt. Laedt die Seite, klickt sich durch alle vier Reiter, bucht,
korrigiert und loescht eine Ausgabe. Null Konsolenfehler.

**Der Test ist nicht committet.** Er lag in `%TEMP%\rbtest`. Wenn er
bleiben soll, braucht das Projekt eine Entscheidung ueber
`node_modules`, und die will ich nicht nebenbei treffen.

---

## Bilder und Hintergrund: 11.08.2026, zweiter Block

Quelle wieder `C:\Users\remar\Desktop\Rreiseapp\Bilder`.

| Datei | Inhalt | Groesse |
|---|---|---|
| `assets/tile-visa.jpg` | Dokument mit Siegel, gold | 15 KB |
| `assets/bg-mobile.jpg` | Vollbild-Hintergrund, 1024 x 1535 | 71 KB |

**Damit sind alle sechs Kacheln bebildert.** `tile-default.jpg` wird
nicht mehr gebraucht, seit die Kacheln fest sind.

**Wichtig fuer den naechsten Einbau:** Das Visa-Bild hatte **keinen
schwarzen Rand**, anders als die Bilder vom 10.08. Der Beschnitt
111 bis 1142 waere hier falsch gewesen und haette ins Motiv
geschnitten. Immer messen, nie das alte Rezept uebernehmen.

### Wie der Hintergrund eingebaut ist

- Feste Ebene `#bgFoto` hinter der App, scrollt nicht mit.
- **Nur auf Heute sichtbar.** Auf den anderen Reitern ist der Inhalt
  dicht, dort waere ein Foto dahinter nur Unruhe.
- Karten auf Heute sind Milchglas: `rgba(21,29,30,0.88)` plus
  `backdrop-filter: blur(14px)`. **0.88 ist die Untergrenze.**
  Darunter leidet Kleintext bei Sonnenlicht, und genau das war der
  Grund fuer die Kontrastkorrektur am 09.08.
- Der Schleier ist unten bewusst schwach. Die Navigationsleiste hat
  mit 0.92 und Weichzeichner ihren eigenen Schutz, ein zweiter
  Schleier dort daempft nur den Sonnenuntergang weg.
- `hero.jpg` bleibt als Rueckfall, falls `bg-mobile.jpg` fehlt.
  Fehlen beide, laeuft die App wie vorher ohne jedes Bild.

**Was der Hintergrund nicht leistet:** Auf Heute liegen vier Karten.
Sie verdecken die Bildmitte. Sichtbar bleiben der dunkle Himmel oben
und Strand plus Palmen unten. Wer mehr vom Bild sehen will, muss
entweder Karten von Heute entfernen oder die Deckkraft unter 0.88
druecken. Das Zweite geht auf Kosten der Lesbarkeit im Freien und
ist deshalb nicht gemacht.

### Konsum-Symbol nachgezeichnet

Die erste Fassung las sich als **Papierkorb**: Der Henkel lag
innerhalb des Beutels. Bei einem Knopf, der Geld bucht, ist das die
denkbar falscheste Assoziation. Jetzt mit durchgezogener Oberkante
und Henkelbogen unter der Oeffnung.

---

## Zweites Feedback: 11.08.2026, dritter Block

### Kategorien ohne Unterpunkte

Alle sechs Kategorien haben **keine Untermenues mehr**. Was genau
gekauft wurde, steht im Notizfeld: "Jetski", "Souvenir", "Grab zum
Pier". Am Reiseende gibt es damit sechs Summen, und die Notizen
sagen daneben, wofuer das Geld weggegangen ist.

Bereits gesetzte Unterpunkte gehen nicht verloren, sie wandern bei
der naechsten Ladung vorne in die Notiz.

### Enter schliesst die Eingabe ab

Lios Befund war "das Speichern funktioniert nicht". **Es war nicht
kaputt, es war nie gebaut.** Im ganzen Code stand kein einziger
Enter-Handler, gespeichert wurde nur ueber den Knopf.

Jetzt: Enter im Betragsfeld wie im Notizfeld bucht und schliesst.
Im Notizfeld kostet das die zweite Zeile, dafuer gibt es
Umschalt plus Enter. Bewusst: eine Ausgabennotiz ist ein Stichwort,
kein Absatz.

### Reihenfolge unter Mehr

Umrechner, Ausgaben, Verlauf, Notizen, Uebersetzer, Notfall,
Datensicherung.

**Notizen stand nicht auf Lios Liste.** Weil er sie eine Nachricht
vorher ausdruecklich bestellt hat, gehe ich von einem Vergessen aus
und habe sie stehen lassen, hinter dem Verlauf.

- Ausgaben zeigt die Summe in **CHF und THB**.
- **Verlauf ist eine Schublade.** Auf dem Screen steht nur eine
  Zeile mit Anzahl und letzter Buchung. Der ganze Verlauf oeffnet
  sich im Blatt, mit Tagesueberschriften und Tagessummen. Eine
  Liste, die mit jedem Reisetag waechst, haette sonst nach zwei
  Wochen alles darunter aus dem Bild geschoben.
- Bearbeiten aus dem Verlauf kehrt danach in den Verlauf zurueck.

### Hintergrund auf allen vier Reitern

Wie bestellt. Karten, Ortsgruppen, Kachel-Panels und Eingabefelder
sind Milchglas, damit das Bild durchkommt. Die 0.88 Deckkraft der
Karten bleibt die Untergrenze.

### Drei Fehler nebenbei gefunden

1. **Die Schublade lag unter der Navigationsleiste.** `z-index` 51
   gegen 100. Die untersten Zeilen eines langen Verlaufs
   verschwanden dahinter, und man konnte bei offener Schublade
   wegnavigieren. Blatt und Hintergrund liegen jetzt auf 110/111.
2. **"Zuletzt" zeigte die falsche Buchung.** `zeigeLetzte()` nahm
   das letzte Element des Arrays statt das juengste nach
   Zeitstempel. Nach einem Import oder einer Korrektur laufen die
   beiden auseinander.
3. **"Rueckgaengig" war eine Falle.** Der Knopf stand nach jedem
   App-Start da und hing an einem beliebigen alten Eintrag. Ein
   Fehltipp haette etwas von vorgestern geloescht. Jetzt erscheint
   er nur nach einer Buchung in derselben Sitzung und entfernt
   genau diesen Eintrag, ueber die Kennung, nicht ueber den Index.

---

## Screenshots pruefen: das Rezept

Teuer erarbeitet, deshalb hier festgehalten.

1. `node .server.js` starten.
2. **`--headless=old` verwenden.** Der neue Headless-Modus
   ignoriert `--window-size` unter Windows und liefert einen
   Viewport von rund 500 px. Damit sieht jedes Handy-Layout kaputt
   aus, obwohl es das nicht ist.
3. `--force-device-scale-factor=1 --window-size=390,844`

4. **Ueber `dev-screenshot.html` gehen, nicht direkt auf
   `index.html`.** Das Geruest erzwingt 390 x 844 im iframe und
   schaltet CSS-Uebergaenge ab.
5. **Jedes Mal ein frisches Profil.** Sonst liefert der Service
   Worker aus dem alten Cache und die Aenderung ist unsichtbar.

```
rm -rf profil
chrome.exe --headless=old --disable-gpu --hide-scrollbars \
  --force-device-scale-factor=1 --window-size=390,844 \
  --virtual-time-budget=8000 --user-data-dir=profil \
  --screenshot=heute.png \
  "http://localhost:8123/dev-screenshot.html#screenPlan"
```

Mit Testbuchungen: `?saat=1`. Einen Knopf mitklicken:
`?saat=1&klick=%23histOeffnen`.

**`saat=1` ueberschreibt die erfassten Ausgaben.** Deshalb laeuft
`dev-screenshot.html` nur auf localhost und sperrt sich anderswo
selbst.

### Warum Uebergaenge abgeschaltet werden muessen

Chromes `--virtual-time-budget` friert die Animationsuhr ein,
waehrend die virtuelle Zeit vorspult. `.nav-btn` hat
`transition: color 0.2s`. Der Farbwechsel laeuft deshalb nie los,
und im Bild leuchtet die alte Schaltflaeche weiter. Sieht aus wie
ein Fehler in der Navigation, ist aber keiner: eine Messung der
Klassen im DOM zeigte den richtigen Zustand.

**Erst messen, dann urteilen.** Der erste Screenshot sah aus, als
laufe der Inhalt rechts aus dem Bild. Eine Messung von
`scrollWidth` und den Element-Rechtecken bei 390 px zeigte: kein
Ueberlauf, alle vier Nav-Knoepfe passen, beide Uhren passen. Der
Fehler lag im Screenshot-Werkzeug, nicht in der App.

---

## Offen

- Zeitzonen stehen bisher nur in `reise.zeitzone`. Fuer eine Reise
  ueber mehrere Laender braucht jeder Tag ein eigenes `tz`. Der Code
  liest das bereits, die Daten haben es noch nicht.
- Aussehen des Werkzeug-Screens: existiert jetzt, aber ungeprueft
  am echten Geraet.
- Ob der Hintergrund auch auf den anderen drei Reitern soll. Ist
  eine Zeile, bewusst noch nicht gemacht.

---

## Erst im November

Zehn Transfers mit Zeiten und Preisen, Koordinaten und Telefonnummern
der Unterkuenfte, Tauchbasis, TDAC-Formular. Grund: Fahrplaene fuer
Januar sind im August teilweise noch nicht veroeffentlicht.

Danach die Vault-Notizen nachziehen. Sie sind veraltet: Die
Projektnotiz spricht von zwei Commits, die Spec enthaelt Features, die
hier gestrichen wurden.

---

## Ausbau vom 12.11.2026: Reise planen, Finanzen, Reiseabschluss

Diese Fassung liegt auf dem Branch `claude/sharp-hypatia-fytcvi`.
`main` ist unberuehrt und damit der Wiederherstellungspunkt. Kein
Pull Request ohne Auftrag.

### Entscheide vom 12.11.2026

| # | Entscheid | Begruendung |
|---|---|---|
| 11 | **Genau ein zweiter Host: Kursdienst Frankfurter.** Abfrage immer «alle Kurse zu CHF», nie eine Liste der gebrauchten Waehrungen | Aus der Liste liessen sich die Reiselaender ablesen. In CLAUDE.md eingetragen |
| 12 | **Erkennung aus Text und aus PDF mit Textschicht.** pdf.js liegt als Datei unter `vendor/`. Keine Screenshot-Texterkennung, keine Cloud-KI | Datenschutz. Texterkennung fuer Bilder haette rund 15 MB und eine Lockerung der CSP gekostet, bei unsicherem Treffer |
| 13 | **Sechs Schnellkacheln bleiben.** Die Kategorienliste ist anpassbar, feinere Kategorien stehen im Stift-Blatt | Entscheid vom 09.08. bleibt in Kraft, die Auswertung wird trotzdem genauer |
| 14 | **Eine `index.html` bleibt.** Die Logik ohne Oberflaeche steht im Block `<script id="kern">` | Ein Update bleibt atomar, und die Tests koennen den Block direkt ausfuehren |
| 15 | **Buchungen liegen neben den Reisedaten** (`buchungen[]`) und werden erst beim Anzeigen ueber die Tage gelegt | `tage[]` und `tickets[]` werden nie umgeschrieben. Eine gepflegte Datendatei bleibt gueltig |

### Was nicht gebaut ist, und warum

- **Buchungslinks auslesen.** Der Browser verbietet einer lokalen
  Seite den Abruf fremder Seiten, und Buchungen liegen hinter einer
  Anmeldung. Ginge nur mit einem Server. Der Link wird gespeichert.
- **Online-Kartenkacheln und Routing in der App.** Wuerden genaue
  Koordinaten an Dritte senden. Es bleibt bei Schemakarte und
  Google-Maps-Link pro Ziel.
- **Sync, Konten, Abo.**

### Fertig und geprueft

Geprueft heisst: von `tests/kern.test.js` (92 Pruefungen) und
`tests/e2e.test.js` (85 Pruefungen, Chromium in Handygroesse)
abgedeckt.

- «Reise planen»: Text, PDF, Bild, Link, Handeingabe, Drag and Drop,
  Einfuegen aus der Zwischenablage. Vorschau mit Sicherheit je Feld,
  Dubletten-Erkennung mit «Bestehende aktualisieren».
- Buchungen bearbeiten und loeschen. Belege bleiben beim Loeschen in
  der Ablage.
- Tagesplan mit mehreren Verbindungen pro Tag, Flugdauer ueber
  Zeitzonen, «geplant» sichtbar anders als «bestaetigt».
- Dokumente: acht Kacheln, Suche, PDF-Vorschau in der App, dieselbe
  Datei wird nur einmal gespeichert, Originale bis 3 MB bleiben
  unveraendert.
- Geld: Land und Waehrung, Kursdienst mit Stand, eigener Kurs,
  eingefrorener Franken-Betrag je Ausgabe, tatsaechlich bezahlter
  Betrag, Kassenbon-Foto an der Ausgabe, anpassbare Kategorien.
- Budget und Abrechnung, «Reise beenden» und wieder oeffnen, CSV,
  Reisebericht ueber den Druckdialog.
- Umstellung alter Daten mit Sicherungskopie unter
  `reisebegleiter_data_vor_v2` und `reisebegleiter_ausgaben_vor_v2`.

### Nebenbei behoben

1. **Die drei Knoepfe an der Hotelkarte liefen bei 390 px ueber den
   Kartenrand**, 381 gegen 374 Pixel. Bestand schon vor dem Umbau.
2. **Hotelfoto lag an jedem Tag des Aufenthalts**, fuenf Naechte
   waren fuenf Kopien im 5-MB-Speicher. Liegt jetzt einmal.
3. **«undefined» auf Heute**, wenn ein Transfer keine Zeit hatte.
4. **Klimamittel «Zentralthailand» fuer jeden Ort der Welt.** Gilt
   jetzt nur innerhalb Thailands.
5. **Sicherungsdatei konnte leer bleiben**, weil die Adresse sofort
   nach dem Klick freigegeben wurde.
6. **`capture="environment"` am Datei-Feld** oeffnete auf Android nur
   die Kamera. Screenshots und PDF aus den Downloads waren nicht
   waehlbar.
7. **`budget` stand in den Daten und wurde nie angezeigt.**

### Offen

- **Der Kursdienst ist nicht gegen den echten Dienst geprueft.** Die
  Testumgebung erreicht `api.frankfurter.dev` nicht, im Test antwortet
  ein Ersatz. Ungeprueft ist insbesondere, ob der Dienst Abfragen aus
  dem Browser zulaesst (CORS). **Pruefung am Handy:** Mehr, Umrechner,
  «Kurs aktualisieren». Steht danach «Referenzkurs vom ...», laeuft
  es. Steht «konnte nicht geholt werden», gilt weiter der eigene
  Kurs, und der Dienst muss ersetzt werden.
- Der Kursdienst fuehrt nur rund 30 Waehrungen. Fuer Dong, Kip, Riel
  und Rupien braucht es einen eigenen Kurs.
- **Mehrere Reisen und Archiv.** «Reise beenden» markiert die eine
  Reise. Eine zweite Reise anlegen und zwischen Reisen wechseln ist
  nicht gebaut.
- Schemakarte zeichnet die Kuestenlinie nur fuer Thailand. Anderswo
  stehen die Punkte ohne Kueste.
- Uebersetzer-Knopf «DE – Thai» ist fest verdrahtet.
- Ungeprueft am echten Geraet: Einfuegen eines Screenshots aus der
  Zwischenablage, Druckdialog auf Android.

---

## Ausbau vom 13.11.2026: Scannen, Eingang, Teilen, sechs Reiter

PR #6 ist gemergt. Wiederherstellungspunkt davor:
`sicherung-2026-11-13-1001` auf `main`.

### Am Geraet bestaetigt, 13.11.2026

- Die Fassung vom 12.11. laeuft auf dem Handy mit dem echten
  Reiseplan.
- **Der Kursdienst funktioniert.** «Kurs aktualisieren» lieferte einen
  Referenzkurs mit Stand-Datum. Der offene Punkt vom 12.11. ist damit
  erledigt.

### Entscheide vom 13.11.2026

| # | Entscheid | Begruendung |
|---|---|---|
| 16 | **Texterkennung fuer Fotos und Screenshots, auf dem Geraet.** Hebt Entscheid 12 in diesem Punkt auf | Probelauf mit erfundener Bestaetigung: alle Felder richtig, rund eine Sekunde auf dem Rechner. Die Einschaetzung vom 12.11. war zu pessimistisch |
| 17 | **Jeder Worker startet ueber einen Blob** | Gemessen: ein Worker aus einer Datei unterliegt der Sicherheitsregel der Seite nicht, einer aus einem Blob erbt sie. Betraf auch pdf.js in der Fassung vom 12.11. |
| 18 | **Eingang: jede Datei wird sofort gespeichert**, gelesen und zugeordnet wird danach | Wer am Schalter fotografiert und das Handy einsteckt, hat den Beleg trotzdem |
| 19 | **Teilen aus anderen Apps** | Der kuerzeste Weg fuer Mail-Anhang, Galerie-Foto und Link. Nur eingehend, nur vom Geraet |
| 20 | **Sechs Reiter:** Heute, Reiseplan, Dokumente, Budget, Translator, Mehr | Wunsch Lio. Hebt den Entscheid 6 vom 09.08. auf, Ausgaben liegen jetzt im Reiter Budget |
| 21 | **«Regeln fuer unterwegs» ausgeblendet** | Wunsch Lio. Die Regeln bleiben in den Daten |

### Fertig und geprueft

`tests/kern.test.js` 92 Pruefungen, `tests/e2e.test.js` 111.

- Foto aufnehmen, Bild oder PDF waehlen: sofort im Eingang, Text
  wird gelesen, Vorschau, uebernehmen oder «Spaeter zuordnen».
- Gescanntes PDF ohne Textschicht wird als Bild gelesen.
- Eingang unter Dokumente, Zaehler auf Heute.
- Teilen von Datei und Link ueber den Service Worker.
- Die Sicherheitsregel gilt im Worker: der Test versucht aus einem
  Blob-Worker einen dritten Host zu erreichen und scheitert.
- Texterkennung ohne Netz, aus dem Geraetespeicher.
- Bibliotheken liegen in einem eigenen Speicher, der ein Update der
  App ueberlebt. Ein Update laedt die rund 8 MB nicht neu.

### Offen

- **Am echten Geraet ungeprueft:** Tempo und Trefferquote der
  Texterkennung auf dem Handy, bei echten Fotos und bunten
  App-Screenshots. Gemessen ist nur mit sauberen, erfundenen
  Vorlagen auf dem Rechner. Dazu das Teilen-Menue von Android: im
  Test wird die Uebergabe nachgestellt, nicht das Menue selbst.
- **Teilen geht nur bei der installierten App auf Android.** Nach
  dem Update muss Android das neue Manifest erst uebernehmen. Das
  kann nach meinem Wissen bis zu einem Tag dauern, oder die App wird
  neu installiert.
- **Die Texterkennung braucht einmal Netz.** Nach dem ersten Start
  der neuen Fassung laedt die App rund 8 MB nach. Erst danach geht
  das Lesen offline. Vor der Abreise einmal mit WLAN oeffnen und ein
  Foto probieren.
- Gelesen wird Deutsch und Englisch, keine thailaendische Schrift.
- Sechs Reiter sind bei 390 px rund 64 px breit. Das passt, auf
  schmaleren Geraeten wird es eng.
- Weiterhin offen vom 12.11.: mehrere Reisen mit Archiv, Karte und
  Translator fuer andere Laender.

---

## Ausbau vom 16.11.2026: Plus in Dokumente, DeepL, Zeitzone, Archiv

Branch `claude/epic-feynman-vrd04b`. Kein Pull Request ohne Auftrag.

### Entscheide vom 16.11.2026

| # | Entscheid | Begruendung |
|---|---|---|
| 22 | **Das Plus oben in Dokumente oeffnet «Reise planen».** | Vorher fragte es zuerst nach einer Buchung und tat ohne Buchung nichts. Texterkennung und Zuordnung gab es nur im Reiter Reiseplan, dort hat Lio sie nicht gesucht |
| 23 | **DeepL statt Google Translate.** Zweite Sprache folgt dem Reiseland. Google bleibt Rueckfall fuer Sprachen, die DeepL nicht sicher anbietet | Wunsch Lio. Es wird nur ein Link geoeffnet, kein Text uebergeben, CSP unveraendert |
| 24 | **Zeitzone ergibt sich selbst:** Angabe am Tag, Land des Tages, Ankunft des letzten Flugs, Reiseland, Angabe an der Reise | Die zweite Uhr fiel weg, wenn in den Daten keine Zeitzone stand |
| 25 | **Aktive Reise plus Archiv.** Immer genau eine Reise aktiv, fertige Reisen liegen im Archiv unter Mehr | Entscheid Lio. Eine Ausgabe kann so nie in der falschen Reise landen |
| 26 | **Karte fuer andere Laender gestrichen** | Entscheid Lio: Google Maps reicht |

### Fertig und geprueft

`tests/kern.test.js` 104 Pruefungen, `tests/e2e.test.js` 129.

- Plus in Dokumente: Foto, Datei, Link, Text, Handeingabe.
- Translator: DE – EN ueber DeepL, zweite Sprache nach Land.
- Zeitzone aus Flug und Land.
- Archiv: verschieben, ansehen, zurueckholen, Sicherung und Import.
  Belege tragen eine `reiseId` und bleiben in derselben Ablage.
- Leere neue Reise zeigt auf Heute «Noch leer» mit Einstieg statt
  «Datenluecke».
- Zwei veraltete Pruefungen korrigiert: Hotelfotos liegen seit PR #8
  in IndexedDB, und der Teilen-Test las das Blatt zu frueh.

### Offen

- **Thai bei DeepL am Geraet pruefen.** DeepL hat Thai im Juni 2025
  angekuendigt, zuerst nur fuer die Schnittstelle. Ob es auf der
  Webseite waehlbar ist, ist nicht bestaetigt. Bis dahin fuehrt
  «DE – Thai» zu Google Translate. Ist Thai bei DeepL waehlbar: in
  `SPRACHEN` bei `TH` den dritten Wert auf `th` setzen.
- Die Liste der DeepL-Sprachen ist vorsichtig gefuehrt. Kroatisch,
  Hindi, Malaiisch und weitere laufen ueber Google, bis geprueft.
- **Archiv:** Eine Reise laesst sich nicht endgueltig loeschen.
  Hotelfotos liegen weiter in ihrer eigenen Ablage nach Hotelname und
  werden nicht mit archiviert. Eine neue Reise hat weder Start noch
  Ende, bis Buchungen erfasst sind; Titel und Zeitraum lassen sich in
  der App nicht von Hand setzen.
- Laender mit mehreren Zeitzonen (USA, Brasilien, Australien,
  Indonesien): die Uhr stimmt nur ueber den Flughafen der Ankunft.
- Weiterhin am Geraet ungeprueft: Texterkennung mit echten Fotos,
  Teilen-Menue von Android, Screenshot aus der Zwischenablage,
  Druckdialog.
- Texterkennung liest keine thailaendische Schrift.

---

## Umbau vom 17.11.2026: Heute, Dokumente-Plus, Budget, Mehr, Translator

Branch `claude/epic-feynman-vrd04b`. Kein Pull Request ohne Auftrag.

### Entscheide vom 17.11.2026

| # | Entscheid | Begruendung |
|---|---|---|
| 27 | **Heute zeigt nur, was heute anfaellt.** Zuoberst die gespeicherte Notiz, dann Wetter, dann Eingang. Weg sind Budget-Karte, Countdown, Faelligkeitsliste und die **zwei Uhren** | Entscheid Lio. Die Uhren hat Lio bei der Auswahl nicht behalten. Die Zeitzonen der Buchungen rechnen weiter die Flugdauer |
| 28 | **Plus in Dokumente ordnet zu.** Vorschlag mit Grund, Bestaetigen, sonst Suchfeld, dessen Text als Notiz am Dokument bleibt. Ohne Treffer Kachel oder Eingang | Entscheid Lio. Aus Dokumente entsteht keine Buchung im Reiseplan |
| 29 | **«Reise planen» nur im Reiseplan** | Entscheid Lio. Hebt Entscheid 22 auf |
| 30 | **Budget ohne «Noch offen» und ohne Aufschluesselungen.** Nach Kategorie, Land, Ort und Tag stehen in der Endauswertung, jederzeit sichtbar | Entscheid Lio |
| 31 | **Translator fragt zuerst** nach Muttersprache und Zielsprachen. Ein Knopf pro Paar, DeepL zuerst, sonst Google | Entscheid Lio. Hebt Entscheid 23 auf. Eigener Speicherplatz, ueberlebt das Archivieren |
| 32 | **«Auswertung und Abschluss» unter Mehr** | Entscheid Lio |
| 33 | **Reiter: Heute, Reiseplan, Budget, Dokumente, Translator, Mehr** | Entscheid Lio |

### Fertig und geprueft

`tests/kern.test.js` 114 Pruefungen, `tests/e2e.test.js` 144.

### Offen

- Thai bei DeepL am Geraet pruefen (unveraendert). Bis dahin «DE – Thai» ueber Google.
- Die Zuordnung braucht Buchungsnummer, Flugnummer mit Datum oder den
  Namen im Text. Ein Foto ohne solche Angaben bekommt keinen Vorschlag.
- Kachel mit genau einem Eintrag nimmt das Dokument dort auf. Bei
  mehreren Eintraegen entsteht ein neuer Traeger mit dem Dateinamen.
- `Kern.zoneAmTag` ist seit dem Wegfall der Uhren ungenutzt, aber
  getestet. Bleibt fuer den Fall, dass die Uhren zurueckkommen.

### Nachtrag 18.11.2026: Translator mit DeepL und Google

| # | Entscheid | Begruendung |
|---|---|---|
| 34 | **Zwei Bloecke, DeepL und Google, je dieselben Paare.** Hoechstens 4 Sprachen, die Muttersprache mitgezaehlt, also 3 Zielsprachen | Entscheid Lio. Hebt den Rueckfall-Teil von Entscheid 31 auf |

- Bei DeepL steht unter einem Paar «bei DeepL nicht bestaetigt», wenn
  DeepL eine der Sprachen nicht sicher anbietet, etwa Thai. Der Knopf
  fuehrt trotzdem zu DeepL. Stand 18.11.2026: DeepL hat Thai fuer die
  Schnittstelle angekuendigt, fuer Webseite und App nur «bald».
- Die zwei Uhren bleiben weg. Lio am 17.11.: nicht wichtig, die Zeiten
  folgen der Uhr des Handys (automatische Zeitzone).
- Tests: Kern 115, Oberflaeche 145.
