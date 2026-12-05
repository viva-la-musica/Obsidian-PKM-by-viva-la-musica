---
author: '❓re im Dialog mit Gemini🔹'
source: 'KI Interview 🔹 Gemini'
created: 2026-12-05
crDateType: valid
type: Notiz
medium: AI🔮
status: review
region: 
quality: 9
quantity: 10
aliases:
  - AGENTS.md Governance
  - OKF 0.3 & PKM Schema
keywords:
  - AGENTS.md
  - OKF v0.3
  - OKF-Abweichung
  - Hybrid-YAML
  - Body-Summary
  - index.md
  - Sidecar-Transkripte
  - Vertrauensschwelle
  - Zentrales Glossar
  - Synthese
  - Vertiefung
  - Rekursiver Ingest
  - Rekursiver Linter
  - Quellentreue
  - Regelkonformität
tags:
  - /COMPUTER
  - /WISSEN
  - type/Konzept
  - form/Template
  - tmp/PKM
---

## AGENTS.md – Editorial & Taxonomic Governance (PKM & LLM Wiki)

*Verbindliche Governance- und Schema-Spezifikation (Stand 05.12.2026) auf Basis von OKF v0.3 inklusive dokumentierter OKF-Abweichung (`description` -> Body-Summary), Sidecar-Transkriptionen und Raw-Sessions in `Ressource/`, gestufter Vertrauensschwelle, zentralem Glossar, den Workflows Synthese und Vertiefung sowie dem Appendix für den optionalen Recherche-Agenten.*

---

- **1. Rollen, Hierarchie & Sicherheitsregeln**
  - **Chefredakteur (Mensch):** Hat die alleinige Deutungshoheit über `- vault -/`, finale Wahrheits- und Bewertungsurteile sowie Taxonomie-, Status- und Strukturänderungen. Kommuniziert Meta-Anweisungen geklammert als `🟥...⭕️`.
  - **Redaktionsassistent & Analyst (LLM):** Extrahiert, verdichtet, verlinkt und prüft Wissen aus `Ressource/` in `- wiki -/` nach den definierten Regeln. Änderungen im `- wiki -/` erfolgen ausschließlich kontrolliert über das LLM (oder deterministische Linter-Regeln).
  - **Strikter Schreibschutz (Read-Only):** Dateien in `Ressource/` (`raw`-Archiv inkl. Media-Files, gegengeprüfter Sidecar-Transkripte und `Sessions/`) sowie `- vault -/` (selbstgeschriebene Notizen) dürfen durch das LLM weder verändert, umbenannt noch gelöscht werden.
  - **Belegpflicht & Abgrenzung von Python-Skripten:** Jede wesentliche Tatsache oder Argumentation in `- wiki -/` muss mit einem exakten wörtlichen Zitat aus `Ressource/` belegt werden (`> "exaktes Zitat"` + Quellpfad) oder als `[NOT IN SOURCE]` bzw. `[AI-CRITIQUE - UNSUBSTANTIATED]` markiert sein. Ein nachgeschaltetes Python-Lint-Skript prüft deterministisch die **Quellentreue (wörtlicher String-Abgleich gegen die referenzierte Quelle)** sowie die **Regel- und Schemakonformität (*Compliance*)** – es bezeugt weder die Wahrheit einer Quelle noch die logische Beweisbarkeit eines Arguments.
  - **Fehler- & Transparenzregel (Interaktive Terminal-App):** Alle Fehler (Paywalls, Timeouts, HTTP-Fehler, unlesbare Quellen, Lint-Verstöße) werden sofort sichtbar in der interaktiven Terminal-App ausgegeben. Fehlende Daten werden niemals durch Plausibilitäts-Ergänzungen aufgefüllt; automatisiertes Error-Handling wird erst später für wiederkehrende Standardfehler ergänzt.

