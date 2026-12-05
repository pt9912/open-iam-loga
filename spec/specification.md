# Spezifikation — Open IAM P&I LOGA Adapter

**Bezug zum Lastenheft:** Diese Spezifikation präzisiert die in
`spec/lastenheft.md` formulierten Anforderungen (`LH-*`-IDs). Bei
Konflikt gewinnt das Lastenheft — präzisieren ja, erweitern nie.

**Rolle:** Technik-Stratum — fortschreibbar ohne Change Request; eine ADR darf
sie schärfen, das Lastenheft nicht. Regeln: Baseline-Regelwerk
`modul-03-spec.md` §Ziel-Form: Spezifikation.

---

**Bearbeitungsstand:** Draft; offene Produkt- und Vertragsdetails sind Freigabeblocker.

## 1. Algorithmen und Datenflüsse

Der Scout-Webservice ist ein Schnittstellenkandidat. Ein offizieller API-Vertrag liegt noch nicht vor.
CSV ist das bevorzugte Reportformat; JSON ist erst nach Vertragsnachweis eine Alternative.
Authentifizierung, Stichtagssemantik und Vollständigkeit sind Freigabeblocker.

<!--
Regeln dieser Sektion: Tatsächlicher Code gehört in `src/`, nicht hierher.
ID-Schema `<PREFIX>-FA-<NN>.<Buchstabe>` für Verfeinerungen einzelner
Lastenheft-IDs (Baseline-Regelwerk `grundlagen-source-precedence.md`
§ID-Schema als Klammer). Was **keine** einzelne Lastenheft-ID verfeinert,
trägt eine `SPEC-<NNN>` — siehe §2 bis §7.
-->

### LH-FA-01.a — Einbindung und Vertragsprüfung

**Eingabe:** Quellenbindung, Mandantenkennung und SourceRequest. **Ausgabe:** SourceSnapshot.

1. Den Adapter über den öffentlichen IdentitySource-Port der unterstützten Open-IAM-Version registrieren.
2. Die Vertragsversion bei Build und Integration anhand der Kompatibilitätsmatrix prüfen.
3. Mapping, Freigaben und Lebenszyklusentscheidungen vollständig Open IAM überlassen.

**Komplexität:** O(1) für die Bindungsprüfung. **Fehlermodi:** inkompatibler Vertrag, ungültige Bindung.

### LH-FA-02.a — Auflösung der Betreiberbindung

**Eingabe:** tenantId, binding. **Ausgabe:** bindungsspezifischer HTTP-Zugriff.

1. HTTPS-Adresse, Reportdefinition, Mandantenzuordnung und Geheimnisreferenz aus der Betreiberbindung auflösen.
2. Zugangsdaten über den öffentlichen Geheimniszugriff beziehen.
3. Ausschließlich das noch zu bestätigende technische Authentifizierungsverfahren verwenden.
4. Fehlende Bindungswerte vor dem Abruf ablehnen; Reportdefinition und Geheimnisse nicht protokollieren.

**Komplexität:** O(1). **Fehlermodi:** ungültige Bindung, fehlendes Geheimnis, abgelehnter Zugriff.

### LH-FA-03.a — Vollständiger Abruf

**Eingabe:** gültige Bindung, angeforderte Spalten. **Ausgabe:** vollständig gelesener Personalbestand.

1. Freigegebenes Reportprofil auf Mandant, Spalten, Stichtag und Filter prüfen.
2. Den konfigurierten Scout-Report über die bestätigte Leseoperation ausführen.
3. Ergebnis vollständig und unter Ressourcenlimits lesen; keine Filter auf aktive Beschäftigte zulassen.
4. Abschlussstatus, Vollständigkeitsnachweis, Schema und gegebenenfalls Kontrollanzahl prüfen.
5. Fehlende Vollständigkeitsgarantie ist ein Freigabeblocker; HTTP 200 allein genügt nicht.
6. Leere Bestände gemäß Kernvertrag behandeln; keinen Teilbestand veröffentlichen.

**Komplexität:** O(n) Abruf und Speicher. **Fehlermodi:** Reportfehler, Abschneiden, Limits, unklare Vollständigkeit.

### LH-FA-04.a — Quellenkennung

**Eingabe:** Reportzeile. **Ausgabe:** Quellenkennung oder Defekt.

