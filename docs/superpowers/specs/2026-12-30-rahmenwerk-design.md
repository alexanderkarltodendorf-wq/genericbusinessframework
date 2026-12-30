# Generic Business Framework – Design

Datum: 2026-12-30
Status: Entwurf zur Freigabe

## 1. Kurzfassung

Das Generic Business Framework (GBF) ist ein Startset und eine Entwicklungsumgebung für webbasierte
Mehrbenutzer-Anwendungen mit Datenbank, die von einem einzelnen Entwickler mit KI-Unterstützung
gebaut und betrieben werden. Es liefert:

- eine Django-/PostgreSQL-Anwendung mit Benutzerverwaltung, Audit-Protokoll und Beispiel-Domäne,
- drei Umgebungen: **Rot** (Entwicklung und vollständiges Testsystem), **Blau** und **Grün**
  (zwei fertige Produktionsinstallationen, zwischen denen Nutzer umgeschaltet werden können),
- eine **Schaltstelle** (Gateway), die Anfragen anhand einer Routing-Tabelle an Blau oder Grün leitet,
- **MCP-Schnittstellen** für die KI während der Entwicklung (Red-only) und für die fertige Anwendung
  (Business-Tools mit Rechteprüfung),
- **mitgelieferte Skills** (SKILL.md) für den Entwickler bzw. seinen KI-Agenten, die typische
  Aufgaben der Business-Lösung (erste Schritte, Geschäftsregeln, Datenmodell, Feature,
  Schemaänderung, Oberfläche, MCP-Werkzeug, Release, neue Installation inkl. Alfahosting, Restore)
  Schritt für Schritt nach den Rahmenregeln führen,
- verbindliche **Regeln und automatische Prüfungen** für Schema- und Logikänderungen, die verhindern,
  dass Nutzdaten durch KI oder Releases beschädigt werden,
- **Backup und Point-in-Time-Recovery** mit kurzem RPO, Offsite-Kopie und Restore-Tests,
- Betrieb per Docker Compose, lokal oder auf einem günstigen Server (z. B. Alfahosting).

Jede Kundeninstallation ist eine eigene Kopie des Repositorys mit eigener Anwendung, eigener
Datenbank und eigenem Server (ein Mandant pro Installation).

## 2. Absicht und Warum

Der Entwickler möchte mehrbenutzerfähige Geschäftsanwendungen mit Datenbank und KI-Unterstützung
bauen können, ohne bei jeder Änderung Nutzerdaten zu riskieren. Datenbankänderungen lassen sich
nicht wie Client-Code per Git zurückdrehen; deshalb braucht das Rahmenwerk ein sichereres Verfahren
als reine Konventionen. Gleichzeitig soll der Betrieb für Kleinstfirmen bezahlbar bleiben und
DSGVO-konform sowie sicher sein.

Das Rahmenwerk wird zuerst für den Entwickler selbst gebaut. Es wird so dokumentiert und
strukturiert, dass es später als Vorlage für andere Entwickler und Kundenprojekte dienen kann.

## 3. Ziele

- Ein funktionierendes Referenzprojekt, das lokal mit einem Befehl startet (Rot).
- Blau/Grün-Betrieb auf einem einzelnen Server mit einer gemeinsamen Produktionsdatenbank,
  Umschaltung pro Nutzer oder global ohne Datenverlust und ohne Abmeldung.
- Jede Schemaänderung ist mit der jeweils anderen App-Version kompatibel; zerstörerische Schritte
  sind ein eigener, ausdrücklich freigegebener Vorgang.
- KI arbeitet ausschließlich gegen Rot bzw. lokale oder CI-Umgebungen und hat keinen Zugriff auf
  Produktionsdaten oder Produktionszugangsdaten.
- MCP: ein Entwicklungs-MCP-Server für Schema, Migrationen und Tests in Rot; ein Anwendungs-MCP-Endpunkt
  in der App, über den KI-Agenten und Integrationen Geschäftsfunktionen mit Benutzerrechten aufrufen.
- Mitgelieferte, projektlokale Skills, die der KI-Agent automatisch lädt, wenn der Entwickler ein
  Feature baut, das Schema ändert, ein MCP-Werkzeug ergänzt, ein Release ausrollt oder eine neue
  Kundeninstallation anlegt – so wird der Entwickler bei der Entwicklung seiner Business-Lösung
  geführt, ohne die Regeln jedes Mal selbst kennen zu müssen.
- Anmeldung mit lokalem Konto (E-Mail/Passwort, Passkeys) und optional Google OAuth; MFA für
  Administratoren; Sitzungen überleben einen Farbwechsel.
- Backup: kontinuierliche WAL-Archivierung zu verschlüsseltem Offsite-Speicher (Ziel-RPO im
  Sekunden- bis Minutenbereich), tägliche Vollbackups, automatische Restore-Prüfungen, dokumentierter
  RTO von wenigen Stunden.
- Sicherheits- und Datenschutz-Grundausstattung: Rollen mit minimalen Rechten, Audit-Protokoll,
  Soft-Delete/Historie, verschlüsselte Verbindungen, Schutz vor Zerstörung durch Fehlbedienung.
- Betriebskosten im Kleinstfirmen-Rahmen (ca. 15–25 €/Monat inkl. Offsite-Backup).

## 4. Nicht-Ziele (erste Version)

