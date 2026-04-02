# KI-Tools und digitale Lösungen für Umweltgutachten, Artenschutzprüfung und Landschaftsplanung

*Recherche-Stand: April 2026*

---

## Überblick

Der Einsatz von Künstlicher Intelligenz im Bereich Umweltgutachten, Artenschutz und Landschaftsplanung befindet sich in Deutschland in einem frühen, aber rasant wachsenden Stadium. Es gibt bereits eine Reihe praxisreifer Werkzeuge (insb. bei der Artenerkennung), während andere Bereiche – vor allem die automatisierte Gutachtenerstellung und KI-gestützte Regulatorik-Recherche – noch weitgehend im Forschungs- und Pilotbetrieb sind.

---

## 1. KI-gestützte Artenerkennung (Bild & Audio)

### Audio-Erkennung: Vögel

**BirdNET**
- Entwickelt von der TU Chemnitz und dem Cornell Lab of Ornithology (USA)
- Erkennt über 6.000 Vogelarten anhand von Audioaufnahmen via Deep Learning
- Kostenlose App und offene API; wird aktiv in wissenschaftlichen und planerischen Kontexten eingesetzt
- Direkter Bezug zur Artenschutzprüfung (saP): Automatisierung der Vogelarterfassung im Gelände
- Einsatz auch in stationären Biosensor-Netzen (Dauermonitoring) möglich
- Website: [birdnet.cornell.edu](https://birdnet.cornell.edu)

**DeepBirdDetect** (Forschungsprojekt, abgeschlossen 2025)
- Konsortium: Fraunhofer IEE, Universität Kassel, CAU Kiel, TU Chemnitz
- Fördermittel: ~2,2 Mio. € (BMUV-Programm „KI-Leuchttürme")
- Erkennt windkraft-sensible Vogelarten automatisch anhand von Geräuschen mit Deep Neural Networks
- Direkte Anwendung: Artenschutzrechtliche Prüfung bei Windkraftgenehmigungen (BNatSchG-Verbotstatbestände)
- Ziel: Schnellere, flächendeckendere Vogelerfassung mit weniger Personalaufwand

**BioIntAkt** (laufend, seit Mai 2025)
- Teil der Bundesfördermaßnahme BiodivKI (BMFTR via PtJ)
- Einsatz akustischer Sensoren zur Artenerfassung in der Fläche

### Bild-Erkennung: Pflanzen

**Flora Incognita**
- Entwickelt von der TU Ilmenau und dem iDiv (Deutsches Zentrum für integrative Biodiversitätsforschung)
- KI-gestützte Pflanzenerkennung per Foto (Smartphone-App)
- Kostenlos, open-access, wissenschaftlich validiert; sehr hohe Erkennungsgenauigkeit
- Unterstützt Citizen Science und professionelle Feldkartierungen
- Daten fließen in Forschungsdatenbanken ein
- Website: [floraincognita.de](https://floraincognita.de)

**iNaturalist / Seek**
- Internationale Citizen-Science-Plattform (California Academy of Sciences, National Geographic)
- Bildbasierte Artenbestimmung für Tiere, Pflanzen, Pilze per KI
- Weltweit über 200 Mio. Beobachtungen; Daten für Artenschutznachweise nutzbar
- „Seek"-App: Identifikation in Echtzeit ohne Datenspeicherung (datenschutzfreundlich)
- Einsatz in Deutschland weit verbreitet bei Gutachtern und Behörden

### Wildkamera-Auswertung

**Trapscan** (Fraunhofer IDMT × WWF)
- Entwickelt vom Fraunhofer-Institut für Digitale Medientechnologie (IDMT) in Kooperation mit WWF Deutschland
- Einsatz seit Januar 2026 in den Auenlandschaften der Mittleren Elbe (Wildkatzen-Monitoring)
- Analysiert automatisch tausende Videodaten aus Wildkameras; kartiert Sichtungen interaktiv
- Erkennt Bewegungsmuster und verbindet Sichtungen verschiedener Kamerastandorte
- Direkte Praxisanwendung: Effizienzgewinn bei Monitoring-Kampagnen für Artenschutzgutachten

### Fledermäuse / Ultraschall

- KI-gestützte Analyse von Fledermaus-Rufaufnahmen ist im Bereich Windkraftplanung etabliert
- Gängige Software: **BatClassify**, **Kaleidoscope** (Wildlife Acoustics), **BatIdent** (BfN-gefördert)
- Einsatz bei der saP für Windenergievorhaben zwingend erforderlich (Gondelmonitoring)

---

## 2. KI für Umweltverträglichkeitsprüfungen (UVP) und Gutachtenerstellung

### Aktueller Stand: Frühe Entwicklungsphase

Der Bereich KI-gestützte UVP-Gutachtenerstellung ist in Deutschland noch nicht produktiv erschlossen. Die Umweltministerkonferenz (UMK) hat 2024 in einem Arbeitsbericht explizit das Potenzial von KI für die UVP-Verfahren analysiert:

**KI als UVP-Assistent (UMK-Bericht 2024)**
- KI kann automatisiert Entwürfe der „zusammenfassenden Darstellung" in UVP-Verfahren generieren
- Grundlage: UVP-Bericht + Behördenstellungnahmen + Antragsunterlagen
- Status: konzeptionell, noch keine breite Praxisanwendung

**e-UVP (Digitalisierung der UVP-Portale)**
- Einführung digitaler Plattformen für UVP-Verfahren geplant / teilweise im Rollout
- Ziel: Beschleunigung der Verfahren und mehr Transparenz
- Noch kein KI-Einsatz bei der inhaltlichen Prüfung

**Umweltbundesamt KI-Lab (seit 2023)**
- „Anwendungslabor für Künstliche Intelligenz und Big Data" am UBA
- Teil der Umweltpolitischen Digitalagenda des BMUV (5-Punkte-Programm KI für Umwelt und Klima)
- Entwickelt konkrete KI-Anwendungen für behördliche Aufgaben: Artenschutz, Kreislaufwirtschaft, Klimawandelanpassung
- Finanziert 2021–2025 aus Konjunktur- und Zukunftspaket
- Fokus bisher: Behördenanwendungen, nicht externe Gutachter

### Marktlücke: Keine etablierten KI-Tools für private Gutachter

Für die eigentliche Gutachtenerstellung (saP, LBP, UVP-Bericht) durch Planungsbüros gibt es aktuell **keine marktreife Softwarelösung** mit KI-Unterstützung in Deutschland. Lücke zwischen:
- Arterfassungstools (gut ausgebaut, s.o.)
- Fertigem Gutachten (noch vollständig manuell)

---

## 3. GIS- und Fernerkundungs-KI

### Satellitendaten

**Copernicus / Sentinel (EU-Programm)**
- Freie Erdbeobachtungsdaten (ESA) für ganz Europa; für Deutschland via CODE-DE verfügbar
- Sentinel-2: Hochauflösende Multispektral-Bilder, Basis für Vegetationskartierungen, NDVI-Analysen
- Einsatz in Deutschland: Habitatkartierung, FFH-Lebensraumtyp-Monitoring, Grünlanderfassung
- ML-Modelle ermöglichen automatische Klassifikation von Landbedeckung und Biotoptypen

**Planet Labs**
- Kommerzielle Anbieter (USA) mit täglicher Abdeckung in sehr hoher Auflösung (3-5 m)
- Für Monitoring von Eingriffsgebieten und Bauvorhaben in Echtzeit nutzbar
- Preislich für Gutachter noch oft zu hoch; aber zunehmend in Forschungsprojekten

**GEBIKI** (BiodivKI-Forschungsprojekt, seit Mai 2025)
- Kombination von Genomdaten mit Fernerkundungsdaten zur effizienten Erfassung biologischer Vielfalt
- Gefördertes Forschungsprojekt im Rahmen von BiodivKI (BMFTR)

**Bio-O-Ton** (BiodivKI-Forschungsprojekt)
- Verbindet akustische Tonaufnahmen aus Citizen Science mit Satellitendaten zur Biotopbewertung

### GIS-Plattformen mit KI-Komponenten

**Esri ArcGIS (Esri Deutschland GmbH)**
- Marktführendes GIS-System, in deutschen Behörden und Planungsbüros weit verbreitet
- ArcGIS Pro: Bildanalyse-Tools, Machine-Learning-Integration (u.a. für Drohnenbilder)
- Kooperation mit Quantum Systems (München) für Drohnen-GIS-Workflows dokumentiert
- ArcGIS Image Analyst: Automatische Klassifikation von Luftbild- und Satellitendaten

**QGIS + Python/ML-Erweiterungen**
- Open-Source-GIS; KI-Integration über Python-Plugins möglich (TensorFlow, PyTorch)
- In Forschung und kleinen Büros verbreitet; keine fertige Umwelt-KI out-of-the-box

**FlyPix AI**
- KI-gestützte Drohnenvermessungssoftware (Cloud-Plattform)
- Automatische Objekterkennung und Kartierung aus Drohnenbildern
- Anwendungsbereich: Monitoring von Eingriffsflächen, Vegetationskartierung

**Svarmi**
- Geospatial-Analytics-Dienstleister (Island/EU)
- Verarbeitung von Drohnenbildern, Satellitendaten, Feldbeobachtungen mit KI
- 13+ Jahre wissenschaftliche Expertise; Einsatz auch in Naturschutzprojekten

---

## 4. LLM-basierte Lösungen für Regulatorik-Recherche im Umweltrecht

### Aktueller Stand: Kaum spezialisierte Lösungen

Für das spezifische Feld Naturschutz- und Umweltrecht (BNatSchG, FFH-RL, BauGB, UVPG) gibt es **keine marktreife, spezialisierte LLM-Lösung** auf dem deutschen Markt.

**Verfügbare allgemeine Legal-Tech-Tools mit LLM:**
- **Luminance** (UK, auch in Deutschland): Legal Pre-Trained Transformer (LPT) auf 150+ Mio. Rechtsdokumenten trainiert; v.a. Vertragsanalyse, nicht spezifisch Umweltrecht
- **Lexis+ AI / Westlaw Precision** (USA-dominiert): Keine spezifische Ausrichtung auf deutsches Naturschutzrecht
- **ChatGPT/Claude mit Retrieval**: Kann manuell als Recherche-Assistent für Normen und Rechtsprechung verwendet werden, aber ohne spezifisches Fach-Training

**Potenzial für Marktlücke:**
Ein LLM-Tool speziell für:
- BNatSchG-Verbotstatbestände (§§ 44, 45)
- FFH-Verträglichkeitsprüfung (FFH-VP)
- Landesrecht (NatSchG der Länder, LAG-Papiere)
- aktuelle Rechtsprechung (BVerwG, OVG zu Windkraft/Artenschutz)

...wäre eine **klare Marktlücke** im deutschen Planungsmarkt.

---

## 5. Datenbanken und Plattformen

### Bundesebene

| Plattform | Betreiber | Inhalt |
|-----------|-----------|--------|
| **FloraWeb** | BfN | 4.000+ Farn-/Blütenpflanzen: Verbreitung, Gefährdung, Ökologie, Fotos (neu aufgelegt 2024) |
| **FaunaEuropa / Fauna-BRD** | BfN | Tierarten-Datenbank |
| **BfN Karten & Daten** | BfN | FFH-Gebiete, Schutzgebiete, Biotopkartierungen |
| **Artdaten.de** | BfN | Rote Listen, Artenporträts, Gefährdungsstatus |

### Länderebene (föderales System!)

| Bundesland | System | Inhalt |
|------------|--------|--------|
| **NRW** | **LINFOS** (Landschaftsinformationssammlung NRW) | Biotoptypen, Fundortkataster, Schutzgebiete, planungsrelevante Arten |
| **Bayern** | **ASK** (Artenschutzkartierung) | Faunistische Daten, landesweite Erfassung |
| **Baden-Württemberg** | **LUBW-Daten** | Kartierdaten, Lebensräume, Arten |
| **Hessen** | **NATUREG** | Naturschutzregister mit Arten- und Biotopkartierungen |
| **Brandenburg** | **OSIRIS** / LfU-Daten | Artdaten Fledermäuse, Vögel, Pflanzen |

**Wichtig:** Die Länderdatenbanken sind untereinander nicht kompatibel. Es gibt kein nationales, einheitliches Fachinformationssystem. Das ist ein zentrales Digitalisierungsproblem für länderübergreifende Projekte.

### Citizen-Science-Plattformen mit Planungsrelevanz

| Plattform | Fokus | Datenverfügbarkeit |
|-----------|-------|-------------------|
| **ornitho.de** | Vögel (Deutschland) | Professionell + Citizen Science; Behörden nutzen Daten |
| **iNaturalist** | Alle Artengruppen | Offen, international; Exportfunktion für Nachweise |
| **GBIF** (Global Biodiversity Information Facility) | Alle Artengruppen | Aggregator; enthält auch deutsche Daten; kostenfrei via API |

---

## 6. Konkrete Anbieter und Produkte auf dem deutschen Markt

### KI-Spezialisten im Umwelt-/Naturschutzsektor

| Anbieter | Produkt/Dienstleistung | Relevanz |
|----------|----------------------|----------|
| **Fraunhofer IDMT** (Ilmenau) | Trapscan (Wildkamera-KI), Bioakustik | Hoch – aktiver FuE-Partner |
| **Fraunhofer IEE** (Kassel) | DeepBirdDetect, Energiewende + Artenschutz | Hoch – Windkraft-Artenschutz |
| **Esri Deutschland** | ArcGIS mit KI-Bildanalyse | Hoch – Standardwerkzeug Behörden |
| **Quantum Systems** (München) | Drohnen + ArcGIS-Integration | Mittel – Umweltzustandsanalyse |
| **FlyPix AI** | KI-Drohnensoftware | Mittel – Vegetationskartierung |

### Etablierte Gutachter/Planungsbüros mit digitaler Kompetenz

- **Natur+Text GmbH** (Brandenburg): Artenschutzgutachten, digitale Kartiertools
- **Die Grünstifter** (Baden-Württemberg): Artenschutzgutachten, Ökopunkte-Vermittlung
- Zahlreiche kleinere Büros nutzen GIS + App-basierte Erfassung (z.B. Avenza Maps, Collector for ArcGIS)

### Software für Feldkartierung

| Tool | Einsatz |
|------|---------|
| **Avenza Maps** | GPS-Kartierung im Gelände (Shapefile-Import) |
| **Field Maps / Collector (ArcGIS)** | Strukturierte Geländeerfassung, Foto-Dokumentation |
| **QField (QGIS für mobile)** | Open-Source-Alternative, weit verbreitet |
| **Merlin Bird ID** (Cornell Lab) | Ergänzend zu BirdNET: Vogelbestimmung |

---

## 7. Forschungsprojekte und Pilotvorhaben

### Förderprogramm: KI-Leuchttürme für Umwelt, Klima, Natur und Ressourcen (BMUV/BMUKN)

- **Laufzeit:** Seit 2019, drei Förderrunden
- **Fördervolumen:** ~70 Mio. € für 53 Projekte (Runden 1+2); Runde 3 (2024): 13,3 Mio. €
- **Fokus Runde 3:** Natürlicher Klimaschutz, Biodiversitätserfassung, Ökosystemschutz
- Verwaltung: Zukunft-Umwelt-Gesellschaft (ZUG) gGmbH
- Relevante Projekte:
  - **DeepBirdDetect**: Vogelartenerfassung bei Windkraft (abgeschlossen 2025)
  - Mehrere Projekte zu Habitatkartierung via Satellit und KI

### Förderprogramm: BiodivKI (BMFTR via PtJ)

- **Hauptphase seit Mai 2025** – 9 interdisziplinäre Konsortien
- Transdisziplinärer Ansatz: Ökologie + Informatik + Naturschutzpraxis
- Relevante Projekte für Planungspraxis:
  - **AI4WildLIVE**: Analyseportal für Monitoring-Daten (Citizen Science + Sensorik)
  - **BioIntAkt**: Akustische Arterfassung
  - **Bio-O-Ton**: Akustik + Satellitendaten → Biotopbewertung
  - **GEBIKI**: Genomdaten + Fernerkundung
  - **LEPMON**: KI-Kamerafallen für Nachtfalter
  - **KICS-Zert**: KI-gestützte Wirksamkeitsprüfung von Biodiversitätsprojekten

### BMBF Förderaufruf: „Methoden der KI als Instrument der Biodiversitätsforschung" (2023)

- Mehrere Forschungsverbünde gefördert
- Fokus: Neue KI-Methoden für Biodiversitätserfassung und -modellierung
- Teil der FONA-Strategie (Lebensräume und natürliche Ressourcen)

### Umweltbundesamt KI-Lab (seit Oktober 2023)

- Experimentierraum für Behörden des BMUV-Ressorts
- Konkrete Anwendungsentwicklung für behördliche Aufgaben
- Themen u.a.: Artenschutz, Kreislaufwirtschaft, Klimawandelanpassung, Strahlenschutz

### WWF × Fraunhofer IDMT: Trapscan-Pilotprojekt (2026)

- Laufendes Praxis-Pilotprojekt: Wildkatzen-Monitoring an der Mittleren Elbe
- Automatische Auswertung von 12 Wildkameras via KI; interaktive Kartierung
- Ergebnis: Signifikant beschleunigtes Monitoring, neue Erkenntnisse zu Reviernutzung

---

## Synthesebewertung: Reifegrad der Lösungen

| Bereich | Reifegrad | Marktbereitschaft |
|---------|-----------|------------------|
| Vogelstimmen-KI (BirdNET) | ⭐⭐⭐⭐⭐ Ausgereift | Sofort einsetzbar |
| Pflanzenerkennung (Flora Incognita) | ⭐⭐⭐⭐ Gut | Sofort einsetzbar |
| Wildkamera-Auswertung (Trapscan) | ⭐⭐⭐ Pilotreif | Projektweise verfügbar |
| GIS + Satellitenauswertung (Sentinel/ArcGIS) | ⭐⭐⭐⭐ Gut | Mit Fachkenntnissen nutzbar |
| Drohnen-KI (FlyPix, ArcGIS) | ⭐⭐⭐ Pilotreif | Wächst |
| UVP-Gutachten-Automatisierung | ⭐⭐ Früh | Noch nicht marktreif |
| LLM für Umweltrecht | ⭐ Sehr früh | **Marktlücke** |
| Länder-Artendatenbanken (LINFOS etc.) | ⭐⭐⭐⭐ Gut | Verfügbar, aber fragmentiert |

---

## Handlungsempfehlungen / Relevanz für Produktentwicklung

1. **Artenerkennung als Commodity**: BirdNET, Flora Incognita und iNaturalist sind bereits reife, kostenfreie Tools. Kein sinnvoller Aufbau eigener Erkennungs-KI – stattdessen **Integration via API**.

2. **Die eigentliche Lücke liegt zwischen Erfassung und Gutachten**: Niemand überbrückt heute automatisiert den Weg von Artfund-Rohdaten → strukturierter Erfassungsdokumentation → saP-Gutachten-Entwurf.

3. **Regulatorik-Recherche**: Kein einziges deutsches Produkt adressiert die tägliche Arbeit von Umweltgutachtern mit Naturschutzrecht, aktueller Rechtsprechung, LAG-VSW-Papieren etc. per LLM.

4. **Datenfragmentierung**: 16 unterschiedliche Länderdatenbanken ohne einheitliche API → Aggregator-Funktion hat potenziellen Mehrwert.

5. **Behördliche Seite gut abgedeckt** (UBA KI-Lab, KI-Leuchttürme) – **private Gutachter/Planungsbüros sind unterversorgt**.

---

*Quellen: mind-verse.de, ptj.de, z-u-g.org, bfn.de, umweltbundesamt.de, wwf.de, fraunhofer.de, idmt.fraunhofer.de, esri.de, floraincognita.de, birdnet.cornell.edu, bmbf.de/fona*
