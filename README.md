# BurnICU — V1 Schicht- und Übergabeliste

Version 3.33.1 · Offline-fähige Web-App (PWA) für die Verbrennungs-Intensivstation V1.
Adresse: https://ftigiser-collab.github.io/BurnICU/

Daten bleiben ausschließlich lokal auf dem Gerät (Browserspeicher). Arbeitsdokument, keine Patientenakte — Aliasnamen verwenden.

## Hochladen (geht auch vom Handy)

Die Dateien sind kein Installationspaket — installiert wird die App erst von der Website aus.

1. github.com → Repo **BurnICU** öffnen (am Handy ggf. „Desktop-Website“ in Chrome aktivieren).
2. „Add file“ → „Upload files“ → diese Dateien auswählen:
   `index.html`, `sw.js`, `version.json`, `manifest.webmanifest`, `v1-alt.html`, `README.md`
   Gleichnamige Dateien werden ersetzt. Der Ordner `icons/` bleibt unverändert, er ist schon im Repo.
3. „Commit changes“. Nach 1–2 Minuten ist die neue Version unter der Adresse oben online (Settings → Pages: Branch `main`, `/ (root)`).

## Neu in 3.33.1

- **Blatt: Zusatzvolumen (ZV) bei der Basislaufrate.** „ZV“ antippen, Menge eintragen, Einheit ml oder ml/h. Geht zusätzlich zu Jonosteril oder Deltajonin.
- **Krea und HS:** „opB“ statt „unauffällig“, damit der Wert in die Zeile passt. Bisherige Einträge werden umbenannt.

## Neu in 3.33.0

- **Patientenblatt: Stern als Priorität.** Ein Tipp auf die Symbolspalte eines Organsystems setzt einen dezenten Stern unter das Symbol, ein zweiter entfernt ihn (1 und 4 pro A4). In der Eingabemaske geht es über den Stern neben der Überschrift. Der Stern bleibt je Patient stehen, bis er entfernt wird, und steht in der Legende.

## Neu in 3.32.2

- Blatt: „Überwachung“ zum Antippen bei „Aktuelles Problem“ und „Ziel aktuell“.

## Neu in 3.32.1

- **Blatt: vergangene „Nächste Intervention“ abhaken.** Liegt das Datum zurück, erscheint am Eintrag „durchgeführt“ / „nicht durchgeführt“, auch wenn die Liste eingeklappt ist. „durchgeführt“ übernimmt die Intervention mit ihrem Datum nach „Interventionen bisher“ (und damit in den Arztbrief). „nicht durchgeführt“ fragt nach einem neuen Termin; „Termin offen“ und „entfällt“ gehen auch.
- Am geplanten Tag selbst gibt es „heute durchgeführt“.

## Neu in 3.32.0

- **Patientenblatt: Nicht Gewähltes wird nicht mehr gedruckt.** Lasix-Perfusor / Lasix i.v. / Torem, Jonosteril / Deltajonin sowie die Ankreuzzeilen bei den Konsilen stehen nur noch auf leeren Blättern. Bei eingetragenen Konsilen steht nur der aktuelle Stand.
- **Alter aus den Stammdaten** wird in der Kurzinfo auch ohne „J.“ erkannt („58“, „58 m“, „m, 58“, „58a“).
- **ITS-Tag im Kopf** von Blatt (1 und 4 pro A4) und Eingabemaske; Aufnahmetag = Tag 1.
- **Krea und HS getrennt**, jeweils mit „unauffällig“ zum Antippen. Bisherige Werte wie „1,4 / 72“ verteilen sich von selbst auf beide Felder.
- **Schrittmacher: Abfrage der Indikation** (auch „unbekannt“ oder frei) in den Vorerkrankungen und beim Rhythmus. Steht bei den Vorerkrankungen als „Schrittmacher / ICD (AV-Block III°)“.

## Neu in 3.31.2

- **Blatt: CiCa fragt den Entzug ab.** Nach dem Antippen von CiCa im Feld Diurese erscheint das Feld „CiCa: Entzug“ in ml/h, hervorgehoben, solange es leer ist. Auf dem Ausdruck steht „CiCa Entzug 100 ml/h“, ohne Wert mit Schreiblinie.

## Neu in 3.31.1

- **Patientenblatt: „kein“ / „keine“ bei Keim und AB**, wenn in Infektio nichts eingetragen ist (1 und 4 pro A4). Leere Blätter bleiben leer. Das Feld bleibt auch leer, wenn Einträge nur ausgeblendet sind oder aus der Vorschicht noch ein eigener Eintrag wie „ausstehend“ steht.

## Neu in 3.31.0

- **Patientenblatt: 4 Patienten pro DIN A4.** Unter „Drucken“ → „Patientenblatt A4“ umschaltbar zwischen „1 pro A4“ und „4 pro A4“, die Wahl wird gemerkt. Dieselben Felder in klein, Legende einmal je Seite für alle vier.
- Passt ein Patient auch klein gesetzt nicht in ein Viertel, bekommt er eine halbe Seite; es wird nichts abgeschnitten.
- „Blatt drucken“ aus der Eingabemaske druckt weiterhin eine ganze Seite.

## Neu in 3.30.3

- **Blatt, Ernährungsreiter: letzter Stuhlgang.** Heute, gestern, vorgestern oder Datum; ab 3 Tagen mit Hinweis auf die SOP. Steht auf dem Ausdruck im Kasten Ernährung, ohne Eintrag als Zeile zum Ausfüllen.
- Der Eintrag ist derselbe wie unter Abdomen in der ITS-Ansicht. Ein späteres Datum legt einen neuen Eintrag an, ein früheres korrigiert den letzten.

## Neu in 3.30.2

- Blatt, Ausdruck: Der aktuelle Laborwert bleibt in einer Zeile zusammen (z. B. „1,1 / 48“ bei Krea / HS).

## Neu in 3.30.1

- **Blatt: Basislaufrate im Kasten Niere.** Jonosteril oder Deltajonin antippen, dazu die Laufrate in ml/h. Leer steht auf dem Ausdruck „Jonosteril / Deltajonin ___ ml/h“ zum Ausfüllen.

## Neu in 3.30.0

- **Blatt: Konsile.** Auge, Uro, Neuro und Psychiatrie zum Antippen (andere Abteilungen frei). Danach Fragestellung, „Mitbeurteilung“ und Stand: gestellt, Kollege kommt am (Datum) oder noch anrufen. „Noch anrufen“ steht von selbst in den To-dos, „angerufen“ dort setzt das Konsil auf „gestellt“.
- Die Konsile sind dieselben Einträge wie die Rücksprachen in ITS und Shorti: Sie erscheinen auch im Reiter To-Do, im Druck „Schicht & Übergabe“ und im Arztbrief. Noch nicht angeforderte heißen im Brief „vorgesehen, noch nicht angefordert“.
- **Blatt: Ernährung unter Infektio.** Der Ernährungsbereich der Hauptansicht (laufende Zufuhr, Produktauswahl, Bedarf und Defizit, SOP-Vorschläge) samt Ernährungsrechner, aufklappbar.
- Auf dem Ausdruck neue Zeile mit Ernährung (Zufuhr, kcal und Protein mit Deckung, Stand) und Konsilen (Fragestellung, Stand zum Ankreuzen). Beide Kästen lassen sich wie jeder Parameter entfernen.

## Neu in 3.29.7

- **Blatt: Einträge ein- und ausklappen.** „Verlauf bisher“, „Interventionen bisher“ und „Nächste Intervention“ haben ab zwei Einträgen (oder bei langem Text) einen Knopf „einklappen“, in der Maske und auf dem Blatt unter „Drucken“. Eingeklappt bleibt der jüngste Eintrag stehen, bei „Nächste Intervention“ der nächste anstehende, dazu „+ x weitere Einträge“.
- Maske und Druck werden getrennt eingeklappt und je Patient gemerkt: Was in der Maske eingeklappt ist, wird trotzdem vollständig gedruckt, solange es nicht auch auf dem Blatt eingeklappt ist. Karten und Arztbrief zeigen weiterhin alles.

## Neu in 3.29.6

- **Blatt: Interventionen immer mit Datumsabfrage.** Bei „Interventionen bisher“ und „Nächste Intervention“ folgt nach dem Antippen oder freien Eintippen die Frage nach dem Datum (heute / gestern / vorgestern bzw. heute / morgen / übermorgen, anderes Datum oder „Datum unbekannt“). Derselbe Eingriff lässt sich mit verschiedenen Daten mehrfach eintragen; Datum und Text sind in der Liste änderbar. Wer „26.12. Nekrektomie“ tippt, wird nicht gefragt.
- Auf Blatt, Karten und im Arztbrief stehen die Interventionen zeitlich sortiert mit Datum; im Brief entfällt ein Eintrag nur, wenn derselbe Eingriff am selben Tag schon unter „Operationen und Interventionen“ steht. Bisherige Einträge bleiben erhalten, ihr Datum lässt sich nachtragen.
- Neu in der Auswahl beider Felder: BTM (Biodegradable Temporizing Matrix).

## Neu in 3.29.5

- **Blatt:** VAC-Wechsel, Débridement und Verbandswechsel Bad stehen in der Auswahl bei „Interventionen bisher“, „Nächste Intervention“ und „To-dos Schicht“.

## Neu in 3.29.4

- **Blatt blendet Überflüssiges aus:** ohne Beatmungsgerät (Raumluft, O2-Brille/-Maske, HFNC, feuchte Nase) verschwinden PEEP und DU; steht Noradrenalin auf „kein“, verschwinden Vasopressin und Dobutamin (außer dort ist ein Wert eingetragen). Leere Felder blenden nichts aus. Zurückholen über „wieder einblenden“ bzw. „+ Parameter“.
- **Diurese mit Diuretika im selben Feld:** Lasix-Perfusor (mg/h und ml/h, ohne Umrechnung, da keine Konzentration hinterlegt ist), Lasix i.v. und Torem mit Dosis. Ohne Auswahl stehen die drei klein zum Einkreisen auf dem Ausdruck.

## Neu in 3.29.3

- **Blatt: Anti-Xa und PCT bleiben 4 Tage stehen** (übrige Laborwerte 48 h), beide mit Feld für das Abnahmedatum. Das Datum steht immer dabei, auch beim älteren Wert, wenn es ein anderer Tag war. Als aktuellster Wert gilt der mit dem jüngsten Abnahmedatum.

## Neu in 3.29.2

- **Blatt: Dosen und Laufraten.** Zu jedem gewählten Medikament (Sedierung, Analgesie, Diuretikum, weitere Antikoagulation) erscheint eine Zeile für die Dosis: Perfusoren mit gewichtsadaptierter Dosis und ml/h, in beide Richtungen umgerechnet; übrige Medikamente frei bzw. per Schnellwahl nach SOP, z. B. Hydromorphon retard 2 / 4 / 8 mg 1-0-1, akut 1,3 mg b. B.
- Noradrenalin, Dobutamin und Adrenalin haben zusätzlich ein ml/h-Feld (Umrechnung mit Gewicht und hinterlegter Konzentration), Vasopressin und Heparin ein ml/h-Feld ohne Umrechnung. Ohne Gewicht wird nicht umgerechnet.
- Im Druck steht je Medikament eine Zeile; ohne Dosis mit Schreiblinie und Einheit. Neuer Parameter „Weitere Perfusoren“ im Kreislauf („+ Parameter“).
- Hydromorphon ist in der Auswahl in retard und akut getrennt.
- **Laborwerte auf dem Blatt** haben einen kleinen Verlauf: neuer Wert unter „neu“, der neueste steht groß und fett, der vorherige klein daneben (mit automatischem Pfeil), nach 48 h werden sie gelöscht. Sie bleiben damit auch über den Schichtwechsel stehen; ist der neueste nicht von heute, steht das Datum dabei.
- Auch in den übrigen Drucken (Schicht & Übergabe, Shorti, einfache Maske) ist der neueste Laborwert jetzt größer und fetter als der alte; der graue Rand um die Seite wird nicht mehr mitgedruckt.