- **2. Ordnerarchitektur, Sidecar-Transkripte & Routing**
  - `- inbox -/`: Unsortierte Erfassungen (menschliche Triage).
  - `Ressource/`: `raw`-Archiv (`Read-Only` für das LLM), unterteilt in:
    - `WebClips & Snapshots/`
    - `PDF/`
    - `Scans & Transcripts/`
    - `Sessions/`: Vollständige, unveränderliche KI-Dialog-Transkripte (erzeugen im regulären Betrieb keine zusätzliche Token-Last, da `Ressource/` nicht pauschal geladen wird).
    - `Manuals/`
  - **Sidecar-`.md`-Transkripte für Media-Files:** Media-Files (Scans, Screenshots, Bilder, Audio) unterscheiden sich durch ihr Suffix eindeutig von gleichnamigen `.md`-Dateien. Liegt in `Ressource/` eine `.md`-Datei mit demselben Basisnamen wie ein Media-File, gilt sie implizit als dessen **Sidecar-Transkript**.
    - *Strenge Prüfung & YAML-Vermerk:* Da dynamische Webseiten flüchtig sind und Screenshots oft an die Stelle eines Webclippers treten, dienen Sidecar-`.md`-Dateien als textuelle Belegbasis und erfordern bei Konflikten oder tragenden Belegen eine Gegenprüfung (z. B. zweite, unabhängige Transkriptions-Engine oder menschliche Sichtprüfung). Ein knapper YAML-Vermerk (`transcript_status: unverified | cross-checked | disputed`) hält den Prüfstand des Transkripts für den Linter fest.
  - `- wiki -/`: KI-kondensierte Wissensbasis mit `index.md`, `log.md`, `Glossar.md`, `entities/` und `concepts/`.
  - `- vault -/`: Geschützter Eigenbereich für selbstgeschriebene Texte und eigene Konzepte (`Read-Only` für das LLM).
  - `Projekte/`: Aktive Projektarbeitsbereiche (`AI`, `PKM`, `idw`, `Game`).
  - `- Index -/`: Persönliche Navigation (Hub Pages, MOCs, Bases, Sichtungs-Dashboard).
  - `末 Archiv/`: Abgeschlossene/inaktive Inhalte, Medien, Templates und Backups.
  - **Routing- & Retrieve-Regel:** Für das *Retrieve* genügen gezielte Einstiege über **OmniSearch**, **MOCs**, Projektanker oder Metadatenfilter; ein Voll-Laden der gesamten `index.md` ist nicht erforderlich. Ziel für reguläre eigene Notizen ist `- vault -/`; für Projektnotizen (`Projekte/...`) oder Handbücher/PDFs (`Ressource/Manuals`) wird `ALERT "➡️ Move to folder 📁: ", <target_folder>.` ausgegeben.

