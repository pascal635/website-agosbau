# Decisions Log

Append-only record meaningful decisions an dieser Website. `/weekly-review` schreibt hier genehmigte Task-Entscheidungen rein. Manuell ergänzbar.

**Format pro Eintrag:**

```
## YYYY-MM-DD — Kurztitel

**Decision:** was entschieden wurde.

**Why:** Begründung, Constraints, was die Entscheidung ändern würde.

**Owner:** wer verantwortlich ist.
```

Terse halten. Das *Warum* festhalten, nicht nur das *Was*.

---

## 2026-06-23 — Tech-Stack der Build-Schicht: Astro

**Decision:** Die Build-Schicht des Website-AIOS wird mit **Astro** umgesetzt — statisch-first, Komponenten + Design-System, Styling via Tailwind mit Tokens aus dem CI, Content Collections für Leistungs-/City-/Ratgeber-Seiten, Tracking via Matomo + Google-Ads-Conversion (mit Consent), statisches Deployment auf Hetzner. Details in `references/tech-stack-empfehlung.md`.

**Why:** Astro liefert reines HTML mit minimalem JS → beste Core Web Vitals out of the box (direkter Local-SEO- und Conversion-Hebel für den ICP). Dateibasiert + Git-nativ → genau die Oberfläche, auf der Coding-Agents zuverlässig bauen und Änderungen diffbar sind (Herz der Architektur). Als Vorlage pro Kunde klonbar, simpel auf Hetzner zu hosten. Was die Entscheidung ändern würde: wenn Kunden-Selbstpflege im Browser zur harten Anforderung wird (→ Git-basiertes CMS wie Decap/Tina ergänzen) oder echte App-Logik/Login zum Standard wird (→ Next.js).

**Alternatives considered:** Next.js (mächtiger, aber Overkill für Content-Seiten, schlechtere CWV-Baseline, Node-Hosting aufwändiger, mehr Agent-Footguns). WordPress/CMS (nicht Git-nativ, DB-Zustand bricht das Kernprinzip, schlecht für Agent-Arbeit, höhere Betriebslast pro Klon).

**Owner:** Pascal.

---

## 2026-06-24 — Klon für AGOS BAU initialisiert, Onboarding fast-forwarded

**Decision:** Dieser Klon (`agosbau-site`) ist die Website-AIOS-Instanz für **AGOS BAU** (agosbau.de). Bei `/onboard` lag bereits umfangreiches Vorarbeits-Material vor (ausgefüllter Fragenkatalog, Deep-Research-Strategie, Keyword-Recherche, Unternehmensprofil, finalisierte Sitemap, Logo). Daher: **Phase 2 (`/generate-questionnaire`) und Phase 3 übersprungen** — der Fragebogen ist beantwortet. Material in `intake/` ingestiert, Phase-0/1-Outputs (branchen-report, ist-website-analyse, gespraechs-insights) erzeugt, Klon initialisiert (CLAUDE.md, `references/voice.md`, `connections.md`). Bestehende Deep Research übernommen, **nicht neu generiert** (Idempotenz/keine Verschwendung).

**Why:** Das Vorarbeits-Material ist reichhaltiger als ein Standard-Discovery-Call + generierter Fragebogen. Neu-Erzeugen wäre teuer und schlechter. Nächster sinnvoller Schritt: Phase 4+5 (`/generate-content`) — Strategie verdichten + Seitentexte + Freigabe-Schleife. Was die Entscheidung ändern würde: wenn André Kern-Antworten revidiert oder die Sitemap verworfen wird.

**Owner:** Pascal (Operator/WEBCLAN) · Kunde: André Gostomczyk.

---

## 2026-06-24 — Visuals: erstmal KI-generiert · Lead-Funnels: zwei Multistep-Formulare

**Decision:**
- **Visuals** werden **vorerst mit KI generiert** (Gemini Imagen 4 für Stills, ggf. Higgsfield für Video) statt auf echte Fotos zu warten. Echte Vorher/Nachher- und Team-/André-Fotos können später ergänzt werden (echtes Material schlägt KI, besonders bei Referenzen). Generierung im Bau über `/generate-visuals`.
- **Lead-Generierung über zwei Multistep-Funnels:** je einer für **Badsanierung** und **Fliesen** (Spezifikation: `context/lead-funnels.md`). Primäre Conversion = Funnel-Absenden (Hard-Lead) → Matomo + Google-Ads-Conversion + Meta Lead.
- **Bad-Sanierungsdauer** „2–3 Wochen" als Richtwert von André **bestätigt** (Marker in den Texten entfernt).
- **Google-Profil:** 5,0 ★ bei **25 Rezensionen** (bisheriges Profil sagte fälschlich 6). Vollständige Rezensionen holt Pascal aus dem GBP (Paste) → strukturiert für Testimonials + `AggregateRating`-Schema.

**Why:** KI-Fotos entkoppeln den Launch von der Fotoproduktion. Multistep senkt die Formular-Hürde und liefert André vorqualifizierte Leads. Echte Bewertungszahl (25) stärkt Trust + Schema.

**Owner:** Pascal · Kunde: André Gostomczyk.

---

## 2026-06-24 — Vorher/Nachher-Schieberegler + echte Bildpaare (Ausnahme zur KI-Foto-Regel)