## Neu in 3.29.1

- **Arztbrief übernimmt „Verlauf bisher“ vom Patientenblatt**, getrennt in „Interventionen“ und „Sonstige Besonderheiten“ — eigener Abschnitt nach „Aufnahme“, in beiden Brief-Varianten. Links in der Briefansicht lässt sich jede Zeile abwählen.
- Keine Dopplungen: Interventionen ohne Datum, die schon unter „Operationen und Interventionen“ stehen, werden nicht noch einmal genannt. „Aufnahme über Schockraum“ und „Zuverlegung“ füllen den Aufnahmesatz.
- Intubation, Extubation und Re-Intubation stehen in der Auswahl jetzt bei „Interventionen bisher“.

## Neu in 3.29.0

- **Drucken → „Patientenblatt A4“:** eine DIN-A4-Seite je Patient zum handschriftlichen Arbeiten, dezent farbig getrennte Kästen: Name/Alter, Aufnahmediagnose, aktuelles Problem, relevante VE, Zeitachse (Verlauf und Interventionen bisher → Ziel aktuell → nächste Intervention), Neuro, Beatmung, Kreislauf, Niere, Antikoagulation, Infektio, To-dos Schicht, Übergabe.
- **Automatisch übernommen** werden nur Name, Alter, Diagnose, VE sowie Keim und AB aus der Infektio-Karte (einzeln ausblendbar). Alles andere, auch das Labor, bleibt leer.
- **Kontextmenü** je Feld (antippen, am PC auch Rechtsklick): Auswahl, freier Text, Verlaufspfeil ↑ = ↓, Parameter entfernen (nur bei diesem Patienten oder bei allen). „+“ am Rand fügt weitere oder eigene Parameter hinzu, „+ Kasten“ zusätzlich Abdomen & Ernährung und Wunde & Zugänge. Ohne Auswahl stehen die drei Pfeile zum Einkreisen da.
- Eingetragene Messwerte gelten nur für die laufende Schicht (ohne Schichtstart 16 h), damit keine alten Werte gedruckt werden; Problem, Verlauf, Ziel und To-dos bleiben bis „Einträge leeren“. Gespeichert unter `p.pblatt`.
- **Eigene Eingabemaske „Blatt“** (Knopf „→ Blatt“ im Patientenkopf, wie Shorti, gilt je Patient; auch in den Stammdaten unter Ansicht): alle Felder des Blatts mit Auswahl, freiem Text und Pfeilen, Infektio-Karte für Keim und AB, „Blatt drucken“ direkt aus der Maske. In der nächsten Schicht steht der letzte Wert grau im Feld, eine neue Zahl setzt den Pfeil automatisch, „=“ übernimmt den alten Wert. „Meine Schicht“ hat einen eigenen Abschnitt „Blatt“.
- **IMC-Ansicht entfällt** (ersetzt durch „Blatt“). Patienten, die bisher auf IMC standen, öffnen in der ITS-Ansicht; Tagescheck-Einträge, Rücksprachen und Verlegungsplanung stehen dort unter Organe & Therapie bzw. Devices & Orga.
- Was auf dem Blatt steht, bleibt beim Wechsel sichtbar: aufklappbar „Vom Patientenblatt“ in ITS, Shorti und einfacher Maske und als Zeile „Blatt“ im Druck „Schicht & Übergabe“. In Fokus und Labor fließt es nicht ein.
- Leere Blätter ohne Patient, Patienten einzeln abwählbar, Abkürzungslegende nur für das, was auf dem Blatt vorkommt. Viel Text verkleinert zuerst den Schreibraum, dann die Schrift; passt es trotzdem nicht, läuft das Blatt auf eine zweite Seite, statt etwas abzuschneiden.
- Die Leiste der Druckarten bricht auf schmalen Bildschirmen um, statt Einträge abzuschneiden.

## Neu in 3.28.5

- **Shorti: Bilanzziel und Bilanz** in der Karte „Kreislauf, Bilanz, Sedierung & Beatmung“ — Ziel per negativ / ausgeglichen / positiv oder als Menge (ml/24 h), Vorschlag aus der ITS-Logik mit einem Klick übernehmbar (Begründung hinter (i)); 24-h-Bilanz eintragen mit Vorwert und Hinweis „Ziel verfehlt“. Gleiche Daten wie „Volumen & Bilanz“ in der ITS-Ansicht.
- Bilanz steht auch auf beiden Shorti-Drucken (Schicht-Blatt mit Schreibfeldern, wenn noch nichts eingetragen ist, plus Feld „neu“) und auf der Shorti-Karte im Zimmerplan.

## Neu in 3.28.4

- **Hydromorphon als Standard-Analgetikum:** in Shorti unter Analgesie Schnellwahl „Hydromorphon retard 2 / 4 / 8 mg 1-0-1“ und „akut 1,3 mg b. B.“ (verschwindet, sobald angesetzt); Hydromorphon zusätzlich in den Schmerz-Chips (Neuro), den Medikamenten-Chips und der Analgosedierung beim Verbandswechsel; Eingabebeispiel in der IMC-/einfachen Maske jetzt Hydromorphon.
- **Retard und Akut getrennt:** eine Dosisänderung über den Medikamentennamen ersetzt nur noch die passende Form (retard bzw. akut/b. B.), vorher hat „Hydromorphon akut …“ das laufende „Hydromorphon retard …“ überschrieben.
- Als Analgetika erkannt werden zusätzlich Jurnista, Tapentadol/Palexia, Oramorph, Targin und Novaminsulfon.

## Neu in 3.28.3

- **Shorti: Sedierung/Analgesie und Basislaufrate** — in der Karte „Kreislauf, Sedierung & Beatmung“: RASS und CAM-ICU (Auswahl), laufende Sedativa und Analgetika mit Dosis (neu eingeben bzw. gleichen Namen mit neuer Dosis, × beendet), Basislaufrate in ml/h mit SOP-Vorschlag. Beides steht auch auf beiden Shorti-Drucken und auf der Shorti-Karte im Zimmerplan.
- **Shorti: „Aus der ITS-Ansicht (48 h)“** — was in der ausführlichen Ansicht in den letzten 48 h neu eingetragen oder bestätigt („unverändert“) wurde, erscheint je Organsystem in der Shorti-Maske und auf beiden Drucken, dazu neu angesetzte/abgesetzte Medikamente und neue/entfernte Devices. Katecholamine, Sedierung, Beatmung, Weaning und Lappenkontrollen stehen weiter in ihren eigenen Feldern.
- **Druck:** „Aktuelles Problem“ überlappt nicht mehr mit dem Text (Beschriftungen brechen um). Ein langer Patientenblock darf auf die nächste Seite umbrechen statt eine leere erste Seite zu erzeugen; das Schicht-Arbeitsblatt hat etwas kompaktere To-Do-Spalten. Der Update-Hinweis wird nicht mehr mitgedruckt.

## Neu in 3.28.2

- **Shorti-Labor in Gruppen**, dezent farbig hinterlegt (App und Druck): Blutbild & Gerinnung (Hb, Thrombozyten, Anti-Xa) · Entzündung (Leukozyten, CRP, PCT) · Niere & Elektrolyte (Krea, Harnstoff, K+, Na+) · Stoffwechsel (Laktat) · beim Stromunfall zusätzlich Muskel (CK, Myoglobin). Fibrinogen und Glukose sind keine Startwerte mehr; weitere Werte über „weiterer Laborwert“ (lassen sich mit × wieder aus Shorti nehmen).
- **PCT und Anti-Xa** bleiben 4 Tage stehen — älter als 24 h nur noch der letzte Wert mit Datum als Referenz, kommt ein neuer Wert dazu, steht er mit Trendpfeil daneben.
- **Shorti-Drucke:** Wunde/OP nennt nur die erfolgten OPs und Interventionen (mit POD), geplante Eingriffe stehen nur unter Procedere. Feld heißt „Aktuelles Problem“.
  - Schicht-Arbeitsblatt: To-Do-Spalten bis unten mit Schreiblinien gefüllt, zwei Zeilen je Aufgabe; Notizen/Sonstiges mit fünf Linien.
  - Übergabe: ein Kasten „To-Do“ (übernimmt die zu übergebenden Aufgaben, zwei Zeilen je Aufgabe, Rest mit Linien), daneben „Notizen“ mit Linien; „weitere offen“ entfällt.

## Neu in 3.28.1

- **Mehrere Nachweise je Erreger:** Derselbe Erreger lässt sich an mehreren Tagen, aus verschiedenen Materialien und Lokalisationen eintragen. Antippen eines schon erfassten Erregers legt einen weiteren Nachweis an (statt ihn zu löschen); im Dialog stehen die bisherigen Nachweise, „Übernehmen + weiterer Nachweis“ speichert und öffnet direkt den nächsten. In der Liste steht der Erreger einmal mit allen Nachweisen darunter (je mit „Wann behandeln?“ und eigenem × zum Entfernen) und „+ weiterer Nachweis“. Erreger-Bundle, Übersicht, Verlauf und Druck fassen die Nachweise je Erreger zusammen.
- **Lappenkontrollen beenden:** in der Lappenkontrolle der Knopf „Lappenkontrollen beenden“ — die 2-stündlichen Kontrollen und das To-Do entfallen, das Ende steht mit Uhrzeit unter Wunde; 24 h lang „wieder aufnehmen“ möglich, eine neue Lappen-OP startet die Kontrollen neu. Die Lappenkontrolle ist jetzt auch in Shorti und auf beiden Shorti-Drucken.

## Neu in 3.28.0

- **Shorti — Kurzmaske für kurze ITS-Einsätze** (ein bis zwei Tage am Stück): neuer Knopf „→ Shorti“ im Patientenkopf (wie ITS/IMC, gilt nur für diesen Patienten) und in den Stammdaten unter Ansicht/Maske. Alle übrigen Daten bleiben erhalten; „→ ITS“ bzw. „→ IMC“ (Alltag: „→ Intensivpatient“ / „→ einfache Maske“) schaltet zurück.
  - **Aktueller Stand:** Hauptproblem, Ziel, Wunden/OP-Stand (frei), dazu automatisch letzte OP mit POD und nächster geplanter Eingriff.
  - **Verlauf:** freie Zusammenfassung, Knopf „Vorschlag aus den Daten“ (Aufnahme, Verlauf/OP, Beatmung, Erreger, Antiinfektiva), darunter die automatische Verlaufskette und der Schnell-Eintrag.
  - **Nächste Interventionen:** eigene Punkte plus automatisch geplante Eingriffe, Verlegung und AB-Ende; Eingriffe planen bzw. als erfolgt markieren wie gewohnt.
  - **Rücksprachen und ⚑ Übergabe-Punkte** (erfolgte und offene Konsile).
  - **Kreislauf & Beatmung:** Katecholamine (µg/kg/min, ml/h in Klammern), Beatmungsmodus mit PEEP und Druckunterstützung (ASB), P/F, bei invasiver Beatmung, Trachealkanüle oder begonnenem Weaning die **Weaning-Stufe nach SOP (1–11)** und ein **Weaning-Plan**.
  - **Infektio:** aktueller Status (Antiinfektiva mit Tag und geplantem Ende, Erreger mit Material, **Lokalisation** und Datum), Schnell-Eingabe, Prüfhinweise, Infektio-Verlauf; die vollständige Infektio-Karte lässt sich aufklappen.
  - **Labor nur aus den letzten 24 h** — ältere Werte erscheinen nicht mehr als Referenz, Trendpfeil nur innerhalb dieser 24 h; weitere Werte frei ergänzbar.
  - **To-Dos in drei Räumen:** von der Vorschicht übernommen (vor Schichtbeginn angelegt) · in dieser Schicht angefallen · zu übergeben (⚑ verschiebt, ↩ holt zurück). Bei der nächsten Schicht landen die übergebenen automatisch bei „übernommen“.
  - Zimmerplan/„Meine Schicht“: eigener Abschnitt „Shorti“ mit Problem, Ziel, Katecholaminen, Beatmung, AB und To-Do-Stand.