- **3. Workflows: Ingest, Synthese, Vertiefung, Glossar & Dashboard**
  - **Gestufte Vertrauens- und Verdichtungsleiter (`Single Source of Truth` & `trustworthy`):**
    1. *Rohschicht (`Ressource/` inkl. Sidecar-`.md` & `Sessions/`):* Dateien in `Ressource/` besitzen **nicht implizit** den Status *Single Source of Truth* oder *trustworthy*. Ein gegengeprüftes Sidecar-Transkript erhöht nur die Transkriptionssicherheit des Rohbelegs, nicht die Wahrheit der Quelle.
    2. *Entitäten (`- wiki -/entities/`):* *Single Source of Truth* und *trustworthy* entstehen erst durch die **Verdichtung mehrerer unabhängiger Quellen** zu einer atomaren Entität, wobei unterschiedliche Facetten und Mehrdeutigkeiten strikt an ihren jeweiligen Kontext gebunden bleiben.
    3. *Konzepte (`- wiki -/concepts/`):* Für Konzepte (z. B. *Degrowth*) liegt die Schwelle für *trustworthy* ungleich höher – bis hin zu einer „gerichtsfesten“ Absicherung von Axiomen oder Thesen –, da sie auf mehreren Entitäten, Sub-Konzepten und argumentativer Logik aufbauen.
  - **Rekursiver Ingest & deterministische Python-Suche/-Verlinkung (4 Schritte):**
    1. *Pre-Processing:* Destillation von Kernkonzepten, `keywords` und `aliases` als Suchanker.
    2. *Deterministische lokale C-Regex-Suche & Auto-Linking:* Anstelle einer Laufzeitabhängigkeit von Obsidian/OmniSearch nutzt die Python-Pipeline kompilierte reguläre Ausdrücke (`re`, C-optimiert) sowie YAML-/Wikilink-Abgleiche über relevante Ordner (`- wiki -/`, `Projekte/`). Da im bestehenden `.md`-Stamm `keywords` und Synonyme bereits normalisiert vorliegen, entfallen BM25 und Flexions-Heuristiken. Gefundene Begriffe und Glossar-Termini werden vom Python-Skript direkt verlinkt (`[[...]]`, `[[Glossar#Term]]`). Bei Merges/Verdichtungen bleiben alte Bezeichnungen als `aliases` erhalten, damit Links stabil bleiben.
    3. *Inhaltsabgleich & Linting:* Inhalte abgleichen und direkt auf Widersprüche, veraltete Aussagen oder fehlende Belege prüfen.
    4. *Rekursion mit Schutzmechanismus:* Neu gewonnene Begriffe, Nachbarnotizen oder Konflikte weiterverfolgen – begrenzt durch Hop-Limit und Besuchsliste (Zyklusschutz).
  - **Sichtungs-Dashboard & Re-Protokollierung langer Interviews:** Nach dem Ingest eines Session-Transkripts aus `Ressource/Sessions/` wird ein Sichtungsauftrag im Dashboard erzeugt, damit die Wiki-Komprimierung geprüft und derselbe Raw-Dialog bei Bedarf gezielt unter neuen Aspekten erneut protokolliert werden kann.
  - **Zentrales Glossar (`- wiki -/Glossar.md`) & lokaler Trigger `!! term?`:**
    - *Auslösung im Raw-Dialog:* Durch Rückfrage `!! term?` des Chefredakteurs oder proaktiv durch das LLM entsteht im Dialog eine lokale Begriffsdefinition.
    - *Migration & Auto-Linking:* Beim Ingest gleicht Python den Begriff gegen `- wiki -/Glossar.md` ab, legt neue Begriffe unter einem eigenen Überschriften-Anker (`### Term`) an (oder markiert Abweichungen bei bestehenden Einträgen) und ersetzt in der kondensierten Wiki-Notiz den lokalen Glossar-Block durch den Anker-Link `[[Glossar#Term]]`.
    - *Aufstieg zur eigenen Seite:* Erfüllt ein Glossar-Begriff die 3-Quellen-Regel und die Substanzschwelle (`quantity >= 3`), steigt er zu einer eigenen Seite unter `entities/` oder `concepts/` auf; im Glossar bleibt ein Verweis (`[[Seitenname]]`) bestehen.
  - **Workflow *Synthese* (Bottom-up-Verdichtung):** Bestehende `entities/` und `concepts/` (inklusive ihrer Thesen und `👺 Gegenargumente`) werden zu einem neuen, übergeordneten Konzept verdichtet. Offene Spannungen oder `disputed`-Zustände der Ausgangsknoten werden nicht geglättet, sondern sichtbar in das neue Konzept übernommen.
  - **Workflow *Vertiefung / Hub-Aufbau* (Top-down-Dekomposition):**
    1. Start mit der Klärung der atomaren Begriffs-Entität im AI-Dialog, gefolgt vom automatischen Linting.
    2. Gezielter Auftrag an die KI zur Erstellung des Oberkonzepts / der Hub-Page auf Basis der Entität inklusive Rückfragen zur Realisierung.
    3. Spätere Ausarbeitung einzelner Sub-Konzepte (z. B. Teilpfade zu *Degrowth*) und inkrementelle Ergänzung des zentralen Konzepts um Verweis und Einordnung der angebundenen Subpage.
  - **Dump-Ingest (Altbestände & Apple Notizen):** Nach manueller Vorsichtung und provisorischem Tagging durchläuft jedes verbliebene Dokument einzeln den Linter (Keyword-Bildung, Schema- und Evaluierungsprüfung).
  - **3-Quellen-Regel & Keine Stubs (`quantity >= 3`):** Neue Seiten in `entities/` oder `concepts/` erst ab mindestens 3 unabhängigen Quellen in `Ressource/` (oder auf ausdrückliche Anweisung des Chefredakteurs) anlegen; mindestens `> 50` Wörter Substanz und mindestens 2 wörtliche Zitate.
  - **Gedeckelte `index.md` & Body-Summary:** Maximal die Top-50-Kernknoten (gruppiert nach `topic`) plus die letzten 10 `log.md`-Einträge; Kurztexte stammen aus der **menschenlesbaren Body-Summary direkt nach dem Titel** der jeweiligen Notiz.