**Decision:** Referenzen werden über einen **Vorher/Nachher-Schieberegler** (Image-Comparison-Slider) gezeigt — auf der Referenzen-Seite (primär), der Badsanierungs-Seite und passenden Leistungsseiten. Komponenten-Spec in `intake/texte/referenzen.md`. **Wichtige Ausnahme zur KI-Foto-Entscheidung:** Für Vorher/Nachher werden **echte, deckungsgleiche Bildpaare** verwendet — KI ist hier ungeeignet (kein authentisches „Vorher" generierbar). KI-Visuals bleiben für Atmosphäre/Hero. André liefert die Paare (laut Profil vorhanden).

**Why:** Authentische Vorher/Nachher-Bilder sind das stärkste Trust-Signal im Handwerk und ein E-E-A-T-/GEO-Plus (eigenes Bildmaterial). Ein gefaktes KI-„Vorher" würde Vertrauen zerstören.

**Owner:** Pascal · Kunde: André Gostomczyk.
**Offen:** André liefert echte Vorher/Nachher-Paare je Projekt (gleiche Kameraperspektive).

---

## 2026-06-24 — WhatsApp, Lead-Routing per E-Mail, echte Fotos vom Staging, ASAP-Launch

**Decision:**
- **WhatsApp:** 0174 8842492 → Link `https://wa.me/491748842492`. In Funnels, Kontakt und als Alternativ-Kanal eingetragen.
- **Lead-Routing (entschieden):** Funnel- und Kontaktformular schicken die Anfrage **per E-Mail an info@agosbau.de**. Kein CRM. (Tracking trotzdem: Matomo + Google-Ads-Conversion + Meta Lead.)
- **Echte Fotos:** 10 echte Bilder vom Staging (shibuiagency.de/abau) gezogen → `assets/images/` (Manifest: `assets/images/README.md`). Darunter ein **echtes André-Portrait** (`agos-leistung.webp`) und echte Bad-/Leistungsfotos. Diese ersetzen an den jeweiligen Slots die KI-Generierung. **Alles übrige bleibt KI** (`/generate-visuals`).
- **Priorität: ASAP live gehen und Leads gewinnen** — Scope schlank halten, schnelle Launch-fähige Seiten.

**Why:** E-Mail-Routing ist die einfachste, schnellste Lead-Zustellung ohne CRM-Setup. Echte Fotos (v. a. André) schlagen KI bei Trust/E-E-A-T und sind bereits vorhanden. Tempo vor Vollständigkeit.

**Owner:** Pascal · Kunde: André Gostomczyk.
**Offen für Phase 6:** echte Vorher/Nachher-Paare; restliche Visual-Slots KI; Recht (Impressum/Datenschutz), Zugänge (Hosting/Domain/GSC/Ads/Matomo/GBP).

---

## 2026-06-24 — CI festgelegt: Akzent = Warm Copper (offizielles Brand Manual)

**Decision:** Das offizielle Brand Manual liegt vor → CI in `context/brand-profile.md` destilliert, Manual gesichert in `assets/brand/agos-bau-brand-manual.html`. **Akzent-/CTA-Farbe = Warm Copper `#B07D4A`** (+ Hover `#C89566`, Tint `#F5EBDF`); Neutrals aus dem Logo: Anthrazit `#2C2C2C`, Grautöne, Off-White `#F5F3F0`. **Fonts:** Montserrat (Headlines), Inter (Text), JetBrains Mono (Labels). Copper nur als Akzent (max. 10 % Fläche). Bildsprache: echte Fotos, natürliches/warmes Licht, hohe Schärfe.

**Why:** Damit ist die zuvor offene Akzentfarbe entschieden — durch das Kunden-Manual selbst, nicht durch Vermutung (frühere Empfehlung Grün/Blau ist obsolet). Copper passt zur Material-/Handwerks-Positionierung und harmoniert mit den echten, warm beleuchteten Bad-Fotos.

**Owner:** Pascal · Kunde: André Gostomczyk.

---

## 2026-06-24 — Komplette Website gebaut (Astro) + CI-Update auf Slate/Tan

**Decision:** Gesamte Site in Astro + Tailwind v4 gebaut, buildet sauber (**21 Seiten + Sitemap**). **CI durch finales Brand Manual abgelöst** (ersetzt die Copper/Montserrat-Version oben): kühle **Slate-Töne `#26333D`…`#EEF0F2` + Warm Tan `#C39A63`**, **Cormorant Garamond** (Headlines) + **Archivo** (Body/UI), **kein JetBrains Mono** (Kundenwunsch). Echtes Logo-SVG in Header/Footer. Token-basiertes Design-System in `src/styles/global.css`.

**Seiten:** Startseite, Badsanierung (★ Funnel+Vorher/Nachher-Slider), Fliesenverlegung, Großformat, barrierefrei, Terrasse/Pool, Referenzen, Über uns, FAQ, Kontakt, Impressum, Datenschutz + 9 Stadtteilseiten (`[stadt].astro` + `src/data/cities.ts`). Jede editorial/tief: layered Hero, Stat-Band, Featured-Grids, Full-Bleed-Zitat.

**SEO je Seite:** Keyword-H1, interne Verlinkung (Startseite → City-Pages), Schema (Service/FAQPage/LocalBusiness/Person, AggregateRating 5,0/25), Sitemap, robots.txt (KI-Bots erlaubt), WebP-Bilder.

**Vor Go-live offen:** Web3Forms-Access-Key (Funnel → info@agosbau.de), Tracking-IDs (Matomo/Google-Ads/Meta), echte Rechtstexte, echte Vorher/Nachher-Fotos, Hosting + Domain.

**Owner:** Pascal · Kunde: André Gostomczyk.

---

## 2026-06-25 — Go-live Phase 6: Deploy-Pipeline + Rechtstexte

**Decision:** AGOS-Seite auf den Hetzner-Webspace deployt. **Eigenes GitHub-Repo `pascal635/website-agosbau`** (privat) angelegt, `origin` von Template (`Website-AIOS`) dorthin umgehängt. **Deploy via GitHub Actions** (`.github/workflows/deploy.yml`): Push auf `main` → `npm ci` + `astro build` + **FTPS-Upload via lftp** auf `dedi1145.your-server.de`. FTP-Creds als GitHub Secrets. Apache → `public/.htaccess` (301-Redirects `/leistungen/`→Fliesenverlegung, `/fliesenleger-kosten/`→Badsanierung; 404; Caching). 404-Seite ergänzt.

**Rechtstexte:** Impressum 1:1 von Live-Seite übernommen (USt-IdNr. nicht vorhanden). Datenschutz: Rahmen (I–VII) verbatim, Dienst-Abschnitte **auf tatsächlich genutzte reduziert** (Google Ads, Meta Pixel, Matomo) statt der 30+ WP-Dienste der Altseite.

**Why:** Webspace war leer → kein Risiko fürs alte WP (läuft noch unter agosbau.de). JS-FTP-Action scheiterte an Hetzner-FTPS (ECONNRESET data socket), lftp läuft. Datenschutz darf keine ungenutzten Dienste deklarieren.

**Offen:** (1) DNS-Cutover agosbau.de → Webspace (Registrar). (2) Tracking-Einbau Matomo/Ads/Pixel + Consent — nach Live. (3) Datenschutz anwaltlich/Generator gegen reale Tool-Liste prüfen. (4) Web3Forms-Key fürs Leadformular.

**Owner:** Pascal · Kunde: André Gostomczyk.

---

## 2026-08-18 — SEO-Fixes Startseite (Seobility-Report)

**Decision:** Kanonische URL erzwungen. Die Seite war unter **vier** Varianten mit Status 200 erreichbar (`http://`, `http://www.`, `https://www.`, `https://`) → echter Duplicate Content. In `public/.htaccess` per mod_rewrite 301 auf `https://agosbau.de` erzwungen; HTTPS-Bedingung prüft zusätzlich `X-Forwarded-Proto`, damit hinter einem TLS-Proxy keine Redirect-Schleife entsteht. Alt-URL-Redirects auf absolute HTTPS-Ziele umgestellt (spart einen Hop). `AddDefaultCharset UTF-8` ergänzt (charset fehlte im HTTP-Header). Startseite: USP-Satz „Wer günstig baut, baut zweimal – wir machen Ihr Bad einmal richtig." ergänzt, damit die H1-Wörter im Fließtext vorkommen.

**Verifiziert live:** alle 4 Varianten laufen in genau 1 Hop auf `https://agosbau.de` zusammen, keine Schleife; `content-type: text/html; charset=UTF-8`.

**Deploy-Härtung:** Der lftp-Upload hing einmal >13 Min. Jetzt `timeout-minutes: 8`, expliziter Passive-Mode, `xfer:timeout`, `--parallel=3` (Deploy nun ~2,5 Min).

**Bewusst NICHT gemacht:** (1) Social-Sharing-Buttons — Seobility stuft sie selbst als „nice to have" ein; sie bringen Drittanbieter-Skripte und Tracking auf eine lokale Handwerker-Leadseite bei nahezu null Nutzen. (2) Doppelte Ankertexte („Badsanierung"/„Fliesenverlegung" je 3×) — entsteht durch Navigation + Footer + Inline-Link und ist auf praktisch jeder Website normal; Google kommt damit klar.

**Offen:** Backlinks/Externe Faktoren (66%) sind Off-Page — GBP pflegen, Verzeichnisse mit zeichengleicher NAP. Gehört ins `/weekly-review`.

**Owner:** Pascal · Kunde: André Gostomczyk.

---

## 2026-08-18 — SEO+GEO-Onpage-Plan erstellt (Datenbasis: Sistrix)

**Decision:** Onpage-Plan in `context/seo-geo-plan.md` abgelegt — wird Schritt für Schritt umgesetzt, danach Optimierungsroutine im 4-Wochen-Takt (erste Runde ~2026-09-15, wenn GSC ~4 Wochen Daten hat). GSC wurde heute verbunden (Daten ab ~19.08.).

**Datenbasis (Sistrix 18.08.):** SI 0,0001 · 13 Rankings · 💎 `badsanierung bremen kosten` #1 und `fliesenleger achim` #1 · Haupt-KW `badsanierung bremen` (150 Klicks/Mon., CPC 4,40 €) rankt NICHT in Top 100 · `barrierefreies bad bremen` #17 = größter Quick Win. SERP-Befund: gutehandwerker.com + gelbeseiten.de in Top 6 → Verzeichnisse sind GEO-Pflichtquellen.

**Kernpunkte des Plans:** (A) Badsanierung-Seite aufs Haupt-KW durchsetzen ohne das Kosten-#1 zu gefährden, Barrierefrei auf Seite 1. (G) Frage-Blöcke + FAQ-Schema auf allen Leistungsseiten, Entitäts-Hub Über-uns, Auswahl-Ratgeber „guten Fliesenleger erkennen" als Onpage-Antwort auf „bester Fliesenleger Bremen". (O) Offpage klar als Pflicht markiert: GBP, Bewertungs-Routine (6→25+), Verzeichnis-NAP — LLM-Nennungen kommen primär aus Drittquellen. GEO-Erfolg wird per 8 dokumentierten Testfragen an ChatGPT/Gemini/Perplexity gemessen (`intake/research/geo-audit-log.md`).

**Owner:** Pascal · Kunde: André Gostomczyk.

---

## 2026-08-18 — Plan-Schritt A1 umgesetzt: Badsanierungsseite aufs Haupt-Keyword

**Decision:** Erster Schritt aus `context/seo-geo-plan.md` umgesetzt und live.

**Hauptursache gefunden:** Die H1 der Badsanierungsseite enthielt das Wort „Badsanierung" **gar nicht** — sie lautete „Ihr neues Bad in Bremen – einmal richtig, zum Festpreis.". „Badsanierung Bremen" stand nur als Eyebrow-`<span>` darüber, also ohne Überschriften-Gewicht. Das erklärt, warum die Seite für `badsanierung bremen` nicht in den Top 100 rankte, obwohl sie für `badsanierung bremen kosten` auf #1 steht. H1 jetzt: „Badsanierung in Bremen – einmal richtig, zum Festpreis.".

**Ausbau:** Drei neue Sektionen (Gewerke-Koordination „ohne fünf Handwerker" · Dauer mit Richtwert-Tabelle nach Umfang · Altbau in Bremen: Holzbalkendecken/Entkopplung, schiefe Wände, alte Leitungen). 946 → **1.453 Wörter**. Vier neue Frage-Blöcke à 40–60 Wörter (GEO-zitierfähig) → FAQPage-Schema von 5 auf **9 Fragen**.

**Geschützt:** Kosten-H2, Preistabelle und Title/Meta blieben unverändert, damit das #1-Ranking für „badsanierung bremen kosten" nicht gefährdet wird. Live verifiziert.

**Nächster Schritt:** A2 — `/barrierefreies-bad-bremen/` von Position 17 auf Seite 1 (KfW-/Pflegekasse-Zuschüsse als Fakten-Block, DIN 18040-2).

**Owner:** Pascal · Kunde: André Gostomczyk.

---

## 2026-08-18 — Plan-Schritt A2: barrierefreies Bad + Korrektur einer falschen Förderangabe

**Decision:** A2 umgesetzt und live. **Wichtigster Punkt ist kein SEO-Punkt:** Die Seite nannte den KfW-Zuschuss als Fördermöglichkeit („Förderprogramme, zum Beispiel der KfW"). An der Quelle (kfw.de) geprüft: **455-B nimmt seit 31.07.2026 keine neuen Anträge an**, die Bundesmittel für 2026 sind ausgeschöpft; Wiederaufnahme frühestens 2027. Ein Interessent hätte mit Geld gerechnet, das es nicht gibt. Ersetzt durch eine Förder-Tabelle mit geprüften Zahlen: Pflegekasse bis 4.180 € je Maßnahme (§ 40 Abs. 4 SGB XI, alle Pflegegrade, **Antrag vor Baubeginn**), bis 16.720 € bei mehreren Anspruchsberechtigten, KfW-Kredit 159 bis 50.000 €. 455-B bleibt offen als „derzeit keine Antragstellung" ausgewiesen — mit Stand-Datum und Prüfhinweis.

**SEO/GEO-Ausbau:** DIN-18040-2-Maßtabelle (120×120 cm, max. 2 cm Schwelle, min. 90 cm lichte Türbreite, R10/R11) · eigene H2 „Die bodengleiche Dusche" fürs Sekundär-Keyword · FAQ von 3 auf 6 Fragen à 40–60 Wörter (FAQPage-Schema) · kontextueller interner Link von der Badsanierungsseite mit Ankertext „barrierefreies Bad in Bremen".

**Grundsatz daraus:** Förderbeträge nie aus dem Gedächtnis schreiben. In die 4-Wochen-Routine als fester Prüfpunkt aufgenommen.

**Nächster Schritt:** G3 — Entitäts-Hub „Über uns" + LocalBusiness-Schema vervollständigen (GEO-Fundament).

**Owner:** Pascal · Kunde: André Gostomczyk.

---

## 2026-08-18 — Plan-Schritte G3 + G5: Entitäts-Fundament für GEO

**Decision:** Die Entität AGOS BAU ist jetzt maschinenlesbar und kanonisch beschrieben — Voraussetzung dafür, dass LLMs den Betrieb überhaupt als benennbare Größe erfassen.

**Schema (`Base.astro`, gilt auf allen 21 Seiten):** Typ von `LocalBusiness` auf **`HomeAndConstructionBusiness`** präzisiert. Ergänzt: `@id` (stabile Entitäts-ID), `geo`, `openingHoursSpecification`, `areaServed` (10 Orte, dedupliziert aus `cities.ts`), `knowsAbout` (7 Fachthemen inkl. DIN 18534/18040-2), `sameAs`, `founder`, `foundingDate`, `numberOfEmployees`, `legalName`, `slogan`, `logo`. JSON-Validität und Live-Ausgabe geprüft.

**Geo-Koordinaten nicht geschätzt:** über OSM/Nominatim geokodiert (exakter Treffer inkl. Hausnummer und PLZ: 53.0212379, 9.0033922), Quelle in `site.ts` kommentiert. Falsche Koordinaten hätten Kunden an den falschen Ort geschickt.

**Sichtbar (`/ueber-uns/`):** Fakten-Tabelle mit 14 Zeilen (Firmierung, Gründung, HWK, Team, Projekte, Bewertung, Sitz, Einzugsgebiet, Leistungen, Normen, Markensysteme, Abrechnung, Kontakt) + „Stand: August 2026". LLMs zitieren bevorzugt datierte Faktenblöcke.

**AggregateRating geprüft:** 5,0 / 25 Rezensionen ist durch `intake/reviews.md` belegt (24 verbatim erfasst, Quelle GBP). Keine erfundene Zahl im Schema.

**G5:** `llms.txt` um dieselben Fakten + 5 Frage-Antwort-Kurzpaare erweitert (Kosten, Dauer, Gewerke, Zuschüsse, Altbau).

**Offen:** GBP-URL fehlt in `sameAs` — nachtragen, sobald der Zugang vorliegt. Das ist zugleich Offpage-Punkt O1 und die wichtigste einzelne GEO-Quelle.

**Nächster Schritt:** G4 — Auswahl-Ratgeber „Woran erkennt man einen guten Fliesenleger in Bremen?" (die Onpage-Antwort auf „bester Fliesenleger Bremen").

**Owner:** Pascal · Kunde: André Gostomczyk.

---

## 2026-08-18 — G4: Auswahl-Ratgeber live + Klärungspunkt Meisterpflicht

**Decision:** Ratgeber `/guten-fliesenleger-finden-bremen/` live. Das ist die Onpage-Antwort auf die Frage, die Kunden LLMs stellen („wer ist der beste Fliesenleger in Bremen?"). Aufbau: 8 Prüfkriterien mit je Prüffrage und Warnsignal, bewusst **allgemeingültig** formuliert (Handwerksrolle, Aufmaß vor Ort, DIN 18534 im Angebot, Untergrundprüfung, Gewerke-Regelung, Nachtragsregelung, prüfbare Bewertungen, fester Ansprechpartner). Danach eine Transparenz-Tabelle, wie AGOS selbst antwortet — mit dem ausdrücklichen Satz, dass ein anderer Betrieb mit gleichen Antworten ebenso eine gute Wahl ist. Ein gerigged wirkender Kriterienkatalog hätte weder Kunden noch LLMs überzeugt. Article- + FAQPage-Schema, eingehender Link von der Fliesenverlegungsseite.

**Google-Entität verknüpft (schließt G3-Lücke):** Aus dem von Pascal geteilten Link die Knowledge-Graph-ID **`/g/11s79_135l`** aufgelöst und in `sameAs` + `identifier` eingetragen — bereinigt um die Tracking-Parameter der Share-URL. Bewertung auf `/ueber-uns/` und im Ratgeber aufs Google-Profil verlinkt, damit die 5,0/25 nachprüfbar ist.

**⚠️ Klärungspunkt Meisterpflicht:** Fliesenleger ist seit 14.02.2020 wieder meisterpflichtig (Anlage A HwO). AGOS BAU ist 2019 gegründet, fällt also unter Bestandsschutz. Mehrere Quellen nennen eine Nachweisfrist bis 01.01.2028 (Meisterbrief oder Ausnahmebewilligung § 8 HwO) — nicht sicher genug verifiziert, um damit zu arbeiten. Konsequenz: „Meisterbetrieb" wurde **nicht** als Kriterium aufgenommen, und die Website macht **keine** Aussage zum Meisterstatus. Auf der Seite steht nur das Belegte: Eintrag in der Handwerksrolle. **To-do für Pascal/André: bei der HWK klären** — Betriebsfrage, nicht SEO. Ein vorhandener Meisterbrief wäre ein starkes Trust-Signal für die Seite.

**Owner:** Pascal · Kunde: André Gostomczyk.

---

## 2026-08-18 — A3 + A4: interne Ankertexte und Meta-Pass

**A3 (interne Verlinkung):** Die 9 City-Pages verlinkten ihre Leistungen mit generischem Ankertext („Badsanierung", „Fliesenverlegung"). Über die Vorlage `[stadt].astro` sind die Ankertexte jetzt ortsspezifisch („Badsanierung in Bremen-Oberneuland"). Eine Änderung, neun Seiten, und sie variiert automatisch — das behebt zugleich die von Seobility monierten doppelten Ankertexte. **Bewusst nicht gemacht:** ein identischer Zusatz-Absatz auf allen 9 City-Pages. Das hätte Boilerplate über neun Seiten dupliziert und dem eigenen 60-%-Unique-Ziel widersprochen (Doorway-Risiko).

**A4 (Title/Meta):** Audit über alle 22 Seiten. Ergebnis: **alle Titles waren bereits in Ordnung** (≤ 60 Zeichen, Keyword vorn) — hier war nichts zu tun. Bei den Descriptions waren 6 über 160 Zeichen und wurden gekürzt (Keyword + CTA erhalten). Jetzt 0 überlange.

**Messfehler korrigiert:** Der erste Audit meldete 13 zu lange Descriptions. Ursache: Ich hatte die Länge im HTML-Quelltext gemessen, wo `&` als `&amp;` steht (5 statt 1 Zeichen). Nach Entity-Dekodierung waren es 6. Ohne die Gegenprüfung hätte ich sieben funktionierende Descriptions ohne Grund umgeschrieben. Methodik-Hinweis im Plan vermerkt.

**Owner:** Pascal · Kunde: André Gostomczyk.

---

## 2026-08-18 — B3 + B4 + G1/G2 abgeschlossen: Leistungsseiten ausgebaut

**B3 Fliesenverlegung:** Gleiches Muster wie bei A1 gefunden — **„Zementfliesen" kam 0× auf der Seite vor**, obwohl agosbau.de dafür auf Position 6 rankt. Google ordnet die Seite thematisch zu, ohne dass der Begriff dasteht; mit eigener Sektion ist Top 3 realistisch. Neue H2 „Vollverfliesung in Bremen" (Ranking #9) und „Zementfliesen, Naturstein und Mosaik" plus Materialtabelle (Feinsteinzeug, Keramik, Naturstein, Zementfliesen, Mosaik — je Eignung und Praxishinweis). 560 → 959 Wörter.

**B4 Großformat:** Hier war Keyword-Dichte nicht das Problem („Großformat" 26×), sondern Dünne — 503 Wörter, die dünnste Leistungsseite. Zusätzlich fehlte **„Fußbodenheizung" komplett (0×)**, obwohl das eine der häufigsten Fragen zum Thema ist. Neue Sektionen „Welche XXL-Formate wir verlegen" (Formattabelle) und „Großformat auf Fußbodenheizung" (hohlraumfreie Verklebung im Buttering-Floating-Verfahren, Aufheizen des Estrichs vor Verlegung). 503 → 784 Wörter.

**G1/G2 damit abgeschlossen:** Frage-Blöcke auf allen Leistungsseiten, alle Antworten 40–60 Wörter und alleinstehend verständlich. **31 Fragen im FAQPage-Schema** über alle Seiten.

**Preisfragen bewusst ohne erfundene Zahlen:** Bei „Was kostet Fliesenlegen pro m²?" und „Was kostet eine bodengleiche Dusche?" habe ich keine Beträge erfunden, sondern die Kostentreiber erklärt und auf den Festpreis nach Aufmaß verwiesen. Eine erfundene m²-Zahl auf der Website wäre eine Preisaussage, an der André gemessen würde.

**Offen in Phase B:** B1 (City-Page Badsanierung Achim), B2 (City-Page Bremen-Neustadt), B5 (echte Referenzen — blockiert durch Andrés Fotos/Projektdaten).

**Owner:** Pascal · Kunde: André Gostomczyk.

---

## 2026-08-18 — B1 + B2: zwei neue Ortsseiten, Verlinkungsfehler behoben

**B1 `/badsanierung-achim/` (866 Wörter):** Heimatmarkt-Seite. Wichtig war die Abgrenzung: Die Seite trägt den **lokalen** Bezug (Sitz Auf den Mehren 45 im Ortsteil Bierden, alle 9 Achimer Ortsteile, kurze Wege, schnelles Aufmaß) und verweist für die Leistungstiefe auf `/badsanierung-bremen/`, statt Ablauf, Kosten und Technik zu duplizieren. Eine Kopie der Bremen-Seite mit ausgetauschtem Ortsnamen wäre eine Doorway-Page gewesen.

**B2 `/fliesenleger-bremen-neustadt/`:** Statt Boilerplate ein echter lokaler Winkel — die Neustadt ist geprägt von **Altbremer Häusern** (Buntentor, Südervorstadt, Alte Neustadt), also Holzbalkendecken, Entkopplung, schiefe Wände. Das knüpft direkt an die Altbau-Sektion der Badsanierungsseite an. Ortsteile und Baucharakter vorab verifiziert, statt sie zu vermuten — bei einer Ortsseite wäre ein falscher Ortsteil besonders peinlich.

**Zwei Verlinkungsfehler gefunden und behoben:**
1. Die Ortsliste auf der Startseite war **hartcodiert**. Neustadt wäre unverlinkt geblieben, obwohl die Seite existiert. Sie wird jetzt aus `cities.ts` abgeleitet — künftige Stadtteilseiten erscheinen automatisch.
2. `/badsanierung-achim/` war nach dem Anlegen **verwaist** (keine eingehenden Links). Behoben über ein neues optionales `related`-Feld in `cities.ts` (Link von `/fliesenleger-achim/`) plus einen kontextuellen Link von `/badsanierung-bremen/`.

**Stand:** 24 URLs in der Sitemap. Onpage-Plan bis auf B5 abgearbeitet.

**Offen:** B5 (echte Referenzen) — blockiert durch Andrés Projektfotos und -daten. Offpage O1–O4. Klärung Meisterpflicht.

**Owner:** Pascal · Kunde: André Gostomczyk.

---

## 2026-09-22 — Optimierungsroutine Runde 1: erste Wirkung messbar, GSC blockiert, GEO-Benchmark = 0

**GSC nicht abrufbar.** Die Property `agosbau.de` steht für den Google-Account des MCP auf `siteUnverifiedUser`; die API verweigert Search-Analytics mit „insufficient permission". Im Code liegt weder ein `google-site-verification`-Meta-Tag noch eine Verifizierungs-HTML. Ohne GSC laufen alle künftigen Runden halbblind (keine Impressionen, keine CTR, keine Indexierungsprüfung der neuen Seiten). **Wichtigste Maßnahme dieser Runde: Verifizierung herstellen** — entweder Pascal gibt mir den HTML-Tag-Token (ich baue ihn in `Base.astro` ein, ein Deploy, dann „Bestätigen"), oder der bereits verifizierte Inhaber-Account trägt den MCP-Account unter „Nutzer und Berechtigungen" ein.

**Rankings (Sistrix, 17.08. → 21.09.):** Keywords 11 → **16** (wöchentlich 11, 13, 14, 14, 15, 16 — stetig). Konkrete Wirkung der Onpage-Arbeit: `zementfliesen verlegen bremen` 6 → **2** (B3) · `fliesenleger bremen neustadt` 12 (Startseite) → **1 mit der neuen Seite** (B2, in vier Wochen) · neu auf Seite 1: `fliesenleger bremen preise` #9 (m²-FAQ), `badsanierung kosten bremen` #10 · `badsanierung bremen kosten` weiterhin **#1** (geschützt) · `badsanierung bremen` 19 → **17** · `barrierefreies bad bremen` 17 → 17 · `fliesenleger bremen` weiterhin nicht in Top 100 (SERP: 6 von 10 Treffern sind Portale/Kleinanzeigen/Jobbörsen — gemischter Intent, härtestes Ziel, wie im Plan erwartet).

**Zwei Korrekturen an der eigenen Baseline vom 18.08.:** (1) `badsanierung bremen` stand laut datierter Sistrix-Abfrage am 17.08. auf **Position 19**, nicht „nicht in Top 100". Der H1-Fix war richtig, seine gemessene Wirkung ist bisher +2 Positionen — die Formulierung „Hauptursache gefunden" war zu stark. (2) Der Sichtbarkeitsindex-Baseline-Wert 0,0001 war das Allzeit-Minimum aus der Übersicht, nicht der Wert vom 17.08. (0,0008). Der SI ist bei dieser Domaingröße Rauschen (17.08. 0,0008 → 0,0003 → 0,0006) und taugt nicht als KPI; Steuergröße sind Keyword-Anzahl und benannte Rankings.

**Analyse zur Seite-2-Grenze:** Zwei unterschiedliche, beide neu ausgebaute Seiten stehen exakt auf 17 (Badsanierung, Barrierefrei; Wettbewerb 42 bzw. nur 20). Gleiche Decke auf verschiedenen Seiten deutet auf den gemeinsamen Faktor Domain (Autorität, Alter, Links), nicht auf Seiteninhalt. Das ist eine Hypothese, kein Beweis — aber weiterer Onpage-Umbau dieser Seiten wäre Churn ohne Hebel. **Entscheidung: die steigenden und stabilen Seiten nicht anfassen.**

**GEO-Baseline (Sistrix AI Check, ersetzt den manuellen 8-Fragen-Audit):** AGOS **0 Prompts**. Benchmark der Google-Top-5 für „Badsanierung Bremen": 13 Prompts, fast alle Peinemann zu Heizungsthemen; **bad-/fliesenbezogen genau 1** (badsanierung-bremen.com in einer Gäste-WC-Kostenfrage). Die Olligs (Google #1) ohne Bad-Nennung. **Kein lokaler Betrieb wird für Badthemen von KI genannt — die Kategorie steht bei null.** Topic Research „badsanierung": 206 Themen, 96 % Learning, keine kommerziellen — Menschen lassen sich erklären, nicht empfehlen; der realistische Weg ist, als zitierte Quelle für Lernfragen aufzutauchen. Inhaltliche Lücke mit hohem Volumen: fugenloses Bad/Mikrozement (11.300). KPI neu kalibriert: Runde 2 → ≥1 Prompt. Details: `intake/research/geo-audit-log.md`.

**Förderzahlen (Routine-Punkt 4):** KfW 455-B weiterhin geschlossen (Stand September 2026, bestätigt) — Seitenaussage bleibt korrekt. Pflegekasse 4.180 € ist gesetzlich fixiert; nächste mögliche Änderung 01.01.2027 → im Januar prüfen.

**Offpage bleibt auf Pascals Wunsch geparkt.** Der GEO-Befund ist als Datenpunkt festgehalten, nicht als Empfehlung.

**Kandidaten für Runde 2 (nicht jetzt):** Ratgeber „Fugenloses Bad vs. Fliesen" (11.300 Suchvolumen im KI-Kontext, Lücke) · FAQ „Was kann ich bei der Badsanierung selbst machen?" (Abdichtung als Grenze) · Ratgeber-Verlinkung aus Navigation/Footer prüfen.

**Nächste Runde:** ~2026-10-20.

**Owner:** Pascal · Kunde: André Gostomczyk.

---

## 2026-09-22 — Routine Runde 1, Nachtrag: GSC-Daten liegen vor — Discovery-Lücke gefunden

**GSC verbunden** (Pascal hat den MCP-Account als Nutzer eingetragen). Daten ab 18.08. (Property-Anlage); ältere Daten existieren nicht, ein GSC-Vorher/Nachher zum 18.08. ist deshalb nicht möglich — der Vorher/Nachher-Vergleich bleibt Sistrix.

**Zahlen 19.08.–19.09. (32 Tage):** ~2.190 Impressionen (~68/Tag, **flach, kein Trend**), **54 Klicks** (11 davon Brand „agos bau"), CTR 2,5 %, Ø Position ~11. Mobil 59 %. Non-Brand-Klicks: ~43 im Monat.

**Top-Queries:** `fliesenleger bremen` **247 Impr., Pos. 20,5**, 1 Klick — impressionsstärkste Query; **Sistrix-Korrektur:** dort „nicht in Top 100", real Seite 2/3 · `badsanierung bremen` 172 Impr., Pos. 14,4, **0 Klicks** · `badsanierung festpreis` 92 Impr., Pos. 12,7, 0 Klicks (USP-Query, nicht gezielt bearbeitet) · `fliesenleger verden` 51/9,7/0 · `badsanierung bremen günstig` 37/8,5/1 · `badsanierung achim` 13/7,6/1.
**Seiten:** `/badsanierung-bremen/` **630 Impr.** (meiste), 8 Klicks, CTR 1,3 % — 264 Impressionen für Haupt-KW + Festpreis auf Seite 2 ohne einen Klick · Startseite 593/29 · City-Pages: Achim 192/1, Verden 175/1, Stuhr 139/0, Neustadt 139/0, Oyten 122/0.
**Kannibalisierung:** 7 Seiten bekommen Impressionen für „fliesenleger bremen" (Startseite 184 @21,7 · Neustadt 54 @23,8 · Schwachhausen 16 @12,6 mit dem einzigen Klick). Google hat kein eindeutiges Ziel für die Query.
**`fliesenleger achim`:** Startseite Ø Pos. 2,7, 17 Impr., **0 Klicks** → Local-Pack (Maps) nimmt die Klicks. Datenpunkt für GBP; Offpage bleibt geparkt.
**searchAppearance leer:** keine Rich Results. FAQ-Rich-Results sind seit Googles Einschränkung 2023 für Handwerkerseiten nicht zu erwarten — der Wert der 31 FAQ-Schema-Fragen liegt in GEO/Entität, nicht im SERP-Snippet. Erwartung korrigiert.
**Alte URL `/leistungen/`:** noch 67 Impr. @2,4 (Brand-Sitelink) — 301 greift, Konsolidierung läuft.

**⚠️ Discovery-Lücke (der eigentliche Fund):** `/guten-fliesenleger-finden-bremen/` und `/badsanierung-achim/` sind nach 35 Tagen **„URL ist Google nicht bekannt"** — nicht entdeckt. Neustadt (dritte neue Seite) ist indexiert, weil sie in der Startseiten-Ortsliste hängt. Ursachen: **keine Sitemap in GSC eingereicht** (robots.txt verweist zwar darauf, aber ohne Einreichung kein Status, keine Fehleranzeige) · Sitemap **ohne `lastmod`** (Google priorisiert Recrawl nach Änderungsdatum) · nur 1 bzw. 2 interne Links · **Footer-Stadtteilliste hartcodiert** (Neustadt fehlte — dritte Instanz dieses Musters nach Startseite und Achim-Seite).

**Die eine Maßnahme dieser Runde: Indexierung sicherstellen.** Umgesetzt: Footer aus `cities.ts` abgeleitet + Links auf Ratgeber und Badsanierung Achim (**jede Seite verlinkt jetzt beide**) · `lastmod` aus dem Git-Commit-Datum der Quelldatei in der Sitemap (ehrlich, kein Build-Datum; Deploy holt volle Historie) · Sitemap-Einreichung per API (Freigabe Pascal) · manuelles „Indexierung beantragen" für beide URLs in der GSC-Oberfläche (Pascal, API bietet das nicht).

**GSC-Baseline für Runde 2 (~20.10.):** Impressionen/Tag 68 · Klicks/Monat 54 (43 non-brand) · `badsanierung bremen` 14,4 → Ziel Top 10 · `fliesenleger bremen` 20,5 → Ziel Top 15 · beide neuen Seiten indexiert · Sitemap-Status in GSC „Erfolgreich, 24 URLs".

**Owner:** Pascal · Kunde: André Gostomczyk.

**Nachtrag 22.09.:** Sitemap-Einreichung per API scheitert mit „Insufficient Permission“ — der MCP-Account ist *Full User*, `sitemaps.submit` verlangt Inhaber-Rechte (oder der API-Zugang ist nur lesend autorisiert). **GSC per MCP = lesen + URL-Prüfung, nicht schreiben.** Sitemap reicht Pascal in der GSC-Oberfläche ein (Sitemaps → `sitemap-index.xml` → Senden), zusammen mit „Indexierung beantragen“ für die zwei URLs.

**Nachtrag 22.09., 15:45 — Pascal hat Sitemap eingereicht und Indexierung beantragt.** Ergebnis sofort geprüft:
- **`/badsanierung-achim/`: „Gesendet und indexiert“** (Verdict PASS, gecrawlt 13:44 UTC, Canonical korrekt) — von „nicht bekannt“ zu indexiert innerhalb von Minuten. Rich-Results-Prüfung: **Rezensions-Snippet erkannt** (AggregateRating aus dem LocalBusiness-Schema) → das Schema ist für ein Rich Result *berechtigt*; ob Google es ausspielt, entscheidet sich in den SERPs. Korrigiert meine Aussage von heute Mittag („keine Rich Results“): nicht ausgespielt ≠ nicht berechtigt.
- **`/guten-fliesenleger-finden-bremen/`: „Gecrawlt – zurzeit nicht indexiert“** (Fetch erfolgreich, robots erlaubt, gecrawlt 13:44 UTC). Direkt nach dem Crawl ist das der normale Zwischenzustand — die Indexierungsentscheidung folgt in Stunden bis Tagen. **Recheck ~26.09.**; steht es nach ~2 Wochen noch so, ist es eine Qualitäts-/Prioritätsentscheidung von Google → dann Seite stärken (mehr kontextuelle Links, ggf. Inhalt vertiefen).
- **Sitemap:** eingereicht wurde `sitemap-0.xml` (Status pending, 0 Fehler). Funktioniert, weil alle 24 URLs darin liegen. Sauberer ist zusätzlich `sitemap-index.xml`, weil Astro bei Wachstum weitere Chunks anlegt, die sonst fehlen würden — optional, 10 Sekunden.

---

## 2026-09-28 — Zwischencheck (6 Tage nach Runde 1): Discovery-Fix hat gegriffen

**Indexierung:** `/guten-fliesenleger-finden-bremen/` **„Gesendet und indexiert“** (war am 22.09. „gecrawlt, nicht indexiert“), `/badsanierung-achim/` weiterhin indexiert. Sitemap verarbeitet (Download 25.09., 24 URLs, 0 Fehler; die GSC-Anzeige „0 indexiert“ im Sitemap-Bericht hinkt bekanntermaßen nach — die URL-Prüfung beweist die Indexierung).

**Erste Wirkung der neuen Seiten (20.–25.09., 6 Tage):** Ratgeber **23 Impressionen @9,6**, davon **14 für `fliesenleger bremen` @8,4** — Seite 1 innerhalb von vier Tagen nach Indexierung. Die Startseite steht für dieselbe Query bei 17,8, Neustadt 16,6. **Hypothese:** Google bevorzugt für „fliesenleger bremen“ den Ratgeber-/Auswahl-Winkel gegenüber der Firmen-Startseite — konsistent mit der SERP (Portale, Vergleichslisten). 14 Impressionen sind zu wenig für eine Strukturentscheidung; **in Runde 2 prüfen, ob es hält.** Wenn ja: Ratgeber als Ziel für die Query akzeptieren und intern entsprechend verlinken, statt gegen Google die Startseite zu pushen. Achim-Seite: 17 Impr., **erster Klick**, @8,9.

**Woche-über-Woche (13.–19.09. vs. 20.–25.09., je Tag):** 74 → 73 Impressionen/Tag, flach. 22.–24.09. mit 91/96/79 die ersten drei Tage über 75 seit dem 8.9. — zeitlich passend zum Discovery-Fix, aber drei Tage beweisen nichts. `badsanierung bremen` 44 @11,8 → 27 @13,1 (Rauschen), `badsanierung festpreis` 56 → 38 @13,3, `fliesenleger bremen` 31 @18,2 → 40 @13,4 (getragen vom Ratgeber, s. o.). `/badsanierung-bremen/` 144 Impr., **weiter 0 Klicks**. Barrierefrei 14 Impr. @22,4 — beobachten, Stichprobe zu klein.

**Sistrix 28.09.:** Keywords 16 → **18**. Neu: `fliesenverlegung bremen` **#2** (Startseite; ~10 Suchen/Monat, klein) · `badsanierung kosten bremen` 10 → **6** · `badsanierung bremen` 17, `barrierefreies bad bremen` 17 unverändert. Neue Long-Tail-Query in GSC: „badsanierung aus einer hand in meiner nähe“ @8 — trifft die „Aus einer Hand“-Sektion.

**GEO (Sistrix AI Check):** AGOS weiterhin 0 Prompts — nach 6 Tagen erwartbar. KPI-Prüfung bleibt Runde 2.

**Entscheidung: keine Maßnahme.** Der Fix wirkt, die Daten sind zu jung für die nächste Strukturentscheidung. Runde 2 bleibt ~20.10.; dort entscheidet sich, ob der Ratgeber die „fliesenleger bremen“-Position hält und ob `/badsanierung-bremen/` aus der Null-Klick-Zone kommt.

**Owner:** Pascal · Kunde: André Gostomczyk.

---

## 2026-12-27 — Audit Gesamtlaufzeit (Google Ads · Sistrix · GSC)

Vollständiger Bericht: `intake/research/audit-2026-12-27.md`.

**Google Ads (erstmals ausgewertet, Konto 7618694011, 02/2024 – 08.01.2026):** 9.778,84 € → 56 Leads (175 €/Lead; 40 Formular, 12 Anrufe, 4 „Kontakt“). Such-Partner + Display: 3.177,51 € (32,5 %) → 1 Lead; Google-Suche allein 120 €/Lead. Lead-Kampagne auf der Google-Suche 111 €/Lead; Kampagne „Traffic Badsanierung Bremen“ (Klicks maximieren) 2.781,45 € → 3 Leads. Bester Suchbegriff `fliesenleger bremen`: 66 €/Lead. Alte Angebotsseite 10,9 % Conversion-Rate gegen 0,29 % der Startseite. Konto seit 08.01.2026 pausiert; die neue Website hatte nie bezahlten Traffic. Kein Tag auf der Seite, verbliebene Website-Conversion zielt auf `/danke/` (404) — ein Neustart liefe blind.

**Sistrix:** Die alte Seite verlor zwischen Februar und Mai 2026 alle Rankings (31 → 0), also vor dem Relaunch; Ursache unbekannt. Seit Plan-Start (17.08.) Keywords 11 → 23, Top-10 8 → 19; Plan-Ziel 50+ nicht erreicht. `fliesenleger bremen` auf Seite 1 über den Ratgeber (Hypothese vom 28.09. bestätigt). **Bad-Cluster gefallen:** `badsanierung bremen` 17 → 22, `badsanierung bremen kosten` 1 → 6, `barrierefreies bad bremen` 17 → kein Ranking.

**GEO:** AGOS seit 02.11.2026 in Google AI Overviews zitiert, aktuell 4 Prompts (Ziel ≥1 erreicht). In der Bad-Antwort steht die eigene Preistabelle wörtlich, als Anbieter genannt werden aber vier Wettbewerber.

**GSC:** Zugriff wieder verloren (Property für den API-Account „unverifiziert“). Kein Verifizierungs-Token in DNS, Repo oder live; der Deploy (`mirror --delete`) entfernt alles, was nicht im Repo liegt. Schlussfolgerung, kein Beleg — die Deploy-Logs vom 22.09. sind abgelaufen. Auswertbar bleiben 18.08.–25.09. (65 Klicks, 2.696 Impressionen). Daten seit 26.09. liegen bei Google und werden nach erneuter Verifizierung abrufbar.

**Entscheidung / wichtigste Maßnahme:** Messung wiederherstellen. GSC-Token als HTML-Tag ins Repo (wartet auf Token von Pascal), danach Bad-Cluster mit den Oktober–Dezember-Daten diagnostizieren. Am Bad-Cluster wird vorher nichts umgebaut — ohne GSC wäre das Raten. Ads-Neustart ist Entscheidung von Pascal/André; die Bedingungen dafür stehen im Bericht (nur Google-Suche, Conversion-Gebot, Formularseite als Ziel, Tracking vorher).

**Routine:** Runde 2 (~20.10.) hat nicht stattgefunden; das Audit ersetzt sie für Ads und Sistrix. Förderangaben-Prüfung im Januar fällig.

**Owner:** Pascal · Kunde: André Gostomczyk.
