# Ballturnier – Kurzanleitung (ENTWURF)

`ballturnier.html` ist eine einzelne Datei, die komplett offline läuft (Doppelklick → öffnet im Browser). Es gibt keinen Server, kein Login und keine Internetverbindung. Alle Daten bleiben auf dem Gerät. Empfohlen: aktueller Edge, Chrome oder Firefox, für die Turnierleitung am besten am Laptop.

**Voreinstellungen wie beim Turnier 2025:**
- Felder T1–T2 Fußball, T3–T4 Handball, T5–T6 Basketball, Halle 7 Ballparcours.
- Beginn 8:40, 10 Min. Spiel und 10 Min. Wechsel.
- 3 Gruppen, a-Klassen in Gruppe C; jede Klasse spielt jede Ballsportart 2× und geht einmal in den Ballparcours (2 Klassen je Runde).
- 1 Punkt pro Tor bzw. Korb; Ballparcours-Punkte werden direkt eingetragen und zählen mit.
- Platzierungsspiele nach „Treffen in Halle 3“, danach Siegerehrung.

Alles lässt sich je Turnier ändern.

## Ablauf (Reiter oben)

1. **Rahmendaten**: Turniername und Datum. **Sportarten** hinzufügen, umbenennen oder entfernen: „Spiel“ (zwei Klassen gegeneinander, z. B. Volleyball) oder „Station“ (jede Klasse einmal, Punkte eintragen, z. B. Ballparcours, Torwandschießen; je Station ein/aus und Klassen je Runde). Eine neue Sportart braucht mindestens eine Halle; Sportarten mit eingetragenen Ergebnissen lassen sich nicht entfernen. Turniermodus: „feste Anzahl Spiele je Sportart“ (wie 2025) oder „jeder gegen jeden in jeder Sportart“.  Dazu Hallen/Felder mit Sportart, Zeiten und Blockpausen sowie der Schalter **„Platzierungsrunde durchführen“** – ohne Platzierungsrunde ergibt sich die Endplatzierung direkt aus der Vorrunde, die Siegerehrung folgt direkt danach. Der Überblick zeigt, ob alles ins Zeitfenster passt.
2. **Klassen**: Mehrere auf einmal eingeben, z. B. `8Ga 8Gb 8Ra` (oder eine Spalte aus Excel einfügen), dann Enter.
3. **Gruppen**: 1 bis 8 Gruppen anlegen (−/+ oder Zahl eingeben) und „Automatisch verteilen“. Voreingestellt wie 2025: Alle Klassen, die auf **a** enden (8Ga, 8Ra, 8Ma …), kommen in **Gruppe C**, die übrigen zufällig und möglichst gleich groß in A und B. Buchstabe und Zielgruppe sind einstellbar. Anpassen geht per Ziehen mit der Maus oder über das Auswahlfeld an der Klasse.
4. **Spielplan**: „Spielplan erzeugen“ berechnet die Vorrunde automatisch. Gegner kommen aus der eigenen Gruppe; bei ungerader Gruppengröße spielt je Runde eine Klasse gegen eine andere Gruppe, wie 2025 bei B und C. Ziele: keine Doppelbelegung, möglichst wenige Runden, wechselnde Sportarten und Gegner.
   - Verschieben: Spiel antippen, dann ein freies Feld oder ein anderes Spiel (Tausch) antippen.
   - Der Ballparcours ist eine eigene Station (Halle 7): Jede Klasse kommt genau einmal dran und hat in dieser Runde kein Spiel. Mit 12 Klassen und 2 Klassen je Runde sind es 7 Runden (8:40–10:50).
   - PDF: Gesamtplan, **Gesamtablauf** (Vorrunde, Treffen, Platzierungsspiele, Siegerehrung auf einer Seite), Pläne je Feld (für Halle 7 mit Spalten für Zeit und Punkte) und Laufzettel je Klasse.