1. Die im Reportprofil definierte stabile Personenkennung prüfen.
2. Personalnummer, Personalfall und Personenkennung nicht ohne fachlichen Nachweis gleichsetzen.
3. Stabilität bei Wiedereintritt und Arbeitgeberwechsel nachweisen.
4. Keine Kennung aus Namen oder E-Mail erzeugen.

**Komplexität:** O(1) je Zeile. **Fehlermodi:** fehlende oder widersprüchliche Kennung.

### LH-FA-05.a — Feldprojektion

**Eingabe:** SourceRequest.columns und Reportzeile. **Ausgabe:** SourceRecord.fields.

1. Angeforderte Spalten gegen das freigegebene Reportprofil prüfen; keine freien Abfragen zulassen.
2. Reportspalten eindeutig zuordnen und fehlende Spalten von leeren Werten unterscheiden.
3. Werte gemäß Typ- und Normalisierungsregeln des öffentlichen Quellvertrags darstellen.
4. Technische Prüffelder nicht ungefragt in die Ausgabe übernehmen.

**Komplexität:** O(n × k). **Fehlermodi:** unbekannte Spalte, ungültiger Wert, fehlende Berechtigung.

### LH-FA-06.a — Stichtag und Austritt

**Eingabe:** hire_date, termination_date, status, SourceRequest.runDate. **Ausgabe:** vertragsgemäße Datumswerte.

1. Datumswerte als Kalenderdaten prüfen und im Quellformat ausgeben.
2. Ausschließlich runDate als fachlichen Laufstichtag verwenden; keine lokale Uhr als Ersatz.
3. Zukünftige Ein- und Austritte nicht aus dem Bestand entfernen.
4. Aus einem Status allein kein Austrittsdatum ableiten; widersprüchliche Angaben als Defekt behandeln.
5. Die Bedeutung der Statuswerte und Datumsgrenzen je Produktversion nachweisen.

**Komplexität:** O(1) je Datensatz. **Fehlermodi:** ungültiges Datum, widersprüchlicher Status.

### LH-FA-07.a — Mehrere Akten

**Eingabe:** vollständig gelesene Personalakten. **Ausgabe:** eindeutige Datensätze oder Defekte.

1. Nur nachgewiesene fachliche Verknüpfungen des unterstützten Datenmodells verwenden.
2. Keine heuristische Zusammenführung anhand von Namen oder E-Mail durchführen.
3. Mehrdeutige Zuordnungen gemäß Quellvertrag behandeln; keine willkürliche Auswahl einer Akte.
4. Wiedereintritt, Arbeitgeberwechsel und parallele Beschäftigungen vor Freigabe anhand realer Datenmodelle prüfen.

**Komplexität:** O(n) bei indexierter Zuordnung. **Fehlermodi:** mehrdeutige Zuordnung, widersprüchliche Akten.

### LH-FA-08.a — Snapshot und Digest

**Eingabe:** vollständige geprüfte Datensätze. **Ausgabe:** SourceSnapshot.

1. Datensätze deterministisch anhand der geprüften Quellenkennung ordnen.
2. Positionen und Spalten gemäß öffentlichem Quellvertrag vergeben.
3. SHA-256 über eine deterministische, eindeutig abgegrenzte Darstellung der vertragsrelevanten Daten bilden.
4. Die konkrete Digest-Kodierung gegen den Kernvertrag und dessen Testkit prüfen; keine eigene inkompatible Semantik.
5. Snapshot erst nach erfolgreicher vollständiger Verarbeitung veröffentlichen.

**Komplexität:** O(n log n + n × k). **Fehlermodi:** unvollständiger Bestand, Ressourcenlimit, Kodierungsfehler.

### LH-FA-09.a — Fehlerklassifikation

**Eingabe:** HTTP-Ergebnis oder fachlicher Datensatz. **Ausgabe:** Vertragsfehler oder SourceRecord.

1. Transport-, Berechtigungs-, Format- und Limitfehler als Fehler des gesamten Abrufs behandeln.
2. Fachliche Defekte ausschließlich gemäß SourceRecord.defect kennzeichnen.
3. Bei defekten Datensätzen kein erfundenes Austrittsdatum liefern; die Kernregeln für Austrittsfelder beachten.
4. Keine erfolgreichen Teilbestände und keine stillschweigend verworfenen Datensätze liefern.

