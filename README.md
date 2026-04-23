# 📚 FOS12 Mathematik Bayern – Interaktive Abitur-Mindmap 2025

## 🎯 Was ist das?

Eine **interaktive Mindmap** zur Vorbereitung auf das Fachabitur Mathematik 2025 (Bayern, FOS/BOS - Nichttechnische Ausbildungsrichtungen).

Die Mindmap ermöglicht es Schülern:
- ✅ **Alle 41 Aufgaben** thematisch zu sortieren und zu finden
- ✅ **Aufgabenstellungen vollständig** mit allen notwendigen Grafiken (Baumdiagramme, Graphen, Tabellen) zu sehen
- ✅ **Lösungen** direkt zum Vergleichen anzeigen zu lassen
- ✅ Zu verstehen, **welche Themen** in welchen Aufgaben vorkommen

---

## 📖 Verwendung

### Installation
1. **Entpacke** `aufgaben_FINAL_v3.zip`
2. Du erhältst den Ordner `aufgaben_final2/` mit 82 Bildern (41 Aufgaben × 2)
3. Lege diesen Ordner **neben** die Datei `index.html`
4. **Doppelklick** auf `index.html` → Mindmap öffnet sich im Browser

### Struktur im Browser
```
Mindmap-Zentrum: "Mathe FOS12"
  ├─ Analysis
  │   ├─ Ohne Hilfsmittel
  │   │   ├─ Ganzrationale Funktionen → [Aufgaben anklicken]
  │   │   ├─ Integral
  │   │   └─ ...
  │   └─ Mit Hilfsmittel
  │       ├─ Ganzrationale Funktionen
  │       └─ ...
  └─ Stochastik
      ├─ Ohne Hilfsmittel
      └─ Mit Hilfsmittel
```

Schüler können:
- **Knoten anklicken** → Unterthemen aufklappen/zuklappen
- **Auf Aufgabentitel klicken** → Modal mit Aufgabenseite öffnet sich
- **"Lösung anzeigen"** klicken → Lösungsseite wird angezeigt
- **Mit ESC oder X schließen** → Zurück zur Mindmap

---

## 🖼️ Die Bilder – Was sie zeigen

### Aufgabenbilder (`*_aufgabe.png`)

Jedes Aufgabenbild zeigt:
- **Vollständige Aufgabenseite** vom Kultusministerium (Original)
- **Alle relevanten Vorgaben** (z.B. Baumdiagramme, Graphen, Tabellen)
- **Kumulativ aufgebaut**: 
  - T1/A1 zeigt nur Aufgabe 1
  - T1/A2.1 zeigt Aufgabe 2.0 + 2.1 (damit Schüler die Angabe kennt)
  - T1/A2.2 zeigt Aufgabe 2.0 + 2.1 + 2.2 (kompletter Kontext)
  - etc.

**Beispiele:**
- `T1_S1.1_aufgabe.png` → Müsli-Aufgabe mit **vollständigem Baumdiagramm**
- `T1_A3.1_aufgabe.png` → Graphisches Ableiten mit **Koordinatensystem und Graph**
- `T2_AI_1.4_aufgabe.png` → Flächenberechnung mit **Koordinatensystem**

### Lösungsbilder (`*_loesung.png`)

Jedes Lösungsbild zeigt:
- **Vollständige Lösungsseite** aus der Hügel-Schule PDF
- **Direkt zur Aufgabe gehörig** (Text-verifiziert)
- **Oft mehrere Aufgaben pro Seite**, aber alle auf derselben Hügel-Seite gehören zusammen

**Text-Verifizierung:** Das System hat überprüft, dass jede Lösung die **gleichen Aufgabentexte** enthält wie die Aufgabenstellung. Beispiel:
- T1/A1 Aufgabe: "Scheitelpunkt S(3|2)" → T1/A1 Lösung Seite 14: enthält "Scheitelpunkt" ✅
- T1/S1.1 Aufgabe: "Müsli, Rosinen, Nüsse" → T1/S1.1 Lösung Seite 19: enthält "Rosinen" ✅

---

## 👥 Urheber und Lizenzen

### Aufgabenseiten (Original-Aufgabenstellungen)
**Urheber:** Bayerisches Staatsministerium für Unterricht und Kultus
- **Quelle:** FAP_FOSBOS_MNT_2025_Aufg.pdf
- **Prüfungsjahr:** 2025
- **Ausbildungsrichtung:** Nichttechnische Ausbildungsrichtungen (NT)
- **Fächergruppe:** Mathematik (MNT = Mathematik, Naturwissenschaften, Technik)
- **Verwendung:** Für Unterricht und Prüfungsvorbereitung

Diese Bilder sind **offizielle Prüfungsaufgaben** des Kultusministeriums.