5. **Ergebnisse**: Tore bzw. Körbe je Spiel eintragen; beim Ballparcours die Punkte (Zeit optional). Enter springt ins nächste Feld. Rechts steht die Tabelle live.
6. **Tabelle**: Rangliste je Gruppe nach Punkten. Gruppenübergreifende Spiele zählen für die eigene Klasse. Bei Gleichstand lässt sich die Reihenfolge manuell festlegen (Los).
7. **Platzierungsspiele** (auch schon vor der Vorrunde planbar: in Schritt 4 **„Endrunde einplanen“** anhaken; Gesamtspielplan, Hallenpläne und Laufzettel enthalten sie dann mit Platzhaltern wie „1. Gruppe A – 1. Gruppe B“, die Klassen erscheinen automatisch, sobald alle Vorrunden-Ergebnisse eingetragen sind): Gruppenpaare frei einstellbar (z. B. A–B und C–D); je Paar 1. gegen 1., 2. gegen 2. usw.
   - Weitere Runden (bei 2, 4 oder 8 Gruppenpaaren) je Rang wählbar: Sieger gegen Sieger, Verlierer gegen Verlierer – bei A–B und C–D z. B. Finale (Sieger 1.A–1.B gegen Sieger 1.C–1.D) und Spiel um Platz 3. Voreingestellt nur für die Gruppenersten; ohne weitere Runde entscheiden die Vorrundenpunkte.
   - Gruppe C bekommt ein Sonderspiel mit frei wählbaren Namen (voreingestellt „Allstars Gruppe C – Allstars“). Ihre Platzierung ergibt sich aus den Vorrundenpunkten.
   - Klassen ohne Gegenplatz (z. B. 5. Gruppe B) bekommen ein Zusatzspiel mit frei wählbarem Gegner, ohne Einfluss auf die Platzierung.
   - Sportart und Halle sind je Spiel frei und unabhängig voneinander wählbar; die Vorrunden-Sportart einer Halle steht nur als Hinweis dabei. Bei Unentschieden wird der Sieger mit Vermerk festgelegt.
   - Spiele aussetzen: Über „Gespielt werden“ (z. B. nur 1. gegen 1. oder bis 3. gegen 3.) oder je Spiel über das Häkchen „spielen“. Ausgesetzte Paarungen erhalten ihren Platz nach Vorrundenpunkten (wahlweise geteilter Platz). Spiele mit Ergebnis lassen sich nicht aussetzen.
8. **Urkunden**: Standardvorlage ist die Urkunde „Ballturnier BBS“ (eingebaut); Klasse und Platz werden automatisch in den Satz „… hat die Klasse 8Ga den 1. Platz erreicht.“ eingesetzt. Alternativ eigene Vorlage hochladen (PNG, JPG oder PDF) oder ohne Vorlage (schlichter Rahmen). Textfelder sind verschiebbar und frei änderbar, Platzhalter z. B. `{klasse}`, `{platzText}`. Danach eine PDF mit allen, nur den besten oder einzelnen Urkunden.
   - **Blanko-Urkunden**: eine Urkunde je Klasse ohne Platzierung („den ______. Platz erreicht.“) zum Ausfüllen von Hand in der Halle. Geht schon vor dem Turnier; nur die Klassen müssen eingegeben sein. Beim Drucken „Tatsächliche Größe“ bzw. 100 % wählen.

**⚙ Punkteschema & Daten**: Punkteschema je Sportart (Parameter oder eigene Formel), Reihenfolge bei Gleichstand, Backup und „Neues Turnier“.

## Turnier-Timer

„⏱ Timer“ oben rechts startet das Turnier: Mit dem Start wird sofort angepfiffen (Runde 1 oder eine gewählte Runde). Spieldauer und Pausen kommen aus dem Spielplan, die Uhrzeit dort spielt keine Rolle. Sie steht oben rechts auf jedem Reiter. Ein Klick darauf zeigt sie groß (mit „Vollbild“ oder „In eigenem Fenster“ für den Beamer, während du am Laptop weiterarbeitest). Die Uhr pfeift zu jedem Spielbeginn (1× lang) und Spielende (3× kurz). Mit ⏭ springst du direkt zum Anpfiff der nächsten oder einer späteren Runde (sofort oder in 1 Minute). Anhalten mit ⏸, unter ⚙ den Plan um 1 Minute verschieben oder den Timer beenden. Unter „⏱ Timer“ lassen sich zwei Tondateien (z. B. MP3) hinterlegen: eine für die letzte Minute der Spielzeit, eine für die letzte Minute der Pause. Sie starten 1 Minute vor dem Pfiff, laufen nur einmal und enden spätestens mit dem Pfiff; sie bleiben nur in diesem Browser. Vorher „Testpfiff“ und „Anhören“ prüfen. Das Fenster offen lassen und den Laptop nicht zuklappen. Nach dem Neuladen einmal klicken, damit der Ton wieder geht.

