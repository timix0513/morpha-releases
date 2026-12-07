# Morpha

Das Gedächtnis deines Studiums: Stundenplan, Vorlesungen, Texte und Lernkarten an einem
Ort. Vorlesungen aufnehmen und mit den Folien verknüpfen, Stellen markieren
(★ klausurrelevant, ? nicht verstanden, ≡ Definition), Pflichtlektüre mit Fristen lesen.
Nach der Vorlesung transkribiert die App lokal mit Whisper und ordnet jeden Satz seiner
Folie zu. Morpha hält so deinen **Lernstand** und gibt ihn weiter an Anki und, wenn du
willst, an deinen **KI-Assistenten** (zum Beispiel Claude), der dich abfragt und einträgt,
was sich geklärt hat. Nichts verlässt den Rechner, ausser was du dem Assistenten im
Gespräch selbst zeigst.

Website: **[morpha.ch](https://morpha.ch)** · Neu in jeder Version: [morpha.ch/neu](https://morpha.ch/neu).
Hier liegen die fertigen Versionen für den Mac; die App aktualisiert sich von hier. Eine neue
Windows-Fassung folgt, die letzte ist [0.20.0](https://github.com/timix0513/morpha-releases/releases/tag/v0.20.0).
Bis 0.9 hiess sie **Vorlesung-Sync** – siehe [Von Vorlesung-Sync zu Morpha](#von-vorlesung-sync-zu-morpha).

![Heute: oben „Jetzt“ mit dem nächsten Termin, wie viel offen ist und einem Vorschlag, darunter die Lektüre bis zur nächsten Sitzung](bilder/heute.png)

*Bilder mit erfundenen Kursen. Die Anleitung beschreibt die Oberfläche ab 0.9.0; ältere
Versionen hatten eine Startseite mit Kacheln.*

**Inhalt:** [Herunterladen](#herunterladen) · [Installieren](#installieren) ·
[Einrichtung, Einstellungen und Hilfe](#einrichtung-einstellungen-und-hilfe) ·
[So geht’s](#so-gehts) · [Heute, Woche und Kurse](#heute-woche-und-kurse) · [Lernsitzung](#lernsitzung) ·
[Abrufen](#abrufen-aus-der-lernfassung) · [Aufnehmen](#aufnehmen) · [Auswertung](#auswertung) · [Nachhören](#nachhören) · [Teilen](#teilen) ·
[Lektüre und Reader](#lektüre-und-reader) · [Karten und Lernfortschritt](#karten-und-lernfortschritt) ·
[Updates und Daten](#updates-und-daten) · [Von Vorlesung-Sync zu Morpha](#von-vorlesung-sync-zu-morpha) ·
[Mit KI und Anki lernen](#mit-ki-und-anki-lernen)

## Herunterladen

Unter [Releases → neueste Version](https://github.com/timix0513/morpha-releases/releases/latest):

| Datei | wofür |
|---|---|
| `Morpha-<v>-mac.dmg` | Mac (Apple Silicon), zum Installieren |
| `Morpha-<v>-mac.zip` | nur für die Updates der App, nicht von Hand nötig |
| `Morpha-<v>.mcpb` | Erweiterung für Claude Desktop, für die MCP-Registry. Nicht nötig: Die App richtet Claude selbst ein ([Mit KI und Anki lernen](#mit-ki-und-anki-lernen)) |
| `Morpha-<v>-windows-setup.exe` | Windows, zum Installieren – zurzeit nur bis 0.20.0 |

Der Eintrag „Modelle für Morpha“ in der Liste ist keine App-Version: Dort liegen die
Sprachmodelle fürs Übersetzen, die Morpha bei Bedarf selbst lädt.

## Installieren

**Mac:** Die `.dmg` öffnen, Morpha in „Programme“ ziehen und von dort starten
(aus „Downloads“ heraus funktionieren die Updates nicht). Die App ist nicht bei Apple
notarisiert, deshalb meldet macOS beim ersten Öffnen, sie sei nicht überprüft:
Systemeinstellungen → Datenschutz & Sicherheit → ganz unten „Dennoch öffnen“.

**Windows** (bis 0.20.0): Den Installer ausführen, Adminrechte braucht er nicht. Windows SmartScreen
zeigt einmal eine Warnung: „Weitere Informationen“ → „Trotzdem ausführen“. Die
Transkription läuft unter Windows auf der CPU und ist deutlich langsamer als auf dem Mac.

Beim ersten Start führt ein Assistent durch die Einrichtung (siehe unten). Beim ersten
Aufnehmen fragt die App nach dem Mikrofon. Das Whisper-Modell (Standard
`large-v3-turbo`, 1.6 GB) lädt sie bei der ersten Transkription einmalig herunter.

## Einrichtung, Einstellungen und Hilfe

**Einrichtung.** Beim ersten Start kommt eine Checkliste mit allem Wichtigen. Der erste
offene Schritt ist aufgeklappt: „Weiter“ (oder `Enter`) hakt ihn ab und öffnet den
nächsten; bei Stundenplan, Claude und Anki führt der Knopf die Aktion gleich aus, daneben steht
„Überspringen“. „Später“ (`Esc`) schliesst sie. Jede Wahl gilt sofort, nichts geht
verloren, wenn man mittendrin aufhört. Die Schritte:

1. **Mikrofon** wählen und mit „Pegel testen“ prüfen, ob es ankommt.
2. **Wie schreibst du mit?** – *Mit dem Stift* (Platz zum Schreiben um die Folie, ohne
   Notizfeld), *Mit der Tastatur* (Folie eingepasst, Notizfeld daneben) oder *Nur
   zuhören* (nur die Folie, markieren mit M, F, D).
3. **Stundenplan** – die `.ics`-Datei direkt hier importieren und den Kursen zuordnen.
4. **Transkription** – welches Whisper-Modell.
5. **Erinnerung** an die Vorlesung (siehe [Mitteilungen](#heute-woche-und-kurse)).
6. **Claude verbinden** – „Mit Claude Desktop verbinden“ installiert Morpha als
   Erweiterung in Claude Desktop, der Befehl für Claude Code steht zum Kopieren daneben
   (siehe [Mit KI und Anki lernen](#mit-ki-und-anki-lernen)).
7. **Anki verbinden** (optional) – „Add-on installieren“ öffnet das Morpha-Add-on in Anki;
   Anki fragt, ob es installieren soll (siehe [Anki einrichten](#2-anki-einrichten-optional)).
   Ohne Anki einfach überspringen.

Wieder öffnen: Hilfe → „Einrichtung …“.

**Einstellungen.** Das Zahnrad unten in der Seitenleiste, oder Morpha →
„Einstellungen …“ (`⌘,`; Windows: Datei → „Einstellungen …“, `Strg+,`). Sie gelten für
diesen Rechner und werden sofort gespeichert.

| Einstellung | Standard | Wozu |
|---|---|---|
| Mikrofon | Standardmikrofon | Ein bestimmtes Mikrofon, z.B. ein USB-Mikrofon. Ein iPhone in der Nähe (gleiche Apple-ID, WLAN und Bluetooth an) erscheint auf dem Mac als eigenes Mikrofon. Fehlt das gewählte beim Start, nimmt die App das Standardmikrofon und sagt es. |
| Qualität | 48 kbit/s | 96 oder 128 kbit/s klingen beim Nachhören voller; für die Transkription ändert es kaum etwas. Etwa 33 / 65 / 86 MB pro 90 Minuten. |
| Pegel automatisch anpassen | an | Hebt leise Stellen an – gut fürs eingebaute Mikrofon hinten im Saal. Mit einem externen Mikrofon nahe am Prof eher aus. |
| Wie schreibst du mit? | Tastatur | Die drei Modi wie in der Einrichtung. Jeder Schalter im Recorder lässt sich danach weiter einzeln umlegen. |
| Tastenleiste und Erklärungen | aus | Die Leiste mit allen Tasten unter den Folien und die Erklärtexte während der Aufnahme. Aus: `?` zeigt die Tasten, wenn man sie braucht. |
| Aufnahme verbergen | aus | Damit die laufende Aufnahme nicht ablenkt: kein roter Punkt, keine Dauer, keine Knöpfe – siehe *Aufnahme verbergen* unter Aufnehmen. |
| Stift: Gerade Linie | nach 0,4 s · **0,6 s** · 0,9 s · aus | Wie lange du am Ende eines Strichs stillhalten musst, bis er gerade wird (Folien und Reader). |
| Bei Vorlesungsbeginn melden | an, 5 min vorher | Siehe Mitteilungen. |
| Lernzeit | 1 h pro Tag | Wie viel Zeit du an jedem Wochentag zum Lernen hast. Damit rechnet der Lernplan bis zur Prüfung; Claude sieht sie mit den Kursprofilen. |
| Eigene Musik | – | Link zu einer Spotify- oder Apple-Music-Playlist für die [Lernsitzung](#lernsitzung) (Klang „Musik-App“). |
| Ablenkende Apps | keine | Apps, bei denen Morpha dich während des Fokus erinnert, siehe [Lernsitzung](#lernsitzung). Auswahl aus den laufenden Apps. |
| Fokus einschalten | aus | Nur Mac: schaltet beim Start einer Lernsitzung einen Fokus von macOS (z. B. *Nicht stören*) ein und am Ende aus – über zwei Kurzbefehle, siehe [Lernsitzung](#lernsitzung). |
| Claude | – | Ob Claude Desktop verbunden ist, mit Knopf „Verbinden“, und der Befehl für Claude Code. |
| Anki | – | Ob das Morpha-Add-on in Anki läuft, mit Knopf „Installieren“ bzw. „Aktualisieren“, wenn die App ein neueres mitbringt. |
| Erklären über Claude Code | aus | Taste `H` in Anki: Claude erklärt die Karte direkt dort, siehe [Anki einrichten](#2-anki-einrichten-optional). Aus: Karte kopieren. Darunter das **Modell** (Standard von Claude Code, Haiku, Sonnet oder Opus); stärkere Modelle brauchen dein Abo schneller auf. |
| Whisper-Modell | `large-v3-turbo` | Kleiner = schneller, aber ungenauer. Unter Windows (nur CPU) ist `large-v3-turbo-q5_0` einen Versuch wert. Ein neues Modell lädt die App bei der nächsten Transkription. |
| Grafikkarte nutzen | an | Nur Windows, nur mit passendem Grafiktreiber: Whisper rechnet auf der Grafikkarte, viel schneller. Aus, falls dabei Unsinn herauskommt. |
| Farben im Reader | leer | Was jede der acht Markierfarben bedeutet, z.B. Gelb „wichtig“, Rot „widerspricht“. Der Reader zeigt es bei der Farbwahl, im Markdown-Export steht es dabei, und Claude liest es mit. |
| Übersetzen in | Deutsch | Wohin der Reader markierten Text übersetzt; ist er schon in dieser Sprache, in die andere. Darunter steht, welche Sprachmodelle schon geladen sind. |
| Kürzel (Übersetzen) | `Ü` | Die Taste nach dem Markieren. Anklicken, dann die neue Taste drücken; Tasten, die der Reader schon braucht, gehen nicht. |
| ß als ss schreiben | an | Übersetzungen ins Deutsche mit ss wie in der Schweiz. |
| Dein Name | leer | Steht in jeder Vorlesung, die du [teilst](#teilen) („aufgenommen von …“). |

Mikrofon und Pegel gelten ab der nächsten Aufnahme – während einer laufenden ab „Pause“ →
„Fortsetzen“ –, die Qualität ab der nächsten Aufnahme.

**Hilfe.** Hilfe → „Morpha-Hilfe“: der Ablauf einer Vorlesung, wo was steht, Teilen
und alle Tasten von Heute, Aufnahme, Nachhören, Großansicht und Reader.

## So geht’s

Vorlesungen, Texte und Stundenplan kommen in Morpha. Morpha hält deinen Lernstand – was
markiert, offen, gelesen und fällig ist – und gibt ihn weiter an Anki und, wenn du willst,
an deinen KI-Assistenten. Ein Semester besteht aus fünf Handgriffen:

| | Handgriff | Wo | Braucht |
|---|---|---|---|
| 1 | **Planen** – jede Lektüre hängt an ihrer Sitzung, verschiebt sich ein Termin, wandert die Frist mit | [Heute, Woche und Kurse](#heute-woche-und-kurse) | nur Morpha |
| 2 | **Lesen** – Texte und Scans markieren, mit These und Einwand, Restzeit bis zur Sitzung | [Lektüre und Reader](#lektüre-und-reader) | nur Morpha |
| 3 | **Aufnehmen** – zuhören, Folien mitklicken, mit einer Taste markieren | [Aufnehmen](#aufnehmen), [Auswertung](#auswertung) | nur Morpha |
| 4 | **Nachbereiten** – offene Fragen klären, mit dem Satz von damals | [Mit KI und Anki lernen](#mit-ki-und-anki-lernen) | KI-Assistent, z.B. Claude |
| 5 | **Wiederholen** – Karten mit Quelle, ein Klick führt zurück zur Sekunde | [Karten und Lernfortschritt](#karten-und-lernfortschritt), [Anki einrichten](#2-anki-einrichten-optional) | Anki mit dem Morpha-Add-on |

Planen, Lesen und Aufnehmen gehen ohne KI und ohne Anki. Was du markierst, kommt wieder:
Eine ?-Stelle aus einer Vorlesung oder einem Text steht im Modul *Offene Fragen* unter
Heute, wird mit dem Assistenten (oder im Tutorat) geklärt und kann zur Anki-Karte werden,
mit der Stelle als Quelle. Heute rechnet die fälligen Karten in deine Zeit bis zur nächsten
Sitzung ein.

### Eine Vorlesung, Schritt für Schritt

1. **Einmal pro Semester:** Stundenplan als `.ics` importieren (Woche → ⋯) und den Kursen
   zuordnen, pro Kurs unter ⋯ → „Plan & Ordner“ den Ordner angeben, in dem die Folien landen.
2. **Im Hörsaal:** Unter **Heute** steht der Termin, sobald er gleich beginnt – „Aufnehmen“
   (oder `R`). Folien-PDF anhängen (oder später nachreichen), mitklicken, markieren, schreiben.
3. **Danach:** „Stop & speichern“, in der Auswertung „Transkription starten“. Das
   Transkript steht dann pro Folie, die markierten Stellen mit dem, was dazu gesagt wurde.
4. **Lernen:** Nachhören, exportieren, oder die Vorlesung mit deinem KI-Assistenten
   nachbereiten – Heute schlägt es nach der Vorlesung vor („Mit Claude nachbereiten“).

## Heute, Woche und Kurse

**Das Fenster.** Links die Seitenleiste: *Heute*, *Woche*, *Karten* (siehe
[Karten und Lernfortschritt](#karten-und-lernfortschritt)), darunter deine Kurse, jeder mit
eigener Farbe, unter einem Kurs eingerückt seine *Lernfassung* (siehe [Kurse](#heute-woche-und-kurse)),
und eingeklappt das Archiv. Unten das Zahnrad für die Einstellungen – ein
Punkt daran heisst, ein Update ist da. Aufnahme, Auswertung und Reader nehmen das ganze
Fenster; „Zurück“ oder `Esc` führt zurück. **Neu** (oben rechts oder `⌘N`, Windows
`Strg+N`) legt eine Vorlesung, einen Text oder einen Kurs an.

**Heute.** Oben die Fläche *Jetzt* – sie zeigt immer genau das, was gerade dran ist, mit
einem Knopf dafür:

- Läuft eine Aufnahme: Uhr, Folie und Marker, „Zur Aufnahme“. Ist eine unterbrochen
  (pausiert, Absturz): „Fortsetzen“.
- Beginnt ein Termin in den nächsten 15 Minuten oder läuft er: Kurs, Raum, „Aufnehmen“ (`R`)
  – und was fehlt (Folien, ungelesene Lektüre). Laufen zwei Kurse gleichzeitig, steht der
  andere darunter zum Wechseln.
- Kurz nach einer Vorlesung: wie weit die Transkription ist, und „Mit Claude nachbereiten“ –
  der Knopf kopiert den passenden Auftrag für Claude.
- Steht für heute etwas im **Wochenplan** (den du mit Claude machst, Prompt *Woche planen*):
  ein Block nach dem anderen. Oben ein Balken mit allen Blöcken des Tages („1 von 4
  erledigt · noch 1 h 15“), darunter nur der aktuelle Block gross – Kurs, was zu tun ist,
  wie lange und woran du merkst, dass er fertig ist. **Start** (`Enter`) öffnet, was er
  braucht: den Text im Reader, Anki oder – bei Blöcken mit Claude – kopiert den passenden
  Prompt; danach läuft eine Uhr, und **Fertig** hakt ihn ab. Viele Blöcke haken sich von
  selbst ab: Wiederholen, sobald Anki nichts Fälliges mehr meldet; Lesen, wenn alle Texte
  des Blocks nach ihrer Leseweise gelesen sind (hat ein Block mehrere, steht „Text 2 von 3“
  dabei, und *Lesen* öffnet den ersten offenen); Nachbereiten und Nachholen, wenn Claude den
  Stand ◑ der Sitzung einträgt; Abfragen, Probeklausur und Sprechen, wenn Claude dich an dem
  Tag zu dieser Sitzung abgefragt hat; *Woche planen*, sobald der Plan der nächsten Woche
  steht. Unter *Erledigt* steht, wie: „gelesen, 11:58“, „abgefragt, 18:30“, „von Hand“.
  War etwas schon vor dem Plan erledigt, heisst es „schon vorher erledigt“ – Claude plant
  so etwas nicht mehr ein und sagt dir beim Planen, welche überfälligen Texte keinen Block
  haben; was bewusst wegfällt, setzt es nach deinem Okay auf *auslassen*. Unter ⋯: *Später* (ans Ende von heute), *Auf morgen*, *Erledigt* und
  *Streichen*. Darunter, was danach kommt, was erledigt ist, was an einem früheren Tag
  liegen blieb („Heute noch“ holt es auf heute – sonst plant Claude es neu) und der
  Tagesbedarf bis zur Prüfung.
- Sonst: der nächste Termin und **wie viel bis zu den nächsten Sitzungen offen ist**, in
  Minuten – fällige Anki-Karten (je etwa 10 Sekunden) plus die Lektüre, die bis zur nächsten
  Sitzung ihres Kurses gelesen sein soll. Überfälliges zählt nicht mit, es steht als
  „1 überfällig“ daneben. Darunter ein **Vorschlag**: zuerst der Text mit der frühesten
  Frist („Lesen“), sonst die Anki-Karten des Kurses mit den meisten fälligen. `Enter` führt
  den Vorschlag aus.
  Hat ein Kurs ein Prüfungsdatum, steht stattdessen gross der **Tagesbedarf nach Plan**: wie
  viele Minuten am Tag es braucht, damit bis zur Prüfungsphase alles steht, gegen deine
  Lernzeit heute (Einstellungen › Lernzeit). Daneben die Kurse, die *hinten* oder *knapp*
  sind – ein Klick öffnet den Kurs. Was bis zu den nächsten Sitzungen fällig ist, steht
  weiter darunter.
- In der ersten Woche eine kurze Checkliste: Stundenplan, Claude, erste Aufnahme.

Darunter bis zu drei **Module**: *Lektüre bis zur nächsten Sitzung*, *Diese Woche*, *Offene
Fragen* (alle ?-Stellen aus Vorlesungen und Texten) und *Fortschritt je Kurs* (Anki). Welche
und in welcher Reihenfolge: „Startseite anpassen“ ganz unten – ein- und ausschalten,
ziehen. Ab Werk Lektüre und Woche. „Karten öffnen“ im Kopf von *Fortschritt* führt zur
Kartenübersicht. Hell oder dunkel richtet sich nach dem System.

![Heute im dunklen Modus](bilder/heute-dunkel.png)

**Woche.** Die Termine der Woche als Raster in den Kursfarben: ✓ aufgenommen, blass
vergangen, umrandet Hinweise wie Prüfungen oder Abgaben. Heute ist rot markiert, eine Linie
zeigt die Uhrzeit. Oben die Zeile *Lesen*: welcher Text an welchem Tag fällig ist. Ein
Klick auf einen Termin öffnet den Kurs, ein Klick auf einen Text den Reader. ‹ Heute ›
blättert.

Gibt es für die Woche einen **Wochenplan**, wird aus *Lesen* die Zeile **Plan**: pro Tag
die Blöcke in ihrer Reihenfolge, mit kurzem Titel und Minuten, in der Farbe ihres Kurses –
erledigte grau mit Haken, der nächste von heute umrandet. Texte mit Frist, die in keinem
Block stecken, stehen gestrichelt an ihrem Fristtag; so geht keiner verloren. Rechts im
Tageskopf die geplante Zeit (über der Lernzeit des Tages in Gelb), oben „Gelernt 6 h 20 ·
geplant 9 h 15 · 3 von 21 erledigt“. *Gelernt* ist die Fokuszeit deiner
[Lernsitzungen](#lernsitzung) in dieser Woche (Pausen zählen nicht), *geplant* die Summe der
Blöcke; deine Lernzeit der Woche steht im Tooltip. Ein Klick auf einen Block zeigt, was er ist und wann er fertig
ist, mit *Start*, *Erledigt* und *Streichen*. Ohne Plan steht über dem Raster „Noch kein
Plan für KW 44“ mit **Mit Claude planen** (kopiert den Prompt *Woche planen*).
**Anzeigen** blendet Zeilen (Plan, Anki im Plan, Texte mit Frist, Termine) und einzelne
Kurse aus – ein Punkt am Knopf heisst, etwas ist ausgeblendet.

![Woche: Termine als Raster in den Kursfarben, darüber die Texte, die an dem Tag fällig sind](bilder/woche.png)

**Stundenplan.** Woche → ⋯ → „Stundenplan importieren …“ (solange keiner da ist, auch als
Knopf in der leeren Woche) liest eine Kalenderdatei (UniPortal, Google, iCloud, Outlook).
Danach ordnest du jeden Titel einem Kurs zu – als **Vorlesung** (aufnehmbar), **Hinweis**
(Prüfung, Frist) oder **ausblenden**. Die App schlägt die Zuordnung vor, auch bei
abweichenden Namen. Ebenfalls unter ⋯: „Neu importieren“ ersetzt die Termine und behält die
Zuordnung, „Zuordnung“ ändert sie später, „Entfernen“ nimmt den Stundenplan heraus. Eine
Aufnahme aus dem Kalender heisst automatisch z.B. „VL05 Nachfrage I“ (Nummer + Thema).

**Mitteilungen.** Beginnt eine Vorlesung aus dem Stundenplan (oder den Wochenterminen eines
Kurses), die noch nicht aufgenommen ist, meldet sich die App – standardmässig 5 Minuten
vorher. Ein Klick auf die Mitteilung legt die Vorlesung an und startet die Aufnahme.
Während einer Aufnahme kommt keine. Das geht, solange ein Fenster der App offen ist, auch
im Hintergrund oder minimiert. Ein- und ausschalten und den Vorlauf ändern unter
Einstellungen; dort gibt es auch eine Probe-Mitteilung. Beim ersten Mal fragt macOS bzw.
Windows, ob die App Mitteilungen senden darf.

**Kurse.** Ein Klick auf einen Kurs in der Seitenleiste öffnet die Kursseite. Oben die
nächste Sitzung und wie viele Karten fällig sind. Darunter links, was zu tun ist und wo jede
Sitzung steht, rechts in einer schmalen Spalte der Stand bis zur Prüfung. Ist das Fenster
schmal, steht die Spalte oben.

**Die Spalte rechts** zeigt nur, was es für den Kurs gibt:

- **Prüfung:** „in 49 Tagen“, darunter Datum, Form und ECTS. Ein Klick öffnet *Prüfung und
  Lernweise*; „Lernweise ▸“ klappt auf, wie du den Kurs lernst (aus dem Kursprofil, das du
  mit Claude anlegst – siehe [Ausprobieren](#3-ausprobieren)). Ohne Profil gilt die Prüfung
  aus dem Stundenplan (Hinweise wie „PRÜFUNG: Mikroökonomie I“).
- **Prüfungsfest:** wie viele Sitzungen schon ● prüfungsfest stehen („2 von 7“), ein Zeichen
  pro vergangener Sitzung, darunter, welche beim letzten Abfragen gewackelt haben oder eine
  Lücke zeigten und welche du nie abgefragt hast. Deine Altklausuren stehen dort zum Öffnen.
- **Lernzeit bis zur Prüfungsphase:** ob es reicht – *im Plan*, *knapp* oder *7 h hinten* –,
  ein Balken Zeit gegen Arbeit und wie viele Minuten am Tag nötig sind. Ein Klick zeigt die
  Rechnung: offene Lektüre (nach Leseweise, in deinem gemessenen Lesetempo), Nachbereiten bzw.
  Nachholen jeder Sitzung, die noch nicht ◑ ist (auch der kommenden), neue Karten (mit einem
  Kartenbudget aus dem Profil höchstens so viele, wie hineinpassen), Wiederholen und die Tage
  ohne Lernzeit (Blockseminare). Gerechnet wird mit deiner Lernzeit bis dahin, geteilt unter
  den Kursen nach ihrer Zeit pro Woche; die Prüfungsphase selbst bleibt fürs Abfragen frei.
  Was wegfällt, entscheidest du mit Claude (Prompt *Woche planen*).
- **Neue Karten:** wie viele neue im Kursdeck warten und wie viele aus den kommenden
  Sitzungen noch dazukommen. Passen sie nicht ins Budget, steht es da, mit **Mit Claude
  auswählen**. Darunter „In Anki lernen“, „Alle Karten“ und wie alt der Anki-Stand ist.
- **Mit Claude:** kopiert einen Ablauf für den ganzen Kurs – Vertiefen, Abfragen,
  Probeklausur oder Sprechen, dazu die Blöcke aus deinem Profil –, du fügst ihn in Claude ein.
  Neu dabei: **Standort** (etwa 5 Minuten) – „Sind wir auf dem richtigen Weg?“ Claude fragt
  zuerst, wie es aus deiner Sicht läuft, und antwortet dann in höchstens zehn Zeilen mit
  Zahlen: reicht die Zeit bis zur Prüfung, bleibt es hängen, lernst du, was geprüft wird.
  Grundlage ist, wie viel pro Thema sitzt – Karten in Anki, die gelernt und nicht fällig
  sind, und was beim [Abrufen](#abrufen-aus-der-lernfassung) zuletzt sass; Lektüre steht als
  „gelesen“ daneben. Auf Wunsch fragt Claude drei Dinge ab, die als sicher gelten, und
  macht am Ende höchstens einen Vorschlag; geändert wird nur mit deinem Okay. Ohne Kurs
  (in Claude über „+“) geht der Standort über alle Kurse mit Prüfung, und *Woche planen*
  beginnt damit.

**Landkarte und Lernablauf.** Damit die Karten nicht dein erster Kontakt mit dem Stoff sind,
gibt es pro Sitzung einen festen Ablauf: **1** die Landkarte des Kurses anschauen (eine
Seite: Leitfrage, ein Satz pro Sitzung, die Linien durch den Kurs), **2** die
Sitzungsübersicht lesen (halbe Seite), **3** in Anki die Karten der Stufe 1 (Gerüst,
Klausurfragen, Personen, Grundbegriffe), **4** Stufe 2 (Argumente, Zusammenhänge), **5** eine
Klausurfrage beantworten.

- Die **Landkarte** steht ganz oben auf der Kursseite, eingeklappt; ein Klick klappt sie auf.
  „Landkarte erstellen“ kopiert einen fertigen Prompt für Claude, Claude schreibt sie über
  Morpha zurück. Liegen im Kursordner unter `_Notizen` schon `00_Landkarte.md` und
  `01_Sitzungen_kurz.md` (ein Abschnitt `## VL06 · …` pro Sitzung), holt „Einlesen“ sie
  herein – auch die Übersichten von Sitzungen ohne Aufnahme.
- In der Liste **Sitzungen** zeigen fünf kleine Punkte, wie weit der Ablauf ist (grün =
  erledigt). Aufgeklappt stehen die fünf Schritte, die **Übersicht** (mit Hinweis
  „Vorschau“, wenn sie ohne Folien geschrieben ist) und die **Karten je Stufe**. Schritt 1
  und 2 hakst du selbst ab, 3 und 4 sind erledigt, sobald in Anki keine Karte der Stufe mehr
  neu ist, 5, sobald Claude dich zur Sitzung abgefragt hat.
- **Lernen: Stufe 1** legt in Anki ein gefiltertes Deck an – die fälligen Karten der Stufe
  und höchstens so viele neue, wie dein Kartenbudget erlaubt. Stufe 2 kommt dran, wenn Stufe 1
  erledigt ist. Die Stufen sind Tags `stufe::1` bis `stufe::3` an den Karten; ohne sie steht
  „nicht eingeteilt“, und „Karten in Stufen einteilen“ kopiert den Prompt dafür.
- Die vier Prompts (Landkarte, Übersicht, Stufen, Klausurfrage) lassen sich unter
  Einstellungen → *Prompts zum Lernablauf* anpassen. In Claude gibt es sie auch über „+“ →
  Morpha.

**Als Nächstes** zeigt bis zu drei Dinge, das wichtigste mit Knopf: eine laufende oder
unterbrochene Aufnahme, die letzte Aufnahme ohne Transkript („Transkribieren“), fehlende
Folien, die Lektüre bis zur nächsten Sitzung, Überfälliges, fällige Karten und verpasste
Sitzungen zum Nachholen. Ist nichts offen, steht da „Bis Montag ist nichts offen“.

**Sitzungen** ist eine Liste aller Sitzungen bis zur Prüfung, jede genau einmal: vorn der
Stand (○ offen, ◔ gehört, ◑ verstanden, ◕ im Gedächtnis, ● prüfungsfest – die Bedeutung
zeigt der Tooltip), Nummer, Datum, Thema, rechts höchstens ein Hinweis, was fehlt (*läuft*,
*ohne Aufnahme*, *Folien fehlen*, *kein Transkript*, *wackelig* oder *Lücke* aus der letzten
Abfrage, „23 min lesen“, „✓ gelesen“) und ganz rechts die neuen Karten im Unterdeck der
Sitzung. Eine rote Linie markiert heute, eine Trennzeile den Beginn von Festigen und
Prüfungsphase, am Ende steht die Prüfung. ◔ kommt von selbst mit der Aufnahme, ◕, wenn das
Unterdeck kaum noch neue Karten hat und gehalten ist; ◑ trägt Claude nach dem Nachbereiten
ein. Nach *Abfragen*, *Probeklausur* oder *Sprechen* trägt Claude pro Sitzung ein, wie es
sass – sicher, wackelig oder Lücke. ● heisst: die letzte Abfrage war sicher; wackelt eine
spätere, ist das ● wieder weg.

Ein Klick klappt die Sitzung auf: die Aufnahme (⋯ mit *Bearbeiten* und *Löschen*), die Texte
(⋯ mit Leseweise, *Als gelesen markieren*, *Aufgabe entfernen*), das Unterdeck mit Balken,
die Abfragen mit Datum, den Stand von Hand setzen (noch einmal anklicken nimmt ihn zurück)
und *Mit Claude nachbereiten* oder *Abfragen*. Eine Aufnahme, die zu keinem Termin gehört,
steht als eigene Zeile an ihrem Datum; ein Klick öffnet sie.

Hat ein Kurs keinen Stundenplan und keine Prüfung, zeigt *Sitzungen* einfach die
Vorlesungen, die neueste oben, und die Spalte rechts nur Karten und *Mit Claude*. Ganz unten
eingeklappt die **Texte** des Kurses und **Älteres** (gelesene Aufgaben). Eine alte Prüfung
markierst du bei den Texten mit ⋯ › *Altklausur*: Sie steht dann unter Prüfungsfest, Claude
stellt Fragen und Probeklausuren in ihrem Stil, und ⋯ › *Mit Claude als Probeklausur*
kopiert den Ablauf, um sie selbst zu schreiben und korrigieren zu lassen.

**Lernfassung.** Deine eigene Zusammenfassung eines Kurses, als PDF, liest du in Morpha wie
jeden Text: aufnehmen (in den Kurs ziehen oder *Neu* › *Text*), dann bei den Texten ⋯ ›
*Lernfassung*. Sie steht dann in der Seitenleiste eingerückt unter dem Kurs, ein Klick öffnet
sie dort, wo du aufgehört hast. Markieren, Notizen und Stift gehen wie im Reader überall, auch
in Tabellen: Die Auswahl bleibt in der Zelle. Hat die PDF keine Lesezeichen, liest Morpha
die Kapitel aus den Überschriften – das Seitenleisten-Symbol links oben zeigt sie, ein Klick
springt hin. Claude sieht deine Markierungen. Hast du sie überarbeitet, liest du die neue
Fassung in denselben Text ein – Markierungen und dein Stand ziehen mit (siehe
[Neue Fassung einlesen](#neue-fassung-einlesen)).

![Kursseite: links „Als Nächstes“ und die Sitzungen mit ihrem Stand, rechts Prüfung, prüfungsfest, Lernzeit und neue Karten](bilder/kurs.png)

- **Aufnehmen** legt die nächste Vorlesung an (höchste VL-Nummer + 1) und nimmt sofort auf.
- **+** legt eine Vorlesung (mit oder ohne PDF, PowerPoint vorher als PDF exportieren),
  einen Text oder eine Lese-Aufgabe an oder holt PDFs aus dem Kursordner.
- **⋯** am Kurs: *Plan & Ordner*, *Prüfung und Lernweise* (Datum, Form, Format, ECTS,
  Lernweise und Zeit pro Woche von Hand; ohne eigenes Datum gilt das aus dem Stundenplan
  und zieht mit, wenn er sich ändert), *Umbenennen*, *Farbe*, *Archivieren* (der Kurs rutscht ins
  Archiv der Seitenleiste und zählt bei „offen“ nicht mehr mit – fürs nächste Semester),
  *Entfernen* (die Vorlesungen bleiben, nur ohne Kurs). Heisst ein Kurs nach dem Umbenennen
  wie ein anderer, werden beide zusammengelegt.
- Eine Sitzung anklicken klappt sie auf, einen Text anklicken öffnet ihn. Fährt man über
  eine Zeile, erscheint rechts ⋯ mit *Bearbeiten* (Titel und Kurs), *Umbenennen*, *Löschen*.
- **Plan & Ordner:** der Ordner, in dem die Folien des Kurses landen, und Wochentermine
  für Kurse, die nicht im Stundenplan stehen. Mit Kursordner zeigt der Recorder die
  neuesten PDFs daraus (bis zwei Ebenen tief); ein Klick hängt sie an – bewusst nicht
  automatisch, sonst landen die Folien von letzter Woche an der neuen Vorlesung.

## Lernsitzung

Ein Timer fürs Lernen: Fokus, Pause, Weiter – und Morpha bleibt dabei im Hintergrund, damit
Anki oder der Text vorn sein kann.

**Starten.** *Lernen* in der Seitenleiste oder im Kopf von *Heute* öffnet das Startfenster:
- **Kurs** – optional. *Ohne Kurs* ist es ein reiner Lerntimer; mit Kurs kann Morpha gleich
  das Kursdeck in Anki öffnen.
- **Rhythmus** – *Pomodoro* (25 min Fokus, 5 Pause, nach 4 Runden 15), *50/10*, *Am Stück*
  (eine Dauer oder „bis 16:00“) oder *Eigene* (Fokus, Pause, lange Pause, nach wie vielen
  Runden). Morpha merkt sich die Wahl pro Kurs.
- **Ende** – nach so vielen Runden, oder leer: offen, bis du beendest.
- **Öffnen** – was gleich mit aufgeht (Anki mit dem Deck, der Text im Reader).
- **Klang** – *Still*, Rauschen (weiss, rosa, braun), deine *Musik-App* oder eigene
  Musikdateien, mit Lautstärke.
  Klang läuft nur im Fokus, die Pause bleibt still.

Aus der **Woche**: *Start* auf einem Block von heute öffnet dasselbe Fenster, schon mit Kurs
und so vielen Runden, wie in den Block passen. *Nur öffnen* öffnet ihn wie früher ohne Timer.

Aus **Anki** (Morpha-Add-on ab 0.16): Im Menü *Extras* startet **Morpha: Lernsitzung
starten** (`⌘⇧L`, Windows `Strg+Shift+L`) sofort – mit dem Kurs des Decks, das gerade offen
ist, und dem Rhythmus, den du zuletzt für diesen Kurs gewählt hast. **Morpha: Lernsitzung …**
öffnet ein kleines Fenster mit Kurs, Rhythmus und Runden. Morpha muss dafür laufen (es hält
Uhr, Klang und Wächter); ist es zu, fragt Anki, ob es Morpha öffnen soll. Läuft eine
Sitzung, stehen im selben Menü *Anhalten*/*Fortsetzen* und *Beenden*.

**Während der Sitzung.** Endet ein Fokus, beginnt die Pause sofort, mit Gong und Mitteilung.
Nach der Pause wartet der Timer auf **Weiter** – so läuft keine Runde ohne dich. Weiter,
Pause und Beenden gehen an drei Orten:
- **Menüleiste** (Mac; Windows: Symbol in der Taskleiste): die Restzeit („● 18:42“,
  „Pause 4:12“) und ein Menü mit Pause, Weiter, Phase überspringen, 5 Minuten länger,
  Beenden und *Morpha öffnen*. Das Symbol gibt es nur, solange eine Sitzung läuft.
- **Anki** (Morpha-Add-on ab 0.12): im Fokus eine feine Linie und leise die Restzeit, in der
  Pause und beim Warten eine Zeile mit *Weiter* und *Beenden*; ab 0.16 auch Anhalten und
  Beenden im Menü *Extras*.
- **Morpha**: eine Leiste oben im Fenster; beim Warten startet `Enter` die nächste Runde.

Morpha holt sich dabei nie selbst nach vorn. Schliesst du das Fenster (Mac), läuft die
Sitzung weiter; Beenden der App fragt nach. Auch nach einem Neustart ist sie an derselben
Stelle wieder da. Während einer Aufnahme bleibt alles still: kein Klang, kein Gong, keine
Mitteilungen.

**Ende.** Nach der letzten Runde fragt Morpha „Noch eine Runde?“. Danach steht auf *Heute* der
**Rückblick**: Fokuszeit, Runden, Karten (wie viele du in Anki bewertet hast), Ablenkungen,
dazu „Wie lief’s?“ und – wenn die Sitzung von einem Block kam – **Block erledigt**. Die
Fokuszeit zählt in der Woche als *Gelernt*.

**Eigene Musik.** Unter Einstellungen › Lernzeit einen Spotify- oder Apple-Music-Link
eintragen und als Klang *Musik-App* wählen. Beim ersten Fokus geht die Playlist auf (Spotify
spielt gleich, bei Apple Music startest du sie beim ersten Mal selbst). Am Mac hält die Musik
in der Pause an und spielt mit *Weiter* weiter; beim ersten Mal fragt macOS, ob Morpha das
darf. Windows: nur öffnen.

**Eigene Dateien.** Im Fenster *Lernen* bei *Klang* › *Dateien hinzufügen …* oder *Ordner
hinzufügen …* – während der Sitzung auch im Klang-Menü der Leiste (Lautsprecher) unter
*Eigene Musik* › *Hinzufügen …* – wählst du Dateien oder einen ganzen Ordner (MP3, WAV, M4A, AAC, FLAC, AIFF,
OGG, Opus; bis 1 GB pro Datei, auch lange Mixe). Die Titel stehen danach im Menü. Ein Klick setzt das
Häkchen oder nimmt es weg, *Alle* wählt alle. Gespielt werden die angehakten der Reihe nach;
mit *Wiederholen* geht es danach von vorn (ein einzelner Titel läuft als Schleife), ohne ist
nach dem letzten Titel Ruhe. Eine neue Sitzung beginnt beim ersten Titel von vorn – mit
*Zufällig starten* an einer zufälligen Stelle, damit du bei einem Mix von Stunden nicht immer
den Anfang hörst (Titel ab 10 Minuten mittendrin, kürzere von ihrem Anfang). In der Pause
blendet die Musik aus und spielt im nächsten Fokus an derselben Stelle weiter. Morpha gleicht die Lautstärke der Titel an. WAV, AIFF und FLAC
werden beim Hinzufügen verkleinert. Die Dateien bleiben auf deinem Rechner und kommen nicht
mit, wenn du Vorlesungen teilst.

**Ablenkungen.** Unter Einstellungen › Lernzeit › *Ablenkende Apps* wählst du aus den
laufenden Apps die, die dich ablenken (z. B. Nachrichten, Telegram, ein Browser). Ist eine
davon im Fokus 20 Sekunden lang vorn, kommt eine Mitteilung „Fokus läuft noch · 14 min“,
danach 5 Minuten Ruhe. Gesperrt wird nichts, und Websites sieht Morpha nicht – nur Apps.
Anki und Morpha zählen nie. Der Rückblick nennt, wie oft und wie lange.

**Fokus von macOS** (nur Mac). Einstellungen › Lernzeit › *Fokus einschalten* schaltet beim
Start einen Fokus ein und am Ende aus. macOS lässt das nur über Kurzbefehle zu: In der App
*Kurzbefehle* zwei anlegen, „Morpha Fokus an“ (Aktion *Fokus festlegen* → z. B. *Nicht
stören* ein) und „Morpha Fokus aus“ (dasselbe, aus). Andere Namen trägst du in der
Einstellung ein; fehlt einer, ist das Feld rot, mit *Kurzbefehle öffnen*.

## Abrufen aus der Lernfassung

Wiederlesen fühlt sich nach Lernen an, Abrufen bringt es: Morpha fragt deine
[Lernfassung](#heute-woche-und-kurse) Stück für Stück ab, du antwortest aus dem Kopf und
hältst mit einer Taste fest, ob es sass. Danach weiss Morpha, was sitzt, und im zweiten
Durchgang kommt nur noch der Rest.

**Was abgefragt wird.** Morpha liest es selbst aus der PDF, ohne Einrichten: jede Zeile
einer Tabelle (links die Frage, rechts die Antwort, etwa deine *Ketten*), jede *Abbildung*
mit *Zu sehen / Bedeutet / Falle*, jedes Paper mit seinen Leitfragen Q1–Q5 und jede
Prüfungsfrage *F 2.1 … (8 Points)* mit ihrem Antwortgerüst. Damit das klappt, braucht die
Lernfassung diesen festen Aufbau: Kapitel als Überschriften (mit *(VL 2)* im Titel, dann
weiss Morpha, zu welcher Sitzung sie gehören), Tabellen mit fetter Kopfzeile, Abbildungen
mit der Unterschrift *Abbildung 2.1: …*, Prüfungsfragen mit Punkten und ein Teil
*Antwortgerüste* mit denselben Nummern.

**Wo es losgeht.**
- In der Seitenleiste: mit der Maus über die *Lernfassung* fahren, rechts erscheint *Abrufen*.
- Im Reader einer Lernfassung oben: *Abrufen*.
- Im Wochenplan: Blöcke *Abfragen* und *Probeklausur* eines Kurses mit Lernfassung haben
  *Abrufen* als Hauptknopf – mit dem Kapitel der Sitzung schon gewählt bzw. gleich als
  Probeklausur. Über *Start* läuft dabei der Timer einer [Lernsitzung](#lernsitzung) mit.
- Auf der Kursseite: in der aufgeklappten Sitzung *Abrufen* (das Kapitel dieser Sitzung);
  rechts steht, sobald du abgerufen hast, wie viel aus der Lernfassung sitzt – ein Klick
  öffnet das Abrufen.

**So läuft es.** Im Startfenster wählst du das Kapitel und was dazugehört (Ketten,
*Abbildungen erklären*, Paper, eine *Frage auf Zeit*); *Nur was nicht sass* lässt weg, was
schon sitzt oder heute schon dran war. Dann kommt eine Frage nach der anderen, die Antwort
ist verdeckt:
1. Antworte aus dem Kopf – laut, auf Papier oder getippt.
2. **Leertaste** zeigt die Antwort aus deiner Lernfassung.
3. **1** Fehlt, **2** Wackelt, **3** Sitzt – „Sitzt“ heisst: die ganze Kette mit Mechanismus,
   ohne Hilfe. Morpha speichert und zeigt die nächste Frage.

Eine Abbildung, die du schon einmal hattest, kommt zuerst nur mit dem Titel: skizzier sie,
bevor du sie siehst. Am Ende zeigt der Rückblick, was wieder dran ist; *Die fehlenden noch
einmal* holt sie gleich zurück. **Esc** beendet jederzeit, Bewertetes bleibt gespeichert.

**Verdrückt?** **←** (oder der Pfeil oben links) geht einen Schritt zurück: Die Antwort wird
wieder verdeckt, und am Anfang einer Frage nimmt es deine letzte Bewertung zurück und zeigt
die Frage davor noch einmal – so, wie du sie bewertet hast. Das geht auch aus dem Rückblick
(*Zurück zur letzten Einheit*; nach einem Esc aus Versehen: *Weiter abrufen*). Nur während
eine Probeklausur läuft, geht es nicht.

**Frage auf Zeit.** Wie in der Prüfung: nur die Frage und eine Uhr, ein Punkt = eine Minute
(*Kurzgerüst*: 3 Minuten, nur den Aufbau). Läuft die Zeit ab, wird die Uhr orange – du darfst
weiterschreiben. Tippen oder *Ich schreibe auf Papier*, dann **⌘⏎**. Danach hakst du im
Antwortgerüst ab, was in deiner Antwort steht (**1**–**9**, **⏎** weiter); was fehlt, bleibt
farbig. **Probeklausur** (zweiter Reiter): Morpha zieht Fragen quer durch die Kapitel bis
zur Punktzahl deiner Prüfung, zuerst solche, die du noch nie auf Zeit geschrieben hast –
5 Minuten Lesezeit, eine Uhr für alles, dann das Gerüst Frage für Frage.

**Antwort schreiben.** Magst du nicht sprechen, tippst du die Antwort: **T** öffnet ein
Textfeld, **⌘⏎** (oder Esc) ist fertig. Der Text steht dann über der Lösung, du kannst ihn
noch korrigieren, und er wird mit deiner Bewertung gespeichert. Mit „Claude in Morpha“
vergleicht Claude ihn mit der Lernfassung und schlägt eine Bewertung vor.

**Antwort aufnehmen.** Statt laut für dich zu antworten, kannst du mit **R** ins Mikrofon
sprechen (R oder Leertaste beendet, höchstens 5 Minuten). Morpha schreibt es auf deinem Mac
um und löscht den Ton gleich danach; den Text kannst du vor dem Bewerten korrigieren.
Während eine Vorlesung aufnimmt, geht das nicht – das Mikrofon gehört dann dem Hörsaal.

**Claudes Vergleich.** Mit „Claude in Morpha“ legt Claude deine geschriebene oder
gesprochene Antwort neben die Lernfassung: *Genannt*, *Fehlt* (nur als Frage – die Lösung
zeigt die Lernfassung) und *Ungenau*, dazu eine Bewertung als Vorschlag. Was du sagst, das
in der Lernfassung gar nicht steht, kommt unter *Nicht in der Lernfassung – selbst prüfen*:
Claude beurteilt es nicht, und an der Bewertung ändert es nichts. Besserst du die Antwort
nach, als die Lösung schon offen war, steht beim Ergebnis *Nach der Lösung geändert*.

**Auf Englisch antworten.** Ist deine Prüfung englisch, übst du am besten auch so: Stell
im Start *Antworten auf* auf *Englisch* oder drück **S** (während des Abrufens oben rechts
*DE | EN*). Morpha schreibt deine gesprochene Antwort dann englisch um, und mit *Claude in
Morpha* kommt auch Claudes Rückmeldung auf Englisch. Die Fragen und Lösungen aus deiner
Lernfassung bleiben, wie sie sind. Morpha merkt sich die Sprache pro Kurs.

**Nicht verstanden? Claude fragen.** Sobald die Lösung zu sehen ist (bei einer Frage auf Zeit
das Antwortgerüst), drück **F** oder *Claude fragen*: Rechts geht ein Gespräch auf, die Lösung
bleibt links stehen. Schreib, was dir unklar ist – Claude kennt die Frage, die Lösung, deine
Antwort und seinen Vergleich, schaut bei Bedarf in deiner Lernfassung, den Folien und dem
Transkript nach und nennt die Stelle, auf die sich die Antwort stützt. **⏎** schickt, **Esc**
schliesst; das Gespräch bleibt bei der Frage, **F** holt es zurück. Bewerten geht wie immer,
und an deinem Stand ändert das Gespräch nichts. Danach findest du es unter *Claude* ›
*Letzte Gespräche*. Dafür muss *Claude in Morpha* in den Einstellungen an sein.

**Was danach passiert.** Hast du ein ganzes Kapitel abgerufen, steht bei der Sitzung im
Kurs, wie es sass (sicher, wackelig oder Lücke), und der Block *Abfragen* von heute hakt
sich ab. Im Reader markiert ein Punkt am Rand, was fehlte, ein Ring, was wackelte. Die Zeit
zählt als Lernzeit des Kurses in der Woche – auch ohne Timer. Wann du wiederholst, bestimmt
dein Wochenplan, nicht Morpha.

### Neue Fassung einlesen

Deine Lernfassung wächst mit dem Semester, meist um neue Kapitel. Die neue PDF nimmst du
nicht als zweiten Text auf, sondern liest sie in denselben ein – dann bleibt alles, was du
schon damit gemacht hast.

**Übernehmen.** Hast du die PDF dort gespeichert, woher Morpha sie hat, merkt Morpha das von
selbst: Unter der Lernfassung in der Seitenleiste und oben im Reader steht *Neue Fassung
vom 2.12. · 92 S.* mit **Übernehmen**. Bist du gerade am Abrufen, wartet der Hinweis, bis du
fertig bist. Liegt die neue Fassung woanders, nimm im Reader ⋯ › *Neue Fassung …* (oder
dasselbe bei den Texten auf der Kursseite) und wähl die PDF aus. Von selbst ersetzt Morpha
nie etwas; die alte PDF bleibt gesichert.

**Was mitzieht.** Markierungen, Notizen, Striche, Kernaussagen, was du schon gelesen hast,
und dein Stand beim Abrufen – auch wenn ein Kapitel ein paar Seiten nach hinten gerutscht
ist. Danach steht oben eine Zeile, was sich geändert hat, etwa *92 S., 9 dazu · 46 neue
Einheiten, 2 mit geänderter Antwort · 1 Markierung mitgezogen*.

**Lage prüfen.** Hast du einen Satz umgeschrieben oder gestrichen, findet Morpha eine
Markierung darin nicht sicher wieder. Sie bleibt dann an der wahrscheinlichsten Stelle und
steht in den Anmerkungen mit *Lage prüfen*; angeklickt zeigt sie, wo sie in der alten
Fassung lag. *Passt so* lässt sie, wo sie ist, *Verschieben* setzt sie neu, *Mit Claude*
lässt Claude die Stelle im neuen Text suchen.

**Neu in dieser Fassung.** *Neues abrufen* in der Zeile nach dem Übernehmen öffnet das
Abrufen mit dem Schalter *Neu in dieser Fassung*: nur die Einheiten, die neu dazugekommen
sind (er steht auch sonst im Startfenster, solange es Neues gibt). Was du schon abgerufen
hast, behält seinen Stand. Hast du eine Antwort geändert, trägt die Einheit die Marke
*geändert* und kommt bei *Nur was nicht sass* wieder – dein altes „Sitzt“ galt ja der alten
Antwort. Auf der Kursseite steht bei der Sitzung, wie viel dort neu abzurufen ist.

**Mit Claude.** Frag *„Haben wir die neuste Lernfassung?“* – Claude sieht, ob die Datei
neuer ist, und liest sie nach deinem Okay ein. Hat sich eine Frage nur leicht verändert,
legt Claude dir alte und neue nebeneinander vor und fragt, ob es dieselbe ist; dann zählt
dein bisheriger Stand für die neue. Auch Markierungen mit *Lage prüfen* klärt Claude mit dir
(*Aufräumen*).

### Mündlich üben

Für eine mündliche Prüfung hilft Ablesen wenig: Du musst frei sprechen, in einer Ordnung, und
Nachfragen standhalten. Hat deine Lernfassung *Gruppenfragen*, gibt es im Startfenster von
Abrufen neben *Kapitel* den Reiter **Mündlich**. Kurse ohne Gruppenfragen sehen davon nichts.

**Was die Lernfassung dafür braucht.** Pro Gruppenfrage drei Teile, untereinander:
- eine Überschrift *G 3.1 · Titel* in fetter Schrift am Rand (*G*, Kapitelnummer, Punkt,
  laufende Nummer, Mittelpunkt, ein kurzer Titel),
- darunter die Frage als Zitat,
- dann eine Tabelle mit der Kopfzeile *Baustein | Inhalt* – das ist die Lösung, die Morpha
  verdeckt hält.

Dazu einmal im Dokument eine Liste *So antwortest du*: nummeriert, pro Schritt ein fetter
Name und eine Erklärung (*1. **Antwort** in einem Satz …*). Das ist dein Antwortschema für
alle Gruppenfragen; fehlt es, nimmt Morpha Antwort, Argument, Stärkster Einwand, Erwiderung,
Verbindung. Das Datum der Sitzung darf im Kapiteltitel vorn oder hinten stehen –
*(23.09., Online-Lecture I)* genauso wie *(23.09.)* –, dann weiss Morpha, zu welcher Sitzung
ein Kapitel gehört.

**Feste Prüfungsfragen.** Gibt die Dozentin eine Liste fester Fragen heraus, aus denen in
der Prüfung eine gestellt wird, kommen sie in einen eigenen Teil vor den Kapiteln, dessen
Titel das Wort *Prüfungsfragen* enthält (etwa *Die zwölf Prüfungsfragen*). Pro Frage eine
Überschrift *P 3 · Titel (Kap. 4)* in der Grösse der anderen Zwischentitel, darunter die
Frage als Zitat und die Tabelle *Baustein | Inhalt*; ein Absatz oder eine weitere Tabelle
dazwischen zählt zur Lösung. *(Kap. 4)* sagt, zu welchem Kapitel die Frage gehört. Im
Reiter *Mündlich* steht dann zuoberst *Die 12 Prüfungsfragen*, **Noch eine Frage ziehen**
bleibt bei ihnen, und die Probeprüfung zieht nur aus ihnen – die Gruppenfragen üben weiter
die Kapitel. Auf der Kursseite heisst die Zeile dann *Mündlich*.

**Wo es losgeht.** Wie sonst beim Abrufen, dazu:
- Im Wochenplan an Blöcken *Sprechen*: *Abrufen* öffnet gleich *Mündlich*, beim Kapitel der
  Sitzung des Blocks. *Mit Claude* bleibt daneben, wenn du lieber mit Claude sprichst.
- Auf der Kursseite rechts die Zeile *Gruppenfragen*: wie viele sitzen, wackeln, fehlen und
  nie dran waren – ein Klick öffnet *Mündlich*.

**Eine Frage durchgehen.** Wähl ein Kapitel und eine Gruppenfrage (daneben steht, wie sie
zuletzt sass) und *Anfangen*. Du siehst nur die Frage und eine Uhr bis 3:00; danach wechselt
sie die Farbe und läuft weiter. Sprich deine Antwort nach dem Schema:
- laut für dich, dann **Leertaste**,
- ins Mikrofon (**R**, noch einmal R zum Beenden) – Morpha schreibt es auf deinem Mac um,
- oder Stichworte tippen (**T**, fertig mit **⌘⏎**).

Dann hakst du die fünf Schritte ab, die in deiner Antwort waren (**↑ ↓** wählen,
**Leertaste** hakt ab); rechts stehen die Bausteine aus deiner Lernfassung zum Vergleich.
Alle fünf heisst *Sitzt*, drei oder vier *Wackelt*, weniger *Fehlt* – **⏎** übernimmt das,
**1**/**2**/**3** entscheidest du selbst. Nur Positionen aufzählen heisst übrigens: Schritt 1
fehlt.

**Ziehen.** In der Prüfung wählst du nicht, du wirst gefragt. *Eine Frage ziehen* nimmt
zufällig eine, zuerst aus denen, die nie dran waren oder nicht sitzen und heute noch nicht
dran waren, und fängt gleich an. Im Rückblick zieht *Noch eine Frage ziehen* die nächste –
gut für zehn, fünfzehn Minuten am Tag.

**Nachfragen.** Mit *Claude in Morpha* (Einstellungen › Claude) und einer Antwort als Text
(aufgenommen oder getippt) steht beim Abhaken **Nachfragen** (**N**). Claude fragt dann wie
der Prüfer nach – eine Frage pro Runde, aus dem Stoff des Kapitels: Was würde jemand
einwenden, überzeugt Sie das, wie passt das zu einer anderen Sitzung. Die Lösung verrät
Claude nicht, und gelobt wird nicht. Du antwortest mit **R** oder **T**, höchstens drei
Runden; **U** geht früher zum Urteil. Das Urteil zeigt, was du genannt hast, was fehlt und
was ungenau war, dazu Claudes Vorschlag – **⏎** übernimmt ihn, **1**/**2**/**3** entscheidest
du; **Leertaste** zeigt die Bausteine.

**Probeprüfung.** Die Zeile unter den Gruppenfragen spielt die Prüfung durch: Morpha zieht
eine Frage aus allen, du sprichst bis zu 5 Minuten am Stück (die Aufnahme läuft von Beginn
an; **R** beendet früher), ohne Schema und ohne Bausteine. Dann fragt Claude nach, bis die Uhr
10:00 zeigt. Am Ende steht eine Einschätzung mit Note (1–6, in halben Noten), Begründung und
zwei Verbesserungen. Gespeichert wird erst, wenn du die Frage mit **1**/**2**/**3** bewertest
oder Claudes Vorschlag mit **⏎** übernimmst – bis dahin ist *Fertig* aus, und Schliessen fragt
nach. Danach siehst du Claudes Urteil und die Bausteine zum Nachlesen. Die Probeprüfung
braucht *Claude in Morpha* und das Mikrofon; ohne Claude steht dort ein Hinweis.

**Tasten.** **Leertaste** fertig gesprochen bzw. Schritt abhaken, **R** aufnehmen, **T**
tippen, **↑ ↓** Schritt wählen, **1**/**2**/**3** bewerten, **⏎** Vorschlag übernehmen,
**N** Nachfragen, **U** zum Urteil bzw. zur Einschätzung, **←** zurück, **Esc** beenden.

**Ohne Claude, ohne Mikrofon.** Durchgehen und Ziehen gehen immer: ohne Mikrofon laut für
dich oder getippt, ohne Claude mit Abhaken und den Bausteinen. Nachfragen brauchen Claude und
eine Antwort als Text (getippte Stichworte reichen), die Probeprüfung Claude und das
Mikrofon. Während eine Vorlesung aufnimmt, gehört das Mikrofon dem Hörsaal – dann bleiben
laut und getippt.

**Was danach passiert.** Jede Gruppenfrage weiss, wie sie zuletzt sass. Hat jede Gruppenfrage
eines Kapitels ein Ergebnis – über mehrere Tage verteilt genügt –, steht bei der Sitzung im
Kurs, wie es fürs Sprechen sitzt, und der Block *Sprechen* von heute hakt sich ab. Im Reader
markiert ein Punkt am Rand, welche Gruppenfrage fehlte, ein Ring, welche wackelte.

## Lernziele

Eine Lernfassung schreibt man zum Lesen – abgefragt wird man in der Prüfung aber anders.
Mit **Lernzielen** lernst du, was die Prüfung von dir verlangt: Claude liest einmal alles
Material eines Kurses und legt dir eine **Landkarte** an – was über die Prüfung feststeht,
welche Themen wie wahrscheinlich drankommen und pro Thema die Dinge, die du können musst,
je mit zwei bis fünf **Kernpunkten**. Jeder Kernpunkt zeigt auf die Stelle, wo er herkommt
(Folie und Sekunde in der Vorlesung oder Seite im Text). Gelernt wird dann ohne Claude, mit
der Tastatur.

Dafür brauchst du *Claude in Morpha* (Einstellungen › Claude). Lernziele gibt es nur in der
App am Mac, nicht auf dem iPad.

**Was wir wissen.** Auf der Kursseite steht die Zeile *Was wir wissen*: alles, was über die
Prüfung bekannt ist – Rahmen, wie eine Aufgabe aussieht, wie bewertet wird, was Stoff ist
und was nicht, Fallen. Jede Aussage hat ein Zeichen: ✓ gesichert (steht auf einer Folie
oder wurde gesagt), ~ Annahme (abgeleitet, mit Grund), ? offen. Ein Klick auf die Quelle
springt an die Stelle. Neue Aussagen trägt Claude ein – beim Rechnen der Landkarte oder wenn
du es in Claude Desktop sagst („In der Prüfung zählt ein Argument zwei Punkte, steht in VL 1
auf Folie 3“).

**Landkarte rechnen.** Kursseite › Zeile *Lernziele* › **Landkarte rechnen**. Claude geht in
vier Schritten vor: Prüfungswissen, Themenblöcke mit Stufe (A wahrscheinlich, B möglich,
C weggelassen, X ausdrücklich nicht Stoff), Lernziele mit Kernpunkten, und zum Schluss prüft
es alles nach festen Regeln. Das dauert – gemessen **5 bis 15 Minuten** pro Kurs, je nach
Menge Material – und läuft im Hintergrund weiter, auch wenn du die Ansicht schliesst. Rechnen
ist teuer: Bei einem grossen Kurs entsprach ein Lauf rund 10 $ an Claude-Kosten; mit einem
Claude-Abo zählt er gegen deine Limits. Rechne deshalb einmal gründlich, wenn das meiste
Material da ist. *Anhalten* bricht ab, nichts geht verloren.

**Durchsehen und ändern.** Danach ist die Landkarte ein **Entwurf**. Links stehen die
Themenblöcke mit ihrer Stufe und darunter die Lernziele, rechts das gewählte mit Kernpunkten,
Quellen und Aufgaben. Geh sie Block für Block durch:
- *Titel ändern*, *Kernpunkt dazu*, einen Kernpunkt ändern oder entfernen,
- **Teilen**, wenn ein Lernziel zwei Gedanken enthält (jeder Kernpunkt kommt in genau einen
  Teil),
- **Streichen**, wenn es nicht hingehört,
- die **Stufe** eines Lernziels ändern,
- **Melden**, wenn an einer Aufgabe oder am Lernziel etwas nicht stimmt – bei der Aufgabe
  oder unten fürs ganze Lernziel. Claude sieht es sich später an (siehe *Melden, wenn etwas
  nicht stimmt*).

Morpha prüft dabei selbst, ob ein Lernziel taugt: ein Satz mit Verb oder Frage, zwei bis fünf
Kernpunkte, jede Quelle findet ihre Stelle, kein Thema, das ausgeschlossen ist, kein Titel
doppelt. Was dagegen verstösst, ist markiert und wird nicht abgefragt, bis es behoben ist.
Wenn alles passt: **Kurs auf Lernziele setzen**. Ab jetzt gilt die Landkarte, und Morpha misst
deinen Stand an den Lernzielen statt am Abrufen aus der Lernfassung. Was du geändert hast,
bleibt, auch wenn später neu gerechnet wird.

**Lernen.** *Lernen* auf der Landkarte oder auf der Kursseite neben *Lernziele*, *Block
lernen* bei einem Themenblock, oder im Wochenplan ein Block *Abfragen* dieses Kurses. Pro
Lernziel kommt eine Aufgabe, jedes Mal eine andere:
1. Antworte im Kopf oder tippe (**T**). Hängst du, gibt **H** einen Hinweis – dann zählt es
   höchstens als „wackelt“.
2. Sag mit **1** geraten, **2** halb oder **3** sicher, wie sicher du bist. Das zeigt die
   Kernpunkte.
3. Hak jeden Kernpunkt ab: genannt, ungenau, fehlt oder falsch (**1**–**9** für den
   Kernpunkt, **G U F X** für das Ergebnis). Fehlt einer, sag warum: **V** vergessen,
   **W** verwechselt, **N** nicht verstanden.
4. **⏎** speichert. Morpha rechnet das Urteil aus deinen Haken: alle Kernpunkte → sitzt,
   mindestens die Hälfte → wackelt, weniger → Lücke.

Was nicht sass, kommt am Ende des Laufs noch einmal. Hast du getippt, vergleicht Claude deine
Antwort mit den Kernpunkten und hakt vor – entscheiden tust du. **Esc** beendet jederzeit,
Bewertetes ist gespeichert. Ein Klick auf eine Quelle öffnet die Stelle; der Lauf wartet.
**S** überspringt ein Lernziel: Es zählt nicht als Versuch, dein Stand bleibt, und beim
nächsten Lauf kommt es wieder.

**Melden, wenn etwas nicht stimmt.** Fragt eine Aufgabe nach einer Grafik, die nicht
dasteht, ist sie unklar oder passt ein Kernpunkt nicht? Drück **M** (oder *Melden*), in der
Aufgabe oder beim Bewerten. Unter der Aufgabe öffnet sich *Was stimmt nicht?*: Die
Vorschläge darüber (*Grafik fehlt*, *Aufgabe unklar*, *Kernpunkt stimmt nicht*) fangen den
Satz an, mehr schreiben musst du nicht. **⏎** meldet, **Esc** bricht ab. Was du bis dahin
getippt hast, geht mit – so sieht Claude, wo du hängen geblieben bist. In der Aufgabe kommt
dasselbe Lernziel gleich mit einer anderen Aufgabe. Die gemeldete **ruht**: Bis Claude sie
angesehen hat, bekommst du zu diesem Lernziel immer eine andere. Hat es keine andere, bleibt
sie stehen – antworte trotzdem oder überspring sie mit **S**. Aus Versehen gemeldet? In der
Aufgabe nimmt **⌫** es zurück, solange *Gemeldet* dasteht. Meldest du beim Bewerten, zählt
dein Versuch wie sonst. An deinem Stand ändert Melden nichts.

**Claude sieht es sich an.** Sag in [Claude Desktop](#mit-ki-und-anki-lernen) *„Schau dir
meine Meldungen an“* (oder unter „+“ › Morpha *Meldungen ansehen*). Claude prüft jede
Meldung an der Vorlesung und sagt dir, was es gefunden hat und was es ändern würde: die
Aufgabe umschreiben oder ersetzen, die Folie mit der Grafik an die Aufgabe hängen, eine
Falle oder eigene Hinweise für **H** setzen – oder nichts, wenn die Aufgabe stimmt. Geändert
wird erst nach deinem Okay; dann beantwortet Claude die Meldung, und die Aufgabe kommt wieder
dran. Hat eine Aufgabe eine Folie, steht das Bild im Lauf über der Aufgabe; ein Klick öffnet
die Vorlesung an der Stelle, der Lauf wartet. Aufgaben, die eine Grafik nennen und noch keine
Folie haben, findet Claude auch, ohne dass du jede meldest.

**Antworten auf der Landkarte.** Oben steht zum Beispiel *3 gemeldet*: Ein Klick springt zum
ersten Lernziel mit offener Meldung, jeder weitere zum nächsten; in der Liste haben sie einen
Punkt. Beim Lernziel stehen unter *Meldungen* deine Meldungen und, sobald Claude geantwortet
hat, seine Antwort und darunter jede Änderung (*Aufgabe 2: Folie 12 angehängt*). Passt dir
eine nicht, nimmt **Zurücknehmen** sie zurück. Hat sich eine offene Meldung erledigt,
nimmt **Aufheben** sie weg, und die Aufgabe ruht nicht mehr. Melden geht auch hier: *Melden*
bei einer Aufgabe oder unten fürs ganze Lernziel. Aufgaben selbst ändern kannst du in Morpha
nicht – das macht Claude.

**Zusätze prüfen.** Schreibst du etwas, das zu keinem Kernpunkt gehört, steht es unter
*Zusatz · nicht in den Kernpunkten* – zuerst ohne Urteil, denn die Kernpunkte sagen dazu
nichts. **Prüfen** (oder **P**) lässt Claude in der Vorlesung nachsehen: *Stimmt*,
*Widerspricht der Vorlesung* oder *Nicht in der Vorlesung*, mit einem Satz und der Folie, die
es belegt (ein Klick öffnet sie). Hält Claude einen Zusatz schon beim Vergleich für
*fraglich*, prüft Morpha ihn von selbst. Das dauert ein paar Sekunden; abhaken kannst du
währenddessen. An deinem Urteil ändert ein Zusatz nichts – war er falsch, setz selbst einen
Kernpunkt auf *falsch*, wenn er dazu gehört.

**Gezielt lernen.** Wenig Zeit, oder du willst nicht wieder bei der ersten Vorlesung
anfangen? Auf der Landkarte hat *Lernen* rechts einen Pfeil. Er öffnet die Auswahl:
- **Sitzungen**: Kreuz an, welche drankommen sollen – eine, mehrere oder mit *Alle* den
  ganzen Kurs. Rechts steht, wie viele Lernziele eine Sitzung hat und was heute fällig ist.
- **Stufe**: *A und B* oder *Nur A* (die wahrscheinlichen Themen). Hast du ein Lernziel
  selbst auf A gesetzt, kommt es mit.
- **Zeit**: *Ohne Grenze* oder 15, 30, 45, 60 Minuten. Mit einer Grenze kommen so viele
  Lernziele, wie hineinpassen, das Wichtigste zuerst: Stufe A vor B, darin Fälliges vor
  Neuem; was erst später wieder dran wäre, kommt zuletzt.
- **Reihenfolge**: *Wie Landkarte* oder *Neueste zuerst* (die letzte Sitzung zuerst).

Unten steht vor dem Start, wie viele Lernziele kommen, wie lange das etwa dauert und wie
viele draussen bleiben. **⏎** oder *Lernen* startet. Morpha merkt sich die Wahl pro Kurs: Der
Knopf *Lernen* selbst startet beim nächsten Mal gleich wieder damit. Was heute schon dran
war, bleibt wie immer draussen.

**Claude stellt einen Lauf zusammen.** Mit [Claude Desktop](#mit-ki-und-anki-lernen) kannst
du es auch sagen: „Stell mir für Economic History einen Lauf mit dem zusammen, was am
schlechtesten sitzt, höchstens 20 Minuten.“ Claude zeigt dir zuerst, was käme – es kann
Sitzungen, Stufe und Zeit wählen oder einzelne Lernziele in einer eigenen Reihenfolge, auch
welche Aufgabe du zu einem Lernziel bekommst. Nach deinem Okay erscheint in Morpha auf der
Kursseite und der Landkarte *Claude schlägt einen Lauf vor* mit **Starten** und
**Verwerfen**. Der Lauf öffnet sich nie von selbst, und gelernt und bewertet wird wie sonst
in Morpha. Der Vorschlag bleibt, bis du ihn startest, verwirfst oder Morpha beendest.

**Kurz vor der Prüfung: frei.** Normalerweise hält sich auch Claudes Lauf an die Zeiten von
Morpha: Was heute schon dran war, bleibt draussen, und was erst in ein paar Tagen wieder
dran wäre, kommt zuletzt. Kurz vor der Prüfung oder wenn du es sagst („nimm auch, was ich
heute schon hatte“), kann Claude das aufheben – nur nach deinem Okay. Dann kommt jedes
Lernziel, das Claude wählt, in der gewählten Reihenfolge; mit einer Zeitgrenze zuerst die
wahrscheinlichen Themen (Stufe A). Der Hinweis in Morpha sagt dir vor dem Start, wie viele
davon heute schon dran waren: *12 Lernziele, 8 davon heute schon dran*. Diese kommen im Lauf
als *noch einmal*. Bewertet wird wie immer: Ein zweites „sicher“ am selben Tag bringt dich
nicht schneller zu *sitzt*, eine Lücke zählt aber – und „wieder dran“ rechnet ab diesem
Versuch.

**Rückblick.** Am Ende des Laufs schaut Claude auf alle Versuche und sagt, was auffällt
(„dreimal X mit Y verwechselt“), dazu bis zu vier Vorschläge mit je einem Knopf: *Üben* (gleich
noch eine Runde mit diesen Lernzielen), *Öffnen* (die Stelle nachhören), *Teilen*,
*Übernehmen* (einen Kernpunkt korrigieren). Nichts ändert sich, bevor du klickst. Darunter
steht, wann jedes Lernziel wieder dran ist.

**Weiterlernen nach einem Abbruch.** Lauf mit Esc beendet, das Fenster geschlossen oder
Morpha neu gestartet? Am selben Tag machst du dort weiter, wo du aufgehört hast. Gleich nach
dem Abbruch steht im Rückblick *Unterbrochen · noch 2 Lernziele, dann 10 noch einmal* mit
**Weiterlernen** – praktisch, wenn das Esc aus Versehen kam (**⏎** schliesst wie sonst).
Später findest du den Lauf auf der Kursseite unter *Lernziele* und auf der Landkarte:
*Philo Kap. 3 angefangen, heute 19:03 · 14 von 16 bewertet, 10 noch einmal* mit
**Weiterlernen** und **Verwerfen**. Zuerst kommen die Lernziele, die noch nicht dran waren –
übersprungene auch –, danach noch einmal, was nicht sass. Gezählt wird weiter („Lernziel 15
von 26“), und der Rückblick am Ende zeigt den ganzen Lauf. *Verwerfen* nimmt nur den Hinweis
weg, deine Antworten bleiben. Pro Kurs gibt es einen angefangenen Lauf: Beantwortest du in
einem neuen Lauf etwas, tritt er an seine Stelle. Um Mitternacht ist der Hinweis weg – am
nächsten Tag bringt ohnehin jeder Lauf, was fällig ist. Willst du in Claude Desktop einen
neuen Lauf, erinnert dich Claude zuerst ans Weiterlernen: Ein neuer liesse alles weg, was
heute schon dran war (ausser Claude stellt ihn *frei* zusammen, siehe oben).

**Stand und „wieder dran“.** Ein Lernziel **sitzt**, wenn du an drei verschiedenen Tagen alle
Kernpunkte hattest – kurz vor der Prüfung reichen zwei. Eine Lücke fängt von vorn an.
Morpha schlägt vor, wann es wieder drankommt: nach einer Lücke oder „wackelt“ am nächsten Tag,
sonst nach 3, dann nach 7 Tagen. Unter *Stand* zählt ein Kurs mit Lernzielen Karten und
Lernziele zusammen; wahrscheinliche Themen (Stufe A) zählen doppelt. Daneben steht, wie oft du
„sicher“ gesagt hast und ein Kernpunkt fehlte – das ist die Stelle, an der man sich
überschätzt. Die Kursseite rechnet aus, wie viele Lernziele bis zur Prüfung noch sitzen
können und wie viel Zeit das braucht; passt es nicht, schlägt sie vor, was du weglassen
könntest. In die Zeitplanung des Kurses fliesst das noch nicht ein.

**Neues Material.** Kommt nach dem Rechnen eine Vorlesung oder ein Text dazu, zeigt die
Landkarte **Anpassen**: Claude liest nur das Neue (mit einer neuen Vorlesung gemessen
3–4 Minuten, ebenfalls gegen deine Limits). Du bekommst einen Vorschlag – neu, geändert,
fällt weg – und hakst ab, was du nicht willst. Erkennt Morpha bei einem alten Lernziel nicht
sicher, welches neue dasselbe ist, fragt es dich (*Zuordnen*), dann **Übernehmen**. Dein
Stand bleibt bei den Lernzielen, die bleiben; was wegfällt und schon geübt war, bleibt
gestrichen sichtbar. *Alles neu rechnen* kommt genauso als Vorschlag zum Durchsehen.

## Aufnehmen

Der Prof klickt, du folgst – deshalb ist der Sprung zu einer Foliennummer wichtiger als
das Weiterblättern. Eine Folie darf mehrfach und in beliebiger Reihenfolge dran sein.

| Taste | Wirkung |
|---|---|
| `→` / `Leertaste` | nächste Folie |
| `←` | vorherige Folie |
| Zahl + `Enter` | direkt zu Folie N springen |
| `Home` / `End` | erste / letzte Folie |
| `M` | Stelle als klausurrelevant markieren (★) |
| `F` | Stelle als nicht verstanden markieren (?) |
| `D` | Stelle als Definition markieren (≡) |
| `⏎` / `⌫` direkt nach einem Marker | ein paar Worte dazuschreiben / Marker zurücknehmen |
| `B` / `Esc` | ins Notizfeld / zurück zu den Folien |
| `R` | Platz zum Schreiben an/aus (Rand und Papier um die Folie) |
| `V` | Fokus: nur die Folie, ohne Folienstreifen, Hinweise und Notizfeld |
| `⇧ ←` / `⇧ →` | nur anschauen: andere Folien zeigen, ohne zu wechseln (`Esc` zurück) |
| `Z` | die letzten 90 Sekunden als Text (`Esc` schliesst) |
| `L` | Live-Text an/aus |
| `Strg/⌘ Z` | letzten Strich rückgängig |
| `?` | alle Tasten anzeigen |

**Ohne Tastatur** (Surface mit Stift, Tablet): Leiste unten rechts mit ‹ ›, der
Foliennummer (antippen und Nummer eingeben springt), dem Auge (nur anschauen),
Notizfeld, Fokus, Live-Text und `?`; rechts mittig die drei Marker ★ ? ≡.

**Wenig auf dem Bildschirm.** Die Tastenleiste und die Erklärtexte sind ausgeblendet; vor
dem Start stehen die Erklärungen da, während der Aufnahme nicht mehr. `?` oder der
letzte Knopf unten rechts zeigt alle Tasten als Karte über der Folie. Dauerhaft
einblenden: in dieser Karte oder unter Einstellungen.

**Zur Übersicht, während die Aufnahme läuft.** „← Übersicht“ geht jederzeit – die
Aufnahme läuft weiter. Unten steht dann eine Leiste „Aufnahme läuft“ mit der Uhr (rot,
wenn kein Ton ankommt) und „Zur Aufnahme“, unter Heute zeigt *Jetzt* dasselbe mit Folie
und Markern. Heute, Woche, Kurse, Reader, ältere Auswertungen,
Einstellungen und Hilfe gehen normal; eine zweite Aufnahme starten geht nicht, und die
laufende Vorlesung lässt sich solange nicht löschen oder umbenennen.

**Nur anschauen.** Der Prof erwähnt kurz eine frühere Folie? `⇧ ←` / `⇧ →` oder das Auge
unten rechts zeigt andere Folien, ohne dass es als Folienwechsel zählt – die Zeitstempel
bleiben richtig, Marker und Notizen gehören weiter zur laufenden Folie. Oben steht blau
„Vorschau“, das Thumbnail ist gestrichelt umrandet. Weiterblättern mit `←` / `→`, den
Pfeilen oder den Thumbnails; zurück mit `Esc`, dem Auge oder „Zurück zu Folie N“. Eine
getippte Foliennummer gilt wieder als Folienwechsel. In der Vorschau wird nicht gezeichnet.

**Live-Text.** `L` oder der Knopf mit den Zeilen unten rechts öffnet rechts ein Feld, in dem
fortlaufend erscheint, was gerade gesagt wird – ein paar Sekunden hinterher. Er nutzt
dasselbe kleine Modell wie das Rückspulen, wird nicht gespeichert und ist nur zum
Mitlesen da; das richtige Transkript entsteht nach der Vorlesung. „?“ an einem Satz setzt
dort einen ?-Marker. In der Pause ruht er. Unter Windows (nur CPU) kommt er spürbar
später.

**Marker.** Gedrückt wird, *nachdem* es gesagt wurde. Danach steht ein paar Sekunden eine
Bestätigung neben den Marker-Knöpfen: `⏎` bzw. „Text“ für ein paar Worte dazu („Warum
fällt die Kurve?“), `⌫` bzw. „Zurück“ nimmt den Marker zurück. Thumbnails und
Zeitstempel zeigen, wo Marker gesetzt sind.

**Notizen** stehen rechts neben der Folie, pro Folie, und werden automatisch gespeichert.
Das Feld lässt sich ausblenden (`×`); dann holt `B` es kurz her. Ein Punkt am
Notiz-Knopf zeigt, dass zur Folie etwas dasteht.

**Zeichnen.** Mit dem Stift direkt auf die Folie (Surface, Grafiktablett, zur Not die
Maus). Leiste unten links: Stift (druckempfindlich), Textmarker, Text, Radierer, Farben,
drei Stärken, Rückgängig. Finger zeichnen nicht, der Handballen bleibt also folgenlos.
Radierer-Ende und Seitentaste des Stifts radieren immer. Ein roter Punkt am Thumbnail
zeigt Folien mit Zeichnung.

- **Dicke:** Die drei Punkte neben den Farben wählen fein, mittel oder dick – für Stift und
  Textmarker getrennt, beim Text die Schriftgrösse (klein, mittel, gross).
- **Gerade Linie:** Strich ziehen und am Ende mit der Spitze kurz liegen bleiben – er wird
  gerade, wie in OneNote. Solange der Stift noch unten ist, folgt das Ende der Spitze;
  waagrecht, senkrecht und 45° rasten ein. Mit der Maus: `⇧` gedrückt halten. Schrift und
  Bögen bleiben, wie sie sind. Die Haltezeit (oder aus) steht in den Einstellungen.
- **Text:** „T“ in der Leiste, auf die Folie klicken und tippen. `⏎` macht eine neue Zeile,
  `Esc`, `⌘⏎` oder ein Klick daneben beendet das Feld. Mit „T“ auf einen Text klicken
  bearbeitet ihn, ihn ziehen verschiebt ihn. Am rechten Rand (Griff erscheint beim Darüberfahren)
  ziehst du die Breite, der Text bricht dann neu um. Ist ein Text offen, gelten Farbe und
  Schriftgrösse aus der Leiste ihm. Der Radierer und `⌘Z` nehmen ihn wie einen Strich weg;
  `⌘Z` macht auch Verschieben, Breite und Farbe rückgängig. Solange du tippst,
  wechseln Pfeile und Leertaste keine Folien. Der Text kommt mit in die PDF mit Zeichnungen.

**Platz zum Schreiben.** `R` oder der letzte Knopf der Leiste legt die Folie auf ein
weisses Blatt mit Rand links und rechts und Papier darunter – für Herleitungen
und Tafelanschrieb. Der Knopf daneben wählt das Papier: kariert, liniert, punktiert oder
blanko, gemerkt pro Vorlesung. Das Blatt scrollt mit Trackpad, Mausrad oder Finger und wächst beim
Schreiben nach rechts und unten mit. Ein roter Punkt am Knopf zeigt, dass daneben oder
darunter etwas steht.

**Zoomen.** Zwei Finger, Trackpad-Pinch oder Strg/⌘ + Mausrad – hinein und auch heraus,
bis die Folie kleiner ist als der Platz. Der Knopf oben rechts (zeigt die Prozent) setzt
zurück.

**Rückspulen (`Z`).** Kurz abgelenkt? `Z` zeigt die letzten 90 Sekunden als Text über der
Folie, mit „vor 40 s“ an jedem Satz; nochmal `Z` holt den neuesten Stand. „als ?
markieren“ an einem Satz setzt dort einen ?-Marker. Der Text ist nur zum Wiedereinsteigen
da; das richtige Transkript entsteht nach der Vorlesung. Auf dem Mac dauert das gut 3
Sekunden, unter Windows länger. Das kleine Modell dafür (Mac 466 MB) lädt die App beim
ersten Öffnen des Recorders im Hintergrund.

**Kein Ton.** Kommt 20 Sekunden lang nichts vom Mikrofon an oder ist es weg (Headset
abgezogen), erscheint oben eine rote Warnung, auch im Fenstertitel. „Mikrofon neu
verbinden“ holt das Mikrofon aus den Einstellungen (sonst das Standardmikrofon), die
Aufnahme läuft ohne Unterbrechung weiter. Welches Mikrofon gerade aufnimmt, steht im
Tooltip der Pegelanzeige oben.

**Ohne Folien.** Kommen die Folien erst nach der Vorlesung: ohne PDF starten und die
Foliennummer vom Beamer eintippen. Ins Feld daneben ein paar Stichworte, was auf der
Folie steht („Malthus Kriege Tabelle“) – daran findet die App die Folie später in der
PDF. Auf der Fläche liegt leeres Papier zum Schreiben, eins pro Nummer (Sorte über den
letzten Knopf der Stiftleiste). Bei einer neuen Nummer ohne Stichworte steht der Cursor schon
im Feld: einfach lostippen, Enter speichert. Solange das Feld leer ist, blättern → und die
Leertaste weiter; die Marker-Tasten gehen erst wieder ausserhalb des Felds (Esc). „Folien hinzufügen“ hängt
die PDF an, auch mitten in der Vorlesung; das Papier wandert dann unter die zugeordnete
Folie.

**Pause und später weiter.** „Pause“ hält die Aufnahme an. „Später weiter“ sichert alles
und beendet die Sitzung – die App darf zu, der Rechner neu starten. Die Vorlesung steht
dann unter Heute bei *Jetzt* (und auf der Kursseite als *unterbrochen*), „Fortsetzen“ macht an derselben Folie und Uhrzeit
weiter. Das geht auch nach einem Absturz (*Aufnahme unterbrochen*) und über „Weiter
aufnehmen“ (⋯ in der Auswertung) nach einem Stop (ein vorhandenes Transkript wird dann
verworfen). Gespeichert wird laufend alle paar Sekunden – ein Absturz kostet Sekunden,
nicht die Vorlesung.

„Stop & speichern“ fragt vorher nach, damit ein Fehlklick neben „Pause“ die Vorlesung
nicht beendet. Wird ein Fenster während der Aufnahme geschlossen, warnt die App.

**Aufnahme verbergen.** Wen die laufende Uhr ablenkt, schaltet in den Einstellungen
„Aufnahme verbergen“ ein. Oben rechts im Recorder stehen dann nur noch das Morpha-Zeichen
in Grau und die Folie („Folie 14 / 42“) – kein roter Punkt, keine Dauer, keine Knöpfe.
Ein Klick auf das Zeichen pausiert, ein zweiter setzt fort; pausiert ist sein Punkt hohl.
Bleibt der Zeiger 5 Sekunden auf der Folienzahl, erscheinen alle Knöpfe (Pause, Später
weiter, Stop) und verschwinden wieder, sobald er sie verlässt. Auch in der Übersicht und
auf der Kursseite steht dann nur „Zur Vorlesung“ bzw. „jetzt“. Kein Ton oder ein
getrenntes Mikrofon meldet die App trotzdem laut, mit allen Knöpfen.

**Panikmodus.** Soll niemand auf deinem Bildschirm sehen, dass du aufnimmst, drück
⌘⇧P (Windows: Strg+Umschalt+P), während Morpha vorn ist. Dann verschwindet in der App
alles, was mit Aufnahmen zu tun hat: Aufnahme-Knöpfe, die laufende Aufnahme, Ton,
Transkript, Dauer und Transkriptionsstand, dazu Teilen, Importieren, Erinnerungen vor
Vorlesungen und die Einstellungen zu Mikrofon und Transkription. Vorlesungen mit Folien
bleiben und zeigen nur ihre Folien mit Markern, Stichworten und Notizen; Vorlesungen ohne
Folien sind ganz weg. Dasselbe Kürzel holt alles zurück. Nichts in Morpha zeigt an, dass
der Modus an ist, und er bleibt auch nach einem Neustart an, bis du das Kürzel wieder
drückst.

- Eine laufende Aufnahme nimmt unsichtbar ohne Lücke weiter auf. Warnungen gibt es dabei
  keine: kein „Kein Ton“, keine Nachfrage beim Beenden (dann fehlen nur die letzten
  Sekunden). Eine neue Aufnahme geht erst nach dem Ausschalten.
- Gelöscht oder verschoben wird nichts, der Modus ändert nur die Anzeige.
- Was Morpha nicht verbergen kann: das Mikrofon-Symbol des Systems (am Mac der orange
  Punkt in der Menüleiste, mit dem Namen Morpha), solange eine Aufnahme läuft. Claude
  sieht Transkripte weiterhin, und Anki-Karten behalten ihre Quelle mit Zeit.

## Auswertung

Nach dem Stop öffnet sich die Auswertung der Vorlesung (später über die Kursseite). Oben
rechts „Nachhören“, daneben Teilen (Exporte, Weitergeben) und ⋯ (Großansicht, Weiter
aufnehmen, Folienzuordnung, Mit Claude zuordnen, Neu transkribieren).

![Auswertung: markierte Stellen mit dem, was dazu gesagt wurde, darunter das Transkript pro Folie](bilder/auswertung.png)

- **Transkription:** Sprache wählen, „Transkription starten“. Läuft lokal mit Whisper, mit
  dem Modell aus den Einstellungen („ändern“ führt hin); auf dem Mac rechnet man mit etwa
  einem Siebtel der Aufnahmedauer, unter Windows länger. Sie läuft weiter, auch wenn man
  die Seite verlässt. Whisper wiederholt in Pausen manchmal denselben Satz oder erfindet
  Füllsätze („Vielen Dank.“); solche Schleifen filtert die App heraus (ab 0.7.0).
- **Zusammenfassung:** schreibt Claude auf Wunsch (Prompt „Zusammenfassung“, siehe
  [MCP](#3-ausprobieren)). Sie steht oben in der Auswertung, im Markdown-Export und in der
  PDF mit Transkript; „Zurücknehmen …“ (⋯ neben der Überschrift) holt die vorige Fassung
  zurück. „Neu transkribieren …“ (⋯ oben, z.B. mit anderer Sprache) ersetzt das Transkript.
- **Pro Folie:** Thumbnail, Marker, Redezeit, das Gesagte und deine Notizen. Ein Klick
  öffnet die einzelnen Sätze mit Zeitstempel (Klick spielt ab), den Satz davor und danach
  und den Folientext. Sortierbar „nach Folie“ oder „nach Redezeit“. Jeder Satz landet
  ganz bei der Folie, auf der er zur Hälfte gesagt wurde – nichts wird mitten im Satz
  zerschnitten.
- **Markierte Stellen:** alle ★ ? ≡, offene Fragen zuerst, mit Folie und dem Gesagten der
  20 Sekunden davor; ▶ spielt ab dort.
- **Großansicht:** ⋯ → „Großansicht“ oder ein Klick aufs Folienbild: die Folie gross mit allen
  Zeichnungen, rechts das Gesagte Satz für Satz (Klick spielt ab), Marker als Knöpfe,
  Notizen und Folientext. `←` / `→` blättert, `Leertaste` spielt die Folie ab, `Esc` zurück.
- **Folien fehlen noch:** PDF einspielen oder aus dem Kursordner wählen. Das Transkript
  wird nur neu zugeschnitten, nicht neu transkribiert.
- **Folienzuordnung:** Wurde ohne Folien aufgenommen, schlägt die App vor, welche
  PDF-Seite zu welcher getippten Nummer gehört (aus Stichworten, Gesagtem und
  Reihenfolge) – bitte prüfen, Seitenzahl ändern, „Zuordnung übernehmen“.
- **Mit Claude zuordnen:** Nicht weitergeklickt, und das ganze Gesagte hängt an einer
  Folie? ⋯ → „Mit Claude zuordnen“ kopiert einen Prompt; in Claude einfügen. Claude liest
  Transkript und Folien und zeigt eine Tabelle, welche Folie wann lief. Erst nach deinem
  Okay schreibt es die Zuordnung in die App – kommst du zurück ins Fenster, ist das
  Gesagte auf die Folien verteilt. Oben steht dann „Von Claude zugeordnet“;
  „Zurücknehmen …“ stellt die Zuordnung davor wieder her. Geht, sobald Folien und
  Transkript da sind.
- **Exportieren** (Teilen-Knopf oben):
  - *PDF mit Transkript* – zum Lesen, Ausdrucken, Weitergeben: oben die Zusammenfassung,
    dann jede Folie mit deinen Zeichnungen, darunter Notiz, markierte Stellen und das
    Gesagte mit Zeitstempeln.
  - *PDF mit Zeichnungen* – die Folien-PDF mit allen Strichen und Notizen als echte
    PDF-Anmerkungen (in Vorschau, Acrobat, GoodNotes einzeln lösch- und ausblendbar).
    Seiten mit Platz zum Schreiben werden um den beschriebenen Rand grösser, mit demselben
    Papier wie in der App.
  - *Markdown* – pro Folie mit Notizen, Markern und Stichworten, vorne die
    Zusammenfassung – gut für Obsidian, Notion oder als Vorlage für Lernkarten.

## Nachhören

„Nachhören“ oben rechts in der Auswertung: Audio mit mitlaufender Folie, Zeichnungen und
Transkript (Folie und Zeichnungen gehen auch schon ohne Transkript). Klick auf einen Satz
springt dorthin. Tempo und Stelle merkt sich die App pro Vorlesung.

| Taste | Wirkung |
|---|---|
| `Leertaste` | Abspielen / Pause |
| `←` / `→` | 10 s zurück / vor |
| `↑` / `↓` | vorige / nächste Folie |
| `+` / `-` | schneller / langsamer (1–2×) |
| `Esc` | zurück zur Auswertung |

## Teilen

Für alle, die gefehlt haben – und für langsame Rechner: Eine Vorlesung wird eine Datei
(`VL05 Nachfrage I.morpha`), die du per AirDrop, Messenger, Mail oder Stick weitergibst.
Ohne Server und ohne Konto.

- **Weitergeben:** in der Auswertung Teilen → „Als Datei weitergeben …“. Ton und
  Folienwechsel gehen immer mit, Folien, Transkript und Zusammenfassung nach Wahl; deine
  Marker, Notizen und Zeichnungen nur, wenn du sie ankreuzt. Ohne Folien ist die Datei
  kleiner, wenn die anderen die PDF schon haben. 90 Minuten Ton sind etwa 43 MB. Dein Name
  aus den Einstellungen steht dabei („aufgenommen von …“).
- **Bekommen:** Datei doppelklicken (auch alte `.vorlesung` von Vorlesung-Sync), aufs Fenster ziehen oder Ablage (Windows: Datei) →
  „Vorlesung oder Kurs importieren …“ (`⌘O` / `Strg+O`). Die App zeigt, was drin ist, schlägt den Kurs
  vor und legt die Vorlesung zum verpassten Termin in die Woche.
- **Ganzer Kurs:** auf der Kursseite ⋯ → „Kurs teilen …“: alle Aufnahmen des Kurses in einer
  Datei – etwa am Semesterende oder für jemanden, der neu dazukommt. Was die anderen schon
  haben, hakst du ab; mitgegeben wird wie bei einer Vorlesung, für alle gemeinsam. Ein
  Semester sind schnell einige hundert MB, also eher Stick oder geteilter Ordner.
- **Kurs bekommen:** Die Datei öffnest du wie eine Vorlesung. Morpha zeigt jede Aufnahme mit
  dem, was passiert: *fehlt* (angehakt), *Transkript fehlt* (die Vorlesung hast du schon, das
  Transkript wird ergänzt), *andere Aufnahme* (dieselbe Sitzung hast du schon, selbst
  aufgenommen oder von jemand anderem – nicht angehakt) und *schon da*. Übernommen wird nur,
  was angehakt ist; dieselbe Datei später nochmal öffnen schadet nicht.
- **Transkribieren lassen:** Ist dein Rechner langsam (Windows ohne Grafikkarte), teil die
  Vorlesung ohne Transkript mit jemandem, der einen schnelleren hat. Dort transkribieren und
  unter Teilen „Transkript an … zurückschicken …“ – die kleine Datei ziehst du auf dein
  Fenster, das Transkript hängt sich an deine Vorlesung. Hast du nach dem Teilen weiter
  aufgenommen, passt es nicht mehr; dann neu teilen.

Mitschnitte nur weitergeben, wo Aufnahmen erlaubt sind.

## Lektüre und Reader

Pflichttexte lesen, markieren und die Fristen im Blick haben. Auf der Kursseite steht unter
*Als Nächstes*, was bis zur nächsten Sitzung zu lesen ist, mit Restzeit; jede Sitzung zeigt
ihre offene Lektüre („23 min lesen“), aufgeklappt mit den Texten. Unter Heute steht sie mit
einem kurzen Balken, wie viel schon gelesen ist, und zählt bei „offen“ mit. Was du heute fertig gelesen hast, bleibt bis Mitternacht
abgehakt am Ende der Liste stehen, zum schnellen Nachschlagen („Öffnen“) – es zählt nicht
mehr mit und rutscht danach im Kurs unter „Älteres“.

- **Texte aufnehmen:** Neu → „Text …“, auf der Kursseite + → „Aus dem Kursordner …“ oder
  PDFs auf die Kursseite ziehen.
  Auch ein Scan mit 600 Seiten ist sofort da.
- **Scans:** Hat eine PDF keinen Text (eingescannt), erkennt die App ihn im Hintergrund –
  eingebaut, auf dem Mac mit Vision, unter Windows mit der Windows-Texterkennung. Den
  Stand zeigen Bibliothek und Reader („Texterkennung 34/120“). Danach lässt sich im Scan
  Text markieren und suchen wie in jeder anderen PDF (ab 0.7.0). Die App prüft jede Seite
  einzeln, ein Deckblatt mit Text versteckt den Scan dahinter also nicht. Scheitert eine
  Seite, läuft der Rest weiter; unter der Seite steht dann „kein Text erkannt · neu
  erkennen“, in der Bibliothek „1 Seite ohne Text“.
- **Aufgabe anlegen:** auf der Kursseite + → „Aufgabe …“ (oder ⋯ an einem Text) – Text, PDF-Seiten von–bis und die Sitzung, bis zu der
  er gelesen sein soll. Verschiebt sich der Termin im Stundenplan, wandert die Frist mit.
  Aus einem Syllabus legt Claude die Aufgaben an (siehe [Prompts](#3-ausprobieren)).
- **Als gelesen markieren:** ⋯ an einer Aufgabe → „Als gelesen markieren“ markiert alle
  ihre Seiten auf einmal – z.B. auf Papier gelesen.
- **Leseweise:** ⋯ an einer Aufgabe → „Gründlich lesen“, „Gezielt lesen (⅓)“, „Nur
  Kernaussagen lesen“ oder „Auslassen“. Ohne eigene Wahl gilt die Vorgabe des Kurses aus
  dem Kursprofil (im Menü mit „· Kurs“), sonst gründlich. Danach richten sich Restzeit,
  „gelesen“ und die Lernzeit auf der Kursseite; „Mit Claude lesen“ nimmt die Leseweise mit. Passt die
  Lektüre nicht in die Woche, schlägt Claude in der Wochenplanung Leseweisen vor und setzt
  sie nach deinem Okay.
  - *Gründlich:* alle Seiten.
  - *Gezielt:* die erste und die letzte Seite und insgesamt etwa ein Drittel – was die
    Vorlesung braucht. Hat Claude dir die Seiten genannt und festgehalten, zählen genau diese.
  - *Nur Kernaussagen:* Du liest statt des Texts die Kernaussagen, die Claude pro Seite
    schreibt, dazu einen kurzen Überblick über den ganzen Text. Fehlen sie noch, steht in
    der Zeile „Kernaussagen fehlen · Mit Claude“: Ein Klick kopiert den Prompt *Lesen*, und
    Claude schreibt sie. Danach liest du sie im Reader am Rand, Seite für Seite – die
    Randnotizen sind dafür an, rechts ist der Reiter „Kernaussagen“ offen, der Überblick
    steht zuoberst. Rechne etwa 20 Sekunden pro Seite. (Früher hiess das „Steckbrief“.)
  - *Auslassen:* zählt nicht mehr und wird nie überfällig.
- **Wann eine Aufgabe gelesen ist:** von selbst, ohne Klick. Eine Seite zählt nach 15
  Sekunden im Bild, bei Kernaussagen nach 5 Sekunden – aber erst, wenn es die
  Kernaussagen gibt; was du vorher gelesen hattest, zählt dafür nicht. Es darf höchstens
  jede zehnte Seite fehlen (mindestens eine; bei Texten bis 3 Seiten keine), die letzte
  Seite musst du gelesen haben. Hast du bis zum Schluss gelesen und dabei Seiten zu schnell
  übersprungen, steht in der Zeile und oben im Reader „fehlt S. 100, 101“ – ein Klick auf
  die Zahl springt hin.

**Der Reader** (wie in Zotero):

![Reader: Text mit Markierungen, rechts die Anmerkungen, oben der Fortschritt der Aufgabe](bilder/reader.png)

- **Leiste oben:** Werkzeuge als Symbole – Text markieren, Textmarker, Bereich, Notiz,
  Textfeld, Stift, daneben die Farbe. Fährst du über ein Symbol (oder springst mit Tab
  hin), steht da, was es ist und welche Taste es auslöst. Das Symbol rechts neben der
  Seitenzahl öffnet die Anmerkungen.
- **Lesen:** scharf bei jedem Zoom. Zoom über den Knopf mit dem Zoom oben (Kleiner,
  Grösser, „Breite anpassen“, „Ganze Seite“, Stufen), Strg/⌘ + Mausrad oder Pinch.
  Scrollen oder Blättern und Rand im Menü ⋯. Das
  Seitenleisten-Symbol links oben öffnet Inhaltsverzeichnis und Suche (`⌘F`). Links in der PDF funktionieren, „‹ S. …“
  springt zurück. Hat die PDF eigene Seitenzahlen (Buchkapitel), zeigt der Reader überall
  diese („S. 213“) – eintippen geht auch. Der Bereich der Aufgabe ist links markiert, der
  Balken oben zeigt gelesene Seiten und Restzeit, „Weiter bei S. …“ springt zur ersten
  ungelesenen. „Bis S. … als gelesen markieren“ steht unter ⋯ daneben. „Ganzes Dokument“ in der Auswahl links zeigt das für alle Seiten.
- **Markieren:** Text mit der Maus ziehen, dann eine Farbe (acht wie in Zotero),
  unterstreichen oder kopieren – oder eine Art: `M` ★ klausurrelevant, `F` ? nicht
  verstanden, `D` ≡ Definition, `T` These, `E` Einwand; danach gleich eine Notiz tippen.
  Die Leiste dafür zeigt nur Symbole; darüberfahren zeigt Name und Taste.
  Auf Abbildungen und Seiten ohne Text zieht dasselbe Ziehen ein Rechteck auf (`B` immer).
  `N` heftet eine Notiz an, „Textfeld“ schreibt auf die Seite. Was eine Farbe bedeutet,
  legst du in den [Einstellungen](#einrichtung-einstellungen-und-hilfe) fest.
- **Textmarker** (`H`, ab 0.7.1): wie in Vorschau – alles, was du markierst (ziehen oder
  Doppelklick auf ein Wort), wird sofort in der gewählten Farbe angestrichen, ohne Leiste
  dazwischen. Die Farbe wechselt mit dem Farbpunkt oben oder `1`–`8`.
- **Ändern:** eine Anmerkung anklicken – Farbe, Art und Kommentar ändern, auch per Taste
  (`1`–`8`, `M` `F` `D` `T` `E` schalten die Art an und ab), `⌫` löscht,
  `⌘Z` nimmt zurück, `⇧⌘Z` wiederholt. Bereiche lassen sich verschieben und an den Ecken ziehen.
- **Übersetzen:** Text markieren, dann `Ü` oder das Übersetzen-Symbol in der Leiste. An der Auswahl steht
  die Übersetzung, Englisch → Deutsch oder umgekehrt – die Richtung erkennt die App, unten
  im Fenster lässt sie sich umstellen. Bei einem einzelnen Wort steht oben gross seine
  Übersetzung und darunter der ganze Satz, das Wort darin hervorgehoben: Übersetzt wird der
  Satz, weil ein Wort allein oft falsch herauskommt („putative“ heisst im Satz
  „vermeintlicher“). „Kopieren“ nimmt die Übersetzung, „Als Notiz“ streicht die Stelle an
  und schreibt die Übersetzung in die Notiz – sonst wird nichts gespeichert. Alles läuft
  auf deinem Rechner, der Text verlässt ihn nicht. Nur beim ersten Mal pro Richtung lädt
  die App ein Sprachmodell (etwa 65 MB), danach geht es ohne Internet. Es ist eine
  Maschinenübersetzung: bei Fachprosa gut, bei sehr formaler Philosophie holprig.
- **Rechts die Anmerkungen:** in Lesereihenfolge, filterbar nach Farbe, Art und Status, mit
  Zitat und Kommentar zum Bearbeiten, Status (geklärt / offen / „im Tutorat fragen“),
  Claudes Antworten und deiner Erklärung. Ein Klick springt hin. Hat der Text Kernaussagen,
  stehen sie im zweiten Reiter „Kernaussagen“, eine pro Seite, zuoberst Claudes Überblick:
  Klick springt hin, Doppelklick ändert.
- **Mit Claude lesen:** Lies im Reader, wechsle zu Claude und frag *„was heisst das
  hier?“* – Claude weiss, welcher Text, welche Seite und was du ausgewählt hast; die
  Auswahl bleibt beim Fensterwechsel stehen. Seine Antwort schreibt Claude an die Stelle:
  an deine ?-Stelle oder an die Passage, die es dafür anstreicht (gepunktet in Schiefer,
  der Farbe für Claude). Auf Wunsch schreibt Claude zu jeder Seite die Kernaussage. Der
  ganze Ablauf steht im Prompt *Lesen* (siehe [Ausprobieren](#3-ausprobieren)); an jeder
  Aufgabe und jedem Text kopiert ⋯ → „Mit Claude lesen“ ihn so, wie der Kurs Texte liest.
- **Randnotizen** (`C`, auch unter ⋯): neben der Seite oben die Kernaussage (an der
  ersten Seite davor der Überblick), darunter
  Claudes Antworten auf Höhe ihrer Stelle – lange gekürzt mit „Mehr“, die ausgewählte
  Stelle ganz. Was Claude schreibt, erscheint von selbst, auch wenn Claude daneben offen
  ist. Eine Kernaussage änderst du mit Doppelklick (`⏎` sichert, danach steht „von dir“)
  oder entfernst sie; eine Antwort entfernst du über ⋯ an der Antwort – `⌘Z` holt beides
  zurück. Eine ?-Stelle mit Antwort bleibt offen, bis du „Verstanden“ klickst; danach
  kannst du in eigenen Worten festhalten, was du verstanden hast (freiwillig). Den Knopf
  gibt es nur bei Texten mit Antworten oder Kernaussagen; an oder aus gilt pro Text.
- **Stift:** „Stift“ (`P`) mit Stift, Marker und Radierer – mit dem Surface-Stift oder der
  Maus, wie auf den Folien, auch mit drei Stärken und der geraden Linie (am Ende
  stillhalten oder `⇧`). „Rand“ (`R`) gibt rechts neben jeder Seite weisses Papier –
  pro Text, nicht für alle. Der Knopf daneben wählt kariert, liniert, punktiert oder blanko;
  der PDF-Export zeichnet dasselbe.
- **Drehen:** ⋯ → „S. … drehen“ dreht die aktuelle Seite um 90° nach rechts, „Alle
  Seiten drehen“ das ganze Dokument. Markierungen, Notizen und Striche drehen mit, `⌘Z`
  dreht zurück; Export und Claude sehen die Seite gedreht. Liegt ein Scan laut
  Texterkennung quer oder steht auf dem Kopf, steht unter der Seite „liegt quer ·
  aufrecht drehen · passt so“ – ein Klick richtet sie auf, bei mehreren Seiten auch alle
  auf einmal unter ⋯. Von selbst dreht die App nie.
- **Text neu erkennen:** ⋯ → „Text dieser Seite neu erkennen“ oder „Text des Dokuments neu
  erkennen …“, wenn in einem Scan Wörter fehlen oder falsch sind – auch bei Scans, die
  schon eine schlechte Textebene mitbringen; die wird dabei ersetzt. Im selben Menü steht,
  wie weit die Erkennung ist. In der Bibliothek: ⋯ an einem Text → „Text neu erkennen …“.
- **Neue Fassung:** ⋯ → „Neue Fassung …“ liest eine überarbeitete PDF in denselben Text
  ein; Markierungen, Notizen, Striche und Gelesenes ziehen mit. Wie bei der Lernfassung,
  siehe [Neue Fassung einlesen](#neue-fassung-einlesen).
- **Exportieren** (Teilen-Knopf oben): *PDF mit Anmerkungen* – alle Markierungen, Notizen und Striche
  als echte PDF-Anmerkungen für Vorschau, Acrobat, GoodNotes oder Zotero, mit Claudes
  Antworten; *Anmerkungen als Markdown* – Zitate mit Seite, Kommentar, Erklärung und
  Claudes Antworten, dazu der Überblick und die Kernaussage jeder Seite, für Obsidian oder Claude.

| Taste | Wirkung |
|---|---|
| `1`–`8` | nach dem Markieren: in dieser Farbe anstreichen |
| `H` / `U` | nach dem Markieren: anstreichen / unterstreichen – sonst `H`: Textmarker |
| `M` `F` `D` `T` `E` | nach dem Markieren: als ★ / ? / ≡ / These / Einwand, dann Notiz – an einer ausgewählten Anmerkung: Art an/aus |
| `Ü` | nach dem Markieren: übersetzen (Taste in den Einstellungen änderbar) |
| `B` / `N` | Bereich (Rechteck) / Notiz anheften – `Esc` zurück zum Text |
| `P` / `R` | Stift / Rand zum Schreiben |
| `C` | Randnotizen an/aus (Antworten und Kernaussagen von Claude, nur wenn es welche gibt) |
| `⌫` / `⌘Z` | Anmerkung löschen / letzte Änderung zurücknehmen |
| `⇧⌘Z` | zurückgenommene Änderung wiederholen |
| `⌘F` | im Text suchen – `⏎` / `⇧⏎` nächster / voriger Treffer |
| `←` / `→` | vorige / nächste Seite (beim Blättern auch `Leertaste`) |
| `Home` / `End` | erste / letzte Seite |
| `⌥←` | nach einem Link zurück |
| `⌘+` / `⌘−` / `⌘0` | Zoom / Breite anpassen |

Unter Windows `Strg` statt `⌘`. Alle Tasten stehen auch in der App unter **Hilfe**.

**Lesetempo und Restzeit.** Der Reader zählt, wie lange jede Seite im Blick ist – nur
solange das Fenster sichtbar ist und in den letzten 3 Minuten gescrollt, getippt oder
die Maus bewegt wurde. Gelesen ist eine Seite ab 15 Sekunden. Auf Papier gelesen? Unter
jeder Seite und mit „Bis S. … als gelesen markieren“ lässt sie sich von Hand als gelesen (oder wieder
ungelesen) markieren. Das Tempo lernt die App pro Text (am Anfang 2,5 min pro Seite);
Restzeit = ungelesene Seiten × Tempo.

## Karten und Lernfortschritt

Fällige Anki-Karten zählen unter Heute bei „offen“ mit (mit dem Alter des Stands), das Modul
*Fortschritt je Kurs* zeigt pro Kurs die Ampel bis zur Prüfung (*im Plan*, *knapp* oder
*3 h hinten*), die fälligen Karten und den Anteil reifer; die
Kursseite nennt die fälligen oben und die Ampel in der Spalte rechts. Die Zahlen meldet das Morpha-Add-on in Anki von
selbst – nach dem Öffnen, nach dem Synchronisieren, nach dem Lernen und beim Schliessen
(siehe [Anki einrichten](#2-anki-einrichten-optional)). Gezählt wird das Deck, das zum Kurs
gehört, samt Unterdecks: auf der Kursseite ⋯ → „Anki-Deck …“.

**Karten** in der Seitenleiste zeigt alle Kurse mit Deck, die mit den meisten fälligen
zuerst: ein Balken für den Stand (dunkel reif, heller jung und lernend, grau neu), die
fälligen Karten, wie viele du in den letzten 7 Tagen gelernt hast, und alle Karten. Ein
Klick auf einen Kurs klappt seine Unterdecks auf – meist eins pro Vorlesung, wenn dein Deck
so geteilt ist. Oben steht die **Wochenbilanz**: wie viele Karten seit etwa einer Woche
dazugekommen sind und wie viele du gelernt hast; kommen mehr dazu, als du lernst, sagt ein
Satz, in welchen Kursen vor allem. Das alles geht auch bei geschlossenem Anki, es ist der
Stand der letzten Meldung (wie alt, steht unten). „In Anki lernen“ öffnet Anki.

Auf der **Kursseite** steht an jeder Sitzung, wie viele neue Karten ihr Unterdeck hat;
aufgeklappt zeigt die Sitzung es mit Balken. Rechts unter *Neue Karten* „In Anki lernen“
für das Deck des Kurses.

**Die Karten eines Unterdecks.** Ein Klick auf ein Unterdeck (in *Karten* oder in einer
aufgeklappten Sitzung der Kursseite) zeigt seine Karten, live aus Anki – dafür muss Anki offen sein. Oben filterst du
nach *Alle*, *Fällig*, *Neu* und *Gelernt*; jede Zeile zeigt den Anfang der Vorderseite
(Lücken hervorgehoben), ● fällig oder ○ neu und rechts den Stand, z.B. „jung · 8 T“. Hat die
Karte eine Quelle in Morpha, steht sie daneben – ein Klick öffnet die Vorlesung bzw. den Text
an der Stelle. Ein Klick auf die Karte zeigt sie im Anki-Browser, ⋯ → „In Anki zeigen“ das
ganze Unterdeck. **„Mit Claude abfragen“** kopiert den Auftrag, dich die fälligen Karten
dieses Unterdecks im Chat abzufragen (siehe [Mit KI und Anki lernen](#mit-ki-und-anki-lernen)).
Gezeigt werden höchstens 200, den Rest öffnet „in Anki zeigen“.

**Kartenbudget.** Steht im Kursprofil ein Budget neuer Karten pro Tag (etwa 15), hält sich
Anki daran: Das Morpha-Add-on setzt es als Limit „Dieser Stapel“ des Kursdecks – beim Öffnen
von Anki und sobald es sich in Morpha ändert. Es gilt, wenn du das Kursdeck lernst; ein
Unterdeck allein hat seine eigenen Limits. Ändern lässt du es mit Claude („Setz das
Kartenbudget für Mikro auf 10“), nicht in Anki – dort setzt Morpha es beim nächsten Öffnen
zurück. *Lernzeit* und *Neue Karten* auf der Kursseite rechnen mit demselben Budget.

**Gefilterte Decks.** Für einen Block legt Claude auf Zuruf ein gefiltertes Deck in Anki an,
etwa „Mach mir ein Deck mit allen Karten zu Downs“ → *Morpha::Downs*. *Vertiefen* und
*Abfragen* bieten es am Ende an: die Karten zu einer Person, das Kernset (Gerüst und Klausur)
oder die schwachen Karten. Solange es steht, fehlen seine Karten im Kursdeck – nach dem
Lernen löst Claude es wieder auf („Lös das Deck auf“). Gelöscht wird dabei nichts.

Die Unterdecks und die Knöpfe nach Anki brauchen das aktuelle Morpha-Add-on (Budget und
gefilterte Decks ab 0.7). Ist es zu
alt, steht das an Ort und Stelle mit „Aktualisieren“ – einmal klicken und Anki neu starten.

## Updates und Daten

Die App schaut beim Start (höchstens alle 6 Stunden) hier nach einer neueren Version; dann
hat das Zahnrad unten in der Seitenleiste einen Punkt, und oben in den Einstellungen steht
„Version X ist da“ mit „Was ist neu?“ und „Aktualisieren“. Sofort geht es über das Menü:
Morpha → „Nach Updates suchen …“ (Windows: Hilfe → „Nach Updates suchen …“). Ein
Klick lädt das Update, die App schliesst sich und startet neu. Während einer Aufnahme oder
Transkription wird nie aktualisiert. Zurück zu einer älteren Version: gleich darunter
„Vorherige Version installieren …“ – die Vorlesungen bleiben.

Die Vorlesungen liegen getrennt von der App und bleiben bei Updates und beim
Deinstallieren erhalten:

| | Datenordner |
|---|---|
| Mac | `~/Library/Application Support/Morpha` |
| Windows | `%LOCALAPPDATA%\Morpha` |

Bis 0.9 hiess er `Vorlesung-Sync`; Morpha übernimmt ihn beim ersten Start (siehe
[unten](#von-vorlesung-sync-zu-morpha)). Ablage (Windows: Datei) → „Datenordner zeigen“
öffnet ihn. Das Log steht dort unter `logs/app.log`.

### Datensicherung

Vor einem Update oder wenn du etwas ausprobierst: Einstellungen → **Datensicherung**.
Einmal unter „Ordner“ wählen, wohin die Sicherungen kommen – am besten ein externes
Laufwerk oder ein Cloud-Ordner (iCloud Drive, OneDrive), nicht der Datenordner selbst.
„Sichern“ legt dort eine Datei `Morpha-Sicherung-<Datum>.zip` an, mit allem: Vorlesungen
samt Ton und Folien, Texte mit Markierungen, Lernstand und Stundenplan, Gespräche mit Claude
und die Einstellungen. Nicht dabei sind die Whisper-Modelle, die lädt Morpha bei Bedarf neu.
Eine Sicherung ist etwa so gross wie alle Aufnahmen zusammen, ein Semester sind schnell ein
paar GB. Ist ein Update da, steht in den Einstellungen dabei, wann du zuletzt gesichert
hast. Während einer Aufnahme geht beides nicht.

**Zurückholen:** „Wiederherstellen …“, eine Sicherung wählen (die aus dem Ordner oder mit
„Andere …“ eine beliebige). Morpha zeigt, was drin ist, fragt nach, packt sie aus und
startet neu. Was vorher da war, wird nicht gelöscht: Es liegt im Datenordner unter „Vor
Wiederherstellung <Datum>“ – löschen, wenn alles passt. Hat ein Update etwas kaputt
gemacht: erst „Vorherige Version installieren …“, dann die Sicherung von vor dem Update
wiederherstellen. Die ZIP öffnet auch jeder Entpacker, falls du nur eine einzelne Datei
brauchst.

## Von Vorlesung-Sync zu Morpha

Bis 0.9 hiess die App Vorlesung-Sync. Wer sie hat, bekommt Morpha (ab 0.10.0) über das
normale Update – Vorlesungen, Einstellungen und die Verbindung zu Claude kommen mit:

- **Vorlesungen und Einstellungen:** Der erste Start von Morpha übernimmt den Datenordner
  von Vorlesung-Sync (er heisst danach `Morpha`). Läuft Vorlesung-Sync dabei noch, sagt
  Morpha das und wartet: Vorlesung-Sync beenden (eine laufende Aufnahme vorher stoppen),
  dann „Erneut versuchen“.
- **Mac:** Morpha fragt einmal neu nach Mikrofon und Mitteilungen – erlauben. Das alte
  Symbol im Dock entfernen und Morpha aus „Programme“ neu hineinziehen.
- **Windows:** Morpha ersetzt Vorlesung-Sync, die Verknüpfungen heissen danach Morpha.
- **Claude Desktop:** Ein Eintrag `vorlesung-sync` in der Konfiguration wird von selbst
  auf `morpha` umgestellt – Claude Desktop danach einmal ganz beenden und neu öffnen.
  Wer Claude mit 0.9.1 als Erweiterung verbunden hat, sieht in Morpha unter Einstellungen
  → Claude einen Hinweis: dort „Verbinden“, dann in Claude Desktop unter Einstellungen →
  Erweiterungen die alte Erweiterung „Vorlesung-Sync“ entfernen.
- **Claude Code:** `claude mcp remove vorlesung-sync`, dann den neuen Befehl aus den
  Einstellungen (siehe [unten](#1-morpha-verbinden)). Die Prompts heissen jetzt
  `/mcp__morpha__…`.
- **Geteilte Vorlesungen** heissen jetzt `.morpha`; alte `.vorlesung`-Dateien öffnet Morpha
  weiterhin.

## Mit KI und Anki lernen

Die App ist das Gedächtnis des Semesters, dein KI-Assistent der Tutor. Beides ist
optional: Ohne Assistent und ohne Anki bleibt alles andere gleich. Verbunden wird der
Assistent über MCP, einen offenen Standard für KI-Werkzeuge. Eingerichtet und getestet ist
Morpha mit **Claude** (Claude Desktop und Claude Code) – diese Anleitung beschreibt deshalb
Claude, und die Knöpfe in der App heissen so.

Über einen MCP-Server, der in der App steckt, liest Claude Vorlesungen, Folien, Transkripte, markierte Stellen,
Stundenplan und Lektüre – und schreibt zurück: offene Fragen als geklärt markieren (mit
Erklärung), Begriffe anlegen, Lese-Aufgaben aus einem Syllabus anlegen, Stellen in einem
Text mit wörtlichem Zitat anstreichen, Anki-Karten anlegen – mit der Stelle, aus der sie
stammen. Beim Lesen sieht Claude, was du im Reader offen hast, und schreibt Antworten und
Kernaussagen an den Rand der Seite. Alles, was Claude ändert, ist in der App als „von Claude“ zu sehen und lässt sich
einzeln zurücknehmen.

Alles läuft nur lokal:

- **morpha** – der MCP-Server, in der App enthalten (bis 0.9 `vorlesung-sync`). Die App
  muss offen sein, solange Claude damit arbeitet.
- **Morpha-Add-on für Anki** (optional) – damit legt Claude Karten über Morpha direkt in
  Anki an, unter jeder steht die Stelle aus der Vorlesung, und Heute kennt den Anki-Stand.
  Claude braucht dafür nichts Zusätzliches.

Gebraucht wird [Claude Desktop](https://claude.ai/download) oder
[Claude Code](https://claude.com/claude-code).

### 1. Morpha verbinden

**Claude Desktop – ein Klick:** Hilfe → „Einrichtung …“, Schritt „Claude verbinden“ →
„Mit Claude Desktop verbinden“ (oder Einstellungen → Claude → „Verbinden“). Claude
Desktop öffnet sich und fragt, ob es die Erweiterung „Morpha“ installieren soll –
bestätigen. Sobald Claude sich das erste Mal meldet, steht in der App „Claude
verbunden ✓“. Node.js braucht es dafür nicht, und ein Update der App ändert an der
Erweiterung nichts.

Lässt sich die Erweiterung nicht öffnen (ältere Claude-Desktop-Version, oder unter Windows
ist Claude nicht als Programm für `.mcpb`-Dateien eingetragen), trägt die App
sich stattdessen in `claude_desktop_config.json` ein – mit Sicherungskopie daneben, sonst
ändert sie nichts an der Datei. Dann Claude Desktop ganz beenden (Mac: ⌘Q; Windows: auch
das Symbol im Infobereich) und neu öffnen. Dieser Weg braucht die App in „Programme“
(nicht aus „Downloads“ gestartet).

**Claude Code:** In der Einrichtung und unter Einstellungen → Claude steht der fertige
Befehl zum Kopieren, gilt dann in allen Projekten. Mac:

```bash
claude mcp add --scope user morpha -- /Applications/Morpha.app/Contents/Resources/server/morpha-server --mcp
```

Windows (PowerShell):

```powershell
claude mcp add --scope user morpha -- "$env:LOCALAPPDATA\Programs\morpha\resources\server\morpha-server.exe" --mcp
```

**Von Hand in Claude Desktop** (falls der Knopf nicht geht): Claude → Einstellungen →
Entwickler → „Konfiguration bearbeiten“ öffnet `claude_desktop_config.json` (Mac:
`~/Library/Application Support/Claude/`, Windows: `%APPDATA%\Claude\`). Eintragen –
stehen dort schon andere Server, nur den Block `"morpha"` dazuschreiben, mit Komma
dazwischen:

```json
{
  "mcpServers": {
    "morpha": {
      "command": "/Applications/Morpha.app/Contents/Resources/server/morpha-server",
      "args": ["--mcp"]
    }
  }
}
```

Windows mit dem vollen Pfad, jeden Backslash doppelt, `NAME` = eigener Benutzername:

```json
{
  "mcpServers": {
    "morpha": {
      "command": "C:\\Users\\NAME\\AppData\\Local\\Programs\\morpha\\resources\\server\\morpha-server.exe",
      "args": ["--mcp"]
    }
  }
}
```

Unter Windows bleibt eine von Vorlesung-Sync aktualisierte App in deren Ordner: dann
`…\Programs\vorlesung-sync\resources\server\morpha-server.exe` statt `…\Programs\morpha\…`.
Danach Claude ganz beenden und neu öffnen.

### 2. Anki einrichten (optional)

Gebraucht wird [Anki](https://apps.ankiweb.net) auf diesem Rechner.

**Ein Klick:** Hilfe → „Einrichtung …“, Schritt „Anki verbinden“ → „Add-on installieren“
(oder Einstellungen → Anki → „Installieren“). Anki öffnet sich und fragt, ob es das
Add-on „Morpha“ installieren soll – mit Ja bestätigen, dann **Anki beenden und neu
öffnen**. Solange Anki offen ist, steht in den Einstellungen „Verbunden ✓“. Kein Node.js,
kein Add-on-Code, keine Konfiguration.

Was das Add-on macht:

- **Karten anlegen:** Bitte Claude um Karten („Mach Anki-Karten zu den ★-Stellen von
  gestern“) – Claude legt sie über Morpha im Deck des Kurses an, mit deinen Notiztypen.
  Rückgängig geht in Anki wie gewohnt (Bearbeiten → Rückgängig), Claude löscht nie Karten.
- **Quelle auf der Rückseite:** Unter der Antwort steht, woher die Karte stammt, z.B.
  „Mikroökonomie · VL03 · Folie 12 · 14:32 ▶“. Ein Klick öffnet Morpha genau dort, auch
  während einer Aufnahme (sie läuft weiter). Das klappt auch bei geschlossener Morpha – sie
  startet dann. Auf AnkiMobile und AnkiWeb fehlt die Zeile.
- **Karte erklären:** Hängst du an einer Karte, drück auf der Antwortseite `H` oder
  „Erklären“ neben „Bearbeiten“ (auf der Frageseite zeigt `H` zuerst die Antwort). Morpha
  gibt dir die Karte samt Auftrag zum Kopieren, für einen Chat mit Claude. Wer Claude Code
  nutzt, kann in den Einstellungen unter Anki „Erklären über Claude Code“ einschalten: Dann
  erscheint die Erklärung direkt unter der Karte, `N` führt sie im Fenster daneben als Chat
  weiter, und bei Karten aus einer Vorlesung holt „Mit Folie und Transkript“ den Beleg dazu.
  Dafür müssen Morpha und Anki offen sein, und Claude Code braucht eine eigene Anmeldung
  (`claude auth login`, die von Claude Desktop zählt nicht). Jeder Tastendruck und jede
  Nachfrage zählt auf dein Abo; Morpha speichert davon nichts.
- **Deutsche Version mit `↓`:** Hat eine Karte unten ein aufklappbares „Deutsch“ (bei den
  Notiztypen „Vorlesung Basic-Karte“ und „Vorlesung Cloze-Karte“, sobald das Feld Deutsch
  gefüllt ist), klappt der Pfeil nach unten es auf und wieder zu – wie ein Klick darauf.
  Ohne deutsche Version scrollt der Pfeil wie gewohnt. Eine andere Taste: in Anki unter
  Extras → Erweiterungen → Morpha → Konfiguration, `ausklappen_taste`. Ab Add-on 0.15.
- **Übersicht und Lernfortschritt:** siehe [Karten und Lernfortschritt](#karten-und-lernfortschritt).

Welches Deck zu welchem Kurs gehört: auf der Kursseite ⋯ → „Anki-Deck …“ (oder Claude
fragen). Dorthin legt Claude neue Karten des Kurses, und dieses Deck zählt die Startseite.

Bringt ein Update von Morpha ein neueres Add-on mit, hat das Zahnrad unten in der
Seitenleiste einen Punkt, und oben in den Einstellungen steht „Anki-Add-on X ist da“ mit
„Aktualisieren“ – derselbe Weg, danach Anki neu starten. In Anki selbst (Erweiterungen →
„Nach Updates suchen“) erscheint es nicht, das Morpha-Add-on kommt immer über Morpha.

**Bisher mit dem Anki-MCP eingerichtet** (Add-on „Anki MCP Server“, Code `124672614`, mit
Node.js)? Das braucht es nicht mehr. Erst das Morpha-Add-on installieren, dann in Claude
Desktop den Eintrag `"anki"` aus der Konfiguration entfernen (Claude → Einstellungen →
Entwickler → „Konfiguration bearbeiten“; in Claude Code `claude mcp remove anki`) und in
Anki das Add-on „Anki MCP Server“ (Extras → Erweiterungen → Löschen). Sonst legt Claude
Karten womöglich daran vorbei an – ohne Quelle auf der Rückseite.

### 3. Ausprobieren

Morpha (und Anki) öffnen und Claude fragen: *„Was steht diese Woche in Morpha an?“*
Claude antwortet mit den Terminen, offenen Fragen und fälliger Lektüre. In Claude Code
zeigt `claude mcp list` den Server als „Connected“. Mit Anki: *„Welche Decks habe ich in
Anki?“*

Fertige Abläufe gibt es als Prompts – in Claude Desktop über „+“ im Eingabefeld →
Morpha, in Claude Code als Befehl:

| Prompt | Claude Code | Was passiert |
|---|---|---|
| Nachbereiten | `/mcp__morpha__nachbereiten` | eine Vorlesung, die du gehört hast: kurz die vorige abrufen, Kernaussagen und ihr Warum aus dem Kopf, dann Abgleich mit dem Gesagten, offene Fragen klären, Begriffe festhalten, zwei eigene Prüfungsfragen. In Morpha: „Mit Claude nachbereiten“ oben in der Vorlesung |
| Nachholen | `/mcp__morpha__nachholen` | eine verpasste Vorlesung aus der Aufnahme von jemand anderem, ohne sie ganz zu hören: Gerüst, Schritt für Schritt mit Fragen an dich, was sich nachzuhören lohnt |
| Lesen | `/mcp__morpha__lesen` | einen Text gründlich (zusammen im Reader: Claude sieht Seite und Auswahl, beantwortet deine Fragen, klärt ?-Stellen, schreibt die Antworten an den Rand), gezielt (nur die Seiten, die zur Sitzung passen) oder nur über die Kernaussagen (fehlen sie, schreibt Claude sie und einen Überblick; du liest sie am Rand) |
| Vertiefen | `/mcp__morpha__vertiefen` | eine Person, Schule oder Theorie festigen: du erklärst, Claude prüft mit Beleg, ordnet ein und stellt Prüfungsfragen, auf Wunsch mit einem gefilterten Deck zum Thema in Anki |
| Rechnen | `/mcp__morpha__rechnen` | ein Thema rechnend erarbeiten: du rechnest auf Papier, Claude prüft nur den Ansatz |
| Sprechen | `/mcp__morpha__sprechen` | mündliche Prüfung üben: du sprichst zwei Minuten frei, Claude fragt als Prüfer nach (mit Einwänden, Stichwort statt Antwort); zum Schluss schreibst du drei Zeilen Position – Einwand – Antwort, und auf der Kursseite steht, wie jede Sitzung sass |
| Abfragen | `/mcp__morpha__abfragen` | Prüfungsfragen aus deinen ★-Stellen, Begriffen und dem, was betont wurde (im Stil deiner Altklausuren), gemischt über die Sitzungen, Wackeliges zuerst; bei Fehlern erst ein Hinweis, dann die Erklärung. Danach steht auf der Kursseite pro Sitzung sicher, wackelig oder Lücke, und Claude sagt, wann sie wieder dran ist; auf Wunsch ein gefiltertes Deck fürs Wackelige |
| Probeklausur | `/mcp__morpha__probeklausur` | im Format der echten Prüfung, mit Punkten und Korrektur – zusammengestellt im Stil deiner Altklausuren oder eine Altklausur selbst geschrieben; danach steht auf der Kursseite, wie jede Sitzung sass |
| Woche planen | `/mcp__morpha__woche` | Rückblick auf die Woche, dann ein Plan aus Blöcken innerhalb deiner Lernzeit – ab acht Wochen vor einer Prüfung mit einem Abfragen-Block pro Woche (mündlich: zweimal Sprechen), in den letzten zehn Tagen nach festem Ablauf. Nach deinem Okay steht er in Morpha auf Heute und in der Woche |
| Zusammenfassung | `/mcp__morpha__zusammenfassung` | Kernaussagen, Ablauf mit Folien, Begriffe, Prüfungsrelevantes und Offenes – erst nach deinem Okay in die App |
| Folien zuordnen | `/mcp__morpha__folien` | wenn nicht weitergeklickt wurde: welche Folie wann lief, aus Transkript und Folientexten – erst nach deinem Okay in die App. In Morpha: ⋯ → „Mit Claude zuordnen“ in der Vorlesung |
| Syllabus | `/mcp__morpha__syllabus` | Syllabus lesen, Lese-Aufgaben mit Fristen vorschlagen, nach Bestätigung anlegen |
| Kurs aufräumen | `/mcp__morpha__aufraeumen` | listet, was in einem Kurs nicht stimmt – fehlende Folien, nicht transkribierte Aufnahmen, Vorlesungen ohne Sitzung, doppelte oder leere, Scans ohne Text oder quer – und was Claude dagegen tun würde; geändert wird erst nach deinem Okay |
| Anki lernen | `/mcp__morpha__anki_lernen` | fällige Karten eines Kurses oder eines Unterdecks im Chat abfragen, Unverstandenes aus der Vorlesung erklären; bewertet wird danach in Anki. Fürs Unterdeck kopiert ihn „Mit Claude abfragen“ in Morpha |
| Meldungen ansehen | `/mcp__morpha__meldungen` | was du im Lernlauf oder auf der Landkarte gemeldet hast: Claude prüft jede Meldung an der Vorlesung, sagt, was es ändern würde, und ändert erst nach deinem Okay; die Antwort steht auf der Landkarte (siehe [Lernziele](#lernziele)) |

**Kursprofil:** *„Leg mit mir das Kursprofil für Mikro an“* – Claude fragt nach Prüfungsform,
Format, wie sich der Kurs lernt, wie viel Zeit er pro Woche bekommt, den Phasen bis zur
Prüfung, den Blöcken mit ihren Prompts und den Kartenregeln, zeigt dir alles und speichert
erst nach deinem Okay. Das Datum kommt aus dem Stundenplan; die Kursseite zeigt Prüfung,
Lernweise und Zeit pro Woche. Ein Profil, das schon in einer Datei steht, übernimmt Claude
auf Zuruf. Die Prompts von *Nachbereiten* bis *Probeklausur* richten sich danach: Mit `kurs`
kennt Claude Prüfung, Phase und Lernweise, und hat ein Block im Profil einen eigenen
Ablauf (etwa „Paper nach Q1–Q5“), führt Claude dich durch diesen.

**Kurse aufräumen:** Claude kann Vorlesungen umbenennen, in einen anderen Kurs
verschieben und der richtigen Sitzung im Fahrplan zuordnen, Folien aus dem Kursordner
anhängen oder durch eine neue Fassung ersetzen, die Transkription starten (mehrere laufen
nacheinander, nie während einer Aufnahme), Vorlesungen schon vor der Sitzung mit den
Folien anlegen, leere Vorlesungen löschen (nur solche ohne Aufnahme – alles andere löschst
du selbst in der App), Kurse umbenennen, zusammenlegen, einfärben oder archivieren, Texte
umbenennen und einem Kurs zuordnen, gescannte Seiten drehen und neu erkennen lassen, in
allen Texten suchen und doppelte Begriffe zusammenlegen. Zum Beispiel: *„Häng an Mikro
VL07 die Folien aus dem Kursordner und starte die Transkription“* oder *„Räum Mikro auf“*.
Titel, Kurs und Folien gehören nicht zum Lernstand: Diese Änderungen lassen sich nicht
über den Verlauf zurücknehmen, Claude nennt dir deshalb jeweils den Stand davor.

Sonst einfach fragen: „Erklär mir meine ?-Stellen aus Mikro VL05“, „Frag mich die
Definitionen von letzter Woche ab“, „Mach Anki-Karten zu den ★-Stellen von gestern“ – oder
beim Lesen „Was heisst das hier?“.

### Wenn es nicht klappt

| Meldung / Problem | Abhilfe |
|---|---|
| „Morpha läuft nicht“ / „Keine Verbindung“ | App öffnen. Claude findet sie danach von selbst wieder. |
| „Erweiterung installiert, noch nicht verbunden“ in der App | Claude Desktop öffnen, eine Frage stellen. Bleibt es dabei: Claude Desktop ganz beenden und neu öffnen. |
| „Morpha wurde aktualisiert … Claude ganz beenden und neu öffnen“ | Kommt nur mit dem Eintrag in der Konfiguration oder in Claude Code vor: Claude ganz beenden und neu öffnen. In Claude Desktop danach besser einmal „Verbinden“ – mit der Erweiterung kommt die Meldung nach Updates nicht mehr. |
| Hinweis auf die Erweiterung „Vorlesung-Sync“ | Siehe [Von Vorlesung-Sync zu Morpha](#von-vorlesung-sync-zu-morpha): neu verbinden, dann die alte in Claude Desktop entfernen. |
| Claude kennt ein neues Werkzeug nicht (etwa nach einem Update von Morpha) | Claude Desktop ganz beenden und neu öffnen. Zeigt Morpha unter Einstellungen → Claude „Die Erweiterung in Claude Desktop ist älter als diese App“: **Erweiterung aktualisieren** – danach bekommt Claude neue Werkzeuge mit, sobald Morpha aktualisiert ist. |
| „Fehler 404“ | Die App ist zu alt: Morpha → „Nach Updates suchen …“. |
| „… ist kein gültiges JSON“ | Die App fasst eine kaputte `claude_desktop_config.json` nicht an (die Erweiterung geht trotzdem). Die Datei in Claude → Einstellungen → Entwickler → „Konfiguration bearbeiten“ reparieren. |
| Server fehlt in Claude Desktop (Eintrag von Hand) | Meist ein Komma zu viel oder zu wenig in der JSON-Datei. Danach Claude ganz beenden. Logs: Mac `~/Library/Logs/Claude/`, Windows `%APPDATA%\Claude\logs\`. |
| „Anki ist nicht offen“ / „Morpha-Add-on fehlt in Anki“ | Anki öffnen. Bleibt es dabei, Einstellungen → Anki: „Noch nicht installiert“ → „Installieren“; „Installiert“ → Anki neu starten und unter Extras → Erweiterungen prüfen, ob Morpha eingeschaltet ist. |
| „Anki antwortet nicht“ | In Anki ist ein Fenster offen (Synchronisieren, Einstellungen) – schliessen und nochmal fragen. |
| Unter einer Karte steht keine Quelle | Nur Karten, die Claude über Morpha anlegt, haben eine – ältere oder von Hand angelegte nicht. |
