# BurnICU Alltag

Adresse: https://ftigiser-collab.github.io/BurnICU/tablet/

Alltagstaugliche Version der BurnICU-App (vorher „Tablet-Test“). Gleicher Stand wie BurnICU 3.33.1, nutzt **dieselben Daten** (gleicher Browserspeicher auf derselben Adresse) — was hier eingetragen wird, steht auch in der Original-App und umgekehrt. Eigener Offline-Speicher und eigenes Update.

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

- Blatt mit Dosen und Laufraten je Medikament (mg, µg/kg/h, ml/h) — Details in der README der Original-App.

## Neu in 3.29.1

- Arztbrief übernimmt „Verlauf bisher“ vom Patientenblatt, getrennt in „Interventionen“ und „Sonstige Besonderheiten“ — Details in der README der Original-App.

## Neu in 3.29.0

- **Drucken → „Patientenblatt A4“:** eine DIN-A4-Seite je Patient zum Ausfüllen, mit Kontextmenü und entfernbaren Parametern, dazu die Eingabemaske „→ Blatt“ neben einfacher Maske, Intensiv-Maske und Shorti — Details in der README der Original-App.

## Neu in 3.28.5

- **Shorti: Bilanzziel und Bilanz** in der Karte „Kreislauf, Bilanz, Sedierung & Beatmung“ — Ziel per negativ / ausgeglichen / positiv oder als Menge (ml/24 h), Vorschlag aus der ITS-Logik mit einem Klick übernehmbar (Begründung hinter (i)); 24-h-Bilanz eintragen mit Vorwert und Hinweis „Ziel verfehlt“. Gleiche Daten wie „Volumen & Bilanz“ in der ITS-Ansicht.
- Bilanz steht auch auf beiden Shorti-Drucken (Schicht-Blatt mit Schreibfeldern, wenn noch nichts eingetragen ist, plus Feld „neu“) und auf der Shorti-Karte im Zimmerplan.

## Neu in 3.28.4

- **Hydromorphon als Standard-Analgetikum:** in Shorti unter Analgesie Schnellwahl „Hydromorphon retard 2 / 4 / 8 mg 1-0-1“ und „akut 1,3 mg b. B.“ (verschwindet, sobald angesetzt); Hydromorphon zusätzlich in den Schmerz-Chips (Neuro), den Medikamenten-Chips und der Analgosedierung beim Verbandswechsel; Eingabebeispiel in der IMC-/einfachen Maske jetzt Hydromorphon.
- **Retard und Akut getrennt:** eine Dosisänderung über den Medikamentennamen ersetzt nur noch die passende Form (retard bzw. akut/b. B.), vorher hat „Hydromorphon akut …“ das laufende „Hydromorphon retard …“ überschrieben.
- Als Analgetika erkannt werden zusätzlich Jurnista, Tapentadol/Palexia, Oramorph, Targin und Novaminsulfon.

## Neu in 3.28.3

- Shorti mit Sedierung/Analgesie, Basislaufrate und Einträgen aus der ITS-Ansicht der letzten 48 h; Druck ohne Überlappung — Details in der README der Original-App.

## Neu in 3.28.2

- Shorti-Labor in farbigen Gruppen (CK/Myoglobin beim Stromunfall, PCT/Anti-Xa 4 Tage), überarbeitete Shorti-Drucke — Details in der README der Original-App.

## Neu in 3.28.1

- Mehrere Nachweise je Erreger (Datum, Material, Lokalisation) und Lappenkontrollen beenden — Details in der README der Original-App.

## Neu in 3.28.0

- **Shorti** (Kurzmaske für kurze Einsätze) und zwei neue Druckformate „Shorti · Schicht“ / „Shorti · Übergabe“ sowie der Infektionsteil auf Stand Infektio v4.6 — Details in der README der Original-App. In der Alltagsversion schalten „→ einfache Maske“ und „→ Intensivpatient“ zurück; in den Stammdaten: Maske einfach / Intensiv / Shorti.