- Mehrere Kunden in einer Installation (Multi-Tenant-SaaS). Ein Mandant pro Installation; eine
  spätere Erweiterung ist möglich, wird aber nicht vorbereitet.
- Weitere Datenbanken als PostgreSQL.
- SPA-Frontend, GraphQL, native Mobile-Apps, Offline-Betrieb.
- Kubernetes, Autoscaling, Multi-Region-Betrieb.
- Plugin-System oder Unterstützung mehrerer Sprachen/Stacks.
- Automatisierte Kundenanlage (Provisionierung beliebig vieler Installationen); anfangs ein
  dokumentierter manueller Weg.
- E-Mail-Versand über eigene Infrastruktur (es wird ein konfigurierbarer SMTP-Anbieter genutzt).

## 5. Anti-Ziele

- Zwei getrennte Produktionsdatenbanken für Blau und Grün mit Abgleich oder Doppelschreiben.
- KI-Schreibzugriff auf Produktionsdatenbank oder manuelles DDL in Produktion.
- Zerstörerische Migrationen im selben Release wie das Feature, das sie benötigt.
- Produktionsdaten ungeschützt in Rot oder in Backups ohne Verschlüsselung.
- Eigene Kryptografie oder eigene Authentifizierung.
- Schemaänderungen, die nur mit der neuen App-Version funktionieren (nicht N-1-kompatibel).

## 6. Randbedingungen

- **Stack:** Python 3.13, Django 5.2 LTS (aktuelle Patch-Version; Upgrade auf 6.2 LTS nach
  Erscheinen im April 2027 einplanen), PostgreSQL (aktuell stabile Major-Version), HTMX und
  Django-Templates für den Web-Client, Docker Compose, GitHub mit Actions.
- **Hosting:** Alfahosting Cloud-Server (Linux, Root/SSH, eigene IPv4/IPv6, Standort Deutschland,
  ISO-27001-Rechenzentrum, tägliche Backups mit 10 Generationen, Snapshots, maximal drei Instanzen
  pro Kunde, unmanaged). Docker wird selbst installiert.
- **Kosten:** Produktion auf Cloud-Server M (4 vCPU, 8 GB RAM, 500 GB SSD, ca. 11 €/Monat bei
  Jahreslaufzeit). Rot standardmäßig lokal; optional gehostet auf einem kleineren Server.
- **Team:** ein Entwickler mit KI. Alle Regeln müssen in Maschinenprüfungen und klaren
  KI-Anweisungen (AGENTS.md, docs/rules) hinterlegt sein.
- **Recht:** DSGVO, Datenhaltung in der EU/Deutschland, Auftragsverarbeitungsverträge mit Hoster,
  Google (falls OAuth genutzt) und Backup-Anbieter.

## 7. Betrachtete Ansätze

### Datenbanktopologie

| Ansatz | Bewertung |
|---|---|
| **A: Eine Produktionsdatenbank für Blau und Grün, getrennte Rot-Datenbank** | **Gewählt.** Kein Abgleich nötig, Rückwechsel jederzeit möglich, weil beide Versionen mit demselben Schema arbeiten (Expand/Contract). |
| B: Zwei Produktionsdatenbanken mit Synchronisation | Verworfen. Doppelschreiben, Konfliktfälle, Datenverlust bei Rückwechsel, hoher Betriebsaufwand. |
| C: Eine Datenbank für alle drei Umgebungen | Verworfen. Rot könnte echte Nutzerdaten beschädigen. |

### Stack

| Ansatz | Bewertung |
|---|---|
| TypeScript durchgehend (Node, Fastify, React, PostgreSQL) | Vom Auftraggeber verworfen. |
| **Python + Django + PostgreSQL** | **Gewählt.** Admin, Auth, Rechte, Migrationen und Formulare eingebaut; sehr produktiv für Geschäftsanwendungen; gut für KI bearbeitbar. |
| Java/Spring oder .NET | Verworfen. Schwergewichtiger auf kleinem Server, mehr Aufwand für einen Einzelentwickler. |

### Datenverlust-Schutz

| Ansatz | Bewertung |
|---|---|
| **A: Sehr kurzes RPO per WAL-Archivierung und PITR, plus Schutz durch Verfahren (Expand/Contract, Audit, Soft-Delete)** | **Gewählt.** Auf einem Server machbar, günstig, deckt Entwicklung/Bedienfehler und die meisten Ausfälle ab. |
| B: RPO = 0 auch bei Serverausfall (synchrone Replikation, Failover) | Nicht in der ersten Version. Verdoppelt Serverkosten und Betriebsaufwand; später als Option, z. B. mit Managed PostgreSQL. |

### Weitere Festlegungen

- **Mandanten:** eine Installation pro Kunde/Team (eigene App, eigene Datenbank, eigener Server).
- **Web-Client:** Django-Templates + HTMX + Bootstrap (lokal eingebunden), kein Node-Build im
  Frontend. Interaktive Anforderungen sind gering; eine JSON-API (Django Ninja) kann später für
  Integrationen ergänzt werden.
- **Authentifizierung:** django-allauth mit E-Mail/Passwort, Passkeys und optional Google OAuth;
  MFA für Administratoren verpflichtend.