- **Zwei neue Druckformate** (Drucken → „Shorti · Schicht“ / „Shorti · Übergabe“, wahlweise alle eigenen Patienten oder nur Shorti-Patienten, optional eine Seite pro Patient):
  - **Schicht-Arbeitsblatt:** Stand, Kreislauf/Beatmung, Infektio, Labor 24 h mit Leerfeldern zum Nachtragen, Procedere, To-Dos in drei Spalten mit leeren Kästchen, Notizlinie.
  - **Übergabe:** Verlauf (Zusammenfassung + Verlaufskette), aktueller Stand, Procedere, Rücksprachen, Übergabe-Punkte, Infektio-Verlauf und aktueller Status, Labor 24 h, Katecholamine, Beatmung/Weaning, „To-Do zu übergeben“ hervorgehoben, weitere offene darunter. Abkürzungslegende auf beiden Blättern.
  - Shorti-Patienten erscheinen auch im Druck „Schicht & Übergabe“ im Übergabe-Format.
- **Infektionsteil auf Stand Infektio v4.6** (Daten komplett übernommen: Fachprüfung Durchgang 1, Kombinationspartner, Wann behandeln, Erreger-Bundle):
  - **Wann behandeln?** Pathogenität je Erreger (obligat/fakultativ pathogen, opportunistisch, häufige Kontaminante) und Einordnung nach Material (behandeln / je nach Klinik / meist nicht) — im Nachweis-Dialog, je Erreger in der Liste und als Prüfhinweis, wenn eine Therapie läuft, der Nachweis aber meist Besiedlung oder Kontamination ist.
  - **Erreger-Bundle:** bei mehreren Erregern sucht die App Einzelsubstanzen und Kombinationen (bis zu drei Substanzen), die alle erfassen — mit hinterlegten Kombinationsgründen, Freigabestatus, Warnstufen und „übernehmen“. Erreger lassen sich für die Berechnung abwählen; zweifelhafte Nachweise sind mit „?“ markiert.
  - **Negativliste für laufende Therapie:** Warnung bei redundanten oder schädlichen Kombinationen (z. B. zwei Betalaktame, zwei MRSA-Substanzen, Vancomycin + Pip/Tazo), bei Substanzen, die nie allein laufen dürfen (Rifampicin, Fosfomycin, Aminoglykoside), und bei kritischer Begleitmedikation (z. B. Meropenem + Valproat, Linezolid + serotonerge Substanzen, Clarithromycin + CYP3A4-Substrate).
  - Erregernachweise haben jetzt das Feld **Lokalisation** (erscheint in Listen, Verlauf und Druck).
- Abkürzungen: AB Antibiotika/Antiinfektiva · ASB assistierte Spontanatmung · CPAP kontinuierlicher positiver Atemwegsdruck · IMC Intermediate Care · ITS Intensivstation · MRSA methicillinresistenter S. aureus · P/F Horovitz-Quotient · PEEP positiver endexspiratorischer Druck · POD postoperativer Tag · SOP Standardvorgehen · VKOF verbrannte Körperoberfläche

## Neu in 3.27.1

- Die neue App heißt **LUminate** und liegt im eigenen Repo **LUminate**: https://ftigiser-collab.github.io/LUminate/ (der Ordner `start/` entfällt). Gleiche Domain → weiterhin derselbe Speicher wie BurnICU.
- Menü ⋯ → „LUminate“ und „LUminate ↗“ in der Schockphase-Karte zeigen auf die neue Adresse.

## Neu in 3.27.0

- **LUminate** (Verbrennung ≥ 20 % VKOF, Aufnahme bis Tag 5): Checkliste mit Kontext (Pathophysiologie, Studien, SOP nur auf Klick) und Volumentherapie mit Stundentabelle, Nachtragen für Spätankömmlinge und Anweisung nach SOP. Nutzt **denselben Speicher** wie BurnICU: Patienten, Checkliste 48 h, Diurese, Laufraten, Labor, IAP, PiCCO-HI und Transfusionen gelten in beiden Apps.
- **Live-Abgleich:** BurnICU übernimmt Änderungen aus LUminate oder einem zweiten BurnICU-Fenster sofort (ohne Neuladen) und überschreibt sie nicht mehr.

## Neu in 3.26.0

- **24-h-Ablaufplan zum Ausdrucken** (Verbrennung > 30 % VKOF, erste 48 h): Knopf „24-h-Plan drucken“ in der Schockphase-Karte oder Drucken → „Verbrennung 24 h“ (Patienten wählbar, ab jetzt oder ab Unfall). Eine A4-Seite je Patient:
  - Kopf mit Unfallzeit, VKOF, Gewicht, IHT/Strom, ABSI; Kästen Rule of 10, Laufrate jetzt, Diureseziel, Volumen seit Unfall (Ist/Soll), Grenzen (Ivy-Index, 6 ml/kg/% VKOF); Hinweis „Jetzt …“ und ggf. Defizit/Übertherapie.
  - **Schritt-Tabelle** von 0,5 × bis 2 × Rule of 10: Rate suchen, +20 % bzw. −10 % ablesen; Rule of 10 umrandet, aktuelle Rate gelb, über 2 × Rule of 10 grau (Eskalation).
  - **Stundentabelle (24 Zeilen)**: Diurese ml, ml/kg/h, Ziel ✓, HI, ScvO2, Laktat, Rekap, Entscheidung ↑ = ↓, Laufrate neu, Soll kumulativ ab Unfall (vorberechnet), Ist kumulativ, IAP alle 4 h, Kürzel. Vergangene Stunden sind aus den eingetragenen Werten vorbefüllt (grau). Linie bei h 8, h 24, h 48.
  - **Must-dos mit Uhrzeit** zum Abhaken: offene Punkte der Checkliste 48 h im Zeitfenster, CO/Cyanid-Schritte bei Verdacht, CK/Myoglobin-Zeiten bei Strom; Legende der Abkürzungen.
- **(i) statt grauer Erklärtexte**: Hinweise in den Bereichsköpfen und rund 70 erklärende Zeilen (SOP-Herkunft, Bedienhinweise, Quellen) stehen nur noch hinter einem kleinen (i) — antippen zeigt den Text, antippen daneben schließt ihn. Statusmeldungen und Warnungen bleiben sichtbar.
- Abkürzungen: VKOF verbrannte Körperoberfläche · IHT Inhalationstrauma · ABSI Abbreviated Burn Severity Index · HI Herzindex · ScvO2 zentralvenöse O2-Sättigung · Rekap Rekapillarisierungszeit · IAP intraabdomineller Druck · CK Kreatinkinase · CO Kohlenmonoxid · SOP Standardvorgehen

## Neu in 3.25.0

- **Schockphase auf der Übersicht** (≥ 20 % VKOF, h 0–48 nach Unfall), ganz oben unter den Pflichtwerten:
  - Kopf: Stunde nach Unfall, Unfallzeit, h 8, Ende h 48; ab > 40 % VKOF der **ABSI** mit Überlebenswahrscheinlichkeit (fehlen Alter/Geschlecht, steht das da).
  - **Eine klare Anweisung** nach SOP-Reevaluation: „Laufrate erhöhen 450 → 540 ml/h (+20 %)“, „senken (−10 %)“, „halten — nächste Reevaluation um …“ oder „Stundendiurese eintragen“, mit Knopf „übernehmen“; darunter die fünf Ziele (Diurese, HI, ScvO2, Laktat, Rekap) als ✓/✗/?.
  - Kacheln: Diurese letzte Stunde (direkt eintragen), Laufrate (direkt ändern), **Volumen seit Unfall** (Ist gegen Rule of 10 × Stunden ab Stunde 0) und Grenzen (ml/kg/% VKOF, Ivy-Index).
  - **Präklinik + Schockraum**: Menge und Uhrzeit „bis“ eintragen; die App vergleicht mit dem Soll ab Unfall. Defizit > 20 % (mind. 500 ml) und Diurese unter Ziel → Vorschlag einer höheren Laufrate für die nächsten Stunden (bis h 8, sonst 4 h; max. 2 × Rule of 10), Diurese im Ziel → nicht nachschieben. Übertherapie → Laufrate nicht über Rule of 10, −10 % (Fluid Creep); bei Übertherapie und trotzdem Oligurie → abdominelles Kompartmentsyndrom, HI, Blutung, Myoglobin prüfen statt steigern.
  - Fehlt die Unfallzeit, fragt die Karte danach. Die Karte erscheint auch in der IMC-Ansicht bzw. einfachen Maske.
- **ABSI ab > 40 % VKOF** zusätzlich in der Kopfzeile des Drucks, in der Zusammenfassung „Verbrennung“ und auf der Checkliste 48 h.
- **CK nach SOP Crush**: Myoglobin-Peak < 24 h (> 4.000 ng/ml), CK-Peak 24–36 h (> 5.000 U/l → SOP Crush); serielle Kontrolle alle 6 h, endet erst, wenn CK nach h 24 fällt.
- **FFP nur nach Gerinnungssituation**, nicht mandatorisch (Checkliste, To-Do, Erinnerung, Volumenhinweise, Wissen).
- **RASS/BPS/CAM-ICU** erscheinen nicht mehr als automatisches To-Do.
- **ACS** überall ausgeschrieben als „abdominelles Kompartmentsyndrom“ (keine Verwechslung mit akutem Koronarsyndrom).
- Abkürzungen: ABSI Abbreviated Burn Severity Index · VKOF verbrannte Körperoberfläche · SR Schockraum · HI Herzindex · ScvO2 zentralvenöse O2-Sättigung · Rekap Rekapillarisierungszeit · CK Kreatinkinase · FFP Fresh Frozen Plasma · RASS Richmond Agitation-Sedation Scale · BPS Behavioral Pain Scale · CAM-ICU Confusion Assessment Method for the ICU · ZVD zentraler Venendruck · VCI Vena cava inferior · SOP Standardvorgehen

## Neu in 3.24.0

- **Checkliste 48 h → To-Dos** (Verbrennung ≥ 20 % VKOF, erste 48 h nach Unfall): Die offenen Punkte erscheinen zeitlich passend als To-Do, gesammelt unter „Checkliste 48 h“ — bei Ankunft (Rule of 10, Atemweg, Escharotomie, Aufnahmelabor, DK/Magensonde, ggf. ZVK + PiCCO, Strom-Monitoring, Heparin p.i. bei Ruß), ab h 1–6 (Analgosedierung, Bronchoskopie nur bei Intubierten, enteral, VKOF nachmessen, FFP), ab h 8–12 (Natrium/Albumin-Ziel, Ivy-Index, Laborkontrolle, Enoxaparin, OP-Plan) und ab h 24 (Rate senken, Ernährung, Verbandswechsel, Zugänge durch Brandhaut). Was schon erledigt oder nicht zutreffend ist (Rate läuft, Ernährung läuft, Antikoagulation angesetzt, nicht intubiert …), erscheint nicht. Abhaken im To-Do hakt in der Checkliste ab und umgekehrt. Fehlt die Unfallzeit, kommen nur die Ankunfts-Punkte plus „Unfallzeit eintragen“.
- **Inhalations-Intoxikation** (vorher „Rauchgas“): CO und Cyanid getrennt — Exposition (beide), CO erkennen/handeln, Cyanid erkennen/handeln, dazu Inhalationstrauma.
  - **CO-Verdacht** (COHb ≥ 10 % bzw. angekreuzt erhöht, SpO2 normal trotz Klinik, Exposition + Symptome ohne COHb-Wert) → To-Dos: 100 % O2 für 6 h (SOP), COHb bestimmen bzw. nach 6 h kontrollieren (Eingabe direkt im To-Do), EKG + Troponin, bei Bewusstseinsstörung HBO erwägen.
  - **Cyanid-Verdacht** (Exposition + Bewusstseinsstörung, Kreislaufinstabilität oder Laktat > 10 mmol/l) → To-Dos: vorher Blut, Hydroxocobalamin 5 g i.v. über 15 min (keine Nitrite/4-DMAP); danach Laktat/Kreislauf nach 1–2 h (2. Dosis 5 g, max. 10 g) und Labor/Dialyse wegen Rotfärbung informieren.
  - **ScvO2 ist kein alleiniges Kriterium** mehr für den Cyanid-Verdacht, nur unterstützend.