## Speichern und Backup – wichtig

- **Automatisch**: Nach jeder Änderung wird ein Zwischenstand im Browser gespeichert. Er bleibt nur in diesem Browser auf diesem Gerät.
- **Backup speichern** (oben rechts): Lädt den kompletten Stand als `Turnier_JJJJ-MM-TT_HHMM.json` herunter, einschließlich Urkundenvorlage.
- **Auto-Backup** (oben rechts, nur Edge oder Chrome am Computer): Einmal eine Datei wählen, z. B. auf OneDrive oder einem USB-Stick. Danach schreibt die App den kompletten Stand etwa 2 Sekunden nach jeder Änderung in diese Datei, immer in dieselbe Datei. Die Kopfzeile zeigt Dateiname und Uhrzeit. Nach dem Neuladen der Seite einmal auf **„Auto-Backup fortsetzen“** klicken, weil der Browser die Schreiberlaubnis neu bestätigen lässt. „Neues Turnier“ beendet das Auto-Backup, damit die Datei des alten Turniers nicht überschrieben wird. Laden geht wie bei jedem Backup über „Backup laden“.
- **Bildschirm sperren** („🔒 Sperren“ oben): Beim ersten Mal einen Code aus 4 Buchstaben/Zahlen festlegen. Die Sperre bleibt auch nach dem Neuladen bestehen. Code vergessen: im Sperrbildschirm eine Backup-Datei dieses Turniers wählen. Code ändern unter „Punkteschema & Daten“. Die Sperre schützt vor neugierigen Fingern, verschlüsselt aber nichts; zusätzlich den Laptop sperren (Windows-Taste + L), wenn er unbeaufsichtigt ist.
- **Erinnerung**: Läuft kein Auto-Backup, z. B. auf dem iPad oder in Firefox, erinnert die App alle 20 Minuten, wenn es Änderungen ohne Backup gibt.
- **Backup laden**: Stellt einen Stand vollständig wieder her, nach einem Warnhinweis. So geht es auf einem anderen Gerät weiter.
- Wer Browserdaten löscht oder in einem privaten Fenster arbeitet, verliert den Zwischenstand. Deshalb am Turniertag regelmäßig ein Backup speichern.
- **Neues Turnier**: Übernimmt auf Wunsch Hallen, Zeiten, Punkteschema und Urkundenvorlage als Vorbelegung.
- **↶ Frühere Stände** (oben rechts): Vor größeren Aktionen (Spielplan neu, Paarungen übernehmen, Backup laden, Neues Turnier …) und alle 3 Minuten sichert die App den Stand; die letzten 20 lassen sich wiederherstellen (auch das Wiederherstellen selbst ist rückgängig zu machen). Nur in diesem Browser, ohne Urkundenbild – ersetzt das Backup nicht.
- **Nur in einem Fenster arbeiten:** Ist das Turnier in zwei Fenstern/Tabs offen und wird woanders gespeichert, warnt die App sofort und speichert nicht mehr, bis entschieden ist: anderen Stand laden (empfohlen) oder diesen behalten (der andere wird unter „Frühere Stände“ gesichert).
- Ein geladenes Backup wird vor der Übernahme geprüft und gesäubert (Schutz vor manipulierten Dateien).

Eingebettete Bibliotheken (am Dateiende): jsPDF 4.2.1 und jsPDF-AutoTable 5.0.9 (MIT), pdf.js 6.4.299 (Apache-2.0) – jeweils ohne bekannte Sicherheitslücken zum Zeitpunkt der Erstellung.