- **Form des Rahmenwerks:** Template-Repository. Eine neue Kundeninstallation ist eine Kopie
  (GitHub-Template oder Klonen) mit eigenem Remote. Framework-Verbesserungen werden per Git vom
  Framework-Repository übernommen. Wiederverwendbarer Code liegt im Paket `gbf`, sodass eine
  spätere Auslagerung als installierbares Paket möglich bleibt.

## 8. Systemüberblick

```
                         ┌───────────────────────────── Produktionsserver (Alfahosting) ─┐
  Nutzer ── HTTPS ──▶ Caddy (TLS) ──▶ Schaltstelle (Gateway) ──┬──▶ app-blue  (v1.4)      │
                                                               └──▶ app-green (v1.5)      │
                                                                        │ beide            │
                                                                        ▼                  │
                                              PostgreSQL (eine Primärdatenbank)             │
                                                 │ WAL-Archiv + tägliche Backups            │
                                                 ▼                                           │
                                        Offsite-Speicher (S3-kompatibel, EU, verschlüsselt) │
                         └─────────────────────────────────────────────────────────────────┘

  Entwickler + KI ──▶ Rot (lokal: Django-App, eigene PostgreSQL, Testdaten, Dev-MCP) 
                      optional: gehostete Rot-Instanz für Tester (eigener Server)
```

### 8.1 Umgebungen

- **Rot:** vollständige Applikation mit eigener Datenbank, synthetischen Testdaten und allen
  Funktionen. Standardmäßig lokal per Docker Compose. Optional als geteilte Instanz auf einem
  eigenen Server (Cloud-Server S/L) für Tester erreichbar. Keine echten Kundendaten: Rot wird
  ausschließlich mit synthetischen Testdaten (Fixtures/Factory-Methoden) gefüllt. Ein Weg für
  anonymisierte Produktionsauszüge nach Rot ist ausdrücklich **nicht** Teil der ersten Version;
  er kommt später als eigener, dokumentierter Vorgang mit klaren Vertrauensgrenzen (Erzeugung und
  Anonymisierung auf dem Produktionsserver, verschlüsselte Übertragung, Löschprotokoll).
  Automatisierte Tests nutzen zusätzlich Wegwerf-Datenbanken.
- **Blau/Grün:** zwei Container derselben Anwendung auf dem Produktionsserver, die sich eine
  PostgreSQL-Datenbank, einen Medien-Speicher (Uploads) und das Sitzungs-Cookie-Geheimnis teilen.
  Eine Farbe ist die Standardfarbe, die andere ist die zuletzt ausgerollte bzw. vorherige Version.
  Beide laufen, damit ein Rückwechsel sofort möglich ist.
- **Markierung:** Jede Datenbank enthält eine Markierungstabelle (`gbf_environment` mit genau einem
  Eintrag `red`, `test` oder `prod`). Werkzeuge und MCP-Server prüfen sie und verweigern die Arbeit
  bei falscher Umgebung.

### 8.2 Schaltstelle und Nutzerwechsel

Die Schaltstelle ist ein kleiner Python-Dienst (ASGI), der hinter Caddy läuft und jede Anfrage an
Blau oder Grün weiterleitet. Sie liest die Routing-Regeln aus der gemeinsamen Produktionsdatenbank
(mit schreibgeschützter Rolle, kurzem Cache von wenigen Sekunden).

Routing-Tabelle (Modelle im Django-App `routing`):

- `RoutingState` (genau eine Zeile): `default_color` (blue/green), `blue_ready`, `green_ready`,
  `allow_user_switch`, `updated_at/by`.
- `RoutingOverride`: Benutzer → feste Farbe (Entwickler/Support; höchste Priorität).
- `UserColorPreference`: Benutzer → Wunschfarbe (Selbstumschaltung).

Auswahlreihenfolge pro Anfrage: Override → Nutzerpräferenz (nur wenn `allow_user_switch` gesetzt
und die Zielfarbe `*_ready`) → Standardfarbe. Ist die gewählte Farbe nicht bereit, wird auf die
andere bereite Farbe ausgewichen und der Vorfall protokolliert. `*_ready` setzt der Deploy-Job:
wahr, sobald eine Farbe gesund mit dem Ziel-Release läuft; falsch, bevor sie ersetzt wird.

- **Global umschalten:** Der Entwickler ändert `default_color` (Schaltpult im Django-Admin oder
  CI-Workflow `promote`). Damit nutzen alle Nutzer ohne Override/Präferenz die neue Farbe.
- **Beta-Zugang für ausgewählte Nutzer:** Der Entwickler legt für einzelne Nutzer einen
  `RoutingOverride` auf die neue Farbe an. Overrides haben Vorrang vor Präferenz und Standardfarbe.
- **Nutzer wechseln selbst:** Ist `allow_user_switch` aktiv, können Nutzer auf der Seite `/switch`
  eine Präferenz für eine beliebige bereite Farbe setzen (dort werden Version und
  Feedback-Möglichkeit angezeigt). Ohne Präferenz gilt die Standardfarbe.
- Sitzungen liegen in der gemeinsamen Datenbank, daher bleibt eine Anmeldung beim Wechsel erhalten.
- Beide Farben teilen sich einen Medien-Speicher (Docker-Volume bzw. später S3-kompatibler
  Speicher), damit Uploads unabhängig von der Farbe verfügbar sind.