- **Strom: CK seriell** — CK-Peak erst nach 5–12 h; eigenes wiederkehrendes To-Do „CK/Myoglobin alle 6 h bis fallend“ mit Werteingabe, bisherigem Maximum und Hinweis SOP Crush ab CK-Peak > 4.000 U/l. Gilt für alle Stromunfälle in den ersten 48 h, unabhängig von der VKOF. In der Checkliste unter h 8–24.
- Checkliste: Aufnahmelabor mit Ca2+ und Phosphat (Ca2+ auch als BGA-Feld), FFP ab h 6 und Albumin in h 0–8 nur erwägen (auch in Erinnerung und Volumenhinweis), Bronchoskopie nur bei Intubierten. Druck weiterhin eine Seite.
- Abkürzungen: VKOF verbrannte Körperoberfläche · CO Kohlenmonoxid · COHb Carboxyhämoglobin · ScvO2 zentralvenöse O2-Sättigung · HBO hyperbare Oxygenierung · 4-DMAP 4-Dimethylaminophenol · CK Kreatinkinase · Ca2+ ionisiertes Kalzium · FFP Fresh Frozen Plasma · IHT Inhalationstrauma · AIS Abbreviated Injury Score · SOP Standardvorgehen · U/l Units pro Liter

## Neu in 3.23.1

- **Wechsel ITS → IMC ohne Informationsverlust**: Die IMC-Ansicht zeigt jetzt alles, was in der ITS-Ansicht erfasst wurde.
  - Neue Karte **Infektio** mit Fokus, Erreger (Material, Resistenz) und laufenden Antiinfektiva, „beenden“ und der vollständigen Infektionskarte zum Aufklappen.
  - Neuer Bereich **„Alle Intensiv-Daten“** unten: alle Organe (Status, letzter Eintrag) und Therapien (Diurese, Bilanz, Transfusion, Verbrennung, Ernährung, Medikation, Antikoagulation) wie in der ITS-Ansicht, antippen zum Ansehen und Bearbeiten; dazu alle Laborwerte, Zugänge & Devices, geplante Eingriffe, Organisation & Aufklärung, Notiz und Verlauf bearbeiten. Im Kopf steht, welche Daten vorhanden sind.
  - Kopfzeile mit VKOF und Vorerkrankungen; IMC-Karte in Meine Schicht mit Erregern und laufenden Antiinfektiva.
- **IMC-Druck**: Beatmungs- und Infektioverlauf (Fokus, Erreger mit Material und Resistenz, Antiinfektiva mit Zeiträumen, aktuellstes fett) statt nur laufender Antiinfektiva; dazu — nur wenn vorhanden — Organe (letzter Eintrag + Neues aus der Schicht, Baustelle umrandet), Diurese, Bilanz, Transfusion, Ernährung, PiCCO, CiCa, weitere Laborwerte der letzten 48 h (Labor+), offene Orga-Punkte, Vertretung/Aufklärung und Notiz. VE und VKOF im Kopf. Legende ergänzt.
- Gilt genauso für die einfache Maske der Alltag-Version.

## Neu in 3.23.0

- **Verbrennungs-Specials erst ab 20 % VKOF**: Schockphase und Volumen nach SOP (Rule of 10, Reevaluation, Ringer-Azetat-Hinweise), Checkliste 48 h, Metabolisches Bündel, Diureseziel 0,3 ml/kg/h, burn-spezifische Erinnerungen, Fokus- und Rundgang-Punkte, SOP-Vorschläge, Ernährung mit 1,5 g/kg Protein und Fibrinogen in der Bestandsaufnahme greifen nur noch ab 20 % VKOF. Darunter wird der Patient wie ein normaler Intensiv- bzw. IMC-Patient geführt; die Karte „Verbrennung“ bleibt für die Daten (VKOF, Unfallzeit, IHT, Strom) und sagt, warum keine Specials laufen. Fehlt die VKOF, gelten die Specials nur bei Vorab-Aufnahmen.
- **PiCCO muss aktiviert werden**: ohne Aktivierung keine Eingabe, keine Hinweise, kein Schicht-To-Do; Knopf „PiCCO aktivieren“ unter Kreislauf bzw. Devices & Orga. Patienten mit bereits erfassten Messungen gelten als aktiviert. Das Schicht-To-Do „PiCCO-Messung“ gilt jetzt für jeden aktivierten Patienten (bei Verbrennung ab 48 h).
- „nicht intubiert“ wird nicht mehr als Intubation gewertet (Verlauf, Beatmungsphasen im Arztbrief).
- Neu: **Alltag-Version** unter /BurnICU/tablet/ (ersetzt den Tablet-Test, siehe tablet/README.md). Sie nutzt dieselben Daten wie diese App.

## Neu in 3.22.2

- **Katecholamine bei IMC-Patienten**: erste Zeile im Tagescheck — „keine“, Noradrenalin in µg/kg/min eintragen (ml/h wird nach Gewicht und Perfusor dazugerechnet), „= unverändert“, „beendet“ und „+ anderes“ (z. B. Adrenalin). Zeigt, ob in dieser Schicht schon abgefragt, und warnt bei kritischem NA-Anstieg.
- Katecholamine stehen in der IMC-Lage (ohne Hinweis „ITS-Ansicht?“), auf der IMC-Karte in Meine Schicht und im Druck als eigene Zeile (nicht mehr doppelt unter Medis).

## Neu in 3.22.1

- **IMC pro Patient statt für die ganze App**: Der Schalter oben rechts ist weg. Im Patientenkopf „→ IMC“ stellt nur diesen Patienten auf die IMC-Ansicht um, „→ ITS“ wieder zurück; bei Aufnahme und in den Stammdaten unter „Ansicht“ (ITS / IMC) wählbar.
- IMC-Patienten tragen ein **IMC-Kennzeichen** im Zimmerplan und in der Bettenleiste; die IMC-Ansicht hat jetzt ebenfalls die Bettenleiste, man springt direkt zwischen ITS- und IMC-Patienten.
- **Meine Schicht** gemischt: ITS-Patienten wie gewohnt, darunter „Patienten in IMC-Ansicht“ als IMC-Karten. **Druck** gemischt: IMC-Patienten im IMC-Zuschnitt (Tagescheck, OP/POD, Rücksprachen, Verlegung) mit eigener Legende und Abkürzungen.
- Erinnerungen, die nur fehlende Doku anmahnen (Diurese, PiCCO, Stuhlgang, Pflichtwerte), entfallen nur noch für IMC-Patienten.
- Demo: Zi 6 und 7 sind IMC-Patienten.

## Neu in 3.22.0

- **Arztbrief nach Organsystemen**: Verlauf je Organsystem (Neurologie/Analgosedierung, Atmung/Beatmung, Herz/Kreislauf, Niere, Gastrointestinaltrakt/Ernährung, Infektiologie, Haut/Wunden, Blut/Gerinnung, Weiteres) und eine knappe Epikrise mit Zustand bei Verlegung. Phasen werden automatisch übernommen, z. B. „Invasive Beatmung vom 10.09. bis 16.09., Extubation am 16.09., anschließend problemlos HFNC bis 18.09., seit 19.09. Raumluft“, Katecholamine mit Zeitraum und Höchstdosis, Analgosedierung, CiCa, Ernährungsaufbau, Antiinfektiva mit Tagen, Transfusionen, Labor-Peaks (CRP, PCT, Kreatinin, Hb-Tiefstwert), Lappenkontrollen, Rücksprachen. Bausteine landen im passenden Organabschnitt. In der Briefansicht links „Aufbau“: je Organ Vorschau, einzelne Punkte mit × ausblenden, eigene Ergänzung; „Fließtext (bisher)“ bleibt wählbar.
- **Verlaufsgedächtnis**: Was für die Übergabe gelöscht wird (Verlauf, Organsystem-Einträge, Medikamente, Eingriffe, Transfusionen, Verbandswechsel, Rücksprachen), bleibt für den Arztbrief erhalten — außer es wurde innerhalb von 30 min nach dem Eintragen gelöscht (Korrektur). Laborwerte älter als 48 h werden als Tageswerte (Minimum, Maximum, letzter Wert) archiviert. Höchstdosis je Perfusor wird mitgeschrieben.
- **Schneller Verlaufseintrag**: Zeile „Verlauf“ im Patientenkopf (in jedem Reiter und im IMC-Modus), am PC Taste V. Organsystem wird automatisch zugeordnet oder gewählt, Zeitpunkt optional.
- **Reiter „Verlauf“**: Erkrankungsweg plus „Verlauf je Organsystem“ — genau das, was im Brief steht, mit Eingabezeile je Organ. Der Reiter „Labor & Verlauf“ heißt jetzt „Labor“.
- **Rücksprachen mit anderen Abteilungen**: Karte in Übersicht, Devices & Orga und IMC — Abteilung antippen, Fragestellung, „angefragt“ (mit Wartezeit), Ergebnis eintragen (optional als To-Do). Offene Rücksprachen im Druck, im Zimmerplan (Symbol mit Anzahl) und im To-Do-Reiter gesammelt nach Abteilung; Ergebnisse im Arztbrief im passenden Organabschnitt.
- **IMC-Modus statt „schlank“** (Knopf oben rechts): für Post-OP-, Lappen- und andere Patienten ohne größere Intensivtherapie. Patientenansicht mit Lappenkontrolle, Tagescheck (Vitalparameter, Schmerz, Mobilisation, Atmung, Kost, Ausscheidung, Drainagen, Wunde — ein Tipp dokumentiert mit Uhrzeit), Lage mit POD, Labor-Schnelleingabe, Rücksprachen, Verlegung (Ziel, Datum, verlegungsfähig, Bett angefragt/zugesagt, Brief, telefonische Übergabe). Meine Schicht und Druck im IMC-Zuschnitt.
- **Labor ohne Dopplungen**: Favoriten bleiben als Eingabe-Reiter, angezeigt werden die Werte nur noch in ihrer Organgruppe.
- **Fresubin Hepa** in der Ernährung (1,3 kcal/ml, 4 g Protein/100 ml, 44 % verzweigtkettige Aminosäuren; Fresenius Kabi). Bei Leberinsuffizienz in Diagnose oder Vorerkrankungen erscheint ein Vorschlag.
- Demo: Zi 3 mit Verlauf über 24 Tage (Beatmung, Katecholamine, Sedierung, Ernährung, gelöschte Einträge, Rücksprachen), Zi 6 und 7 als IMC-Beispiele.

## Neu in 3.21.0