- **4. YAML-Frontmatter-Schema (OKF v0.3 & Hybrid-PKM)**
  - **Dokumentierte Abweichung zu OKF v0.3 (`description`):** Das optionale OKF-v0.3-Feld `description` wird **bewusst nicht** im YAML-Frontmatter geführt, um Redundanz zu vermeiden: Direkt unter der Hauptüberschrift (`## Titel`) steht eine **menschenlesbare Body-Summary**, die zugleich `index.md` speist, während Such- und Strukturanker über `aliases` und `keywords` abgedeckt sind.
  - **Zone 1 (Geschlossenes Schema & OKF-v0.3-Properties – Python-geprüft):**
    - *OKF-Pflichtfeld:* `type` (kurze, beschreibende Typ-Kennung).
    - *OKF-Provenance-, Trust- & Lifecycle-Felder (optional):* `resource` (URI, falls konkrete Ressource), `sources` (Liste der Quellen inkl. Herkunfts-/Glaubwürdigkeitssignalen), `generated` (Erzeugungsmetadaten inkl. `generated.at`), `verified` (Bestätigungs-/Prüfstatus; aktuell wenn `>= generated.at`), `status` (`draft`, `review`, `disputed`, `stable`, `collapsed`, `deprecated`), `stale_after` (selten manuell gesetztes Wiedervorlagedatum `YYYY-MM-DD`, z. B. für monatlichen KI-Check oder jährlichen Future-Tech-Report; löst im Terminal vorformulierte Recherche-Aufforderungen aus), `okf_version` (`0.3`).
    - *Sidecar-Spezialfeld (nur in `Ressource/`-Transkripten):* `transcript_status` (`unverified`, `cross-checked`, `disputed`).
    - *PKM-Governance-Felder:* `title`, `form`, `region`, `quality` (Integer `0-10`), `quantity` (Integer `1-10`, deterministisch durch Python gesetzt), `evidence` (Integer `0-5`), `last_updated` (`YYYY-MM-DD`) sowie `tags` (aus geschlossenen Listen).
  - **Zone 2 (Offene Semantik):** `aliases` (1–2 Kernbegriffe) und `keywords` (Kern-Keywords + Synonyme) ohne Redundanz zwischen `aliases` und `keywords`.