## Unterschiede zur Original-App (3.33.1)

- **Einfache Maske für alle Patienten**, „→ Intensivpatient“ im Kopf schaltet nur diesen Patienten auf die ausführliche Intensiv-Maske mit allen Reitern; „→ einfache Maske“ zurück. Auch bei Aufnahme und in den Stammdaten wählbar (Maske: einfach / Intensiv). Intensivpatienten tragen „ITS“ im Zimmerplan und in der Bettenleiste. Hinweis „Intensivpflichtig?“ bei ≥ 20 % VKOF, invasiver Beatmung, Katecholaminen, CiCa oder aktivem PiCCO.
- **Einfache Maske**: In dieser Schicht | Weiteres Procedere | Besonderheiten, Status heute (Atmung Raumluft/O2 l/min/HFNC/NIV, Katecholamine, Vitalparameter, Schmerz, Mobilisation, Kost, Ausscheidung, Drainagen, Wunde), To-Do, Übergabe, Medikation, Labor, Infektio (mit vollständiger Infektionskarte zum Aufklappen), Rücksprachen, gesamte Geschichte, Verlegung, Lappenkontrolle.
- **Spalten „In dieser Schicht“ und „Weiteres Procedere“** in beiden Masken und auf dem Druck. Die Schicht-Spalte füllt sich automatisch (Verlauf, Organe, neue/geänderte/beendete Medikamente, Antiinfektiva, Eingriffe, Transfusionen, Rücksprachen, Zugänge); Procedere wird eingetragen, dazu automatisch geplante Eingriffe, Verlegung und geplantes AB-Ende.
- **Auf jedem Druck außer Blanko**: Krankheits- und OP-Verlauf, Beatmungsverlauf (wann und wie: invasiv mit Modus, NIV, HFNC, O2, Raumluft, Tracheotomie) und Infektioverlauf (Fokus, Erreger, Antiinfektiva mit Zeiträumen) — das Aktuellste fett, OPs blau umrandet. Gilt für Schicht & Übergabe, Infektio / Mini-Visite (Verlauf und Beatmung), To-Do-Liste und Checkliste 48 h.
- Wie in der Original-App 3.27.1: Live-Abgleich mit LUminate (https://ftigiser-collab.github.io/LUminate/) und anderen Fenstern, Menüeintrag „LUminate“, Link „LUminate ↗“ in der Schockphase-Karte.
- Wie in der Original-App 3.26.0: 24-h-Ablaufplan zum Ausdrucken bei Verbrennung > 30 % VKOF (Schritt-Tabelle, Stundentabelle für Diurese und Laufrate, Must-dos mit Uhrzeit); Erklärtexte nur noch hinter (i).
- Wie in der Original-App 3.25.0: Schockphase-Karte auf der Übersicht (Diurese, Laufrate, Volumen ab Unfall mit Defizit/Übertherapie, ABSI ab > 40 % VKOF), CK nach SOP Crush, FFP nur nach Gerinnung, kein RASS-To-Do, abdominelles Kompartmentsyndrom ausgeschrieben.
- Wie in der Original-App 3.24.0: Checkliste 48 h erscheint zeitlich passend als To-Do (≥ 20 % VKOF), Inhalations-Intoxikation mit CO und Cyanid getrennt und Schritten als To-Do, CK seriell bei Strom (siehe README der Original-App).
- **Wechsel Intensiv → einfache Maske ohne Informationsverlust** (3.23.1): Bereich „Alle Intensiv-Daten“ mit allen Organen und Therapien zum Antippen und Bearbeiten, allen Laborwerten, Zugängen & Devices, geplanten Eingriffen, Organisation & Aufklärung, Notiz und Verlauf; Erreger und laufende Antiinfektiva auch auf der Karte in Meine Schicht. Auf dem Druck stehen zusätzlich — nur wenn vorhanden — Organe, Diurese, Bilanz, Transfusion, Ernährung, PiCCO, CiCa, weitere Laborwerte (48 h), Orga, Vertretung und Notiz.
- **Druck für Patienten mit einfacher Maske**: Übergabe/Fokus, In dieser Schicht | Weiteres Procedere, Besonderheiten, gesamte Geschichte, Atmung (Raumluft/O2) und Katecholamine, Labor, Status, Medikation, Rücksprachen, Verlegung, To-Do-Kasten.
- **Schichtstart-Notizen**: Im Schicht-Dialog Notizen aus der Übergabe, eine Zeile pro Punkt. Zimmer oder Name am Anfang ordnet den Patienten zu, Schlagworte die Kategorie (Organ, Blut/Gerinnung, Ereignis, To-Do, Procedere, Orga, Besonderheit); beides im Dialog änderbar. Beim Schichtstart oder mit „Jetzt übernehmen“ landen die Punkte am passenden Ort; Zeilen ohne Patient gehen in die Stationsnotiz.
- **Standard-Analgesie** für Patienten mit einfacher Maske (SOP Analgesie): Hydromorphon retard 2/4/8 mg 1-0-1 + akut 1,3 mg bei Bedarf bis 4 ×/d und Metamizol 1 g 1-1-1-1 (500 mg bei Nieren-/Leberinsuffizienz), optional Macrogol unter Opioid — als Vorschlag in der Medikation und bei Neuaufnahme vorausgewählt.
- **PPI-Vorschlag Pantoprazol 20 mg p.o. 1-0-0** bei passender Konstellation:
  - ITS-Stressulkusprophylaxe: Thrombozyten < 50/nl, Quick < 50 %, pTT > 60 s, Katecholamine (Schock), chronische Lebererkrankung, invasive Beatmung, Verbrennung ≥ 20 % VKOF, SHT/Rückenmarkverletzung, Nierenersatzverfahren, therapeutische Antikoagulation bei Intensivpatienten.
  - Ulkusprophylaxe: NSAR plus Alter ≥ 65, Ulkus-/Blutungsanamnese, Thrombozytenaggregationshemmer, Antikoagulation, Glukokortikoid oder SSRI; duale Plättchenhemmung; Antikoagulation plus Thrombozytenaggregationshemmer.
  - Läuft ein PPI ohne erkennbare Indikation, kommt ein Hinweis zur Prüfung; reine ITS-Prophylaxe soll bei Wegfall der Risikofaktoren enden. Im Arztbrief ist Pantoprazol nur bei fortbestehender Indikation vorausgewählt.
  - Grundlage: SCCM/ASHP-Leitlinie 2024 (Koagulopathie, Schock, chronische Lebererkrankung; Beenden bei Wegfall), REVISE 2024 (Pantoprazol bei invasiver Beatmung senkt klinisch relevante obere GI-Blutungen, NNT 40), Burn-Protokolle (> 20 % VKOF), Fachinfo/Hausempfehlungen zur NSAR-Prophylaxe.

## Abkürzungen

VKOF verbrannte Körperoberfläche · ITS Intensivstation · IMC Intermediate Care · HFNC High-Flow-Nasenkanüle · NIV nichtinvasive Beatmung · O2 Sauerstoff · CiCa Citrat-Dialyse (CVVHDF mit Citratantikoagulation) · PiCCO Pulse Contour Cardiac Output · PPI Protonenpumpenhemmer · NSAR nichtsteroidale Antirheumatika · TAH Thrombozytenaggregationshemmer · DAPT duale Plättchenhemmung · OAK orale Antikoagulation · SSRI selektive Serotonin-Wiederaufnahmehemmer · SHT Schädel-Hirn-Trauma · AB Antibiotika/Antiinfektiva · SOP Standardvorgehen · NNT Number needed to treat · VE Vorerkrankungen · Labor+ weitere Laborwerte der letzten 48 h

## Technik

Gleiche Datei wie die Original-App, nur mit `const ALLTAG = true;` und eigenem Titel, Manifest und Service Worker. Zum Entfernen den Ordner `tablet` löschen — die Original-App ist davon nicht betroffen.