- **Eigene Symbole statt Emojis** für alle Themenbereiche (Organe, Therapie-Bereiche, Reiter, Abschnitte, Lagebild-Kacheln, Druckzeilen wie Verlauf, Diurese, Medis, Antikoag., Devices, Eingriffe, To-Do, Erinnern). Die Symbole sind Strichzeichnungen in Textfarbe und drucken unter Windows, macOS und iPad gleich — Windows kannte viele Emojis im Druck nicht.
- **Schlagworte fett** — im Druck und in der App: Medikamentennamen (Perfusoren, Dauermedikation, Antiinfektiva, Katecholamine; in Medikamentenzeilen immer der Name am Anfang) und Schlüsselereignisse (z. B. Intubation, Extubation, Bronchoskopie, Reanimation, OP-Begriffe, CT, Transfusion, EK, Sepsis, Fieber, Blutung, BK, MRSA/MRGN). Dafür ist der übrige Fließtext im Druck nicht mehr fett (Verlauf: schwarz = Aufnahme und letzte 48 h, grau = älter).
- **OPs im Verlauf blau umrandet** (Druck und App), z. B. Escharotomie, Nekrektomie, Spalthaut, Lappenplastik, Tracheotomie — Aufklärungen und Planungen nicht.
- **Markieren im Druck**: in der Druckansicht einen Eintrag antippen → gelb transparent markiert, nochmal antippen hebt es auf; die Bezeichnung links markiert die ganze Zeile. Markierungen werden mitgedruckt, aber nicht gespeichert: Beim Wechsel der Druckart oder beim Verlassen der Druckansicht sind sie weg; „Markierungen entfernen“ löscht alle.

## Neu in 3.20.0

- **CiCa und PiCCO unter Devices**: Im Reiter „Devices & Orga“ stehen oben PiCCO und CiCa mit Status — antippen öffnet die jeweilige Karte (wie bisher PiCCO). CiCa lässt sich dort auch starten; Link zur CiCa-App direkt in der CiCa-Karte.
- **Ernährung neu**: mehrere Nahrungen gleichzeitig (Sondenkost, parenteral, Glukose, Eiweiß-Zusatz; Propofol wird automatisch als Fett und kcal mitgerechnet). Tabelle Ziel / Zufuhr / Differenz pro Tag für kcal, Protein und Fett, darunter konkrete Vorschläge mit „einsetzen“. Olimel korrigiert auf 1,07 kcal/ml (Fachinformation).
- **Druck „Schicht & Übergabe“** ersetzt Schichtliste und Übergabe: letzter Stand plus alles Neue aus der Schicht (Datum umrandet = neu, grau = älterer Kontext), Übergabe-Kasten, erledigte To-Dos der Schicht, alle Erinnerungen.
- **Druck „Infektio / Mini-Visite“** je Patient: Fokus, Klinik und Laborverlauf (CRP, PCT mit Peak, Leukos, Thrombos, Krea, Vanco-Spiegel); Erregertabelle mit Material, Antibiogramm, Kolonisation/relevant und Wirksamkeit der laufenden Therapie; Antiinfektiva mit 14-Tage-Balken, Haus-Status und Ziel; regelbasierte Vorschläge (kritisch / prüfen / Hinweis) jeweils mit Begründung und Quelle — u. a. Re-Evaluation, Deeskalation, Absetzen ohne Fokus, Zieldauer nach Fokus, PCT-Stopp, prolongierte Infusion, ARC/TDM bei Verbrennung, Nierenersatz, Toxizität, Kolonisation vs. Infektion, erregerspezifische Hinweise (MRSA/MSSA, ESBL, AmpC, Pseudomonas, Stenotrophomonas, VRE, Candida); Alternativen mit Begründung aus den Infektio-Daten der Rotationsklinik (schmaler, oral, Hausleitlinie, Penicillinallergie); Hausleitlinie und Dauer; Zeilen für die Visitenentscheidung. Auswahl: mit Infektion/Antiinfektiva, meine Patienten oder alle, wahlweise eine Seite pro Patient. Quellen (S3-LL Sepsis 2025, S3-LL Nosokomiale Pneumonie 2024, ABS-LL, ESCMID/IDSA, BALANCE, BLING III, MERINO u. a.) und Abkürzungen stehen am Ende.

## Neu in 3.19.1

- **Noradrenalin kritisch**: Steigt NA um ≥ 50 % und liegt danach über 0,25 µg/kg/min, erscheint das rot im Fokus (zählt im Fokus-Zähler oben, wird nie als Dopplung ausgeblendet), die Kachel Katecholamine im Lagebild steht auf „Handeln“. Kleinere Anstiege bleiben gelb.

## Neu in 3.19.0

- **Organe & Therapie in einem Reiter**: links oben die Organe (Neuro, Pulmo, Kreislauf, Niere, Abdomen, Wunde), darunter nach einem deutlichen Trennstrich „Therapie“ (Diurese, Volumen & Bilanz, Transfusion, Verbrennung, Ernährung, Medikation, Antikoagulation, ggf. Metabolisches Bündel) — jede Zeile mit Kurzstand, rechts öffnet sich der gewählte Bereich. Infekt ist hier raus (eigener Reiter Infektion).
- **To-Do als eigener Reiter** (mit Zähler, rot bei hoher Priorität): oben die offenen To-Dos zum Abhaken mit Bündeln und Schnelleingabe, darunter „Alle To-Dos bearbeiten“ (Priorität, erledigte, ⚑). In der Übersicht steht nur noch ein Verweis mit Anzahl und den hoch priorisierten Punkten; „Devices & Orga“ enthält keine To-Dos mehr.
- **„Scores erhoben“ heißt jetzt „Visite-Doku“** (Patientenkopf, Zimmerplan-Symbol ✎, Schicht-Dialog).
- Volumen & Bilanz: Symbol ± (das Waagen-Emoji fehlte auf manchen Geräten).

## Neu in 3.18.0

- **Rundgang** (Knopf „☑ Rundgang“ im Patientenkopf, optional): einmal über den Patienten in vier Schritten — 1 Informationen sammeln (Bestandsaufnahme nur für diesen Patienten, Pflichtwerte, Organe) · 2 Bewerten (Fokus, Labor-Trends, Kreislauf/Diurese/Bilanz, Beatmung, Analgosedierung, Infektion, Ernährung, Antikoagulation, Wunde/OP, Transfusion, Devices) · 3 Abarbeiten (To-Dos) · 4 Offene Probleme & Optimierung (Baustellen, was kann weg, Angehörige/Aufklärung, Übergabe). Jede Zeile zeigt den aktuellen Stand; „›“ springt direkt in den Bereich (Abschnitt wird aufgeklappt und markiert), der grüne Knopf „‹ Rundgang“ unten rechts bringt zurück. Haken gelten für die Schicht; was die App selbst erkennt (Pflichtwerte vollständig, alle Organe abgehakt, keine To-Dos offen, Bestandsaufnahme gemacht, Übergabe geschrieben), hakt sie automatisch ab.
- **Devices leichter zu finden**: Kachel „Zugänge & Devices“ im Lagebild (Typ und Liegetag, gelb bei Prüfbedarf) springt direkt hin; der Reiter heißt jetzt „Devices & Orga“ und beginnt mit den Devices.
- **PiCCO**: „Messungen beenden“ (kein Schicht-To-Do mehr, keine alten Werte mehr im Kreislauf/Ausdruck) und „Katheter entfernt“ (trägt das PiCCO-Device heute als entfernt ein); „Messungen wieder aufnehmen“ macht es rückgängig.
- **Volumen & Bilanz** mit eigenem Symbol und direkt unter Diurese.
- **Checkliste 48 h** bei Verbrennung sichtbar bis 72 h Aufenthalt (Aufnahmezeit wird bei Neuaufnahmen gemerkt), danach weg.
- Lagebild-Kacheln springen direkt in den passenden Abschnitt (Diurese, Bilanz, Transfusion, Medikation, CiCa).

## Neu in 3.17.1

- **Bestandsaufnahme fokussiert** auf Labor, laufende Medikamente und Verlauf:
  - BGA und Labor wie bisher (letzter Wert unter jedem Feld, P/F wird berechnet, Abnahmezeit fürs Labor).
  - Katecholamine, Sedierung und Analgesie: jeder laufende Perfusor als Zeile mit „neue Dosis“ und „beendet“; „= alle unverändert“ bestätigt die Katecholamine für die Pflichtwerte; neu angesetzte Medikamente als Freitext.
  - Antiinfektiva: laufende mit Tag, einzeln „beendet“, „= fortgeführt“ bzw. „keine Antiinfektiva“, neu angesetzt als Freitext.
  - Verlauf: die letzten drei Einträge zur Orientierung, Änderungen seit der letzten Schicht — jede Zeile wird ein eigener Verlaufseintrag.
  - Beatmung, Diurese/Bilanz, RASS/Schmerz/CAM, Tmax und Ernährung sind aus der Maske raus (bleiben in den Bereichen und im Schicht-To-Do).

## Neu in 3.17.0

- **Bestandsaufnahme zum Schichtbeginn** (optional): Im Schicht-Dialog „Starten + Bestandsaufnahme“, jederzeit auch über „☰ Bestandsaufnahme“ in Meine Schicht. Patient für Patient (eigene Patienten) nur Ist-Werte, die man ohne Patientenkontakt bekommt — keine Pläne, leere Felder bleiben leer:
  - BGA (pO2, FiO2 → P/F wird berechnet, pH, BE, Laktat, K+, Na+, Glukose) und Labor (Hb, Leukozyten, Thrombozyten, CRP, PCT, Krea, Albumin; Anti-Xa bei Antikoagulation, iCa bei CiCa, Fibrinogen bei Verbrennung) mit Abnahmezeit; unter jedem Feld der letzte Wert.
  - Noradrenalin bzw. „= unverändert“, Beatmung „= unverändert“ oder neu, Diurese seit letztem Eintrag, Bilanz 24 h, RASS, BPS/NAS, CAM-ICU, Tmax, Ernährung und Antiinfektiva „unverändert/fortgeführt“, Ereignisse seit der letzten Schicht (→ Verlauf).
  - Enter springt ins nächste Feld, „Speichern & weiter ›“ zum nächsten Patienten. Die Pflichtwerte der Schicht sind damit meist schon erfüllt.
- **Erledigte To-Dos** werden nicht mehr beim Schichtstart gelöscht: Sie bleiben sichtbar und verschwinden automatisch 10 h nach dem Ende der Schicht, in der sie erledigt wurden.
- **Schicht-Dialog**: „Neue Schicht starten“ (beendet die laufende), „Startzeit korrigieren“ (ändert nur die Uhrzeit, setzt nichts zurück), „Schicht beenden“. Übergabe-Kernpunkte bleiben standardmäßig stehen, wenn die letzte Schicht vor weniger als 10 h endete.
- **RASS, Schmerz, CAM-ICU bei allen Patienten** einmal pro Schicht, auch im schlanken Modus. Schmerzskala automatisch: **BPS** bei invasiver Beatmung (Tubus/Trachealkanüle bzw. BIPAP, CPAP/ASB, VCV), sonst **NAS** (numerische Analogskala, ersetzt NRS).

## Neu in 3.16.0

Bedienbarkeit nach einem Testlauf über zwei Schichten (alle Demo-Patienten, Neuaufnahme Verbrennung und Lappenplastik).