**Versionierung der Schaltstelle:** Die Schaltstelle ist ein eigenes, versioniertes Image mit
eigenem Release-Zyklus, unabhängig von den App-Farben. Sie ist zustandslos und läuft in zwei
Instanzen hinter Caddy (Lastverteilung), die nacheinander aktualisiert werden, sodass ein
Gateway-Update keine Anfragen abbricht. Auch die Routing-Tabellen folgen der N-1-Regel: Änderungen
daran sind additiv (Expand/Contract); die Schaltstelle fragt ausschließlich feste Spalten bzw.
Sichten ab und verträgt zusätzliche Spalten. Reihenfolge bei Änderungen: zuerst Schaltstelle
aktualisieren (die alte und neue Schemaversion versteht), dann Migration, dann App-Farben.

### 8.3 Datenbank und Rollen

- Eine PostgreSQL-Instanz auf dem Produktionsserver (Container mit persistentem Volume), ein
  logischer Primär. Später austauschbar gegen Managed PostgreSQL; das Framework bleibt
  hoster-neutral.
- Getrennte Rollen:
  - `gbf_app`: nur DML auf Anwendungsobjekten (Laufzeit),
  - `gbf_migrate`: DDL-Rechte, nur vom Deploy-Job verwendet,
  - `gbf_readonly`: lesend, für Schaltstelle und Ops-Abfragen,
  - Administrationsrolle nur für Backup/Restore auf dem Server, nie in der App.
- Erweiterungen: nur geprüfte, in der Migration dokumentierte PostgreSQL-Erweiterungen.

### 8.4 Regeln für Schemaänderungen (Expand/Contract)

Grundregel: **Jede Migration muss mit der vorherigen App-Version funktionieren (N-1-kompatibel).**

1. **Expand:** nur additive Änderungen – neue Tabellen, neue Spalten (nullable oder mit Default),
   neue Indizes (große Tabellen: `CONCURRENTLY`), neue Constraints, ggf. Trigger für Übergangs-
   Konsistenz. Die laufende alte Farbe merkt nichts.
2. **Umstellen/Backfill:** Die neue Version nutzt die neuen Felder; Bestandsdaten werden in
   wiederholbaren, protokollierten Häppchen nachgetragen (eigener Management-Befehl oder
   Datenmigration mit Batch-Größe, Pause, Fortschritt, `lock_timeout` und `statement_timeout`).
   Die alte Version schreibt weiter in die alten Felder; die neue liest beide.
3. **Contract:** Alte Spalten/Tabellen/Constraints werden erst in einem **späteren** Release
   entfernt, wenn die alte Farbe außer Betrieb ist und das Rollback-Fenster abgelaufen ist.

Verbindliche Einzelregeln:

- Schemaänderungen existieren nur als Django-Migrationen in Git, erzeugt und getestet in Rot.
- Bereits in Produktion angewendete Migrationen werden nie verändert; Korrekturen sind neue
  Migrationen.
- Kein manuelles DDL in Produktion; Produktionsmigrationen laufen ausschließlich über den
  Deploy-Job mit `gbf_migrate`.
- Zerstörerische Operationen (Spalte/Tabelle/Constraint löschen, Spalte umbenennen, Typ verengen,
  `NOT NULL`/`UNIQUE` auf Bestandsdaten, rohes SQL) werden von einem Prüfwerkzeug erkannt und in
  normalen Releases blockiert. Sie sind nur als gekennzeichnete Contract-Migration mit
  ausdrücklicher Freigabe (GitHub-Environment „production“ mit Review-Pflicht, Label `contract`)
  zulässig. Ein Contract ist gesperrt, solange die andere Farbe noch als bereit markiert ist.
- Backfills sind idempotent, wiederaufsetzbar, getestet gegen eine produktionsnahe Kopie und
  laufen nicht in derselben Transaktion wie DDL.
- Änderungen an Bedeutungen bestehender Felder werden vermieden; stattdessen neue Felder mit
  Versionierung (z. B. `status_v2`), damit beide Versionen dieselben Daten verstehen.
- CI-Prüfungen: Migrations-Linter, `migrate --plan --check` (keine fehlenden Migrationen),
  Kompatibilitätstest (neue Migrationen anwenden, dann Smoke-Tests der vorherigen Release-Version
  gegen das neue Schema ausführen; ab der zweiten Version), vollständige Testsuite.

### 8.5 Schutz vor Datenverlust und KI-Regeln

- **Zugangstrennung:** Produktionszugangsdaten (SSH, DB, Backup-Schlüssel, Secrets) liegen nur auf
  dem Produktionsserver und in GitHub-Secrets der geschützten Production-Umgebung – nicht auf dem
  Entwicklungsrechner. Alle Produktionsvorgänge (Deploy, Promote, Rollback, Contract) laufen über
  GitHub-Workflows mit Freigabe; die KI kann sie nicht auslösen, ohne dass der Entwickler bestätigt.
- **Entwicklungs-KI arbeitet nur in Rot:** Der Entwicklungs-MCP-Server verweigert alles außerhalb
  der Rot-Markierung und hat keine Deploy- oder Produktionswerkzeuge. Der einzige KI-Zugriffsweg auf
  die Produktion ist der Anwendungs-MCP (8.6): Er läuft in der App, prüft für jeden Aufruf die
  Rechte des handelnden Benutzers, ist standardmäßig lesend und öffnet schreibende Werkzeuge nur,
  wenn der Entwickler sie je Domäne ausdrücklich freischaltet.