**Komplexität:** O(n). **Fehlermodi:** siehe §4.

### LH-FA-10.a — Lesender Zugriff

**Eingabe:** interne Abrufoperation. **Ausgabe:** freigegebener HTTP-Aufruf oder Ablehnung.

1. Nur bestätigte Authentifizierungs- und Reportabrufoperationen zulassen.
2. POST zur Reportausführung ist nur bei nachgewiesener fachlicher Lesesemantik zulässig.
3. Keine Änderungen an Personalakten, Reportdefinitionen oder Berechtigungen auslösen.
4. Serverseitige Leseberechtigungen und Mandantengrenzen nachweisen.

**Komplexität:** O(1). **Fehlermodi:** nicht freigegebene Operation.

---

## 2. Datenstrukturen und Schemas

<!--
Regeln dieser Sektion: Jede Struktur trägt eine `SPEC-<NNN>` — eine Adresse,
keine Anforderung (Baseline-Regelwerk `grundlagen-source-precedence.md`
§ID-Schema als Klammer). Gezählt wird fortlaufend je Datei, nicht je Sektion
(Baseline-Regelwerk `grundlagen-source-precedence.md` §Vergabe).
-->

### SPEC-001 — Betreiberbindung

Logisches Schema; konkrete Binding-Typen folgen dem unterstützten Open-IAM-Vertrag.

| Feld          | Typ                    | Bedeutung                                  |
| ------------- | ---------------------- | ------------------------------------------ |
| baseUrl       | HTTPS-URI              | Freigegebener LOGA-Endpunkt                |
| credentialRef | Geheimnisreferenz      | Technischer Lesezugang                     |
| reportRef     | Betreiberreferenz      | Freigegebene Scout-Jobdefinition           |
| reportProfile | Betreiberkonfiguration | Spalten, Format und Vollständigkeitsregeln |
| sourceTenant  | Betreiberkonfiguration | Nachgewiesene LOGA-Mandantenzuordnung      |

Keine freien Jobdefinitionen aus fachlichen Requests übernehmen. TLS-Prüfung ist obligatorisch.

### SPEC-002 — Report-Feldkatalog

Logische Reportspalten, keine bestätigten LOGA-Feldnamen. Der Betreiber ordnet sie im Reportprofil zu.

| Quellspalte      | Bedeutung                                |
| ---------------- | ---------------------------------------- |
| person_id        | Stabile Personenkennung                  |
| employment_id    | Beschäftigungs- oder Personalfallkennung |
| first_name       | Vorname                                  |
| last_name        | Nachname                                 |
| email            | Dienstliche E-Mail                       |
| hire_date        | Eintritt                                 |
| termination_date | Austritt                                 |
| status           | Beschäftigungsstatus                     |
| department       | Organisationseinheit                     |
| employer         | Arbeitgeber                              |
| supervisor       | Vorgesetztenbezug                        |

Feldtypen, Mehrfachbeschäftigungen und Stichtagssemantik sind anhand des realen Reports nachzuweisen.

### SPEC-003 — Externer Quellvertrag

IdentitySource, SourceRequest, SourceSnapshot, SourceRecord und FieldKey werden aus Open IAM bezogen, nicht nachgebaut.
Die Spaltenreihenfolge folgt dem Request. fieldKeys ist eine reine Funktion ohne Netzwerkzugriff; die genaue
System- und Feldidentifikation wird gegen die Loop-Prevention-Regeln des unterstützten Kernvertrags festgelegt.

### SPEC-004 — REST-Antwort

CSV-Report mit eindeutigem Header; Zeichensatz, Trennzeichen, Quoting, Datumsformat und Antworttransport sind
vor Freigabe festzulegen. Fehlerantworten dürfen nicht als Report interpretiert werden.

Unbestätigter Recherchehinweis: `POST /loga3/scout/api/v1/executeScoutReportJobAndGetFile`.
Mögliche Request-Felder: `date`, `locale`, `outputFormat`, `jobFileContent`, `resultFileName`, `parameters`.
Diese Angaben sind keine normative API-Spezifikation. Insbesondere Base64-Jobdatei und Mandantenparameter `MAN`
sind erst nach Herstellerbestätigung zu implementieren. Keine automatische Wiederholung einer unklaren Jobausführung.

## 3. Defaults und Konstanten