- **Aufnahme**: Nach „Speichern“ öffnet sich der Patient direkt. Bei Verbrennungsdiagnose gibt es gleich im Dialog Unfallzeit, VKOF, davon 2b/3 und Inhalationstrauma — VKOF und Inhalationstrauma werden aus der Diagnose übernommen. Bei Lappenplastik: „Ende der Lappen-OP“ bzw. „OP gerade beendet“, die 2-h-Kontrollen laufen ab Speichern.
- **Checkliste 48 h** nur noch bei Verbrennung (nicht mehr bei jeder Neuaufnahme) und nur noch als Abschnitt in der Übersicht — der doppelte Knopf im Kopf ist weg, die Kopfzeile passt in eine Zeile.
- **To-Do**: „Jetzt dran“ und der To-Do-Abschnitt sind eine Karte (abhaken, neue Aufgabe direkt eintippen, „Liste bearbeiten ›“ für Priorität/Erledigte im Reiter „To-Do & Orga“). Gleichartige automatische Aufgaben werden gebündelt: Devices-7-Tage-Check und Metabolisches Bündel pro Patient (mit „alle belassen — Indikation besteht“ bzw. „alle umgesetzt“ in einem Tipp), auf der To-Do-Seite zusätzlich RASS/BPS/CAM über alle Patienten. Die To-Do-Seite hat damit 19 statt 31 Zeilen.
- **Fokus**: Das Zählerchen oben zeigt nur noch rote Punkte (vorher alle 20). Automatische Punkte, die ein manuelles Hauptproblem nur wiederholen (z. B. „NA 0,1 → 0,25 ↑“ unter Kreislauf-Baustelle), entfallen.
- **Sprungziele**: Ein Tipp auf einen Fokus-Punkt oder ein To-Do öffnet den Patienten im passenden Reiter (Albumin → Therapie, Verbandswechsel → Organe/Wunde, Device → To-Do & Orga, Laborwert → Labor & Verlauf).
- **Infektion**: Die Antiinfektiva-Auswahl ist eingeklappt („+ Antiinfektivum“); Hinweistext verständlicher.
- **Schlanker Modus neu — Übergabe-Werkzeug, dokumentiert wird im Klinik-System**:
  - Patient: Übergabe-Kernpunkte (mit „!“ = wichtig), To-Dos, Lage automatisch aus den vorhandenen Daten (Fokus, Katecholamine, Beatmung, Diurese/CiCa, Sedierung, Antiinfektiva, Transfusion, Labor), Verlauf mit einer Zeile zum Ergänzen. Lappenkontrolle bleibt abhakbar.
  - Weg: „Noch zu prüfen“ mit sieben Organfeldern und die Pflichtwerte-Leiste. Werte (Labor, Noradrenalin, Diurese, RASS) nur noch optional unter „Werte nachtragen“.
  - Keine Erinnerungen, die nur fehlende Dokumentation in der App anmahnen (Diurese eintragen, RASS/BPS/CAM, PiCCO, Stuhlgang). Klinische Intervalle (IAP, Anti-Xa, Natrium, Lappen, Devices, Verbandswechsel, SBT) bleiben.
  - „Vollansicht“ öffnet denselben Patienten mit allen Reitern.
  - Meine Schicht (schlank): pro Patient Lage, Übergabe und To-Dos. Ausdruck (schlank): Übergabe-Kernpunkte und Fokus oben, Lappen, Transfusion, CiCa statt Diurese.

## Neu in 3.15.0

- **Devices**: Beim Abhaken der 7-Tage-Evaluation gibt es „gewechselt“ mit Feld für den neuen Zugang (Lage, ggf. durch verbrannte Haut) — das alte Device wird heute als entfernt eingetragen, das neue liegt ab heute (Liegetag 1). „entfernt (ohne Neuanlage)“ trägt nur das Ende ein. „Wechsel geplant“ legt ein To-Do „… wechseln“ an; beim Abhaken kommt dieselbe Abfrage (gewechselt mit neuem Zugang / entfernt ohne Neuanlage / noch nicht gewechselt). Auch selbst getippte To-Dos wie „DK wechseln“ fragen so nach.
- **Metabolisches Bündel**: Die Karte verschwindet 48 h nach dem Unfall. Offene Punkte laufen dann als einzelne To-Dos („Metabolisches Bündel: …“); beim Abhaken „umgesetzt“ oder „nicht indiziert“.
- **Infektion**: Läuft schon ein Antiinfektivum, sind die Vorschläge zum Krankheitsbild (Hausleitlinie, Leitlinienlage, Erreger) minimiert — „Vorschläge anzeigen“ klappt sie wieder auf. Die Sonderregel zur Therapiedauer bleibt sichtbar.

## Neu in 3.14.0

- **Transfusion als eigene Karte** (Reiter Therapie, direkt unter Diurese):
  - Kacheln: Hb (Ziel 7–9 g/dl, rot < 7), Thrombozyten (rot < 50, gelb < 100), Fibrinogen (rot < 150, gelb < 200 mg/dl), Blutprodukte der letzten 24 h und seit Aufnahme.
  - Schnelleintrag: EK · FFP · TK · Fibrinogen (g) · PPSB (IE), Menge per Tipp, Uhrzeit optional, Indikation (Hb < 7, Blutung, OP/Nekrektomie, Gerinnung, Thrombopenie). Einträge mit × löschbar.
  - Nach einer EK-Gabe: „Hb-Kontrolle ausstehend“ mit direkter Eingabe, bis ein neues Hb da ist.
  - Bereitstellung: EK bereitgestellt (−/+, „n nach SOP“ für die nächste geplante Nekrektomie; transfundierte EK werden abgezogen), Kreuzblut „jetzt abgenommen“ → gültig 72 h, Blutgruppe, Aufklärung Transfusion.
  - Hinweise nach SOP Transfusionsregime: EK-Bedarf für die geplante OP, Kreuzblut fehlt/abgelaufen, EK : FFP bei Blutung/OP 1 : 1 bis 1 : 2, Massentransfusion 6 EK : 1 TK, fehlende Aufklärung; Gerinnungsvoraussetzungen aus dem Labor.
- **Lagebild**: Kachel „Transfusion 24 h“, sobald transfundiert wurde oder Hb < 7.
- **Ausdruck**: Zeile „Transfusion“ (Gaben der Schicht mit Uhrzeit, 48 h, gesamt, bereitgestellt, Kreuzblut, Blutgruppe, offene Hb-Kontrolle).
- Kreislauf: Chips EK/TK/FFP/Fibrinogen entfernt (jetzt in der Karte Transfusion).

## Neu in 3.13.1

- **CiCa ohne Postfilter-iCa**: Eingabe, Citrat-Anpassung und das Kontroll-To-Do „iCa postfilter und systemisch“ entfernt — macht die Pflege nach Protokoll. Im Kästchen bleiben Einstellungen, Entzug, systemisches iCa (mit Calcium-Hinweis), Ca-Ratio und der Säure-Basen-Vorschlag.

## Neu in 3.13.0

- **Diurese unter Ziel ist nur in der akuten Verbrennung (erste 48 h) rot.** Sonst gelb („prüfen“), ohne roten Alarm — in App, Zimmerplan, Lagebild und Ausdruck.
- **Dialysepflichtig**: Beim Anklicken von „Dialysepflichtig“ (Vorerkrankungen bzw. im Bereich Diurese) wird gefragt: Restausscheidung vorhanden / keine. Bei „keine“ ist die Diurese ausgegraut — keine Pflichtangabe, keine Diurese-Erinnerungen, im Ausdruck „Diurese entfällt“.
- **Laufende CiCa**: Diurese ebenfalls ausgegraut; im Pflichtwert und im Lagebild steht stattdessen der **CiCa-Entzug** (mit Trendpfeil).
- **CiCa deutlicher**: blauer Hinweis „CiCa läuft · Entzug …“ im Kopf, „CiCa“ in der Bettenleiste und im Zimmerplan, kräftig umrandetes Kästchen mit pulsierendem „läuft“.
- **CiCa-Werte nur noch unter CiCa**: Einstellungen und iCa (postfilter/systemisch) stehen im Kästchen CiCa; unter Niere nur „CiCa läuft · Entzug …“. Die Einstellungszeilen erscheinen nicht mehr im Verlauf der Niere.
- **Trendpfeile** bei jeder Änderung der Einstellung (z. B. Entzug 50 ↑ (0) ml/h, Blut 120 ↑ (100)).
- **Säure-Basen-Vorschlag**: bei metabolischer Azidose (BE < −3, pH < 7,35) Blutfluss +10 ml/min oder Dialysat −500 ml/h zum Übernehmen; bei Alkalose (BE > +3, pH > 7,45) umgekehrt. Kein Citrat-Plus bei Gesamt-Ca/iCa > 2,5 (Citratakkumulation).
- **CiCa-Filter** entfernt (macht die Pflege) — kein Filter-To-Do, keine Filterzeit mehr.
- Ausdruck: Zeile „CiCa“ (Entzug, Einstellungen mit Pfeilen, iCa) statt Diurese.

## Neu in 3.12.0

- **Lappenkontrolle als eigenes Kästchen** (Übersicht und Organe → Wunde), sobald eine Lappen-OP als erfolgt eingetragen ist oder im Verlauf steht — 5 Tage lang alle 2 h:
  - großer Knopf „✓ Kontrolle jetzt — unauffällig“, dazu Befund-Chips (vital, Rekap, Doppler, warm bzw. livide, blass, Doppler –, kalt) und Freitext.
  - Jede Kontrolle wird mit Uhrzeit dokumentiert (Kette ✓ 08:05 · ✓ 10:02 …, verpasste Termine als ✗).
  - Kontrolle mehr als 15 min überfällig → **rotes To-Do** (Priorität hoch); verschwindet, sobald abgehakt ist.
  - Auffälliger Befund → Wunde als Baustelle und To-Do „Plastische Chirurgie sofort informieren“.
  - Diagnose mit Lappenplastik, aber keine OP-Zeit → das Kästchen fragt nach dem OP-Ende (oder „keine Kontrollen nötig“).
  - Ausdruck: Zeile „Lappen“ mit den Kontrollen der Schicht und den nächsten Terminen; die Routinekontrollen stehen nicht mehr einzeln unter Wunde.
- **Niere**: Chip „Diurese ml/h“ entfernt — Diurese nur noch im Bereich Diurese.
- **O2-Einträge** lesbar: „O2 2 l/min“ bzw. „Raumluft“.
- **Neue Demo-Patienten**: Zi 1 schwer verbrannt (58 % VKOF, Inhalationstrauma, Schockphase, PiCCO, IAP steigend) · Zi 2 mittel (32 %, Tag 9, Sepsis, zwei Erreger) · Zi 3 Langlieger (45 %, Tag 24, tracheotomiert, Weaning, VAP 3-MRGN, AKI mit CiCa) · Zi 5 unter 20 % (16 % Gesicht/Hals/Arme, nicht intubiert) · Zi 6 Lappenplastik (Tag 1 nach OP, eine Kontrolle verpasst, eine überfällig) · Zi 7 Minorfall (7 % Verbrühung, eher IMC).

## Neu in 3.11.2

- **K⁺** wird im Druck schon außerhalb der Normgrenzen (3,5–5,1 mmol/l) hervorgehoben.
- **Albumin in g/dl** wie im Labor der Rotationsklinik (Eingabe, Anzeige, Trend). Hervorhebung unter 2,2 g/dl (Ziel laut SOP 2,2–2,7). Früher in g/l eingegebene Werte werden für die Bewertung automatisch umgerechnet.

## Neu in 3.11.1

- **Labor im Druck nach ITS-Relevanz** statt nach Referenzbereich, drei Stufen:
  - **fett** — ITS-Grenze überschritten, relevanter Trend (⚠) oder außerhalb der Norm und schlechter werdend (Pfeil in die ungünstige Richtung, bei Elektrolyten/Glukose/pH: weiter weg von der Mitte).
  - normal — außerhalb der Norm, aber stabil oder besser.
  - grau — im Normbereich.