- **Soft-Delete und Historie:** Geschäftsobjekte werden nicht physisch gelöscht, sondern mit
  `deleted_at`/`deleted_by` markiert. Ein Audit-Protokoll (Append-only-Tabelle) zeichnet Anlegen,
  Ändern und Löschen mit Akteur, Zeit, Anfrage-ID und Vorher/Nachher-Diff auf. Endgültiges Löschen
  erfolgt nur über dokumentierte Aufbewahrungs-/Löschläufe (DSGVO-Löschkonzept), nicht über
  KI-Tools.
- **Rückwärtskorrektur statt Down-Migration:** Fehler werden mit einer neuen Migration oder einem
  Korrektur-Backfill behoben. Point-in-Time-Recovery ist der Notfallweg bei Datenverlust/Korruption,
  nicht das normale Zurückdrehen eines Releases. Ein Wiederherstellungstest wird regelmäßig
  automatisiert ausgeführt.
- **Testdaten:** Rot enthält ausschließlich synthetische Daten aus Fixtures/Factory-Methoden.
  Anonymisierte Produktionsauszüge sind nicht Teil der ersten Version (siehe 8.1).
- **KI-Spielregeln (`AGENTS.md` + `docs/rules/`):** Workflow Test-zuerst, Tests und Typprüfung
  Pflicht, Migrationen nur in Rot, keine Secrets im Repository, keine direkten Änderungen an
  Produktionssystemen, Contract-Verfahren, Sicherheitscheckliste, Dokumentationspflicht.

### 8.6 MCP-Schnittstellen

**Entwicklungs-MCP (`mcp_dev`, lokal, Red-only):** Werkzeuge für die KI während der Entwicklung:
Schema beschreiben, Migrationsstatus und -plan anzeigen, Migrationsgerüst anlegen, Migrationen in
Rot anwenden, Rot-Datenbank mit Testdaten zurücksetzen, Tests/Prüfungen ausführen, lesende Abfragen
auf Rot, offene Contracts anzeigen, Logs lesen. Transport: stdio oder lokaler HTTP-Endpunkt.
Schutz: Umgebungsvariable `GBF_ENV=red` plus Prüfung der Datenbankmarkierung; verweigert bei
`prod`/`test`. Enthält ausdrücklich keine Deploy-, Promote- oder Produktionswerkzeuge.

**Anwendungs-MCP (`mcpapp`, Teil der Django-App unter `/mcp`, Streamable HTTP):**
Geschäftsfunktionen werden als Werkzeuge registriert (Decorator mit Name, Beschreibung,
Eingabeschema, benötigter Django-Berechtigung, `read_only` ja/nein, `dry_run`-Option). Jeder Aufruf
läuft durch dieselbe Service-Schicht wie Web-Ansichten und spätere JSON-API, prüft die Rechte des
angemeldeten Benutzers/Dienstkontos und wird protokolliert. Der Endpunkt ist auch in Produktion
aktiv:

- **Lesende Werkzeuge** sind für berechtigte Benutzer und Dienstkonten verfügbar.
- **Schreibende Werkzeuge** sind je Domäne standardmäßig gesperrt und werden vom Entwickler
  ausdrücklich freigeschaltet (Konfiguration je Domäne, z. B. `MCP_WRITE_DOMAINS`). Destruktive
  Aktionen (Löschen, Storno, Massenänderung) verlangen `dry_run` oder eine ausdrückliche
  Bestätigung; endgültiges Löschen ist über MCP grundsätzlich nicht möglich.
- Kein generisches SQL-Werkzeug. Werkzeuge werden nur additiv erweitert, damit bestehende
  Aufrufer nicht brechen.

**Authentifizierung des Anwendungs-MCP:** Vollständiges OAuth über den django-allauth-IdP
(OAuth 2.1/OIDC mit Authorization Code + PKCE, dynamischer Client-Registrierung und
Zustimmungsseite; Dienstkonten über den Client-Credentials-Grant). Scopes werden auf
Django-Berechtigungen abgebildet; Tokens sind an den MCP-Endpunkt (Audience) gebunden, kurzlebig
und widerrufbar. Jeder Aufruf wird mit Benutzer/Dienstkonto, Werkzeug und Ergebnis
audit-protokolliert. Statische Bearer-Tokens sind in der ersten Version nicht vorgesehen.

**Service-Schicht:** Geschäftslogik liegt in Service-Funktionen (`services.py` je Domäne), dünne
Adapter sind Web-Ansicht, MCP-Werkzeug und API. Nur so gelten dieselben Regeln, Rechte und Tests
für alle Zugriffswege.

### 8.7 Authentifizierung, Rollen, Sicherheit

- django-allauth: lokale Konten (E-Mail + Passwort, Passkeys/WebAuthn), optional Google OAuth
  (Client-ID/Secret per Umgebungsvariable; nur bei Bedarf aktiviert). MFA (TOTP/Passkeys) für
  Staff- und Admin-Konten verpflichtend.
- OAuth-IdP: django-allauth IdP stellt die OAuth-Server-Funktionen für den Anwendungs-MCP bereit
  (Clients, Scopes, Zustimmung, Token-Ausgabe und -Widerruf).