<!--
Regeln dieser Sektion: Die ADR, die einen Wert festlegt, deklariert das
aufwärts in ihrem `Schärft:`-Feld — kein ADR-Rückzeiger hier
(Baseline-Regelwerk `grundlagen-referenz-richtung.md` §Referenz-Richtung (SDP)).
Die `SPEC-<NNN>` ist das, was ihr `Schärft:`-Feld **benennt**; ohne sie kann
eine ADR nur den ganzen Abschnitt nennen. Der Link zeigt weiter auf die
Sektion — Kennungen in Tabellenzellen haben keinen eigenen Anker, und kein
Sensor bemerkt, wenn eine umbenannt wird.
-->

| ID       | Name               | Wert           | Begründung                                      |
| -------- | ------------------ | -------------- | ----------------------------------------------- |
| SPEC-005 | REPORT_FORMAT      | CSV (Entwurf)  | Format und Transport bestätigen                 |
| SPEC-006 | CONNECT_TIMEOUT    | 10 s (Entwurf) | Endlicher Verbindungsaufbau                     |
| SPEC-007 | REQUEST_TIMEOUT    | 30 s (Entwurf) | Endliche Einzelanfrage                          |
| SPEC-008 | MAX_RETRIES        | 2 (Entwurf)    | Nur nachgewiesen sichere Wiederholungen         |
| SPEC-009 | MAX_RECORDS        | Offen          | Lastprofil vor Abnahme festlegen                |
| SPEC-010 | MAX_RESPONSE_BYTES | Offen          | Größenlimit vor Abnahme festlegen               |
| SPEC-011 | MAX_RUN_DURATION   | Offen          | Gesamtlaufzeit einschließlich Retries begrenzen |

Retries nur bei nachgewiesen sicheren, vorübergehenden Transportfehlern, HTTP 429 oder geeigneten 5xx-Antworten; keine
Wiederholung bei
Authentifizierungs- oder Formatfehlern. Retry-After nur innerhalb des verbleibenden Zeitbudgets berücksichtigen.
Alle offenen Grenzwerte müssen vor Freigabe festgelegt und getestet werden.

## 4. Fehler-Codes und Logging-Felder

<!--
Regeln dieser Sektion: Der Fehler-Code ist ein Laufzeit-Symbol, die
`SPEC-<NNN>` benennt die *Festlegung* darüber — beide stehen nebeneinander,
sonst hätte eine ADR, die die Fehlerbehandlung schärft, kein Ziel
(Baseline-Regelwerk `grundlagen-source-precedence.md` §ID-Schema als Klammer).
-->

| ID       | Code                  | Bedingung                                | Aktion                        |
| -------- | --------------------- | ---------------------------------------- | ----------------------------- |
| SPEC-012 | SOURCE_UNAVAILABLE    | Transport, HTTP-Zugriffsfehler           | Gesamtabruf abbrechen         |
| SPEC-013 | SOURCE_FORMAT_INVALID | Ungültige Antwort oder Bestandsstruktur  | Gesamtabruf abbrechen         |
| SPEC-014 | SOURCE_LIMIT_EXCEEDED | Größen- oder Bestandslimit überschritten | Gesamtabruf abbrechen         |
| SPEC-015 | SOURCE_COLUMN_MISSING | Angeforderte Spalte fehlt                | Gesamtabruf abbrechen         |
| SPEC-016 | SourceRecord.defect   | Fachlicher Defekt                        | Nach Kernvertrag kennzeichnen |

Die Codes sind aus dem öffentlichen Open-IAM-Vertrag zu übernehmen; die genaue Zuordnung einschließlich Timeout
und Berechtigungsfehler ist vor Freigabe gegen dessen normative Version zu prüfen.

### SPEC-017 — Logging

Zulässige Diagnosefelder: Adaptertyp, nicht personenbezogene Korrelationskennung, Fehlercode, HTTP-Status,
Laufzeit und aggregierte Anzahl gelesener Datensätze. Keine Header, Geheimnisse, Antwortkörper, Personalkennungen
oder personenbezogenen Feldwerte. Externe Fehlermeldungen vor Ausgabe bereinigen.

## 5. Metriken und Tracing-Felder

<!--
Regeln dieser Sektion: verbindliche OTel-Felder pro Span
(Baseline-Regelwerk `modul-15-observability.md`).
-->