- ITS-Grenzen: Laktat ≥ 2 · Hb < 8 · p/F < 200 · CRP ≥ 100 · PCT ≥ 2 · Leukos < 4 / > 12 · Thrombozyten < 100 · Quick < 50 · pTT > 50 · Fibrinogen < 150 · Krea > 1,5 · Harnstoff > 100 · K⁺ < 3,5 / > 5,1 (Normgrenzen) · Na⁺ < 130 / > 150 · Ca < 1,9 / > 2,8 · iCa < 1,0 / > 1,4 · Phosphat < 0,6 / > 2 · Mg < 0,6 / > 1,5 · CK > 5000 · Myoglobin > 1000 · Bilirubin > 3 · GOT/GPT > 150 · GGT > 300 · AP > 300 · Lipase > 180 · Albumin < 2,2 g/dl · Glukose < 70 / > 180 · Troponin > 50 · BNP > 400 · Triglyceride > 400 · pH < 7,30 / > 7,50 · pO2 < 60 · pCO2 < 30 / > 55 · BE < −5 / > 5 · ScvO2 < 65 · COHb > 10 · MetHb > 3 · Präalbumin < 10 (Einheiten wie in der App).

## Neu in 3.11.0

- **Tablet-Layout ist jetzt Standard**: Bettenleiste links, Reiter Übersicht · Organe · Therapie · Infektion · Labor & Verlauf · Organisation · Wissen & SOPs. Auf dem Handy ohne Bettenleiste, Reiter oben. Auswahl-Chips brechen um statt seitlich zu scrollen.
- **Druck Schichtliste/Übergabe**:
  - Bereichsüberschriften (Verlauf, Diurese, Devices, Neuro, Pulmo …) fetter und etwas größer.
  - Kopf ohne Dopplungen: Diagnose in einer Zeile, dahinter nur noch, was nicht schon in der Diagnose steht (z. B. „davon tief 18 % · h 19 nach Unfall · IHT AIS 2 …“). Burn-Tag nur, wenn er vom ITS-Tag abweicht. Vorerkrankungen, die schon in der Diagnose stehen, entfallen. Im Verlauf steht der Unfall nur noch als „Unfall“.
  - **Erinnern** nur noch am Ende (vor der Vertretung), jeder Punkt in eigener Zeile mit Trennlinie, zweispaltig, Kernaussage fett. Metabolisches Bündel als kurze Stichworte.
  - Kürzere Texte: Datumsangaben ohne laufendes Jahr, Infektzeile ohne doppelten Fokus, Device-Evaluation kürzer.
  - **Labor**: Trendpfeil immer (auch „→“ bei stabil), Hervorhebung nach ITS-Relevanz (siehe 3.11.1). Legende ergänzt.
- **Blanko**: Labor der letzten 24 h mit Trendpfeil (fett hervorgehobene zuerst, normale grau am Ende), laufende Antiinfektiva mit Therapietag in der Zeile „Infekt / AB“, dazu ITS-Tag und Vorerkrankungen im Kopf. Kompaktere Zeilen, damit die Übergabe-Zeile auch bei 4 Patienten je Seite Platz hat.

## Neu in 3.10.0

- **Ernährungsrechner** im Bereich Ernährung (aufklappbar) und in der SOP „Ernährung und Abführen“: Bedarf nach SOP (24 kcal/kg Idealgewicht, einstellbar), Aufbau Tag 1 / Tag 2 / ab Tag 3, Sondenkost wählbar (HPenergy, Original, Renal, HPfibre). Laufende Zufuhr wird gegengerechnet — enteral, Olimel 5,7 %, Propofol (≈ 1,1 kcal/ml, aus der Medikation vorbelegt) und Glukose 5 %/10 % — mit Deckung in % und der Rate für heute bzw. für 100 %. „übernehmen“ trägt die Rate in die Ernährung ein. Ab Tag 3 und Deckung < 80 %: Hinweis Cernevit + Addel Trace und die Olimel-Rate, die das Defizit deckt.
- **Probeweise: Verbrennung nur bei passender Diagnose.** Der Bereich „Verbrennung“ erscheint nur, wenn Verbrennungsdaten erfasst sind, die Diagnose auf eine Verbrennung hinweist (z. B. Verbrennung, Verbrühung, VKOF, Strom-/Hochspannungsunfall, Inhalationstrauma) oder der Patient als Zugang angekündigt ist. Das Metabolische Bündel hängt daran (Verbrennung > 20 % VKOF). Bei anderen Diagnosen (z. B. Pneumonie) bleiben beide ausgeblendet.

## Neu in 3.9.0

- **Klinikname**: überall „Rotationsklinik“ statt des Klinik-Namens; Kapitelangaben der Antibiotika-Leitlinie als „LL Kap.“. Bereits gespeicherte Angaben werden beim Öffnen umgestellt.
- **Raumtemperatur** und **Oxandrolon** entfernt (Metabolisches Bündel, Checkliste 48 h, Wissen).
- **Ernährung nach SOP der Rotationsklinik**: Produktwahl automatisch — Fresubin HPenergy 1,5 kcal/ml (Verbrennung, Trauma, Dialyse), Fresubin Renal 2 kcal/ml (Niereninsuffizienz ohne Dialyse, Hypernatriämie), sonst Fresubin Original 1 kcal/ml; Rate des Tages danach berechnet. Chips mit den Hausprodukten (inkl. HPfibre, Energy Drink, Pudding, Olimel 5,7 %, SmofKabiven).
- **Perfusoren gewichtsadaptiert**: Propofol, Midazolam, Esketamin, Lidocain in mg/kg/h; Sufentanil, Clonidin, Dexmedetomidin in µg/kg/h; Noradrenalin, Adrenalin, Dobutamin, Remifentanil in µg/kg/min — ml/h steht automatisch in Klammern. Eingaben in ml/h werden umgerechnet. Konzentrationen unter „Laufende Medikation → Perfusor-Standards“ einstellbar (gilt für das Gerät).
- **Eingriffe**: Nekrektomie mit OP-Vorbereitung wird nicht mehr zusammengequetscht.
- **Vertretung**: Ehegatte gewählt → Betreuer ausgeblendet und umgekehrt; der Ausdruck zeigt nur die gewählte Vertretung.
- **Verlauf** zeigt den Erkrankungsweg: Unfall/Aufnahme, Eingriffe, Schlüsselereignisse (Intubation, Extubation, Tracheotomie, CiCa, Sepsis …) und die Infektion als Diagnose — keine Perfusor- oder Medikamentenstarts mehr.
- **Übergabedruck**: Verlauf direkt unter der Kopfzeile, Vertretung ganz unten, kein Hinweis „… unter Hämodynamik/Infekt“ mehr bei den Medis. Erinnerungen stehen nur noch drauf, wenn sie im Fokus-Bereich mit ⚑ markiert sind (Schichtliste unverändert).
- **Intervalle**: kein To-Do mehr für Retentionswerte (gehört zum täglichen Labor). Anti-Xa im Intervall (täglich bis im Ziel, dann alle 3 Tage — oder fest wählbar im Bereich Antikoagulation, Abnahme 4 h nach Gabe). Nach einer Lappen-OP Lappenkontrolle alle 2 h für 5 Tage mit Schnellabfrage (auffälliger Befund → Organsystem „Baustelle“ und To-Do „Plastische Chirurgie informieren“).

## Neu in 3.8.0

- **Pflichtwerte pro Schicht** oben in der Patientenansicht: P/F, Katecholamine, Diurese, Laktat, Ernährung, AB. Grün = in dieser Schicht eingetragen, gelb = offen; antippen öffnet die Schnelleingabe (inkl. „unverändert“ bzw. „keine“). Offene Pflichtwerte werden nur in der Eingabe markiert (Leiste, Laborchips Laktat/P/F/pO2/FiO2, Ernährung) — es entsteht kein zusätzliches To-Do.
- **P/F automatisch**, sobald in der Schicht pO2 (BGA) und FiO2 (neu in der BGA-Gruppe oder aus der Beatmung) vorliegen.
- **Noradrenalin in µg/kg/min** (Standard der Rotationsklinik): Schnelleingabe und Chip „NA“ in µg/kg/min, ml/h wird nach Gewicht und Perfusor (Standard 5 mg/50 ml) dazugerechnet. Werte > 2 werden als ml/h erkannt und umgerechnet.
- **Organsysteme** werden nur noch von Hand abgehakt. Ein einzelner Eintrag (z. B. RASS aus einem To-Do) hakt nicht mehr das ganze System ab.
- **Succinylcholin** überall entfernt (Hinweise, Checkliste 48 h, Wissen, Schockraum-Übergabe).
- **Ernährung als eigener Bereich**: aktueller Stand, Hausstandard nach Katecholaminbedarf, SOP-Rate des Tages und „wie bisher“ jeweils mit einem Tipp übernehmen, eigene Chips. Die Einträge stehen weiter beim Abdomen im Ausdruck.
- **CiCa-Kästchen** (wie PiCCO), sobald „CiCA gestartet“ eingetragen ist: Einstellungen (Blut, Dialysat, Citrat, Calcium, Entzug) mit Startwerten nach Herstellerstandard, Dosis in ml/kg/h, iCa postfilter/systemisch mit Anpassungsvorschlag zum Übernehmen, Ca-Ratio, Säure-Basen-Hinweis, Filterlaufzeit. Kontrollen und Filterwechsel kommen als To-Do.
- **Infektion**: Empfehlungen je Erreger sind antippbar (übernimmt die Substanz), bei MRE-Kapiteln zusätzlich „Standard LL Kap.“ (LL = Antibiotika-Leitlinie der Rotationsklinik). Bei zwei oder mehr Erregern erscheint „Gemeinsam wirksam“ mit den Substanzen, die alle abdecken (★), und ob die laufende Therapie schon alle abdeckt.
- **Verlauf nach Kontext**: Aufnahme-Optionen verschwinden nach der Aufnahme, Intubation/Extubation/Re-Intubation passend zum Zustand, Tracheotomie nur einmal, Escharotomie nur bei Verbrennung. CiCA-Chips unter Niere ebenso.
- **Labor**: Favoriten erscheinen zusätzlich in ihrer eigentlichen Gruppe. Neu: FiO2 (BGA), iCa postfilter (Niere, für CiCa).
- **Basislaufrate**: beim frischen Verbrennungspatienten ohne Rate Vorschlag nach SOP (Rule of 10) zum Übernehmen.
- **Rekap** aus der Reevaluation wird jetzt unter Kreislauf dokumentiert (vorher nur 2 h intern für die Reevaluation gespeichert).
- **Abhak-Felder** neu gestaltet: Haken als Grafik, exakt mittig, grün gefüllt.

## Neu in 3.7.2

- Neue Druckvorlage **To-Do-Liste** (Drucken → „To-Do-Liste“): nur die To-Dos, nach Zimmer sortiert, je Patient ein Block mit Zimmer, Name, ITS-Tag, Burn-Tag und Diagnose.
- Automatisch erzeugte To-Dos (Intervall, SOP, Regel) sind immer mit **AUTO** gekennzeichnet, Erinnerungen aus den Patientendaten mit **ERINN**; gekoppelte Bereiche in [ ], Fälligkeit dahinter. Legende oben auf dem Blatt.
- Auswahl vor dem Druck: alle oder meine Patienten; Erinnerungen, Intervall-Termine der nächsten 12 h, in dieser Schicht erledigte (durchgestrichen) und zwei Leerzeilen pro Patient jeweils an/aus.

## Neu in 3.7.1

- Devices: nach 7 Tagen Liegedauer entsteht ein To-Do „Indikation und Wechsel evaluieren“ (nicht für PEG und Trachealkanüle). Beim Abhaken: belassen, Wechsel geplant (legt ein To-Do „wechseln“ an) oder entfernt (trägt das Ende ein). Nach „belassen“ folgt die nächste Evaluation 7 Tage später; die letzte Evaluation steht am Device.
- McMahon-Score nach der Originalpublikation: Hypokalzämie < 1,88 mmol/l (Gesamt-Calcium; ein Wert < 1,4 wird als ionisiert erkannt und nicht gewertet), Phosphat 1,29/1,74 mmol/l. Punkte einzeln aufgeschlüsselt in der Crush-Box.
- Natrium: Umstellgrenze auf Deltajonin überall einheitlich > 139 mmol/l.