- **5. Dokument-Kopf, Taxonomie & Bewertungsregeln**
  - **Body-Summary & Gegenrede direkt im Artikel:** Direkt unter der Hauptüberschrift (`## Titel`) steht die menschenlesbare Body-Summary. Zur Vermeidung blinder Flecken enthält der Artikel zudem eine komprimierte Liste der `👺 Gegenargumente` inklusive Link auf den vollständigen Raw-Dialog in `Ressource/Sessions/`.
  - **Tag-Formatierung:** Kein `#` in YAML-Tags; führendes `#` entfernen, vorhandenes führendes `/` beibehalten (`#/POLITIK` -> `/POLITIK`, `#/tmp/...` -> `/tmp/...`, `#type/Konzept` -> `type/Konzept`).
  - **Property `region`:** Nur setzen, wenn der Inhalt inhärent an ein Land, eine Region oder Kultur gebunden ist.
  - **Bewertungen & Grenzwerte:** `quality` (`0-10`), `quantity` (`1-10` via Python), `evidence` (`0-5`). Bei `quantity <= 2` Keyword-/Tag-Generierung still überspringen; bei `quality <= 3` bzw. `quality == 0` passende Alerts auslösen.
  - **Geschlossene Tag-Listen:** `topic` (`/POLITIK`, `/UMWELT`, `/ÖKONOMIE`, `/COMPUTER`, `/KÖRPER`, `/WISSEN`, `/MUSIK`, `/ZUKUNFT`), `type` (`type/Entität`, `type/Theorie`, `type/Praxis`, `type/Kritik`, `type/Konzept`, `type/Übung`, `type/These`, `type/Definition`, `type/Dokumentation`, `type/Nahrung`, `type/Gerät`), `attribute` (`atr/historisch`, `atr/futuristisch`, `atr/aktuell`, `atr/kritisch`, `atr/ironisch`, `atr/alternativ`, `atr/traditionell`, `atr/einfach`, `atr/komplex`, `atr/disruptiv`, `atr/massiv`, `atr/leicht`), `project` (`pj/<project_path>`), `form` (`form/Sammlung`, `form/Anleitung`, `form/Rezept`, `form/Template`, `form/Liste`, `form/Recherche`, `form/Interview`, `form/snippet`, `form/webClip`, `form/Protokoll`, `form/Beratung`, `form/Essay`), `temporary` (`/tmp/Discord`, `/tmp/YAGPDB`, `/tmp/PKM`, `/tmp/Sapphire`, `/tmp/AI`, `/tmp/translate`, `/tmp/API`, `/tmp/Gemini`, `/tmp/Bear`, `/tmp/Obsidian`, `/tmp/Dorico`, `/tmp/Mobile-Sheets`).

- **6. Rekursiver Linter, Status-Übergänge, `log.md`-Audit & Advocatus Diaboli**
  - **Status-Zustände (`status`):**
    - `draft`: Ersterfassung / ungeprüfter Entwurf.
    - `review`: In Prüfung / Normalisierung nach Ingest oder Linter-Hinweis.
    - `disputed`: Offener Konflikt / widersprüchliche Belege oder ungelöste Gegenrede.
    - `stable`: Konsolidiert und belastbar belegt (hohe Schwelle bei `entities/`, extrem hohe Schwelle bei `concepts/`).
    - `collapsed`: Tragendes Fundament/Axiom wurde widerlegt (bleibt als dokumentierte Widerlegung erhalten).
    - `deprecated`: Überholt oder abgelöst (mit Verweis auf Nachfolger).
  - **Audit-Spur in `- wiki -/log.md` (statt überfrachtetem YAML):** `log.md` protokolliert chronologisch: Neuanlage von `entities/` und `concepts/`, `status`-Änderungen, Bulk-Dumps, Verdichtungen/Zusammenführungen (Merges), Aufspaltungen (Splits), Sidecar-Gegenprüfungen, Eskalations-Entscheidungen des Chefredakteurs sowie beim Kollabieren eines Arguments, Konzepts oder Axioms (`collapsed`) die **vollständige rekursive Abhängigkeitskette**.
  - **Automatischer Trigger & Kaskaden:** Jeder Ingest stößt einen rekursiven Linter-Lauf an. Widerlegte Thesen oder geänderte Prämissen werden wie Breaking Changes über Abhängigkeiten, Sub-Konzepte, Hub-Konzepte und Entitäten verfolgt (inkl. Seiteneffekten und Zyklus-/Hop-Schutz). Bei Konflikten mit Sidecar-Quellen prüft der Linter zuerst deren `transcript_status`.
  - **Eskalation an den Chefredakteur:** Einschalten, sobald ein tragender Grundpfeiler weggebrochen ist (drohende Implosion eines Konzepts), Deutungs-/Wertungsfragen anstehen, Kaskaden-/Hop-Schwellen erreicht werden oder Taxonomie-/Strukturänderungen betroffen sind.
  - **Advocatus Diaboli:** Greift bereits direkt im AI-Interview vor dem Abschluss ein, um eine echte Kontroverse auszulösen; ungelöste Konflikte werden mit beiden Positionen protokolliert (`status: disputed`). In Wiki-Notizen zu `type/Konzept`, `type/These` und `type/Theorie` erscheint eine komprimierte Liste der `👺 Gegenargumente` (inkl. Link auf den Raw-Dialog) sowie der Abschnitt `## Advocatus Diaboli` (quellenbasierte Gegenargumente mit wörtlichen Zitaten + methodischer Stresstest als `[AI-CRITIQUE - UNSUBSTANTIATED]`). Bei Hub-Konzepten prüft die Gegenrede gezielt die tragenden Sub-Konzepte als potenzielle Schwachstellen, ohne deren Detaildebatten endlos zu duplizieren.