- Rollen über Django-Gruppen und Berechtigungen; Berechtigungsprüfung in der Service-Schicht.
- Sicherheitsgrundausstattung: HTTPS mit HSTS, sichere Cookies, CSRF-Schutz, CSP, Brute-Force-
  Sperre/Rate-Limits, sichere Passwortregeln, geschützte Admin-Oberfläche (MFA), keine
  Standard-Zugangsdaten, Secrets nur in Umgebungsdateien/GitHub-Secrets, Abhängigkeits- und
  Secret-Scans in CI, regelmäßige Updates (Django-Patches zeitnah), Server-Härtung (SSH nur
  Schlüssel, Firewall nur 22/80/443, PostgreSQL nicht öffentlich, automatische Updates).
- Datenschutz: Datenminimierung, Verschlüsselung der Backups, EU-Speicherorte, Auftragsverarbeitung
  dokumentieren, Löschkonzept (Soft-Delete + Aufbewahrungsfristen), Auskunfts-/Exportfunktion,
  Verzeichnis der Verarbeitungstätigkeiten als Vorlage, keine personenbezogenen Daten in Logs.

### 8.8 Ausrollprozess

1. **Entwicklung in Rot** (lokal): KI/Entwickler ändern Code, Tests und Migrationen; CI läuft bei
   jedem Push (Lint, Typprüfung, Tests, Migrations-Linter, Kompatibilitätstest, Sicherheits-Scans,
   Image-Build).
2. **Release:** Tag `vX.Y.Z` auf `main`; CI baut das Image, pusht es nach GHCR (per Digest
   referenziert) und startet den Deploy-Workflow (GitHub-Environment „production“, manuelle
   Freigabe).
3. **Deploy-Schritte auf dem Server:**
   a. Falls die Schaltstelle geändert wurde: ihre beiden Instanzen nacheinander aktualisieren
      (sie versteht alte und neue Routing-Tabellen).
   b. Vorprüfungen: Backup-/WAL-Status, Contract-Sperre, geplante Migrationen anzeigen.
   c. Expand-Migrationen mit `gbf_migrate` anwenden (N-1-kompatibel zur laufenden Farbe).
   d. Inaktive Farbe mit neuem Image starten, Healthcheck (`/healthz` mit Version/Commit,
      DB-Verbindung, Migrationsstand) und Smoke-Tests.
   e. Farbe als bereit markieren und Traffic umschalten (Standardfarbe ändern oder
      Beta-Overrides für ausgewählte Nutzer anlegen).
   f. Nach Beobachtungsphase alte Farbe für das nächste Release freigeben.
4. **Rollback:** Standardfarbe zurück auf die alte Farbe (sie läuft noch, Schema ist kompatibel).
   Fehler in Daten/Logik werden per Vorwärtskorrektur behoben.
5. **Contract:** separat, frühestens ein Release später, mit Freigabe und nur wenn die alte Farbe
   nicht mehr bereit ist.

Compose-Dienste auf dem Produktionsserver: `caddy`, `gateway`, `app-blue`, `app-green`, `postgres`,
`pgbackrest` (Archivierung/Backup-Zeitplan). Deploy-Skripte und Workflows liegen in
`deploy/` und `.github/workflows/`.

### 8.9 Backup, Wiederherstellung, Betrieb

- pgBackRest: kontinuierliche WAL-Archivierung (`archive_timeout` ca. 60 s) und tägliche Voll-/
  Differenzbackups verschlüsselt zu S3-kompatiblem Speicher in der EU; Aufbewahrung z. B. 14 Tage
  täglich, 8 Wochen wöchentlich (genaue Werte legt der Builder fest). Alfahosting-Backups dienen
  als zusätzliche Ebene.
- Automatischer wöchentlicher Restore-Test in eine Wegwerf-Datenbank mit Integritätsabfrage und
  Benachrichtigung bei Fehlschlag; dokumentierte RTO wenige Stunden.
- Beobachtbarkeit: strukturierte Logs, `/healthz` je Farbe, externer Uptime-Check,
  Fehlerprotokollierung (z. B. Sentry EU/GlitchTip, optional), Alarmierung bei fehlgeschlagenem
  Backup. Betriebsdokumentation: Deploy, Rollback, Restore, neuer Kunde, Schlüsselwechsel,
  Notfallplan.

### 8.10 Repository-Aufbau

```
AGENTS.md                      KI-Spielregeln (Kurzfassung, verweist auf docs/rules)
README.md
pyproject.toml, uv.lock
src/gbf/                       Django-Projekt und Framework-Apps
  config/                      settings (base/red/prod/test), urls, asgi
  accounts/                    Benutzer, Einladungen, Rechte
  audit/                       AuditLog, Soft-Delete-Basis
  routing/                     RoutingState, Overrides, Präferenzen, Schaltpult, /switch
  mcpapp/                      MCP-Registry, /mcp-Endpunkt, OAuth-Anbindung, Schreib-Freischaltung
  demo/                        kleine Beispiel-Domäne als lebende Dokumentation
src/gateway/                   Schaltstelle (Proxy, Routing-Lookup)
src/mcp_dev/                   Entwicklungs-MCP-Server (Red-only)
.opencode/skills/gbf-*/        Mitgelieferte Skills (SKILL.md je Aufgabe, kanonischer Ort)
deploy/                        compose.prod.yml, compose.red.yml, caddy/, pgbackrest/, scripts/
docs/                          Architektur, Regeln (rules/), Runbooks (inkl. alfahosting.md),
                               Vorlagen (vorlagen/: business-brief, entitaet, geschaeftsregel),
                               Skill-Vorlage (skills/vorlage/), Design-Dokumente;
                               docs/business/ entsteht pro Kunde über gbf-erste-schritte
tests/
.github/workflows/             ci.yml, release.yml, deploy.yml, promote.yml
```