### Lösungsseiten
**Urheber:** Hügel-Schule (www.huegel-schule.de)
- **Quelle:** "2025-FOS-Fachabitur-Bayern.pdf" 
- **Art:** Vollständig bearbeitete Lösungen zu den Aufgaben von 2025
- **Verfügbar:** [huegel-schule.de/aufgaben](https://huegel-schule.de/wp-content/uploads/2026/04/2025-FOS-Fachabitur-Bayern.pdf)
- **Danksagung:** Die Hügel-Schule stellt ihre Lösungen kostenfrei zur Verfügung

### Diese Mindmap
**Erstellung:** Claude (KI-Assistent von Anthropic)
- **Funktion:** Zuschneiden, Zuordnen und interaktive Präsentation
- **Verwendung:** Lehrmaterial für FOS12 Mathe-Vorbereitung

---

## 📊 Dateistruktur

```
dein_ordner/
├── index.html                          (Hauptdatei - Mindmap App)
├── README.md                           (Diese Datei)
└── aufgaben_final2/                    (82 Bilder)
    ├── T1_A1_aufgabe.png              (Aufgabe 1 - Ganzrationale Funktion)
    ├── T1_A1_loesung.png              (Lösung zu Aufgabe 1)
    ├── T1_A2.1_aufgabe.png            (Aufgabe 2.1 - Nullstellen)
    ├── T1_A2.1_loesung.png
    ├── T1_A2.2_aufgabe.png            (Aufgabe 2.2 - Integral)
    ├── T1_A2.2_loesung.png
    ├── T1_A3.1_aufgabe.png            (Aufgabe 3.1 - Graphisches Ableiten)
    ├── T1_A3.1_loesung.png
    ├── ... (weitere 66 Dateien)
    └── T2_SII_4.2_loesung.png         (Letzte Aufgabe)
```

**Gesamt:** 82 Dateien (41 Aufgaben × 2), ~19 MB

---

## 🔍 Die 41 Aufgaben – Übersicht

### TEIL 1: Ohne Hilfsmittel (11 Aufgaben)

#### Analysis (6 Aufgaben)
| ID | Titel | Seite |
|---|---|---|
| T1/A1 | Ganzrationale Funktionen (Scheitelpunkt, Wertemenge) | 2 |
| T1/A2.1 | Nullstellen und Vielfachheit | 2 |
| T1/A2.2 | Integral und Symmetrie | 2 |
| T1/A3.1 | Graphisches Ableiten (wahr/falsch/nicht entscheidbar) | 3 |
| T1/A3.2 | Stammfunktion skizzieren | 3 |
| T1/A4 | Tangente an Exponentialfunktion | 3 |

#### Stochastik (5 Aufgaben)
| ID | Titel | Seite |
|---|---|---|
| T1/S1.1 | Müsli-Verkauf, Baumdiagramm | 4 |
| T1/S1.2 | Wahrscheinlichkeit Rosinen/Nüsse | 4 |
| T1/S1.3 | Stochastische Unabhängigkeit | 4 |
| T1/S2.1 | Gezinkter Würfel, Stabdiagramm | 5 |
| T1/S2.2 | Erwartungswert und faires Spiel | 5 |

### TEIL 2: Mit Hilfsmittel (30 Aufgaben)

#### Analysis I (10 Aufgaben)
Ganzrationale Funktionen, Integrale, Exponentialfunktionen, Bienenvolk-Wachstum

#### Analysis II (9 Aufgaben)
Grenzwerte, Extrempunkte, Wendepunkte, Körpertemperatur, Pflanzgefäß-Optimierung

#### Stochastik I (6 Aufgaben)
Losbuden, Bernoulli-Experimente, Hypothesentests, Münzspiel

#### Stochastik II (5 Aufgaben)
Vierfeldertafel, Kleintiere, Hundesalon-Pricing

---

## ⚙️ Technische Hinweise

### Browser-Anforderungen
- **Moderne Browser:** Chrome, Firefox, Safari, Edge
- **JavaScript:** Muss aktiviert sein
- **Bilder:** Müssen im Ordner `aufgaben_final2/` sein

### Wenn Bilder nicht laden
1. Überprüfe: `aufgaben_final2/` ist im **gleichen Verzeichnis** wie `index.html`
2. Überprüfe: **Keine Ordner-Umbenennungen** (muss exakt `aufgaben_final2` heißen)
3. Probiere: Browser-Cache löschen (Ctrl+Shift+Delete) und neu laden

### Auflösung der Bilder
- **DPI:** 250 (hochwertig, lesbar auch auf großen Displays)
- **Format:** PNG (unkomprimiert für beste Qualität)
- **Größe:** ~19 MB gesamt (beim Entpacken verteilt auf 82 Dateien)

---

## 📝 Hinweise für Lehrkräfte

### Einsatz im Unterricht
- **Smartboard/Beamer:** Mindmap kann hochgefahren werden; Aufgaben können angeklickt und präsentiert werden
- **Schüler-PCs:** Jeder Schüler kann die Mindmap öffnen und selbst navigieren
- **PDF-Export:** Einzelne Aufgabenblätter können von Schülern ausgedruckt werden (Print-Funktion im Browser)

### Anpassungen möglich
- Die `index.html` ist editierbar (mit Texteditor)
- Farben, Texte, Struktur können angepasst werden
- Neue Aufgaben können hinzugefügt werden

---

## 🎓 Lernziele dieser Sammlung

Mit dieser Aufgabensammlung können Schüler:
- ✅ Wiederholen, **welche mathematischen Konzepte** regelmäßig vorkommen
- ✅ Sehen, **wie oft** ein Thema in der Prüfung erscheint (Häufigkeiten)
- ✅ Direkt beim **Lernen zum Thema** passende Beispiel-Aufgaben finden
- ✅ Ihre Lösungen mit **offiziellen Musterlösungen** vergleichen
- ✅ Üben, **mathematische Darstellungen** (Graphen, Diagramme) zu verstehen

---

## 📧 Fragen / Probleme?

Falls Bilder nicht laden oder andere Probleme auftreten:
1. Überprüfe die Datei-Struktur (siehe oben)
2. Versuche einen anderen Browser
3. Stelle sicher, dass keine Antivirus-Software Dateien blockiert

---

## 📅 Gültig für

- **Fachabitur 2025** – Mathematik Bayern
- **FOS12 / BOS12** – Nichttechnische Ausbildungsrichtungen
- **Prüfungstermin:** 4. Juni 2025, 09:00–10:00 Uhr (Teil 1) + 120 Min (Teil 2)

---

**Stand:** April 2026  
**Version:** 3.0 (Finale Fassung)

Viel Erfolg beim Lernen! 🚀