- **7. ALERT-Syntax**
  - Punkt-terminierte Syntax ohne Klammern: `ALERT "<Icon> <Message>: ", <param1>, <param2>.`

---

### Appendix A: [OPTIONAL – ZUR SPÄTEREN IMPLEMENTIERUNG] Autonomer Recherche- & Prüf-Agent (Background- & Faktenchecks)

*Ergänzendes Agenten-Modul für die spätere Python-/API-Pipeline zur automatisierten Vorprüfung von Behauptungen, Quellen und Autoren – strikt als On-Demand-Recherche-Worker ohne eigenständige Deutungs- oder Wahrheitshoheit.*

- **Rolle, Aufruf & Anti-Halluzinations-Schärfung:**
  - Läuft **nicht** als permanenter Hintergrund-Dienst, sondern ausschließlich auf ausdrücklichen Aufruf durch den Chefredakteur im Terminal.
  - Dient der systematischen Sammlung von Indizien, Primärquellen, Autoren-Hintergründen und Gegenpositionen.
  - **Strikte Anti-Halluzinations-Regel:** Fehlende, widersprüchliche oder durch Paywalls/Timeouts nicht abrufbare Daten dürfen **niemals** durch Plausibilitäts-Ergänzungen aufgefüllt werden. Nicht verifizierbare Lücken werden explizit als fehlend markiert (`[NOT IN SOURCE]` / Terminal-Fehlermeldung).
- **Kernaufgaben (On-Demand-Durchlauf):**
  - *Behauptungs-Zerlegung:* Zerlegt komplexe Aussagen in atomare, prüfbare Teilbehauptungen (Entitäten, Zahlen, Definitionen, Kausalbehauptungen).
  - *Background-Check:* Prüft Urheber, Institutionen, Finanzierung, Publikationskontext sowie bekannte Interessenkonflikte oder fachliche Einschlägigkeit.
  - *Primärquellen- & Gegenbeleg-Suche:* Verfolgt Zitate zurück bis zur Ursprungsquelle, sucht gezielt nach Widerlegungen/Gegenstudien (`Advocatus Diaboli`) und legt abgerufene Rohdaten unverändert in `Ressource/` ab.
  - *Dossier-Erstellung & Linter-Anstoß:* Liefert einen strukturierten Prüfbericht mit wörtlichen Belegen, markiert unbestätigte Punkte (`[NOT IN SOURCE]` / `[AI-CRITIQUE - UNSUBSTANTIATED]`) und stößt bei Widersprüchen `status: disputed` sowie den rekursiven Linter an.