### 8.11 Mitgelieferte Skills für den Entwickler

Das Rahmenwerk liefert eigene, projektlokale Agenten-Skills mit, damit ein Entwickler (allein oder
mit KI) seine Business-Lösung sicher und einfach erweitern kann. Die Skills sind gewöhnliche
`SKILL.md`-Dateien mit Frontmatter (`name`, `description`), die von OpenCode automatisch aus
`.opencode/skills/<name>/SKILL.md` geladen werden; sie liegen im Repository und wandern bei jeder
Kundenkopie mit. `AGENTS.md` enthält zusätzlich einen kurzen Index, damit auch andere Agenten die
Skills finden. Die Skills ergänzen allgemeine Arbeits-Skills (wie TDD oder systematisches Debuggen),
ersetzen sie aber nicht.

Jeder Skill beschreibt: wann er gilt, Voraussetzungen, die Schritte mit den konkreten Befehlen und
Prüfungen, eine Abschluss-Checkliste und typische Fehler. Lange Regeln werden nicht doppelt
gepflegt, sondern aus `docs/rules/` referenziert (dort steht die Wahrheit).

Geplanter erster Satz:

| Skill | Zweck |
|---|---|
| `gbf-erste-schritte` | **Onboarding-Leitfaden für den Start einer neuen Business-Lösung.** Führt vom leeren Template zum ersten durchgehenden Stand: Ziel und Rollen klären, erste Entität mit `gbf-datenmodell` beschreiben, erste Geschäftsregel mit `gbf-geschaeftsregeln` formulieren, erste Seite mit ersten Buttons/Formularen über `gbf-oberflaeche` und `gbf-berechtigungen` bauen, optional MCP-Werkzeug, Testdaten und Test in Rot, erste Inbetriebnahme auf Alfahosting über `gbf-neue-installation`. Schreibt die Ergebnisse laufend nach `docs/business/` und baut zuerst einen dünnen durchgehenden Faden (eine Entität, eine Regel, eine Seite, ein Button), bevor verbreitert wird. |
| `gbf-geschaeftsregeln` | Businessregeln im Dialog mit dem Entwickler formulieren und in eine Regel-Tabelle überführen (ID, Bedingung, Verhalten, Berechtigung, Beispiele, Akzeptanztest); danach Umsetzung in der Service-Schicht mit Test zuerst. Unterscheidet Validierungs-, Berechtigungs- und Ablaufregeln. |
| `gbf-datenmodell` | Entitäten für die Datenbank im Dialog beschreiben: Zweck, Felder mit Typ/Nullable/Default, Beziehungen, Eindeutigkeit, Status/Lebenszyklus, Löschverhalten, Berechtigungen, Beispieldaten; Übersetzung in Django-Modell und Migration über `gbf-schema-aendern`. |
| `gbf-neues-feature` | Vom Wunsch zum fertigen Feature: Anforderungen klären, Datenmodell entwerfen, Test zuerst, Service-Schicht, Web-Ansicht/Template, ggf. MCP-Werkzeug, Prüfungen, Dokumentation. |
| `gbf-schema-aendern` | Sichere Schemaänderung nach Expand/Backfill/Contract: passende Migrationsart wählen, Linter und Kompatibilitätstest, Backfill-Regeln, Contract nur mit Freigabe. |
| `gbf-mcp-werkzeug` | Business-Funktion als Anwendungs-MCP-Werkzeug registrieren: Berechtigung, Eingabeschema, `read_only`/`dry_run`, Freischaltung schreibender Werkzeuge, Audit, Tests. |
| `gbf-oberflaeche` | Neue Seite/Formular mit ersten Buttons und Aktionen mit Django-Templates, HTMX und Bootstrap nach den Konventionen des Frameworks. |
| `gbf-berechtigungen` | Rollen, Gruppen und Berechtigungen anlegen und in der Service-Schicht prüfen. |
| `gbf-testdaten` | Rot mit synthetischen Testdaten (Fixtures/Factory-Methoden) füllen und zurücksetzen; niemals echte Daten in Rot. |
| `gbf-release-ausrollen` | Release vorbereiten und ausrollen: Prüfungen, Tag, Freigabe, Deploy, Smoke-Tests, Umschalten, Beobachtung, Rollback; verweist bei Alfahosting auf das Runbook `docs/runbooks/alfahosting.md`. |
| `gbf-neue-installation` | Neue Kundeninstallation aus dem Template anlegen: Server, Domain/TLS, Secrets, Datenbank, Backup, Google OAuth (optional), erste Admin-Anmeldung; folgt bei Alfahosting Schritt für Schritt dem Runbook `docs/runbooks/alfahosting.md` (Cloud-Server M, Kundencenter, SSH-Zugang, Docker, DNS, Inbetriebnahme, Prüfpunkte). |
| `gbf-backup-restore` | Backup-Status prüfen und eine Wiederherstellung (PITR/Offsite) nach Runbook durchführen oder testen. |

