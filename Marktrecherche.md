# Marktrecherche – Tools zur interaktiven Produktdarstellung im Web

## Ziel der Recherche
Herausfinden, welche vergleichbaren Tools oder Systeme es bereits gibt, wie sie funktionieren, welche Zielgruppen sie bedienen und wo das geplante Tool eine Lücke schließen kann.

---

## 1. Allgemeine Website-Builder mit Produktdarstellung

Diese Tools decken *auch* Produktpräsentationen ab, sind aber **nicht darauf spezialisiert**:

| Tool            | Beschreibung                                                                 | Relevanz |
|-----------------|------------------------------------------------------------------------------|----------|
| **Webflow**     | Komplettes visuelles Website-Baukastensystem mit CMS und Animationen.        | Sehr umfangreich, aber nicht modular exportierbar. Fokus liegt auf ganzen Seiten. |
| **Framer**      | Fokus auf Animation und dynamische Landingpages, kein spezifischer Produkt-Modul-Editor. | Eher Design-first, nicht auf einzelne Module fokussiert. |
| **Wix/Squarespace** | Einfach zu bedienen, aber stark eingeschränkt in Flexibilität und Einbindung. | Zu generisch, keine professionelle Modul-Integration. |

**Fazit:** Diese Tools lösen das Problem **nur auf Seitenebene**, nicht auf **Modul-Ebene zur Integration**.

---

## 2. Designsysteme / UI-Komponenten-Bibliotheken

Diese Lösungen helfen Teams bei der *systematischen Gestaltung*, aber nicht bei der *visuellen Zusammenstellung* von Produktmodulen:

| Tool              | Beschreibung                                                         | Relevanz |
|-------------------|----------------------------------------------------------------------|----------|
| **Storybook**     | Entwickler-Tool zur Darstellung und Dokumentation von Komponenten.    | Kein UI für Konfiguration, richtet sich an Entwickler:innen. |
| **Zeroheight**    | Styleguide-Tool für Teams (Verbindung zu Figma etc.).                 | Gut zur Dokumentation, aber keine visuelle Komposition. |
| **Chakra UI / Material UI** | React-basierte Component Libraries mit technischen Grundlagen. | Keine visuelle Oberfläche für Business-User. |

**Fazit:** Nützlich im Dev-Workflow, aber **nicht für Nicht-Entwickler:innen** gedacht und ohne visuelle Konfiguration.

---

## 3. Spezialisierte Tools für Produktvisualisierung

Einige Tools fokussieren sich auf die Darstellung einzelner Aspekte (z. B. 3D oder Konfiguratoren):

| Tool         | Beschreibung                                                    | Relevanz |
|--------------|------------------------------------------------------------------|----------|
| **Threekit** | 3D-/AR-Produktkonfigurator mit Backend-Management.               | Sehr komplex & teuer – eher Enterprise-Lösung. |
| **Zakeke**   | Produktkonfigurator (v. a. Print-on-Demand).                     | Geringe Flexibilität, primär für E-Commerce gedacht. |
| **Spline / Rive** | Tools für 3D/Animation, aber keine vollständige Produktmodul-Lösung. | Visual-first, aber nicht modular gedacht. |

**Fazit:** Diese Lösungen sind entweder zu komplex oder zu eng gefasst (z. B. nur 3D, nur E-Commerce).

---

## 4. Marktlücke / Positionierung des Projekts

Das geplante Tool schließt eine interessante Lücke zwischen generischen Page Buildern, technischen Komponentenbibliotheken und spezialisierten Konfiguratoren:

| Bereich                    | Bestehende Tools                     | Mein Tool                         |
|----------------------------|--------------------------------------|-----------------------------------|
| Ganze Website              | Webflow, Framer                      | nicht Fokus                    |
| Entwickler-Komponenten     | Storybook, Chakra UI                 | nicht visuell nutzbar          |
| Konfiguratoren             | Threekit, Zakeke                     | zu speziell                    |
| **Produktdarstellungs-Bausteine** | ** kaum vorhanden**              | Visuell konfigurierbare, CI-konforme Module für Agenturen/Webprojekte |

---

## 5. Fazit

Es existieren viele Tools rund um Webseiten, Designsysteme und Produktvisualisierung – aber kaum eins adressiert den konkreten Use Case:

> Ein **visuelles Webtool**, mit dem Teams **interaktive Produktmodule** für Websites gestalten, konfigurieren und als eigenständige Komponenten exportieren können – mit Fokus auf **Design, Wiederverwendbarkeit, CI-Konformität und Integration in bestehende Projekte**.

Diese Nische ist aktuell kaum besetzt – und bietet daher sowohl konzeptionell als auch wirtschaftlich viel Potenzial.

# Marktrecherche – Web-App zur interaktiven Planung von Wettkampfausrüstung für Ausdauersportler:innen

## 1. Existierende Tools & Apps (Packlisten / Checklisten für Wettkämpfe)

| Name                             | Plattform      | Beschreibung                                                   | Schwächen                                                       |
|----------------------------------|----------------|----------------------------------------------------------------|-----------------------------------------------------------------|
| RaceDay Checklist                | iOS / Android  | Simple App zum Erstellen von Packlisten für Triathlons         | Kein Fokus auf UX / visuelle Struktur, keine Web-Version       |
| TriChecklist                     | Android        | App mit vordefinierten Listen für Schwimmen, Rad, Lauf         | Veraltet, eingeschränkte Anpassung, rein textbasiert           |
| Packr                            | iOS / Android  | Allgemeine Reise-Packlisten-App mit Sportkategorien            | Kein sportartspezifischer Fokus, keine Wettkampfstruktur       |
| Triathlon Race Checklist by TZero| PDF / Vorlage  | Manuelle Checkliste zum Ausdrucken                             | Nicht interaktiv, nicht personalisierbar                       |
| Strava Blog „Ultimate Triathlon Checklist“ | Content Piece | Textbasierte Tipps ohne Tool-Funktion                      | Keine App-Funktion, rein redaktionell                          |

---

## 2. Webbasierte Tools (vergleichbare Features, aber kein direkter Wettbewerb)

| Tool                     | Beschreibung                                                            | Relevanz                                                   |
|--------------------------|-------------------------------------------------------------------------|-------------------------------------------------------------|
| Notion / Trello Templates| Einige Sportler:innen nutzen DIY-Vorlagen in Productivity-Tools         | Nicht sportartspezifisch, nicht visuell, nicht mobil-optimiert |
| TrainingPeaks / FinalSurge| Fokus auf Trainingsplanung, keine Packlisten                           | Andere Zielsetzung, hohes Setup, keine Packhilfe           |
| GearTracker / KitLog     | Webtools zur Verwaltung von Ausrüstung (kein Packprozess)               | Technisch nah, aber Use Case völlig anders                 |

---

## 3. Lücken am Markt

- Keine visuelle, interaktive Lösung für Ausrüstungsplanung  
- Bestehende Tools sind textbasiert, veraltet oder nicht auf Wettkampf-Abläufe abgestimmt  
- Webbasierte, responsiv designte Lösungen speziell für Triathlon oder Ausdauer sind nicht auffindbar  
- Personalisierbare Vorlagen, Export- und Sharing-Funktionen fehlen  
- UX-Elemente wie Microinteractions oder visuelles Feedback sind nicht integriert  

---

## 4. Mein Tool – Positionierung

| Merkmal                        | Bestehende Tools              | Mein Tool                                  |
|-------------------------------|-------------------------------|------------------------------------------------|
| Plattform                     | App-only oder PDF             | Web-App, responsive                            |
| Personalisierung              | Teilweise / limitiert         | Vollständig (eventtypbasiert)                  |
| Visuelle Struktur             | Keine / minimal               | Fokuspunkt                                     |
| Interaktivität                | Gering                        | Hoch (Drag & Drop, Micro UX)                   |
| Zielgruppe                    | allgemein oder Einzeldisziplin| speziell Ausdauersport / Triathlon             |
| Export & Sharing              | Selten                        | Kernfunktion                                   |
| Erweiterbarkeit (Teams, Coaches)| Nein                         | Optional gegeben                               |

---

## 5. Fazit

Die bestehende Tool-Landschaft bietet keine moderne, visuell fokussierte Lösung zur strukturierten Planung von Wettkampfausrüstung.  
**Mein Tool** schließt diese Lücke mit einer UX- und komponentenzentrierten Web-App, die sowohl funktional als auch emotional die Bedürfnisse von Ausdauersportler:innen anspricht – vor, während und nach dem Wettkampf.