| ID       | Span               | Pflicht-Attribute                              | Quelle      |
| -------- | ------------------ | ---------------------------------------------- | ----------- |
| SPEC-018 | loga.source.open   | adapter.type, outcome                          | Adapterlauf |
| SPEC-019 | loga.source.report | http.request.method, http.response.status_code | HTTP-Abruf  |

HTTP-Status nur bei vorhandener Antwort. Vorgeschlagene Span-Namen sind mit der Observability-Konvention des
Kernframeworks abzugleichen. Keine Personalwerte oder Geheimnisse in Attributen; keine personenbezogenen Labels.

## 6. Externe Verträge

| ID       | System   | Version | Vertrag-Datei                                              |
| -------- | -------- | ------- | ---------------------------------------------------------- |
| SPEC-020 | Open IAM | Offen   | Öffentlicher IdentitySource-Vertrag, SPEC-358 und SPEC-509 |
| SPEC-021 | P&I LOGA | Offen   | Scout-Reportausführung und Ergebnisvertrag                 |
| SPEC-022 | P&I LOGA | Offen   | Authentifizierung und Leserechte                           |

Quellen:

- <https://github.com/pt9912/open-iam/blob/main/spec/specification.md>

- <https://www.pi-ag.com/okosystem>
- <https://www.ekom21.de/loesungen/p-i-logaall-in/>

Vor Freigabe sind unveränderliche Versionsreferenzen, Vertragsdateien und die Kompatibilitätsmatrix festzulegen.
Die hier genannten Links sind Recherchegrundlagen, keine bereits verifizierten Versionsverträge.

## 7. Festlegungen der Harness-Werkzeuge

<!--
Regeln dieser Sektion: was ein Gate, ein Prüfer, ein Hook prüft und wie er an
seinen Randformen entscheidet. Setzt das Werkzeug genau eine Anforderung durch,
steht die Festlegung als deren Verfeinerung in §1, nicht hier. Eine Randform, die nach `Accepted` der Gate-ADR
auftaucht, wird dort fortgeschrieben, wo die Festlegung des Werkzeugs steht; womit das Werkzeug selbst gedeckt ist,
steht nicht hier, sondern bei ihm (Baseline-Regelwerk
`grundlagen-referenz-richtung.md` §Spec-Straten).
-->

| ID       | Werkzeug          | Festlegung                                                                  |
| -------- | ----------------- | --------------------------------------------------------------------------- |
| SPEC-023 | Vertragsprüfung   | Öffentliche Port-Contract-Tests für jede unterstützte Kernversion           |
| SPEC-024 | Integrationstest  | Lokales HTTP-Testdouble und separater Live-Test mit synthetischen Daten     |
| SPEC-025 | Fehlerstimulation | Kontrollierte HTTP-Fehler, Limits und Abbrüche zusätzlich zum Live-Test     |
| SPEC-026 | Lizenzprüfung     | Keine proprietären P&I LOGA-Implementierungsbestandteile im Adapterartefakt |

Konkrete Make-Targets und Gate-Implementierungen werden erst nach Prüfung der vorhandenen Harness-Werkzeuge
festgelegt. Die Baseline-Gates werden nicht durch diese Festlegungen ersetzt.

Die reale Testmatrix umfasst Reportvollständigkeit, inaktive und ausgeschiedene Akten, Stichtage, Wiedereintritt,
Mehrdeutigkeit, getrennte Mandanten, Leserechte, TLS-Fehler, reproduzierbaren Digest und Ressourcenlimits.
Der Adapter bleibt ein getrenntes MIT-Artefakt; Live-Tests benötigen einen autorisierten LOGA-Testmandanten.
Die Betriebsdokumentation enthält die nachgewiesenen Versionen, Rechte, Felder, Grenzen und Fehlerdiagnosen.

## 8. Historie

<!--
Regeln dieser Sektion: **kein ADR- und kein Slice-Verweis.** Die Decken-Regel
gilt für alle drei Spec-Straten, auch hier — welche ADR eine Festlegung
schärft, deklariert die ADR aufwärts in ihrem `Schärft:`-Feld
(Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Spezifikation).
-->

| Datum      | Änderung                                                                                 |
| ---------- | ---------------------------------------------------------------------------------------- |
| 2026-12-05 | Initialer technischer Entwurf zu Lastenheft 0.1.0; offene Produktverträge gekennzeichnet |