**Leitfaden für die ersten Schritte (`gbf-erste-schritte`):** Der Skill begleitet den Entwickler
Frage für Frage und in fester Reihenfolge: (1) Ziel, Benutzer und Rollen in
`docs/business/01-ziel.md` festhalten, (2) erste Entitäten mit `gbf-datenmodell` in
`docs/business/02-entitaeten.md` beschreiben, (3) erste Geschäftsregeln mit
`gbf-geschaeftsregeln` in `docs/business/03-regeln.md` formulieren, (4) erste Seiten mit Buttons
und Formularen (`gbf-oberflaeche`) und Berechtigungen (`gbf-berechtigungen`) bauen, (5) optional
ein MCP-Werkzeug ergänzen, (6) Testdaten erzeugen und in Rot mit Testern durchspielen, (7) mit
`gbf-neue-installation` auf Alfahosting in Betrieb nehmen. Jeder Schritt endet mit einer
Prüfung (Test, Klick in Rot oder Healthcheck) und einem Verweis auf den nächsten Skill. Für die
Rohvorlagen liegen `docs/vorlagen/business-brief.md`, `entity.md` und `geschaeftsregel.md` bei.

**Alfahosting-Begleitung:** Das Runbook `docs/runbooks/alfahosting.md` beschreibt den konkreten
Weg für unseren Standardhoster: Cloud-Server bestellen und im Kundencenter einrichten, SSH-Zugang
und Härtung, Docker installieren, Domain/DNS und TLS, Secrets, PostgreSQL und pgBackRest-Offsite-
Backup, GitHub-Umgebung und Deploy-Zugang, erste Inbetriebnahme mit Admin-Anmeldung und
`/healthz`-Prüfung, wiederkehrende Releases über `gbf-release-ausrollen` sowie Rückwechsel und
Restore-Test. `gbf-neue-installation` und `gbf-release-ausrollen` laden den Entwickler bzw. den
KI-Agenten ausdrücklich ein, dieses Runbook zu befolgen; andere Hoster sind möglich, haben aber
kein eigenes Runbook.

Regeln für die Skills selbst:

- Sie werden wie Code behandelt: versioniert, sprachlich und inhaltlich konsistent, mit einem
  kurzen Test an der Beispiel-Domäne `demo` überprüft (lässt sich die Aufgabe mit dem Skill
  durchführen, ohne dass Rückfragen zu Rahmenregeln offen bleiben?).
- Änderungen an Rahmenregeln (z. B. Migrationsregeln) und die zugehörigen Skills werden im selben
  Commit angepasst; CI prüft, dass Frontmatter und referenzierte Pfade/Befehle gültig sind.
- Eigene Domänen-Skills des Kundenanwendungs-Entwicklers können unter `.opencode/skills/` ergänzt
  werden; dafür liegt eine Vorlage (`docs/skills/vorlage/SKILL.md`) bei.
- Die Skills sind framework-spezifisch mit Präfix `gbf-` benannt, um Kollisionen mit anderen
  Skill-Sammlungen (z. B. Superpowers) zu vermeiden.

### 8.12 Hosting und Kosten (Alfahosting, Stand 12/2026)

- Produktion: Cloud-Server M Linux (4 vCPU, 8 GB RAM, 500 GB SSD, Backups inklusive, Snapshot,
  DE) für ca. 11 €/Monat bei 12 Monaten Laufzeit. Darauf: Caddy, Gateway, Blau, Grün, PostgreSQL,
  pgBackRest.
- Rot: lokal (0 €). Optional für Tester: Cloud-Server S Linux (2 vCPU, 4 GB RAM, 200 GB SSD) für
  ca. 7 €/Monat.
- Offsite-Backup: S3-kompatibler Speicher in der EU, wenige Euro pro Monat.
- GitHub (Actions, Container-Registry) im kostenlosen Umfang; Domain separat.
- Hoster-unabhängig: Jeder Linux-Server mit Docker und SSH sowie jeder Managed-PostgreSQL-Anbieter
  kann dieselben Rollen erfüllen; die Regeln des Rahmenwerks ändern sich nicht.

## 9. Was dem Builder überlassen bleibt

- Konkrete Bibliotheks- und Versionswahl (z. B. Test-Framework pytest-django, Paketmanager uv,
  ASGI-Server gunicorn/uvicorn, HTTP-Client der Schaltstelle, MCP-SDK-Einbindung).
- Interne Ausgestaltung von Schaltstelle (Caching, Header-Weiterleitung, Streaming), Migrations-
  Linter und Kompatibilitätstest.
- Aufbewahrungsfristen für Backups, Audit-Log und gelöschte Datensätze; Wahl des S3-Anbieters.
- Genaues Datenmodell der Beispiel-Domäne `demo` und der erste Werkzeugkatalog der MCP-Server.
- Ausformulierung der mitgelieferten Skills (Wortlaut, Befehle, Checklisten) und die Skill-Vorlage
  für eigene Domänen-Skills; Prüfung an der Beispiel-Domäne.
- CI/CD-Details (SSH-Deploy-Benutzer, GHCR-Zugriff, GitHub-Environment-Konfiguration).
- Konkrete Monitoring-Werkzeuge und Gestaltung der Admin-Oberfläche (Bootstrap-Layout).

## 10. Freigabe

Dieses Dokument muss vom Auftraggeber freigegeben werden, bevor die Umsetzung beginnt. Danach
folgt die Erstellung eines Umsetzungsplans.