# Marktrecherche: TriChecklist.com

[TriChecklist.com](https://trichecklist.com) ist ein spezialisiertes Online-Tool zur Erstellung von Packlisten für Triathlon-Wettkämpfe. Die Website führt Nutzer:innen durch einen schrittweisen Prozess, in dem grundlegende Wettkampfparameter abgefragt werden, bevor am Ende eine personalisierte Liste ausgegeben wird.

## Funktionsweise (Screenshots siehe unten)

1. **Distanz & Logistik**  
   Nutzer:innen wählen zunächst die Wettkampfdistanz (z. B. Sprint, Olympisch, Half, Full) sowie Reisetyp (z. B. Flugreise, Autofahrt) und Umkleide-Situation (eine oder mehrere Transition Zones).

2. **Ausrüstungsstil & Setup**  
   Im zweiten Schritt wird abgefragt, ob ein Einteiler oder Zweiteiler getragen wird, ob Radschuhe verwendet werden, sowie welcher Helmtyp genutzt wird.

3. **Detailgrad der Liste**  
   Es folgt die Entscheidung zwischen einer ausführlichen („detailed“) oder einer minimalistischen („streamlined“) Liste.

4. **Ergebnisliste**  
   Am Ende wird eine gegliederte Checkliste generiert (z. B. *Morning Items*, *Transition Area*, *Bike Case* etc.), die gespeichert oder ausgedruckt werden kann.

## Screenshots
1. Auswahl: Distanz, Reiseart, Wechselzonen 
<img width="853" alt="Screenshot 2025-04-23 at 13 20 22" src="https://github.com/user-attachments/assets/980b59ed-839e-40ee-aab6-6bb2ea57dbfb" />
 
2. Auswahl: Kleidung & Ausrüstung
<img width="847" alt="Screenshot 2025-04-23 at 13 20 31" src="https://github.com/user-attachments/assets/25ed031d-906f-4db4-9e59-cb173c3f1414" />
  
3. Auswahl: Detaillierungsgrad 
<img width="841" alt="Screenshot 2025-04-23 at 13 20 37" src="https://github.com/user-attachments/assets/94f79c14-b6d4-4019-a4cc-7be85eb0635a" />
 
4. Ergebnisliste mit Kategorien
<img width="1238" alt="Screenshot 2025-04-23 at 13 20 46" src="https://github.com/user-attachments/assets/63700651-1d44-4a77-9fec-a3ac9b8cee15" />

## Bewertung

| Kriterium                     | Bewertung                                              |
|------------------------------|--------------------------------------------------------|
| **Visuelle Interaktivität**  | Eingabeprozess schlicht, aber klar strukturiert       |
| **Drag & Drop / Modularität**| Nicht vorhanden – keine individuelle Listenbearbeitung |
| **Sportart-Abdeckung**       | Nur für Triathlon                                      |
| **UX/UI-Fokus**              | Funktional, aber nicht visuell oder animiert          |
| **Exportmöglichkeiten**      | Nur Speichern & Drucken, kein interaktives Teilen     |
| **Plattform**                | Web-basiert, responsiv                                 |

## Einschränkungen

- Keine Möglichkeit zur **individuellen Erweiterung** der Liste mit zusätzlichen Items  
- **Keine Visualisierung** oder Icons für Ausrüstungsgegenstände  
- **Kein komponentenbasiertes System** für Anpassungen oder Drag & Drop  
- Nicht geeignet für andere Sportarten wie Laufen oder Radsport alleine  
- Keine **Teambasierte Nutzung** oder geteilte Templates möglich

## Relevanz für das eigene Projekt

TriChecklist.com zeigt, dass ein klar strukturierter Abfrageprozess hilfreich sein kann, jedoch fehlt es an:
- **visueller und emotionaler Ansprache**
- **modularer Anpassbarkeit**
- **Wettkampf-übergreifender Nutzbarkeit**

Das geplante Tool kann sich durch genau diese Punkte differenzieren und durch ein stärker auf Interaktion, Wiederverwendbarkeit und visuelles Design fokussiertes System eine klar erkennbare Lücke schließen.