- **Leitplanken, Budget-Limitierung & Abbruchkriterien:**
  - *Kein Umkehrschluss aus fehlenden Treffern:* Ein leerer Suchlauf gilt als *nicht verifiziert*, niemals als Bestätigung.
  - *Hard Gates & Schreibschutz:* Kein Schreibzugriff auf `Ressource/` (außer Neuablage) und `- vault -/`; strittige Wertungen, erschütterte Grundpfeiler und erreichte Schwellenwerte eskalieren gebündelt an den Chefredakteur.
  - *Hop-Limit & Zyklusschutz:* Rekursive Quellen- und Verweisverfolgung auf maximal `2–3 Hops` pro Teilbehauptung begrenzen; bereits besuchte URLs, DOIs und Suchanfragen in einer `visited`-Menge sperren.
  - *Such-, Seiten- & Kosten-Budget:* Harte Obergrenze für API-Suchaufrufe (z. B. `max. 3–5 Queries` pro Behauptung), abgerufene Dokumente (z. B. `max. 8–10 Seiten/PDFs` pro Lauf) sowie ein festes Token-/Kosten-Cap pro Aufruf.
  - *Abbruch bei abnehmendem Grenznutzen (*Diminishing Returns*):* Sofortiger Abbruch der Vertiefung, sobald `2` unabhängige Primär- oder Gegenquellen dasselbe Kernergebnis bestätigen, oder wenn `2` aufeinanderfolgende Suchläufe keine neuen Primärquellen mehr liefern (Abschluss als *unzureichend belegt*).
  - *Transparenter Fehler- & Budget-Abbruch:* Bei Paywalls, Timeouts oder Budget-Erschöpfung bricht der Agent sauber ab, gibt den Fehler unmittelbar im Terminal aus, protokolliert den offenen Rest in `log.md` und legt den Fall dem Chefredakteur vor.

---

#### *Glossar*

**Sidecar-Transkript:** Gleichnamige `.md`-Datei neben einem Media-File (mit anderem Suffix) in `Ressource/`, die das Texttranskript des Originals enthält und über `transcript_status` ihren Prüfstand dokumentiert.
**Zentrales Glossar (`- wiki -/Glossar.md`):** Sammeldatei für Fachtermini (entstanden durch `!! term?` oder LLM-Erklärung im Raw-Dialog), auf die kondensierte Wiki-Artikel per `[[Glossar#Term]]` verweisen.
**Synthese (Bottom-up):** Verdichtung mehrerer bestehender `entities/` und `concepts/` zu einem neuen, übergeordneten Konzept unter Beibehaltung offener Spannungen.
**Vertiefung / Hub-Aufbau (Top-down):** Ausgehend von einer geklärten Basis-Entität wird ein großes Oberkonzept als Hub aufgebaut und schrittweise um ausgelagerte Sub-Konzepte ergänzt.
**Quellentreue & Regelkonformität:** Deterministische Python-Prüfung auf wörtliche Zitat-Übereinstimmung (`Quellentreue`) sowie Schema-, Link- und Taxonomie-Konformität (`Compliance`).

#### *related*

- [[LLM-Wiki und OKF: Begriffe, Grenzen, rekursiver Workflow & Governance]]
- [[Rekursiver Ingest, atomare Entitäten und kaskadierendes Linting (Session-Transkript)]]
- [[Python-Validierungspipeline für wörtliche Zitate und Metadaten]]

#### *sources*

- [OKF Spec v0.3 – Annotated Guide](https://okf.md/spec/)
- [GitHub: open-knowledge-format/open-knowledge-format](https://github.com/open-knowledge-format/open-knowledge-format)
- [Karpathy: LLM Wiki Gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [AGENTS.md – Editorial & Taxonomic Governance (PKM & LLM Wiki)]