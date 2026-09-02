# 📊 Excel-Kompetenz in 6 Schritten

Dieses Repository enthält eine **Excel-Arbeitsmappe** mit vier Arbeitsblättern, die verschiedene **Excel-Funktionen** und Analysemethoden präsentieren. Dazu gehören **Bereichstabellen**, **dynamische Tabellen**, **PivotTables**, **Datenschnitte**, **Diagramme**, **bedingte Formatierung** sowie die **WENN-Funktion**.

---

## 📑 **Inhaltsverzeichnis**

## 📑 **Inhaltsverzeichnis**

1. [Tabellenanalyse](#1-tabellenanalyse)
2. [Dynamische Tabelle](#2-dynamische-tabelle)
3. [PivotTable](#3-pivottable)
4. [Diagramm](#4-diagramm-hinzufügen)
5. [Aufgabenstellung](#5-aufgabenstellung)
6. [Schichtplan](#6-schichtplan)
   - [Automatische Personalzählung](#automatische-personalzählung)
   - [Bedingte Formatierung für Auslastung](#bedingte-formatierung-für-die-personalauslastung)
   - [Schichten pro Mitarbeiter](#schichten-pro-mitarbeiter)
  

---

## **1. Tabellenanalyse**

Die erste Tabelle ist eine **Bereichstabelle**, in der alle Daten der Mitarbeitenden gespeichert sind. Mithilfe der **bedingten Formatierung** habe ich die Beschäftigten nach ihrer Anstellungsart farblich hervorgehoben:

| Anstellungsart | Farbe |
|----------------|-------|
| 🍑 Freelancer | Pfirsichorange |
| 🟡 Teilzeitkräfte | Pastellgelb |
| 🟢 Vollzeitkräfte | Pastellgrün |


<img src="Images/01-BereichTabelle.png" alt="Bereichstabelle" width="1000">.


*Abbildung 1. Bereichstabelle mit farblicher Hervorhebung der Anstellungsarten*

---

### 🛠 **Leitfaden zur bedingten Formatierung**

- **Markiert die gesamte Zeile, in der der Suchbegriff gefunden wird**

   Öffnen Sie im Register **Start** die **Bedingte Formatierung** und wählen Sie **Neue Regel** aus. Wählen Sie anschließend unter **Regeltyp** die Option **„Formel zur Ermittlung der zu formatierenden Zellen verwenden“**.

   **Wichtig:** Verwenden Sie in der Regelbeschreibung die **erste Zeile des markierten Bereichs**, in der sich Ihr Suchbegriff befindet. In meinem Beispiel beginnt der Datenbereich in **Zeile 10** und die Anstellungsart steht in **Spalte G**. Daher lautet die Formel:

   ```excel
   =$G10="Teilzeit"
   ```

   Diese Regel markiert alle Zeilen, in denen in Spalte **G** der Wert **„Teilzeit“** steht.

   <img src="Images/02-Bedingte-Formatierung.png" alt="Bereichstabelle" width="600">

   *Abbildung : Regel für die bedingte Formatierung für Teilzeitkräfte*

---

- **Durchsucht den gesamten ausgewählten Bereich nach dem Suchbegriff**

   Geben Sie hier die Formel mit dem gewünschten Suchbegriff ein und legen Sie anschließend die passende Hintergrundfarbe sowie die Schriftformatierung fest.

   Wählen Sie danach den Bereich aus, auf den die bedingte Formatierung angewendet werden soll. In meinem Beispiel beginnt die Tabelle in **Zelle B10** und endet in **Zelle I29**. Daher habe ich den Bereich **=$B$10:$I$29** ausgewählt.

   <img src="Images/03-Bedingte-Formatierung-II.png" alt="Bereichstabelle" width="800"> 

   *Abbildung 3: Bereichsauswahl für die bedingte Formatierung*

---

## **2. Dynamische Tabelle**

An der **dynamischen Tabelle** erkennen Sie den deutlichen Vorteil bei der Analyse von Daten. Sie können die Tabelle flexibel **sortieren** und **filtern**, um die gewünschten Informationen schnell zu finden.

In diesem Beispiel habe ich die Mitarbeitenden nach ihrer **Anstellungsart** sortiert: **Freelancer**, **Teilzeit** und **Vollzeit**. Dadurch werden die Einträge übersichtlich gruppiert, was die Auswertung und Analyse deutlich erleichtert.

Sie können jede Spalte nach Ihren Anforderungen sortieren oder filtern – unabhängig davon, ob Sie nach einer bestimmten Kategorie suchen oder nur einzelne Datensätze anzeigen möchten. Die Einstellungen lassen sich jederzeit individuell anpassen.

   <img src="Images/04-Dynamische-Tabelle.png" alt="Bereichstabelle" width="700"> 

   *Abbildung 4: Dynamische Tabelle mit Sortierung nach Anstellungsart*

---

## **3. PivotTable**

Die **PivotTable** ist besonders hilfreich, wenn Daten flexibel analysiert und ausgewertet werden sollen. Sie ermöglicht es, **Spalten**, **Zeilen** und **Werte** nach den eigenen Anforderungen anzuordnen, um die Informationen übersichtlich darzustellen.

In den folgenden Abbildungen sehen Sie zunächst, wie ich aus der **dynamischen Tabelle** eine **PivotTable** erstellt habe. Darunter finden Sie die Einstellungen der PivotTable, mit denen sich die Anordnung und Auswertung der Daten individuell anpassen lässt.

   <img src="Images/05-Pivot Tabelle.png" alt="Bereichstabelle" width="900"> 

   *Abbildung 5: PivotTable – Übersicht der Daten*

   <img src="Images/06-Pivot-Tabelle Einstellung.png" alt="Bereichstabelle" width="300"> 

   *Abbildung 6: Einstellungen der PivotTable (Felder, Werte, Filter)*

---

## **4. Diagramm hinzufügen**

Die in der **PivotTable** ausgewählten Daten lassen sich mithilfe eines **PivotCharts** übersichtlich visualisieren. Dadurch werden die Ergebnisse der Analyse leichter verständlich und können schneller ausgewertet werden.

Zusätzlich bietet das Diagramm verschiedene Einstellungsmöglichkeiten, mit denen sich die dargestellten Daten flexibel anpassen und weiter analysieren lassen.

In diesem Beispiel habe ich das Diagramm so konfiguriert, dass die **Freelancer** in jeder Abteilung an erster Stelle angezeigt werden. Außerdem sind die Umsätze **absteigend** sortiert, sodass die höchsten Umsätze innerhalb jeder Abteilung zuerst dargestellt werden. Dadurch lassen sich die leistungsstärksten Freelancer auf einen Blick erkennen.

   <img src="Images/07-Diagram.png" alt="Bereichstabelle" width="900"> 

   *Abbildung 7: PivotChart mit sortierten Umsätzen pro Abteilung*

---

🎯 **PivotTable und Diagramm**

Neben der PivotTable gehört der **Datenschnitt** zu den hilfreichsten Werkzeugen für die Datenanalyse. Er stellt ein erweitertes Filtersystem dar, mit dem sich Daten schnell und interaktiv auswerten lassen. Ein Datenschnitt wirkt sich auf die **gesamte PivotTable** und das **zugehörige Diagramm** aus und erleichtert dadurch die Analyse erheblich.

Möchten Sie beispielsweise die Entwicklung in den verschiedenen **Bundesländern** betrachten, fügen Sie einen Datenschnitt für die Spalte **Bundesland** hinzu. Anschließend können Sie mit nur einem Klick die gewünschten Bundesländer auswählen und die Ergebnisse direkt analysieren.

In den folgenden Abbildungen sehen Sie zunächst die Funktionsweise eines Datenschnitts. Darunter werden die Einstellungen gezeigt, mit denen der Datenschnitt erstellt und angepasst wird.

<img src="Images/08-Datenabschnitt.png" alt="Bereichstabelle" width="1500"> 

*Abbildung 8: Datenschnitt – interaktives Filtern der Daten*

<img src="Images/09-Datenschnitt_einstellung.png" alt="Bereichstabelle" width="300"> 

*Abbildung 9: Einstellungen des Datenschnitts*

---

## **5. Aufgabenstellung**

Die Aufgabenstellung ist **freiwillig** und soll dazu anregen, eigene Lösungsansätze zu entwickeln.

Wenn Sie möchten, können Sie die Aufgabe zunächst selbst bearbeiten und Ihre Lösung anschließend mit der bereitgestellten Musterlösung im nächsten Arbeitsblatt vergleichen.

   <img src="Images/10-Aufgabenstellung.png" alt="Bereichstabelle" width="700"> 

   *Abbildung 10: Aufgabenstellung für den Schichtplan*

---

## **6. Schichtplan**

Im **Schichtplan** sehen Sie von links nach rechts zunächst das **Datum**, den **Wochentag** sowie eine **Kommentarspalte**. Im mittleren Bereich sind die Mitarbeitenden nummeriert. Die Nummerierung vereinfacht die Planung und Berechnung der Schichten. Am rechten Rand des Arbeitsblatts befinden sich die **Standorte**, die von **1 bis 3** nummeriert sind.

   <img src="Images/11-Schichtplan.png" alt="Bereichstabelle" width="1500"> 

   *Abbildung 11: Schichtplan mit automatisierter Personalzählung*

---

   ### **Automatische Personalzählung**

   Wird in der Spalte eines Mitarbeitenden die Nummer eines Standorts eingetragen, erhöht sich die Anzahl der Mitarbeitenden an diesem Standort automatisch um **1**.

   **Beispiel:**  
   Sind die Mitarbeitenden **1**, **2**, **3** und **10** dem **Standort 3** zugewiesen, wird in der Spalte **Standort 3** automatisch der Wert **4** angezeigt. Das bedeutet, dass aktuell **vier Mitarbeitende** für diesen Standort eingeplant sind.

   Für diese Berechnung habe ich die Funktion **ZÄHLENWENN** verwendet:

   ```excel
   =ZÄHLENWENN(H12:R12;"=3")
   ```

---

   ### **Bedingte Formatierung für die Personalauslastung**

   Zusätzlich habe ich eine **bedingte Formatierung** eingerichtet, um die Personalauslastung der Standorte auf einen Blick sichtbar zu machen:

   | Farbe | Bedeutung |
   |-------|-----------|
   | 🟢 Hellgrün | Die benötigte Anzahl von **3 Mitarbeitenden** ist erreicht. |
   | 🌿 Dunkelgrün | Es sind **mehr als 3 Mitarbeitende** eingeplant. |
   | 🔴 Hellrot | Es sind **weniger als 3 Mitarbeitende** eingeplant. |

   Für diese Farbkennzeichnung habe ich erneut die **Bedingte Formatierung** verwendet. Als Regeltyp wurde **„Nur Zellen formatieren, die enthalten“** ausgewählt. Anschließend habe ich drei Regeln erstellt:

   | Regel | Bedingung |
   |-------|-----------|
   | Regel 1 | Zellwert = 3 → Hellgrün |
   | Regel 2 | Zellwert > 3 → Dunkelgrün |
   | Regel 3 | Zellwert < 3 → Hellrot |

---

   ### **Schichten pro Mitarbeiter**

   Am unteren Rand des Arbeitsblatts wird außerdem die **Anzahl der Schichten** jedes Mitarbeitenden angezeigt. So ist beispielsweise zu erkennen, dass **Mitarbeiter 1** innerhalb von zwei Wochen **8 Schichten** gearbeitet hat.

   Auch hierfür habe ich die Funktion **ZÄHLENWENN** verwendet:

   ```excel
   =ZÄHLENWENN(H10:R10;">0")
   ```

---

## 📧 **Kontakt**

Bei Fragen kannst du mir gerne eine E-Mail schreiben oder einen Kommentar hinterlassen. Ich antworte so schnell wie möglich.

📩 **E-Mail:** [asadali.mohseni@gmail.com](mailto:asadali.mohseni@gmail.com)

---

## 👤 **Autor**

**Asad Ali Mohseni** – *Excel-Kompetenz in 6 Schritten*

🔗 [GitHub-Profil](https://github.com/repos)

💼 [LinkedIn-Profil](https://www.linkedin.com/in/asadali-mohseni/)

 𝕏 [x-Profile](https://x.com/Mohseni_313) 

---

## 📄 **Lizenz**

Dieses Projekt ist lizenziert unter der **MIT-Lizenz** – du darfst es frei nutzen, anpassen und weitergeben.

---

## **Danksagung**

Vielen Dank für dein Interesse an diesem Projekt! Ich hoffe, es hilft dir dabei, deine Excel-Kompetenz zu erweitern und neue Analysemethoden kennenzulernen.

---

**⭐ Wenn dir dieses Projekt gefällt, hinterlasse gerne einen Stern auf GitHub!**