## Neu in 3.7.0

- Infektionsteil auf dem Stand der Infektio-App v4.1: Antibiotika-Leitlinie 10.1 der Rotationsklinik (09/2026), Resistenzlage 2025. Die alte Hausleitlinie (Stand 2022) ist entfernt.
- Fokuswahl wie in Infektio: Schnellwahl nach Region (Verbrennung zuerst) oder Suche; „LL“ markiert Foki mit Kapitel in der Hausleitlinie. VCH-, GCH-, Herzchirurgie- und Gyn/GBH-Foki sind jetzt wirklich ausgeblendet.
- Fokuskarte: Regime der Leitlinie mit Entscheidungshilfe, Dauer, Penicillinallergie-Alternative und Hinweisen; Übernehmen mit einem Tipp (auch „oder …“ / „+ …“-Partner); geplante Dauer und Kapitel werden an der Therapie gespeichert. Leitlinienlage, Diagnostik, Fokussanierung und Fallstricke eingeklappt darunter; Dauer-Sonderregeln (z. B. SAB ab steriler Blutkultur) hervorgehoben.
- Erreger: alle 78 Erreger aus Infektio in 11 Gruppen mit Suche; „gut wirksam“ aus dem Hausformular, lokale Resistenzrate gegen die laufende Therapie, Erregerkapitel der Leitlinie (z. B. MRSA Kap. 19.1). Material „Wundbiopsie“ (Gewebebiopsie statt Oberflächenabstrich), Screening-Nachweise gelten als Kolonisation.
- Abdeckungsprüfung nach den Infektio-Wirksamkeiten, inkl. Phänotyp aus dem Resistenzfeld (z. B. E. coli + ESBL → Pip/Tazo klinisch untauglich), Antibiogramm-Einträgen und lokaler Resistenz > 20 %.
- Freigabestatus des Hauses an jeder Substanz (OA, Reserve G-BA) mit Anforderungsweg in den ersten Therapietagen; Auswahl nach frei / Oberarzt / Reserve.
- Vancomycin nach LL Kap. 22: Loading und Folgedosis nach Gewicht und Nierenfunktion, Zielspiegel, Bewertung des letzten Spiegels; Talspiegel als Intervall-To-Do (vor der 5. Gabe bzw. nach 48 h, danach wöchentlich, bei Instabilität 2–3 × pro Woche).
- Neue To-Dos: „Antibiose reevaluieren (48 h)“ und „geplante Dauer erreicht — absetzen?“ mit Abfrage (fortführen, deeskalieren, oralisieren, absetzen); „absetzen“ beendet die Therapie. Arztbrief übernimmt das geplante Therapieende.
- Behoben: altes automatisches Vancomycin-To-Do wurde nach kurzer Zeit wieder entfernt; Status-Vorschlag „keine Antiinfektiva“ trotz laufender Therapie.

## Neu in 3.6.0

- To-Dos sind mit ihrem Bereich gekoppelt (IAP, Labor, PiCCO, Neuro-Scores, Diurese, Stuhlgang, Verbandswechsel, SBT, Befunde). Kopplung wird auch bei frei geschriebenen To-Dos aus dem Text erkannt und als kleines Etikett angezeigt; offene gekoppelte To-Dos stehen zusätzlich im jeweiligen Bereich.
- Beim Abhaken eines gekoppelten To-Dos erscheint eine kurze, optionale Abfrage; der eingetragene Wert landet direkt im Bereich (z. B. IAP 12 → IAP-Messreihe). „nur abhaken“ und „doch nicht erledigt“ sind möglich.
- Intervall-To-Dos statt Erinnerungstext: IAP alle 4 h, Retentionswerte täglich (Antikoagulation), Anti-Xa zum berechneten Zeitpunkt, RASS/BPS/CAM-ICU und PiCCO 1 × pro Schicht, Urin-pH alle 6 h unter Alkalisierung, Natrium alle 4 h bei schwerer Dysnatriämie, Diurese nach > 2,5 h ohne Wert, Abführen, Verbandswechsel, SBT. Ein fälliges To-Do verschwindet von selbst, sobald der Wert im Bereich eingetragen ist.
- Ausdruck: Zeile „Intervalle“ mit den Terminen der nächsten 12 h zum Abhaken.
- Wissen & SOPs in der Patientenansicht eingeklappt.

## Neu in 3.5.0

- Haus-SOPs der V1 eingearbeitet (Volumentherapie, Transfusion, Tranexamsäure, Ernährung/Abführen, Natrium, TEN, Analgesie/Sedierung/Delir, Crush, Inhalationstrauma) und in abgespeckter Form mit Rechnern aufrufbar: Menü ⋯ → „SOPs der V1“ bzw. SOP-Zeile in der Patientenansicht.
- Volumen: Ringer-Azetat, Rule of 10 aufgerundet + IHT 100 ml/h, Diurese-Ziel > 0,3 ml/kg/h, stündliche Reevaluation (−10 % / +20 %), Albumin/FFP ab h 6, Na > 139 → Deltajonin, IAP alle 4 h, ZVK/PiCCO-Indikation.
- OP-Vorbereitung bei Nekrektomie: Blutverlust, EK-Bereitstellung, Tranexamsäure (inkl. Niereninsuffizienz), Gerinnungsvoraussetzungen.
- Ernährung nach Idealgewicht mit Tagesrate, Stuhlgang-Erinnerung; Crush-Box mit McMahon-Score; TEN-Workflow; Analgosedierungs-Hinweise (Propofol > 5 Tage, Schicht-Monitoring).

## Neu in 3.4.0

- Arztbrief für die V1: Vorlagen V-Station (Plastische Chirurgie), extern, Reha, Innere, UCH/NeuroCH. Verbrennungsdiagnose mit Mechanismus, VKOF, Tiefe, Inhalationstrauma (AIS, Ruß), ABSI und rBaux; Operationen aus „Geplante Eingriffe“; Aufnahme aus dem Schockraum; neue Bausteine (Schockphase, Inhalationstrauma, CO/Cyanid, Strom, Escharotomie/IAP, Wundversorgung/Verbandswechsel, metabolisches Bündel, Thromboseprophylaxe) werden aus den App-Daten befüllt; Devices mit Liegetag; verbrennungsspezifische Empfehlungen.

## Neu in 3.3.0

- Checkliste 48 h als Eingabemaske: Schockraum-Übergabe, Rauchgas (CO und Cyanid: Erkennen und Handeln, Hinweis „Cyanid-Verdacht“) und Aufgaben h 0–48 zum Abhaken.
- Pflicht vor dem Druck: Größe, Gewicht und VKOF (mit BMI und KOF). Größe auch in den Stammdaten.
- Vorab-Aufnahme „in der Luft“: Zimmerplan → „✈ Vorab-Aufnahme“ oder Drucken → Checkliste 48 h; der Patient steht als „angekündigt“ im Zimmer, „eingetroffen“ schließt die Aufnahme ab.
- Checkliste in den ersten 48 h über die Patientenansicht erreichbar; Eingaben gelten in beiden Masken (Unfallzeit, VKOF, Gewicht, Größe, Inhalationstrauma/AIS/Ruß, Volumen, Rate, BGA-Werte, ZVK/Arterie/Tubus).

## Neu in 3.2.0

- Drucken → „Checkliste 48 h“: eine A4-Seite je Patient, nur mit Namen, farbkodiert (blau Schockraum erfragen, rot sofort, orange h 0–8, gelb h 8–24, grün h 24–48). Uhrzeiten für h 8/24/48 ab Unfallzeit, Rule-of-Ten-Rate, Diureseziel in ml/h, Rescue- und Ivy-Grenze werden aus der App eingesetzt, sonst Felder zum Ausfüllen. „+ leere Vorlage“ druckt ein Blankoblatt.

## Neu in 3.1.0

- Wissen um Verbrennungsthemen erweitert (Schockphase/Rule of Ten, metabolisches Bündel, Inhalationstrauma, CO/Cyanid, Strom/Myoglobinurie, Escharotomie/ACS, Sepsis, Atemweg/Narkose, TEN/SJS).
- Volumen initial nur noch nach Rule of Ten; andere Formeln entfernt. Danach Titration nach Diurese.
- Metabolisches Bündel als Checkliste (ab ≥ 30 % VKOF oder ABSI ≥ 8) mit Erinnerung nach Burn-Tag.
- Erste 48 h: Hinweis und Erinnerung Ringer-Laktat statt Jonosteril.
- Neue Patienten sind immer zuerst „mein Patient“.
- Schlanker Modus: Patientenansicht zeigt oben, welche Organsysteme und ob die Diurese in dieser Schicht noch zu prüfen sind; erledigte Punkte verschwinden.

## Installieren

**Android (Chrome):** https://ftigiser-collab.github.io/BurnICU/ öffnen → Menü ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“. Eine alte BurnICU-Verknüpfung vorher entfernen.
**iPhone/iPad (Safari):** Adresse öffnen → Teilen-Symbol → „Zum Home-Bildschirm“. Nur aus Safari heraus.

Auf dem iPhone hat die Home-Bildschirm-App einen eigenen Speicher, getrennt von Safari. Daten bei Bedarf per Menü ⋯ → „Sicherung exportieren“ / „Sicherung importieren“ übertragen.

## Offline

- Einmal mit Internet öffnen — danach liegen alle Dateien im Cache. Start, Eingabe und Ausdruck funktionieren ohne Netz.
- Prüfen: App öffnen, Flugmodus an, App ganz schließen, neu starten.
- Regelmäßig „Sicherung exportieren“, besonders auf iOS: Bei wochenlanger Nichtnutzung oder knappem Speicher kann iOS Website-Daten löschen.

## Updates

1. Neue `index.html` hochladen.
2. In `sw.js` `const VERSION = 'burnicu-v3.6.0';` hochzählen (z. B. `burnicu-v3.6.1`).
3. In `version.json` dieselbe Version eintragen.

Geräte mit Internet melden „Neue Version geladen“; nach dem Neuladen läuft die neue Version.

## Altversion

`v1-alt.html` (https://ftigiser-collab.github.io/BurnICU/v1-alt.html) zeigt die bisherige Version 1 nur zum Ansehen und Exportieren alter Daten — nicht offline, nicht installierbar.

## Beste Liste ever (gleiche Domain)

Beide Apps teilen sich den Cache-Speicher der Domain. Der Service Worker der Besten Liste löscht beim Update alle fremden Caches. Abhilfe im Repo **Beste-Liste-ever**, Datei `sw.js` bearbeiten (Stift-Symbol):
- Zeile `const VERSION = 'beste-liste-v24';` → `'beste-liste-v25'`
- `ks.filter(k => k !== VERSION)` → `ks.filter(k => k.startsWith('beste-liste-') && k !== VERSION)`

## Abkürzungen

ABSI Abbreviated Burn Severity Index · AIS Abbreviated Injury Score · BGA Blutgasanalyse · BMI Body-Mass-Index · CO Kohlenmonoxid · COHb Carboxyhämoglobin · KOF Körperoberfläche · SR Schockraum · ZVK zentraler Venenkatheter · iOS Betriebssystem von iPhone/iPad · ITS Intensivstation · JSON JavaScript Object Notation (Sicherungsdatei) · PWA Progressive Web App · V1 Verbrennungs-Intensivstation · VKOF verbrannte Körperoberfläche · IHT Inhalationstrauma · HI Herzindex · EK Erythrozytenkonzentrat · FFP Fresh Frozen Plasma · TXA Tranexamsäure · TEN toxische epidermale Nekrolyse · SJS Stevens-Johnson-Syndrom
